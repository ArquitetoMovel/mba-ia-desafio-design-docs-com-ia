# Design Docs — Sistema de Webhooks de Notificação de Pedidos

## Sobre o desafio

Este repositório entrega o pacote completo de documentação técnica (*design docs*) para a feature **Sistema de Webhooks de Notificação de Pedidos** de um Order Management System (OMS) em Node.js, TypeScript, Express, Prisma e MySQL. O ponto de partida foi exclusivamente o código-fonte existente da aplicação — que ainda não possui filas, eventos ou notificações externas — e a transcrição literal de uma reunião técnica de 55 minutos ([TRANSCRICAO.md](TRANSCRICAO.md)) entre Tech Lead, PM, Engenharia de Pedidos, Engenharia de Plataforma e Segurança.

O objetivo foi atuar como maestro no uso de ferramentas de IA para extrair requisitos, filtrar o que foi explicitamente descartado ou adiado, respeitar a fronteira de responsabilidade de cada artefato (**PRD**, **RFC**, **ADRs**, **FDD** e **Tracker de Rastreabilidade**) e garantir que toda informação documentada fosse rastreável à transcrição ou ao código-fonte, sem alterar nenhum arquivo de código (`src/`, `prisma/`, `tests/` ou configurações).

## Ferramentas de IA utilizadas

- **Codex (com GPT Astra):** utilizado na exploração inicial do código-fonte e da transcrição e na produção da primeira versão completa do pacote documental, operando com três extensões especializadas:
  - **Plugin `adr-management`:** geração estruturada dos 8 registros de decisão arquitetural (ADRs) no formato MADR, vinculando contexto, opções consideradas, consequências e referências.
  - **Plugin `sdd-builder` (baseado no *PRD Writer*):** consolidação do PRD, decomposição das funcionalidades (`F01`–`F08`), mapeamento de dependências/ondas e geração do artefato auxiliar de acompanhamento SDD (`docs/prd_map_progress.json`).
  - **Skill baseada no *FDD Writer*:** elaboração da especificação técnica acionável (`docs/FDD.md`), incluindo integração arquivo a arquivo com o código do OMS, fluxos detalhados, contratos HTTP, exemplos de assinatura HMAC-SHA256, matriz de erros `WEBHOOK_*` e observabilidade.
- **Google Antigravity:** utilizado na auditoria crítica de conformidade do PR #1 contra todos os requisitos e critérios de aceite do desafio, na validação automatizada de links, números de linha, timestamps da transcrição e digests HMAC-SHA256, e na aplicação das correções documentais consolidadas no PR #2.

## Workflow adotado

O trabalho foi organizado em ciclos incrementais seguindo a arquitetura de baixo nível para o alto nível e encerrando com auditoria cruzada:

1. **Exploração conjunta de código e transcrição:** leitura de `TRANSCRICAO.md`, `prisma/schema.prisma`, `src/modules/orders/*`, middlewares (`auth`, `validate`, `error`, `request-logger`), `src/shared/*`, `package.json`, `docker-compose.yml` e testes (`tests/orders.test.ts`, `tests/auth.test.ts`, `tests/setup.ts`).
2. **ADRs primeiro (`adr-management`):** formalização das 6 decisões principais da reunião mais 2 decisões complementares (autorização/replay e snapshot na inserção).
3. **RFC de arquitetura:** consolidação da proposta técnica em nível arquitetural, alternativas descartadas e questões em aberto.
4. **FDD de implementação (*FDD Writer*):** detalhamento dos fluxos, contratos HTTP, matriz `WEBHOOK_*`, integração direta com 12 arquivos reais do código, observabilidade e testes.
5. **PRD de produto (`sdd-builder` / *PRD Writer*):** síntese orientada a produto, negócio, escopo, requisitos funcionais/não funcionais, riscos e roadmap SDD (`docs/prd_map_progress.json`).
6. **Tracker e PR #1:** construção da matriz de rastreabilidade e abertura/merge do PR #1.
7. **Auditoria de conformidade, correções e PR #2 (Antigravity):** revisão crítica rigorosa do PR #1 frente ao enunciado, remoção de decisões extrapoladas fora da transcrição, padronização dos nomes dos ADRs, reconstrução do Tracker sem linhas indiretas, escrita deste `README.md` e verificação automatizada integral antes de abrir o PR #2.

