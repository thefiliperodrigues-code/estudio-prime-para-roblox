# roblox-luau (adaptada)

Origem: `gamedev-skills/awesome-gamedev-agent-skills` —
`skills/other-engines/roblox-luau/SKILL.md` (Apache-2.0, verificado
2026-11-30) + `EL4CTEO/roblox-skills` — `roblox-tooling` (MIT, só regras).
Adaptação própria para o Muse Game Studio. Verificado no clone a 2026-12-10.

## Onde corre o quê (a referência mais precisa — ler antes de codificar)

- ServerScriptService = servidor; ServerStorage = não corre;
  ReplicatedStorage = `Script` com `RunContext = Client` corre nos clientes;
  StarterPlayerScripts / StarterCharacterScripts / StarterGui = LocalScripts.
- **Armadilhas:** `LocalScript` em Workspace fora do personagem ou em
  ServerScriptService **nunca corre**; `Script` com `RunContext = Client`
  em container `Starter*` corre **duas vezes**.
- Módulo corre uma vez por contexto — estado de módulo nunca é partilhado
  entre servidor e cliente. Partilhar código via ModuleScripts.
- Definir propriedades e só depois `Parent` (replica uma vez). Cada ligação
  tem dono (desligar com o objeto/ecrã que a criou, `:Once` para one-shot).

## Padrões

- Setup por jogador cobrindo early joiners (`PlayerAdded` + loop sobre
  `GetPlayers()`); debounce por Humanoid (não um boolean global);
  remote básico com preço consultado no servidor; `table.freeze` em config
  partilhada.
- Eventos Deferred mudam a ordem (handlers correm no próximo ponto de
  retoma — ler estado dentro do handler e verificar `instance.Parent`);
  `nil` no cliente logo após join (usar `WaitForChild` com timeout);
  `wait/spawn/delay` legacy → `task.*`; `BindableEvent` não é fronteira
  de segurança.

## Checks estáticos (na VM, versões fixadas num `rokit.toml`)

`selene .`, `rojo sourcemap`, `luau-lsp analyze`; `--!strict`;
`task.*` em vez de `wait/spawn`. Ferramentas a correr: Rojo 7.7.1,
StyLua 2.5.2, selene 0.31.0, luau-lsp 1.70.1 (na VM da Muse, não no
telefone do o diretor).
