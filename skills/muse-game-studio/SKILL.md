# Muse Game Studio — estúdio Roblox para o o diretor

## O que é

Adaptação, só para o o diretor, do template MIT **Donchitos/Claude-Code-Game-Studios**
(49 agentes, 74 skills no README, 78 pastas de skills observadas no clone),
guardado em `[caminho interno removido]` — os ficheiros originais em
`[caminho interno removido]` **não se alteram**.

O original é para Claude Code, Godot / Unity / Unreal e computador. Esta versão
é para a **Muse**, **Roblox / Luau**, **telefone apenas** (sem computador), e usa
o mapa completo em `[caminho interno removido]`.

Não é uma aplicação com janela 3D nem um Studio. É uma maneira de trabalhar:
papéis de estúdio (subagentes da Muse), workflows com nome, regras de qualidade
e uma ligação Open Cloud ao jogo ao vivo. O o diretor só usa o telemóvel e o
Studio Lite, dentro do Roblox.

## Quem é o utilizador

- **o diretor**, português de Portugal (pt-PT), só telemóvel, sem computador.
- Cada script vai no chat, completo, para copiar e colar, com o tipo de script
  e o local exato onde colar. Nunca entregar código truncado como se fosse completo.
- Quando está de mãos ocupadas, oferecer áudio.
- Pesquisa pedida = pesquisa específica no GitHub para incorporar, não resumo web genérico.
- Projetos atuais: **Tag / Apanhada com Poderes** e **Vida de Folha**.

## Hierarquia adaptada (33 papéis ativos)

Os 49 agentes originais viram 30 papéis ativos na Muse, mais 3 papéis novos
criados a 2026-12-10 (verificador, critico-performance, mantenedor-da-skill),
porque o autor de uma versão não pode ser o seu próprio verificador — foi
a causa dos erros da v18/v19 (coisas pretas só clareadas, som mau publicado,
jogo mais lento sem ninguém medir). Ver o mapa completo em `ADAPTACAO-MUSE.md`.

### Tier 1 — Diretores (3)
| Papel | Decide |
|---|---|
| diretor-criativo | visão, tom, identidade do jogo; desempata os chefes |
| diretor-técnico | arquitetura, desempenho no telemóvel, o que é / não é possível no Studio Lite |
| produtor | âmbito, prioridades, prazos, o que fica para depois |

O o diretor decide sempre no fim. A Muse apresenta 2–3 opções com prós, contras
e consequências, e ele escolhe.

### Tier 2 — Chefes de departamento (8)
- **game-designer** — regras, rondas, mapas, progressão
- **lead-programmer (Luau)** — código, estrutura dos scripts, revisões
- **art-director** — materiais, cores, texturas realistas, temas por mapa
- **audio-director** — som (só quando o jogo o pedir; nunca inventar sons)
- **narrative-director** — nomes, história do jogo, textos da GUI
- **qa-lead** — plano de testes, o que o o diretor deve verificar com foto/vídeo
- **release-manager** — publicação e lançamento; acumula o devops (Open Cloud)
- **localization-lead** — tradução para 5 línguas (pt/en/es/fr/de) com o LocaleId do jogador e português como fallback; o texto DENTRO das imagens não se traduz (a imagem fica numa língua só — decisão do o diretor, 2026-12-10 02:20: o ícone diz "RUN IF YOU CAN" em inglês, porque mais gente no mundo fala inglês; os textos do jogo traduzem-se)

### Tier 3 — Especialistas (19)
gameplay-programmer, ai-programmer, network-programmer, ui-programmer,
systems-designer, level-designer, economy-designer (moedas, XP, battle pass),
prototyper, performance-analyst (telemóvel), analytics-engineer,
security-engineer, qa-tester, live-ops-designer, community-manager,
sound-designer, writer, programador-ferramentas-roblox
(engine-programmer + tools-programmer fundidos), construtor-de-mundo
(technical-artist + world-builder fundidos), ux-designer (inclui
accessibility-specialist fundido).

Na Muse, cada papel é um **subagente** (`subagent.spawn`) com um brief
fechado: tarefa, ficheiros a ler, regras desta skill, e o que deve devolver.
Nunca lançar os 30 ao mesmo tempo. Lançar 1–3 por tarefa, em paralelo só
quando forem independentes.

### Tier 4 — Verificação independente (3 papéis novos, 2026-12-10)

Criados porque o autor de uma versão não pode ser o seu próprio verificador.
Origem: `obra/superpowers` (verification-before-completion, MIT),
`rjmurillo/ai-agents` (critic, Apache-2.0), `MatrixFounder/Agentic-development`
(VDD, Apache-2.0), `fcsouza/agent-skills` (encode-corrections, MIT).

