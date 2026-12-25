# FDD | Webhooks de mudança de status de pedidos

| Campo | Valor |
| --- | --- |
| Versão | 0.1.0 (em revisão) |
| Data | 2026-12-22 |
| Responsável técnico proposto | Larissa (liderança técnica), conforme a [revisão do desenho prevista com Bruno e Diego](../TRANSCRICAO.md#L292) |
| Referências | [RFC](RFC.md), [reunião técnica](../TRANSCRICAO.md) e ADRs 001 a 008, citados em cada fluxo |

## 1. Contexto e motivação técnica

Hoje os clientes consultam `GET /api/v1/orders` para detectar mudanças.
O OMS já grava o pedido, o histórico e os movimentos de estoque em uma
transação. A nova obrigação de entrega precisa sobreviver a uma queda
da API logo após o commit. Ao mesmo tempo, o tempo de resposta de um
cliente externo deve ficar fora da transação de pedidos.

O [RFC](RFC.md#proposta-técnica) divide esse trabalho entre a API, que
grava o evento em uma fila persistente no MySQL (outbox), e um processo
Node.js independente (worker), que envia o evento ao receptor HTTPS.
A fila de falhas definitivas (DLQ) guarda os eventos que esgotaram as
tentativas automáticas e as pendências de endpoints removidos.

**Como ler o desenho.** Os ADRs documentam as decisões aceitas. A transcrição
complementa os contratos. As **hipóteses** detalham opções de implementação
para revisão. A seção 12 reúne os riscos e as medidas de mitigação.
Os recursos de webhooks descritos aqui ainda serão implementados.

## 2. Objetivos técnicos

- Confirmar todas as notificações devidas junto com a transição ou reverter
  todas as escritas. Fazer zero chamadas externas durante a transação.
- Entregar em **menos de 10 s** no fluxo normal, conforme a
  [expectativa dos clientes](../TRANSCRICAO.md#L18-L28). Medir até a chegada
  ao receptor. O timeout de 10 s por tentativa é um limite distinto.
- Preservar o conteúdo da transição e o UUID em retries e no replay da DLQ.
  A entrega *at-least-once* admite duplicatas e pode exigir replay manual.
- Isolar clientes e assinar cada envio com as chaves vigentes do endpoint.
  Auditar rotações planejadas e emergenciais, retry manual e replay.

## 3. Escopo e exclusões

**Incluído**

- Cadastro, listagem por cliente, edição, remoção, filtros por status de
  destino, rotação de segredo e consulta das entregas pela API.
- Evento de saída `order.status_changed` em `OrderService.changeStatus`,
  persistência, entrega, histórico de tentativas, backoff, retry manual, DLQ e replay.

**Excluído**

- Webhooks de entrada, envio de itens e eventos de criação ou exclusão.
  A criação grava o estado inicial `PENDING` [em outro fluxo](../src/modules/orders/order.service.ts#L49-L124).
- HTTP síncrono em pedidos, Redis Streams, trigger, múltiplos workers,
  ordenação global e processamento *exactly-once* (ver
  [alternativas do RFC](RFC.md#alternativas-consideradas) e [ordenação](../TRANSCRICAO.md#L78-L88)).
- [E-mail, painel visual do cliente e limitação de envios por cliente](../TRANSCRICAO.md#L218-L236).
  A equipe observará o volume antes de definir limites. Arquivamento e retenção
  foram adiados. Os [30 dias sugeridos](../TRANSCRICAO.md#L54-L58) não constituem um prazo aprovado.

## 4. Integração com o sistema existente

Seguir o [ADR-006](adrs/0006-modulo-de-webhooks.md). Criar o módulo
`src/modules/webhooks` com rotas, schemas Zod, controller, service,
repository, publicador e processador de entregas. O processador funciona
sem Express. O controller encaminha exceções a `next(err)`.

| Arquivo existente | Integração prevista |
| --- | --- |
| [src/app.ts](../src/app.ts) | Instanciar repositório, serviço e controller em `buildControllers(prisma)`. Manter a montagem em `/api/v1`. |
| [src/routes/index.ts](../src/routes/index.ts) | Ampliar `Controllers` e registrar as rotas de configuração, histórico e administração em `buildApiRouter`. |
| [src/modules/orders/order.service.ts](../src/modules/orders/order.service.ts#L126-L179) | Aguardar a publicação dentro de `$transaction`, após criar o histórico e antes da releitura do pedido. Preservar o retorno atual. |
| [src/modules/orders/order.status.ts](../src/modules/orders/order.status.ts) | Manter `canTransition`, `shouldDebitStock` e `shouldReplenishStock` como fonte das regras. |
| [prisma/schema.prisma](../prisma/schema.prisma) | Adicionar modelos e índices por migração, reutilizando `Customer`, `OrderStatus` e o padrão de UUID. |
| [src/middlewares/auth.middleware.ts](../src/middlewares/auth.middleware.ts) | Aplicar `authenticate` em todas as rotas novas e `requireRole('ADMIN')` na rotação emergencial, no retry manual e no replay. Obter o ator de `req.user.id`. |
| [src/middlewares/validate.middleware.ts](../src/middlewares/validate.middleware.ts) | Validar parâmetros, consulta e corpo com `validate`. Observar o tratamento de erros Zod da seção 8. |
| [src/shared/errors/app-error.ts](../src/shared/errors/app-error.ts) e [src/middlewares/error.middleware.ts](../src/middlewares/error.middleware.ts) | Usar `AppError` com código de domínio e preservar o envelope central de erro. |
| [src/config/database.ts](../src/config/database.ts) e [src/server.ts](../src/server.ts) | Reutilizar a instância Prisma local a cada processo. Manter o servidor HTTP independente do ciclo de polling. |
| [src/shared/logger/index.ts](../src/shared/logger/index.ts) | Usar Pino nos dois processos e revisar a ocultação dos campos de segredo. |

### 4.1 Persistência

**Hipótese de modelagem.** Os nomes `webhook_outbox` e `webhook_dead_letter`
vêm dos ADRs 001 e 003. A distribuição dos demais campos abaixo permite
consultar o histórico mesmo após um replay. Os nomes são lógicos.

| Registro | Dados e acessos |
| --- | --- |
| Endpoint | UUID, cliente, URL HTTPS, ativo, instante de remoção se aplicável, segredo atual protegido e, durante a troca planejada, segredo anterior protegido e sua expiração. Selecionar por cliente e atividade. |
| Assinatura | Par único de endpoint e status de destino. Consultar no momento da publicação. |
| `webhook_outbox` | UUID `event_id` por destino, `webhook_id`, `order_id`, corpo em bytes, estado, `created_at`, instante da primeira falha (`first_failed_at`), contador automático e `next_attempt_at` (inicialmente igual a `created_at`). Indexar estado e criação para o polling. |
| Tentativa | Evento, endpoint, origem (automática ou manual), instante, número, duração, resultado, resposta sanitizada ou motivo de falha. Indexar endpoint e instante para as últimas entregas. |
| `webhook_dead_letter` | UUID da entrada, evento, endpoint, snapshot, motivo, instante da falha final ou da remoção e referência ao replay, se houver. |
| Retry manual | Uma solicitação persistente por `event_id` (chave única), com estado solicitado, em processamento ou concluído. Preservar o registro após o consumo. |
| Auditoria | Operação, tenant, ator, instante e identificador da requisição. Nas rotações, endpoint e modalidade. No retry e no replay, evento e eventual entrada da DLQ. |

Preservar o snapshot ao excluir um pedido cancelado. O histórico de pedidos
[usa exclusão em cascata](../prisma/schema.prisma#L114-L131), portanto o worker
precisa conseguir entregar sem reler esse histórico. Para endpoints removidos,
preservar a identidade do cadastro, o vínculo ao tenant, as tentativas e a DLQ.
**Hipótese de persistência.** Usar `removed_at` para distinguir remoção
de desativação temporária e excluir os removidos da listagem e da publicação.

## 5. Fluxos detalhados e diagramas

```text
API de pedidos
  PATCH de status → transação MySQL → erro → rollback integral
                                    → commit → pedido atualizado
                                             + pendências devidas
Worker
  pendente → em processamento → sucesso → entregue
                              → falha recuperável → espera → pendente
                              → limite atingido → DLQ

Gestão de endpoints
  pendente ou em espera → desativação → pausa → reativação → seleção por horário
  pendente, em espera ou pausado → remoção → DLQ

API administrativa
  espera automática → retry manual autorizado após 3 h → worker
    sucesso → entregue
    falha → manter o agendamento automático
  DLQ → replay autorizado e auditado → pendente
```

### 5.1 Publicação na outbox

[ADR-001](adrs/0001-outbox-transacional-no-mysql.md) ·
[ADR-008](adrs/0008-snapshot-do-evento.md) ·
[fronteira proposta para o publicador](../TRANSCRICAO.md#L238-L244)

1. `PATCH /api/v1/orders/:id/status` recebe, por exemplo, `{"toStatus":"PAID"}`.
   Carregar o pedido com itens no `tx` e capturar `from = order.status` e
   `to = input.toStatus`. Rejeitar pedido ausente, estado repetido ou transição inválida.
2. Debitar estoque em `PENDING → PAID` ou repor em `PAID → CANCELLED` e
   `PROCESSING → CANCELLED`. Atualizar o pedido e criar `OrderStatusHistory`.
3. Executar `await publishWebhookEvent(tx, order, from, to)`. Usar o mesmo
   `Prisma.TransactionClient` para consultar endpoints ativos de `order.customerId`
   inscritos em `to` e gravar a outbox. Uma consulta sem resultados encerra
   a publicação com sucesso. Uma falha na consulta aborta a transação.
4. **Hipótese de distribuição.** Para cada endpoint elegível, gerar um UUID
   e uma linha pendente. Usar o mesmo instante de ocorrência para a transição
   e os valores explícitos `from` e `to`, pois o objeto lido ainda contém o status
   anterior. Serializar o JSON da seção 6.3 e medir o corpo antes de persistir.
5. Se qualquer gravação devida falhar, propagar a exceção e reverter inclusive
   as linhas já inseridas. Após o commit, a API responde `200` com o pedido
   atualizado. O worker já pode ler os eventos, mesmo se a API cair antes de responder.

**Concorrência (hipótese).** Hoje o update usa apenas o ID. Para duas mudanças
simultâneas do mesmo pedido, condicionar a atualização também ao status lido
(`tx.order.updateMany` com filtro por `id` e `status: from`).
Se nenhuma linha mudar, abortar com conflito e reverter inclusive o movimento
de estoque. Um UUID por evento, sozinho, não impede duas publicações da mesma transição.

### 5.2 Consumo e entrega

[ADR-002](adrs/0002-worker-separado-com-polling.md) ·
[ADR-005](adrs/0005-entrega-at-least-once.md)

1. Um único worker consulta a cada **2 s** um lote pequeno de pendências
   elegíveis, das mais antigas para as mais recentes por `created_at`.
   **Hipótese de desempate.** Para horários iguais, usar uma sequência
   interna crescente de inserção na outbox, sem alterar o JSON do evento.
   O tamanho do lote permanece em avaliação.
2. **Hipótese de reserva.** Restringir a busca aos endpoints ativos e
   não removidos. Selecionar eventos `PENDING` com `next_attempt_at <= agora`
   ou retry manual solicitado. Em transação curta, conferir novamente a
   elegibilidade, reservar o evento como `PROCESSING` e registrar a origem da
   tentativa. Se outra execução já o reservou, ignorar o candidato. Uma
   solicitação manual aceita tem precedência se o horário automático vencer
   antes da reserva. Evitar sobreposição de envios do mesmo pedido.
3. Fora da transação, conferir o destino conforme a seção 5.4 imediatamente
   antes de cada chamada. Assinar o corpo persistido com as chaves vigentes
   conforme a seção 6.3 e enviar à URL HTTPS atual. Interromper a espera
   em **10 s**. A entrega de `PAID`
   conserva o valor do pagamento mesmo se o pedido já estiver em `SHIPPED`.
4. Gravar o resultado no histórico e atualizar a outbox. **Hipótese de atomicidade.**
   Confirmar ambos na mesma transação curta. Em sucesso, marcar `DELIVERED`
   e retirar da seleção. Em falha, seguir a seção 5.3.
5. **Hipótese de recuperação.** Ao reiniciar, após confirmar que a instância
   anterior terminou, tratar tentativas em `PROCESSING` sem desfecho como
   resultado incerto. Registrar a interrupção. Para uma tentativa automática,
   aplicar o limite do ciclo. Para uma manual, manter a solicitação consumida
   e retomar o agendamento automático original.
   Se o destino já processou a chamada, o reenvio poderá ser duplicado.

Conforme a [questão 4 da RFC](RFC.md#ordem-de-envio-e-identidade-do-evento),
a ordem de seleção só considera eventos elegíveis. Se `PAID` estiver em espera,
enviar `PROCESSING` do mesmo pedido e destino assim que elegível. O sucesso
de `PROCESSING` mantém o agendamento, a contagem de tentativas e a possibilidade
de replay de `PAID`. O receptor pode receber os avisos fora de ordem.

### 5.3 Retry, DLQ e replay

O [ADR-003](adrs/0003-retry-com-backoff-e-dlq.md) adota um envio inicial e
cinco retentativas automáticas. O quadro soma apenas as esperas a partir
da primeira falha, sem incluir tempo de rede, processamento ou polling.

| Envio automático | Espera após a falha automática anterior | Espera acumulada |
| --- | --- | --- |
| 1º | Inicial | 0 |
| 2º | 1 min | 1 min |
| 3º | 5 min | 6 min |
| 4º | 30 min | 36 min |
| 5º | 2 h | 2 h 36 min |
| 6º | 12 h | 14 h 36 min |

- **Confirmação HTTP.** Avaliar a resposta final do receptor conforme a
  [questão 3 da RFC](RFC.md#tratamento-de-falhas-http). Qualquer `2xx`
  (200 a 299) marca `DELIVERED`, independentemente do corpo. Registrar
  qualquer outra resposta final como falha, inclusive `3xx`, `4xx` e `5xx`.
  Desabilitar o seguimento de redirecionamentos. Nenhum código HTTP
  envia o evento à DLQ antes da sexta falha automática.
- **Falha automática.** Fixar `first_failed_at` na primeira falha.
  Enquanto restarem tentativas, definir `next_attempt_at` pelo instante da
  falha automática atual mais a espera correspondente. Nesse intervalo, o worker continua enviando
  avisos elegíveis, inclusive os do mesmo pedido.
- **Retry manual.** A partir de `first_failed_at + 3 h`, enquanto o evento
  aguarda uma retentativa futura, aceitar uma única tentativa extra por
  evento. Preservar UUID, corpo, contador automático e `next_attempt_at`.
  O worker assina o mesmo corpo, atualiza `X-Timestamp` e registra o resultado
  como manual. O sucesso marca `DELIVERED` e cancela o agendamento. A falha
  do retry manual devolve o evento a `PENDING` com o horário original. Se esse horário já
  passou, o envio automático fica elegível no próximo ciclo.
- **Sexta falha automática ou remoção do endpoint.** Preservar corpo, causa e horário em
  `webhook_dead_letter`. **Hipótese** de implementação em uma transação
  única que cria a entrada e marca a origem como `DEAD_LETTER`, fora do polling.
  Se a transferência falhar, reverter ambas as escritas.
- **Replay.** Autenticar, exigir `ADMIN`, validar o tenant da entrada e registrar
  quem solicitou a volta à outbox. O envio volta a caber ao worker.
  **Hipótese** de reabertura em uma transação que consome a entrada uma única
  vez, grava a auditoria e reinicia o contador do ciclo, preservando o histórico.
  Reabrir o evento original com o mesmo `event_id`, `webhook_id` e corpo
  em bytes. O ID da entrada da DLQ identifica apenas a falha definitiva.
  O retry manual não reabre a DLQ nem reinicia o ciclo.

### 5.4 Alterações do endpoint

A [questão 6 da RFC](RFC.md#mudanças-no-destino) e o
[ADR-008](adrs/0008-snapshot-do-evento.md) valem para o envio inicial,
retentativas automáticas, retry manual e replay. Consultar o `webhook_id`
original no tenant do evento, inclusive para eventos já reservados pelo worker.

| Estado antes da chamada | Ação |
| --- | --- |
| Ativo | Usar a URL HTTPS vigente, mesmo que a edição seja posterior à publicação. Preservar o UUID e os bytes do evento. |
| Inativo | Deixar o evento pendente, fora da seleção. Preservar `first_failed_at`, `next_attempt_at`, contadores e eventual retry manual solicitado. Não registrar tentativa HTTP. |
| Removido | Transferir cada pendência à DLQ com o motivo proposto `ENDPOINT_REMOVED` e a hora da remoção. Incluir esperas futuras e eventos pausados, sem aguardar o polling de eventos elegíveis. |

Ao reativar, retomar automaticamente as pendências vencidas ou com retry
manual solicitado. As demais aguardam o horário original. A desativação
impede novas publicações e a reativação não recria os avisos desse período.

**Hipótese de concorrência.** Serializar a remoção com a publicação e a
reserva do mesmo cadastro. Na remoção, marcar o cadastro e transferir as
pendências na mesma transação, sem duplicar entradas já encerradas.
Se a configuração mudar após a reserva, revalidá-la antes da chamada.
Uma chamada já iniciada pode terminar. Registrar o resultado real e, se
ainda houver trabalho pendente, aplicar o estado atual do endpoint antes
de reagendar. Uma falha de leitura do cadastro não comprova remoção.

## 6. Contratos públicos

### 6.1 Convenções e autorização

Todos os contratos são do tipo `http_endpoint`. As rotas de gestão usam
a base `/api/v1` e exigem `Authorization: Bearer <JWT>`, omitido nos exemplos
repetidos. Usar `Content-Type: application/json` quando houver corpo.
O [logger HTTP](../src/middlewares/request-logger.middleware.ts)
devolve `X-Request-Id`, recebido ou gerado. O Express aceita JSON de entrada
até `1mb`. A reunião não definiu taxa nem timeout próprios para a API de gestão.

O [ADR-007](adrs/0007-autorizacao-e-replay-administrativo.md) exige vínculo
explícito da conta autenticada com um único tenant. Na criação e na listagem,
comparar esse vínculo com `customer_id`. Nas demais operações, identificar
o cliente do endpoint ou da entrada da DLQ. Negar acesso sem vínculo ou
em caso de divergência. Nem `sub` nem `Order.createdById` comprovam o vínculo.

Somente Segurança atribui `OPERATOR` ou `ADMIN`. Ambos permitem CRUD, histórico
e rotação planejada no próprio tenant. A rotação emergencial, o retry manual
e o replay exigem `requireRole('ADMIN')`.
O [cadastro público](../src/modules/auth/auth.routes.ts#L7-L13) ainda aceita
[ambos os papéis](../src/modules/auth/auth.schemas.ts#L3-L8) e o
[serviço de usuários](../src/modules/users/user.service.ts#L21-L37) repassa o valor.
A implementação deverá impedir que o usuário escolha o próprio papel.

### 6.2 Gestão, histórico, retry manual e replay

A [reunião](../TRANSCRICAO.md#L184-L216) definiu as sete operações originais
e os caminhos de histórico e replay. A [revisão da RFC](RFC.md#janela-de-recuperação-e-retry-manual)
acrescentou o retry manual e definiu a [rota de rotação](RFC.md#rotação-planejada-e-emergencial).
Os demais caminhos, a paginação e os exemplos
de resposta são propostas. Usar UUIDs nos parâmetros de caminho.
As credenciais abaixo são fictícias.

| Método e caminho relativo a `/api/v1` | Resultado |
| --- | --- |
| `POST /customers/:customer_id/webhooks` | 201 com cadastro e segredo gerado |
| `GET /customers/:customer_id/webhooks` | 200 com a página de configurações |
| `PATCH /webhooks/:id` | 200 com a configuração atualizada |
| `POST /webhooks/:id/rotate-secret` | 200 com o novo segredo e a expiração do anterior ou `null` na emergência |
| `GET /webhooks/:id/deliveries` | 200 com o histórico do endpoint |
| `DELETE /webhooks/:id` | 204 sem corpo |
| `POST /admin/webhooks/events/:event_id/retry` | 202 após registrar o pedido de tentativa extra e a auditoria |
| `POST /admin/webhooks/dead-letter/:id/replay` | 202 após recolocação auditada |

#### Criar um endpoint

```http
POST /api/v1/customers/d1486c21-df76-4511-a34a-f61540bd381b/webhooks
Content-Type: application/json

{"url":"https://cliente.example/pedidos","statuses":["PAID","SHIPPED"]}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"id":"b400216c-fd25-43fc-b55d-48ac8a117407","url":"https://cliente.example/pedidos","statuses":["PAID","SHIPPED"],"active":true,"secret":"segredo-ficticio-1"}
```

O OMS gera o segredo exclusivo e o devolve na criação. Validar HTTPS via
Zod. **Hipótese** de cadastro ativo por padrão, com lista não vazia e sem
repetições dos destinos permitidos por [`order.status.ts`](../src/modules/orders/order.status.ts#L3-L14)
(`PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED` e `CANCELLED`).

#### Listar os endpoints de um cliente

```http
GET /api/v1/customers/d1486c21-df76-4511-a34a-f61540bd381b/webhooks?page=1&pageSize=20
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"b400216c-fd25-43fc-b55d-48ac8a117407","url":"https://cliente.example/pedidos","statuses":["PAID","SHIPPED"],"active":true}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1}}
```

Omitir segredos. Usar [`paginated`](../src/shared/http/response.ts) e o
[padrão de pedidos](../src/modules/orders/order.schemas.ts) com `page` a
partir de 1 e `pageSize` de 1 a 100, padrão 20. Lista vazia retorna `data: []`.

#### Editar configuração

```http
PATCH /api/v1/webhooks/b400216c-fd25-43fc-b55d-48ac8a117407
Content-Type: application/json

{"statuses":["PAID","SHIPPED","DELIVERED"]}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"b400216c-fd25-43fc-b55d-48ac8a117407","url":"https://cliente.example/pedidos","statuses":["PAID","SHIPPED","DELIVERED"],"active":true}
```

Aceitar pelo menos um de `url`, `statuses` ou `active`. Substituir a lista
inteira se presente. O novo filtro vale para novas publicações. A URL nova
e o estado de atividade também afetam pendências, conforme a seção 5.4.
A rotação tem operação própria.

#### Rotacionar o segredo

**Troca planejada.** `OPERATOR` ou `ADMIN` do tenant solicita a troca sem
corpo. Neste exemplo, a rotação ocorre às 16 h UTC de 22/12/2026.

```http
POST /api/v1/webhooks/b400216c-fd25-43fc-b55d-48ac8a117407/rotate-secret
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"secret":"segredo-ficticio-2","previous_secret_valid_until":"2026-12-23T16:00:00Z"}
```

O worker assina com as duas chaves até o instante de expiração, exclusivo.
Ao completar 24 h, o OMS e o receptor descartam a chave anterior.

**Troca emergencial.** Somente `ADMIN` do tenant pode encerrar imediatamente
a validade de todas as chaves anteriores do endpoint. O exemplo interrompe
a janela planejada acima.

```http
POST /api/v1/webhooks/b400216c-fd25-43fc-b55d-48ac8a117407/rotate-secret
Authorization: Bearer <JWT_ADMIN>
Content-Type: application/json

{"mode":"emergency"}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"secret":"segredo-ficticio-3","previous_secret_valid_until":null}
```

O valor `null` proposto indica que nenhuma chave anterior continua válida.
O receptor deve rejeitar imediatamente ambas as chaves anteriores e instalar
a nova por canal seguro. A revogação no OMS só interrompe o uso das chaves pelo
emissor. Rejeições durante a atualização seguem a seção 5.3, sem reiniciar
a contagem de tentativas.

Nas duas modalidades, validar a requisição e o acesso antes da mudança.
Recusar modo desconhecido com `400`, JWT inválido com `401`, emergência por
`OPERATOR` com `403` e endpoint inexistente no tenant com `404`. Nenhuma
recusa altera ou revela credenciais. Auditar a troca conforme a seção 9 e
devolver o novo segredo apenas na resposta autenticada por HTTPS.

#### Consultar o histórico de entregas

```http
GET /api/v1/webhooks/b400216c-fd25-43fc-b55d-48ac8a117407/deliveries
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [{
    "sent_at": "2026-12-22T15:00:02Z",
    "attempt": 1,
    "origin": "AUTOMATIC",
    "success": true,
    "duration_ms": 84,
    "response": {"status": 200, "body": {"received": true}},
    "payload": {
      "event_id": "ea2d36bb-70cb-4974-b0e0-aa93f4a54071",
      "event_type": "order.status_changed",
      "timestamp": "2026-12-22T15:00:00Z",
      "order_id": "fe411b39-dcf5-4e0b-b5b1-a7a709d3fc36",
      "order_number": "ORD-000042",
      "from_status": "PENDING",
      "to_status": "PAID",
      "customer_id": "d1486c21-df76-4511-a34a-f61540bd381b",
      "total_cents": 12500
    }
  }]
}
```

Exibir as [últimas 100 entregas](../TRANSCRICAO.md#L202) do endpoint.
**Hipótese** de uma linha por tentativa, mais recentes primeiro, com
`response: null` e código da falha se não houve resposta. Sanitizar a
resposta do destino antes de persistir. O limite de consulta não define retenção.
O campo `origin` distingue `AUTOMATIC` de `MANUAL`. O número `attempt`
conta os envios registrados, inclusive o extra. O cálculo das esperas
usa apenas o contador automático.

#### Remover um endpoint

```http
DELETE /api/v1/webhooks/b400216c-fd25-43fc-b55d-48ac8a117407
```

```http
HTTP/1.1 204 No Content
```

Sem corpo de entrada ou saída. Retirar o endpoint das próximas publicações.
Encaminhar as pendências à DLQ conforme a seção 5.4. Não transferir avisos
a um novo cadastro, mesmo que ele reutilize a URL removida.

#### Solicitar retry manual de um evento em espera

```http
POST /api/v1/admin/webhooks/events/ea2d36bb-70cb-4974-b0e0-aa93f4a54071/retry
Authorization: Bearer <JWT_ADMIN>
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{"event_id":"ea2d36bb-70cb-4974-b0e0-aa93f4a54071","status":"RETRY_REQUESTED"}
```

Usar o `event_id` do histórico de entregas. A requisição não tem corpo.
O estado da resposta descreve a solicitação. A outbox continua `PENDING`
até a reserva pelo worker. Se o cadastro estiver inativo, a solicitação
aceita aguarda reativação sem consumir a tentativa.

| HTTP | Condição |
| --- | --- |
| 401 | JWT ausente, inválido ou expirado. |
| 403 | Usuário sem papel `ADMIN`. |
| 404 | Evento inexistente ou fora do tenant autorizado. |
| 409 | Menos de 3 h desde a primeira falha, ausência de espera futura, retry já solicitado, evento em processamento, entregue ou na DLQ. |
| 202 | Solicitação e auditoria confirmadas. O resultado do envio aparecerá no histórico. |

**Concorrência e persistência.** Após validar o papel, localizar o evento
no tenant autorizado e bloquear a linha durante uma transação curta. Exigir
`PENDING`, primeira falha registrada, `first_failed_at + 3 h <= agora`,
`agora < next_attempt_at` e saldo de tentativas automáticas. Inserir a
solicitação única e a auditoria na mesma transação. Em caso de disputa,
somente uma solicitação recebe `202`. A outra recebe `409`. Se a gravação
falhar, reverter ambas as escritas sem consumir o direito ao retry.
A API não chama o receptor.

#### Solicitar replay de uma entrada da DLQ

```http
POST /api/v1/admin/webhooks/dead-letter/255ba0b1-7515-40e7-9c81-e54709348ccc/replay
Authorization: Bearer <JWT_ADMIN>
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{"dead_letter_id":"255ba0b1-7515-40e7-9c81-e54709348ccc","status":"PENDING"}
```

O ID identifica a falha definitiva. Sem corpo de entrada. Responder após
o commit da recolocação e da auditoria. O `202` confirma o agendamento.
O resultado da entrega será conhecido pelo worker. Sem JWT válido, retornar
`401`. Para `OPERATOR`, retornar `403` antes de consultar a DLQ.
Um replay aceito para endpoint inativo aguarda a reativação. Para cadastro
removido, propõe-se `409` sem consumir a entrada nem recriar a pendência.

### 6.3 Notificação de saída

[ADR-004](adrs/0004-hmac-sha256-por-endpoint.md) ·
[limite de tamanho](../TRANSCRICAO.md#L138-L144) ·
[campos e cabeçalhos](../TRANSCRICAO.md#L254-L266)

**Hipótese de formato.** Fazer `POST` para a URL cadastrada. O exemplo
usa HMAC em hexadecimal minúsculo, horário de envio em ISO 8601 e a chave
fictícia `segredo-ficticio-1` em UTF-8. Para reproduzir a assinatura, usar
o corpo exatamente como abaixo, com quebras LF e sem quebra após a última chave.

```http
POST /pedidos HTTP/1.1
Host: cliente.example
Content-Type: application/json
X-Event-Id: ea2d36bb-70cb-4974-b0e0-aa93f4a54071
X-Webhook-Id: b400216c-fd25-43fc-b55d-48ac8a117407
X-Timestamp: 2026-12-22T15:00:02Z
X-Signature: v1=360d55d2eff8f69998bb7e0f17bc9926320c7c5b1efd4adf2f1c51dd557130be

{
  "event_id": "ea2d36bb-70cb-4974-b0e0-aa93f4a54071",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-22T15:00:00Z",
  "order_id": "fe411b39-dcf5-4e0b-b5b1-a7a709d3fc36",
  "order_number": "ORD-000042",
  "from_status": "PENDING",
  "to_status": "PAID",
  "customer_id": "d1486c21-df76-4511-a34a-f61540bd381b",
  "total_cents": 12500
}
```

**Assinaturas do mesmo corpo em reentregas.** Com as chaves fictícias da
seção 6.2, durante a janela planejada o cabeçalho contém primeiro a assinatura
da chave 2 e depois a da chave 1.

```http
X-Signature: v1=dcfc093cb0b0bd2b05f57e03de2ac35185bc278a45a9b077525c12387f8b3913,v1=360d55d2eff8f69998bb7e0f17bc9926320c7c5b1efd4adf2f1c51dd557130be
```

Se a troca emergencial interromper a janela, usar apenas a chave 3 em
qualquer envio posterior, inclusive retry e replay.

```http
X-Signature: v1=729377f1345b09b4ca6623daeca6c98d7195305db5986426ed2a1a6064943413
```

**Confirmação pelo receptor.** Um `202` do receptor também confirma
a entrega. Já o `202` da API administrativa confirma apenas o agendamento
do retry ou replay.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"received":true}
```

- `X-Event-Id` coincide com `event_id`. `X-Webhook-Id` seleciona o cadastro.
  `order_id`, `order_number` e `customer_id` identificam pedido e cliente.
  `from_status` e `to_status` registram a mudança. `total_cents` é inteiro
  em centavos. Detalhes atuais ficam em `GET /api/v1/orders/:id`.
- `timestamp` registra a ocorrência. `X-Timestamp` muda a cada envio e fica
  fora do HMAC. Sozinho, esse cabeçalho não comprova a atualidade da mensagem.
- Separar os valores `v1=` de `X-Signature` por vírgula, preservando todas
  as ocorrências. Calcular o HMAC-SHA256 apenas sobre o corpo bruto recebido.
  Aceitar se pelo menos uma assinatura corresponder a uma chave vigente
  do endpoint. Rejeitar a mensagem antes de aplicar efeitos se nenhuma
  corresponder. Conferir a igualdade dos IDs do corpo
  e do cabeçalho e deduplicar por evento antes de aplicar efeitos. Confirmar
  uma repetição já processada sem repetir o efeito.
- Para cada evento novo, validar o cliente do endpoint e localizar o pedido
  por `(customer_id, order_id)`. Comparar `from_status` e `to_status` com
  o estado local segundo as [transições do OMS](../src/modules/orders/order.status.ts#L3-L10).
  O filtro pode omitir etapas intermediárias. Se o pedido já avançou para
  `PROCESSING`, registrar um `PAID` tardio uma única vez, manter o estado
  e responder `2xx`. Nem a ordem dos UUIDs nem `X-Timestamp` indicam qual
  transição ocorreu primeiro.
- O limite de saída é **64 KB**. Acima dele, sinalizar erro sem truncar ou
  transmitir. **Hipótese de medição** de 65.536 bytes em UTF-8 antes da
  inserção, com rollback da transição se o evento devido não couber.

## 7. Configuração e opções

- **Ambiente local.** Partir de [`.env.example`](../.env.example), configurar
  `DATABASE_URL` e `SHADOW_DATABASE_URL` e iniciar `docker compose up -d mysql`.
  Aguardar o [healthcheck do MySQL](../docker-compose.yml), aplicar a migração
  com `npm run db:migrate` e iniciar a API com `npm run dev`.
- **Processos.** O [ponto de entrada proposto](../TRANSCRICAO.md#L68-L78)
  é `src/worker.ts`, com o futuro comando `npm run worker`. Usar a mesma
  `DATABASE_URL` da API, com um `PrismaClient` e pool próprios. Dimensionar
  o total de conexões dos dois processos em teste de carga.
- **Inicialização.** [`env.ts`](../src/config/env.ts) encerra o processo
  se a configuração for inválida. Exige `DATABASE_URL` não vazia e
  `JWT_SECRET` com pelo menos 16 caracteres. O padrão de `LOG_LEVEL` é `info`.
  Importar a configuração atual também exige o segredo JWT no worker.
  **Hipótese** de separar a validação da API para dispensar essa credencial
  no consumidor. Nunca usar o segredo JWT para assinar notificações.
- **Parâmetros de entrega.** Polling de 2 s, timeout de 10 s por envio,
  teto de 64 KB e sobreposição planejada de 24 h. Não há variáveis de
  ambiente de webhooks hoje. **Hipótese** de verificar na inicialização
  se o lote é positivo e se há exatamente uma espera por retentativa.
- **Rede e segredos.** HTTPS obrigatório no destino. A reunião não fixou
  mTLS, tamanho dos pools ou mecanismo de proteção das chaves em repouso.
  O worker precisa recuperar o segredo para assinar. Submeter o mecanismo
  de armazenamento, a geração e a rotação à revisão de Segurança.

## 8. Erros, exceções e fallback

### 8.1 Matriz de erros previstos

O prefixo `WEBHOOK_` vale para erros próprios do módulo. A
[reunião](../TRANSCRICAO.md#L168-L180) exemplificou os três primeiros
códigos. **Hipótese** para os demais códigos, mapeamentos HTTP e ações
operacionais complementares. As falhas do worker não geram uma segunda
resposta à requisição de pedidos.

| Código | Condição | Resposta ou tratamento |
| --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | Cadastro inexistente | API 404, sem alteração. |
| `WEBHOOK_INVALID_URL` | URL inválida ou sem HTTPS | API 400, recusar criação ou edição. |
| `WEBHOOK_SECRET_REQUIRED` | Worker sem segredo utilizável | Bloquear o envio, registrar falha, aplicar o teto de retry e alertar a operação. |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | Snapshot acima do teto | API 500 por geração interna inválida, reverter a transição. |
| `WEBHOOK_OUTBOX_FAILED` | Falha ao selecionar destinos ou gravar evento | API 500, rollback integral. Ocultar detalhes do banco. |
| `WEBHOOK_DELIVERY_TIMEOUT` | Sem confirmação em 10 s | Seguir a seção 5.3 conforme a origem automática ou manual. |
| `WEBHOOK_DELIVERY_FAILED` | Falha de transporte ou resposta final fora de `2xx` | Registrar motivo e código HTTP, quando houver. Aplicar a janela da seção 5.3 nos envios automáticos e preservar o agendamento se o retry manual falhar. |
| `WEBHOOK_EVENT_NOT_FOUND` | Evento ausente no tenant autorizado | API 404, sem expor outro tenant. |
| `WEBHOOK_RETRY_CONFLICT` | Retry manual inelegível ou já solicitado | API 409, manter a programação automática. |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | Entrada de replay inexistente | API 404, sem recolocação. |
| `WEBHOOK_REPLAY_CONFLICT` | Entrada já reprocessada ou endpoint removido | API 409, sem duplicar a recolocação. |

Exemplo de erro de domínio na API de gestão.

```json
{"error":{"code":"WEBHOOK_INVALID_URL","message":"A URL deve usar HTTPS.","details":[{"path":"url","message":"Protocolo inválido."}]}}
```

O middleware `validate` transforma falhas Zod em `400 VALIDATION_ERROR`.
Para emitir `WEBHOOK_INVALID_URL`, traduzir especificamente a falha de URL
no módulo antes do tratamento genérico. Preservar os códigos compartilhados
`401 UNAUTHORIZED`, `403 FORBIDDEN` e as traduções Prisma do middleware.
Em pedidos, manter `409 INVALID_STATUS_TRANSITION` e `422 INSUFFICIENT_STOCK`.

### 8.2 Estratégias de resiliência

- **Antes do commit, falhar de forma fechada (*fail-closed*).** Se o OMS
  não puder determinar ou persistir as entregas devidas, abortar a mudança de status.
  Nunca substituir a outbox por memória ou HTTP síncrono.
- **Após o commit, isolar a falha.** O pedido continua confirmado. Aplicar
  timeout, backoff limitado e DLQ. Não repetir indefinidamente nem enviar
  por e-mail. A reunião não definiu um *circuit breaker*.
- **Banco indisponível no consumo (hipótese).** Suspender novos envios sem
  reserva persistida. Ao reconectar, reconciliar as tentativas interrompidas
  antes de retomar o polling. Para cada reserva ainda em processamento sem
  chamada em curso nem resultado persistido, seguir a recuperação da seção 5.2.
- **Telemetria (hipótese).** Falha de exportação de métricas ou traces pode
  ser tolerada (*fail-open*). A auditoria de retry manual e replay integra a
  operação. Se falhar, reverter a solicitação.

## 9. Observabilidade

Pino e `X-Request-Id` já existem. As métricas, o tracing e os alertas
abaixo são **hipóteses de instrumentação** derivadas dos riscos do
[RFC](RFC.md#impacto-e-riscos). A base não define coletor nem backend.

| Métrica proposta | Uso |
| --- | --- |
| `webhook_published_total` e `webhook_publish_errors_total` | Contar eventos após commit e falhas de publicação separadamente. |
| `webhook_pending` e `webhook_oldest_due_seconds` | Medir profundidade e atraso da pendência elegível mais antiga, excluindo esperas futuras e pausas do cálculo de atraso. |
| `webhook_attempts_total{origin,result}` e `webhook_http_duration_ms` | Separar sucessos, falhas e timeouts e calcular p95 e p99 das tentativas. |
| `webhook_first_send_delay_ms` | Medir da ocorrência ao primeiro envio. A chegada real requer observação no receptor de teste. |
| `webhook_dead_letter_total` e `webhook_replays_total{result}` | Acompanhar falhas definitivas e intervenções. |

**Logs estruturados.** Emitir JSON com Pino, horário, operação, `requestId`,
`event_id`, `webhook_id`, número da tentativa, código HTTP ou erro e duração
quando aplicáveis. Usar `info` para conclusão e replay, `warn` para retry
e `error` para DLQ ou falha de persistência. Suprimir consultas vazias.
Na auditoria, registrar ator, tenant, instante, operação e `requestId`.
Para retry e replay, incluir o evento e a eventual entrada da DLQ.
Para rotação, incluir endpoint e modalidade. Omitir segredos e assinaturas.

**Tracing.** Vincular os spans de publicação e envio por evento, com um
span de HTTP por tentativa. Amostrar erros e replays integralmente e definir
a fração de sucessos após medir volume. Manter IDs fora dos rótulos de métricas.

**Dados sensíveis.** O [Pino atual](../src/shared/logger/index.ts#L4-L19)
não cobre `secret`. Restringir os campos emitidos e ocultar segredos, JWT,
assinaturas, URL do destino, payload, resposta e dados pessoais em logs e
traces. Verificar também os erros serializados. Manter o histórico consultável
somente no escopo autorizado. Retenção e TTL ainda estão em aberto.

**Operação.** Acompanhar em painel interno idade da fila, vazão, p95/p99,
timeouts e DLQ. Investigar pendência elegível com atraso de 10 s ou mais,
entrada na DLQ e falha de publicação. Esses sinais operacionais não criam
alertas por e-mail ao cliente.

## 10. Dependências e compatibilidade

Versões de referência do [manifesto](../package.json) e do
[Compose](../docker-compose.yml). O projeto declara um mínimo para Node.js
e fixa as demais versões listadas ou a imagem de desenvolvimento.

| Componente | Versão mínima ou fixada | Observações |
| --- | --- | --- |
| Node.js / TypeScript | ≥ 20 / 5.6.3 | Módulos ES, processos independentes. |
| MySQL / Prisma e Prisma Client | 8.0 / 5.22.0 | Uma base transacional, migração antes de habilitar publicação e consumo. |
| Express / Zod | 4.21.1 / 3.23.8 | Rotas e validação. |
| jsonwebtoken / uuid | 9.0.2 / 11.0.3 | Autenticação de usuário e identificadores. |
| Pino | 9.5.0 | Logger compartilhado. |
| Vitest / Supertest | 2.1.4 / 7.0.0 | Testes de integração e contratos HTTP. |

Manter os contratos de pedidos em `/api/v1` e o formato de resposta atual.
A versão deste documento não versiona o evento. **Hipótese de evolução**
compatível com SemVer para os contratos novos, com mudanças incompatíveis
em versão principal distinta. Testar o worker atualizado com snapshots
anteriores, inclusive em retry e DLQ, sem reconstruí-los do pedido atual.

## 11. Critérios de aceite técnicos

Estender [`tests/orders.test.ts`](../tests/orders.test.ts) e adaptar
[`tests/setup.ts`](../tests/setup.ts) para limpar as novas dependências
antes de excluir pedidos, clientes e usuários no banco de teste isolado.
Os cenários de teste são propostas para verificar os fluxos descritos e
as hipóteses técnicas das seções 5 e 6.

### Funcionalidade, contratos e concorrência

- [ ] Para 2 destinos elegíveis, 1 inativo, 1 de outro cliente e 1 com outro
  filtro, observar 2 notificações devidas. Com zero elegíveis, confirmar o
  pedido sem novas linhas. Em transição inválida ou estoque insuficiente,
  observar zero publicações.
- [ ] Editar a URL após a publicação e após a reserva. Repetir no retry
  automático, no manual e no replay. Verificar zero chamadas à URL antiga
  após a revalidação, com o mesmo `webhook_id`, `event_id` e corpo na nova.
- [ ] Desativar o endpoint com envio pendente, retry manual aceito e replay
  enfileirado. Verificar zero chamadas e tentativas consumidas durante a
  pausa. Ao reativar, retomar somente o que já estiver elegível, sem gerar
  eventos para transições ocorridas durante a pausa.
- [ ] Remover o endpoint antes do primeiro envio, durante uma espera e
  durante a pausa. Conferir uma entrada por pendência com `ENDPOINT_REMOVED`,
  hora da remoção, UUID e corpo originais. Preservar entregas concluídas e entradas
  anteriores. Testar `409` no replay mesmo após cadastrar novamente a URL.
- [ ] Injetar falha na segunda inserção em `PENDING → PAID`. Comparar pedido,
  histórico, estoque e outbox antes e depois. Admitir zero alterações.
  Repetir para um cancelamento com reposição.
- [ ] Disparar 2 pagamentos concorrentes do mesmo pedido. Pela hipótese da
  seção 5.1, confirmar 1 transição, 1 débito e 1 evento por destino.
- [ ] Cobrir as 8 operações de gestão com Supertest. Verificar `401` sem JWT,
  `403` para replay por operador, isolamento entre 2 clientes e zero segredos
  em listagem, edição e histórico. Com 101 tentativas, conferir as 100 mais recentes.
- [ ] Usar contas A1 e A2 da mesma pessoa, autorizadas nos tenants 1 e 2,
  respectivamente. Negar acesso cruzado e acesso sem vínculo nas 8 operações.
  Verificar que nem `ADMIN` pode reenfileirar uma entrada de outro tenant
  e que enviar `role: ADMIN` no cadastro público não concede o papel.
- [ ] Avançar de `PENDING` até `SHIPPED` antes do polling. Para um filtro
  `PAID` e `SHIPPED`, verificar os dois snapshots em ordem e o segundo
  `from_status = PROCESSING`. O evento não inclui `items`. Repetir com
  `created_at` idêntico para validar o desempate proposto na seção 5.2.
- [ ] Conferir os 5 cabeçalhos da seção 6.3 e reproduzir o HMAC do exemplo.
  Alterar 1 byte e verificar a rejeição. Reproduzir também as assinaturas
  das reentregas. Validar a lista com cada chave separadamente em 23 h 59 min
  59 s e conferir apenas a nova assinatura ao completar 24 h.
- [ ] Durante a janela, testar emergência com modo inválido (`400`), sem JWT
  (`401`), como `OPERATOR` (`403`) e como `ADMIN` externo (`404`). Conferir
  zero mudanças de chave. Com `ADMIN` do tenant, conferir revogação imediata
  das duas chaves anteriores, rejeição de ambas no receptor atualizado e
  isolamento do segundo endpoint. Auditar as duas modalidades sem segredos.
- [ ] Simular `401` do receptor enquanto instala a nova chave. Conferir
  o horário original do próximo retry e o sucesso após a atualização.
  Repetir com replay de evento anterior à troca. Verificar que o worker
  mantém o UUID e o corpo e assina exclusivamente com a nova chave.
- [ ] Testar o limite exato e 1 byte acima, incluindo caracteres multibyte.
  Aplicar fuzzing à validação de URLs, UUIDs e filtros. Verificar zero
  gravações para entradas rejeitadas e zero envios de payload truncado.

### Resiliência, desempenho e operação

- [ ] Verificar que `200`, `202`, `204` sem corpo e `299` do receptor encerram
  a entrega. Simular `300`, `302` com `Location`, `400`, `429` e `503`, seguidos
  de `204`. Conferir as cinco esperas da seção 5.3, zero chamadas ao endereço
  de redirecionamento e zero entradas na DLQ.
- [ ] Simular `404` persistente. Após cinco falhas automáticas, confirmar
  que o evento continua pendente. Um `401` no retry manual extra mantém
  o horário do sexto envio automático. Somente após o sexto `404`, verificar
  uma entrada na DLQ com o código final e o conteúdo original.
- [ ] Com relógio controlado, verificar polling a cada 2 s, timeout em 10 s,
  nenhum envio automático antecipado e DLQ após a sexta falha automática. Confirmar
  causa, horário, snapshot e zero novas chamadas automáticas após a DLQ.
- [ ] Simular perda de resposta e reinício antes de gravar sucesso. Verificar
  o mesmo UUID e corpo na repetição e um único efeito no receptor que deduplica.
  Reiniciar a API separadamente e confirmar que o worker continua consumindo.
- [ ] Para o mesmo evento em espera, testar `409` em 2 h 59 min 59 s e `202`
  ao completar 3 h desde a primeira falha. Testar `401` sem JWT, `403` para
  operador e `404` para administrador de outro tenant ou evento inexistente.
- [ ] Disputar o retry com duas solicitações simultâneas. Esperar um `202`,
  um `409`, uma auditoria e uma única tentativa extra. Simular falha da
  auditoria e verificar que a solicitação continua disponível.
- [ ] Em sucesso manual, verificar UUID e corpo originais e zero envios
  posteriores. Em falha manual, conferir o sexto automático no horário
  original e, se também falhar, DLQ após seis automáticos e um manual.
  Com o horário vencendo durante a tentativa manual, verificar zero
  sobreposições. Rejeitar com `409` nova solicitação, evento em execução,
  entregue ou na DLQ.
- [ ] Impedir a primeira chegada de `PAID` do pedido A. Antes de vencer
  o retry, entregar `PROCESSING` de A e `PAID` de B do mesmo cliente.
  Confirmar UUIDs distintos e agendamento inalterado. Na chegada tardia
  de `PAID` de A, verificar `2xx`, A em `PROCESSING` e B em `PAID`.
  Repetir o cenário com retry manual e com replay após a sexta falha.
- [ ] No replay, comparar os bytes do corpo e `X-Event-Id` com os originais.
  Conferir que `event_id` difere do ID da entrada da DLQ. Simular confirmação
  perdida e verificar um único efeito mesmo após a reentrega.
- [ ] Solicitar 2 replays simultâneos da mesma entrada. Pela hipótese da seção
  5.3, observar 1 recolocação, 1 auditoria de sucesso com ator e 1 conflito.
  Injetar falha na auditoria e confirmar zero recolocações nesse cenário.
- [ ] Medir do commit à primeira chegada em receptor saudável com relógios
  sincronizados. Verificar **menos de 10 s** em fluxo normal e reportar p95,
  p99 e máximo. Separar atrasos de fila, tempo HTTP e casos sem recebimento.
- [ ] Em teste prolongado, misturar destinos rápidos e lentos e reproduzir
  [50 mudanças em 1 min](../TRANSCRICAO.md#L224-L230) como cenário exploratório.
  Medir entregas/min, idade da fila, conexões e latência de `changeStatus`
  com e sem assinantes. A reunião não definiu vazão mínima, duração do ensaio,
  percentil contratual ou cobertura mínima de código.
- [ ] Validar contadores, logs e traces de sucesso, timeout, DLQ e replay.
  Procurar credenciais fictícias e dados pessoais na telemetria e obter
  zero ocorrências. Reservar [pelo menos 2 dias úteis](../TRANSCRICAO.md#L272-L276)
  para Sofia revisar a geração de segredos e as assinaturas antes do deploy.

## 12. Riscos e mitigação

**Hipóteses de avaliação**, em ordem de prioridade para revisão.

| Risco | Probabilidade | Impacto | Mitigação | Contingência |
| --- | --- | --- | --- | --- |
| Acesso a outro cliente ou replay indevido | high | Exposição de pedidos ou reenvio indevido | Verificar vínculo e controlar atribuição de `ADMIN`. | Suspender a operação afetada e revisar a auditoria. |
| Exposição de segredo | medium | Aceitação de mensagens forjadas | Restringir logs e ensaiar a rotação emergencial. | Revogar as chaves no OMS e no receptor, instalar a nova e monitorar retries. |
| Envio a destino alterado | medium | A nova URL recebe dados anteriores à troca | Conferir tenant e autorização do novo receptor para os dados históricos. | Interromper envios afetados e acionar Segurança. |
| Concorrência ou gravação parcial | medium | Divergência entre estoque, histórico e notificações | Usar o mesmo `tx` e testar conflito e rollback. | Interromper as transições afetadas e reconciliar os registros por pedido e destino. |
| Destino lento ou crescimento da outbox | high | Atraso acima de 10 s ou pressão sobre o MySQL | Indexar, medir fila e testar lotes mistos. | Ajustar o lote e recuperar pendências sem apagar snapshots. |
| Confirmação perdida | medium | Efeito duplicado no consumidor | Preservar UUID e documentar a deduplicação no [portal](../TRANSCRICAO.md#L146-L158). | Conferir histórico com o receptor antes do replay. |