## Prompts customizados

Abaixo estão exemplos representativos dos prompts escritos e adaptados durante a produção e auditoria do pacote:

### Prompt 1 — Extração filtrada e ancoragem no código (ADRs e FDD)

```text
Analise TRANSCRICAO.md e o código-fonte do OMS (especialmente src/modules/orders/order.service.ts,
order.status.ts, src/middlewares/*, src/shared/*, src/app.ts, src/routes/index.ts e prisma/schema.prisma).

Antes de redigir qualquer documento, classifique tudo o que aparece na transcrição em 4 grupos:
1. Decisões arquiteturais fechadas (com timestamp e falante).
2. Requisitos funcionais e não funcionais explícitos.
3. Ideias explicitamente descartadas ou adiadas (que NÃO podem virar requisito).
4. Lacunas reais ao cruzar a transcrição com o código existente (ex.: JWT sem customer_id,
   redactPaths do Pino sem secret, registerSchema aceitando ADMIN).

Regra estrita: não invente endpoints, modos extras, métricas contratuais nem regras que não
tenham origem explícita na transcrição ou no código. Toda lacuna deve ser registrada como
questão em aberto na RFC ou risco, nunca como decisão fechada.
```

### Prompt 2 — Auditoria crítica de conformidade e anti-alucinação (revisão do PR #1)

```text
Verifique se as alterações do PR #1 estão 100% de acordo com os requisitos do desafio:
- Conferir se todos os entregáveis obrigatórios existem (PRD, RFC, FDD, 5 a 8 ADRs no formato
  ADR-NNN-titulo-em-kebab-case.md, TRACKER e README atualizado).
- Validar que nenhum arquivo de código (src/, prisma/, tests/, configs) foi alterado.
- Auditar cada requisito, decisão e endpoint nos documentos contra TRANSCRICAO.md e contra o
  código real: sinalizar qualquer regra inventada ou que contradiga a transcrição.
- Checar se a RFC não duplica o detalhamento do FDD, se todos os links/linhas são válidos e se
  o TRACKER atinge >= 80% de cobertura, >= 70% de linhas TRANSCRICAO válidas e >= 5 linhas CODIGO.
```

### Prompt 3 — Construção do Tracker com rastreabilidade direta

```text
Reconstrua docs/TRACKER.md como uma tabela markdown única com as colunas:
| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |

Regras:
- Cada linha deve apontar para um único documento principal (docs/PRD.md, docs/RFC.md,
  docs/FDD.md ou docs/adrs/ADR-NNN-*.md).
- Fonte deve ser estritamente TRANSCRICAO ou CODIGO.
- Para TRANSCRICAO, use apenas falas que contenham literalmente a regra descrita, no formato
  [hh:mm] Nome com link para a linha exata em TRANSCRICAO.md. Não use o artifício "Contexto · ..."
  para justificar regras que não foram ditas na reunião; se não houver fala correspondente,
  remova a regra do documento de origem ou mova-a para Questões em aberto na RFC.
```

## Iterações e ajustes

O pacote passou por **4 ciclos principais de geração, revisão crítica e correção**:

