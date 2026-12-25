# ADR-002: Worker separado com polling a cada dois segundos

**Status:** Accepted

**Date:** 2026-12-21

**Related ADRs:**

- [ADR-001: Outbox transacional no MySQL](./0001-outbox-transacional-no-mysql.md)
- [ADR-003: Retry com backoff e fila de falhas persistente](./0003-retry-com-backoff-e-dlq.md)
- [ADR-006: Módulo de webhooks e reuso dos padrões do OMS](./0006-modulo-de-webhooks.md)

## Context and Problem Statement

A outbox separa o momento em que o OMS confirma uma mudança de status do momento
em que o cliente recebe o aviso. Falta definir quem encontra o trabalho
pendente e com que frequência. Para os clientes B2B, a referência de
tempo real é uma latência inferior a dez segundos.

Hoje, o processo iniciado por `src/server.ts` monta a aplicação Express,
abre a porta HTTP e encerra a conexão com o banco quando recebe um sinal
de parada. Se esse processo também entregar os webhooks, cada reinício
da API interromperá os envios em andamento.

A equipe também precisa tratar mudanças rápidas no mesmo pedido.
É possível que `PAID`, `PROCESSING` e `SHIPPED` já estejam na outbox
quando o consumidor fizer sua próxima leitura.

## Decision Drivers

- Reservar parte da janela de dez segundos para a consulta, a espera
  no lote e o transporte HTTP.
- Permitir reinícios independentes da API e do consumidor.
- Manter a ordem de processamento por pedido no fluxo normal,
  com uma única instância do consumidor.
- Usar o MySQL existente sem introduzir outro canal de notificação.

## Considered Options

1. Worker independente com polling de dois segundos
2. Polling dentro do processo da API
3. Acionamento do worker por trigger do MySQL

## Decision Outcome

Escolhemos **Worker independente com polling de dois segundos** porque a consulta
periódica atende à expectativa de descoberta rápida de pendências
e permite operar o envio independentemente da API.
Larissa e Marcos aceitaram o intervalo às 09:10.

Haverá um único processo Node.js de entrega nesta fase.
A equipe propôs `src/worker.ts` e `npm run worker` como ponto de entrada
e comando futuros. O worker usará a mesma `DATABASE_URL` da API,
com sua própria instância de `PrismaClient` e seu próprio pool.

A cada dois segundos, o worker buscará um lote pequeno de pendências
aptas para envio, começando pelas mais antigas segundo `created_at`.
A equipe previu índices por estado de processamento e data de criação.
O worker registrará o resultado das tentativas para distinguir entregas
concluídas de trabalho que voltará a ficar disponível.

| Momento em que o evento fica visível | Espera pela próxima consulta em um ciclo livre |
| --- | --- |
| Imediatamente antes da consulta | Próxima de zero. |
| Imediatamente depois da consulta | Próxima de dois segundos. |

Essa estimativa cobre apenas a descoberta de trabalho sem acúmulo.
Um destino lento pode consumir dez segundos em uma única chamada,
antes mesmo de considerar os demais eventos do lote.
A equipe observará o volume de envios antes de decidir se deve limitar
as chamadas por cliente.

### Complemento da revisão da RFC em 24/12/2026

Conforme a [questão 4 da RFC](../RFC.md#ordem-de-envio-e-identidade-do-evento),
o worker considera apenas os avisos elegíveis. Se `PAID` estiver aguardando
uma retentativa, o worker envia `PROCESSING` do mesmo pedido ao mesmo destino
assim que estiver elegível, sem aguardar a confirmação de `PAID` ou sua ida
para a DLQ. A espera pertence ao evento que falhou.

## Pros and Cons of the Options

### Worker independente com polling de dois segundos

- **Vantagem.** A API pode reiniciar enquanto o consumidor continua
  a processar os eventos já confirmados no banco.
- **Vantagem.** Um consumidor único simplifica a seleção dos registros
  mais antigos e dispensa coordenação entre várias instâncias.
- **Custo.** Mesmo sem eventos, as consultas continuam. A operação
  passa a incluir outro processo e suas conexões com o MySQL.

### Polling dentro do processo da API

- **Vantagem.** A aplicação teria um único comando de inicialização
  e poderia reutilizar a instância do Prisma já carregada.
- **Custo.** Cada parada do servidor também suspenderia o consumo.
- **Risco.** Replicar a API poderia iniciar consumidores concorrentes
  sem que a equipe tivesse definido como dividir os pedidos entre eles.

### Acionamento do worker por trigger do MySQL

- **Vantagem.** A inserção da pendência seria o ponto natural
  para sinalizar que existe trabalho novo.
- **Custo.** Segundo a avaliação de Plataforma, uma trigger executa SQL
  e precisaria de um mecanismo adicional para acordar o processo externo.
- **Limitação.** A equipe teria de operar essa integração para reduzir
  uma espera que Produto já considerou aceitável.

## Consequences

O objetivo de ordenação vale por `order_id` com um único worker.
A seleção cronológica orienta o primeiro envio das pendências elegíveis.
Os clientes não pediram uma ordem global entre pedidos. Escalar o consumo
exigirá rever a estratégia, por exemplo com particionamento por pedido
ou bloqueio pessimista, alternativas adiadas pela equipe.

A seleção por data de criação entre os avisos elegíveis não garante
a ordem de chegada durante a recuperação. O [ADR-005](./0005-entrega-at-least-once.md)
descreve como identificar cada transição e o pedido a que pertence.

## References

- [`TRANSCRICAO.md:18-22`](../../TRANSCRICAO.md#L18-L22) — Marcos, latência esperada, 09:00–09:02.\
  [`TRANSCRICAO.md:54-88`](../../TRANSCRICAO.md#L54-L88) — Diego e Larissa, leitura e ordenação, 09:07–09:14.\
  [`TRANSCRICAO.md:162-180`](../../TRANSCRICAO.md#L162-L180) — Bruno, processo e Prisma, 09:27–09:30.\
  [`TRANSCRICAO.md:224-230`](../../TRANSCRICAO.md#L224-L230) — Diego e Larissa, volume de envios, 09:38–09:39.\
  [`TRANSCRICAO.md:248-252`](../../TRANSCRICAO.md#L248-L252) — Diego, timeout, 09:42.
- [`src/server.ts:6-27`](../../src/server.ts#L6-L27) — Ciclo de vida do servidor.
- [`src/config/database.ts:4-10`](../../src/config/database.ts#L4-L10) — Criação do cliente Prisma.
- [`package.json:10-21`](../../package.json#L10-L21) — Comandos disponíveis na base atual.
