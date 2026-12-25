# ADR-004: Autenticação HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h

## Status

Aceito — 2026-12-21

**ADRs relacionados:**
- [ADR-005: Garantia de entrega at-least-once com `X-Event-Id`](./ADR-005-entrega-at-least-once.md)
- [ADR-007: Autenticação JWT no CRUD e autorização `ADMIN` com auditoria no replay de DLQ](./ADR-007-autorizacao-e-replay-administrativo.md)
- [ADR-008: Snapshot do payload renderizado na inserção na outbox](./ADR-008-snapshot-do-evento.md)

## Contexto

O OMS enviará eventos contendo dados de pedidos para endpoints hospedados fora da nossa infraestrutura. Os clientes receptores precisam verificar com segurança que cada requisição realmente partiu da plataforma e que o payload não foi adulterado em trânsito.

Além disso, já houve histórico de cliente expondo secret em logs da própria aplicação. Se a credencial fosse compartilhada entre clientes ou não pudesse ser rotacionada sem janela de transição, um incidente de vazamento comprometeria toda a base ou derrubaria integrações durante a troca.

## Decisão

Autenticar todas as entregas de webhook usando **HMAC-SHA256 sobre o corpo da requisição**, com **secret exclusiva por endpoint** e **suporte a rotação pela API com grace period de 24 horas**.

- Cada endpoint cadastrado recebe uma secret única gerada pelo OMS e devolvida na resposta da criação (`POST`).
- O worker assina o corpo JSON do request com HMAC-SHA256 e envia a assinatura no header `X-Signature`.
- O envio inclui `X-Webhook-Id` para que clientes com múltiplos endpoints identifiquem qual cadastro (e qual secret) corresponde à notificação, além de `X-Timestamp` para permitir detecção opcional de replay attack pelo cliente.
- Um endpoint na API permite ao cliente solicitar uma nova secret; durante **24 horas**, a secret antiga e a nova permanecem válidas em paralelo para migração sem downtime, expirando a antiga ao fim desse prazo.
- Como requisito de validação complementar, URLs cadastradas devem usar **HTTPS obrigatório** (validado via schema Zod).

## Alternativas Consideradas

### 1. Secret global compartilhada pela plataforma
- **Prós:** Simplicidade operacional com uma única chave para assinar todas as notificações.
- **Contras e motivo do descarte:** Se a chave vazar em um único cliente (cenário já ocorrido em produção segundo Diego), todos os demais clientes ficam expostos e precisariam rotacionar simultaneamente. Descartada explicitamente por Sofia.

### 2. Secret por endpoint com substituição imediata (sem grace period)
- **Prós:** Elimina a credencial anterior instantaneamente e evita gerenciar duas chaves ativas ao mesmo tempo.
- **Contras e motivo do descarte:** Causaria rejeição imediata de entregas legítimas até que o receptor concluísse a atualização da nova chave, eliminando a janela de migração exigida por Segurança.

## Consequências

### Positivas
- Permite validação de autenticidade e integridade usando HMAC-SHA256, padrão amplamente suportado nas linguagens e bibliotecas dos clientes.
- Isola o raio de impacto de um eventual vazamento a um único endpoint cadastrado.
- Viabiliza rotação periódica de credenciais sem interromper integrações em produção graças à janela de 24 horas.

### Negativas e trade-offs
- **Gestão de duas secrets durante 24 horas:** O modelo de dados e o fluxo de assinatura precisam suportar a convivência temporária da secret antiga e da nova, além da expiração automática após 24 horas.
- **Cuidado com redaction em logs:** A configuração atual do Pino em [`src/shared/logger/index.ts`](../../src/shared/logger/index.ts#L4-L19) oculta `authorization`, `cookie`, `password`, `passwordHash`, `token` e `accessToken`, mas **ainda não inclui `secret`**, exigindo atenção na implementação para evitar exposição acidental.
- **Revisão obrigatória de Segurança e pontos abertos:** Sofia solicitou ao menos **2 dias úteis** antes do deploy para revisar geração de secret e cálculo do HMAC. Questões de detalhe como formato do header `X-Signature` durante o grace period e eventual necessidade de revogação emergencial em caso de vazamento constam em [RFC.md](../RFC.md#questões-em-aberto).

## Referências

- [TRANSCRICAO.md (09:19–09:23)](../../TRANSCRICAO.md#L118-L138) — HMAC-SHA256, `X-Signature`, secret por endpoint, rotação com grace period de 24h e HTTPS obrigatório.
- [TRANSCRICAO.md (09:31)](../../TRANSCRICAO.md#L184) — Geração e devolução da secret na criação do webhook.
- [TRANSCRICAO.md (09:44–09:45)](../../TRANSCRICAO.md#L262-L266) — Headers `X-Signature`, `X-Timestamp` e `X-Webhook-Id`.
- [TRANSCRICAO.md (09:46–09:49)](../../TRANSCRICAO.md#L274-L288) — Reserva de 2 dias úteis para revisão de segurança de Sofia.
- [`src/shared/logger/index.ts`](../../src/shared/logger/index.ts#L4-L19) — Lista atual `redactPaths` do logger Pino.
