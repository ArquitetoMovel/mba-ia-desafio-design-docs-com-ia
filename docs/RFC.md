# RFC — Webhooks de mudança de status de pedidos

| Campo | Valor |
| --- | --- |
| Autor | Alexandre Danelon |
| Status | Em revisão |
| Data de elaboração | 22/12/2026 |
| Revisores | Larissa (liderança técnica), Marcos (Produto), Bruno (Pedidos), Diego (Plataforma) e Sofia (Segurança) |

## Resumo executivo (TL;DR)

Propomos que o sistema de gestão de pedidos (OMS) registre cada notificação devida
na mesma transação MySQL que confirma a mudança de status. Um worker independente
consultará essa fila persistente, a *outbox*, a cada dois segundos e enviará
webhooks assinados aos clientes. Assim, a indisponibilidade de um destinatário
não interrompe a operação de pedidos.

Os [oito ADRs](#decisões-relacionadas) registram as decisões da reunião e da revisão da RFC.
Pedimos aos revisores que avaliem a solução em conjunto, especialmente o isolamento
entre clientes e as garantias de entrega quando houver falhas.

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo consultam `GET /orders` repetidamente
para descobrir mudanças de status. Isso encarece a integração e atrasa a reação
dos clientes. Os três consideram aceitável receber o aviso em **menos de dez
segundos**. A Atlas sinalizou risco de migração para um concorrente.
O escopo cobre [notificações de saída do OMS](../TRANSCRICAO.md#L18-L28).

Hoje, [`OrderService.changeStatus`](../src/modules/orders/order.service.ts#L126-L179)
valida a transição, movimenta o estoque quando aplicável e grava o pedido e seu
histórico. Esperar uma resposta externa manteria essa transação aberta.
Por outro lado, se a API só registrar a notificação depois do commit, uma queda
entre as duas gravações poderá deixar uma transição confirmada sem aviso.

## Proposta técnica

### Configuração e acesso

Um módulo de webhooks seguirá os padrões do OMS para rotas, validação com Zod,
erros com `AppError` e logs com Pino. Pela API, os clientes poderão administrar
endpoints HTTPS, escolher os status de interesse, rotacionar segredos e consultar
o histórico de entregas.

#### Autorização por tenant

**Questão 1 resolvida em 23/12/2026.** No cenário B2B multitenant, cada
conta de usuário precisa de vínculo explícito com **um único cliente (tenant)**.
Para atender os tenants 1 e 2, a pessoa A precisa de duas contas distintas,
cada uma autorizada apenas no respectivo tenant.

O [JWT](../src/middlewares/auth.middleware.ts#L19-L47) identifica a conta.
No cadastro, o usuário informa `customer_id` no caminho ou no corpo da
requisição. A API confere o vínculo com o cliente indicado ou, nas operações
por ID, com o cliente dono do recurso. Sem vínculo ou em caso de divergência,
nega o acesso, inclusive para `ADMIN`.

**Somente a equipe de Segurança atribui os papéis** `OPERATOR` e `ADMIN`.
O cadastro público deverá impedir a autoatribuição. Ambos os papéis podem
gerir configurações, consultar o histórico e realizar a rotação planejada
no próprio tenant. A rotação emergencial, o retry manual e o replay
exigem `ADMIN`. As duas modalidades de rotação e as intervenções na entrega
exigem auditoria, conforme o
[ADR-007](adrs/0007-autorizacao-e-replay-administrativo.md).

### Publicação e entrega

1. **Registrar a transição.** Dentro da transação de pedidos, o OMS selecionará
   os endpoints ativos daquele cliente que assinam o novo status. Sem interessados,
   a transição segue sem gerar eventos. Se a gravação de um evento devido falhar,
   a transação inteira será revertida.
2. **Preservar o evento.** A outbox guardará o UUID e o conteúdo de
   `order.status_changed` no instante da mudança. Se o pedido avançar para
   `SHIPPED` antes do envio de um aviso de `PAID`, o aviso ainda descreverá
   o pagamento.
3. **Enviar após o commit.** Um único worker Node.js, com seu próprio cliente
   Prisma, lerá pequenos lotes das pendências elegíveis mais antigas. O worker
   assinará o corpo com HMAC-SHA256 e um segredo exclusivo por endpoint.
   A cada tentativa, usará apenas as chaves válidas naquele instante.
4. **Recuperar falhas.** O worker tratará chamadas sem resposta em dez segundos
   como falhas e fará novas tentativas com intervalos crescentes. Esgotado o
   limite, uma tabela separada de falhas definitivas (DLQ) preservará o evento
   e a causa. A remoção do endpoint também leva suas pendências à DLQ.
   O replay exige um cadastro ainda existente, um administrador do tenant
   e o registro de quem o solicitou.

A entrega segue o modelo *at-least-once*. Se o cliente processar o evento e a
resposta se perder, poderá receber o mesmo aviso novamente. O consumidor usará
`X-Event-Id` para deduplicar as tentativas. Um destino indisponível durante
toda a janela automática poderá depender de replay manual.

#### Janela de recuperação e retry manual

**Questão 2 resolvida em 24/12/2026.** Para cobrir a [janela aceita por Produto](../TRANSCRICAO.md#L94-L108),
o OMS fará até **seis envios automáticos** por evento. Após o envio inicial,
as cinco retentativas aguardam 1 min, 5 min, 30 min, 2 h e 12 h, respectivamente.
São 14 h 36 min de espera acumulada, sem contar o tempo das chamadas e da fila.

Se o destino voltar 3 h após a primeira falha, ainda restarão cerca de
11 h 36 min até o último envio automático. A partir dessas 3 h, um `ADMIN`
do tenant poderá solicitar **uma tentativa extra por evento** durante a espera,
via `POST /api/v1/admin/webhooks/events/:event_id/retry`. O worker reutiliza
o UUID e o corpo. O sucesso encerra a entrega. Em caso de falha, o próximo
envio automático mantém o horário original. Depois que o evento chega à DLQ,
a recuperação passa pelo replay administrativo do [ADR-003](adrs/0003-retry-com-backoff-e-dlq.md).

#### Tratamento de falhas HTTP

**Questão 3 resolvida em 24/12/2026.** Somente uma resposta final
`2xx` (200 a 299) do receptor confirma a entrega e encerra os envios.
Qualquer outra resposta segue a janela da questão 2. O worker registra
o código e não segue redirecionamentos. Se a sexta tentativa automática
também falhar, o evento vai para a DLQ. Nenhum código antecipa essa transferência.

Assim, um cliente pode corrigir um erro de configuração durante a janela.
Em contrapartida, um erro persistente como `404` consome todas as tentativas.
A falha de um retry manual mantém o agendamento automático original.

#### Ordem de envio e identidade do evento

**Questão 4 resolvida em 24/12/2026.** O worker envia `PROCESSING` assim
que estiver elegível, mesmo que `PAID` do mesmo pedido e destino aguarde
nova tentativa. A confirmação de `PROCESSING` mantém a janela de retries
de `PAID` e a possibilidade de replay da DLQ.

Cada mudança tem seu próprio UUID de evento por destino. Em toda retentativa
e no replay, o OMS preserva o corpo original e o mesmo UUID em `event_id` e
`X-Event-Id`. Os avisos de `PAID` e `PROCESSING` têm UUIDs distintos e
compartilham `customer_id` e `order_id` quando se referem ao mesmo pedido.

O UUID permite reconhecer duplicatas. Para evitar regressões, o receptor
confere o cliente e compara a transição com o estado do pedido identificado
pelo par `(customer_id, order_id)`. Se o primeiro `PAID` recebido chegar
depois de `PROCESSING`, o receptor registra o pagamento no histórico,
mantém `PROCESSING` e responde `2xx`. Uma repetição já processada também
recebe `2xx` sem duplicar efeitos.

#### Rotação planejada e emergencial

**Questão 5 resolvida em 24/12/2026.** A API oferece duas modalidades em
`POST /api/v1/webhooks/:id/rotate-secret`. Ambas afetam apenas o endpoint
selecionado. A API devolve o novo segredo ao solicitante autorizado via
HTTPS e registra a operação sem expor credenciais nos logs ou na auditoria.

| Modalidade | Quem pode solicitar no tenant | Como o OMS assina |
| --- | --- | --- |
| Planejada, sem corpo | `OPERATOR` ou `ADMIN` | Durante [24 h](../TRANSCRICAO.md#L126-L134), envia `X-Signature: v1=<nova>,v1=<anterior>`. Depois, envia apenas `v1=<nova>`. |
| Emergencial, com `{"mode":"emergency"}` | Somente `ADMIN` | Revoga imediatamente todas as chaves anteriores, inclusive durante uma troca planejada. Envia apenas `v1=<nova>`. |

Na troca planejada, as duas assinaturas cobrem os mesmos bytes. O receptor
pode migrar sem interromper as entregas nem mudar de cabeçalho. Ele aceita
a mensagem se ao menos uma assinatura corresponder a uma chave ainda válida.

Em caso de vazamento, manter a janela de 24 h prolongaria a exposição.
O cliente precisa rejeitar imediatamente as chaves anteriores no receptor
e instalar a nova. Até a atualização, entregas legítimas podem falhar.
Os retries e o replay seguem as regras das questões 2 a 4, preservando
UUID e corpo e recalculando a assinatura em cada envio.

#### Mudanças no destino

**Questão 6 resolvida em 24/12/2026.** Antes de cada envio, inclusive retry
automático, retry manual e replay, o OMS consulta o cadastro original
(`webhook_id`) do mesmo tenant. O UUID e o corpo do evento permanecem intactos.

| Situação do endpoint | Tratamento das pendências |
| --- | --- |
| Ativo, com URL alterada | Usar a URL HTTPS vigente, inclusive para eventos publicados antes da edição. |
| Inativo | Pausar sem consumir tentativas. Ao reativar, retomar automaticamente os envios elegíveis e respeitar as esperas ainda em curso. |
| Removido | Mover todas as pendências, inclusive as pausadas, para a DLQ com o motivo da remoção. Não aguardar a sexta falha nem enviar a outro cadastro. |

A correção de URL permite recuperar entregas sem republicar eventos.
A nova URL pode receber dados anteriores à mudança, por isso o cliente
deve verificar se o receptor está autorizado a recebê-los. A reativação
retoma apenas avisos já publicados. Enquanto o endpoint estiver inativo,
o OMS não cria avisos para ele.

## Alternativas consideradas

| Alternativa discutida | Benefício | Motivo do descarte |
| --- | --- | --- |
| [HTTP síncrono na transação](../TRANSCRICAO.md#L30-L44) | Permite conhecer a resposta do destino imediatamente. | Um cliente lento prolongaria a transação e uma falha externa poderia impedir a mudança de status. |
| [Redis Streams](../TRANSCRICAO.md#L48-L58) | Separa o consumo de eventos da carga de leitura no MySQL. | A equipe teria de operar outra infraestrutura e coordenar a publicação com o commit do pedido. |
| [Trigger para acionar o worker](../TRANSCRICAO.md#L60-L68) | Poderia reduzir a espera até a descoberta do evento. | A trigger precisaria de um mecanismo adicional para avisar o processo externo. Produto aceitou o polling de dois segundos. |
| [Entrega exatamente uma vez](../TRANSCRICAO.md#L146-L158) | Evitaria efeitos duplicados no destino. | Exigiria coordenação com cada receptor. A equipe preferiu um identificador estável e deduplicação pelo consumidor. |

## Impacto e riscos

- **Latência e capacidade.** Além do intervalo de consulta de dois segundos, a fila
  e a duração das chamadas afetam a meta de dez segundos. Um destino lento
  pode consumir toda a janela. Convém avaliar a latência de ponta a ponta com
  destinos rápidos e lentos no mesmo lote.
- **Banco de pedidos.** A filtragem e a gravação passam a integrar a transação.
  Índices por estado e data de criação e leituras em lotes pequenos limitam o
  trabalho de busca. O crescimento da tabela continua sendo um risco operacional.
- **Integração dos clientes.** O portal deve orientar o receptor a deduplicar
  por evento e a tratar avisos tardios por pedido. Mesmo com um único worker,
  uma retentativa pode chegar após uma transição mais recente.
  [Não há garantia de ordem global](../TRANSCRICAO.md#L78-L88).
- **Segurança e prazo.** O segredo por endpoint limita o impacto de um vazamento.
  A [estimativa de três sprints](../TRANSCRICAO.md#L268-L276) inclui pelo menos
  dois dias úteis para Sofia revisar a geração de segredos e a assinatura antes
  da implantação.

## Questões em aberto

As seis questões da revisão foram resolvidas. Restam dois temas adiados
para depois da primeira entrega.

### Decisões adiadas

- **Volume de envios.** Que comportamento observado justificaria limitar as
  chamadas por cliente? A equipe decidiu [observar o uso primeiro](../TRANSCRICAO.md#L224-L230).
- **Retenção.** Quando arquivar os eventos entregues? A sugestão de
  [cerca de 30 dias](../TRANSCRICAO.md#L54-L56) ficou fora desta fase.

Os [alertas por e-mail e o painel visual](../TRANSCRICAO.md#L218-L236) também
ficaram fora da primeira entrega. A gestão dos webhooks será feita pela API.

### Alternativas para as decisões adiadas

#### 7. Volume de envios *(adiado)*

| Alternativa | Ponto forte | Ponto fraco |
| --- | --- | --- |
| Limitar por cliente se picos recorrentes atrasarem outros clientes. | Evita que um cliente monopolize o worker. | Pode atrasar envios para receptores capazes de absorver o pico. |
| Reduzir a taxa por destino após respostas `429` ou timeouts recorrentes. | Ajusta a carga à capacidade observada do receptor. | Um destino rápido com alto volume ainda pode atrasar os demais. |

#### 8. Retenção *(adiada)*

As opções tratam do arquivamento de eventos entregues. O histórico
das [últimas 100 entregas por endpoint](../TRANSCRICAO.md#L202) deve continuar consultável.

| Alternativa | Ponto forte | Ponto fraco |
| --- | --- | --- |
| Arquivar após prazo fixo, como os 30 dias sugeridos. | A data de arquivamento é previsível. | Em baixo volume, consultar 100 entregas pode exigir acesso ao arquivo. |
| Arquivar as entregas anteriores às 100 mais recentes por endpoint. | A consulta usa apenas a base ativa. | Registros de destinos inativos podem permanecer indefinidamente. |

## Decisões relacionadas

| Registro aceito | Decisão |
| --- | --- |
| [ADR-001 · Outbox transacional](adrs/0001-outbox-transacional-no-mysql.md) | Confirmar a mudança e a publicação no mesmo commit MySQL. |
| [ADR-002 · Worker independente](adrs/0002-worker-separado-com-polling.md) | Consultar a cada dois segundos os eventos elegíveis, sem bloquear os seguintes durante a espera de um retry. |
| [ADR-003 · Retry e DLQ](adrs/0003-retry-com-backoff-e-dlq.md) | Só `2xx` confirma a entrega. Até seis envios automáticos e um retry manual extra após 3 h. DLQ na sexta falha automática ou na remoção do endpoint. |
| [ADR-004 · Assinatura](adrs/0004-hmac-sha256-por-endpoint.md) | Usar HMAC-SHA256 por endpoint, assinatura dupla por 24 h na troca planejada e revogação imediata em incidente. |
| [ADR-005 · Entrega at-least-once](adrs/0005-entrega-at-least-once.md) | Preservar o UUID em retries e replay. Deduplicar por evento e evitar regressões por cliente e pedido. |
| [ADR-006 · Módulo de webhooks](adrs/0006-modulo-de-webhooks.md) | Reaproveitar a estrutura modular e os padrões do OMS. |
| [ADR-007 · Autorização](adrs/0007-autorizacao-e-replay-administrativo.md) | Vincular cada conta a um único tenant, reservar a atribuição de papéis à Segurança e exigir `ADMIN` para rotação emergencial, retry manual e replay. |
| [ADR-008 · Snapshot do evento](adrs/0008-snapshot-do-evento.md) | Preservar o evento, usar a URL vigente, pausar se inativo e mover pendências à DLQ se removido. |
