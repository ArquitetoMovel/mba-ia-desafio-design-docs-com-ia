# ADR-007: Autenticação JWT no CRUD e autorização `ADMIN` com auditoria no replay de DLQ

## Status

Aceito — 2026-12-21

**ADRs relacionados:**
- [ADR-003: Política de retry com backoff exponencial e DLQ em tabela separada](./ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: Autenticação HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h](./ADR-004-hmac-sha256-por-endpoint.md)
- [ADR-006: Módulo de webhooks e reuso dos padrões existentes do OMS](./ADR-006-modulo-de-webhooks.md)

## Contexto

Durante o levantamento funcional, Produto inicialmente propôs inferir `customer_id` diretamente do JWT na criação do webhook. Engenharia apontou que, no OMS atual, o token JWT autentica o usuário operador (`User`), e não o cliente B2B (`Customer`). Em [`src/middlewares/auth.middleware.ts`](../../src/middlewares/auth.middleware.ts#L19-L47), o payload do JWT contém apenas `sub` (ID do usuário), `email` e `role` (`ADMIN` ou `OPERATOR`).

Além disso, o replay manual da DLQ recoloca eventos na fila de saída e dispara novas requisições externas, exigindo governança mais restrita do que o CRUD comum de configuração.

## Decisão

Reutilizar a autenticação JWT existente do OMS para todas as rotas de webhooks, passando **`customer_id` explicitamente na requisição** e restringindo o **replay de DLQ à role `ADMIN` com auditoria**.

- **CRUD, rotação e histórico de entregas:** endpoints autenticados via middleware `authenticate` ([`src/middlewares/auth.middleware.ts`](../../src/middlewares/auth.middleware.ts#L27-L47)), recebendo `customer_id` no body ou no path (não inferido do JWT) e liberados para qualquer role autenticada (`OPERATOR` ou `ADMIN`) nesta primeira fase, com possibilidade de endurecimento futuro conforme alinhado por Segurança.
- **Replay administrativo de DLQ:** `POST /admin/webhooks/dead-letter/:id/replay` exige `authenticate` seguido de `requireRole('ADMIN')` ([`src/middlewares/auth.middleware.ts`](../../src/middlewares/auth.middleware.ts#L49-L61)).
- **Auditoria do replay:** o endpoint administrativo deve registrar quem solicitou o replay (identidade do usuário administrador), para fins de auditoria.

## Alternativas Consideradas

### 1. Inferir `customer_id` diretamente do JWT atual
- **Prós:** Evitaria informar `customer_id` no path ou no body das chamadas de cadastro e listagem.
- **Contras e motivo do descarte:** O JWT atual identifica o usuário operador (`User`), não o `Customer` ([`prisma/schema.prisma`](../../prisma/schema.prisma#L25-L54)). Usá-lo diretamente confundiria entidades distintas ou exigiria refatorar a emissão de tokens e o modelo de identidade antes da entrega. Descartada por Bruno e Larissa.

### 2. Liberar o replay da DLQ para qualquer role autenticada
- **Prós:** Controle de acesso uniforme em todas as rotas de webhooks.
- **Contras e motivo do descarte:** Manipular a fila de falhas e provocar reenvios em massa não é atribuição de operador comum. Descartada explicitamente por Sofia e Larissa.

## Consequências

### Positivas
- Aproveita integralmente `authenticate` e `requireRole` já implementados e testados no OMS, mantendo o prazo estimado de 3 sprints.
- Separa claramente a operação rotineira de configuração da intervenção sensível de reprocessamento da DLQ, garantindo rastreabilidade do ator no replay.
- Evita o erro de modelagem de confundir `req.user.id` (`User`) com `customer_id` (`Customer`).

### Negativas e trade-offs
- **Lacuna de isolamento por cliente (tenant) no código atual:** Como [`prisma/schema.prisma`](../../prisma/schema.prisma#L25-L54) não possui vínculo entre `User` e `Customer`, liberar o CRUD a qualquer usuário autenticado recebendo `customer_id` no request não impede, por si só, que um operador acesse configurações de outro cliente.
- **Autoatribuição de papel no cadastro público atual:** Em [`src/modules/auth/auth.schemas.ts`](../../src/modules/auth/auth.schemas.ts#L3-L8), `POST /api/v1/auth/register` aceita `role: 'ADMIN'`, o que enfraquece a proteção de `requireRole('ADMIN')` se não for revisado. Ambos os pontos foram sinalizados em [RFC.md](../RFC.md#questões-em-aberto) e nos riscos do FDD/PRD para decisão junto à equipe de Segurança.

## Referências

- [TRANSCRICAO.md (09:31–09:32)](../../TRANSCRICAO.md#L184-L190) — JWT do operador e passagem explícita de `customer_id` no body ou no path.
- [TRANSCRICAO.md (09:35–09:37)](../../TRANSCRICAO.md#L204-L216) — Role `ADMIN` via `requireRole`, auditoria no replay e liberação inicial do CRUD para qualquer role autenticada.
- [`src/middlewares/auth.middleware.ts`](../../src/middlewares/auth.middleware.ts#L19-L61) — Payload JWT, `authenticate` e `requireRole`.
- [`prisma/schema.prisma`](../../prisma/schema.prisma#L25-L54) — Modelos `User` e `Customer` sem relação de tenant.
- [`src/modules/auth/auth.routes.ts`](../../src/modules/auth/auth.routes.ts#L7-L13) — Rota pública `/register`.
- [`src/modules/auth/auth.schemas.ts`](../../src/modules/auth/auth.schemas.ts#L3-L8) — Schema `registerSchema` aceitando `ADMIN` e `OPERATOR`.