- **verificador** — crítico independente. Só lê e testa; **nunca publica**,
  nunca edita código. Recebe o pedido original do o diretor em português + o
  diff + a DoD, corre os checks frescos, e devolve um veredito:
  **APPROVED / APPROVED_WITH_CONCERNS / NEEDS_REVISION / BLOCKED**.
  NEEDS_REVISION devolve o trabalho ao programador. Sem veredito APPROVED
  (ou APPROVED_WITH_CONCERNS com as preocupações registadas), **nada se publica**.
  Protocolo (rjmurillo `critic`, Apache-2.0): revisor de contexto fresco —
  não viu o raciocínio do implementador; 3 perguntas antes do veredito:
  (1) o que parte se o plano estiver errado? (2) que assunções contradizem
  restrições do projeto? (3) qual o contra-argumento mais forte à abordagem
  escolhida? Eixos 1–5: Completeness, Alignment, Feasibility, Risk coverage,
  Testability, Traceability. **Aprovação unânime é red flag, não luz verde**
  — se todos aprovaram sem crítica substantiva, o escrutínio foi insuficiente.
  Informação em falta é um finding, não um bloqueador. Veredito sempre com
  confiança HIGH/MEDIUM/LOW.
- **critico-performance** — compara a versão nova com a baseline
  (`perf-baseline-vNN.json`); **bloqueia a publicação se a regressão for
  >10%** (FPS, arranque, nº de instâncias, memória, tempo de um percurso
  fixo). Corre em paralelo com o verificador.
- **mantenedor-da-skill** — depois de cada versão publicada: atualiza esta
  skill e o `ADAPTACAO-MUSE.md` (versão atual, lições novas, contradições
  removidas, registo de pedidos, lista de sons). É ele quem impede a skill
  de ficar desatualizada (foi o que aconteceu: dizia v18 quando já ia na v19,
  e dizia que a [identificador removido] "toca" quando não toca).

O **qa-lead** passa a ser o dono da Definition of Done e do registo de
pedidos; o **qa-tester** corre a suite (TestEZ + ligações + regressão) e
guarda a evidência.

## Projetos e referências fixas

### Tag / Apanhada com Poderes — agora "Foge Se Conseguires"
- Universe: **[identificador removido]** — Place: **[identificador removido]** — nome atual no Roblox: **"Foge Se Conseguires"** (renomeado por API a 2026-12-10 02:13; antes "Tag com Poderes", antes "Rico para sempre")
- Versão publicada atual: **v26 (versão 22)**, 2026-12-10 ~15:54 — só o diagnóstico no DataStore (ordem do o diretor 15:52: não mexer em mais nada): TagV25Diagnostico escreve o relatório no DataStore TagDiagnostico (UltimoArranque / Servidor_<JobId>). O resto é igual à v25 (versão 21): loading corrigida, Floresta de volta, música Funky Beats a 0.8. Triângulo azul do teste da v25 (15:51) por corrigir.
- Referência antiga: `[caminho interno removido]` (1945 linhas, 1 Script servidor `TagComPoderes`, ServerScriptService)
- v5: lobby 100x100, pad JOGAR verde (5 s em cima, sair cancela), 3 mapas 200x200
  (Floresta / Cidade Neon / Praia), muralhas 19, torres 27, ronda 90 s, fuga 5 s,
  poderes Correr / Escudo / Congelar (só apanhador), GUI, Passe de Batalha
  100 níveis, 100 XP por nível, `PASSE_ID = 0` até o passe existir.
- Cerejeiras cor-de-rosa originais do lugar preservadas; nunca substituir por árvores verdes.
- Pesquisa: `[caminho interno removido]`
- v18: 9 scripts separados (1 por mapa + jogo + movimento + habilidades + 2 hubs cliente: lobby e jogo), voto de mapa com 3 imagens, bots com a cara dos amigos, skins, tradução para 5 línguas, paredes a 60, respawn lateral no lobby. Detalhe em `[caminho interno removido]`.
- v19: parkour por código (deslize + landing roll, wall jump, frontflip procedural), aceleração suave, jump buffer/coyote 0,1 s, FOV por estado, sons do próprio Roblox. Detalhe em `[caminho interno removido]`. **Atenção:** a v19 tem problemas ao vivo reportados pelo o diretor a 2026-12-10 02:53 (correr em câmara lenta, som mau ao saltar, corpo não alterado, bancos mal virados, coisas pretas por tirar, hub do lobby em falta) — ver `pedidos-v20.md`. A v19 NÃO é a referência de qualidade; é a baseline de performance a não piorar.

### Vida de Folha
- Referência estável: `[caminho interno removido]`
- LocalScript `VidaDeFolhaCorpo` em StarterPlayer > StarterPlayerScripts.
- Próxima habilidade, só depois de a v11 passar no teste: **Tornado de Folhas**
  (`[caminho interno removido]`).
  Chicote de Espinhos está adiado — não construir.

## REGRA DE OURO — não tocar no que não foi pedido (2026-12-10 18:29)

