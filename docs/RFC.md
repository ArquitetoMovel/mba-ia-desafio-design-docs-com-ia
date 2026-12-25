# RFC — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Alexandre Danelon |
| **Status** | Em revisão |
| **Data** | 2026-12-22 |
| **Revisores** | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno — Pedidos), Diego (Engenheiro Sênior — Plataforma) e Sofia (Engenheira de Segurança) |

## Resumo executivo (TL;DR)

Propomos implementar notificações assíncronas de saída (*outbound webhooks*) para mudanças de status de pedidos utilizando o **padrão Outbox no MySQL existente** combinado a um **worker Node.js independente em polling de 2 segundos**. Quando o status de um pedido mudar dentro da transação de [`OrderService.changeStatus`](../src/modules/orders/order.service.ts#L126-L179), os eventos devidos serão gravados atomicamente na tabela `webhook_outbox` já em formato de snapshot JSON. O worker fará as entregas HTTPS assinadas com **HMAC-SHA256 por endpoint**, garantia ***at-least-once*** via `X-Event-Id`, política limitada de **retry com backoff exponencial** e **Dead Letter Queue (DLQ)** em tabela dedicada com replay administrativo.

A especificação detalhada de contratos HTTP, payloads, erros e integração de código está no [FDD](FDD.md). Os [oito ADRs](#decisões-relacionadas) consolidam as decisões fechadas na reunião técnica; este RFC organiza a visão arquitetural para revisão e destaca os pontos adiados ou ainda em aberto antes do início da codificação.

## Contexto e problema

Três clientes B2B — **Atlas Comercial, MaxDistribuição e Nova Cargo** — solicitaram notificações em tempo real sobre mudanças de status de pedidos ([TRANSCRICAO.md](../TRANSCRICAO.md#L18-L28)). Atualmente eles fazem polling periódico em `GET /api/v1/orders`, tornando a integração lenta e custosa. A Atlas sinalizou risco de migração para um concorrente caso a entrega não ocorra até o fim do prazo comercial acordado. Os clientes consideram aceitável uma latência **abaixo de 10 segundos** e o escopo é exclusivamente de saída (OMS → cliente).

O OMS atual (Node.js + TypeScript + Express + Prisma + MySQL 8.0) não possui filas, eventos ou webhooks. A mudança de status em [`OrderService.changeStatus`](../src/modules/orders/order.service.ts#L126-L179) já executa, numa única transação Prisma, validação de máquina de estados, débito/reposição de estoque, atualização de `orders` e inserção em `order_status_history`. Acoplar chamadas HTTP externas nessa transação comprometeria a disponibilidade do fluxo principal de pedidos; gravar eventos fora dela introduziria risco de perda de notificações entre o commit e o disparo.

## Proposta técnica

### Arquitetura geral

```text
API OMS (src/server.ts)                            MySQL (Prisma)                  Worker (src/worker.ts)
───────────────────────                            ──────────────                  ──────────────────────
PATCH /api/v1/orders/:id/status ──┐
  └─ $transaction:                │
     • orders + stock + history   ├──► commit ──► webhook_outbox ◄── polling 2s ──► Processador de entregas
     • publishWebhookEvent(tx) ───┘               (snapshot JSON)                     │
       (filtra endpoints ativos                                                       ├─► HTTPS POST + HMAC
        pelo status de destino)                                                       ├─► Retry (backoff exp.)
                                                                                      └─► webhook_dead_letter
API de gestão (/api/v1) ────────────────────────► webhook_endpoints / deliveries            ▲
Replay admin (role ADMIN + auditoria) ──────────► recoloca evento na outbox ────────────────┘
```

1. **Módulo dedicado com reuso dos padrões do OMS ([ADR-006](adrs/ADR-006-modulo-de-webhooks.md)):** criar `src/modules/webhooks` seguindo a organização existente (controller, service, repository, routes, schemas Zod e processador), reutilizando `AppError` com códigos de prefixo `WEBHOOK_`, o middleware central de erros e o logger Pino.
2. **Publicação transacional e snapshot ([ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md), [ADR-008](adrs/ADR-008-snapshot-do-evento.md)):** `OrderService.changeStatus` invoca `publishWebhookEvent(tx, order, fromStatus, toStatus)` dentro do `$transaction`. Apenas endpoints ativos do cliente que assinam `toStatus` geram linhas UUID na `webhook_outbox`, já com o snapshot enxuto do evento (sem `items`, teto de 64 KB). Falha na inserção reverte toda a transação.
3. **Consumo isolado em polling ([ADR-002](adrs/ADR-002-worker-separado-com-polling.md)):** um processo Node.js separado (`src/worker.ts` / `npm run worker`), com instância própria de `PrismaClient` no mesmo MySQL, lê lotes pequenos das pendências mais antigas a cada **2 segundos**. A fase inicial usa um único worker (ordenação implícita por `order_id`, sem garantia de ordenação global).
4. **Confiabilidade, retry e DLQ ([ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md), [ADR-005](adrs/ADR-005-entrega-at-least-once.md)):** entregas seguem garantia ***at-least-once*** com `X-Event-Id` (UUID) para deduplicação pelo cliente. Chamadas HTTP têm timeout de **10 segundos**; falhas seguem backoff exponencial (`1m / 5m / 30m / 2h / 12h`, teto de 5 tentativas conforme a reunião) e, esgotadas, vão para `webhook_dead_letter`, com reprocessamento manual via endpoint administrativo.
5. **Segurança e controle de acesso ([ADR-004](adrs/ADR-004-hmac-sha256-por-endpoint.md), [ADR-007](adrs/ADR-007-autorizacao-e-replay-administrativo.md)):** destinos exigem HTTPS; cada endpoint recebe uma secret única gerada pelo OMS para assinatura **HMAC-SHA256** (`X-Signature`) e suporta rotação via API com **grace period de 24 horas**. A gestão usa o JWT existente com `customer_id` explícito na requisição (qualquer role autenticada nesta fase), enquanto o replay de DLQ exige role `ADMIN` via `requireRole` e log de auditoria do ator.

## Alternativas consideradas

| Alternativa discutida | Benefício principal | Trade-off e motivo do descarte |
| --- | --- | --- |
| **Chamada HTTP síncrona em `changeStatus`** ([09:03–09:04](../TRANSCRICAO.md#L30-L36)) | Permite conhecer a resposta do receptor na hora, sem outbox nem worker. | Prolongaria a transação de pedidos/estoque diante de clientes lentos e obrigaria a decidir entre rollback de transição válida ou perda do evento se o receptor estivesse fora do ar. |
| **Fila externa com Redis Streams** ([09:07](../TRANSCRICAO.md#L50-L52)) | Desacopla a leitura de eventos do MySQL de pedidos. | Exigiria subir e operar Redis Cluster em um time pequeno (*overengineering*) e ainda demandaria coordenação com o commit SQL. |
| **Acionamento por trigger do MySQL** ([09:09](../TRANSCRICAO.md#L62-L64)) | Reduziria o intervalo entre gravação e notificação ao worker. | MySQL não tem `LISTEN/NOTIFY` nativo; triggers executam apenas SQL e exigiriam mecanismos improvisados para avisar um processo externo. Produto aceitou o polling de 2 segundos. |
| **Entrega *exactly-once*** ([09:25](../TRANSCRICAO.md#L154-L158)) | Evitaria deduplicação no código dos clientes. | Exigiria coordenação distribuída dos dois lados; *at-least-once* com `X-Event-Id` segue o padrão de mercado (Stripe, GitHub) com muito menor complexidade. |
| **Retry indefinido ou apenas 3 tentativas** ([09:15–09:16](../TRANSCRICAO.md#L96-L100)) | Retry infinito dispensa replay; 3 tentativas descartam falhas mais rápido. | Retry infinito acumula eventos órfãos de clientes inativos; 3 tentativas (~30 min) não cobrem janelas reais de manutenção planejada de 2 horas. |
| **Secret global única na plataforma** ([09:21](../TRANSCRICAO.md#L126)) | Apenas uma credencial para administrar. | Um vazamento em um cliente comprometeria toda a base de integrações. |

## Questões em aberto

### Pontos explicitamente adiados na reunião

1. **Rate limiting de saída por cliente** ([09:38–09:39](../TRANSCRICAO.md#L224-L230)): se um cliente tiver picos (ex.: 50 pedidos mudando de status em 1 minuto), a equipe decidiu **observar o comportamento em produção** antes de implementar limitação de envios.
2. **Retenção e arquivamento da outbox** ([09:08](../TRANSCRICAO.md#L56)): foi sugerido arquivar linhas entregues após cerca de 30 dias, mas a política ficou **fora do escopo desta fase** — mantendo em aberto como conciliar retenção com a consulta das últimas 100 entregas por endpoint ([09:34](../TRANSCRICAO.md#L202)).

*(Alertas por e-mail em caso de falhas consecutivas e painel visual de gestão também foram explicitamente deixados fora desta fase: [09:37–09:40](../TRANSCRICAO.md#L218-L234).)*

### Pontos técnicos para fechamento na revisão da equipe

Os itens abaixo surgiram ao confrontar a transcrição com o código existente e **não foram decididos na reunião**, ficando abertos para confirmação dos revisores antes da implementação:

3. **Isolamento por cliente (tenant) e papel no cadastro público:** a reunião definiu que o CRUD fica aberto a qualquer role autenticada por enquanto ([09:37](../TRANSCRICAO.md#L216)) recebendo `customer_id` na requisição. No código atual, [`prisma/schema.prisma`](../prisma/schema.prisma#L25-L54) não vincula `User` a `Customer` e [`src/modules/auth/auth.schemas.ts`](../src/modules/auth/auth.schemas.ts#L3-L8) aceita `role: 'ADMIN'` em `/api/v1/auth/register`. **Pergunta:** na Fase 1, aceitamos o modelo atual com operadores internos ou já introduzimos vínculo usuário–cliente e bloqueio de autoatribuição de `ADMIN`?
4. **Contagem exata de tentativas vs. intervalos de backoff:** a reunião registrou *"total 5 tentativas"* ([09:15](../TRANSCRICAO.md#L96), [09:48](../TRANSCRICAO.md#L282)) e listou **5 intervalos** (`1m, 5m, 30m, 2h, 12h`, somando ~15 h em [09:17](../TRANSCRICAO.md#L104)). **Pergunta:** são 1 envio inicial + 5 retentativas (6 envios no total, cobrindo ~15 h) ou 5 envios no total (4 intervalos)?
5. **Semântica de status HTTP na entrega:** a reunião fixou timeout de 10 s ([09:42](../TRANSCRICAO.md#L250)), mas não classificou respostas `3xx` e `4xx` (ex.: se `404`/`400` entra em retry ou vai direto à DLQ, e se redirecionamentos são seguidos).
6. **Detalhes de rotação de secret e incidentes:** o formato exato de `X-Signature` durante o grace period de 24 h (ex.: múltiplas assinaturas vs. validação sequencial) e a eventual necessidade de revogação imediata em caso de vazamento ficam para alinhamento na revisão de segurança de Sofia ([09:46](../TRANSCRICAO.md#L274)).
7. **Eventos em voo durante alterações de endpoint e retries:** o que fazer com pendências já gravadas quando um endpoint é desativado, removido ou tem sua URL editada, e se um evento posterior do mesmo pedido (`PROCESSING`) deve ser enviado enquanto o anterior (`PAID`) aguarda retry.

## Impacto e riscos

- **Carga no MySQL e latência de pedidos:** a seleção de assinantes e inserção na outbox passam a integrar a transação de `changeStatus`, e o worker adiciona um segundo pool de conexões e leituras a cada 2 s. Índices por status e `created_at` e leitura em lotes pequenos mitigam a degradação.
- **Meta de 10 segundos sob destinos lentos:** com polling de 2 s e timeout HTTP de 10 s em worker único, clientes lentos podem atrasar entregas subsequentes no lote.
- **Segurança de credenciais e autorização:** [`src/shared/logger/index.ts`](../src/shared/logger/index.ts#L4-L19) não redacta `secret` atualmente, e a ausência de vínculo usuário–cliente no banco atual expõe risco de acesso cruzado caso o CRUD seja aberto externamente sem endurecimento.
- **Integração dos receptores:** como a entrega é *at-least-once* e sem ordenação global, receptores que não deduplicarem por `X-Event-Id` poderão aplicar efeitos duplicados; o portal de desenvolvedor precisa documentar esse contrato ([09:26](../TRANSCRICAO.md#L156)).
- **Cronograma:** a estimativa de **3 sprints** ([09:46–09:47](../TRANSCRICAO.md#L272-L276)) inclui obrigatoriamente ao menos **2 dias úteis** de revisão de segurança por Sofia antes do deploy.

## Decisões relacionadas

| ADR | Decisão registrada |
| --- | --- |
| [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md) | Padrão Outbox no MySQL dentro da mesma transação de mudança de status |
| [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) | Worker em processo Node.js separado com polling a cada 2 segundos |
| [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) | Política de retry com backoff exponencial (`1m/5m/30m/2h/12h`), timeout 10s e DLQ em tabela separada |
| [ADR-004](adrs/ADR-004-hmac-sha256-por-endpoint.md) | Autenticação HMAC-SHA256 com secret única por endpoint e rotação com grace period de 24 horas |
| [ADR-005](adrs/ADR-005-entrega-at-least-once.md) | Garantia de entrega *at-least-once* com `X-Event-Id` para deduplicação pelo cliente |
| [ADR-006](adrs/ADR-006-modulo-de-webhooks.md) | Novo módulo `src/modules/webhooks` reutilizando os padrões existentes do OMS |
| [ADR-007](adrs/ADR-007-autorizacao-e-replay-administrativo.md) | Autenticação JWT com `customer_id` explícito no CRUD e role `ADMIN` + auditoria no replay de DLQ |
| [ADR-008](adrs/ADR-008-snapshot-do-evento.md) | Snapshot do payload JSON enxuto renderizado na inserção na outbox |
