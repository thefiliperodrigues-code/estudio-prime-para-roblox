# verification-before-completion (adaptada)

Origem: `obra/superpowers` — skill `verification-before-completion`
(MIT, https://github.com/obra/superpowers). Adaptação própria para o
Muse Game Studio (Roblox/Luau, telefone apenas). Não é cópia do texto
original — são as regras, reescritas para o nosso fluxo.

## Lei de ferro

**NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE.**
Nunca dizer "feito" sem prova fresca.

Antes de afirmar que algo está feito, o agente tem de:
1. Identificar o comando que prova a afirmação (ex.: `grep`, teste de
   ligações, Luau Execution, medição do mapa).
2. Correr o comando completo e fresco — nunca de memória, nunca de uma
   corrida antiga.
3. Ler a saída completa, o exit code e o nº de falhas.
4. Verificar se a saída confirma mesmo a afirmação.
5. Só então afirmar, com a evidência colada no relatório.

Tabela de provas exigidas (obra, literal): "tests pass" exige output do
comando com 0 falhas; "linter clean" exige 0 erros; "build succeeds"
exige exit 0 (linter a passar não prova compilação); "bug fixed" exige
testar o sintoma original; "regression test works" exige ciclo red-green
verificado (escrever → correr e passar → reverter o fix → correr e TEM
de falhar → restaurar → correr e passar); "agent completed" exige ver o
diff (não confiar no relatório do agente); "requirements met" exige
checklist linha a linha.

## Frases proibidas sem evidência

"deve funcionar", "parece correto", "provavelmente está feito",
"testado" (quando só foi verificado headless), "tirado" (quando só foi
clareado/movido). Cada uma destas sem a saída do comando é uma mentira
no relatório — e é assim que o jogo fica pior entre versões.

## Regra do original Donchitos

*"A parse check is not a run"* — um check de sintaxe não é uma execução.
Uma história que muda algo visível para o jogador só fecha depois de o
jogo ser lançado, observado e com evidência guardada.

## Aplicação ao Tag

- Pedido "tirar as coisas pretas" → prova: varrimento por cores escuras
  no lobby com saída colada, contagem = 0. Sem essa saída, não se diz "feito".
- Pedido "o botão SAIR vai para o lobby" → prova: teste de ligações +
  playtest do o diretor. O teste headless sozinho NÃO prova.
- Cada pedido tem um contrato escrito ANTES de codificar, com critérios
  observáveis ("nenhuma parede escura no lobby") e um runner que imprime
  `{"verdict": "DONE" | "NOT_DONE"}`.
