# ADR-008: Snapshot do evento na inserção na outbox

**Status:** Accepted

**Date:** 2026-12-21

**Related ADRs:**

- [ADR-001: Outbox transacional no MySQL](./0001-outbox-transacional-no-mysql.md)
- [ADR-004: HMAC-SHA256 e rotação de segredo por endpoint](./0004-hmac-sha256-por-endpoint.md)
- [ADR-005: Entrega at-least-once com X-Event-Id](./0005-entrega-at-least-once.md)

## Context and Problem Statement

Um pedido pode passar de `PAID` para `PROCESSING` e depois para
`SHIPPED` no intervalo entre duas consultas do worker. Se o evento
contiver apenas o identificador do pedido, uma leitura feita no envio
encontrará o mesmo status atual para as três notificações.

O OMS mantém o estado atual em `Order` e as transições em
`OrderStatusHistory`. O histórico guarda os estados anterior e novo,
mas outros campos da notificação, como o total em centavos e o número
do pedido, pertencem ao pedido.

Na conclusão da reunião, Bruno perguntou se o worker deveria montar
o corpo no envio ou recebê-lo pronto. A escolha afeta o significado
da mensagem que o cliente recebe, sobretudo quando há novas tentativas
horas depois da transição.

## Decision Drivers

- Preservar o significado de cada transição mesmo que o pedido avance
  antes de o worker iniciar o envio.
- Reproduzir o conteúdo do evento em novas tentativas.
- Evitar consultas adicionais ao pedido a cada tentativa de entrega.
- Restringir o volume de dados repetidos na outbox e enviados pela rede.

## Considered Options

1. Snapshot do evento na inserção na outbox
2. Renderização no envio a partir do identificador do pedido

## Decision Outcome

Escolhemos **Snapshot do evento na inserção na outbox** porque o serviço de
pedidos já conhece os dois estados no instante da transição.
Larissa propôs registrar o corpo pronto às 09:52 e Diego e Bruno
confirmaram a escolha após o resumo geral da reunião.

O publicador montará o JSON de `order.status_changed` na mesma
transação que registra a mudança. O evento guardará sua identidade,
o instante da ocorrência em ISO 8601, os identificadores de pedido
e cliente, o número do pedido, os estados de origem e destino
e o total em centavos.

| Campo ou grupo | Informação preservada |
| --- | --- |
| `event_id`, `event_type` e `timestamp` | Identidade, tipo e instante do evento. |
| `order_id`, `order_number` e `customer_id` | Pedido e cliente envolvidos. |
| `from_status` e `to_status` | Transição específica que gerou o aviso. |
| `total_cents` | Valor do pedido no momento da transição. |

Os itens ficam de fora. O cliente pode consultar `GET /orders/:id`
quando precisar dos detalhes atuais. O teto acordado é de 64 KB.
Acima desse limite, o OMS sinalizará erro sem truncar ou enviar o corpo.

O horário do evento permanece no JSON. O cabeçalho `X-Timestamp`
informa o horário de envio de cada tentativa. Essa diferença permite
distinguir uma ocorrência antiga de uma transmissão recente.

### Complemento da revisão da RFC em 24/12/2026

A [questão 6 da RFC](../RFC.md#mudanças-no-destino) separa os dados da
transição da configuração de entrega. O evento mantém o UUID, o corpo
e o vínculo ao `webhook_id` do tenant original. A cada envio, incluindo
retentativas e replay, o worker consulta esse cadastro.

- **Ativo.** Enviar para a URL HTTPS vigente. Alterar o filtro de status
  afeta somente as próximas publicações.
- **Inativo.** Suspender os envios sem consumir tentativas. A reativação
  libera as pendências elegíveis e preserva os horários futuros. Não criar
  retroativamente eventos de mudanças ocorridas durante a pausa.
- **Removido.** Encaminhar todas as pendências à DLQ, inclusive as pausadas
  ou em espera. Registrar o motivo sem simular uma chamada HTTP. Preservar
  o histórico e as entradas já existentes na DLQ, conforme o
  [ADR-003](./0003-retry-com-backoff-e-dlq.md).

## Pros and Cons of the Options

### Snapshot do evento na inserção na outbox

- **Vantagem.** Cada notificação descreve uma mudança específica,
  mesmo se a entrega atrasar por horas.
- **Vantagem.** A tentativa seguinte pode recuperar o corpo armazenado
  sem consultar novamente o estado do pedido.
- **Vantagem.** A investigação de falhas pode partir do conteúdo
  preservado na publicação.
- **Custo.** A transação passa a montar e armazenar dados que já
  existem em outras tabelas do OMS.
- **Custo.** Uma alteração no formato do evento precisa considerar
  corpos já persistidos que ainda aguardam entrega.

### Renderização no envio a partir do identificador do pedido

- **Vantagem.** A outbox pode guardar uma referência pequena
  e adiar o trabalho de montagem até a tentativa de envio.
- **Custo.** O worker precisa consultar o pedido a cada montagem,
  inclusive durante a recuperação de falhas.
- **Risco.** Apenas o identificador do pedido é insuficiente
  para distinguir qual das várias transições originou o evento.
- **Risco.** A exclusão de um pedido cancelado pode inviabilizar
  uma consulta posterior. O modelo atual também prevê exclusão
  em cascata do histórico associado.

## Consequences

Considere um endpoint que assina `PAID` e `SHIPPED`. O pedido é pago,
entra em processamento e segue para expedição antes da primeira leitura.
O cliente receberá um aviso de `PENDING` para `PAID` e outro de
`PROCESSING` para `SHIPPED` se ambas as entregas tiverem sucesso.
O filtro pode omitir a etapa intermediária, mas o segundo aviso
preserva o estado anterior real daquela transição.

Uma consulta posterior ao pedido pode mostrar `DELIVERED` enquanto
uma retentativa ainda comunica `SHIPPED`. Os dois resultados podem
estar corretos. A consulta apresenta a situação atual e a notificação
relata um fato anterior. A integração precisa levar essa diferença
em conta ao atualizar o sistema do cliente.

Corrigir a URL permite entregar um evento antigo ao receptor atualizado.
O responsável pela edição precisa confirmar que o novo receptor pode
receber os dados históricos. Um novo cadastro, mesmo que reuse a URL
do anterior, tem outro identificador e não herda suas pendências.

## References

- [`TRANSCRICAO.md:138-144`](../../TRANSCRICAO.md#L138-L144) — Sofia, Diego e Larissa, tamanho máximo, 09:23–09:24.\
  [`TRANSCRICAO.md:192-200`](../../TRANSCRICAO.md#L192-L200) — Marcos e Bruno, filtros e edição, 09:33–09:34.\
  [`TRANSCRICAO.md:254-266`](../../TRANSCRICAO.md#L254-L266) — Diego e Sofia, corpo e cabeçalhos, 09:43–09:45.\
  [`TRANSCRICAO.md:308-314`](../../TRANSCRICAO.md#L308-L314) — Bruno, Larissa e Diego, snapshot, 09:51–09:52.
- [`prisma/schema.prisma:74-131`](../../prisma/schema.prisma#L74-L131) — Pedido, itens e histórico com exclusão em cascata.
- [`src/modules/orders/order.service.ts:126-192`](../../src/modules/orders/order.service.ts#L126-L192) — Valores da transição e exclusão de pedidos.
- [`src/modules/orders/order.repository.ts:47-60`](../../src/modules/orders/order.repository.ts#L47-L60) — Detalhes atuais do pedido.
- [`src/modules/orders/order.status.ts:3-10`](../../src/modules/orders/order.status.ts#L3-L10) — Sequência de estados usada no exemplo.
