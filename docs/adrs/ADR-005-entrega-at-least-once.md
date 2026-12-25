# ADR-005: Garantia de entrega at-least-once com `X-Event-Id`

## Status

Aceito — 2026-12-21

**ADRs relacionados:**
- [ADR-003: Política de retry com backoff exponencial e DLQ em tabela separada](./ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: Autenticação HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h](./ADR-004-hmac-sha256-por-endpoint.md)
- [ADR-008: Snapshot do payload renderizado na inserção na outbox](./ADR-008-snapshot-do-evento.md)

## Contexto

Em comunicações HTTP distribuídas com retentativas automáticas, o receptor pode processar uma notificação com sucesso, mas a conexão cair antes da resposta chegar ao worker (ou o worker falhar antes de marcar o evento como entregue no MySQL). Nessas situações, uma nova tentativa enviará o mesmo evento novamente.

Como um mesmo pedido passa por múltiplas transições válidas no ciclo de vida ([`src/modules/orders/order.status.ts`](../../src/modules/orders/order.status.ts#L3-L10)), o cliente não pode deduplicar apenas por `order_id` — precisa distinguir repetições de um mesmo evento de novas mudanças de status do mesmo pedido.

## Decisão

Adotar **garantia de entrega *at-least-once*** com um identificador único por evento (`UUID`) gerado no momento da inserção na `webhook_outbox` e enviado no header **`X-Event-Id`** (e no campo `event_id` do payload JSON).

- O mesmo `event_id` é preservado em todas as tentativas de entrega daquele evento.
- A deduplicação (idempotência) fica sob responsabilidade do sistema receptor, utilizando o `X-Event-Id`.
- Produto documentará essa responsabilidade com destaque no portal de desenvolvedor para os clientes integradores.

## Alternativas Consideradas

### 1. Garantia *exactly-once* coordenada entre emissor e receptor
- **Prós:** Reduziria o risco de o cliente processar efeitos duplicados sem manter controle local de idempotência.
- **Contras e motivo do descarte:** Exigiria coordenação transacional/distribuída dos dois lados (OMS e cada cliente externo), aumentando substancialmente a complexidade para um benefício que o padrão de mercado (*at-least-once* com `event_id`, usado por Stripe e GitHub) já resolve na quase totalidade dos casos. Descartada por Diego e Larissa.

### 2. Entrega única sem retentativas (*at-most-once*)
- **Prós:** Eliminaria duplicatas originadas por retentativas do emissor.
- **Contras e motivo do descarte:** Qualquer falha momentânea de rede causaria perda definitiva da notificação, contrariando o requisito de confiabilidade e a política de retry acordada na reunião.

## Consequências

### Positivas
- Permite reenvios seguros diante de timeouts, perdas de resposta e reinícios do worker sem acoplamento transacional com os sistemas dos clientes.
- Alinha a integração ao padrão amplamente conhecido de plataformas de webhooks (como Stripe e GitHub).
- Distingue claramente repetições do mesmo evento (mesmo `X-Event-Id`) de transições sucessivas do mesmo pedido (`X-Event-Id` distinto).

### Negativas e trade-offs
- **Responsabilidade transferida ao cliente:** Conforme apontado por Sofia na reunião, cada receptor precisa armazenar e consultar os `event_id` já processados para garantir idempotência.
- **Dependência de documentação clara:** Sem orientação adequada no portal de desenvolvedor, integrações ingênuas podem executar ações duplicadas ao receber uma retentativa.
- **Limitação em indisponibilidades permanentes:** Em combinação com o limite de retries do [ADR-003](./ADR-003-retry-com-backoff-e-dlq.md), eventos cujo receptor permaneça fora do ar por toda a janela vão para a DLQ e dependem de replay manual.

## Referências

- [TRANSCRICAO.md (09:24–09:26)](../../TRANSCRICAO.md#L146-L158) — Garantia at-least-once, geração de UUID na outbox, header `X-Event-Id`, descarte de exactly-once e documentação no portal.
- [TRANSCRICAO.md (09:43–09:44)](../../TRANSCRICAO.md#L256-L262) — Presença de `event_id` no payload e `X-Event-Id` nos headers.
- [`src/modules/orders/order.status.ts`](../../src/modules/orders/order.status.ts#L3-L10) — Ciclo de múltiplas transições de um mesmo pedido.
- [`prisma/schema.prisma`](../../prisma/schema.prisma#L74-L96) — Modelo `Order` e identificadores UUID.
