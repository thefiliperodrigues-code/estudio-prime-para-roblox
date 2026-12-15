# roblox-testing (adaptada)

Origem: `EL4CTEO/roblox-skills` — `roblox-testing` (MIT) +
`nonlooped/roblox-suite` — `roblox-testing` (MIT) +
`thegamerbay/simple-roblox-game` (MIT, pipeline TestEZ + Open Cloud) +
`Roblox/testez` (Apache-2.0, arquivado — continua o padrão) +
`PROROBLOX43/roblox-devkit-ai` — `release_validate` (MIT).
Adaptação própria para o Muse Game Studio.

## O que se testa, e onde

- **Lógica pura** (pontos/vitórias, temporizadores, votação, cooldowns,
  economia): TestEZ como `ModuleScript`s em `ReplicatedStorage/Tests`,
  corridos via **Open Cloud Luau Execution** — sem computador, sem Studio.
- **Ligações**: `testar_ligacoes_vXX.py` a **100%** antes de publicar.
- **Sintaxe/tipos**: `luau-ast` exit 0 + `luau-analyze` + Selene +
  StyLua `--check` na VM (versões fixadas num `rokit.toml`).
- **Regressão**: checklist de 10 itens da funcionalidade tocada, após
  cada mudança.
- **Ao vivo**: só o o diretor a jogar prova botões na PlayStation, som,
  deslize, mortal, voto e bots. **Nunca dizer "testado" quando só foi
  verificado headless.**

## Gate de publicação (release_validate)

Antes de publicar, o verificador corre a Definition of Done (10 itens na
SKILL.md principal) e devolve APPROVED / APPROVED_WITH_CONCERNS /
NEEDS_REVISION / BLOCKED. Sem APPROVED, nada se publica.

## Limites honestos

TestEZ está arquivado; a aposta é TestEZ + Open Cloud Luau Execution.
Nenhuma ferramenta permite à Muse jogar como jogador.

## Decisão TestEZ vs Jest Lua (2026-12-10, verificada nos clones)

Divergência real: a EL4CTEO recomenda **Jest Lua** (TestEZ é "legacy");
a nonlooped usa **TestEZ** (standard, `TestEZ.TestBootstrap:run`).
**Decisão do Game Studio: ficar com TestEZ** — já está no fluxo (teste de
ligações, 181 PASS na v19), corre via Open Cloud Luau Execution, e mudar
de framework a meio do jogo seria trocar o que funciona. Reavaliar só se
o TestEZ deixar de funcionar.

## TDD (obra/superpowers, MIT)

Ver a skill `test-driven-development`: NO PRODUCTION CODE WITHOUT A
FAILING TEST FIRST. Lógica pura em ModuleScripts testáveis; ciclo
Red-Green-Refactor; bug fix começa pelo teste que reproduz o bug.
