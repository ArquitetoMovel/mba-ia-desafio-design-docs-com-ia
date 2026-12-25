# Webhooks de mudança de status de pedidos

## 1. Resumo executivo e contexto

Atlas Comercial, MaxDistribuição e Nova Cargo consultam repetidamente
`GET /api/v1/orders` para descobrir o que mudou. Os três clientes B2B
[aceitam receber o aviso em menos de 10 segundos](../TRANSCRICAO.md#L18-L28).
A Atlas sinalizou risco de migração para um concorrente. Para reduzir o custo
das consultas e o tempo de reação, o sistema de gestão de pedidos (OMS)
passará a avisar cada cliente sobre as mudanças de seu interesse.

O cliente cadastra uma URL HTTPS pela API e escolhe os status que quer
acompanhar. Por exemplo, uma integração de logística pode assinar apenas
`SHIPPED` e `DELIVERED`. Quando o pedido passa para `SHIPPED`, o OMS registra
o aviso junto com a mudança e o envia depois, com assinatura verificável.
Se o receptor estiver fora do ar, o pedido continua confirmado e a equipe
pode acompanhar as tentativas e recuperar falhas.

Este PRD adota o escopo da [RFC em revisão](RFC.md). Os oito ADRs registram
as decisões aceitas. O [FDD](FDD.md) identifica as hipóteses técnicas
que a equipe ainda precisa validar.

## 2. Problema e oportunidade

| Problema | Consequência para o cliente | Oportunidade |
| --- | --- | --- |
| **Consultas repetidas** | Para descobrir um envio mais cedo, o cliente precisa consultar a lista com mais frequência, inclusive quando nada mudou. | Avisar somente os destinos que assinam o novo status. Manter a consulta de detalhes sob demanda. |
| **Mudanças rápidas** | Entre duas consultas, o pedido pode passar de pago a enviado. O estado atual sozinho não descreve as etapas intermediárias. | Preservar o estado anterior, o novo e a hora de cada mudança assinada. |
| **Receptor indisponível** | Esperar pela integração pode atrasar a operação de pedidos. Perder o aviso exige reconciliação manual. | Registrar o compromisso de entrega junto com o pedido e recuperar falhas de forma assíncrona. |
| **Confirmação perdida** | O receptor pode registrar o pagamento e receber o mesmo aviso de novo. | Identificar e assinar cada evento, permitir a deduplicação e mostrar o resultado das tentativas. |

## 3. Público-alvo e cenários de uso

**Responsável pela integração do cliente B2B**
- Configura destinos e filtros em nome de um cliente autorizado.
- Planeja a troca do segredo sem interromper a integração e investiga entregas pelo histórico.
- Consulta `GET /api/v1/orders/:id` quando precisa de itens ou do estado atual.

**Equipe que mantém o sistema receptor**
- Usa o aviso de expedição para atualizar o acompanhamento do pedido.
- Verifica a assinatura antes de aceitar a mensagem.
- Reconhece um aviso repetido sem executar duas vezes a mesma ação.

**Administrador do OMS**
- Em caso de vazamento, revoga as chaves do endpoint e coordena a atualização com o receptor.
- Solicita uma tentativa extra quando o destino volta durante a espera.
- Investiga falhas que esgotaram as tentativas automáticas.
- Solicita o reenvio depois que o destino se recupera.
- Presta contas de quem autorizou cada reprocessamento.

### Perfil de uso

As equipes integram sistemas por API. Em um incidente, precisam distinguir
o pedido, o cadastro de destino e o evento. Um mesmo pedido pode gerar
vários eventos, e um evento pode exigir várias tentativas de entrega.

## 4. Objetivos e métricas de sucesso

| Objetivo | Métrica e meta | Como verificar |
| --- | --- | --- |
| **Reduzir** o tempo de descoberta | Menos de **10 s** do commit à primeira chegada ao receptor saudável no fluxo normal. | Sincronizar relógios e correlacionar pelo UUID. Reportar p95, p99, máximo e eventos sem chegada separadamente. Uma ausência não conta como sucesso. |
| **Preservar** a consistência do pedido | 0 notificações devidas ausentes após confirmação e 0 eventos de transações revertidas. | Comparar transições e destinos elegíveis com os avisos persistidos, inclusive sob falha de gravação. |
| **Isolar** os clientes | 0 leituras, alterações ou entregas cruzadas nos testes com 2 clientes. | Alternar usuários, identificadores e filtros. Conferir também histórico e rotação. |
| **Evitar** efeitos duplicados | 1 efeito para 2 recebimentos do mesmo evento no receptor de referência. | Simular perda da primeira resposta e deduplicar pelo identificador do evento. |
| **Recuperar** falhas com rastreabilidade | 100% das pendências encerradas por esgotamento ou remoção ficam registradas na DLQ e 100% das solicitações aceitas de retry manual e replay identificam o administrador. | Conciliar falhas finais, registros da fila de falhas e auditoria no ensaio de recuperação. |

A meta de tempo vem dos clientes. As demais medidas traduzem as garantias
em verificações de aceite. Para avaliar a redução das consultas, comparar
chamadas de listagem por pedido antes e depois da adesão de cada cliente.
A reunião não fixou uma meta percentual de redução nem um percentil contratual.

## 5. Histórias de usuário

### F01. Mudança de status e estoque

- Como operador, quero confirmar o pagamento e consultar o histórico para verificar a mudança e o débito de estoque.
- Como operador, quero cancelar um pedido já pago antes da expedição para repor as unidades reservadas.

### F02. Gestão de endpoints e filtros

- Como responsável pela integração, quero cadastrar um destino para expedições e entregas e outro para pagamentos.
- Como operador autorizado, quero listar, editar, desativar ou remover um cadastro sem alterar os demais.

### F03. Rotação de segredo

- Como responsável pela integração, quero planejar a troca da credencial e ter 24 h para migrar o receptor.
- Como administrador do tenant, quero revogar imediatamente as chaves comprometidas de um endpoint sem afetar os demais.

### F04. Publicação e registro da transição

- Como integrador, quero receber o aviso de pagamento com os dados da época mesmo que o pedido já tenha sido enviado.
- Como operador, quero saber se a mudança falhou antes de assumir que os avisos foram registrados.

### F05. Entrega assinada

- Como mantenedor do receptor, quero conferir o destino, a assinatura e o UUID antes de aplicar a mudança uma única vez.
- Como integrador, quero identificar a qual pedido pertence um pagamento tardio para preservar o estado mais recente de cada pedido.

### F06. Retentativas e fila de falhas

- Como integrador, quero que o OMS tente novamente após uma indisponibilidade temporária e preserve o aviso se a falha persistir.
- Como administrador do tenant, quero solicitar uma tentativa extra quando o receptor voltar após 3 h para evitar esperar pelo próximo envio automático.

### F07. Histórico de entregas

- Como operador autorizado, quero consultar o conteúdo enviado, a resposta e a duração para descobrir por que o receptor não atualizou o pedido.

### F08. Replay administrativo

- Como administrador, quero recolocar uma falha na fila após a recuperação do destino e deixar registrada a minha intervenção.

## 6. Funcionalidades e requisitos

### Escopo incluído e requisitos funcionais

A primeira entrega inclui somente notificações de saída de
`order.status_changed`. A mudança de status já existe no OMS. Os requisitos
de webhooks a seguir descrevem o comportamento a implementar.
As [oito operações de API](FDD.md#62-gestão-histórico-retry-manual-e-replay) usam a base `/api/v1` e JWT
de usuário. Os caminhos de histórico e replay vêm da [reunião](../TRANSCRICAO.md#L184-L216).
A [revisão da RFC](RFC.md#janela-de-recuperação-e-retry-manual) acrescentou
o retry manual e definiu a [rota de troca de segredo](RFC.md#rotação-planejada-e-emergencial).
Os demais caminhos e exemplos de resposta do FDD são propostas.

**Acesso por cliente.** Conforme a [decisão de autorização da RFC](RFC.md#autorização-por-tenant),
cada conta de usuário exige vínculo explícito com um único cliente (tenant).
Uma pessoa que atende dois tenants precisa de duas contas distintas.
Somente a equipe de Segurança atribui os papéis `OPERATOR` e `ADMIN`.
Ambos permitem gerir endpoints, consultar entregas e realizar a rotação
planejada no próprio tenant. A rotação emergencial, o retry manual e o replay
exigem `ADMIN`. Sem vínculo ou fora desse tenant, negar as oito operações.

### F01. Mudança de status e estoque

**Fornece**
- Pedido, cliente, número, total em centavos, status de origem e destino na transação (F04).

**Capacidades**

- **RF01** — Preservar o [fluxo do OMS](../src/modules/orders/order.status.ts) em
  `PATCH /api/v1/orders/:id/status`. A sequência é `PENDING → PAID → PROCESSING → SHIPPED → DELIVERED`.
  Os três primeiros estados admitem `CANCELLED`. Pagamento debita o estoque.
  Cancelamento a partir de `PAID` ou `PROCESSING` repõe as unidades.

**Experiência** — O operador informa `toStatus` e recebe o pedido atualizado
com o histórico. O envio externo não altera essa resposta.

**Tratamento de erros** — Pedido inexistente retorna 404. Mudança repetida ou
inválida retorna 409 `INVALID_STATUS_TRANSITION`. Estoque insuficiente retorna
422 `INSUFFICIENT_STOCK`. Nenhum desses casos registra uma nova transição.

### F02. Gestão de endpoints e filtros

**Fornece**
- Identificador do endpoint, cliente responsável e segredo inicial protegido (F03).
- Identificador do endpoint e cliente responsável (F07).
- Cliente, identificador do endpoint, indicador de atividade e status assinados (F04).
- Identificador do endpoint, tenant, estado do cadastro e URL HTTPS vigente (F05).
- Identificador do endpoint, tenant, estado do cadastro e instante da remoção (F06).
- Identificador do endpoint, tenant e estado do cadastro (F08).

**Capacidades**

- **RF02** — Permitir que usuários autenticados com papel `OPERATOR` ou `ADMIN` cadastrem por `POST`
  uma URL HTTPS e uma lista de status de destino. Informar `customer_id` no
  caminho ou corpo. O OMS gera e devolve um segredo exclusivo por endpoint.
- **RF03** — Listar por `GET` as configurações do cliente autorizado, com
  identificação, URL, atividade e filtros, sem revelar os segredos.
- **RF04** — Permitir editar URL, filtros e atividade por `PATCH`. Aplicar
  filtros apenas a novas publicações. Usar a URL HTTPS vigente também para
  avisos anteriores. Desativar o endpoint suspende envios e novas publicações
  para ele. A reativação retoma automaticamente as pendências elegíveis,
  sem gerar avisos retroativos.
- **RF05** — Remover por `DELETE` o endpoint indicado. Excluí-lo das próximas
  publicações e mover suas pendências para a DLQ, inclusive as pausadas.
  Preservar o histórico e o vínculo dos eventos com o cadastro original.

**Experiência** — O integrador guarda o segredo recebido na criação e confere
na listagem se o destino de logística assina `SHIPPED` e `DELIVERED`. Pode
pausá-lo e reativá-lo sem alterar o destino de pagamentos.

**Tratamento de erros** — Sem JWT válido, retornar 401. Recusar URL HTTP
na criação e na edição com indicação de que HTTPS é obrigatório. Rejeitar
status desconhecido sem salvar alterações. Impedir acesso aos dados de outro cliente.

### F03. Rotação de segredo

**Consome**
- F02 — Identificador do endpoint, cliente responsável e segredo inicial protegido.

**Fornece**
- Credenciais válidas do endpoint e expiração do segredo anterior (F05).

**Capacidades**

- **RF06** — Permitir a troca do segredo de um único endpoint por
  `POST /api/v1/webhooks/:id/rotate-secret`. Devolver o novo segredo
  ao solicitante autorizado por HTTPS. Auditar ator, tenant, endpoint,
  modalidade, instante e requisição sem registrar segredos ou assinaturas.
  - **Planejada.** Sem corpo, manter as duas chaves válidas por
    [24 horas](../TRANSCRICAO.md#L126-L134). Depois, somente a nova vale.
  - **Emergencial.** Com `{"mode":"emergency"}`, exigir `ADMIN` e revogar
    imediatamente todas as chaves anteriores do endpoint, mesmo durante
    uma troca planejada.

**Experiência** — Na troca planejada, o cliente migra o receptor dentro da
janela. Em incidente, o cliente desabilita imediatamente a validação com as
chaves anteriores e instala a nova. A proteção depende da revogação também
no receptor.

**Tratamento de erros** — Recusar token inválido, cadastro inexistente,
modalidade inválida ou acesso indevido sem emitir ou alterar credenciais.
Se o receptor rejeitar entregas durante a atualização, aplicar as regras
de retry, DLQ e replay. Cada nova tentativa usa apenas as chaves vigentes.

### F04. Publicação e registro da transição

**Consome**
- F01 — Pedido, cliente, número, total em centavos, status de origem e destino na transação.
- F02 — Cliente, identificador do endpoint, indicador de atividade e status assinados.

**Fornece**
- Evento pendente com UUID, endpoint, instante de criação e corpo original (F05).

**Capacidades**

- **RF07** — Selecionar na mudança de status os endpoints ativos do cliente
  do pedido inscritos no novo status. Sem interessados, confirmar a mudança
  sem publicar. Registrar todas as notificações devidas na mesma transação
  do pedido, do histórico e do estoque.
- **RF08** — Gravar na fila persistente (outbox) o JSON da transição no
  momento em que ocorre. Preservar o conteúdo nas retentativas automáticas,
  no retry manual e no replay da DLQ, inclusive se o pedido mudar novamente ou for excluído após cancelamento.

| Dados do [evento](FDD.md#63-notificação-de-saída) | Significado |
| --- | --- |
| `event_id`, `event_type`, `timestamp` | UUID do evento, valor `order.status_changed` e instante da ocorrência em ISO 8601. |
| `order_id`, `order_number`, `customer_id` | Identificação do pedido e do cliente. |
| `from_status`, `to_status`, `total_cents` | Transição efetiva e total em centavos inteiros, sem a lista de itens. |

**Experiência** — Se o cliente assina apenas `PAID` e `SHIPPED`, recebe dois
avisos ao longo do fluxo até a expedição. O segundo registra
`PROCESSING → SHIPPED`, mesmo que o primeiro ainda aguarde envio.

**Tratamento de erros** — Falha ao consultar os assinantes ou gravar qualquer
aviso devido reverte a transação inteira. Se o conteúdo exceder 64 KB,
sinalizar erro sem truncar nem enviar. O FDD propõe verificar o tamanho
antes da gravação e reverter a mudança nesse caso.

### F05. Entrega assinada

**Consome**
- F02 — Identificador do endpoint, tenant, estado do cadastro e URL HTTPS vigente.
- F03 — Credenciais válidas do endpoint e expiração do segredo anterior.
- F04 — Evento pendente com UUID, endpoint, instante de criação e corpo original.

**Fornece**
- Evento, endpoint, corpo original, número da tentativa, resultado, motivo e horário da falha (F06).
- Evento, endpoint, horário, conteúdo enviado, resultado, resposta e duração da tentativa (F07).

**Capacidades**

- **RF09** — Após o commit, um único processo independente da API (worker)
  consulta a outbox a cada 2 s. Processa pequenos lotes de pendências
  elegíveis, as mais antigas primeiro, em ordem por pedido no fluxo normal.
  Enviar `PROCESSING` assim que elegível, mesmo com `PAID` em espera para
  o mesmo pedido e destino. Manter os retries e o replay de `PAID`.
  Antes de cada envio, aplicar a [questão 6 da RFC](RFC.md#mudanças-no-destino)
  ao cadastro original do tenant, inclusive no retry manual e no replay.
- **RF10** — Enviar o JSON por HTTPS. Incluir `Content-Type: application/json`,
  `X-Webhook-Id` com o cadastro, `X-Event-Id` igual a `event_id`,
  `X-Timestamp` com a hora do envio e `X-Signature` com um HMAC-SHA256
  dos bytes exatos do corpo por chave válida daquele endpoint. Enviar
  `v1=<nova>,v1=<anterior>` durante a rotação planejada e `v1=<atual>`
  nos demais casos. Basta uma assinatura válida com uma chave vigente.
- **RF11** — Admitir repetições (*at-least-once*). Manter o UUID e o corpo
  nos envios automáticos, no retry manual e no replay. Cada nova transição
  tem um UUID de evento distinto para o destino e conserva a identificação
  do cliente e do pedido.

**Experiência** — O receptor identifica o cadastro, valida o corpo bruto,
confere os identificadores e consulta os eventos já processados. Se o UUID
já produziu efeito, confirma o recebimento sem repetir a ação. O horário
de envio fica fora da assinatura e sozinho não comprova a atualidade do aviso.

Conforme a [questão 4 da RFC](RFC.md#ordem-de-envio-e-identidade-do-evento),
o receptor acompanha o estado de cada par `(customer_id, order_id)`. Ao receber
`PAID` depois de `PROCESSING`, registra o pagamento uma única vez e responde
`2xx` sem regredir o pedido, mesmo se o UUID ainda for desconhecido.

**Tratamento de erros** — Sem segredo utilizável, bloquear o envio. Se o corpo
for adulterado, o receptor deve rejeitá-lo. Se faltar resposta após 10 s,
registrar falha. Nenhum desses casos desfaz a mudança já confirmada.

### F06. Retentativas e fila de falhas

**Consome**
- F02 — Identificador do endpoint, tenant, estado do cadastro e instante da remoção.
- F05 — Evento, endpoint, corpo original, número da tentativa, resultado, motivo e horário da falha.

**Fornece**
- Entrada da fila de falhas com identificador, evento, endpoint, corpo, motivo e horário (F08).

**Capacidades**

- **RF12** — Considerar a entrega bem-sucedida somente quando o receptor responder com
  um código final `2xx` (200 a 299). Qualquer outra resposta final ou
  timeout de 10 s conta como falha. Não seguir redirecionamentos. Após
  cada uma das cinco primeiras falhas automáticas, aguardar, respectivamente,
  1 min, 5 min, 30 min, 2 h e 12 h. As esperas somam 14 h 36 min.
  Durante a pausa, preservar contadores e agendamentos. Ao reativar,
  liberar os envios vencidos e manter as esperas futuras.
- **RF13** — Na sexta falha automática ou na remoção do endpoint, preservar
  evento, conteúdo, motivo e horário na fila de falhas definitivas (DLQ).
  A remoção encerra as pendências mesmo sem tentativa anterior e não conta
  como falha HTTP.
- **RF17** — A partir de 3 h da primeira falha, permitir a um `ADMIN` do tenant
  solicitar **um retry manual por evento** que aguarda retentativa futura,
  via `POST /api/v1/admin/webhooks/events/:event_id/retry`. Auditar a solicitação.
  O worker reutiliza o UUID e o corpo. Essa tentativa extra não consome
  o saldo automático. O sucesso cancela os envios restantes. A falha mantém
  o horário original do próximo envio automático.

**Experiência** — Se o receptor voltar após 3 h, o administrador pode usar
o UUID do histórico para pedir um novo envio sem esperar as 11 h 36 min
restantes no cronograma nominal. A resposta `202` confirma o agendamento.
O resultado da tentativa fica disponível no histórico.

**Tratamento de erros** — Recusar pedidos antecipados ou repetidos e eventos
em processamento, entregues ou na DLQ. Uma resposta perdida pode gerar nova
entrega com a mesma identidade. Se a gravação da falha definitiva falhar,
preservar o evento para recuperação.

### F07. Histórico de entregas

**Consome**
- F02 — Identificador do endpoint e cliente responsável.
- F05 — Evento, endpoint, horário, conteúdo enviado, resultado, resposta e duração da tentativa.

**Capacidades**

- **RF14** — Exibir em `GET /api/v1/webhooks/:id/deliveries` as últimas
  100 entregas do endpoint autorizado, com sucesso ou falha, conteúdo,
  resposta e tempo de resposta. O FDD propõe uma linha por tentativa,
  da mais recente à mais antiga.

**Experiência** — O operador localiza o aviso pelo evento, compara o resultado
com o registro do receptor e distingue uma resposta de erro de uma chamada
sem resposta. O limite da consulta não determina por quanto tempo guardar os dados.

**Tratamento de erros** — Recusar consulta sem JWT, impedir leitura de outro
cliente e informar quando o cadastro não existir. Um endpoint sem entregas
tem histórico vazio. O histórico não deve expor credenciais.

### F08. Replay administrativo

**Consome**
- F02 — Identificador do endpoint, tenant e estado do cadastro.
- F06 — Entrada da fila de falhas com identificador, evento, endpoint, corpo, motivo e horário.

**Capacidades**

- **RF15** — Restringir `POST /api/v1/admin/webhooks/dead-letter/:id/replay`
  a `ADMIN` do tenant da entrada. Recolocar o evento como pendente na outbox
  com o mesmo `event_id` e corpo original para envio pelo worker.
  Se o endpoint estiver inativo, aguardar a reativação para enviar.
  Se tiver sido removido, manter a entrada na DLQ sem redirecionar o evento.
- **RF16** — Registrar a identidade do administrador associada à entrada
  reprocessada. Distinguir o registro da intervenção do histórico de entregas.

**Experiência** — Após conferir a falha e a recuperação do destino, o
administrador solicita o replay. A resposta confirma a recolocação na fila.
O resultado do novo envio só fica disponível após a tentativa do worker.

**Tratamento de erros** — Sem autenticação, retornar 401. Para `OPERATOR`,
retornar 403. Uma entrada inexistente não gera pendência. Se a auditoria
falhar, o FDD propõe reverter a recolocação.

### Requisitos não funcionais

| ID | Atributo | Condição de aceite |
| --- | --- | --- |
| RNF01 | Latência | Primeira chegada em menos de 10 s no fluxo normal. Medir separadamente espera na fila e tempo de chamada. |
| RNF02 | Isolamento de falhas | Zero chamadas externas dentro da transação de pedidos. Reiniciar a API não interrompe o worker. Timeout de 10 s por tentativa. |
| RNF03 | Integridade | Corpo de até 64 KB, sem truncamento. As retentativas automáticas, o retry manual e o replay conservam os bytes da ocorrência e o UUID. |
| RNF04 | Confidencialidade | HTTPS obrigatório e segredo por endpoint. Não expor segredos em listagens, edição, histórico, auditoria ou logs. Isolar os dados por cliente. |
| RNF05 | Compatibilidade e operação | Preservar o contrato de pedidos. Usar erros de domínio com prefixo `WEBHOOK_` e registrar o resultado de cada tentativa sem expor o conteúdo sensível. |

### Decisões e principais trade-offs

| Decisão aceita | Benefício e custo |
| --- | --- |
| [ADR-001](adrs/0001-outbox-transacional-no-mysql.md) · Outbox no MySQL | O pedido e as notificações são confirmados juntos. A seleção e a gravação aumentam o trabalho na transação. |
| [ADR-002](adrs/0002-worker-separado-com-polling.md) · Worker independente | O envio continua durante reinícios da API. Consultas a cada 2 s consomem recursos e a fila pode crescer. |
| [ADR-003](adrs/0003-retry-com-backoff-e-dlq.md) · Recuperação limitada | Falhas transitórias têm nova chance. Indisponibilidades prolongadas exigem intervenção. |
| [ADR-004](adrs/0004-hmac-sha256-por-endpoint.md) · Segredo por destino | Uma credencial comprometida afeta um cadastro. A assinatura dupla facilita a migração planejada. A revogação emergencial pode interromper entregas até o receptor instalar a nova chave. |
| [ADR-005](adrs/0005-entrega-at-least-once.md) · Entrega com repetição | É possível recuperar uma confirmação perdida. O consumidor precisa deduplicar por evento e evitar regressões por pedido. |
| [ADR-006](adrs/0006-modulo-de-webhooks.md) · Módulo do OMS | Reaproveita validação, erros e logs. O módulo precisa manter compatibilidade com a API existente. |
| [ADR-007](adrs/0007-autorizacao-e-replay-administrativo.md) · Acesso por tenant | Um único tenant por conta simplifica o isolamento. Atender vários clientes exige contas distintas com papéis atribuídos por Segurança. |
| [ADR-008](adrs/0008-snapshot-do-evento.md) · Conteúdo preservado | O aviso continua fiel à transição. Guardar o corpo aumenta o volume de dados persistidos. |

### Riscos e mitigação

As probabilidades são estimativas qualitativas do [FDD](FDD.md#12-riscos-e-mitigação) para revisão.

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Acesso a outro cliente ou replay indevido | Alta | Exposição de pedidos ou reenvio indevido | Validar o vínculo e a concessão de papéis. Testar com dois clientes e auditar cada replay. |
| Troca de URL | Média | O novo receptor recebe eventos anteriores à alteração | Conferir a autorização do receptor para os dados históricos e restringir a edição ao tenant do cadastro. |
| Destino lento ou acúmulo na fila | Alta | Atraso acima de 10 s e pressão sobre o banco de pedidos | Indexar pendências, medir a idade da mais antiga elegível e testar destinos rápidos e lentos juntos. |
| Perda da confirmação | Média | Ação duplicada no sistema do cliente | Manter o UUID e orientar o receptor a verificar eventos processados antes de aplicar a mudança. |
| Gravação parcial ou concorrente | Média | Divergência entre estoque, status e avisos | Compartilhar a transação, simular falha na segunda gravação e testar duas mudanças simultâneas. |
| Vazamento de segredo | Média | Perda de confiança nos avisos do endpoint | Revogar imediatamente as chaves afetadas no OMS e no receptor, instalar o novo segredo e acompanhar as entregas. |

## 7. Fora de escopo

- **Eventos e conteúdo** — Webhooks de entrada, eventos de criação ou exclusão,
  o registro inicial de `PENDING` e o envio de itens do pedido.
- **Canais e interface** — [E-mail em caso de falha e painel visual do cliente](../TRANSCRICAO.md#L218-L236).
  Nesta fase, a gestão e a consulta são feitas pela API.
- **Garantias e infraestrutura** — Entrega exatamente uma vez, ordenação global,
  múltiplos workers, retentativas infinitas, HTTP síncrono na transação,
  Redis Streams e disparo por trigger. Ver [alternativas da RFC](RFC.md#alternativas-consideradas).
- **[Políticas adiadas](RFC.md#decisões-adiadas)** — Limites de envio por cliente dependem do volume
  observado. Arquivamento e retenção ficam para outra fase. A sugestão de
  [30 dias](../TRANSCRICAO.md#L54-L58) não estabelece prazo de retenção.

## 8. Grafo de dependências

### Parte 1. Dependências e prioridades

| # | Funcionalidade | Prioridade | Dependências |
| --- | --- | --- | --- |
| F01 | Mudança de status e estoque | 1 | Nenhuma |
| F02 | Gestão de endpoints e filtros | 1 | Nenhuma |
| F03 | Rotação de segredo | 1 | F02 |
| F04 | Publicação e registro da transição | 1 | F01, F02 |
| F05 | Entrega assinada | 1 | F02, F03, F04 |
| F06 | Retentativas e fila de falhas | 1 | F02, F05 |
| F07 | Histórico de entregas | 2 | F02, F05 |
| F08 | Replay administrativo | 2 | F02, F06 |

**Dependências do OMS e da operação**

- O [serviço de pedidos](../src/modules/orders/order.service.ts#L126-L179)
  fornece a transação de F01. A publicação de F04 precisa ocorrer dentro dela.
  A [migração do esquema MySQL](FDD.md#41-persistência) precede a ativação dos webhooks.
  API e worker usam o mesmo banco e instâncias separadas do Prisma.
- A [autenticação existente](../src/middlewares/auth.middleware.ts) identifica
  o usuário e permite exigir `ADMIN` com `requireRole`. O JWT não fornece
  `customer_id`. Validar o vínculo de acesso e a atribuição de papéis antes
  de liberar as operações afetadas.
- O cliente disponibiliza um receptor HTTPS. Produto prevê publicar
  [orientações de deduplicação](../TRANSCRICAO.md#L146-L158) no portal.
  A [estimativa de três sprints](../TRANSCRICAO.md#L268-L278) inclui pelo
  menos dois dias úteis para Sofia revisar a geração de segredos e as
  assinaturas antes da implantação.

### Parte 3. Ondas de execução

A sequência abaixo é uma proposta derivada das dependências. As ondas indicam
o que pode avançar em paralelo e podem ocupar parte de uma sprint ou várias delas. Na primeira,
F01 já existe e serve de referência para os testes de regressão.

- **Onda 1** — F01, F02
- **Onda 2** — F03, F04
- **Onda 3** — F05
- **Onda 4** — F06, F07
- **Onda 5** — F08

### Parte 4. Legenda de prioridades

- **1 — Essencial** para que o fluxo principal funcione.
- **2 — Importante** para diagnóstico e recuperação. Integra a primeira entrega.
- **3 — Desejável** para melhoria incremental.

### Parte 5. Diagrama de dependências

Cada seta liga um pré-requisito à funcionalidade que depende dele.

```mermaid
graph TD
  F01["F01 · Pedidos"] --> F04["F04 · Publicação"]
  F02["F02 · Endpoints"] --> F03["F03 · Rotação"]
  F02 --> F04
  F02 --> F05["F05 · Entrega"]
  F03 --> F05
  F04 --> F05
  F05 --> F06["F06 · Retentativas"]
  F02 --> F06
  F02 --> F07["F07 · Histórico"]
  F05 --> F07
  F06 --> F08["F08 · Replay"]
  F02 --> F08
```

## 9. Critérios de aceitação

### Estratégia de testes e validação

Usar os [testes de pedidos](../tests/orders.test.ts) e de
[autenticação](../tests/auth.test.ts) como referência para a regressão.
Executar os cenários propostos no [FDD](FDD.md#11-critérios-de-aceite-técnicos) com Vitest,
Supertest, MySQL isolado, relógio controlado para as esperas e receptor
HTTPS de teste para observar chegadas, duplicatas e respostas perdidas.

No ensaio de carga, misturar destinos rápidos e lentos e explorar
[50 mudanças em um minuto](../TRANSCRICAO.md#L224-L230). Comparar a latência
da mudança de status com e sem assinantes, a idade da fila, a vazão e os
timeouts. Esse volume é um cenário de teste. A equipe ainda não definiu uma
vazão mínima. Antes da implantação, confirmar que Segurança concluiu a revisão e buscar
segredos fictícios nos logs, com zero ocorrências esperadas.

### F01. Mudança de status e estoque

- Em `PENDING → PAID`, verificar um débito e uma nova entrada de histórico.
  Em `PAID → CANCELLED` ou `PROCESSING → CANCELLED`, verificar a reposição.
- Repetir o status, tentar `PENDING → SHIPPED` e pagar sem estoque.
  Esperar, respectivamente, 409, 409 e 422, sem alteração dos registros.

### F02. Gestão de endpoints e filtros

- Exercitar criação, listagem, edição e remoção com os dois papéis autorizados.
  Criar dois endpoints e conferir segredos diferentes. Editar um filtro e
  remover o outro cadastro. A listagem deve refletir apenas o restante, sem segredo.
- Sem JWT válido, obter 401 em cada uma das oito operações da API. Recusar
  URL HTTP e status inválido sem gravar. Com dois clientes, impedir acesso
  cruzado mesmo conhecendo o ID do cadastro.
- Com as contas A1 e A2 da mesma pessoa, confirmar que A1 só acessa o
  tenant 1 e A2 só acessa o tenant 2. Negar acesso à conta sem vínculo.
  Verificar que o cadastro público não permite escolher o próprio papel.

### F03. Rotação de segredo

- Executar a rotação planejada com `OPERATOR` e com `ADMIN`. Em 23 h 59 min
  59 s, validar a mesma entrega com cada chave separadamente. Ao completar
  24 h, verificar uma única assinatura válida com a nova chave.
- Durante a janela, solicitar rotação emergencial como `ADMIN` do tenant.
  Verificar a rejeição imediata das duas credenciais anteriores no receptor
  atualizado e o uso exclusivo da nova nos próximos envios, inclusive em
  retry e replay. O segundo endpoint mantém a credencial original.
- Negar a emergência a `OPERATOR` e ambas as modalidades a outro tenant.
  Nenhuma recusa pode alterar ou revelar credenciais. Nas duas modalidades
  aceitas, conferir a auditoria e a ausência de segredos em logs e registros.

### F04. Publicação e registro da transição

- Configurar dois destinos elegíveis, um inativo, um com outro filtro e um de
  outro cliente. Observar exatamente dois avisos devidos. Sem elegíveis,
  confirmar a mudança com zero avisos. Criar ou excluir o pedido não gera aviso.
- Injetar falha na segunda gravação devida em pagamento e cancelamento com
  reposição. Comparar pedido, histórico, estoque e outbox antes e depois.
  Nenhuma alteração pode persistir.
- Verificar os nove campos do evento e a ausência de `items`. Testar o limite
  de 64 KB e um byte acima conforme a unidade aprovada. Acima do limite,
  exigir erro e zero envios, inclusive de conteúdo truncado.

### F05. Entrega assinada

- Com o worker livre, conferir consultas a cada 2 s. Em fluxo normal, medir
  chegada em menos de 10 s no receptor saudável. Reiniciar a API e confirmar
  que o worker continua a processar as pendências.
- Conferir os cinco cabeçalhos e a assinatura dos bytes recebidos. Alterar
  um byte ou usar a chave de outro endpoint e verificar rejeição pelo receptor.
- Perder a resposta após aplicar a mudança. Na repetição automática, observar
  UUID e corpo idênticos, horário de envio atualizado e um único efeito.
- Fazer `PAID` do pedido A falhar antes de chegar ao receptor. Entregar
  `PROCESSING` de A antes do retry. No primeiro `PAID` recebido para A,
  conferir UUID distinto de `PROCESSING`, resposta `2xx` e estado mantido
  em `PROCESSING`. Um `PAID` do pedido B do mesmo cliente só atualiza B.

### F06. Retentativas e fila de falhas

- Desativar o endpoint durante uma espera e avançar o relógio além do
  próximo envio. Verificar zero chamadas e contadores intactos. Reativar
  e conferir a retomada no próximo ciclo elegível. Repetir com um horário
  ainda futuro e verificar que o worker respeita a espera restante.
- Confirmar que `200`, `202` e `204` do receptor encerram os envios.
  Simular `302`, `400`, `401`, `429` e `503` antes de um `204` no sexto
  envio. Conferir as cinco esperas, sem seguir o redirecionamento e sem
  entrada na DLQ. Repetir com `404` persistente e verificar uma única
  entrada na DLQ após a sexta falha automática.
- Simular timeouts de 10 s. Sem intervenção, conferir seis envios automáticos
  nos intervalos de RF12 e, após a sexta falha, conteúdo, motivo e horário
  na DLQ. Não pode haver nova chamada automática sem replay.
- Para o mesmo evento em espera, obter `409` em 2 h 59 min 59 s e `202` ao
  completar 3 h desde a primeira falha. Duas solicitações simultâneas devem
  gerar uma aceitação, um conflito, uma auditoria e um único envio extra.
- Confirmar UUID e corpo idênticos no retry manual. Se houver sucesso,
  avançar o relógio e verificar zero novos envios. Em falha, confirmar a
  sexta tentativa automática no horário original e, se também falhar,
  sete envios ao todo antes da DLQ.
- Verificar `401` sem JWT, `403` para operador, `404` para evento ausente ou
  de outro tenant e `409` para retry já solicitado, evento em processamento,
  entregue ou na DLQ. Nenhuma recusa deve provocar envio.

### F07. Histórico de entregas

- Com 101 entregas para um destino, consultar as 100 mais recentes.
  Conferir conteúdo, resultado, resposta quando houver e duração, inclusive
  em timeout. Para um destino novo, esperar uma coleção vazia.
- Consultar com usuário de outro cliente e verificar que nenhum registro
  é exposto. Verificar também a ausência de segredos na consulta autorizada.

### F08. Replay administrativo

- Solicitar replay como `ADMIN` do tenant correto. Verificar o evento pendente e a auditoria
  vinculada ao administrador e à entrada. Comparar `X-Event-Id`, `event_id`
  e os bytes do corpo com o envio original. O receptor que já registrou
  o pagamento deve responder `2xx` sem aplicar o efeito novamente.
- Solicitar replay como `ADMIN` de outro tenant e verificar zero recolocações.
- Repetir com `OPERATOR` e obter 403. Sem token ou com entrada inexistente,
  observar zero recolocações. Um replay aceito sem identificação do ator
  reprova o teste.

### Integração entre funcionalidades

| Fluxo | Verificação ponta a ponta |
| --- | --- |
| F02 → F03 | Validar a primeira assinatura com o segredo inicial do cadastro. Rotacionar somente a chave do ID selecionado pelo cliente autorizado. |
| F01 → F04 | Comparar pedido, cliente, número, valor e estados do evento com a transição confirmada. Para cada rejeição de F01, observar zero publicações. |
| F02 → F04 | Desativar um cadastro e alterar o filtro de outro. Verificar que a próxima mudança cria avisos somente para os endpoints ativos do cliente inscritos no novo status. |
| F02 → F05 | Trocar a URL entre publicação e envio e antes de um retry. Só a URL vigente recebe o aviso, com o mesmo `X-Webhook-Id`, UUID e corpo. |
| F02 → F06 | Remover o cadastro com avisos novos, em espera e pausados. Verificar uma entrada na DLQ por pendência com motivo e instante da remoção, sem chamada extra. |
| F02 → F08 | Confirmar que um replay aguarda a reativação e usa a URL vigente. Ao recriar um endpoint removido com a mesma URL, verificar que o novo cadastro não recebe o replay anterior. |
| F03 → F05 | Conferir o cabeçalho duplo na troca planejada e o simples após expiração ou emergência. Simular uma rejeição durante a troca e validar o retry com a nova chave, o mesmo UUID e o mesmo corpo. |
| F04 → F05 | Avançar até `SHIPPED` antes do primeiro ciclo de envio, com filtro para `PAID` e `SHIPPED`. Conferir no destino a ordem normal, UUIDs distintos, corpos preservados e origem `PROCESSING` no segundo aviso. |
| F05 → F06 | Interromper a resposta. Correlacionar evento, endpoint, corpo, número e resultado da tentativa com a espera contada desde a falha e o motivo registrado no esgotamento. |
| F02 → F07 | Consultar o histórico pelo ID do cadastro e verificar que o resultado pertence exclusivamente ao destino e cliente autorizados. |
| F05 → F07 | Comparar horário, corpo, resultado, resposta e duração de uma entrega confirmada e de uma tentativa sem resposta com os registros do worker. |
| F06 → F08 | Identificar a entrada pelo evento, destino, motivo e horário. Após replay autorizado, conferir a preservação do UUID, do corpo e do vínculo com o cliente e o pedido, além da auditoria da entrada. |
