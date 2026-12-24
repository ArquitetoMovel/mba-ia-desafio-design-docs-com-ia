# ADR-001: Outbox transacional no MySQL

**Status:** Accepted

**Date:** 2026-12-21

**Related ADRs:**

- [ADR-002: Worker separado com polling a cada dois segundos](./0002-worker-separado-com-polling.md)
- [ADR-006: Módulo de webhooks e reuso dos padrões do OMS](./0006-modulo-de-webhooks.md)
- [ADR-008: Snapshot do evento na inserção na outbox](./0008-snapshot-do-evento.md)

## Context and Problem Statement

Atlas Comercial, MaxDistribuição e Nova Cargo consultam a lista de pedidos
repetidamente para descobrir mudanças de status. Os três clientes querem
receber notificações em menos de dez segundos. O fluxo será de saída,
do sistema de gestão de pedidos (OMS) para os endpoints cadastrados.

Hoje, `OrderService.changeStatus` valida a transição, movimenta estoque
quando necessário, atualiza o pedido e registra o histórico dentro de
uma transação Prisma. Uma chamada HTTP nesse trecho prolongaria a
transação pelo tempo que o sistema do cliente levasse para responder.

Enviar somente depois do commit também traz um risco. Se o processo
parar entre a confirmação do pedido e o envio, o histórico mostrará
uma mudança que o cliente nunca terá oportunidade de receber.
Como criar uma obrigação de entrega durável sem esperar pelo cliente?

## Decision Drivers

- Preservar a consistência entre o pedido, o histórico e os eventos
  devidos aos assinantes.
- Manter a disponibilidade da operação de pedidos quando um destino
  ficar lento ou indisponível.
- Aproveitar o MySQL que a equipe já opera com Prisma.
- Evitar trabalho de entrega quando ninguém assina o novo status.

## Considered Options

1. Outbox transacional no MySQL
2. Envio HTTP síncrono dentro da transação
3. Publicação direta em Redis Streams

## Decision Outcome

Escolhemos **Outbox transacional no MySQL** porque o mesmo commit
pode confirmar a transição e registrar o trabalho de entrega.
Às 09:08, Larissa fechou a escolha do MySQL. Às 09:40, Bruno e Diego
explicitaram que uma falha ao inserir o evento deve abortar a mudança.

O serviço de pedidos passará o cliente transacional `tx` ao publicador
do módulo de webhooks. O publicador consultará os endpoints ativos do
cliente do pedido e aplicará o filtro pelo status de destino.
A gravação em `webhook_outbox` usará a mesma transação.
A equipe escolheu UUID para identificar o registro da outbox.

| Situação em `changeStatus` | Resultado após o fim da transação |
| --- | --- |
| Transição inválida ou estoque insuficiente | Nenhuma mudança ou notificação nova. |
| Transição válida sem assinantes interessados | O pedido muda e a outbox permanece intacta. |
| Transição válida com assinantes interessados | O commit torna as mudanças e os eventos visíveis juntos. |
| Falha na gravação de um evento devido | O rollback desfaz também o histórico e a eventual movimentação de estoque. |

A entrega HTTP cabe ao worker depois do commit. Uma indisponibilidade
externa afeta o prazo de entrega e preserva a mudança já confirmada.

## Pros and Cons of the Options

### Outbox transacional no MySQL

- **Vantagem.** O rollback elimina os eventos de uma transição abortada
  junto com as demais escritas.
- **Vantagem.** Se a API parar logo após o commit, o worker ainda
  encontrará o trabalho no banco.
- **Custo.** Consultar as assinaturas e persistir os eventos aumenta
  o trabalho realizado enquanto a transação está aberta.

### Envio HTTP síncrono dentro da transação

- **Vantagem.** O serviço poderia observar a resposta do destino
  diretamente, sem manter uma fila de pendências.
- **Custo.** Uma falha de rede obrigaria o serviço a decidir se deve
  desfazer uma transição válida por indisponibilidade de um terceiro.
- **Risco.** Se o cliente receber o aviso e o commit falhar depois,
  o rollback local não desfaz o efeito no sistema externo.

### Publicação direta em Redis Streams

- **Vantagem.** Um fluxo externo separaria o consumo de eventos
  das consultas ao banco de pedidos.
- **Custo.** A equipe pequena assumiria a operação de outra infraestrutura.
- **Risco.** Publicar diretamente no Redis e gravar no MySQL exige duas
  escritas independentes. Uma pode ter sucesso enquanto a outra falha.
  Ainda seria necessário coordenar a publicação com o commit.

## Consequences

A falha de um endpoint e a falha da outbox terão efeitos distintos.
Por exemplo, ao passar de `PENDING` para `PAID`, uma falha de inserção
na outbox deixa o pedido pendente e preserva o saldo em estoque.
Se o erro ocorrer no envio, o pedido continuará pago e o débito valerá.
Os testes atuais de estoque e histórico dão a base para verificar
essa diferença quando houver suporte a webhooks.

O histórico continua registrando as mudanças do pedido, inclusive
aquelas sem assinantes. Por isso, contar linhas no histórico e na outbox
não é uma forma válida de verificar a integridade da publicação.
A comparação precisa levar em conta as assinaturas elegíveis na transição.

O banco de pedidos também absorverá o crescimento da outbox.
A reunião citou arquivar entregas após cerca de 30 dias como possibilidade
futura. A equipe deixou o arquivamento fora desta fase e manteve em
aberto o prazo de retenção.

## References

- [`TRANSCRICAO.md:18-58`](../../TRANSCRICAO.md#L18-L58) — Marcos, Bruno, Diego e Larissa, 09:00–09:08.\
  [`TRANSCRICAO.md:126-130`](../../TRANSCRICAO.md#L126-L130) — Bruno e Sofia, configuração de destinos, 09:21.\
  [`TRANSCRICAO.md:192-200`](../../TRANSCRICAO.md#L192-L200) — Marcos e Bruno, filtro na inserção, 09:33–09:34.\
  [`TRANSCRICAO.md:238-244`](../../TRANSCRICAO.md#L238-L244) — Bruno e Diego, uso de `tx`, 09:40–09:41.\
  [`TRANSCRICAO.md:302-306`](../../TRANSCRICAO.md#L302-L306) — Larissa, UUID, 09:51.
- [`src/modules/orders/order.service.ts:126-179`](../../src/modules/orders/order.service.ts#L126-L179) — Transação de mudança de status.
- [`src/modules/orders/order.status.ts:3-37`](../../src/modules/orders/order.status.ts#L3-L37) — Transições e regras de estoque.
- [`tests/orders.test.ts:59-161`](../../tests/orders.test.ts#L59-L161) — Pagamento, rejeições e estorno.
