# ADR-008: Snapshot do payload renderizado na inserção na outbox

## Status

Aceito — 2026-12-21

**ADRs relacionados:**
- [ADR-001: Outbox transacional no MySQL](./ADR-001-outbox-transacional-no-mysql.md)
- [ADR-004: Autenticação HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h](./ADR-004-hmac-sha256-por-endpoint.md)
- [ADR-005: Garantia de entrega at-least-once com `X-Event-Id`](./ADR-005-entrega-at-least-once.md)

## Contexto

Um pedido pode sofrer transições sucessivas em segundos (por exemplo, `PAID` → `PROCESSING` → `SHIPPED`) antes de o worker consumir o primeiro evento ou durante uma janela de retries de horas. Em [`prisma/schema.prisma`](../../prisma/schema.prisma#L74-L131), `Order` guarda apenas o estado atual, enquanto `OrderStatusHistory` guarda as transições com `onDelete: Cascade` caso o pedido seja excluído em `PENDING` ou `CANCELLED` ([`OrderService.delete`](../../src/modules/orders/order.service.ts#L181-L192)).

Ao final da reunião, surgiu a questão sobre se a `webhook_outbox` deveria armazenar o JSON do evento já renderizado na inserção ou apenas o `order_id` para montar o payload no momento do envio.

## Decisão

Persistir o **snapshot do payload JSON já renderizado no momento da inserção na `webhook_outbox`**, mantendo o formato enxuto definido na reunião.

- O payload de `order.status_changed` contém exatamente: `event_id`, `event_type`, `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents`.
- A lista de `items` do pedido **não é enviada** no webhook para manter o payload enxuto; clientes que precisarem de detalhes consultam `GET /orders/:id`.
- O tamanho máximo do payload é de **64 KB**, devendo sinalizar erro (sem truncar e sem enviar) caso ultrapasse o limite.
- O `timestamp` no JSON registra o momento do evento, enquanto o header `X-Timestamp` informa o momento do envio de cada tentativa.

## Alternativas Consideradas

### 1. Armazenar apenas `order_id` na outbox e renderizar o payload no envio
- **Prós:** Reduz o espaço ocupado por linha na `webhook_outbox` e evita duplicar atributos do pedido no banco.
- **Contras e motivo do descarte:** Se o pedido mudar de status novamente antes da entrega ou durante retries, o payload montado tardiamente refletiria o estado posterior e não o da transição original, gerando inconsistências. Além disso, exigiria consultas extras ao pedido em cada tentativa e falharia se o pedido fosse excluído após cancelamento (pois `OrderStatusHistory` usa `onDelete: Cascade`). Descartada por Larissa, Diego e Bruno.

## Consequências

### Positivas
- Fidelidade histórica garantida: cada evento descreve exatamente a transição ocorrida naquele instante, mesmo se entregue horas depois em retry ou replay.
- Elimina leituras adicionais nas tabelas `orders` e `order_status_history` durante o polling e retentativas do worker.
- O payload persistido na outbox e na DLQ funciona como evidência fiel para o histórico de entregas (`GET /webhooks/:id/deliveries`) e depuração.
- Manter `items` fora do JSON mantém o tamanho muito abaixo do teto de 64 KB.

### Negativas e trade-offs
- **Maior consumo de armazenamento:** Armazena o JSON renderizado por evento na outbox, na DLQ e no histórico de entregas.
- **Evolução de contrato em voo:** Alterações futuras no formato do evento precisam manter compatibilidade no worker com snapshots antigos ainda pendentes ou na DLQ.
- **Ciclo de vida do endpoint em aberto:** O snapshot congela o conteúdo do evento, mas o tratamento de pendências quando a URL ou o estado ativo do endpoint é alterado/removido permanece como questão em aberto em [RFC.md](../RFC.md#questões-em-aberto).

## Referências

- [TRANSCRICAO.md (09:23–09:24)](../../TRANSCRICAO.md#L138-L144) — Limite de 64 KB com erro sem truncamento.
- [TRANSCRICAO.md (09:43–09:44)](../../TRANSCRICAO.md#L254-L262) — Formato enxuto do payload sem `items`, consulta a `GET /orders/:id` e header `X-Timestamp`.
- [TRANSCRICAO.md (09:51–09:52)](../../TRANSCRICAO.md#L308-L314) — Decisão de snapshot renderizado na inserção.
- [`prisma/schema.prisma`](../../prisma/schema.prisma#L74-L131) — Modelos `Order`, `OrderItem` e `OrderStatusHistory` com `onDelete: Cascade`.
- [`src/modules/orders/order.service.ts`](../../src/modules/orders/order.service.ts#L126-L192) — Transição em `changeStatus` e exclusão em `delete`.
- [`src/modules/orders/order.repository.ts`](../../src/modules/orders/order.repository.ts#L47-L60) — Consulta completa do pedido (`findByIdWithRelations`).
- [`src/modules/orders/order.status.ts`](../../src/modules/orders/order.status.ts#L3-L10) — Máquina de estados do pedido.
