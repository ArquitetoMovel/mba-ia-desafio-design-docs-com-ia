# ADR-003: Retry com backoff e fila de falhas persistente

**Status:** Accepted

**Date:** 2026-12-21

**Related ADRs:**

- [ADR-002: Worker separado com polling a cada dois segundos](./0002-worker-separado-com-polling.md)
- [ADR-005: Entrega at-least-once com X-Event-Id](./0005-entrega-at-least-once.md)
- [ADR-007: Autorização da API e replay administrativo](./0007-autorizacao-e-replay-administrativo.md)

## Context and Problem Statement

Um destino pode ficar indisponível por mais tempo do que o worker
pode esperar em uma chamada HTTP. Diego relatou uma manutenção
planejada de duas horas em um cliente. Por esse motivo, a equipe
descartou a proposta de Bruno de parar após três tentativas,
que Diego estimou concentradas na primeira meia hora.

No outro extremo, um endpoint abandonado pode continuar falhando por
tempo indeterminado. Se cada falha gerar outra tentativa sem limite,
as pendências antigas disputarão capacidade com eventos recentes.

A equipe precisa definir quando insistir, quando parar e como recuperar
uma notificação depois que a automação esgotar as tentativas.
Essa recuperação ocorre depois da transação de pedidos.

## Decision Drivers

- Permitir que uma manutenção de algumas horas termine antes
  de desistir da entrega.
- Limitar o tempo gasto em cada chamada e o trabalho acumulado
  por destinos que falham continuamente.
- Preservar o conteúdo e o motivo de falha para investigação.
- Permitir intervenção manual com identificação do responsável.

## Considered Options

1. Backoff limitado com DLQ em tabela separada
2. Backoff sem limite de tentativas
3. Backoff limitado com falha terminal na própria outbox

## Decision Outcome

Escolhemos **Backoff limitado com DLQ em tabela separada** porque a automação
deve cobrir indisponibilidades temporárias e deixar um registro
recuperável quando as tentativas se esgotarem.

O worker tratará a ausência de resposta em dez segundos como falha.
O resumo de Larissa registra **cinco tentativas** com backoff exponencial.
Diego especificou cinco intervalos crescentes. A tabela soma apenas
as esperas a partir da primeira falha, sem tempo de rede ou polling.

| Espera após uma falha | Tempo acumulado | Envio automático |
| --- | --- | --- |
| 1 minuto | 1 min | 2º |
| 5 minutos | 6 min | 3º |
| 30 minutos | 36 min | 4º |
| 2 horas | 2 h 36 min | 5º |
| 12 horas | 14 h 36 min | 6º |

### Complemento da revisão da RFC em 24/12/2026

