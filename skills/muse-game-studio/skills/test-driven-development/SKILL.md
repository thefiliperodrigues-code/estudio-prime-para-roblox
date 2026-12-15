# test-driven-development (adaptada)

Origem: `obra/superpowers` — `test-driven-development` (MIT,
https://github.com/obra/superpowers). Adaptação própria para o Muse Game
Studio (Roblox/Luau, telefone apenas). Verificado no clone a 2026-12-10.

## Lei de ferro

**NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST.** Escrever código
antes do teste? Apagar e recomeçar. Sem exceções (só protótipos
descartáveis, com permissão do o diretor).

## Ciclo Red-Green-Refactor (adaptado ao nosso fluxo)

1. **RED** — escrever o teste mínimo (um comportamento, nome claro).
   Para lógica pura: `.spec.luau` com TestEZ, corrido via Open Cloud Luau
   Execution. Para comportamento ao vivo (movimento, GUI, botões): o
   "teste" é a checklist de playtest do o diretor com foto/vídeo — nunca
   publicar sem o o diretor testar o sintoma original.
2. **VERIFY RED (obrigatório)** — confirmar que o teste falha, que a
   mensagem de falha é a esperada, e que falha porque a funcionalidade
   falta (não por typo).
3. **GREEN** — código mínimo para passar, sem funcionalidades extra.
4. **VERIFY GREEN (obrigatório)** — o teste passa E os outros testes
   continuam a passar (toda a suite, não só o ficheiro).
5. **REFACTOR** — só depois de verde, sem adicionar comportamento.

## Bug fix

Primeiro escrever o teste que reproduz o bug; o teste prova o fix e
previne a regressão. Nunca corrigir bugs sem teste. Prova de regressão:
escrever o teste → correr (passa) → reverter o fix → correr (TEM de
falhar) → restaurar → correr (passa).

## Red flags — apagar e recomeçar

Código antes do teste; teste depois da implementação; teste que passa
logo; "já testei manualmente"; "testes depois dão no mesmo".

## O que NÃO copiar da obra

Hooks Node.js, `package.json`, skills de git-worktrees — exigem
computador, git e Claude Code; não se aplicam ao fluxo telefone + Open Cloud.
