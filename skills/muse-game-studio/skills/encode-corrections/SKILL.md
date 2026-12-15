# encode-corrections (adaptada)

Origem: `fcsouza/agent-skills` — `encode-corrections` (MIT,
https://github.com/fcsouza/agent-skills). Adaptação própria para o
Muse Game Studio.

## Regra

Cada correção do o diretor vira um **check permanente**. A correção deixa de
depender de alguém se lembrar dela. Ordem: primeiro arquitetura, depois
tipos, depois um lint cujo erro nomeia a correção, depois um teste, depois
um hook, e só por fim prosa.

**Provar a verificação:** reintroduzir o erro real passado numa mudança
descartável, ver a nova verificação falhar, depois descartar. Uma
verificação que nunca se viu falhar é um palpite. **A mensagem de erro
nomeia o fix** (o que usar em vez, onde vive). **Corrigir a causa, não o
ponto** — corrigir a instância na raiz e procurar todas as outras
instâncias da mesma classe. No nosso fluxo (sem TypeScript/Biome): o
nível "teste de comportamento" faz-se via Open Cloud Luau Execution
(ex.: teste que falha se o spawn não for no lobby); o "ratchet" faz-se
como check pré-publicação (falha quando o padrão proibido reaparece,
ex.: `grep` por `Sit` no deslize).

## Correções permanentes do o diretor (checks ativos)

1. "Tirar" ≠ "clarear". Tirar é deixar de existir.
2. Nunca dizer "feito" sem prova fresca (Lei de Ferro).
3. Nunca dizer "testado" quando só foi verificado headless.
4. Sem som aprovado na lista fechada, sem som.
5. O corpo do o diretor não se toca sem ele dizer.
6. Nunca apagar scripts de modelos às cegas — ler primeiro.
7. Só modelos, nada construído a fingir.
8. Nunca gastar Robux/dólares sem aprovação explícita.
9. Nunca copiar código/assets/animações/sons de jogos alheios.

O `mantenedor-da-skill` mantém esta lista atualizada depois de cada versão.