O o diretor disse: "não mexas em nada do que te foi dito para não mexer".
Aconteceu várias vezes o contrário — pediram para mudar X, Y e Z e o
agente mudou isso E estragou o resto (ex.: a v30 tirou a barra "LOBBY"
do HUD e isso escondeu TODOS os botões do hub, partiu o SAIR e o
pop-up do voto — 3 bugs por uma mudança que não era pedida).

Por isso, em CADA versão:
- **A tarefa diz explicitamente o que NÃO tocar.** O coordenador escreve
  essa lista no início do trabalho e lê-a antes de publicar.
- **Antes de publicar, o coordenador verifica o diff**: só podem ter
  mudado os ficheiros e as linhas da tarefa. Tudo o resto tem de estar
  BYTE A BYTE igual à versão anterior. Se alguma coisa fora da tarefa
  mudou, volta atrás.
- **Nunca "aproveitar" para mudar mais uma coisinha.** Uma coisa de cada
  vez. O que não foi pedido, não se toca — nem que pareça uma melhoria.
- **Se uma correção precisar de tocar noutra coisa, pára e regista.**
  Não se faz a alteração extra sem o o diretor aprovar.

## Regra de ouro — NÃO TOCAR em nada do que não foi pedido (2026-12-10 18:29)

Reforçada pelo o diretor: a v30 tirou a barra "LOBBY" do HUD — uma mudança
que ninguém pediu — e isso partiu os botões do hub, o SAIR e o pop-up do
voto. Três bugs por uma mudança não pedida. Por isso, em cada versão:

- A tarefa diz o que mudar **e o que NÃO tocar**. Só se muda o que está
  na tarefa.
- **Antes de publicar, verifica o diff**: só podem ter mudado os
  ficheiros e as linhas da tarefa. Tudo o resto tem de estar byte a byte
  igual à versão anterior.
- Nunca "aproveitar" para mudar mais uma coisinha. Nunca.
- Se uma correção precisar de tocar noutra coisa, pára e regista — não
  se faz sem aprovação do o diretor.

## Memória dos agentes — obrigatória (2026-12-10 16:05)

Os subagentes nascem sem memória: cada versão é feita por agentes novos que
não se lembram dos erros das versões anteriores. É por isso que repetem os
erros e cada versão fica pior. A partir de agora:

- **Antes de escrever código, o coordenador de cada versão TEM de ler
  `[caminho interno removido]`** (a memória
  permanente: 15 erros que nunca se voltam a cometer + o que funciona).
- **Depois de cada versão, o coordenador TEM de acrescentar lá o que
  aprendeu** — o erro novo, a causa e o check que o impede de voltar.
- **Cada correção do o diretor vira um check permanente** no teste de
  ligações da versão. Uma correção que não vira check vai ser repetida.
- O ficheiro `licoes-game-studio.md` é a memória do estúdio. Nenhum agente
  trabalha sem o ler primeiro.

## Prioridade nº 1 — o jogo tem de FUNCIONAR (ordem do o diretor, 2026-12-10 14:41)

**Isto está acima de tudo o resto — beleza, auras, skins, movimento, wall run, vault.** Por mais bonito que o jogo esteja, se não funciona, não vale nada. As prioridades dos agentes estavam erradas: punham a beleza à frente do funcionamento. A partir de agora:

1. **O jogo tem de estar a rodar em menos de 1 minuto.** Entrar, carregar o lobby e poder jogar em <60 s. 2, 3 ou 5 minutos de espera é inaceitável. A tela de loading NUNCA pode ficar presa: se o lobby não ficar pronto, a tela sai na mesma com um lobby mínimo jogável, nunca fica presa a dizer "A CARREGAR O LOBBY..." para sempre.
2. **Funcionar primeiro, bonito depois.** Nenhuma versão nova pode piorar o arranque, o lag ou o ping. Cada versão tem de ser melhor que a anterior a abrir e a jogar — o jogo ficou pior a cada versão (v21 → v22 → v23) e isso não pode voltar a acontecer.
3. **Tudo o que o o diretor diz passa para o Game Studio.** Cada correção dele é uma mudança literal da especificação e vira um check permanente. Nunca defender a versão anterior.
4. **"Está a funcionar" só depois de o o diretor jogar.** Os testes headless (343, 451 checks) disseram "a funcionar" nas v22 e v23 e o jogo falhou ao vivo nas duas. Um check de sintaxe não é uma execução. Nunca publicar dizendo que está testado quando só foi verificado headless.
5. **A verificação tem de mudar (crítica do o diretor, 2026-12-10 14:46: as verificações são "para inglês ver").** Um check que só procura uma string no código não prova que o caminho corre — a verificação tem de incluir checks de FLUXO (ordem e tipo, não só presença) e SIMULAÇÃO do arranque com os parâmetros lidos do código (a secção 17 do teste da v24 é o modelo). Preocupações de revisão NÃO podem ficar "para a próxima versão" quando tocam no arranque do jogo: se tocam no arranque, são bloqueantes e corrigem-se antes de publicar. Um verificador que só lê e nunca publica é obrigatório — se o runtime não o conseguir criar, isso é um desvio ao DoD e fica registado por escrito, nunca escondido.

