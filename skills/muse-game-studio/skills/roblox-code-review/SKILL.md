# roblox-code-review (adaptada)

Origem: `EL4CTEO/roblox-skills` — `roblox-code-review` (MIT,
https://github.com/EL4CTEO/roblox-skills). Adaptação própria para o
Muse Game Studio. Verificado no clone a 2026-12-10.

## Rever por severidade — cada finding com ficheiro:linha, severidade, o que parte, o fix

**Critical:** recompensas/dano/moeda com autoridade do cliente; argumentos
de remote sem validação (NaN, spoofing de instâncias); compras fora de
`ProcessReceipt` ou não-idempotentes; dados com `SetAsync` sem session
locking; segredos em código replicado; texto de jogador sem filtro.
**High:** perda de dados (sem `BindToClose`, guardar defaults após load
falhado, sem retry); fugas de memória; `InvokeClient`; remotes por frame;
yields infinitos. **Medium:** APIs deprecated; `wait/spawn/delay`; polling;
tweens no servidor; falta de `pcall`; falta de late-joiner. **Low:**
estilo, tipos, magic numbers.

## Checklists (pré-publicação de cada versão)

- Segurança: validar `typeof`, `math.isfinite`, `IsA` + `IsDescendantOf`
  em tudo o que vem do cliente.
- Dados: ProfileStore, `UpdateAsync`, `BindToClose`.
- Monetização: um só `ProcessReceipt`, idempotente por `PurchaseId`.
- Lifecycle: jogadores já no jogo, rebuild por personagem, limpeza em
  `PlayerRemoving`.
- APIs modernas: `task.*`, `*Async`, `Raycast`, `PivotTo`,
  `TextChatService`. `Humanoid:LoadAnimation` está deprecated — usar
  `Animator:LoadAnimation`. `LoadCharacter` sem Async está deprecated —
  usar `LoadCharacterAsync`.
