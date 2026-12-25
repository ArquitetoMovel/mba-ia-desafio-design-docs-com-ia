# ADR-002: Worker separado com polling a cada 2 segundos

## Status

Aceito — 2026-12-21

**ADRs relacionados:**
- [ADR-001: Outbox transacional no MySQL](./ADR-001-outbox-transacional-no-mysql.md)
- [ADR-003: Política de retry com backoff exponencial e DLQ em tabela separada](./ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-006: Módulo de webhooks e reuso dos padrões existentes do OMS](./ADR-006-modulo-de-webhooks.md)

## Contexto

Com os eventos persistidos na `webhook_outbox` no MySQL ([ADR-001](./ADR-001-outbox-transacional-no-mysql.md)), é necessário definir o mecanismo de leitura e disparo das requisições HTTP atendendo à expectativa dos clientes B2B de receber notificações em menos de 10 segundos.

No projeto atual, [`src/server.ts`](../../src/server.ts#L6-L27) inicializa apenas o servidor Express e encerra o `PrismaClient` ao receber `SIGINT`/`SIGTERM`. Rodar o loop de entrega dentro do mesmo processo faria com que qualquer reinício ou deploy da API interrompesse o processamento dos webhooks. Além disso, o MySQL não possui mecanismo nativo de pub/sub como `LISTEN/NOTIFY` do PostgreSQL.

## Decisão

Executar o consumidor de webhooks como um **processo Node.js separado da API**, operando em **loop de polling a cada 2 segundos** sobre a `webhook_outbox`.

- Criar um ponto de entrada dedicado (`src/worker.ts`) e um comando npm dedicado (`npm run worker`), mantendo a lógica de processamento dentro do módulo de webhooks ([ADR-006](./ADR-006-modulo-de-webhooks.md)).
- O worker conecta-se ao mesmo MySQL (`DATABASE_URL`), mas instanciando seu próprio `PrismaClient` por ser um processo Node.js independente.
- A cada 2 segundos, o worker consulta os eventos pendentes mais antigos em lotes pequenos (ordenados por `created_at` com suporte aos índices definidos no [ADR-001](./ADR-001-outbox-transacional-no-mysql.md)), dispara as requisições HTTP e atualiza o status.
- Nesta fase, operar com uma **única instância de worker (single-worker)**, oferecendo ordenação implícita por `order_id` no fluxo normal, documentando explicitamente que não há garantia de ordenação global.

## Alternativas Consideradas

### 1. Worker rodando dentro do processo da API (`src/server.ts`)
- **Prós:** Único processo para subir e única instância de `PrismaClient` compartilhada.
- **Contras e motivo do descarte:** Reiniciar ou reimplantar a API interrompe ou derruba o worker. Além disso, escalar instâncias da API no futuro multiplicaria consumidores sem coordenação. Descartada por Diego.

### 2. Acionamento reativo via trigger do MySQL
- **Prós:** Potencialmente reduziria a espera até a detecção de novos eventos.
- **Contras e motivo do descarte:** O MySQL não possui `LISTEN/NOTIFY`; triggers executam apenas SQL interno e exigiriam gambiarras (como escrita em arquivo ou chamada externa) para avisar outro processo. Como Produto confirmou que 2 segundos atendem com folga ao teto de 10 segundos, a complexidade não se justifica. Descartada por Diego, Marcos e Larissa.

## Consequências

### Positivas
- Reinícios ou quedas da API HTTP não interrompem o envio de webhooks já commitados na outbox.
- O polling de 2 segundos mantém a implementação simples sobre o MySQL existente e deixa margem confortável dentro da meta de 10 segundos em operação normal.
- Com um único worker ordenando por `created_at`, transições rápidas de um mesmo pedido tendem a ser processadas em ordem sem exigir coordenação distribuída nesta fase.

### Negativas e trade-offs
- **Latência mínima de descoberta:** No pior caso de um ciclo livre, um evento recém-commitado aguarda até 2 segundos até o próximo polling; destinos lentos (timeout de até 10 segundos) ou acúmulo na fila podem consumir o restante da janela.
- **Consultas periódicas e pool extra:** O processo separado mantém conexões adicionais no MySQL e executa consultas de polling mesmo em períodos ociosos.
- **Limitação conhecida de escala e ordenação:** Não há garantia de ordenação global; escalar para múltiplos workers no futuro exigirá introduzir particionamento por `order_id` ou lock pessimista (explicitamente adiado na reunião). O comportamento de ordenação quando um evento anterior entra em retry está registrado em [RFC.md](../RFC.md#questões-em-aberto).

## Referências

- [TRANSCRICAO.md (09:02)](../../TRANSCRICAO.md#L22) — Meta de latência abaixo de 10 segundos.
- [TRANSCRICAO.md (09:07–09:14)](../../TRANSCRICAO.md#L54-L88) — Polling de 2s, descarte de trigger MySQL, processo separado, `src/worker.ts` / `npm run worker`, single-worker e limitação de ordenação.
- [TRANSCRICAO.md (09:28–09:30)](../../TRANSCRICAO.md#L166-L178) — Localização do worker e instância separada de `PrismaClient`.
- [TRANSCRICAO.md (09:42)](../../TRANSCRICAO.md#L250) — Timeout de 10 segundos por chamada HTTP.
- [`src/server.ts`](../../src/server.ts#L6-L27) — Ponto de entrada e ciclo de vida da API HTTP.
- [`src/config/database.ts`](../../src/config/database.ts#L4-L10) — Fábrica do `PrismaClient`.
- [`package.json`](../../package.json#L10-L21) — Scripts existentes da aplicação.