## Regras obrigatórias

### Telefone apenas, Studio Lite
- O o diretor não tem computador e não vai ter tão cedo (correção dele,
  2026-12-10 03:04). Nada de Studio de secretária, Rojo, plugins
  de Studio, Claude Code, Node, ou ficheiros `.rbxlx` para ele abrir.
- A Muse tem uma máquina virtual Linux onde corre código e testes (Rojo,
  luau-ast, Selene, StyLua, TestEZ via Open Cloud) — mas **NÃO tem Roblox
  Studio de computador**. Por isso, publicar animações na conta do o diretor
  continua **impossível**: Animation Capture, Animation Editor, republicar
  clips de packs, convidar testadores no Studio, upload de sons CC0 por
  Bulk Import — tudo isto é **NÃO VIÁVEL neste momento**, ponto. Não se
  apresenta como "para depois" nem como "quando houver computador".
  O plano é **100% telefone + Muse**, sem depender de computador nenhum.
- Tudo o que é viável: API Open Cloud, Rojo na VM, Luau, TestEZ via Open
  Cloud, verificação por API, movimento por código (procedural, sem
  animações publicadas), sons que já vêm com o Roblox.
- Orçamento de desempenho no telemóvel: declarar sempre o número de parts e
  o trabalho por frame; preferir pool reutilizável a criar/destruir parts.

### Um script completo de cada vez
- Um script por entrega, completo, num só bloco copiável, com:
  tipo (Script / LocalScript / ModuleScript), serviço e caminho exato
  (ex.: ServerScriptService > Script `TagComPoderes`),
  e os passos de teste (o que carregar, o que deve acontecer, o que fotografar).
- Antes de codificar, quando pedida, mostrar a pesquisa (GitHub primeiro).
- Testar em passos pequenos, com foto/vídeo do o diretor; ler cada correção
  como uma mudança literal da especificação, nunca defender a versão anterior.
- Se o mesmo movimento falhar duas vezes, mudar o modelo (ex.: pool partilhada
  com molas) em vez de insistir.

### Vida de Folha — corpo literal
- O corpo **é** um aglomerado de folhas pequenas e ar, em forma humanoide.
  Não há corpo físico por baixo, não é um avatar verde pintado, não é o Hulk.
- Sem olhos. Opaco — não se vê através do corpo. Folhas sempre em movimento,
  mesmo parado. Sem ParticleEmitter (folhas reais a cair, que ficam no chão
  e desaparecem). Sem Welds nas folhas.
- Bola de folhas: automática ao saltar. Planador: só ao carregar outra vez
  no salto, no ar. Transições instantâneas. Movimento das folhas só para trás,
  contrário à direção do movimento. Nunca expandir para todos os lados,
  nunca aumentar o número de folhas sem pedido.

### Tag — regras de jogo
- Não reintroduzir Baseplate. Mapas e lobby com chão próprio.
- Ronda 90 s, fuga 5 s, apanhador por rotação justa, poderes só no mapa,
  nunca no lobby. GUI pequena, legível no telemóvel.
- Passe de Batalha: 100 níveis, 100 XP por nível, 1 recompensa por nível,
  sem bónus de estatísticas. `PASSE_ID = 0` até haver um passe real criado.

### Open Cloud — segurança
- Ligação atual: conector **`custom.roblox-open-cloud4`**, chave **"Muse Total"**
  (All Experiences, 24 sistemas: Universo, Lugares, Instâncias, Luau Execution,
  Assets, Game Pass, Developer Products, DataStores, etc.), host `apis.roblox.com`,
  header `x-api-key`. Doc: `[caminho interno removido]`
  (helpers: `publicar_rbxlx4.py`, `executar_luau4.py`, `subir_imagem4.py`).
  As chaves antigas (cloud2, cloud3 "Muse Tag 2") ficam como fallback.
- **Nunca pedir a chave API no chat, nunca a pôr em ficheiros, logs ou comandos.**
- Publicação: **Rojo 7.7.1 + API com a chave "Muse Total"** — método estabelecido
  desde a v10 e usado em todas as versões até à v18. Regras: o `.rbxlx` é
  construído pelo Rojo a partir do projeto (nunca à mão); antes de publicar,
  `luau-ast` exit 0 em todos os ficheiros e o teste de ligações
  (`testar_ligacoes_vXX.py`) a passar a 100%; depois de publicar, verificar
  na versão nova com Luau Execution (nomes e tamanhos exatos dos scripts) e
  medir o mapa correndo os scripts de mapa como tarefa. Só se publica o que
  passou nestes testes — nunca publicar uma versão que não funciona.
