# ADR-001: Outbox transacional no MySQL

## Status

Aceito — 2026-12-21

**ADRs relacionados:**
- [ADR-002: Worker separado com polling a cada 2 segundos](./ADR-002-worker-separado-com-polling.md)
- [ADR-006: Módulo de webhooks e reuso dos padrões existentes do OMS](./ADR-006-modulo-de-webhooks.md)
- [ADR-008: Snapshot do payload renderizado na inserção na outbox](./ADR-008-snapshot-do-evento.md)

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) consultam `GET /orders` periodicamente para detectar mudanças de status e precisam de notificações de saída com latência inferior a 10 segundos.

No código atual, [`OrderService.changeStatus`](../../src/modules/orders/order.service.ts#L126-L179) valida a transição, debita ou repõe `stockQuantity` dos produtos quando aplicável, atualiza `orders` e insere o registro em `order_status_history` dentro de uma transação Prisma (`$transaction`). Executar uma chamada HTTP externa dentro dessa transação travaria a operação de pedidos sempre que um cliente estivesse lento ou fora do ar. Por outro lado, disparar ou gravar o evento fora da transação permitiria que o status mudasse sem que o evento de notificação fosse registrado em caso de falha ou queda do processo.

## Decisão

Adotar o **padrão Outbox no MySQL existente**, inserindo os eventos de notificação na tabela `webhook_outbox` dentro da **mesma transação SQL** que atualiza `orders`, `order_status_history` e estoque.

- O serviço de pedidos delegará a publicação à função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, passando o cliente transacional `tx` da operação em curso.
- A filtragem pelos status configurados nos webhooks ativos do cliente ocorre **na inserção**: se nenhum endpoint assinar o novo status, nenhuma linha é gravada na outbox.
- Cada registro da `webhook_outbox` usa identificador **UUID**, seguindo o padrão do restante do banco Prisma.
- A tabela possuirá índices no campo de status (`pendente`, `processando`, `falhou`, `entregue`) e em `created_at` para leitura em lotes pequenos pelo worker.
- Se a inserção na `webhook_outbox` falhar, toda a transação sofre rollback — garantindo que não exista mudança de status confirmada sem evento devido registrado, nem evento órfão de transação revertida.

| Situação em `changeStatus` | Efeito ao término da transação |
| --- | --- |
| Transição inválida ou estoque insuficiente | Nenhuma alteração em pedido, estoque, histórico ou outbox. |
| Transição válida sem webhooks assinando o novo status | Pedido, histórico e estoque confirmados; nenhuma linha criada na outbox. |
| Transição válida com webhooks elegíveis | Pedido, histórico, estoque e eventos confirmados atomicamente no mesmo commit. |
| Falha ao inserir na `webhook_outbox` | Rollback completo de pedido, histórico, estoque e outbox. |

## Alternativas Consideradas

### 1. Envio HTTP síncrono dentro do `OrderService.changeStatus`
- **Prós:** Permite conhecer imediatamente a resposta do receptor sem tabela intermediária nem worker.
- **Contras e motivo do descarte:** A transação de mudança de status já envolve `orders`, `order_status_history` e `stockQuantity`. Um cliente lento bloquearia a transação e a indisponibilidade de um terceiro forçaria uma decisão inviável sobre dar rollback ou ignorar a falha na mudança de status. Descartada explicitamente por Bruno, Larissa e Diego.

### 2. Fila externa com Redis Streams
- **Prós:** Desacopla a carga de leitura dos eventos do banco relacional MySQL.
- **Contras e motivo do descarte:** Introduziria nova infraestrutura (Redis Cluster) para um time pequeno operar (*overengineering*), além de não compartilhar a transação SQL do MySQL sem coordenação adicional. Descartada por Larissa e Diego.

## Consequências

### Positivas
- Garantia transacional forte: todo commit de mudança de status com assinantes elegíveis registra o evento correspondente, e todo rollback remove o evento junto.
- Reaproveita o MySQL 8.0 e o Prisma já operados pela equipe, sem adicionar brokers ou nova infraestrutura.
- Isola a disponibilidade da operação de pedidos de lentidão ou indisponibilidade dos sistemas externos dos clientes.
- A filtragem na inserção evita gravar linhas desnecessárias quando nenhum webhook assina determinado status.

### Negativas e trade-offs
- **Custo adicional na transação de pedidos:** A consulta aos endpoints elegíveis e a inserção na outbox ampliam o trabalho executado dentro do `$transaction` de `changeStatus`.
- **Crescimento da tabela no banco de pedidos:** Eventos entregues se acumulam no mesmo MySQL operacional; o arquivamento após cerca de 30 dias foi citado na reunião como ideia futura e deixado fora do escopo desta fase (registrado como questão em aberto em [RFC.md](../RFC.md#questões-em-aberto)).
- **Auditoria distinta entre histórico e outbox:** Como transições sem assinantes não geram linhas na outbox, o número de eventos não corresponde 1:1 a `order_status_history`.

## Referências

- [TRANSCRICAO.md (09:00–09:08)](../../TRANSCRICAO.md#L18-L58) — Contexto dos clientes, descarte de síncrono e Redis Streams, definição da outbox no MySQL e índices.
- [TRANSCRICAO.md (09:33–09:34)](../../TRANSCRICAO.md#L194-L200) — Filtragem de eventos por status na inserção da outbox.
- [TRANSCRICAO.md (09:40–09:41)](../../TRANSCRICAO.md#L238-L244) — Atomicidade no `changeStatus` e função `publishWebhookEvent(tx, ...)`.
- [TRANSCRICAO.md (09:51)](../../TRANSCRICAO.md#L302-L306) — Identificador UUID na outbox.
- [`src/modules/orders/order.service.ts`](../../src/modules/orders/order.service.ts#L126-L179) — Transação atual de `OrderService.changeStatus`.
- [`src/modules/orders/order.status.ts`](../../src/modules/orders/order.status.ts#L3-L37) — Regras de transição e movimentação de estoque.
- [`prisma/schema.prisma`](../../prisma/schema.prisma#L1-L138) — Provider MySQL e convenção `@default(uuid())`.
