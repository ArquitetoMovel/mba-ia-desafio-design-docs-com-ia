# ADR-007: Autorização da API e replay administrativo

**Status:** Accepted

**Date:** 2026-12-21

**Related ADRs:**

- [ADR-003: Retry com backoff e fila de falhas persistente](./0003-retry-com-backoff-e-dlq.md)
- [ADR-004: HMAC-SHA256 e rotação de segredo por endpoint](./0004-hmac-sha256-por-endpoint.md)
- [ADR-006: Módulo de webhooks e reuso dos padrões do OMS](./0006-modulo-de-webhooks.md)

## Context and Problem Statement

Os clientes administrarão os webhooks pela API do OMS. A primeira
proposta de Produto pressupunha que o token já identificasse o cliente.
Bruno observou que o JWT atual representa o usuário que opera o sistema.
Larissa corrigiu a origem do `customer_id` durante a reunião.

O middleware `authenticate` identifica o usuário por ID, e-mail e papel.
O modelo Prisma também distingue `User` de `Customer`. Um pedido
identifica quem o criou e a qual cliente pertence. Esses dois dados
têm funções distintas na autorização de uma operação.

O replay tem um efeito adicional. Ele recoloca na fila uma notificação
que já esgotou as tentativas automáticas e pode provocar outro envio
a um sistema externo. Segurança pediu controle de acesso e auditoria
específicos para essa intervenção.

## Decision Drivers

- Manter a administração dos cadastros acessível pela API autenticada.
- Identificar o cliente explicitamente sem pressupor a existência
  de informações adicionais no JWT.
- Reservar o reprocessamento da DLQ a administradores.
- Permitir que a equipe descubra quem iniciou um replay.

## Considered Options

1. JWT de usuário para configuração e ADMIN para replay
2. Cliente inferido do JWT atual
3. Mesmo acesso autenticado para configuração e replay

## Decision Outcome

Escolhemos **JWT de usuário para configuração e ADMIN para replay** porque o OMS já
autentica usuários e verifica papéis. A distinção permite que operadores
cuidem das configurações enquanto o reprocessamento permanece restrito
a administradores. Sofia e Larissa confirmaram essa divisão às 09:36.

Para indicar o cliente no cadastro, a API receberá `customer_id` no
corpo ou no caminho da requisição. A equipe deixou a escolha entre
essas duas formas para a definição do contrato HTTP.

| Operação | Controle acordado |
| --- | --- |
| Criar, listar, editar e remover configurações | Autenticação com JWT, tanto para `OPERATOR` quanto para `ADMIN`. |
| Reprocessar uma falha da DLQ | Autenticação seguida de `requireRole` com `ADMIN`. |
| Auditar o replay | Registrar a identidade do administrador que solicitou a ação. |

A rota discutida foi `POST /admin/webhooks/dead-letter/:id/replay`.
O administrador solicita a volta do evento à outbox como pendente.
O worker permanece responsável pela entrega, inclusive nesse caso.

### Complemento da revisão da RFC em 23/12/2026