- Upload de imagens (Assets API) é **assíncrono**: a operação volta com
  `done=false` e só depois fica `done=true` com o Asset ID — **esperar
  sempre pelo `done=true` antes de usar o Asset ID** (o erro "imagem não
  encontrada" era exatamente isto). Ícone do jogo: PNG 512×512. Ícones e
  miniaturas **não se põem por API** (404 em todos os endpoints de thumbnails)
  — passo manual no Creator Hub.
- Nunca criar game pass nem gastar Robux sem o o diretor pedir e aprovar.

## Workflows (nomes do original, adaptados)

Usar estes nomes quando o o diretor os disser, ou quando a tarefa for essa.
Cada workflow é um passo desta skill, não um comando de terminal.

| Workflow | Quando usar | O que faz na Muse |
|---|---|---|
| `/start` | novo jogo, ou "por onde começo" | ler o projeto, perguntar ideia / jogo existente / do zero, indicar o próximo passo; nunca construir já |
| `/prototype` | "faz-me um jogo onde..." | ideia → brief de 1 página → primeiro script completo testável (Studio Lite), 1 mapa ou 1 mecânica de cada vez |
| `/dev-story` | uma funcionalidade (ex.: Tornado, voto de mapa) | brief curto → pesquisa GitHub → script → teste com foto/vídeo → correção |
| `/code-review` | antes de entregar uma versão | rever o script: sintaxe Luau, regras desta skill, desempenho no telemóvel, erros prováveis |
| `/bug-triage` | foto/vídeo com erro | descrever o que se vê, identificar a causa exata (ficheiro, função, linha), corrigir só isso |
| `/test` | plano de teste / playtest | lista curta do que testar, por ordem, o que deve acontecer, o que fotografar; registar o resultado |
| `/verify` | depois de cada tarefa, antes de publicar | o verificador corre a DoD e devolve o veredito; sem `/verify` aceite, nada se publica |
| `/perf-baseline` | antes de publicar | medir e guardar `perf-baseline-vNN.json`; comparar com a versão anterior; o critico-performance bloqueia se >10% pior |
| `/pedidos` | sempre que o o diretor pede algo; antes de fechar a versão | registar cada pedido em `pedidos-vNN.md` e rever os pendentes; nenhum pedido desaparece em silêncio |

Outros workflows herdados (60 skills mantidas, ver `ADAPTACAO-MUSE.md`):
`/brainstorm`, `/quick-design`, `/design-system`, `/map-systems`,
`/create-epics`, `/create-stories`, `/sprint-plan`, `/qa-plan`,
`/playtest-report`, `/balance-check`, `/perf-profile`, `/launch-checklist`,
`/patch-notes`, `/retrospective`, `/hotfix`, `/day-one-patch`.

Portas de qualidade (gates): nada passa a "pronto" sem
1) sintaxe Luau verificada, 2) regras desta skill cumpridas,
3) teste do o diretor com foto/vídeo ou teste Luau Open Cloud com log.
Se falhar, volta ao especialista — não se avança para a próxima funcionalidade.

## Skills novas (2026-12-10) — adaptadas de repos abertos

Em `[caminho interno removido]`, cada uma com
origem e licença no topo do ficheiro (adaptações próprias, não cópias):

| Skill | Origem | Licença |
|---|---|---|
| `verification-before-completion` | obra/superpowers | MIT |
| `roblox-animation` | EL4CTEO + nonlooped + gamedev-skills | MIT / Apache-2.0 |
| `roblox-audio` | EL4CTEO + nonlooped + gamedev-skills | MIT / Apache-2.0 |
| `roblox-performance` | EL4CTEO + nonlooped + gamedev-skills + MatrixFounder VDD | MIT / Apache-2.0 |
| `roblox-testing` | EL4CTEO + nonlooped + thegamerbay + Roblox/testez + devkit-ai | MIT / Apache-2.0 |
| `platformer-game-feel` | gamedev-skills (platformer, game-feel, input) | Apache-2.0 |
| `creator-store-security-audit` | AshExplained + devkit-ai | MIT |
| `encode-corrections` | fcsouza/agent-skills | MIT |
| `test-driven-development` | obra/superpowers | MIT |
| `roblox-code-review` | EL4CTEO | MIT |
| `roblox-input` | EL4CTEO | MIT |
| `roblox-luau` | gamedev-skills + EL4CTEO | Apache-2.0 / MIT |

Não copiado: `roblox-studio-mcp` (EL4CTEO) e o MCP do devkit-ai — exigem
Studio desktop com computador. Relatório completo da aplicação em
`[caminho interno removido]`.

## Lei de ferro da verificação (obra/superpowers, MIT — obrigatória)

**Nunca dizer "feito" sem prova fresca.** Antes de afirmar que algo está
feito, o agente tem de: (1) identificar o comando que prova a afirmação,
(2) corrê-lo completo e fresco, (3) ler a saída completa, exit code e nº de
falhas, (4) verificar se confirma a afirmação, (5) só então afirmar, com a
evidência colada. Frases-bandeira vermelha, proibidas sem evidência:
"deve funcionar", "parece correto", "provavelmente está feito". A regra do
original Donchitos aplica-se aqui: *"a parse check is not a run"* — um
check de sintaxe não é uma execução; uma história que muda algo visível só
fecha depois de o jogo ser lançado, observado e com evidência guardada.