A [questão 2 da RFC](../RFC.md#janela-de-recuperação-e-retry-manual)
resolveu a divergência em favor da janela aceita por Produto. Cinco envios
totais encerrariam a recuperação após 2 h 36 min de espera. Adotamos
**um envio inicial e cinco retentativas automáticas**, com 14 h 36 min
de espera acumulada.

Durante a espera por uma retentativa, a partir de 3 h da primeira falha,
um `ADMIN` do tenant pode solicitar um único retry manual por evento.
Essa intervenção auditada permite aproveitar a recuperação do receptor
sem aguardar o fim do intervalo de 12 h. Seu custo é uma chamada adicional
e a necessidade de coordená-la com o agendamento automático.

O worker conserva o UUID e o corpo original. O sucesso cancela os envios
restantes. A falha manual preserva o contador e o horário automáticos.
Antes de eventual replay, o máximo é de seis envios automáticos e um manual.
Solicitações simultâneas não podem gerar duas tentativas extras.

Esgotadas as seis tentativas automáticas sem sucesso, o worker preservará
o payload, o motivo e a data e hora da falha na tabela `webhook_dead_letter`,
a fila de falhas definitivas (DLQ). O retry manual deixa de ser elegível.
O replay manual devolverá o evento à outbox como pendente, com o UUID e
o corpo originais conforme o [ADR-005](./0005-entrega-at-least-once.md).
A operação exige `ADMIN` e registro de quem a solicitou.

### Respostas HTTP do receptor — revisão de 24/12/2026

A [questão 3 da RFC](../RFC.md#tratamento-de-falhas-http) definiu que
somente uma resposta final `2xx` confirma a entrega, inclusive quando o
receptor responde `202` ou `204`. Qualquer outro código final conta como
falha. O worker não segue redirecionamentos e aplica a mesma sequência
de esperas a todas as falhas automáticas. A sexta falha automática leva
o evento à DLQ. Uma falha manual mantém o próximo envio automático intacto.

### Pausa e remoção do destino — revisão de 24/12/2026

A [questão 6 da RFC](../RFC.md#mudanças-no-destino) também se aplica ao
retry manual e ao replay. Um endpoint inativo suspende os envios sem
alterar contadores nem o próximo horário agendado. Ao reativar, o worker
retoma os envios elegíveis para a URL vigente do mesmo cadastro.

A remoção do endpoint encerra as pendências mesmo antes da primeira
tentativa. Cada evento pendente vai para a DLQ com o motivo e o instante
da remoção. A regra das seis falhas continua valendo para respostas HTTP
e timeouts. Sem o cadastro original, a entrada permanece na DLQ e o
replay não pode redirecioná-la para outro endpoint.

## Pros and Cons of the Options

### Backoff limitado com DLQ em tabela separada

- **Vantagem.** Os intervalos crescentes reduzem a frequência de chamadas
  durante uma indisponibilidade prolongada.
- **Vantagem.** A DLQ separa os casos que exigem intervenção daqueles
  que ainda podem progredir automaticamente.
- **Custo.** A transferência entre tabelas precisa preservar o evento
  e impedir que ele continue elegível para envio automático.

### Backoff sem limite de tentativas

- **Vantagem.** Um cliente que voltar depois de uma interrupção longa
  poderá receber o evento sem ação de um administrador.
- **Custo.** A fila acumulará trabalho permanente se o destino
  tiver deixado de existir.
- **Custo.** A equipe perde um momento claro para tratar a falha
  como definitiva e investigar sua causa.

### Backoff limitado com falha terminal na própria outbox

- **Vantagem.** Marcar a linha como `failed` simplifica a persistência
  e dispensa a transferência para uma segunda tabela.
- **Custo.** A mesma tabela concentra o fluxo de entrega e os registros
  guardados para intervenção administrativa.
- **Custo.** As consultas de diagnóstico e de processamento passam
  a depender da mesma classificação de estados da outbox.

## Consequences

A expiração de uma chamada indica que faltou confirmação.
O cliente pode ter processado o evento antes de a resposta se perder.
Por isso, uma nova tentativa reaproveita a identidade do evento
e o consumidor precisa reconhecer repetições.

A DLQ preserva a possibilidade de recuperação mesmo quando o cliente
permanece indisponível por toda a janela automática. O sucesso do
reprocessamento ainda depende de o destino voltar a responder.
O envio de alertas por e-mail ficou fora desta fase.

Restringir retentativas HTTP a `408`, `429` e `5xx` reduziria chamadas
para destinos com configuração inválida. Descartamos essa alternativa
porque uma correção durante a janela pode resolver inclusive um `401`
sem replay administrativo. Em troca, um `404` persistente também consome
as seis tentativas automáticas.

## References

- [`TRANSCRICAO.md:90-116`](../../TRANSCRICAO.md#L90-L116) — Diego, Marcos e Larissa, política de falhas, 09:14–09:19.\
  [`TRANSCRICAO.md:204-220`](../../TRANSCRICAO.md#L204-L220) — Sofia e Larissa, replay e escopo, 09:35–09:37.\
  [`TRANSCRICAO.md:248-252`](../../TRANSCRICAO.md#L248-L252) — Diego, timeout, 09:42.\
  [`TRANSCRICAO.md:280-286`](../../TRANSCRICAO.md#L280-L286) — Larissa, resumo da contagem original, 09:48.
- [`src/middlewares/auth.middleware.ts:49-61`](../../src/middlewares/auth.middleware.ts#L49-L61) — Controle de acesso por papel.