1. **Ciclo 1 — Geração inicial com Codex (GPT Astra) e plugins (PR #1):** gerou uma base tecnicamente rica, com integração fiel aos arquivos reais do OMS, versões exatas de `package.json`/`docker-compose.yml` e exemplos de assinatura HMAC-SHA256 válidos byte a byte.
2. **Ciclo 2 — Remoção de decisões inventadas ("Revisão da RFC" Q1–Q6):** na auditoria do PR #1 com o Antigravity, identificou-se que a IA havia incorporado 6 blocos de "questões resolvidas em 23–24/12/2026" ausentes em `TRANSCRICAO.md` e no código — incluindo um requisito e endpoint inexistentes (`RF17` e `POST /api/v1/admin/webhooks/events/:event_id/retry` após 3 h), rotação emergencial (`{"mode":"emergency"}`), regra de um único tenant por conta com atribuição exclusiva por Segurança e transferência automática de pendências à DLQ no `DELETE`. Além disso, 61 das 188 linhas do `TRACKER.md` (32,4%) dependiam do prefixo `Contexto · ...` para associar essas regras a falas genéricas da transcrição. **Correção:** todas as decisões e endpoints inventados foram removidos de ADRs, RFC, FDD, PRD e `prd_map_progress.json`, e as lacunas reais observadas no código/transcrição (isolamento por tenant, `/auth/register` aceitando `ADMIN`, ambiguidade de "5 tentativas" vs. 5 intervalos, classificação `3xx`/`4xx`, eventos em voo) foram reclassificadas como **Questões em aberto** em `docs/RFC.md` e **Riscos**.
3. **Ciclo 3 — Padronização dos ADRs e fronteira entre PRD, RFC e FDD:** a auditoria também apontou que os ADRs haviam sido nomeados como `0001-...md` a `0008-...md` (influenciados pelo exemplo do `docs/adrs/README.md` original) em vez do padrão obrigatório `ADR-NNN-titulo-em-kebab-case.md`, usavam títulos MADR em inglês com corpo em português, a RFC duplicava detalhes de payloads/rotas do FDD e o PRD pulava da `Parte 1` direto para a `Parte 3` na seção de dependências. **Correção:** todos os 8 ADRs foram renomeados para `ADR-001-...md` a `ADR-008-...md` e padronizados em português com seções explícitas `Positivas` e `Negativas e trade-offs`; o `docs/RFC.md` foi condensado para altura arquitetural (~120 linhas); e o `docs/PRD.md` teve sua numeração corrigida e redundâncias com o FDD eliminadas.
4. **Ciclo 4 — Reconstrução do Tracker, documentação no README e validação automatizada (PR #2):** o `docs/TRACKER.md` foi consolidado em uma tabela única com 100% das linhas diretamente rastreáveis (zero entradas `Contexto · ...`), este `README.md` substituiu o enunciado original do desafio e um script de validação confirmou 0 links quebrados, 100% de correspondência de timestamps/falantes/arquivos reais e verificação criptográfica do HMAC antes da abertura do PR #2.

## Como navegar a entrega

### Estrutura dos documentos entregues

```text
.
├── README.md                                                  # Este documento (processo de produção)
├── TRANSCRICAO.md                                             # Gravação literal da reunião (inalterada)
└── docs/
    ├── PRD.md                                                 # Visão de produto, escopo, RFs/RNFs, riscos e aceite
    ├── RFC.md                                                 # Proposta arquitetural, alternativas e questões em aberto
    ├── FDD.md                                                 # Especificação técnica, integração com código, contratos e erros
    ├── TRACKER.md                                             # Rastreabilidade direta de cada item à transcrição ou código
    ├── prd_map_progress.json                                  # Mapa de progresso das features (artefato auxiliar do fluxo SDD)
    └── adrs/
        ├── README.md                                          # Índice dos ADRs
        ├── ADR-001-outbox-transacional-no-mysql.md
        ├── ADR-002-worker-separado-com-polling.md
        ├── ADR-003-retry-com-backoff-e-dlq.md
        ├── ADR-004-hmac-sha256-por-endpoint.md
        ├── ADR-005-entrega-at-least-once.md
        ├── ADR-006-modulo-de-webhooks.md
        ├── ADR-007-autorizacao-e-replay-administrativo.md
        └── ADR-008-snapshot-do-evento.md
```

### Ordem sugerida de leitura

1. **[docs/PRD.md](docs/PRD.md)** — para entender o problema de negócio, público-alvo, métricas de sucesso, o que entra e o que ficou fora de escopo.
2. **[docs/RFC.md](docs/RFC.md)** — para ver a arquitetura proposta de ponta a ponta, as alternativas descartadas e as questões ainda em aberto para revisão da equipe.
3. **[docs/adrs/README.md](docs/adrs/README.md)** (`ADR-001` a `ADR-008`) — para consultar o contexto, opções e trade-offs de cada decisão fechada na reunião.
4. **[docs/FDD.md](docs/FDD.md)** — para o detalhamento acionável de implementação: integração arquivo a arquivo com o OMS, fluxos, contratos HTTP, matriz `WEBHOOK_*`, resiliência, observabilidade e critérios de aceite técnicos.
5. **[docs/TRACKER.md](docs/TRACKER.md)** — para auditar a origem exata de cada requisito, decisão, restrição e integração na [transcrição](TRANSCRICAO.md) ou no código-fonte.

*Repositório base do desafio:* [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).
