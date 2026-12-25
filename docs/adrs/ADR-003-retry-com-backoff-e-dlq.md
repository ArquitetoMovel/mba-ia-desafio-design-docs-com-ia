# ADR-003: Política de retry com backoff exponencial e DLQ em tabela separada

## Status

Aceito — 2026-12-21

**ADRs relacionados:**
- [ADR-002: Worker separado com polling a cada 2 segundos](./ADR-002-worker-separado-com-polling.md)
- [ADR-005: Garantia de entrega at-least-once com `X-Event-Id`](./ADR-005-entrega-at-least-once.md)
- [ADR-007: Autenticação JWT no CRUD e autorização `ADMIN` com auditoria no replay de DLQ](./ADR-007-autorizacao-e-replay-administrativo.md)

## Contexto

Os endpoints receptores pertencem aos clientes B2B e podem ficar temporariamente fora do ar — inclusive por janelas de manutenção planejada de duas horas, conforme relato de Plataforma na reunião. Por outro lado, destinos abandonados ou quebrados permanentemente não podem permanecer em retry indefinido competindo com entregas saudáveis.

Além de definir o timeout por tentativa e a curva de retentativas, a equipe precisava decidir onde armazenar eventos que esgotam o limite de tentativas e como viabilizar diagnóstico e reprocessamento posterior.

## Decisão

Adotar **retry com backoff exponencial limitado** e **Dead Letter Queue (DLQ) persistida em tabela separada (`webhook_dead_letter`)**, com reprocessamento manual por endpoint administrativo.

- **Timeout HTTP:** chamadas que não respondem em **10 segundos** são tratadas como falha e encaminhadas para retry.
- **Política de retry e backoff:** **5 tentativas** com progressão de backoff exponencial de **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas** — cobrindo uma janela total de quase 15 horas (14 h 36 min) entre a primeira falha e a última tentativa.
- **Tabela dedicada de DLQ:** esgotado o limite de tentativas, o evento é movido para a tabela separada `webhook_dead_letter` preservando payload, motivo da falha e timestamp.
- **Reprocessamento manual:** disponibilizar o endpoint administrativo `POST /admin/webhooks/dead-letter/:id/replay` (com role `ADMIN` e auditoria conforme o [ADR-007](./ADR-007-autorizacao-e-replay-administrativo.md)), que recoloca o evento como pendente na `webhook_outbox`.

## Alternativas Consideradas

### 1. Retry indefinido com backoff
- **Prós:** Eventual recuperação automática mesmo após indisponibilidades de vários dias.
- **Contras e motivo do descarte:** Se um cliente descontinuar o endpoint, eventos ficam pendurados indefinidamente na fila consumindo recursos. Descartada por Diego.

### 2. Limite mais agressivo de 3 tentativas
- **Prós:** Encerra falhas mais rapidamente e reduz o volume em espera.
- **Contras e motivo do descarte:** 3 tentativas concentrariam a recuperação em cerca de 30 minutos, falhando em janelas reais de manutenção planejada de 2 horas já observadas em clientes. Sugerida por Bruno e descartada por Diego e Larissa.

### 3. Marcar falha terminal (`failed`) na própria tabela `webhook_outbox`
- **Prós:** Menor número de tabelas e dispensa movimentação de registros.
- **Contras e motivo do descarte:** Mistura a fila ativa de entrega com registros permanentes de diagnóstico e reprocessamento. Uma tabela separada mantém a leitura da outbox principal mais limpa e serve como evidência dedicada para debug e replay. Descartada por Diego e Bruno.

## Consequências

### Positivas
- Absorve indisponibilidades temporárias e janelas de manutenção planejada de várias horas sem intervenção humana.
- Mantém a tabela `webhook_outbox` enxuta para o polling do worker ao isolar falhas permanentes na `webhook_dead_letter`.
- Preserva evidências (payload, motivo e timestamp) para investigação técnica e permite reenvio controlado via replay administrativo.

### Negativas e trade-offs
- **Intervenção manual após ~15 horas:** Se um cliente permanecer fora do ar por toda a janela de retry, a recuperação depende de acionamento manual do endpoint de replay.
- **Sem notificação proativa por e-mail nesta fase:** Alertar o cliente por e-mail após falhas consecutivas foi explicitamente adiado para uma fase futura.
- **Pontos em aberto para fechamento na RFC:** A transcrição registra "total 5 tentativas" ao mesmo tempo em que lista 5 intervalos de backoff somando ~15 horas, e não especifica o tratamento por faixa de status HTTP (`2xx`/`3xx`/`4xx`/`5xx`); ambos os pontos constam em [RFC.md](../RFC.md#questões-em-aberto) para decisão antes da codificação.

## Referências

- [TRANSCRICAO.md (09:14–09:19)](../../TRANSCRICAO.md#L90-L116) — Definição das 5 tentativas, backoff `1m/5m/30m/2h/12h`, descarte de 3 tentativas e retry infinito, tabela `webhook_dead_letter` e replay manual.
- [TRANSCRICAO.md (09:35–09:37)](../../TRANSCRICAO.md#L204-L220) — Role `ADMIN` no replay e exclusão de alerta por e-mail desta fase.
- [TRANSCRICAO.md (09:42)](../../TRANSCRICAO.md#L248-L252) — Timeout de 10 segundos no worker.
- [TRANSCRICAO.md (09:48)](../../TRANSCRICAO.md#L282) — Confirmação no resumo final da reunião.
- [`src/middlewares/auth.middleware.ts`](../../src/middlewares/auth.middleware.ts#L49-L61) — Middleware `requireRole` reutilizado no endpoint administrativo.