A [questão 1 da RFC](../RFC.md#autorização-por-tenant)
foi encerrada com duas decisões para o cenário B2B multitenant.

- **Um cliente por conta.** A API exige vínculo explícito entre a conta
  autenticada e o tenant do recurso em cada operação, inclusive no replay.
  Sem vínculo ou com vínculo divergente, a API nega acesso. Para operar
  nos tenants 1 e 2, a mesma pessoa usa duas contas autorizadas separadamente.
- **Atribuição exclusiva pela equipe de Segurança.** Segurança atribui
  `OPERATOR` ou `ADMIN` a cada conta. O papel vale apenas no respectivo
  tenant. Ambos permitem configurar endpoints, consultar entregas e
  realizar a rotação planejada. Só `ADMIN` pode solicitar replay.

### Complemento da revisão da RFC em 24/12/2026

A [questão 2](../RFC.md#janela-de-recuperação-e-retry-manual) estende o
controle administrativo ao retry de um evento que ainda aguarda nova tentativa.
Somente `ADMIN` do tenant do evento pode usar
`POST /api/v1/admin/webhooks/events/:event_id/retry`. Autenticar e conferir
o papel antes de buscar o evento no tenant autorizado. Retornar `401` sem
JWT válido, `403` para operador e `404` para evento ausente ou de outro tenant.

O retry usa o UUID do evento pendente. O replay usa o ID da entrada da DLQ.
Em ambas as operações, registrar o tipo de intervenção, o administrador,
o tenant, o recurso, o instante e a requisição. Se a auditoria falhar,
reverter a solicitação. As condições de tempo e o limite de uma intervenção
extra por evento seguem o [ADR-003](./0003-retry-com-backoff-e-dlq.md).

### Autorização da rotação de segredo em 24/12/2026

Conforme a [questão 5 da RFC](../RFC.md#rotação-planejada-e-emergencial),
`OPERATOR` e `ADMIN` podem solicitar a troca planejada no próprio tenant.
O modo `emergency` exige `ADMIN` desse tenant, pois invalida imediatamente
todas as chaves anteriores do endpoint. Conferir a modalidade, o papel e
o vínculo antes de alterar credenciais ou devolver o novo segredo.

Nas duas modalidades, auditar ator, tenant, endpoint, modalidade, instante
e identificador da requisição. Omitir segredos e assinaturas da auditoria
e dos logs. A validade das chaves segue o [ADR-004](./0004-hmac-sha256-por-endpoint.md).

## Pros and Cons of the Options

### JWT de usuário para configuração e ADMIN para replay

- **Vantagem.** O cadastro funciona com a identidade que a API já
  reconhece e com os papéis existentes.
- **Vantagem.** A equipe consegue separar uma intervenção administrativa
  de uma alteração comum na configuração.
- **Custo.** O identificador enviado pelo usuário precisa ser confrontado
  com uma regra de acesso ao cliente para assegurar isolamento.

### Cliente inferido do JWT atual

- **Vantagem.** Se um token tivesse um cliente associado de forma
  inequívoca, o integrador poderia omitir esse dado no cadastro.
- **Limitação.** O middleware atual fornece os dados do usuário.
  Usar o identificador desse usuário como chave do cliente confundiria
  duas entidades distintas do banco.
- **Custo.** Seria preciso rever a emissão e o consumo do token
  para transportar esse vínculo.

### Mesmo acesso autenticado para configuração e replay

- **Vantagem.** Todas as rotas poderiam aplicar a mesma verificação
  de autenticação, sem condição adicional por papel.
- **Risco.** Qualquer operador poderia provocar novos envios de eventos
  que saíram do processamento automático.
- **Limitação.** Essa alternativa de comparação retiraria a separação
  de responsabilidades exigida por Segurança.

## Consequences

Um tenant por conta simplifica o isolamento, mas exige contas distintas
para quem atende vários clientes. O modelo atual de [usuários e clientes](../../prisma/schema.prisma#L25-L54)
ainda precisa representar o vínculo. Como `User.email` é único, duas contas
exigem endereços distintos enquanto essa restrição estiver em vigor.

O middleware `authenticate` rejeitará chamadas sem credenciais válidas.
Para um operador autenticado, `requireRole` recusará a solicitação
por falta de permissão. Quando um administrador solicitar o replay,
o registro da ação deverá incluir a identidade dele.

O histórico de entregas informa o que ocorreu nas chamadas ao destino.
A auditoria do replay responde a outra pergunta, sobre quem autorizou
o retorno à fila. Guardar apenas o resultado do envio deixaria essa
intervenção sem atribuição.

O cadastro público atual aceita o campo `role`, inclusive `ADMIN`.
Para cumprir a decisão, o OMS deverá impedir que o solicitante atribua
papéis a si mesmo. A concessão de acesso dependerá da equipe de Segurança.
Um administrador autorizado a executar replays não ganha, por esse motivo,
permissão para atribuir papéis.

## References

- [`TRANSCRICAO.md:184-216`](../../TRANSCRICAO.md#L184-L216) — Marcos, Bruno, Larissa e Sofia, identidade e papéis, 09:31–09:37.
- [`src/middlewares/auth.middleware.ts:19-61`](../../src/middlewares/auth.middleware.ts#L19-L61) — Dados do token, autenticação e verificação de papel.
- [`prisma/schema.prisma:25-54`](../../prisma/schema.prisma#L25-L54) — Modelos de usuário e cliente.\
  [`prisma/schema.prisma:74-90`](../../prisma/schema.prisma#L74-L90) — Cliente do pedido e usuário criador.
- [`src/modules/auth/auth.routes.ts:7-13`](../../src/modules/auth/auth.routes.ts#L7-L13) — Rota de cadastro de usuários.
- [`src/modules/auth/auth.schemas.ts:3-8`](../../src/modules/auth/auth.schemas.ts#L3-L8) — Papéis aceitos no cadastro.
