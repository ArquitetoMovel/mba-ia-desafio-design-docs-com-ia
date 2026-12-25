# ADR-006: Módulo de webhooks e reuso dos padrões existentes do OMS

## Status

Aceito — 2026-12-21

**ADRs relacionados:**
- [ADR-001: Outbox transacional no MySQL](./ADR-001-outbox-transacional-no-mysql.md)
- [ADR-002: Worker separado com polling a cada 2 segundos](./ADR-002-worker-separado-com-polling.md)
- [ADR-007: Autenticação JWT no CRUD e autorização `ADMIN` com auditoria no replay de DLQ](./ADR-007-autorizacao-e-replay-administrativo.md)

## Contexto

O OMS possui uma arquitetura modular consistente em `src/modules/` (`auth`, `users`, `customers`, `products`, `orders`), onde cada domínio encapsula controller, service, repository, routes e schemas Zod. A composição ocorre em `buildControllers` ([`src/app.ts`](../../src/app.ts#L26-L53)) e as rotas são registradas sob `/api/v1` em `buildApiRouter` ([`src/routes/index.ts`](../../src/routes/index.ts#L21-L31)).

A aplicação já dispõe de infraestrutura compartilhada: hierarquia [`AppError`](../../src/shared/errors/app-error.ts#L1-L16) com códigos de erro de domínio (ex.: `INSUFFICIENT_STOCK`, `INVALID_STATUS_TRANSITION`), middleware centralizado [`errorMiddleware`](../../src/middlewares/error.middleware.ts#L14-L65) para `AppError`, Zod e Prisma, validação via [`validate`](../../src/middlewares/validate.middleware.ts#L11-L37) e logger estruturado Pino ([`src/shared/logger/index.ts`](../../src/shared/logger/index.ts#L13-L32)).

## Decisão

Reutilizar ao máximo os padrões arquiteturais e utilitários existentes, estruturando webhooks como um **novo módulo em `src/modules/webhooks`**.

- Organizar `src/modules/webhooks` seguindo o mesmo padrão dos demais módulos: controller, service, repository, routes e schemas Zod, além do arquivo com a lógica do processador (`webhook.worker.ts` ou `webhook.processor.ts`), mantendo `src/worker.ts` apenas como ponto de entrada do processo separado.
- Integrar com `OrderService.changeStatus` por meio de uma função dedicada `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `Prisma.TransactionClient`, evitando injetar o repositório completo de webhooks no módulo de pedidos.
- Criar classes/instâncias de erro derivadas de `AppError` usando exclusivamente o prefixo **`WEBHOOK_`** nos códigos (como `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`), aproveitando o `errorMiddleware` central sem alterar sua estrutura.
- Reaproveitar o logger Pino existente nos processos da API e do worker, sem introduzir novas bibliotecas de logging.

## Alternativas Consideradas

### 1. Embutir as regras de webhook dentro de `src/modules/orders`
- **Prós:** Mantém a gravação da outbox fisicamente próxima de `OrderService.changeStatus`.
- **Contras e motivo do descarte:** Mistura gestão de endpoints, secrets, assinaturas HMAC, histórico de entregas e DLQ ao domínio de pedidos, aumentando acoplamento e quebrando a organização modular do repositório.

### 2. Criar um serviço/repositório separado exclusivo para webhooks
- **Prós:** Ciclo de deploy e stack independentes para gestão e disparo de webhooks.
- **Contras e motivo do descarte:** Exigiria duplicar autenticação, validação, tratamento de erros e observabilidade, além de não permitir gravar na outbox dentro da transação Prisma do OMS sem acoplamento adicional.

## Consequências

### Positivas
- Curva de aprendizado mínima para a equipe: mantém exatamente a mesma estrutura de pastas, validação Zod, formato de respostas de erro e logging do restante do OMS.
- Fronteira limpa entre `orders` e `webhooks` via função `publishWebhookEvent(tx, ...)`, mantendo a atomicidade sem acoplamento excessivo.
- `errorMiddleware` trata automaticamente `AppError`, erros de validação Zod e erros Prisma nas novas rotas HTTP.

### Negativas e trade-offs
- **Acoplamento ao contrato transacional do Prisma:** `OrderService` passa a depender do contrato da função `publishWebhookEvent` e do repasse correto do `tx`; abrir uma transação paralela quebraria a garantia do [ADR-001](./ADR-001-outbox-transacional-no-mysql.md).
- **Tratamento distinto de erros no worker:** Como o worker roda fora do Express, ele não passa pelo `errorMiddleware` e precisa capturar, persistir e logar falhas diretamente com Pino.
- **Tradução de erros Zod para códigos `WEBHOOK_*`:** Como o middleware [`validate`](../../src/middlewares/validate.middleware.ts#L25-L33) converte falhas Zod no código genérico `VALIDATION_ERROR`, códigos específicos como `WEBHOOK_INVALID_URL` exigem tratamento explícito no módulo.

## Referências

- [TRANSCRICAO.md (09:27–09:30)](../../TRANSCRICAO.md#L160-L180) — Estrutura `src/modules/webhooks`, `src/worker.ts`, `AppError`, prefixo `WEBHOOK_`, Pino e `errorMiddleware`.
- [TRANSCRICAO.md (09:40–09:41)](../../TRANSCRICAO.md#L238-L244) — Função `publishWebhookEvent(tx, order, fromStatus, toStatus)`.
- [`src/app.ts`](../../src/app.ts#L26-L75) — Montagem de módulos em `buildControllers` e registro de middlewares.
- [`src/routes/index.ts`](../../src/routes/index.ts#L1-L31) — Registro central de rotas em `/api/v1`.
- [`src/modules/orders/order.service.ts`](../../src/modules/orders/order.service.ts#L126-L179) — Integração no método `changeStatus`.
- [`src/middlewares/error.middleware.ts`](../../src/middlewares/error.middleware.ts#L14-L65) — Middleware central de erros.
- [`src/shared/errors/app-error.ts`](../../src/shared/errors/app-error.ts#L1-L16) — Classe base `AppError`.
- [`src/shared/logger/index.ts`](../../src/shared/logger/index.ts#L13-L32) — Logger Pino compartilhado.
