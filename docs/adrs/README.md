# Architecture Decision Records (ADRs)

Este diretório armazena os ADRs da feature **Sistema de Webhooks de Notificação de Pedidos**, nomeados no padrão `ADR-NNN-titulo-em-kebab-case.md` e estruturados no formato MADR.

| ADR | Decisão | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-outbox-transacional-no-mysql.md) | Outbox transacional no MySQL | Aceito |
| [ADR-002](ADR-002-worker-separado-com-polling.md) | Worker separado com polling a cada 2 segundos | Aceito |
| [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) | Política de retry com backoff exponencial e DLQ em tabela separada | Aceito |
| [ADR-004](ADR-004-hmac-sha256-por-endpoint.md) | Autenticação HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h | Aceito |
| [ADR-005](ADR-005-entrega-at-least-once.md) | Garantia de entrega at-least-once com `X-Event-Id` | Aceito |
| [ADR-006](ADR-006-modulo-de-webhooks.md) | Módulo de webhooks e reuso dos padrões existentes do OMS | Aceito |
| [ADR-007](ADR-007-autorizacao-e-replay-administrativo.md) | Autenticação JWT no CRUD e autorização `ADMIN` com auditoria no replay de DLQ | Aceito |
| [ADR-008](ADR-008-snapshot-do-evento.md) | Snapshot do payload renderizado na inserção na outbox | Aceito |
