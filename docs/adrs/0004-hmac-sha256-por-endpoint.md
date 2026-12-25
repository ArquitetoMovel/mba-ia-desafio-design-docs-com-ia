# ADR-004: HMAC-SHA256 e rotação de segredo por endpoint

**Status:** Accepted

**Date:** 2026-12-21

**Related ADRs:**

- [ADR-005: Entrega at-least-once com X-Event-Id](./0005-entrega-at-least-once.md)
- [ADR-007: Autorização da API e replay administrativo](./0007-autorizacao-e-replay-administrativo.md)
- [ADR-008: Snapshot do evento na inserção na outbox](./0008-snapshot-do-evento.md)

## Context and Problem Statement

O OMS enviará dados de pedidos a sistemas que os próprios clientes
administram. O receptor precisa conferir a origem da notificação
e detectar alterações no corpo antes de usar o novo status.

Um cliente pode cadastrar vários endpoints. Compartilhar um único
segredo em todos os cadastros ampliaria o impacto de uma exposição.
Diego lembrou que um cliente já registrou uma credencial em logs
da própria aplicação.

A troca do segredo também afeta a disponibilidade da integração.
A equipe que recebe os eventos pode precisar de tempo para atualizar
seus sistemas enquanto o worker continua fazendo entregas.

## Decision Drivers

- Permitir que o cliente verifique a autenticidade e a integridade
  do corpo com bibliotecas disponíveis em sua plataforma.
- Limitar a exposição de uma credencial ao endpoint correspondente.
- Permitir a troca de segredos pela API com um prazo de migração.
- Preservar a confidencialidade dos dados em trânsito com HTTPS.

## Considered Options

1. HMAC-SHA256 com segredo por endpoint e rotação gradual
2. HMAC-SHA256 com um segredo global
3. Segredo por endpoint com troca imediata

## Decision Outcome

Escolhemos **HMAC-SHA256 com segredo por endpoint e rotação gradual** porque cada integração
precisa verificar as mensagens que recebe e poder trocar sua credencial
sem coordenar a mudança com os demais clientes.
Sofia confirmou o algoritmo, o escopo da chave e a janela às 09:22.

O OMS gerará um segredo exclusivo para cada endpoint e o devolverá
na criação. O worker calculará o HMAC-SHA256 sobre o corpo da requisição
e enviará o resultado em `X-Signature`. A verificação pelo cliente
depende de usar os mesmos bytes que o worker assinou.

O identificador `X-Webhook-Id` indica qual cadastro recebeu a entrega.
A API validará a URL com Zod e recusará destinos sem HTTPS.
O JWT que autentica o usuário da API atende a uma finalidade diferente
da credencial compartilhada com o receptor.

| Momento da rotação planejada via API | Validade combinada na reunião |
| --- | --- |
| Antes da troca | O segredo atual corresponde ao endpoint. |
| Durante as 24 horas seguintes | O segredo anterior e o novo são válidos em paralelo. |
| Encerrada a janela | O segredo anterior perde a validade. |

### Complemento da revisão da RFC em 24/12/2026

A [questão 5 da RFC](../RFC.md#rotação-planejada-e-emergencial) distingue
a troca planejada da resposta a vazamento. Ambas usam a mesma operação
de [rotação](../FDD.md#rotacionar-o-segredo) e exigem a auditoria do
[ADR-007](./0007-autorizacao-e-replay-administrativo.md).

- **Planejada.** Durante 24 h, calcular um HMAC-SHA256 por segredo sobre
  os mesmos bytes e enviar `X-Signature: v1=<nova>,v1=<anterior>`.
  Ao completar 24 h, remover a assinatura anterior. O receptor interpreta
  a lista desde a primeira integração e aceita qualquer assinatura que
  corresponda a uma chave válida. Assim, quem migra antes do prazo
  continua usando o mesmo cabeçalho após a transição.
- **Emergencial.** Ao receber `{"mode":"emergency"}` de um `ADMIN` do tenant,
  gerar um segredo exclusivo e revogar imediatamente todos os anteriores
  daquele endpoint, inclusive durante a janela planejada. Usar apenas
  `X-Signature: v1=<nova>` a partir da troca. O receptor deve rejeitar as
  chaves anteriores imediatamente, mesmo que ainda precise instalar a nova.

Em cada envio, inclusive retry e replay, calcular as assinaturas com as
chaves vigentes. Preservar o UUID e os bytes do evento. O prefixo `v1=`
identifica o formato da assinatura e fica fora do cálculo do HMAC.

## Pros and Cons of the Options

### HMAC-SHA256 com segredo por endpoint e rotação gradual

- **Vantagem.** O cliente consegue verificar o corpo recebido usando
  o segredo do respectivo cadastro.
- **Vantagem.** A troca de credencial de um endpoint preserva
  as integrações que usam outros segredos.
- **Custo.** O OMS precisa lidar com dois segredos válidos por cadastro
  durante a janela e controlar quando ela termina.

### HMAC-SHA256 com um segredo global

- **Vantagem.** O emissor teria uma única credencial para administrar.
- **Risco.** Cada receptor conheceria o segredo usado para autenticar
  as mensagens de todos os outros clientes.
- **Custo.** Uma única exposição exigiria coordenar a troca
  em todos os endpoints integrados.

### Segredo por endpoint com troca imediata

- **Vantagem.** A credencial anterior deixaria de valer logo após
  a solicitação, reduzindo a exposição em caso de vazamento.
- **Custo.** Os receptores que ainda usassem a chave antiga rejeitariam
  entregas legítimas até concluir a atualização.
- **Limitação.** Essa alternativa de comparação eliminaria o prazo
  de migração acordado com Segurança.

## Consequences

Alterar a serialização do JSON antes da verificação pode produzir bytes
diferentes e invalidar a assinatura. O contrato de integração precisará
explicar como conferir o corpo recebido e interpretar `X-Signature`.
A autenticação cobre o corpo. O horário de envio em `X-Timestamp`
fica fora dessa cobertura e sozinho não comprova a atualidade do evento.

O Pino já oculta senhas e tokens em caminhos específicos.
A configuração atual não lista o campo `secret`. Registrar objetos
inteiros de configuração poderia repetir o incidente relatado na reunião.
A revisão de Segurança prevista antes da implantação inclui a geração
dos segredos e a assinatura dos envios.

O OMS pode parar de assinar com a chave exposta, mas o receptor continua
vulnerável a mensagens forjadas enquanto a aceitar. A revogação deve ocorrer
nos dois lados. Uma interrupção até a instalação do novo segredo afeta
apenas o endpoint envolvido. As falhas seguem a [política de recuperação](./0003-retry-com-backoff-e-dlq.md)
sem ampliar a validade da credencial comprometida.

## References

- [`TRANSCRICAO.md:118-138`](../../TRANSCRICAO.md#L118-L138) — Sofia e Diego, assinatura, rotação e TLS, 09:19–09:23.\
  [`TRANSCRICAO.md:184-190`](../../TRANSCRICAO.md#L184-L190) — Marcos e Larissa, criação, 09:31–09:32.\
  [`TRANSCRICAO.md:260-266`](../../TRANSCRICAO.md#L260-L266) — Diego e Sofia, cabeçalhos, 09:44–09:45.\
  [`TRANSCRICAO.md:272-276`](../../TRANSCRICAO.md#L272-L276) — Sofia, revisão de segurança, 09:46.
- [`src/shared/logger/index.ts:4-19`](../../src/shared/logger/index.ts#L4-L19) — Campos ocultados no Pino.
