# ADR-005: Entrega at-least-once com X-Event-Id

**Status:** Accepted

**Date:** 2026-12-21

**Related ADRs:**

- [ADR-003: Retry com backoff e fila de falhas persistente](./0003-retry-com-backoff-e-dlq.md)
- [ADR-004: HMAC-SHA256 e rotação de segredo por endpoint](./0004-hmac-sha256-por-endpoint.md)
- [ADR-008: Snapshot do evento na inserção na outbox](./0008-snapshot-do-evento.md)

## Context and Problem Statement

O worker pode enviar um evento, o cliente pode processá-lo e a conexão
pode cair antes que a resposta chegue ao OMS. O mesmo problema ocorre
se o worker parar depois de receber a resposta, antes de registrar
o sucesso no banco.

Para o emissor, esses casos se parecem com uma tentativa que nunca
chegou ao cliente. Repetir a chamada pode duplicar o efeito no destino.
Abandoná-la pode deixar o cliente sem saber da transição.

O pedido também muda de status várias vezes. Um consumidor que ignore
toda mensagem com um `order_id` já visto perderá transições legítimas,
como a passagem de `SHIPPED` para `DELIVERED` depois de um pagamento.

## Decision Drivers

- Permitir novas tentativas diante de resultados incertos.
- Distinguir uma repetição de outra mudança do mesmo pedido.
- Evitar um protocolo de confirmação distribuído entre o OMS
  e cada um dos sistemas clientes.
- Tornar explícita a responsabilidade do integrador pelos efeitos
  que uma entrega repetida pode produzir.

## Considered Options

1. Entrega at-least-once com deduplicação pelo cliente
2. Processamento exactly-once coordenado entre emissor e receptor
3. Envio único sem repetição

## Decision Outcome

Escolhemos **Entrega at-least-once com deduplicação pelo cliente** porque o destinatário
é quem consegue verificar se o evento já produziu o efeito esperado
em seu sistema. Larissa confirmou essa divisão de responsabilidades
às 09:26, após a discussão entre Diego e Sofia.

O OMS atribuirá um UUID ao evento na entrada da outbox e o enviará
no campo `event_id` do JSON e no cabeçalho `X-Event-Id`.
As novas tentativas do mesmo evento usarão o mesmo identificador.
O consumidor usará esse valor para reconhecer uma repetição.

| Informação da notificação | Pergunta que responde |
| --- | --- |
| `X-Event-Id` e `event_id` | Qual evento está sendo entregue? |
| `order_id` | Qual pedido mudou de status? |
| `X-Webhook-Id` | Qual cadastro recebeu a notificação? |
| `X-Timestamp` | Quando o worker fez este envio? |

Se a resposta ao aviso de `PAID` se perder, a tentativa seguinte
ainda identificará aquele pagamento. Quando o mesmo pedido passar
para `PROCESSING`, a notificação terá outro identificador de evento.

O compromisso de entrega admite duplicatas. A política de retry limita
as tentativas automáticas e preserva as falhas definitivas para replay.
Um destino permanentemente indisponível pode encerrar essa janela
sem ter recebido a mensagem.

### Complemento da revisão da RFC em 24/12/2026

A [questão 4 da RFC](../RFC.md#ordem-de-envio-e-identidade-do-evento)
estende a preservação do UUID às reentregas por replay da DLQ. O worker
reutiliza o corpo original, inclusive `event_id`, `customer_id` e `order_id`,
e repete o UUID do evento em `X-Event-Id`. O ID da entrada na DLQ serve
para solicitar e auditar o replay. Ele nunca substitui o UUID do evento.

## Pros and Cons of the Options

### Entrega at-least-once com deduplicação pelo cliente

- **Vantagem.** O worker pode reenviar após uma perda de confirmação
  sem precisar consultar o estado interno de cada cliente.
- **Vantagem.** O UUID permanece estável mesmo quando muda o horário
  do envio ou a credencial usada para assinar o corpo.
- **Custo.** Cada integrador precisa guardar informação suficiente
  para reconhecer eventos processados e controlar seus efeitos.

### Processamento exactly-once coordenado entre emissor e receptor

- **Vantagem.** O contrato procuraria assegurar um único efeito
  mesmo quando houvesse interrupções durante a confirmação.
- **Custo.** Emissor e destinatário precisariam coordenar o registro
  do processamento e sua confirmação em sistemas independentes.
- **Limitação.** A transação MySQL do OMS termina antes da entrega
  e não inclui a gravação feita pelo destinatário.

### Envio único sem repetição

- **Vantagem.** O emissor simplificaria o envio e eliminaria
  duplicatas causadas pelas suas próprias retentativas.
- **Custo.** Uma breve interrupção de rede já seria suficiente
  para o cliente perder uma mudança de status.
- **Limitação.** Essa alternativa, incluída para comparação,
  inviabilizaria a recuperação automática acordada na reunião.

## Consequences

O portal de desenvolvedores precisará explicar a deduplicação.
Um exemplo útil é a perda da resposta depois de uma atualização local.
O cliente que reconhece o identificador pode confirmar o recebimento
repetido sem aplicar a atualização uma segunda vez.

A deduplicação resolve repetições do mesmo evento. Duas transições
distintas podem chegar fora de ordem durante uma recuperação e ambas
terão identificadores válidos. O UUID também não informa a posição
da transição na história do pedido.

O receptor deve conferir o cliente associado ao endpoint e localizar
o pedido pelo par `(customer_id, order_id)` do corpo assinado. Um aviso
de pagamento de outro pedido, ainda que do mesmo cliente, pertence a um
histórico distinto.

Se `PROCESSING` chegar primeiro, o receptor mantém esse estado ao receber
um `PAID` tardio, mesmo que seja a primeira vez que veja o UUID do pagamento.
Registra a ocorrência uma única vez e responde `2xx`. O envio de `PROCESSING`
não cancela as retentativas nem impede o replay de `PAID`.

## References

- [`TRANSCRICAO.md:108-116`](../../TRANSCRICAO.md#L108-L116) — Diego e Larissa, retorno da DLQ, 09:17–09:19.\
  [`TRANSCRICAO.md:146-158`](../../TRANSCRICAO.md#L146-L158) — Diego, Sofia, Marcos e Larissa, deduplicação, 09:24–09:26.\
  [`TRANSCRICAO.md:254-266`](../../TRANSCRICAO.md#L254-L266) — Diego e Sofia, identidade e horário do envio, 09:43–09:45.
- [`src/modules/orders/order.status.ts:3-14`](../../src/modules/orders/order.status.ts#L3-L14) — Sequência de estados permitidos.
- [`prisma/schema.prisma:74-96`](../../prisma/schema.prisma#L74-L96) — Identidade e estado atual do pedido.