## Definition of Done — mínima por versão (10 itens, todos obrigatórios)

Cada tarefa vira um contrato escrito ANTES de se escrever código, com
critérios de aceitação como observações externas ("nenhuma parede escura no
lobby", "o botão SAIR teleporta para o lobby em <2 s") — nunca "implementado
corretamente". Um runner separado corre os checks e imprime
`{"verdict": "DONE" | "NOT_DONE"}`; o agente cola esse JSON integral no
relatório, nunca descreve um check como passado sem essa saída.

1. Testes TestEZ da lógica alterada passam via Open Cloud Luau Execution.
2. `luau-ast` exit 0 + `luau-analyze` + Selene + StyLua `--check` na VM.
3. Teste de ligações (`testar_ligacoes_vXX.py`) a 100%.
4. Revisão por pares: o `verificador` revê o trabalho do programador; o
   autor não fecha a sua própria tarefa. Veredito APPROVED /
   APPROVED_WITH_CONCERNS / NEEDS_REVISION / BLOCKED.
5. Checklist de regressão de 10 itens da funcionalidade tocada, corrida
   após cada mudança.
6. Evidência visual antes/depois daquilo que mudou (screenshot/foto/vídeo).
7. Performance: sem degradação vs. baseline da versão anterior
   (`perf-baseline-vNN.json`). Regressão >10% bloqueia.
8. Sons: cada som novo ouvido no telefone antes de publicar, e o SoundId
   na lista fechada de sons aprovados (abaixo). **Sem som aprovado, sem som.**
9. Playtest humano do o diretor no telefone/PlayStation antes da publicação,
   com o jogo a arrancar no lobby e os botões a disparar ao vivo — porque
   nada acima substitui um jogador real.
10. Registo de pedidos atualizado: nenhum pedido do o diretor fica sem estado.

### Ficheiros obrigatórios por versão
- `[caminho interno removido]` — uma linha por pedido do
  o diretor: pedido (citação), origem (data/hora), estado (por fazer / feito
  com prova / rejeitado com motivo), prova (ficheiro + linha + teste).
- `[caminho interno removido]` — FPS médio/p99,
  tempo de arranque, nº de instâncias/parts, memória, tempo de um percurso
  fixo (ex.: correr do spawn ao pad JOGAR). Medir p99 de frame-time, não
  médias (60 fps = 16,67 ms/frame; 30 fps = 33,33 ms).
- Cada correção do o diretor vira um check permanente (`encode-corrections`,
  fcsouza/agent-skills, MIT): a correção deixa de depender de alguém se
  lembrar dela.

### Sons aprovados — lista fechada (sem som aprovado, sem som)
- `rbxasset://sounds/electronicpingshort.wav` — moeda (provado, pode ficar).
- **Nenhum outro som está aprovado.** O `swordslash.wav` e todos os sons
  novos da v19 foram retirados a pedido do o diretor (2026-12-10 02:53: "parece
  que estou a tocar piano"). Um som novo só entra na lista depois de ser
  ouvido no telefone e aprovado — nunca por se achar que "deve soar bem".
  Qualidade de som não é testável automaticamente.

## Onde está e como funciona (para mostrar ao o diretor)

- Esta skill: `[caminho interno removido]`
- Original clonado: `[caminho interno removido]` (MIT, Donchitos)
- Mapa de adaptação: `[caminho interno removido]`
- Funciona assim: o o diretor diz o que quer (ex.: "faz o Tornado") →
  a Muse escolhe o workflow e os papéis → os subagentes pesquisam,
  escrevem e revêem → a Muse entrega um script completo para colar no
  Studio Lite → o o diretor testa e manda foto/vídeo → corrige-se só o que falhou.
- Só o o diretor usa este estúdio. Nada disto é publicado, partilhado ou
  enviado para fora sem ele pedir.

## Lições da v18 (2026-12-10) — o que o Game Studio aprendeu a fazer bem

### Movimento R15 — as juntas certas
- O R15 **não tem "Torso"** (é UpperTorso/LowerTorso). Juntas do deslize/mortal:
  Waist, LeftHip e RightHip vivem no **LowerTorso**; LeftKnee e RightKnee vivem
  na **LeftUpperLeg / RightUpperLeg**. Juntas com o nome errado não fazem nada
  em silêncio — foi por isso que o deslize da v17 era só correr mais lento.
- O **Animator reescreve os Motor6D a cada frame**: parar as tracks
  (`GetPlayingAnimationTracks()` + `track:Stop(0)`) ao começar a pose e
  **reaplicar a pose a cada Heartbeat** (o Heartbeat corre depois do passo
  da animação). Sem isto, a pose é apagada pela animação de correr.
- **Mortal para a frente**: o yaw é `select(1, CFrame:ToEulerAnglesYXZ())`
  (o `select(2)` é o pitch, não a direção); ângulo **negativo** = para a
  frente; a **rotação manual faz-se sempre** — nunca a bloquear atrás de
  uma animação que pode não carregar.

### Animações — só as do próprio criador tocam
- O Roblox só deixa um jogo tocar animações **do próprio criador do jogo**
  (ou do próprio Roblox). Animações de outros criadores — mesmo gratuitas na
  Creator Store — **não tocam**. Não há nenhuma animação gratuita e utilizável
  de deslizar/mortal: as que existem são emotes UGC de 50–55 Robux de outros
  criadores. A animação FrontFlip **[identificador removido] NÃO toca** — verificado por API:
  pertence a outro criador (userId 1958434), não ao Roblox nem ao o diretor;
  foi o bug da v17 ("ele só salta"). Quando não há animação, faz-se o
  movimento com Motor6D/CFrame — não se continua à procura de uma animação
  que não existe. Verificar SEMPRE o dono de cada Animation/Sound ID por API
  antes de o usar.

### Modelos — LoadAsset funciona com a chave nova; ler os scripts antes de apagar
- Com a chave "Muse Total" (Assets), o **LoadAsset carrega os modelos
  diretamente** — o o diretor já não precisa de os levar um a um na Creator
  Store (provado na v18: 46 modelos postos na medição, incluindo a ponte).
- **Nunca apagar scripts às cegas**: ler o Source primeiro. Padrões maus
  (vírus/backdoor): `require(` com número, `loadstring`, `getfenv`/`setfenv`,
  `HttpService`, `PromptPurchase`, `TeleportService`, `MarketplaceService`,
  `DataStoreService`, `UserId ==`, `gethui`, `string.char`. Se for mau,
  apaga-se. Se for funcionamento útil (condução A-Chassis dos carros,
  dia/noite e sanitas do McDonald's), lê-se e regista-se — e só se apaga
  depois de lido, porque nos nossos mapas os modelos são só decoração.
  Inventário modelo a modelo no relatório de cada versão.
- Regra "só modelos, nada construído a fingir" — aplica-se a todos os mapas.

### Imagens e ícones
- Upload assíncrono: esperar pelo `done=true` antes de usar o Asset ID.
- Ícone do jogo: PNG **512×512**. Ícones/miniaturas não se põem por API.
- Texto DENTRO de uma imagem nunca se traduz; só os textos do jogo traduzem.
- Imagens de voto: **só o cenário, sem bonecos** (o o diretor não quer bonecos
  nas imagens de voto; o ícone é que mantém o corredor e o apanhador).
- Mostrar sempre uma imagem/descrição de cada modelo novo no relatório,
  para o o diretor aprovar antes de o pôr no jogo.

### Tradução
- Módulo `TagTraducoes` em ReplicatedStorage, 5 línguas (pt/en/es/fr/de),
  língua do jogador pelo `LocaleId` (primeiras 2 letras), português como
  fallback. Paredes 3D partilhadas ficam em português (um texto para todos);
  GUI/HUD/pop-ups por jogador traduzem-se.

### Bots
- `Players:GetFriendsAsync` + `CreateHumanoidModelFromUserId`: os bots têm
  a forma dos **amigos** do jogador. O Animator do NPC carrega-se à mão no
  servidor (o NPC não tem LocalScript). Apanhador com PathfindingService;
  corredores fogem do apanhador a menos de 40 studs. Velocidades ligeiramente
  abaixo das humanas. Bots fora do pódio, da leaderboard e do XP; destruídos
  no fim da ronda. Sem bots, a jogar sozinho, não dá para testar o Congelar.

### Skins e monetização justa
- **Um só corpo universal: R15 normal do Roblox**, igual para todos
  (`BodyTypeScale = 0`, sem camisa/calças, sem acessórios); as skins são
  só cores nesse corpo. R15 porque o movimento Ninja é R15.
- Skin base grátis, sem bónus; as outras compram-se com **moedas do jogo**,
  nunca com Robux. Cada skin dá um bónus **pequeno e equilibrado**
  (+1 s de Correr, +0,5 s de Escudo, −0,2 s de cooldown do IMPULSO) —
  nunca pagar-para-ganhar. **Nunca vender velocidade, tempo de poder,
  cooldowns ou força** — quem tem Robux ficava sempre mais rápido e ganhava
  sempre (o próprio o diretor disse que isto é injusto). Vender só cosméticos
  (skins, trails, títulos, emotes) ou 2x moedas/XP.
- O jogo tem **7 restrições, são só essas sete** — não inventar uma oitava.
  (A lista das sete não está escrita em lado nenhum dos ficheiros; confirmar
  com o o diretor antes de a enumerar.)

### Separação de scripts e respawn
- **Um script por mapa** (Lobby, Floresta, Cidade, Praia) + **hub do lobby
  separado do hub do jogo** (2 LocalScripts). O hub do lobby esconde-se na
  ronda; o hub do jogo esconde-se no lobby. Comunicam pelo TagEvento
  ("Lobby"/"Ronda").
- **Um só SpawnLocation** (LobbySpawn), numa lateral do lobby, nunca no
  centro nem em cima do pad JOGAR. `CharacterAdded` teleporta **sempre**
  para o lobby — quem entra vai para o lobby, quem morre volta para o lobby;
  nunca se teleporta para o mapa no `CharacterAdded`.

### Testes — a regra do o diretor
- Teste de ligações (`testar_ligacoes_vXX.py`) a passar a **100%** antes de
  publicar; `luau-ast` exit 0 em todos os ficheiros; verificação Luau
  Execution na versão publicada (nomes e tamanhos exatos dos scripts);
  medição do mapa correndo os scripts de mapa como tarefa (árvores, moedas,
  bancos, paredes, posições de spawn/pad).
- **Ser honesto**: o teste headless prova ligações e sintaxe, não comportamento
  ao vivo. Botões na PlayStation, SAIR a jogar, deslize, mortal, voto, bots
  e som da moeda — só o o diretor a jogar prova. Nunca dizer que está testado
  quando só foi verificado headless.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Quando o o diretor pede algo que precisa de Studio de secretária, construir
  a versão mais próxima para Studio Lite e nomear a diferença, em vez de
  prometer o resultado de secretária.
- Quando a pesquisa GitHub não tem nada reutilizável para Roblox/Luau,
  dizer isso e construir de raiz, com a fonte registada no ficheiro de pesquisa.

## v19 — parkour e engenharia reversa (2026-12-10)

- **Engenharia reversa sem copiar:** estudar só o que é público (páginas,
  guias, wikis). Nunca descarregar/desmontar/copiar código, assets, sons
  ou animações de outro jogo. Dizer sempre o que NÃO foi verificado
  (ex.: nenhum vídeo visto, nenhum número exato do jogo de referência).
- **Animações — a regra de propriedade (verificada por API):** uma animação
  só toca se for do dono do jogo ou do próprio Roblox (userId 1). IDs de
  outros criadores falham em silêncio ("Failed to load animation"). Caso
  real: o FrontFlip [identificador removido] da v17 era do userId 1958434 — por isso o
  o diretor só via "ele só salta". Verificado que tocam logo: Ninja_Run
  [identificador removido], R15Run [identificador removido], R15Wave [identificador removido]. Packs Akochan R15
  ([identificador removido] + [identificador removido], 3,99 USD cada) só tocam depois de
  cada clip ser republicado pela conta do dono no Animation Editor
  (computador — **NÃO VIÁVEL neste momento**: republicar clips exige o
  Animation Editor no Studio de computador, que nem o o diretor nem a Muse
  têm; o movimento faz-se por código procedural, sem animações publicadas);
  nunca comprar sem o o diretor aprovar. Nunca usar pastebins
  sem licença nem "sistemas grátis" via Discord sem licença verificável.
- **Causa raiz dos bugs de pose/mortal:** o Animator escreve o `Transform`
  do Motor6D TODOS os frames enquanto uma track toca. Correção: parar a
  track durante a pose e reafirmar pose/velocidade a cada Heartbeat, com o
  servidor a respeitar o estado. NUNCA `Humanoid.Sit = true` no deslize.
  Com rig R15 novo, as juntas podem ser `AnimationConstraint` (C0/C1
  read-only) em vez de Motor6D — procurar a junta pelo nome e aceitar os
  dois tipos.
- **Parkour (ordem):** (1) deslize + landing roll num só sistema
  (DESLIZAR no ar antes de aterrar, boost +9 a +22; aterragem dura sem
  rolar); (2) wall jump (JumpRequest só em Freefall, raycast ~3 studs à
  frente, longeDaParede*35 + (0,50,0), cooldown 0,35 s, perdão 0,15 s);
  (3) double jump com frontflip procedural (rotação do HumanoidRootPart
  360° em ~0,55 s, track parada); (4) wall run e (5) vault ficam para
  depois, com sala de teste primeiro.
- **Feel (alvos):** aceleração exponencial 0,2–0,35 s; jump buffer
  0,1–0,15 s + coyote time 0,08–0,12 s; FOV kick +6–10° por estado
  (não por temporizadores soltos); aterragem com mergulho de FOV + som
  conforme o impacto; passos por distância (não por tempo); vento/poeira.
- **Sons:** só ficheiros do próprio Roblox (`rbxasset://sounds/...`, ex.:
  `electronicpingshort.wav`, `swordslash.wav`) ou CC0 carregados por nós.
  Nunca inventar IDs de catálogo — o áudio do catálogo é privado desde
  2022. Sons CC0 (SFXMint/Kenney) exigem upload no Studio de computador —
  **NÃO VIÁVEL neste momento**.
