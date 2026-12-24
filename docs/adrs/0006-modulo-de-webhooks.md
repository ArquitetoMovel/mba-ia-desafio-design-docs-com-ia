# ADR-006: Módulo de webhooks e reuso dos padrões do OMS

**Status:** Accepted

**Date:** 2026-12-21

**Related ADRs:**

- [ADR-001: Outbox transacional no MySQL](./0001-outbox-transacional-no-mysql.md)
- [ADR-002: Worker separado com polling a cada dois segundos](./0002-worker-separado-com-polling.md)
- [ADR-007: Autorização da API e replay administrativo](./0007-autorizacao-e-replay-administrativo.md)

## Context and Problem Statement

O OMS organiza clientes, produtos e pedidos em módulos de domínio.
A aplicação monta repositórios, serviços e controladores em `buildControllers`
e registra as rotas sob `/api/v1`. Os módulos compartilham a validação
de entrada, o tratamento de erros e o logger.

Os webhooks introduzem três responsabilidades com ciclos de vida
diferentes. A API recebe configurações, a mudança de status origina
um evento e o worker faz chamadas externas depois do commit.
A equipe precisa definir onde ficam as regras que esses fluxos usam.

O ponto mais sensível é a integração com `OrderService`.
Esse serviço conhece a transição e controla a transação de banco.
Se também assumir a escolha dos destinos e o processamento das entregas,
mudanças nas integrações externas passarão a afetar o domínio de pedidos.

## Decision Drivers

- Seguir a organização que já orienta a implementação de novos domínios
  na aplicação Node.js e TypeScript.
- Preservar a transação de pedidos ao delegar a criação dos eventos.
- Manter as respostas de erro compatíveis com o restante da API.
- Compartilhar as regras de webhooks entre os processos da API
  e do worker sem acoplar o processamento ao Express.

## Considered Options

1. Módulo de webhooks com os padrões atuais do OMS
2. Regras de webhook incorporadas ao módulo de pedidos
3. Serviço de webhooks com API e infraestrutura próprias

## Decision Outcome

Escolhemos **Módulo de webhooks com os padrões atuais do OMS** porque a organização
existente comporta a nova API e permite manter a lógica de processamento
junto às regras de entrega. Larissa confirmou o reuso às 09:30.
As duas outras opções servem de comparação arquitetural.

A equipe criará o módulo `src/modules/webhooks` com rotas, schemas Zod,
controller, service e repository. A lógica do worker também ficará
nesse módulo. Seu ponto de entrada separado cuidará da inicialização
do processo de consumo.

| Componente | Responsabilidade na integração |
| --- | --- |
| `OrderService.changeStatus` | Validar a transição e fornecer o contexto transacional. |
| Publicador de webhooks | Receber `tx`, pedido e estados de origem e destino para gravar eventos elegíveis. |
| API de webhooks | Validar as entradas e delegar configuração, consultas e replay. |
| Processador do worker | Executar entregas e registrar seus resultados fora do ciclo HTTP da API. |

Bruno propôs uma função `publishWebhookEvent` como fronteira entre
os módulos. Passar o cliente transacional a essa função evita expor
todo o repositório de webhooks ao serviço de pedidos.

Os erros próprios do domínio usarão `AppError` e códigos com prefixo
`WEBHOOK_`. O middleware central continuará traduzindo exceções HTTP.
O Pino será o logger compartilhado pela API e pelo worker.

## Pros and Cons of the Options

### Módulo de webhooks com os padrões atuais do OMS

- **Vantagem.** A organização por domínio facilita localizar a validação,
  as regras de seleção de destinos e a persistência das entregas.
- **Vantagem.** O publicador pode participar da transação já aberta
  pelo serviço de pedidos.
- **Custo.** Os dois módulos ficam vinculados ao contrato do publicador
  e ao cliente transacional do Prisma.

### Regras de webhook incorporadas ao módulo de pedidos

- **Vantagem.** A gravação do evento ficaria próxima da transição
  que fornece os dados de origem.
- **Custo.** O módulo de pedidos passaria a tratar também da gestão
  de destinos, de segredos e da recuperação de falhas externas.
- **Custo.** A reutilização dessas regras pelo worker exigiria carregar
  responsabilidades de pedidos alheias ao envio.

### Serviço de webhooks com API e infraestrutura próprias

- **Vantagem.** A equipe poderia evoluir e implantar uma API de integração
  em um ciclo próprio.
- **Custo.** Seria preciso manter outra aplicação com autenticação,
  validação, tratamento de erros e observabilidade.
- **Limitação.** Uma chamada entre serviços não transporta a transação
  Prisma aberta pelo OMS. A escrita local da outbox ainda seria necessária
  para manter a atomicidade escolhida.

## Consequences

Na API, um erro específico como `WEBHOOK_NOT_FOUND` pode usar o
formato de resposta que já contém código, mensagem e detalhes opcionais.
O middleware também trata erros genéricos de validação e do Prisma.
O prefixo de domínio vale para os erros definidos pelo módulo.
A simples adoção do Zod não produz códigos específicos de webhook.

No worker, uma falha de entrega acontece fora de uma requisição Express.
O processador precisará registrar o resultado no banco e usar o Pino
para diagnóstico. O middleware HTTP não recebe essas exceções.
Assim, os dois processos compartilham a convenção de logs, mas cada
um responde pelas falhas do seu próprio fluxo.

O serviço de pedidos continuará decidindo quais transições são válidas.
Ao revisar a integração, o ponto crítico será conferir se o publicador
usa o `tx` recebido em todas as escritas da transição. Abrir uma segunda
transação ali quebraria a garantia que motivou a outbox.

## References

- [`TRANSCRICAO.md:160-180`](../../TRANSCRICAO.md#L160-L180) — Bruno, Diego e Larissa, organização do módulo, 09:27–09:30.\
  [`TRANSCRICAO.md:238-244`](../../TRANSCRICAO.md#L238-L244) — Bruno e Diego, função de publicação, 09:40–09:41.
- [`src/app.ts:26-75`](../../src/app.ts#L26-L75) — Montagem dos módulos e middlewares.
- [`src/modules/orders/order.service.ts:126-179`](../../src/modules/orders/order.service.ts#L126-L179) — Fronteira transacional de pedidos.
- [`src/middlewares/error.middleware.ts:14-65`](../../src/middlewares/error.middleware.ts#L14-L65) — Tratamento de AppError, Zod e Prisma.
- [`src/shared/logger/index.ts:13-32`](../../src/shared/logger/index.ts#L13-L32) — Configuração compartilhada do Pino.
