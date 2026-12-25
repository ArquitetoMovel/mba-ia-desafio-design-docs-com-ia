# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Versão** | 1.0.0 |
| **Data** | 2026-12-22 |
| **Responsável técnico** | Larissa (Tech Lead), com revisão técnica de Bruno (Pedidos), Diego (Plataforma) e Sofia (Segurança) ([TRANSCRICAO.md](../TRANSCRICAO.md#L274-L292)) |
| **Referências** | [PRD](PRD.md), [RFC](RFC.md), [TRANSCRICAO.md](../TRANSCRICAO.md) e [ADRs 001–008](adrs/README.md) |

## 1. Contexto e motivação técnica

Atualmente, os clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) consultam `GET /api/v1/orders` repetidamente para detectar mudanças de status de pedidos. O OMS em Node.js + TypeScript + Express + Prisma + MySQL 8.0 já executa mudanças de status de forma transacional em [`OrderService.changeStatus`](../src/modules/orders/order.service.ts#L126-L179), mas não possui nenhum mecanismo de eventos, filas ou notificações externas.

Para entregar notificações de saída (*outbound webhooks*) em menos de 10 segundos sem acoplar chamadas HTTP externas à transação de pedidos, o [RFC](RFC.md) divide a solução em dois processos independentes conectados ao mesmo MySQL:
1. A **API HTTP** (`src/server.ts`), responsável pela gestão dos cadastros de webhooks, consulta de histórico, replay administrativo de DLQ e gravação atômica de eventos na `webhook_outbox` dentro da transação de `changeStatus`.
2. O **Worker de entregas** (`src/worker.ts`), responsável pelo polling periódico da outbox, assinatura HMAC-SHA256, envio HTTPS com timeout, retentativas com backoff exponencial e movimentação de falhas permanentes para a `webhook_dead_letter`.

Onde a reunião técnica não fixou um detalhe de contrato (como caminhos exatos de CRUD, paginação, métricas ou códigos `WEBHOOK_*` complementares), o documento sinaliza explicitamente a **proposta de implementação** alinhada aos padrões do OMS e aponta para as [questões em aberto da RFC](RFC.md#questões-em-aberto) quando a decisão depende de confirmação da equipe.

## 2. Objetivos técnicos

- Garantir atomicidade entre mudança de status, estoque, histórico e criação de eventos na `webhook_outbox`, com zero chamadas HTTP dentro de `$transaction`.
- Atender à latência alvo de **menos de 10 segundos** entre o commit da mudança de status e a entrega ao receptor saudável em operação normal ([09:02 Marcos](../TRANSCRICAO.md#L22)).
- Preservar o snapshot JSON renderizado na inserção e o UUID `X-Event-Id` entre tentativas para entrega *at-least-once* ([ADR-005](adrs/ADR-005-entrega-at-least-once.md), [ADR-008](adrs/ADR-008-snapshot-do-evento.md)).
- Assinar todas as entregas com **HMAC-SHA256** e secret exclusiva por endpoint, suportando rotação com grace period de 24 horas ([ADR-004](adrs/ADR-004-hmac-sha256-por-endpoint.md)).
- Reaproveitar integralmente os padrões do repositório: organização modular, Zod, `AppError` com prefixo `WEBHOOK_`, `errorMiddleware`, `authenticate`/`requireRole` e logger Pino ([ADR-006](adrs/ADR-006-modulo-de-webhooks.md), [ADR-007](adrs/ADR-007-autorizacao-e-replay-administrativo.md)).

## 3. Escopo e exclusões

### Incluído
- Módulo `src/modules/webhooks` com CRUD de endpoints HTTPS, filtro por status de destino, rotação de secret (grace period 24 h), consulta das últimas 100 entregas e replay administrativo de DLQ.
- Publicação transacional do evento `order.status_changed` em `OrderService.changeStatus` via função `publishWebhookEvent(tx, order, fromStatus, toStatus)`.
- Processo separado `src/worker.ts` (`npm run worker`) com polling de 2 s, envio HTTPS assinado, timeout de 10 s, backoff exponencial (`1m/5m/30m/2h/12h`) e persistência em `webhook_dead_letter`.

### Excluído
- Webhooks de entrada (*inbound*), envio de `items` no payload e eventos de criação (`PENDING`) ou exclusão de pedidos ([`OrderService.create`](../src/modules/orders/order.service.ts#L49-L124), [`OrderService.delete`](../src/modules/orders/order.service.ts#L181-L192)).
- HTTP síncrono na transação, Redis Streams, triggers do MySQL, múltiplos workers, ordenação global, entrega *exactly-once* e retries infinitos ([RFC — Alternativas consideradas](RFC.md#alternativas-consideradas)).
- Alertas por e-mail em caso de falhas, painel visual do cliente, rate limiting de saída por cliente e política de arquivamento/retenção após 30 dias ([09:08 Diego](../TRANSCRICAO.md#L56), [09:37–09:40 Larissa/Diego](../TRANSCRICAO.md#L218-L234)).

## 4. Integração com o sistema existente

Seguindo o [ADR-006](adrs/ADR-006-modulo-de-webhooks.md), o módulo `src/modules/webhooks` replicará a estrutura dos módulos existentes (`auth`, `users`, `customers`, `products`, `orders`): `webhook.routes.ts`, `webhook.schemas.ts`, `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, além de `webhook.publisher.ts` (função pura transacional) e `webhook.processor.ts` (lógica de consumo desacoplada do Express).

| Arquivo existente | Como o módulo de webhooks se integra |
| --- | --- |
| [`src/modules/orders/order.service.ts`](../src/modules/orders/order.service.ts#L126-L179) | Estender `OrderService.changeStatus` dentro de `this.prisma.$transaction(async (tx) => ...)`: após `tx.order.update` e `tx.orderStatusHistory.create` (e antes da releitura final `refreshed`), chamar `await publishWebhookEvent(tx, order, from, to)`. Preservar integralmente a assinatura de retorno e o comportamento quando não há webhooks assinando `to`. |
| [`src/modules/orders/order.status.ts`](../src/modules/orders/order.status.ts#L3-L37) | Manter `canTransition`, `shouldDebitStock` e `shouldReplenishStock` como fonte única de verdade da máquina de estados; reutilizar os estados de destino válidos (`PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`) na validação dos filtros de webhook. |
| [`src/app.ts`](../src/app.ts#L26-L75) | Instanciar `WebhookRepository`, `WebhookService` e `WebhookController` em `buildControllers(prisma)` e incluí-los no objeto retornado para montagem sob `/api/v1`, mantendo `express.json({ limit: '1mb' })`, `requestLogger` e `errorMiddleware`. |
| [`src/routes/index.ts`](../src/routes/index.ts#L13-L31) | Expandir o tipo `Controllers` com `webhooks: WebhookController` e registrar as rotas de configuração, histórico e replay administrativo em `buildApiRouter`. |
| [`prisma/schema.prisma`](../prisma/schema.prisma#L1-L138) | Adicionar via migração Prisma os modelos de webhooks (`WebhookEndpoint`, `WebhookOutbox`, `WebhookDelivery`, `WebhookDeadLetter` e auditoria de replay), reutilizando `datasource db` MySQL, o padrão `@id @default(uuid()) @db.Char(36)`, o relacionamento com `Customer` e o enum `OrderStatus`. |
| [`src/middlewares/auth.middleware.ts`](../src/middlewares/auth.middleware.ts#L19-L61) | Reutilizar `authenticate` em todas as rotas de webhooks e aplicar `requireRole('ADMIN')` no endpoint de replay de DLQ, extraindo `req.user.id` como ator da auditoria. |
| [`src/middlewares/validate.middleware.ts`](../src/middlewares/validate.middleware.ts#L11-L37) | Utilizar `validate({ params, query, body })` com schemas Zod do módulo para validar UUIDs, paginação, URL HTTPS e lista de status. |
| [`src/shared/errors/app-error.ts`](../src/shared/errors/app-error.ts#L1-L16) e [`src/middlewares/error.middleware.ts`](../src/middlewares/error.middleware.ts#L14-L65) | Criar subclasses de `AppError` (ex.: `WebhookNotFoundError`, `WebhookInvalidUrlError`, `WebhookSecretRequiredError`) com códigos no prefixo `WEBHOOK_`, aproveitando automaticamente o envelope `{ error: { code, message, details? } }` do `errorMiddleware`. |
| [`src/shared/http/response.ts`](../src/shared/http/response.ts#L1-L24) | Reutilizar `paginated(data, page, pageSize, total)` na listagem de endpoints por cliente para manter consistência com [`src/modules/orders/order.schemas.ts`](../src/modules/orders/order.schemas.ts#L23-L30). |
| [`src/config/database.ts`](../src/config/database.ts#L1-L10) e [`src/server.ts`](../src/server.ts#L6-L27) | Manter `src/server.ts` exclusivamente para o ciclo de vida HTTP da API; criar `src/worker.ts` reutilizando `createPrismaClient()` em uma instância independente de `PrismaClient` conectada à mesma `DATABASE_URL`. |
| [`src/shared/logger/index.ts`](../src/shared/logger/index.ts#L4-L32) e [`src/middlewares/request-logger.middleware.ts`](../src/middlewares/request-logger.middleware.ts#L5-L28) | Compartilhar o logger Pino nos dois processos, correlacionar logs com `X-Request-Id` e ampliar `redactPaths` (hoje sem cobertura para `*.secret`) para impedir vazamento de secrets de webhook nos logs. |

### 4.1 Modelagem lógica de persistência (proposta)

Os nomes `webhook_outbox` e `webhook_dead_letter` e os campos principais derivam diretamente da transcrição ([09:06–09:08](../TRANSCRICAO.md#L48-L56), [09:18](../TRANSCRICAO.md#L110), [09:21](../TRANSCRICAO.md#L128), [09:34](../TRANSCRICAO.md#L202), [09:51](../TRANSCRICAO.md#L304)). A tabela abaixo detalha o esquema lógico proposto para a migração Prisma:

| Tabela / Modelo | Colunas e índices principais |
| --- | --- |
| `webhook_endpoints` | `id` (UUID), `customer_id` (FK `customers.id`), `url` (HTTPS), `secret` (armazenamento protegido), `previous_secret` (nullable), `previous_secret_expires_at` (nullable, +24 h na rotação), `statuses` (lista de `OrderStatus`), `active` (boolean), `created_at`, `updated_at`. Índice em `(customer_id, active)`. |
| `webhook_outbox` | `id` (`event_id`, UUID), `webhook_id` (UUID), `order_id` (UUID), `payload` (JSON/TEXT com snapshot renderizado), `status` (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED`), `attempts` (int), `next_attempt_at` (DateTime), `last_error` (nullable), `created_at`, `updated_at`. Índices em `(status, created_at)` e `(status, next_attempt_at)` conforme [09:08 Diego](../TRANSCRICAO.md#L56). |
| `webhook_deliveries` | `id` (UUID), `event_id` (UUID), `webhook_id` (UUID), `attempt` (int), `success` (boolean), `request_payload` (JSON/TEXT), `response_status` (int nullable), `response_body` (TEXT sanitizado nullable), `error_message` (nullable), `duration_ms` (int), `sent_at` (DateTime). Índice em `(webhook_id, sent_at DESC)` para consulta das últimas 100 entregas. |
| `webhook_dead_letter` | `id` (UUID), `event_id` (UUID), `webhook_id` (UUID), `payload` (JSON/TEXT), `failure_reason` (TEXT), `failed_at` (DateTime), `replayed_at` (nullable), `replayed_by_user_id` (FK `users.id` nullable). |

> **Nota sobre `onDelete: Cascade`:** Em [`prisma/schema.prisma`](../prisma/schema.prisma#L114-L131), `OrderStatusHistory` usa `onDelete: Cascade`. As tabelas `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter` não devem depender da permanência do registro em `order_status_history` (e guardam o snapshot completo) para preservar rastreabilidade e histórico mesmo que um pedido cancelado seja excluído.

## 5. Fluxos detalhados

```text
[Fluxo 1: Publicação na API]
PATCH /api/v1/orders/:id/status
  └─ prisma.$transaction(tx)
       ├─ valida transição + debita/repõe estoque + atualiza Order + cria OrderStatusHistory
       └─ publishWebhookEvent(tx, order, from, to)
            ├─ busca webhook_endpoints ativos do customer_id com `to` no filtro
            ├─ se vazio -> retorna (commit segue normal sem linhas na outbox)
            ├─ renderiza snapshot JSON (<= 64 KB; se exceder -> erro + rollback)
            └─ insere linha(s) UUID em webhook_outbox (status=PENDING)
                 └─ qualquer erro -> rollback integral (pedido, estoque, histórico e outbox)

[Fluxo 2: Worker em polling (src/worker.ts)]
A cada 2s (single-worker):
  └─ seleciona batch pequeno de webhook_outbox (status=PENDING, next_attempt_at <= now, ORDER BY created_at ASC)
       ├─ marca PROCESSING
       ├─ assina bytes do snapshot com HMAC-SHA256 (secret do endpoint)
       ├─ envia POST HTTPS (timeout 10s, headers X-Event-Id, X-Webhook-Id, X-Timestamp, X-Signature)
       ├─ registra tentativa em webhook_deliveries (sucesso/falha, payload, response, duration_ms)
       ├─ sucesso -> marca DELIVERED
       └─ falha / timeout 10s
            ├─ se abaixo do limite de tentativas -> agenda next_attempt_at com backoff (1m/5m/30m/2h/12h), status=PENDING
            └─ se atingiu limite -> move para webhook_dead_letter (payload, motivo, timestamp) e marca FAILED

[Fluxo 3: Replay administrativo]
POST /api/v1/admin/webhooks/dead-letter/:id/replay (JWT + requireRole('ADMIN'))
  └─ valida existência na DLQ -> registra auditoria (req.user.id) -> recoloca evento como PENDING na webhook_outbox
```

### 5.1 Criação do evento na outbox (`publishWebhookEvent`)

1. Em `OrderService.changeStatus`, dentro de `this.prisma.$transaction(async (tx) => ...)`, após validar a transição, movimentar o estoque, atualizar `order.status` e inserir `orderStatusHistory`, chamar `await publishWebhookEvent(tx, order, from, to)` ([09:40–09:41 Bruno/Diego](../TRANSCRICAO.md#L238-L244)).
2. `publishWebhookEvent` usa exclusivamente o `tx` recebido para buscar em `webhook_endpoints` os cadastros ativos (`active = true`) do `order.customerId` cujo filtro de status inclua `to` ([09:33–09:34 Marcos/Bruno](../TRANSCRICAO.md#L194-L200)).
3. Se nenhum endpoint corresponder, a função retorna sem gravar linhas na outbox e o commit da mudança de status segue normalmente.
4. Para cada endpoint elegível:
   - Gera um `event_id` (UUID v4) único ([09:25 Diego](../TRANSCRICAO.md#L150), [09:51 Larissa](../TRANSCRICAO.md#L304)).
   - Renderiza o snapshot JSON com os 9 campos definidos na seção 6.3 ([09:43 Diego](../TRANSCRICAO.md#L256), [09:52 Larissa](../TRANSCRICAO.md#L310)).
   - Valida o tamanho em bytes UTF-8 contra o teto de **64 KB (65.536 bytes)** ([09:23–09:24 Sofia/Diego/Larissa](../TRANSCRICAO.md#L140-L144)). Caso ultrapasse, lança `WEBHOOK_PAYLOAD_TOO_LARGE` sem truncar nem enviar.
   - Insere na `webhook_outbox` com `status = PENDING`, `attempts = 0` e `next_attempt_at = created_at`.
5. Se qualquer consulta ou inserção falhar, a exceção propaga para `$transaction`, revertendo atomicamente pedido, estoque, histórico e outbox ([09:06 Diego](../TRANSCRICAO.md#L48), [09:40 Bruno](../TRANSCRICAO.md#L238)).

### 5.2 Processamento pelo worker (`src/worker.ts`)

1. O processo separado `src/worker.ts` inicia seu próprio `PrismaClient` (mesma `DATABASE_URL` da API) e executa um loop de polling a cada **2 segundos** ([09:09–09:11 Diego/Larissa](../TRANSCRICAO.md#L60-L76), [09:30 Bruno](../TRANSCRICAO.md#L178)).
2. A cada ciclo, consulta em lote pequeno (ex.: `BATCH_SIZE` configurável) os registros elegíveis com `status = PENDING` e `next_attempt_at <= now()`, ordenados por `created_at ASC` — aproveitando o índice em `(status, created_at)` ([09:08 Diego](../TRANSCRICAO.md#L56)). Com uma única instância do worker, mudanças do mesmo pedido tendem a ser processadas em ordem no fluxo normal ([09:12–09:13 Diego/Larissa](../TRANSCRICAO.md#L80-L86)).
3. Antes da chamada HTTP, marca o evento como `PROCESSING`, carrega a configuração do endpoint (`url`, `secret`, `previous_secret`, `previous_secret_expires_at`) e verifica a presença de secret válida (caso ausente, registra `WEBHOOK_SECRET_REQUIRED` e não dispara).
4. Calcula o HMAC-SHA256 sobre os bytes exatos do snapshot armazenado na outbox, monta os 5 cabeçalhos da seção 6.3 e dispara o `POST` HTTPS com **timeout de 10 segundos** ([09:20–09:22 Sofia](../TRANSCRICAO.md#L120-L134), [09:42 Diego](../TRANSCRICAO.md#L250)).
5. Ao término da chamada (sucesso, erro HTTP ou timeout), grava o registro em `webhook_deliveries` contendo `event_id`, `webhook_id`, payload enviado, resposta recebida (quando houver), status de sucesso/falha e `duration_ms` ([09:34 Marcos](../TRANSCRICAO.md#L202)).
6. Em caso de sucesso, atualiza a linha da outbox para `DELIVERED`. Em caso de falha, aciona o fluxo de retry/DLQ da seção 5.3.
7. Ao receber `SIGINT`/`SIGTERM`, conclui o item atual (graceful shutdown), desconecta o `PrismaClient` e encerra o processo de forma limpa (seguindo o padrão de [`src/server.ts`](../src/server.ts#L13-L21)).

### 5.3 Retry com backoff exponencial

A reunião definiu **5 tentativas** com progressão de backoff exponencial de **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas** — cobrindo quase 15 horas (14 h 36 min) entre a primeira falha e a última tentativa ([09:15–09:17 Diego/Marcos/Larissa](../TRANSCRICAO.md#L92-L108), [09:48 Larissa](../TRANSCRICAO.md#L282)).

| Intervalo de retry | Espera após a falha | Acumulado aproximado |
| --- | --- | --- |
| Retry 1 | 1 minuto | 1 min |
| Retry 2 | 5 minutos | 6 min |
| Retry 3 | 30 minutos | 36 min |
| Retry 4 | 2 horas | 2 h 36 min |
| Retry 5 | 12 horas | 14 h 36 min |

- Em toda nova tentativa, o worker reutiliza o mesmo `event_id` (`X-Event-Id`) e o mesmo snapshot de payload persistido, atualizando apenas `X-Timestamp` (momento do envio) e recalculando `X-Signature` com a credencial vigente do endpoint.
- **Pontos em aberto a confirmar antes da codificação ([RFC — Questões em aberto](RFC.md#questões-em-aberto)):**
  1. Confirmar se o teto de *"5 tentativas"* corresponde a 1 envio inicial + 5 retries (6 envios totais para cumprir os 5 intervalos de ~15 h) ou 5 envios totais (4 intervalos).
  2. Confirmar a classificação de respostas `3xx` e `4xx` (quais códigos entram em retry vs. falha imediata).
  3. Confirmar o comportamento de ordenação quando um evento anterior do mesmo pedido entra em retry e o tratamento de pendências em caso de edição/desativação/remoção do endpoint.

### 5.4 Dead Letter Queue (DLQ) e replay administrativo

1. Quando o evento esgota o limite de tentativas, o worker persiste uma entrada na tabela separada `webhook_dead_letter` contendo `id` (UUID), `event_id`, `webhook_id`, `payload`, `failure_reason` e `failed_at`, e marca o registro original na `webhook_outbox` como `FAILED` (retirando-o do polling automático) dentro de uma mesma transação Prisma ([09:17–09:18 Larissa/Diego](../TRANSCRICAO.md#L108-L110)).
2. Para reprocessar manualmente uma entrada da DLQ, um usuário com role `ADMIN` chama `POST /api/v1/admin/webhooks/dead-letter/:id/replay` ([09:18–09:19 Diego/Larissa](../TRANSCRICAO.md#L114-L116), [09:35–09:36 Larissa/Sofia](../TRANSCRICAO.md#L204-L212)).
3. Na mesma transação, a API:
   - Valida a existência da entrada na `webhook_dead_letter` (retornando `404 WEBHOOK_DEAD_LETTER_NOT_FOUND` se ausente).
   - Registra os dados de auditoria (identidade do administrador `req.user.id`, timestamp e `requestId`) tanto no registro persistido quanto em log estruturado Pino ([09:36 Sofia](../TRANSCRICAO.md#L210)).
   - Recoloca o evento como `PENDING` na `webhook_outbox` com o mesmo `event_id` e payload original (reiniciando o contador de tentativas para o novo ciclo de envio pelo worker).

## 6. Contratos públicos

### 6.1 Convenções gerais

- Prefixo base: `/api/v1`, montado em [`src/app.ts`](../src/app.ts#L67).
- Autenticação: todas as rotas exigem `Authorization: Bearer <JWT>` via middleware [`authenticate`](../src/middlewares/auth.middleware.ts#L27-L47). Conforme decidido na reunião ([09:32 Larissa](../TRANSCRICAO.md#L190), [09:36–09:37 Marcos/Sofia](../TRANSCRICAO.md#L214-L216)), `customer_id` não vem do JWT e é informado na requisição; o CRUD fica liberado para qualquer role autenticada nesta fase e o replay exige `requireRole('ADMIN')`.
- Correlação: [`requestLogger`](../src/middlewares/request-logger.middleware.ts#L6-L8) aceita ou gera `X-Request-Id` em toda resposta.
- Os caminhos literais de histórico (`/webhooks/:id/deliveries`) e replay (`/admin/webhooks/dead-letter/:id/replay`) vêm diretamente da transcrição ([09:34–09:35](../TRANSCRICAO.md#L202-L206)); os demais caminhos, parâmetros de paginação e envelopes de resposta seguem as convenções existentes do OMS como proposta de contrato.

### 6.2 Endpoints HTTP da API

| Método e rota (sob `/api/v1`) | Autorização | Sucesso | Propósito |
| --- | --- | --- | --- |
| `POST /customers/:customer_id/webhooks` | JWT (`OPERATOR` ou `ADMIN`) | `201 Created` | Cadastrar webhook HTTPS, filtros e devolver secret gerada |
| `GET /customers/:customer_id/webhooks` | JWT (`OPERATOR` ou `ADMIN`) | `200 OK` | Listar webhooks de um cliente (sem expor secrets) |
| `PATCH /webhooks/:id` | JWT (`OPERATOR` ou `ADMIN`) | `200 OK` | Editar URL, filtros de status ou estado ativo |
| `DELETE /webhooks/:id` | JWT (`OPERATOR` ou `ADMIN`) | `204 No Content` | Remover cadastro de webhook |
| `POST /webhooks/:id/rotate-secret` | JWT (`OPERATOR` ou `ADMIN`) | `200 OK` | Gerar nova secret com grace period de 24 h para a anterior |
| `GET /webhooks/:id/deliveries` | JWT (`OPERATOR` ou `ADMIN`) | `200 OK` | Consultar últimas 100 entregas do webhook |
| `POST /admin/webhooks/dead-letter/:id/replay` | JWT + `requireRole('ADMIN')` | `202 Accepted` | Recolocar entrada da DLQ na outbox com log de auditoria |

#### 1) Cadastrar webhook — `POST /api/v1/customers/:customer_id/webhooks`

```http
POST /api/v1/customers/d1486c21-df76-4511-a34a-f61540bd381b/webhooks HTTP/1.1
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "url": "https://cliente.example/webhooks/orders",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "b400216c-fd25-43fc-b55d-48ac8a117407",
  "customer_id": "d1486c21-df76-4511-a34a-f61540bd381b",
  "url": "https://cliente.example/webhooks/orders",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "segredo-ficticio-1",
  "created_at": "2026-12-22T14:55:00.000Z"
}
```

- **Status codes:** `201 Created`, `400 Bad Request` (`WEBHOOK_INVALID_URL` para HTTP/URL inválida ou `VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (cliente inexistente).
- **Semântica:** gera uma secret criptograficamente aleatória exclusiva para o endpoint e a retorna apenas na resposta de criação ([09:21 Sofia](../TRANSCRICAO.md#L126), [09:31 Marcos](../TRANSCRICAO.md#L184)). Aceita status de destino válidos de `OrderStatus` (`PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`).

#### 2) Listar webhooks do cliente — `GET /api/v1/customers/:customer_id/webhooks`

```http
GET /api/v1/customers/d1486c21-df76-4511-a34a-f61540bd381b/webhooks?page=1&pageSize=20 HTTP/1.1
Authorization: Bearer <JWT>
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "id": "b400216c-fd25-43fc-b55d-48ac8a117407",
      "customer_id": "d1486c21-df76-4511-a34a-f61540bd381b",
      "url": "https://cliente.example/webhooks/orders",
      "statuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "created_at": "2026-12-22T14:55:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

- **Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`.
- **Semântica:** reutiliza o helper [`paginated`](../src/shared/http/response.ts#L21-L23) (`page >= 1`, `pageSize` entre 1 e 100, padrão 20) e **nunca expõe `secret` nem `previous_secret`**.

#### 3) Editar webhook — `PATCH /api/v1/webhooks/:id`

```http
PATCH /api/v1/webhooks/b400216c-fd25-43fc-b55d-48ac8a117407 HTTP/1.1
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "statuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "b400216c-fd25-43fc-b55d-48ac8a117407",
  "customer_id": "d1486c21-df76-4511-a34a-f61540bd381b",
  "url": "https://cliente.example/webhooks/orders",
  "statuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "updated_at": "2026-12-22T15:10:00.000Z"
}
```

- **Status codes:** `200 OK`, `400 Bad Request` (`WEBHOOK_INVALID_URL` / `VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).
- **Semântica:** permite atualizar parcialmente `url` (obrigatório HTTPS), `statuses` e `active` ([09:21 Bruno](../TRANSCRICAO.md#L128), [09:33 Bruno](../TRANSCRICAO.md#L192)). Não retorna nem altera a secret.

#### 4) Remover webhook — `DELETE /api/v1/webhooks/:id`

```http
DELETE /api/v1/webhooks/b400216c-fd25-43fc-b55d-48ac8a117407 HTTP/1.1
Authorization: Bearer <JWT>
```

```http
HTTP/1.1 204 No Content
```

- **Status codes:** `204 No Content`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).
- **Semântica:** impede novas publicações na outbox para o endpoint removido ([09:33 Bruno](../TRANSCRICAO.md#L192)). O tratamento de eventos já pendentes na outbox está registrado nas [questões em aberto da RFC](RFC.md#questões-em-aberto).

#### 5) Rotacionar secret — `POST /api/v1/webhooks/:id/rotate-secret`

```http
POST /api/v1/webhooks/b400216c-fd25-43fc-b55d-48ac8a117407/rotate-secret HTTP/1.1
Authorization: Bearer <JWT>
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "b400216c-fd25-43fc-b55d-48ac8a117407",
  "secret": "segredo-ficticio-2",
  "previous_secret_valid_until": "2026-12-23T16:00:00.000Z"
}
```

- **Status codes:** `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).
- **Semântica:** gera uma nova secret para o endpoint e mantém a secret anterior válida em paralelo por **24 horas** (`previous_secret_valid_until = now + 24h`) para migração do receptor sem downtime; após 24 horas, a secret antiga expira ([09:21–09:22 Sofia](../TRANSCRICAO.md#L130-L134)).

#### 6) Consultar histórico de entregas — `GET /api/v1/webhooks/:id/deliveries`

```http
GET /api/v1/webhooks/b400216c-fd25-43fc-b55d-48ac8a117407/deliveries HTTP/1.1
Authorization: Bearer <JWT>
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "id": "7a89c1d2-3b4e-4f5a-9c6d-1234567890ab",
      "event_id": "ea2d36bb-70cb-4974-b0e0-aa93f4a54071",
      "attempt": 1,
      "success": true,
      "duration_ms": 84,
      "sent_at": "2026-12-22T15:00:02.000Z",
      "response": {
        "status": 200,
        "body": "{\"received\":true}"
      },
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
    }
  ]
}
```

- **Status codes:** `200 OK`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).
- **Semântica:** retorna as **últimas 100 entregas** do endpoint (da mais recente para a mais antiga), exibindo sucesso/falha, payload, response (ou `null` em caso de timeout/erro de rede) e tempo de resposta em ms ([09:34 Marcos](../TRANSCRICAO.md#L202)). Nunca expõe secrets ou cabeçalhos sensíveis.

#### 7) Replay manual de DLQ — `POST /api/v1/admin/webhooks/dead-letter/:id/replay`

```http
POST /api/v1/admin/webhooks/dead-letter/255ba0b1-7515-40e7-9c81-e54709348ccc/replay HTTP/1.1
Authorization: Bearer <JWT_ADMIN>
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{
  "dead_letter_id": "255ba0b1-7515-40e7-9c81-e54709348ccc",
  "event_id": "ea2d36bb-70cb-4974-b0e0-aa93f4a54071",
  "status": "PENDING"
}
```

- **Status codes:** `202 Accepted`, `401 Unauthorized`, `403 Forbidden` (usuário sem role `ADMIN`, via `requireRole('ADMIN')`), `404 Not Found` (`WEBHOOK_DEAD_LETTER_NOT_FOUND`), `409 Conflict` (`WEBHOOK_REPLAY_CONFLICT`, se a entrada já tiver sido reprocessada).
- **Semântica:** recoloca o evento como pendente na `webhook_outbox` para entrega assíncrona pelo worker e registra em auditoria quem executou o replay (`req.user.id`) ([09:18 Diego](../TRANSCRICAO.md#L114), [09:35–09:36 Diego/Sofia/Larissa](../TRANSCRICAO.md#L206-L212)).

### 6.3 Notificação de saída (Outbound Webhook)

Definido em [09:43–09:45 Diego/Bruno/Sofia](../TRANSCRICAO.md#L254-L266) e [ADR-004](adrs/ADR-004-hmac-sha256-por-endpoint.md):

- **Método e destino:** `POST` para a URL HTTPS cadastrada do cliente.
- **Cabeçalhos obrigatórios:**
  - `Content-Type: application/json`
  - `X-Event-Id`: UUID único do evento (idêntico a `event_id` no JSON), para deduplicação pelo cliente
  - `X-Webhook-Id`: UUID do cadastro de webhook que disparou o envio
  - `X-Timestamp`: timestamp ISO 8601 do momento do envio (para detecção opcional de replay attack pelo cliente)
  - `X-Signature`: HMAC-SHA256 em hexadecimal calculado sobre os bytes brutos UTF-8 do corpo da requisição usando a secret do endpoint
- **Teto de payload:** máximo **64 KB** (65.536 bytes em UTF-8); acima disso, sinalizar erro sem truncar e sem enviar ([09:23–09:24 Sofia/Diego/Larissa](../TRANSCRICAO.md#L140-L144)).

Exemplo verificável (HMAC-SHA256 calculado sobre o corpo UTF-8 abaixo com LF, sem quebra após `}`, usando a chave fictícia `segredo-ficticio-1`):

```http
POST /webhooks/orders HTTP/1.1
Host: cliente.example
Content-Type: application/json
X-Event-Id: ea2d36bb-70cb-4974-b0e0-aa93f4a54071
X-Webhook-Id: b400216c-fd25-43fc-b55d-48ac8a117407
X-Timestamp: 2026-12-22T15:00:02Z
X-Signature: sha256=360d55d2eff8f69998bb7e0f17bc9926320c7c5b1efd4adf2f1c51dd557130be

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

- **Semântica para o cliente receptor:** validar o HMAC-SHA256 sobre os bytes brutos antes de parsear o JSON; usar `X-Event-Id` para deduplicar entregas repetidas (*at-least-once*); consultar `GET /api/v1/orders/:id` quando precisar dos `items` do pedido. Durante o grace period de 24 h pós-rotação, a secret antiga e a nova permanecem válidas em paralelo (com formato final do cabeçalho sujeito à revisão de segurança de Sofia — ver [RFC](RFC.md#questões-em-aberto)).

## 7. Configuração e ambiente

- **Ambiente local existente:** baseado em [`.env.example`](../.env.example) (`DATABASE_URL`, `SHADOW_DATABASE_URL`, `JWT_SECRET`, `LOG_LEVEL`) e [`docker-compose.yml`](../docker-compose.yml) (MySQL 8.0 com healthcheck).
- **Novo comando e processo:** adicionar entrada `src/worker.ts` e script `"worker"` em [`package.json`](../package.json) (ex.: `tsx --env-file=.env src/worker.ts` / `node --env-file=.env dist/worker.js`) conforme [09:11 Larissa](../TRANSCRICAO.md#L72).
- **Variáveis de configuração (proposta com defaults da reunião):**
  - `WEBHOOK_POLL_INTERVAL_MS` (padrão `2000` — polling de 2 s)
  - `WEBHOOK_HTTP_TIMEOUT_MS` (padrão `10000` — timeout de 10 s)
  - `WEBHOOK_MAX_PAYLOAD_BYTES` (padrão `65536` — limite de 64 KB)
  - `WEBHOOK_BATCH_SIZE` (proposta: inteiro positivo pequeno, ex. `20`)
- **Atenção ao [`src/config/env.ts`](../src/config/env.ts#L3-L10):** o módulo atual exige `JWT_SECRET` (mínimo 16 caracteres) e `DATABASE_URL`. Recomenda-se separar a validação de env do worker para não acoplar o processo de consumo ao `JWT_SECRET` (que nunca deve ser usado para assinar webhooks).

## 8. Matriz de erros previstos e estratégias de resiliência

### 8.1 Matriz de erros previstos

Todos os erros de domínio do módulo estendem [`AppError`](../src/shared/errors/app-error.ts#L3-L16) e seguem o prefixo obrigatório **`WEBHOOK_`** ([09:28–09:29 Bruno/Larissa](../TRANSCRICAO.md#L170-L172)). Os três primeiros códigos foram nomeados literalmente na reunião; os demais completam os fluxos previstos no desenho.

| Código | HTTP / Contexto | Condição | Tratamento esperado |
| --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | `404` (API) | Endpoint não encontrado por ID | Retornar erro padronizado pelo `errorMiddleware`, sem efeitos colaterais. |
| `WEBHOOK_INVALID_URL` | `400` (API) | URL malformada ou sem protocolo `https://` | Recusar criação/edição; traduzir falha Zod de URL no módulo para emitir este código em vez do genérico `VALIDATION_ERROR`. |
| `WEBHOOK_SECRET_REQUIRED` | `500` / Worker | Endpoint sem secret válida para assinatura | Impedir envio sem assinatura, registrar falha/log de erro e alertar operação. |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | `500` (Publicação) | Snapshot serializado excede 64 KB (65.536 bytes) | Sinalizar erro sem truncar e sem enviar; reverter transação de publicação. |
| `WEBHOOK_OUTBOX_FAILED` | `500` (Publicação) | Erro ao consultar assinantes ou gravar na `webhook_outbox` | Propagar erro para rollback integral da transação de `changeStatus` (ocultando detalhes internos do banco na resposta HTTP). |
| `WEBHOOK_DELIVERY_TIMEOUT` | Worker | Receptor não responde dentro de 10 segundos | Abortar requisição HTTP, gravar tentativa em `webhook_deliveries` e aplicar política de retry/DLQ. |
| `WEBHOOK_DELIVERY_FAILED` | Worker | Erro de rede/TLS ou resposta HTTP de falha do receptor | Gravar status/motivo em `webhook_deliveries` e aplicar política de retry/DLQ. |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | `404` (API Admin) | Entrada de DLQ inexistente no replay | Retornar `404`, sem criar linha na outbox. |
| `WEBHOOK_REPLAY_CONFLICT` | `409` (API Admin) | Entrada da DLQ já reprocessada (proposta anti-duplicação) | Rejeitar replay duplicado concorrente, sem duplicar pendência. |

Exemplo de envelope retornado pelo [`errorMiddleware`](../src/middlewares/error.middleware.ts#L15-L24):

```json
{
  "error": {
    "code": "WEBHOOK_INVALID_URL",
    "message": "Webhook URL must use HTTPS",
    "details": [{ "path": "url", "message": "Expected https:// protocol" }]
  }
}
```

Os erros existentes da aplicação permanecem inalterados: `401 UNAUTHORIZED`, `403 FORBIDDEN`, `400 VALIDATION_ERROR`, `409 INVALID_STATUS_TRANSITION`, `422 INSUFFICIENT_STOCK` e traduções Prisma (`P2002` → `409`, `P2025` → `404`).

### 8.2 Estratégias de resiliência

- **Fail-closed antes do commit:** qualquer falha ao consultar endpoints elegíveis, validar o limite de 64 KB ou inserir na `webhook_outbox` reverte integralmente `OrderService.changeStatus` (pedido, estoque e histórico), garantindo ausência de divergência ([09:40 Bruno](../TRANSCRICAO.md#L238)).
- **Isolamento pós-commit:** uma vez commitado o pedido, falhas de rede, timeouts de 10 s ou indisponibilidade do cliente nunca desfazem a mudança de status ([09:04 Bruno](../TRANSCRICAO.md#L36)).
- **Timeouts, retries e backoff:** timeout fixo de **10 s** por tentativa (`AbortController`), backoff exponencial de **1m / 5m / 30m / 2h / 12h** (teto de 5 tentativas conforme a reunião) para absorver manutenções planejadas sem retry indefinido ([09:15–09:17 Diego](../TRANSCRICAO.md#L92-L108)).
- **Fallback estrutural (DLQ + Replay):** esgotados os retries, o evento é preservado em `webhook_dead_letter` para investigação e reprocessamento manual por `ADMIN`. Não existe fallback por e-mail nesta fase ([09:37 Larissa](../TRANSCRICAO.md#L220)).
- **Indisponibilidade temporária do MySQL no worker (proposta):** o loop captura erros de conexão, registra log `error` via Pino e aguarda o próximo ciclo de polling sem encerrar o processo em falhas transitórias, reconciliando itens que tenham ficado em `PROCESSING` após eventual reinício inesperado.

## 9. Observabilidade

Reaproveita o logger Pino ([`src/shared/logger/index.ts`](../src/shared/logger/index.ts)) e `X-Request-Id` ([`src/middlewares/request-logger.middleware.ts`](../src/middlewares/request-logger.middleware.ts)). Como o repositório atual não possui backend de métricas nem tracing configurados, os indicadores e spans abaixo representam a especificação de instrumentação proposta para suportar os objetivos operacionais.

### Métricas propostas
- `webhook_events_published_total` e `webhook_publish_errors_total`: volume de eventos gravados na outbox e falhas que causaram rollback em `changeStatus`.
- `webhook_outbox_pending_count` e `webhook_outbox_oldest_pending_age_seconds`: profundidade da fila e atraso do evento pendente mais antigo (sinal direto para a meta de `< 10 s`).
- `webhook_delivery_attempts_total{result}` (`success`, `http_error`, `timeout`, `network_error`) e histograma `webhook_delivery_duration_ms`: taxa de sucesso, timeouts de 10 s e latência p95/p99 dos destinos.
- `webhook_dead_letter_total` e `webhook_dlq_replays_total`: volume de eventos movidos à DLQ e reprocessamentos administrativos.

### Logs estruturados (Pino)
- Emitir logs JSON com `service`, `requestId` (quando originado na API), `event_id`, `webhook_id`, `order_id`, `attempt`, `statusCode` / `errorCode` e `durationMs`.
- Níveis: `info` para entrega concluída, criação/rotação de endpoint e replay administrativo; `warn` para falhas recuperáveis agendadas para retry; `error` para envio à DLQ, `WEBHOOK_SECRET_REQUIRED`, `WEBHOOK_PAYLOAD_TOO_LARGE` e falhas de banco. Evitar log `info` em ciclos de polling vazios.
- **Auditoria obrigatória de replay:** registrar explicitamente `action: 'webhook_dlq_replay'`, `adminUserId: req.user.id`, `deadLetterId`, `eventId`, `requestId` e timestamp ([09:36 Sofia](../TRANSCRICAO.md#L210)).
- **Segurança de logs (crítico):** atualizar `redactPaths` em [`src/shared/logger/index.ts`](../src/shared/logger/index.ts#L4-L11) para incluir `*.secret`, `*.previousSecret`, `*.previous_secret` e cabeçalhos `x-signature`, impedindo vazamento de credenciais.

### Tracing distribuído
- Propagar contexto de correlação da transação de `OrderService.changeStatus` até a inserção na `webhook_outbox` (gravando `trace_id` / `request_id` se habilitado) e criar um span filho por ciclo de envio e tentativa HTTP no worker, permitindo rastrear a latência fim-a-fim (commit → polling → resposta HTTP).

## 10. Dependências e compatibilidade

Versões verificadas diretamente em [`package.json`](../package.json) e [`docker-compose.yml`](../docker-compose.yml):

| Componente | Versão no repositório | Uso no módulo de webhooks |
| --- | --- | --- |
| Node.js | `>= 20` | Runtime ESM para API e worker (`crypto.createHmac`, `fetch`/`AbortController`). |
| TypeScript | `5.6.3` | Tipagem estrita do módulo e do ponto de entrada `src/worker.ts`. |
| MySQL | `8.0` | Banco transacional para `webhook_endpoints`, `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter`. |
| Prisma / `@prisma/client` | `5.22.0` | Migrações e transações (`$transaction`), instância separada no worker. |
| Express | `4.21.1` | Rotas CRUD, histórico e replay administrativo em `/api/v1`. |
| Zod | `3.23.8` | Validação de URL HTTPS, UUIDs, filtros de status e paginação. |
| `jsonwebtoken` | `9.0.2` | Middleware `authenticate` e `requireRole('ADMIN')`. |
| `uuid` | `11.0.3` | Geração de `event_id` e chaves primárias UUID. |
| Pino / `pino-http` | `9.5.0` / `10.3.0` | Logging estruturado na API e no worker. |
| Vitest / Supertest | `2.1.4` / `7.0.0` | Testes de integração, atomicidade, contratos HTTP e worker. |

**Compatibilidade:** nenhuma rota ou payload existente de `/api/v1/orders`, `/api/v1/customers`, `/api/v1/products`, `/api/v1/users` ou `/api/v1/auth` sofre quebra de contrato. As novas tabelas serão introduzidas por migração aditiva do Prisma.

## 11. Critérios de aceite técnicos

Adaptar [`tests/setup.ts`](../tests/setup.ts#L8-L16) para limpar as novas tabelas de webhooks antes de `order`, `customer` e `user`, mantendo intactos os testes de regressão em [`tests/orders.test.ts`](../tests/orders.test.ts) e [`tests/auth.test.ts`](../tests/auth.test.ts).

- [ ] **Atomicidade e rollback:** em `PENDING → PAID` e `PAID → CANCELLED`, simular falha na inserção da `webhook_outbox` e confirmar rollback integral de pedido, `order_status_history`, `stockQuantity` e outbox.
- [ ] **Filtro na inserção:** com endpoints assinando status distintos, confirmar inserção na outbox apenas para endpoints ativos do cliente inscritos em `toStatus`; sem interessados, confirmar `200` com zero linhas inseridas.
- [ ] **Snapshot enxuto e teto de 64 KB:** avançar o pedido para `SHIPPED` antes do consumo do evento `PAID` e validar que o snapshot entregue preserva `from_status: PENDING`, `to_status: PAID`, todos os 9 campos obrigatórios e ausência de `items`. Validar erro `WEBHOOK_PAYLOAD_TOO_LARGE` sem envio truncado acima de 64 KB.
- [ ] **CRUD e validações:** cobrir os 7 endpoints com Supertest, validando `401` sem JWT, `400 WEBHOOK_INVALID_URL` para `http://`, geração de secrets distintas por endpoint, omissão de secrets em `GET` e retorno das últimas 100 entregas em `GET /webhooks/:id/deliveries`.
- [ ] **HMAC-SHA256 e rotação 24 h:** validar os 5 cabeçalhos de saída, a verificação do HMAC sobre bytes brutos, a rejeição em adulteração de 1 byte e a validade paralela da secret antiga e nova durante 24 horas após `rotate-secret`, expirando a antiga ao fim da janela.
- [ ] **Worker isolado, polling 2 s e latência `< 10 s`:** confirmar execução em processo separado (`src/worker.ts`) sem interrupção ao reiniciar a API, polling a cada 2 s e entrega abaixo de 10 s para receptor saudável.
- [ ] **At-least-once, timeout 10 s, backoff e DLQ:** simular perda de resposta confirmando preservação de `X-Event-Id` na repetição; simular timeout de 10 s e indisponibilidade contínua verificando progressão `1m/5m/30m/2h/12h` e movimentação para `webhook_dead_letter` com payload, motivo e timestamp.
- [ ] **Replay administrativo e auditoria:** confirmar `403` para `OPERATOR` e `202` para `ADMIN` em `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, recolocação como `PENDING` na outbox e registro do `req.user.id` na auditoria.
- [ ] **Segurança de logs e revisão:** confirmar zero ocorrências de secrets fictícias nos logs Pino e conclusão da revisão de segurança de Sofia (mínimo de 2 dias úteis antes do deploy).

## 12. Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação | Contingência |
| --- | --- | --- | --- | --- |
| **Acesso cruzado entre clientes ou autoatribuição de `ADMIN`** ([`auth.schemas.ts`](../src/modules/auth/auth.schemas.ts#L3-L8), [`schema.prisma`](../prisma/schema.prisma#L25-L54)) | Alta | Exposição ou alteração indevida de endpoints/entregas de outro cliente ou replay não autorizado | Tratar a questão de isolamento por tenant e endurecimento de `/auth/register` com Segurança na revisão da RFC ([ADR-007](adrs/ADR-007-autorizacao-e-replay-administrativo.md)). | Restringir operação inicial a usuários internos confiáveis e auditar acessos/replays. |
| **Vazamento de secret em logs** ([`logger/index.ts`](../src/shared/logger/index.ts#L4-L11)) | Média | Forjamento de webhooks assinados para o endpoint comprometido | Adicionar `*.secret` e campos correlatos em `redactPaths` e revisar na auditoria de 2 dias úteis da Sofia. | Rotacionar a secret do endpoint afetado e limpar logs expostos. |
| **Destinos lentos ou picos de volume degradando latência `< 10 s` e MySQL** | Alta | Atraso na fila do worker único e pressão de conexões no banco de pedidos | Índices em `(status, created_at)`, lotes pequenos, timeout de 10 s e teste exploratório de 50 mudanças/min ([09:38 Diego](../TRANSCRICAO.md#L224)). | Ajustar tamanho de lote/pool e antecipar decisão de rate limiting por cliente. |
| **Crescimento contínuo da `webhook_outbox` e `webhook_deliveries`** | Média | Degradação progressiva das consultas no MySQL de pedidos | Monitorar tamanho das tabelas e índices desde o lançamento. | Priorizar a política de arquivamento (ex.: 30 dias citada em [09:08 Diego](../TRANSCRICAO.md#L56)). |
| **Cliente sem deduplicação por `X-Event-Id`** | Média | Efeitos duplicados no receptor em caso de timeout/perda de resposta | Documentar *at-least-once* com destaque no portal de desenvolvedor ([09:26 Marcos](../TRANSCRICAO.md#L156)). | Orientar conciliação usando `GET /webhooks/:id/deliveries` antes de acionar replay. |
| **Falha de atomicidade em `changeStatus`** | Baixa | Status atualizado sem evento na outbox (ou evento de transação revertida) | Passar `tx` para `publishWebhookEvent` e cobrir rollback com testes automatizados de injeção de falha. | Reconciliar `order_status_history` com `webhook_outbox` para o intervalo afetado. |
