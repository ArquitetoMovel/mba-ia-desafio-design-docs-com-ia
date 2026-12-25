# PRD — Sistema de Webhooks de Notificação de Pedidos

## 1. Resumo e contexto da feature

O Order Management System (OMS) opera em produção gerenciando clientes, produtos e o ciclo de vida transacional de pedidos em MySQL via Prisma, mas atualmente não dispõe de notificações assíncronas, filas ou webhooks. Três clientes B2B estratégicos — **Atlas Comercial, MaxDistribuição e Nova Cargo** — solicitaram notificações em tempo real (latência aceita abaixo de **10 segundos**) sempre que o status dos seus pedidos mudar ([TRANSCRICAO.md](../TRANSCRICAO.md#L18-L28)).

Esta feature introduz um **Sistema de Webhooks de Notificação de Pedidos** exclusivamente de saída (*outbound*, do OMS para os clientes). Pela API autenticada do OMS, cada cliente cadastra endpoints HTTPS e escolhe quais status de pedido deseja acompanhar. Sempre que um pedido transita de status, o OMS registra o evento de forma atômica junto à mudança e o entrega assincronamente com assinatura verificável, retentativas automáticas, histórico consultável e reprocessamento administrativo de falhas.

A proposta arquitetural e as questões em aberto constam no [RFC](RFC.md); as decisões fechadas na reunião técnica estão nos [8 ADRs](adrs/README.md); e a especificação técnica detalhada de implementação está no [FDD](FDD.md).

## 2. Problema e motivação

| Problema atual | Impacto no cliente e no negócio | Oportunidade com webhooks |
| --- | --- | --- |
| **Polling contínuo em `GET /orders`** | Clientes consultam a listagem periodicamente mesmo sem alterações, encarecendo e atrasando suas integrações ([09:00 Marcos](../TRANSCRICAO.md#L18)). | Notificar proativamente apenas os endpoints interessados em cada mudança de status. |
| **Risco comercial imediato (churn)** | A Atlas Comercial sinalizou possibilidade de migrar para um concorrente caso a solução não seja entregue até o fim do prazo comercial (fim de novembro / trimestre) ([09:00](../TRANSCRICAO.md#L18), [09:45 Marcos](../TRANSCRICAO.md#L270)). | Entregar a solução na estimativa de 3 sprints com revisão de segurança incluída. |
| **Perda de visibilidade de transições rápidas** | Consultas esporádicas mostram apenas o estado atual, podendo ocultar etapas intermediárias. | Registrar um snapshot enxuto de cada transição no instante em que ocorre. |
| **Acoplamento a sistemas externos instáveis** | Disparar chamadas HTTP dentro da mudança de status travaria pedidos e estoque caso um cliente ficasse lento ou indisponível ([09:04 Bruno](../TRANSCRICAO.md#L32-L36)). | Desacoplar entrega via outbox transacional, worker independente, backoff exponencial e DLQ. |

## 3. Público-alvo e cenários de uso

- **Clientes B2B e seus representantes integradores (Atlas Comercial, MaxDistribuição, Nova Cargo e futuros clientes):**
  - Cadastram, listam, editam e removem endpoints HTTPS via API autenticada do OMS, filtrando apenas os status de interesse (ex.: `SHIPPED` e `DELIVERED`).
  - Rotacionam secrets pela API com janela de 24 horas para migrar credenciais sem downtime.
  - Consultam o histórico das últimas 100 entregas para depurar falhas e consultam `GET /orders/:id` quando precisam dos itens detalhados do pedido.
- **Sistemas receptores dos clientes:**
  - Recebem requisições HTTPS de `order.status_changed`, verificam autenticidade/integridade via HMAC-SHA256 (`X-Signature`) usando `X-Webhook-Id` e deduplicam eventuais repetições por `X-Event-Id`.
- **Operadores e Administradores do OMS:**
  - Operadores continuam executando mudanças de status de pedidos sem degradação causada por falhas externas e podem gerenciar configurações de webhooks nesta fase inicial.
  - Administradores (`ADMIN`) investigam falhas permanentes na DLQ e acionam o replay manual com registro de auditoria.

## 4. Objetivos e métricas de sucesso

| Objetivo | Métrica e meta quantitativa | Origem / forma de validação |
| --- | --- | --- |
| **Entregar notificações em "tempo real"** | Latência **< 10 segundos** entre o commit da mudança de status e o recebimento pelo receptor saudável em operação normal. | Meta direta dos clientes ([09:02 Marcos](../TRANSCRICAO.md#L22)); validação em testes ponta a ponta medindo commit → entrega. |
| **Garantir consistência transacional de pedidos** | **0** mudanças de status confirmadas sem evento devido na outbox e **0** eventos publicados para transações revertidas. | Requisito de atomicidade ([09:06 Diego](../TRANSCRICAO.md#L48), [09:40 Bruno](../TRANSCRICAO.md#L238)); validação com testes de falha injetada. |
| **Garantir confiabilidade de entrega** | **100%** dos eventos que esgotam o limite de retries preservados na DLQ com payload, motivo e timestamp; **100%** dos replays administrativos auditados com o ator `ADMIN`. | Requisitos de DLQ e auditoria ([09:18 Diego](../TRANSCRICAO.md#L110), [09:36 Sofia](../TRANSCRICAO.md#L210)). |
| **Evitar efeitos duplicados em reentregas** | **1** efeito aplicado para **2** recebimentos do mesmo `X-Event-Id` em receptor idempotente. | Garantia *at-least-once* ([09:24–09:26 Diego/Larissa](../TRANSCRICAO.md#L146-L158)). |
| **Reduzir polling dos clientes** | Redução observada de chamadas a `GET /orders` por cliente após adesão aos webhooks *(sem meta percentual fixa definida na reunião)*. | Acompanhamento comparativo pré e pós-adoção junto aos clientes piloto ([09:00 Marcos](../TRANSCRICAO.md#L18)). |

## 5. Escopo

### 5.1 Escopo incluído
- Notificações **de saída (*outbound*)** para eventos `order.status_changed` disparados na mudança de status de pedidos.
- API autenticada para cadastro, listagem, edição, remoção, filtro por status, rotação de secret (grace period de 24 h) e consulta das últimas 100 entregas por endpoint.
- Persistência transacional em `webhook_outbox` (snapshot enxuto sem `items`, limite de 64 KB), processamento por worker separado em polling de 2 s, assinatura HMAC-SHA256 por endpoint, timeout de 10 s, retry com backoff exponencial (`1m/5m/30m/2h/12h`), DLQ em `webhook_dead_letter` e replay manual por `ADMIN` com auditoria.
- Documentação no portal de desenvolvedor orientando os clientes sobre integração via API e deduplicação por `X-Event-Id` ([09:26](../TRANSCRICAO.md#L156), [09:40 Marcos](../TRANSCRICAO.md#L236)).

### 5.2 Fora de escopo
Explicitamente descartados ou adiados durante a reunião técnica:
- **Alertas por e-mail ao cliente em caso de falhas consecutivas** — adiado para fase futura ([09:37–09:38 Larissa/Marcos](../TRANSCRICAO.md#L218-L222)).
- **Dashboard / painel visual para o cliente gerenciar webhooks** — fora desta fase; gestão será apenas via API e o painel ficará sob responsabilidade futura do time de frontend ([09:39–09:40 Marcos/Larissa](../TRANSCRICAO.md#L232-L234)).
- **Webhooks de entrada (*inbound*)** — clientes apenas recebem notificações ([09:02–09:03 Sofia/Marcos](../TRANSCRICAO.md#L24-L28)).
- **Envio da lista de `items` no payload do webhook** — omitido para manter payload enxuto; clientes consultam `GET /orders/:id` se precisarem de detalhes ([09:43 Diego](../TRANSCRICAO.md#L256)).
- **Rate limiting de envio por cliente** — não entra agora; a equipe decidiu observar o uso em produção antes de decidir ([09:38–09:39 Diego/Larissa](../TRANSCRICAO.md#L224-L230)).
- **Política de arquivamento/retenção da outbox** — sugestão de arquivar após ~30 dias ficou explicitamente fora do escopo desta feature ([09:08 Diego](../TRANSCRICAO.md#L56)).
- **Abordagens técnicas descartadas:** chamadas HTTP síncronas na transação de pedidos, Redis Streams, triggers de banco para notificar o worker, entrega *exactly-once*, garantia de ordenação global, múltiplos workers em paralelo, retries indefinidos e limite de apenas 3 tentativas ([RFC — Alternativas consideradas](RFC.md#alternativas-consideradas)).

## 6. Requisitos funcionais

As capacidades abaixo organizam o produto em 8 blocos funcionais (`F01` existente no OMS; `F02`–`F08` novos):

### F01. Mudança de status e controle de estoque *(existente no OMS)*
- **RF01:** Preservar intacto o fluxo de transição de status (`PENDING → PAID → PROCESSING → SHIPPED → DELIVERED`, com cancelamento a partir dos três primeiros estados), o débito/reposição transacional de estoque e a auditoria em `order_status_history` em `PATCH /api/v1/orders/:id/status` ([`order.status.ts`](../src/modules/orders/order.status.ts), [`order.service.ts`](../src/modules/orders/order.service.ts#L126-L179)).

### F02. Gestão de endpoints e filtros de eventos
- **RF02:** Permitir cadastrar endpoint de webhook via `POST` autenticado com JWT, recebendo `customer_id` (no path ou body), URL HTTPS obrigatória e lista de status de destino que deseja assinar; o OMS gera uma secret única por endpoint e a devolve na criação ([09:21](../TRANSCRICAO.md#L126-L128), [09:23](../TRANSCRICAO.md#L138), [09:31–09:33](../TRANSCRICAO.md#L184-L194)).
- **RF03:** Permitir listar via `GET` os webhooks cadastrados de um cliente, sem expor as secrets ([09:33 Bruno](../TRANSCRICAO.md#L192)).
- **RF04:** Permitir editar via `PATCH` a configuração de um webhook (URL HTTPS, filtro de status e estado ativo) ([09:21 Bruno](../TRANSCRICAO.md#L128), [09:33 Bruno](../TRANSCRICAO.md#L192)).
- **RF05:** Permitir remover via `DELETE` um webhook cadastrado ([09:33 Bruno](../TRANSCRICAO.md#L192)).

### F03. Rotação de secret por endpoint
- **RF06:** Disponibilizar endpoint na API para rotacionar a secret de um webhook específico, mantendo a secret anterior e a nova válidas em paralelo por **24 horas** (grace period) para migração do receptor e invalidando a anterior após esse prazo ([09:21–09:22 Sofia](../TRANSCRICAO.md#L130-L134)).

### F04. Publicação transacional e snapshot do evento
- **RF07:** Na mudança de status do pedido, filtrar os webhooks ativos do cliente pelo novo status (`toStatus`) e gravar as notificações devidas na `webhook_outbox` dentro da mesma transação SQL; sem interessados, não gravar linhas; em caso de falha na inserção, reverter toda a transação ([09:06 Diego](../TRANSCRICAO.md#L48), [09:33–09:34 Marcos/Bruno](../TRANSCRICAO.md#L194-L200), [09:40–09:41 Bruno/Diego](../TRANSCRICAO.md#L238-L244)).
- **RF08:** Persistir o snapshot JSON já renderizado na inserção na outbox com ID UUID, contendo `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents`, omitindo `items` ([09:43 Diego](../TRANSCRICAO.md#L256), [09:51–09:52 Larissa/Diego/Bruno](../TRANSCRICAO.md#L304-L314)).

### F05. Entrega assíncrona assinada e at-least-once
- **RF09:** Processar eventos pendentes da outbox por meio de um worker em processo Node.js separado da API, consultando em polling a cada **2 segundos** os eventos mais antigos em lotes pequenos (single-worker, ordenação implícita por `order_id`) ([09:08–09:13 Diego/Larissa](../TRANSCRICAO.md#L56-L86)).
- **RF10:** Enviar cada evento via `POST` HTTPS com assinatura **HMAC-SHA256** sobre o corpo da requisição e cabeçalhos `Content-Type: application/json`, `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp` e `X-Signature` ([09:20–09:23 Sofia](../TRANSCRICAO.md#L120-L138), [09:44–09:45 Diego/Sofia](../TRANSCRICAO.md#L262-L266)).
- **RF11:** Garantir entrega ***at-least-once*** preservando o mesmo `X-Event-Id` (UUID) em todas as tentativas do evento, permitindo deduplicação pelo sistema receptor ([09:24–09:26 Diego/Larissa](../TRANSCRICAO.md#L146-L158)).

### F06. Retentativas com backoff e Dead Letter Queue (DLQ)
- **RF12:** Tratar chamadas que não respondam em **10 segundos** como falha e aplicar política de retry com backoff exponencial de **1m / 5m / 30m / 2h / 12h** com teto de **5 tentativas** conforme registrado na reunião ([09:15–09:17 Diego/Larissa](../TRANSCRICAO.md#L92-L108), [09:42 Diego](../TRANSCRICAO.md#L250), [09:48 Larissa](../TRANSCRICAO.md#L282)).
- **RF13:** Ao esgotar as tentativas, mover o evento para a tabela separada `webhook_dead_letter` preservando payload, motivo da falha e timestamp ([09:15](../TRANSCRICAO.md#L92), [09:18 Diego](../TRANSCRICAO.md#L110)).

### F07. Histórico de entregas
- **RF14:** Disponibilizar consulta das **últimas 100 entregas** de um webhook (`GET /webhooks/:id/deliveries`) exibindo sucesso/falha, payload enviado, resposta recebida e tempo de resposta ([09:34 Marcos](../TRANSCRICAO.md#L202)).

### F08. Replay administrativo e auditoria
- **RF15:** Disponibilizar endpoint administrativo (`POST /admin/webhooks/dead-letter/:id/replay`) restrito à role `ADMIN` (reaproveitando `requireRole`) para recolocar uma entrada da DLQ como pendente na outbox ([09:18–09:19 Diego/Larissa](../TRANSCRICAO.md#L114-L116), [09:35–09:36 Larissa/Sofia](../TRANSCRICAO.md#L204-L212)).
- **RF16:** Registrar em log de auditoria a identidade do administrador que executou cada replay de DLQ ([09:36 Sofia](../TRANSCRICAO.md#L210)).

## 7. Requisitos não funcionais

| ID | Categoria | Requisito | Origem |
| --- | --- | --- | --- |
| **RNF01** | Latência | Entrega ao receptor saudável abaixo de **10 segundos** no fluxo normal (polling de 2 s). | [09:02 Marcos](../TRANSCRICAO.md#L22), [09:10 Larissa](../TRANSCRICAO.md#L68) |
| **RNF02** | Isolamento e disponibilidade | Zero chamadas HTTP na transação de pedidos; worker em processo separado (reinícios da API não derrubam o worker); timeout HTTP de **10 s** por tentativa. | [09:04 Bruno](../TRANSCRICAO.md#L32), [09:11 Diego](../TRANSCRICAO.md#L70), [09:42 Diego](../TRANSCRICAO.md#L250) |
| **RNF03** | Limite de payload | Tamanho máximo de **64 KB** por evento; caso exceda, sinalizar erro sem truncar e sem enviar. | [09:23–09:24 Sofia/Diego/Larissa](../TRANSCRICAO.md#L140-L144) |
| **RNF04** | Segurança | HTTPS obrigatório nas URLs cadastradas; HMAC-SHA256 com secret única por endpoint; rotação com grace period de 24 h; ocultação de secrets nos logs Pino; role `ADMIN` e auditoria no replay. | [09:19–09:23 Sofia](../TRANSCRICAO.md#L118-L138), [09:36 Sofia](../TRANSCRICAO.md#L210), [`logger/index.ts`](../src/shared/logger/index.ts#L4-L11) |
| **RNF05** | Manutenibilidade e padrões | Novo módulo `src/modules/webhooks` seguindo a arquitetura do OMS (`AppError` com prefixo `WEBHOOK_`, Zod, `errorMiddleware`, Pino, UUIDs e mesmo MySQL/Prisma). | [09:27–09:30 Bruno/Larissa](../TRANSCRICAO.md#L162-L180), [09:51 Larissa](../TRANSCRICAO.md#L304) |

## 8. Decisões e trade-offs principais

| Decisão | Trade-off principal | Registro |
| --- | --- | --- |
| Outbox no MySQL em vez de HTTP síncrono ou Redis Streams | Mantém atomicidade sem nova infra, ao custo de escritas extras na transação de pedidos e crescimento da tabela no banco operacional. | [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md) |
| Worker em processo separado com polling de 2 s | Isola o ciclo de vida da API e evita gambiarras de trigger no MySQL, ao custo de latência base de até 2 s e limitação a single-worker sem ordenação global. | [ADR-002](adrs/ADR-002-worker-separado-com-polling.md) |
| Backoff exponencial (`1m/5m/30m/2h/12h`) + DLQ separada | Cobre manutenções planejadas de horas sem acumular falhas eternas, exigindo replay manual após esgotamento e sem alerta por e-mail nesta fase. | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| HMAC-SHA256 com secret por endpoint e grace period de 24 h | Contém o raio de vazamento e permite migração sem downtime, exigindo gestão temporária de duas chaves e redaction em logs. | [ADR-004](adrs/ADR-004-hmac-sha256-por-endpoint.md) |
| Entrega *at-least-once* com `X-Event-Id` | Evita coordenação distribuída complexa, transferindo a responsabilidade de deduplicação para o sistema receptor. | [ADR-005](adrs/ADR-005-entrega-at-least-once.md) |
| Reuso dos padrões existentes em `src/modules/webhooks` | Reduz curva de aprendizado e tempo de entrega, mantendo fronteira limpa via `publishWebhookEvent(tx, ...)`. | [ADR-006](adrs/ADR-006-modulo-de-webhooks.md) |
| JWT com `customer_id` explícito no CRUD e `ADMIN` no replay | Reutiliza autenticação existente dentro do prazo, deixando endurecimento de isolamento por cliente para alinhamento na RFC/fases seguintes. | [ADR-007](adrs/ADR-007-autorizacao-e-replay-administrativo.md) |
| Snapshot renderizado na inserção (sem `items`) | Preserva fidelidade histórica e evita leituras extras no worker, ao custo de armazenar o JSON por evento. | [ADR-008](adrs/ADR-008-snapshot-do-evento.md) |

## 9. Dependências

### Parte 1. Dependências e prioridades entre funcionalidades

| ID | Funcionalidade | Prioridade | Depende de |
| --- | --- | --- | --- |
| **F01** | Mudança de status e estoque *(existente)* | 1 | — |
| **F02** | Gestão de endpoints e filtros | 1 | — |
| **F03** | Rotação de secret por endpoint | 1 | F02 |
| **F04** | Publicação transacional e snapshot do evento | 1 | F01, F02 |
| **F05** | Entrega assíncrona assinada e at-least-once | 1 | F02, F03, F04 |
| **F06** | Retentativas com backoff e DLQ | 1 | F05 |
| **F07** | Histórico de entregas | 2 | F02, F05 |
| **F08** | Replay administrativo e auditoria | 2 | F06 |

### Parte 2. Dependências técnicas, operacionais e de negócio

- **Código e banco do OMS:** extensão de [`OrderService.changeStatus`](../src/modules/orders/order.service.ts#L126-L179), migração Prisma no MySQL 8.0, atualização de `redactPaths` no Pino ([`src/shared/logger/index.ts`](../src/shared/logger/index.ts#L4-L11)) e reutilização de `authenticate`/`requireRole` ([`src/middlewares/auth.middleware.ts`](../src/middlewares/auth.middleware.ts)).
- **Alinhamento da RFC antes da codificação:** fechamento pela equipe das [questões em aberto do RFC](RFC.md#questões-em-aberto) (contagem de tentativas vs. intervalos, tratamento de códigos HTTP `3xx`/`4xx`, isolamento por tenant e eventos em voo).
- **Revisão obrigatória de Segurança:** reserva mínima de **2 dias úteis** para Sofia revisar geração de secrets e assinatura HMAC antes do deploy, incluídos na estimativa de **3 sprints** ([09:46–09:47 Larissa/Sofia](../TRANSCRICAO.md#L272-L276)).
- **Portal de desenvolvedor e clientes:** publicação de orientações de integração via API e deduplicação por `X-Event-Id` por Produto ([09:26](../TRANSCRICAO.md#L156), [09:40 Marcos](../TRANSCRICAO.md#L236)) e disponibilidade de receptores HTTPS nos clientes.

### Parte 3. Ondas de execução e diagrama de dependências

- **Onda 1:** F01 *(regressão)*, F02
- **Onda 2:** F03, F04
- **Onda 3:** F05
- **Onda 4:** F06, F07
- **Onda 5:** F08

```mermaid
graph TD
  F01["F01 · Pedidos (existente)"] --> F04["F04 · Publicação e Snapshot"]
  F02["F02 · Endpoints e Filtros"] --> F03["F03 · Rotação de Secret"]
  F02 --> F04
  F02 --> F05["F05 · Entrega Assinada"]
  F03 --> F05
  F04 --> F05
  F05 --> F06["F06 · Retry e DLQ"]
  F02 --> F07["F07 · Histórico"]
  F05 --> F07
  F06 --> F08["F08 · Replay Admin"]
```

### Parte 4. Legenda de prioridades

- **1 — Essencial:** núcleo indispensável para publicar e entregar webhooks com segurança e resiliência.
- **2 — Importante:** observabilidade para o cliente (histórico) e recuperação operacional (replay auditado), integrantes desta mesma entrega.

## 10. Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| **Atraso na entrega acima de 10 s por destinos lentos ou picos de volume** | Alta | Quebra da expectativa de tempo real dos clientes B2B | Polling de 2 s com índices em `(status, created_at)`, leitura em lotes pequenos, timeout de 10 s e teste de carga exploratório (50 mudanças/min). |
| **Acesso cruzado entre clientes ou criação indevida de `ADMIN`** | Alta | Exposição de configurações/entregas ou replay não autorizado | Avaliar com Segurança na revisão da RFC o vínculo usuário–cliente e o bloqueio de `role: ADMIN` em `/auth/register` ([`auth.schemas.ts`](../src/modules/auth/auth.schemas.ts#L3-L8)). |
| **Vazamento de secret em logs do OMS ou do cliente** | Média | Comprometimento da autenticidade das notificações do endpoint | Secret exclusiva por endpoint, rotação com grace period de 24 h, inclusão de `secret` em `redactPaths` do Pino e revisão de 2 dias úteis da Sofia. |
| **Duplicação de efeitos no receptor em reentregas** | Média | Ações repetidas no ERP/logística do cliente | Preservar `X-Event-Id` entre tentativas e destacar a deduplicação no portal de desenvolvedor. |
| **Crescimento contínuo da outbox no MySQL de pedidos** | Média | Aumento de custo de disco e degradação de leitura | Monitorar profundidade e tamanho das tabelas desde o início e planejar a política de arquivamento (30 dias) na fase seguinte. |
| **Atraso frente ao prazo comercial da Atlas Comercial** | Média | Risco de migração do cliente para concorrente | Acompanhar o plano de 3 sprints (modelagem, worker/retry, CRUD/deliveries, integração/testes) preservando a janela final de 2 dias úteis de Segurança. |

## 11. Critérios de aceitação

- **F01 (Regressão de pedidos):** transições válidas debitam/repõem estoque e gravam histórico normalmente; transições inválidas (`409`) e falta de estoque (`422`) não geram notificações.
- **F02 (Gestão de endpoints):** clientes autenticados conseguem criar (recebendo secret única), listar (sem expor secrets), editar e remover endpoints HTTPS com filtro de status; URLs `http://` são rejeitadas com erro de validação `WEBHOOK_INVALID_URL`.
- **F03 (Rotação de secret):** a rotação gera nova secret e mantém a anterior válida em paralelo por 24 horas, expirando-a ao término da janela.
- **F04 (Publicação e snapshot):** apenas endpoints ativos inscritos no novo status geram eventos na outbox; falhas de gravação na outbox revertem toda a transação do pedido; o payload contém os 9 campos definidos sem `items` e falha sem truncar acima de 64 KB.
- **F05 (Entrega assinada):** o worker em processo separado entrega em `< 10 s` em fluxo normal, permanece ativo quando a API reinicia, assina com HMAC-SHA256 e envia os 5 cabeçalhos acordados com `X-Event-Id` preservado em repetições.
- **F06 (Retry e DLQ):** chamadas sem resposta em 10 s falham e seguem o backoff exponencial (`1m/5m/30m/2h/12h`); ao esgotar o limite, o evento é salvo em `webhook_dead_letter` com payload, motivo e timestamp e não é mais retentado automaticamente.
- **F07 (Histórico):** `GET /webhooks/:id/deliveries` retorna as últimas 100 entregas do endpoint com sucesso/falha, payload, resposta e tempo de resposta.
- **F08 (Replay administrativo):** `POST /admin/webhooks/dead-letter/:id/replay` rejeita usuários sem role `ADMIN` (`403`), recoloca a entrada como pendente na outbox para usuários `ADMIN` e registra auditoria identificando quem executou o replay.

## 12. Estratégia de testes e validação

- **Regressão da base existente:** executar e manter verdes as suítes existentes [`tests/orders.test.ts`](../tests/orders.test.ts) e [`tests/auth.test.ts`](../tests/auth.test.ts) com Vitest, Supertest e MySQL isolado (atualizando a limpeza de tabelas em [`tests/setup.ts`](../tests/setup.ts)).
- **Testes de integração e contrato:** cobrir todos os endpoints de webhooks, validação de URL HTTPS, omissão de secrets, autorização JWT/`requireRole('ADMIN')`, auditoria de replay e atomicidade/rollback de `OrderService.changeStatus`.
- **Testes do worker e resiliência (com relógio controlado e receptor HTTPS local):** validar polling de 2 s, latência `< 10 s`, verificação de HMAC-SHA256 e rotação de 24 h, idempotência por `X-Event-Id`, timeout de 10 s, progressão de backoff, envio à DLQ e replay ponta a ponta.
- **Ensaio exploratório de carga:** simular cenário de **50 mudanças de status em 1 minuto** ([09:38 Diego](../TRANSCRICAO.md#L224)) misturando destinos rápidos e lentos para observar latência de `changeStatus`, profundidade da fila e uso de conexões MySQL.
- **Validação de segurança pré-deploy:** verificação automatizada de ausência de secrets nos logs Pino e revisão técnica obrigatória de **pelo menos 2 dias úteis** por Sofia sobre geração de secrets e HMAC ([09:46 Sofia](../TRANSCRICAO.md#L274)).
