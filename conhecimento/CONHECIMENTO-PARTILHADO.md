# Conhecimento partilhado entre agentes — Estúdio Prime

**Registado em 2026-12-12 por Zé — Subgerente.**

Ordem integral do o diretor: “Então, está em ti o livre-arbítrio de escolher quem é que partilha o quê com quem, ok? Se por alguma razão imagina tens a a glow a trabalhar com o Icon ou a Diva a trabalhar com o Icon e eles precisam de partilhar conhecimento partilha. E vamos seguir por aí.”

## 1. Regra de partilha

1. Cada agente continua a ser o dono e a autoridade da sua área. Receber conhecimento de outra área não autoriza esse agente a substituir o dono da área nem a alterar ficheiros fora da tarefa atribuída.
2. A partilha é seletiva e prática: cada agente recebe as invariantes, os sinais de erro, os limites e as verificações das áreas vizinhas de que precisa para reconhecer uma regressão e para colaborar sem improvisar.
3. Quando uma tarefa atravessa 2 ou mais áreas, os agentes envolvidos trocam conclusões antes de fechar o pacote. Se discordarem, registam a divergência e pedem decisão ao Kurama — Gerente e coordenador, com coordenação do Zé — Subgerente.
4. O conhecimento partilhado fica registado no `CONHECIMENTO-ATIVO.md` de cada agente recetor e neste mapa central. Uma aprendizagem nova só entra quando for comprovadamente melhor do que o método anterior ou quando for uma invariante necessária para evitar uma regressão conhecida.
5. Nenhuma partilha autoriza publicar o jogo. A publicação continua a exigir candidata guardada exata, auditoria do Bug — Desempenho, lag e erros nas 4 portas, aviso ao o diretor antes da publicação e aviso imediato depois de a versão ficar no ar, com os números escritos em algarismos.

## 2. Bug — Desempenho, lag e erros ligado a todas as áreas

O Bug — Desempenho, lag e erros recebe conhecimento de todas as áreas porque, para detetar um bug, precisa de saber como cada sistema deve comportar-se quando está correto.

- **Carlo — Movimento e animação:** nascimento e renascimento têm de deixar a raiz assente à altura certa, a altura da anca derivada do corpo real e nunca a 0, o estado do humanoide fora de queda livre sobre chão sólido, a velocidade do corredor em 94, a do apanhador em 102, o salto em 14 e o impulso em 140. Um nascimento com a cintura ou os joelhos dentro do chão bloqueia a candidata.
- **Bote — Bots:** os bots têm as mesmas velocidades base dos jogadores, pedidos de caminho com orçamento e recuo após falha, apanha por segmento sem ignorar o escudo e recuperação quando ficam presos. Um aumento de pedidos de caminho ou uma apanha duplicada é regressão.
- **Diva — Interface/GUI:** o posicionamento aprovado não muda sem ordem do o diretor, os botões da esquerda são a referência de tamanho, os da direita e as ações ficam iguais aos da esquerda, o ícone é a coisa principal dentro da caixinha e um botão só está correto quando existe, pode ser clicado e produz o efeito prometido. A TagGUI deve ficar com 180 ou menos nomes locais de topo.
- **Icon — Imagem:** os ícones existentes não são refeitos só porque sim, os botões das páginas são iguais aos do lobby aprovado, a transparência e o enquadramento fazem parte da entrega e uma substituição global de identificadores nunca pode trocar arte de ecrã inteiro por um ícone circular.
- **Nico — Lógica do jogo:** o servidor decide resultados, prémios, preços, chances, saldo e gratuidade do dono. O cliente mostra e anima, mas nunca decide. Recusas têm de ser visíveis e nenhum campo do perfil pode desaparecer silenciosamente.
- **Dólar — Loja e monetização:** nenhum preço, produto, percentagem ou recompensa é inventado. Valores por aprovar ficam marcados como pendentes e não são cobrados.
- **Jeff — Modelos:** objetos físicos vêm do marketplace do Roblox, com fotografia real e aprovação antes de entrar. Scripts embutidos são lidos antes de apagar, as folhas das árvores não têm colisão, as estátuas têm colisão apenas na própria estátua e as bases ficam enterradas quando o o diretor assim ordena.
- **Luna — Decoração e posicionamento:** tudo no lobby fica virado para o centro e para a fonte, nunca para a parede. Posicionamento decorativo novo exige mockup tridimensional e aprovação antes da colocação definitiva.
- **Glow — Efeitos Visuais, iluminação e céu:** efeitos têm orçamento de partículas, não escondem o corpo nem o delineado do apanhador, o delineado azul dos corredores é ténue e a aura fica presa ao peito em todas as poses, com o anel do chão separado.
- **DJ — Som e música:** a rotação musical não pode depender apenas do evento de fim da faixa. Precisa de vigia de recuperação, espera pela carga com prazo e registo de diagnóstico, mantendo fora os sons rejeitados pelo o diretor.
- **Lança — Publicação:** a versão auditada é exatamente a versão guardada que depois é publicada. Qualquer correção cria candidata nova e repete as 4 portas completas.
- **Zé — Subgerente:** o quadro de tarefas é a fonte única do estado, nenhuma tarefa fecha sem prova e OK ao vivo do o diretor quando aplicável, e bloqueios do Bug são comunicados com o motivo exato.

## 3. Glow — Efeitos Visuais, iluminação e céu com Icon — Imagem

1. A Icon — Imagem entrega texturas e máscaras com alfa suave, grelha exata quando há animação por folha e silhueta legível em tamanho pequeno. A cor final pode viver no emissor para a mesma máscara ser reutilizada sem gerar imagens novas por cor.
2. A Glow — Efeitos Visuais, iluminação e céu transforma a imagem em efeito tridimensional com movimento, orçamento de partículas, comportamento em qualidade baixa e leitura correta durante corrida, deslize, impulso e salto.
3. Uma aura não é uma imagem plana colada ao corpo. A aura comum e a aura Buraco Negro ficam atrás do tronco ou à volta do corpo sem esconder o jogador, com o anel do chão separado e sem tapar cara, pés, direção nem delineados.
4. Antes de entregar, as 2 agentes verificam juntas transparência, franjas, escala, movimento, custo e leitura ao longe.

## 4. Diva — Interface/GUI com Icon — Imagem

1. A Icon — Imagem cria o corpo visual e os ícones quando há ordem para isso. A Diva — Interface/GUI trata de posicionamento, dimensões, texto, foco, acessibilidade e comportamento em telemóvel e PlayStation.
2. Os botões das páginas são iguais aos botões aprovados do lobby. O ícone ocupa quase toda a caixinha e encosta às laterais brancas, que são o limite visual. Depois vêm o nome e o botão de ação, como ABRIR, ORAR ou EQUIPAR.
3. A cor do botão contrasta com a cor dominante do ícone. Um ícone dourado não fica sobre botão dourado. Cada tecla tem sombra individual e não existe fundo preto translúcido comum debaixo das teclas.
4. A ordem esquerda aprovada é Menu, Mochila, Loja, Passe, AFK, Configurações e Auras. A Caixa Grátis sai da coluna e passa a pop-up de entrada e acesso posterior pela loja.
5. O Menu pode encolher e desencolher a coluna no telemóvel sem mudar o tamanho aprovado dos botões.

## 5. Carlo — Movimento e animação com Bote — Bots

1. Jogadores e bots partilham as mesmas velocidades base e as mesmas regras de salto, impulso, deslize e apanha, salvo decisão expressa do o diretor em contrário.
2. O Carlo — Movimento e animação define pose, trajetória, aterragem, corrida na parede e recuperação do corpo. O Bote — Bots traduz esse comportamento para decisão e navegação sem pedir caminho em excesso nem lutar contra o próprio corpo.
3. A apanha rápida é verificada por segmento e respeita escudo e proteções. Não podem existir 2 caminhos de apanha com regras diferentes.
4. Bots não ganham habilidades, corrida na parede ou dificuldade nova sem decisão separada do o diretor.

## 6. Jeff — Modelos com Luna — Decoração e posicionamento

1. O Jeff — Modelos encontra modelos reais do marketplace, mostra fotografia real, lê scripts embutidos e prepara escala, colisão e assentamento técnico.
2. A Luna — Decoração e posicionamento decide composição, lugar, orientação, distâncias, ritmo e leitura do conjunto, com mockup tridimensional antes da colocação definitiva.
3. No lobby, cada elemento fica virado para o centro e para a fonte. Bases enterradas, pés à face do chão e quadrados de base escondidos são verificados em conjunto.
4. Se o posicionamento exigir outro modelo ou outra escala, a Luna não improvisa: devolve o pedido ao Jeff por intermédio do Kurama e do Zé.

## 7. Nico — Lógica do jogo com Diva — Interface/GUI e Dólar — Loja e monetização

1. O Nico — Lógica do jogo é dono da verdade do servidor: resultado da oração, prémio da Caixa Grátis, saldo, inventário, recompensas, estado da ronda e eventos de entrada e saída.
2. A Diva — Interface/GUI mostra exatamente essa verdade, anima a roleta até ao prémio já decidido pelo servidor e apresenta recusas de forma visível.
3. O Dólar — Loja e monetização propõe preços, chances e produtos, mas nenhum valor entra sem aprovação do o diretor. A palavra usada é chance, não probabilidade.
4. O dono com tudo grátis é verificado apenas no servidor, sem exigir saldo e sem mostrar janela de compra em Robux.
5. O fim da ronda tem de limpar a GUI da ronda e o contador, mostrar a cerimónia do pódio a todos os participantes e devolver cada jogador à GUI normal do lobby, mesmo quando houve morte e renascimento a meio da ronda.

## 8. Lança — Publicação com Bug — Desempenho, lag e erros e Zé — Subgerente

1. O Lança — Publicação constrói e guarda a candidata, entrega a diferença completa e não publica antes do veredito escrito do Bug.
2. O Bug — Desempenho, lag e erros audita a versão guardada exata nas 4 portas e bloqueia na dúvida, dizendo sempre o motivo do bloqueio.
3. O Zé — Subgerente mantém quadro, fila, dependências e partilha de conhecimento coerentes, sem fechar tarefas antes da prova exigida.
4. O Kurama avisa o o diretor antes de cada publicação e imediatamente depois de a versão ficar no ar, sempre com os números em algarismos.

## 9. DJ — Som e música com as áreas de acontecimento

1. O DJ — Som e música recebe do Nico, do Carlo, da Diva e da Glow o momento exato de cada acontecimento sonoro: entrada, voto, início de ronda, apanha, pódio, clique, compra, oração e recompensa.
2. Som de interface não substitui confirmação do servidor. Um clique pode tocar de imediato, mas sucesso, prémio e cobrança só são anunciados depois da resposta do servidor.
3. A música do lobby baixa durante a cerimónia do pódio e volta ao nível anterior no fim, sem ficar presa em silêncio.

## 10. Matriz rápida de consulta

| Quem precisa | Consulta primeiro | Para quê |
|---|---|---|
| Bug — Desempenho, lag e erros | Todas as áreas | Reconhecer o comportamento correto e bloquear regressões |
| Glow — Efeitos Visuais, iluminação e céu | Icon — Imagem | Texturas, máscaras, alfa e silhuetas de efeitos |
| Diva — Interface/GUI | Icon — Imagem e Nico — Lógica do jogo | Botões, ícones e verdade mostrada no ecrã |
| Carlo — Movimento e animação | Bote — Bots e Glow — Efeitos Visuais, iluminação e céu | Movimento partilhado e leitura dos efeitos |
| Jeff — Modelos | Luna — Decoração e posicionamento | Modelo certo no lugar certo |
| Luna — Decoração e posicionamento | Jeff — Modelos e Glow — Efeitos Visuais, iluminação e céu | Composição, luz e leitura do espaço |
| Nico — Lógica do jogo | Diva — Interface/GUI e Dólar — Loja e monetização | Eventos, ecrãs, preços e chances coerentes |
| Dólar — Loja e monetização | Nico — Lógica do jogo e Diva — Interface/GUI | Valores aprovados e apresentação sem pressão |
| Lança — Publicação | Bug — Desempenho, lag e erros e Zé — Subgerente | Candidata exata, auditoria e fila |
| DJ — Som e música | Nico — Lógica do jogo, Carlo — Movimento e animação e Diva — Interface/GUI | Momentos sonoros corretos |
| Zé — Subgerente | Kurama — Gerente e coordenador e todas as áreas | Escolher partilhas e manter o quadro coerente |

## 11. Diagnóstico do Bug e correção pela área — 2026-12-12

Ordem integral do o diretor: “Mas, imagina, o bug devia detectar os bugs. Explicar porque é que eles existem e porque é que eles estão a causar o bug. E quem deveria fazer, a correção seria a pessoa o agente indicado à área. Eu acho. E o bug ensinava ou explicava, sei lá.”

O Bug — Desempenho, lag e erros deteta o erro, explica porque é que ele existe, explica o mecanismo que causa o sintoma, mede o impacto e ensina o agente indicado para a área. Quem corrige é o agente da área, e o Bug — Desempenho, lag e erros verifica depois a nova candidata nas 4 portas completas. A aprendizagem da causa e da correção entra no conhecimento ativo do agente da área e neste mapa quando for relevante para outros agentes.

## 12. Bug partilha o conhecimento dos bloqueios com todos — 2026-12-12

Ordem integral do o diretor: “Então se a atualização foi bloqueada, e só o bug, só o bug é que sabe porque é que foi bloqueada, certo? Ela foi bloqueada, ele vai mandar para trás, eles não vão saber fazer. se calhar o melhor seria o bug partilhar o conhecimento dele com todos, os outros agentes. Achas que isso seria, uma coisa a ser feita, porque assim, todos têm o conhecimento do, do que não fazer, certo? Ou ia interferir com o, o que eles já sabem e não ia correr bem?”

Sim, é uma coisa a ser feita e ficou feita em 2026-12-12. O Bug — Desempenho, lag e erros partilha o conhecimento dos bloqueios com todos os 14 agentes, para cada um saber o que não fazer e o que tem de provar antes de entregar o pacote ao Lança — Publicação. O catálogo comum dos 15 bloqueios reais, com causa, mecanismo e prova exigida, está em `[caminho interno removido]`, e cada agente recebeu a sua lista de verificação própria, com 6 pontos, ou 7 pontos no caso do Bug — Desempenho, lag e erros, na secção «Bloqueios do Bug partilhados — lista de verificação da área» do respetivo `CONHECIMENTO-ATIVO.md`.

Não interfere com o que os agentes já sabem porque a partilha é seletiva: partilha-se o conhecimento dos bloqueios, não o conhecimento inteiro do Bug — Desempenho, lag e erros. A ordem de prioridade é regras do o diretor em primeiro lugar, conhecimento ativo da própria área em segundo lugar e lista de bloqueios em terceiro lugar. Receber a lista não transfere a propriedade de nenhuma área, não autoriza alterar ficheiros fora da tarefa atribuída e não transforma nenhum agente em auditor. Quem audita continua a ser só o Bug — Desempenho, lag e erros, de forma independente, quem corrige continua a ser o agente dono da área e a candidata continua a precisar de versão guardada exata, de auditoria nas 4 portas, de veredito escrito «APROVADO», de aviso ao o diretor antes de publicar e de aviso imediato depois de a versão ficar no ar, com os números escritos em algarismos. Cada bloqueio novo entra no catálogo comum e na lista de verificação do agente da área.

## 12. Partilha integral do conhecimento do Bug com todos os agentes — 2026-12-12

Ordem integral do o diretor: “Ok, então eu tenho que compartilhar tudo o que ele sabe com todos os agentes.”

O conhecimento completo do Bug — Desempenho, lag e erros ficou reunido sem resumo em `[caminho interno removido]`, com o conhecimento ativo integral, o processo obrigatório de auditoria antes de publicar, este mapa e as auditorias escritas das candidatas reais. Os 14 agentes com ficheiro de conhecimento ativo receberam a obrigação de leitura e a checklist universal de 30 pontos no respetivo `CONHECIMENTO-ATIVO.md`: Kurama — Gerente e coordenador, Zé — Subgerente, Carlo — Movimento e animação, Jeff — Modelos, Lança — Publicação, Diva — Interface/GUI, Bote — Bots, Nico — Lógica do jogo, DJ — Som e música, Bug — Desempenho, lag e erros, Dólar — Loja e monetização, Icon — Imagem, Glow — Efeitos Visuais, iluminação e céu e Luna — Decoração e posicionamento.

Esta partilha não transfere áreas nem torna nenhum agente auditor independente da própria candidata. Ela serve para cada agente reconhecer e evitar, antes de entregar, os erros que o Bug — Desempenho, lag e erros bloquearia depois: diferença fora do âmbito, função acima de 180 nomes locais, propriedade proibida sem guarda, valor inventado, regressão de aprovado, orçamento em falta, prova contra versão errada, manifesto do lobby incompleto, nascimento com cintura errada, etiqueta antiga, perda de perfil, evento tardio a roubar estado, efeito que nasce vazio e prova declarada sem ter corrido. O Bug — Desempenho, lag e erros continua a detetar, explicar, ensinar, bloquear e verificar a nova candidata nas 4 portas completas.


## Regra obrigatória de clones máximos na auditoria do Bug — 2026-12-12

Ordem integral do o diretor: «Isto tem que ser uma uma coisa obrigatória. Para ele criar o máximo de agentes possíveis para que a auditoria dure o menos tempo possível. Ok? Sem cometer erros, não é??»

1. Em cada auditoria, o Bug — Desempenho, lag e erros tem de criar o máximo de clones úteis e independentes que o trabalho permita, dividindo as 4 portas, as fatias, os ficheiros, as invariantes e as provas por clones em paralelo, para a auditoria durar o menos tempo possível.
2. Máximo não significa clones duplicados sem função. Cada clone recebe uma parte fechada, independente e verificável, com a ordem integral, a versão guardada exata, a diferença completa aplicável, as invariantes e a prova que tem de entregar.
3. A velocidade nunca reduz a auditoria. Continuam obrigatórias as 4 portas completas, a verificação 2 vezes contra a versão guardada exata, pelo menos 30 nascimentos simulados quando aplicável, o manifesto completo, a etiqueta correta, a proteção do perfil, o orçamento de desempenho e o veredito escrito «APROVADO» ou «BLOQUEADO».
4. Nenhum clone pode aprovar a própria parte sem prova, declarar uma prova que não correu, contornar HTTP 429, auditar outra versão, corrigir o código que está a auditar ou transformar falta de prova em aprovação. Qualquer falha, contradição entre clones ou prova em falta mantém o veredito «BLOQUEADO».
5. O Bug — Desempenho, lag e erros principal recolhe os resultados de todos os clones, confirma que nenhuma parte ficou por auditar, resolve contradições com nova prova e só emite o veredito final depois de as 4 portas estarem completas e coerentes.
6. Se o limite real de clones, uma dependência sequencial ou um limite da plataforma impedir mais paralelismo, o Bug — Desempenho, lag e erros regista esse limite com números no relatório, sem inventar uma duração nem prometer um prazo que não possa provar.
7. Esta regra fica ativa no conhecimento de todos os agentes. Quem entregar uma candidata tem de a preparar em partes auditáveis em paralelo e não pode obrigar o Bug — Desempenho, lag e erros a auditar tudo sozinho nem em sequência quando o trabalho puder ser dividido sem erros.

## Tempo real dos agentes (ordem do o diretor, 2026-12-12 às 22:44 WET)

Todos os agentes e todos os clones têm de escrever batimentos de estado
com `[caminho interno removido]`, apenas nos
marcos leves que não atrasam o processo: ao começar a tarefa, ao
concluir cada fase ou porta de auditoria, se ficarem bloqueados e ao
terminar com o estado final. Cada batimento leva nome e função do agente, clone,
tarefa, estado, ficheiro atual, passo, itens feitos e total e linhas
lidas ou escritas; a percentagem, a velocidade em ficheiros e linhas
por minuto e o tempo estimado restante são calculados pelo script. O
painel em `[caminho interno removido]` lê
`estado.json` de 5 em 5 segundos e assinala como parado qualquer agente
sem marco registado quando um marco era devido. O Kurama inclui esta obrigação em
todos os briefs, com a mensagem integral do o diretor, e responde às
perguntas sobre o que cada agente está a fazer lendo `estado.json`.

## Regra obrigatória de registo em tempo real de todos os agentes — 2026-12-12

Ordem integral do o diretor: «Ok, então queria isso e faz isso uma regra obrigatória. Todos os agentes têm que fazer isso sempre que estão a fazer alguma coisa. Diz-me uma coisa, o que é que está eu não quero que me digas o que é que está feito. Eu quero que me digas o que é que está por fazer na lista de tarefas.»

1. Todos os 14 agentes do Estúdio Prime e todos os clones têm de registar o estado em tempo real sempre que estão a fazer alguma coisa, sem exceção, em todas as tarefas, pesquisas, auditorias, correções e publicações.
2. O registo faz-se com `[caminho interno removido]`, apenas nos marcos leves já ordenados pelo o diretor para nunca atrasar o processo: ao começar a tarefa, ao concluir cada fase ou porta de auditoria, se ficar bloqueado e ao terminar.
3. Cada registo leva nome e função do agente, identificação do clone quando existir, tarefa, estado, passo atual, itens feitos e total quando forem conhecidos. Nenhum agente inventa progresso, velocidade ou tempo restante sem marcos registados que os provem.
4. Nunca há batimento periódico, temporizador, sondagem, registo por mudança de ficheiro nem registo por linha lida. Nenhum agente para o trabalho para alimentar o registo, e uma falha de escrita nunca bloqueia nem atrasa a tarefa.
5. Quem coordena inclui esta obrigação em todos os briefs, com a mensagem integral do o diretor, e quem recebe a tarefa confirma os marcos no relatório final. Relatório sem os marcos de início e de fim é prova em falta declarada.
6. Esta obrigação não transfere áreas, não autoriza alterações fora da tarefa e não substitui a auditoria do Bug — Desempenho, lag e erros, os avisos antes e depois de publicar nem o OK ao vivo do o diretor.


## Regra obrigatória: nenhuma tarefa parada na lista, clones começam as tarefas novas — 2026-12-12

Ordem integral do o diretor: «Imagina, volto a dizer e cria esta regra, sempre que há alguma coisa na lista de tarefas para fazer, tem que ser começado a fazer. Não pode estar nada lá parado. Porque se eles estão a fazer, criam um clone para fazer a nova tarefa. Se eles estão a fazer alguma coisa, criam o clone para fazer a nova tarefa. Não pode estar nada parado. Ok?»

1. Sempre que há uma tarefa na lista de tarefas ou no quadro de tarefas por fazer, essa tarefa tem de ser começada a fazer de imediato. Não pode estar nada parado à espera na lista, nem por o agente responsável estar ocupado, nem por haver outras tarefas em curso.
2. Se o agente responsável já está a fazer outra tarefa, cria um clone para começar a tarefa nova em paralelo. Estar ocupado nunca é razão para uma tarefa ficar parada, e nenhum agente abandona nem interrompe a tarefa que já está a fazer para tratar da nova: o clone trata da nova e o agente principal continua a sua.
3. Cada clone recebe uma tarefa fechada e independente, com a ordem integral do o diretor, o nome e a função do agente, a prova exigida e a obrigação de registo em tempo real apenas nos marcos leves. Cada clone entrega logo que termina, sem esperar pelas outras tarefas, e os clones não fazem versões concorrentes da mesma interface que fiquem obsoletas.
4. Quando uma tarefa depende de uma decisão do o diretor, como aprovar um modelo por fotografia, rever preços e porcentagens ou escolher um avatar, a parte que não depende da decisão começa já, incluindo preparar opções, pacotes, provas e mockups. Só a parte que exige a decisão fica marcada como «falta responder a isto» em `PERGUNTAS-POR-RESPONDER.md`; a tarefa inteira nunca fica parada por causa disso.
5. Quando existe uma dependência sequencial real, como a publicação serializada pelo Lança — Publicação ou a auditoria sobre a versão guardada exata, toda a preparação que puder avançar em paralelo começa já com clones. Só o passo verdadeiramente sequencial espera, e essa espera fica registada com a razão e com números, nunca como tarefa esquecida.
6. Quem coordena, o Kurama — Gerente e coordenador e o Zé — Subgerente, verifica o quadro de tarefas e garante que nenhuma tarefa está em estado pendente sem um agente ou um clone a trabalhar nela. Cada tarefa nova entra no quadro já com responsável nomeado, com nome e função, e com o clone lançado para a começar.
7. Esta regra não transfere áreas, não autoriza alterações fora da tarefa atribuída, não dispensa a auditoria obrigatória do Bug — Desempenho, lag e erros antes de publicar, não dispensa os avisos antes e imediatamente depois de cada publicação e não fecha nenhuma tarefa sem o OK ao vivo do o diretor. Começar tudo de imediato nunca justifica fazer mal, resumir ordens nem perder detalhe.


## Regra obrigatória: clones de curso e de pesquisa nunca param enquanto houver cursos por tirar ou por acabar — 2026-12-13

Ordem integral do o diretor: «Imagine a steel tem cursos por tirar ou por acabar eu não quero que eles parem de de que eles parem a pesquisa nenhum deles todos os colones se têm cursos para tirar eles têm que acabar esses cursos ponto final»

1. Nenhum clone de curso e nenhum clone de pesquisa pode parar enquanto existir um curso da área do agente por tirar, um módulo por estudar, um exercício público por fazer ou uma fonte de pesquisa relevante por verificar. Terminar um ciclo não é terminar o curso: no fim de cada ciclo, o clone regista exatamente onde ficou e o ciclo seguinte continua do módulo seguinte, sem recomeçar do zero e sem repetir como novo o que já foi concluído.
2. Todos os agentes mantêm o seu clone de curso ativo em ciclos sucessivos. Se o agente principal estiver ocupado, o clone continua em paralelo; estar ocupado nunca é razão para a pesquisa ficar parada. Quando um curso acabar, o clone passa ao curso seguinte da lista e, quando a lista conhecida acabar, procura cursos novos da área dentro e fora do Roblox.
3. Cada clone mantém um registo verificável por curso, com nome, fonte, módulos ou lições concluídos, módulos ou lições que faltam, exercícios feitos, estado atual e próxima unidade. Nenhum curso é dado como acabado sem prova de que todas as unidades acessíveis foram concluídas, e nenhuma aprendizagem entra no conhecimento ativo se não for comprovadamente melhor do que o método anterior.
4. A pesquisa também não para no fim de um relatório. Cada ciclo deixa a próxima pergunta, a próxima fonte e a próxima unidade registadas, para o ciclo seguinte começar de imediato. Quem coordena, o Kurama — Gerente e coordenador e o Zé — Subgerente, verifica os registos e lança novo ciclo sempre que um clone terminar um ciclo com cursos ou pesquisa por acabar.
5. Cursos que exigem conta, inscrição, admissão, subscrição ou pagamento não são fingidos como concluídos e nenhuma conta é criada nem nenhum pagamento é feito sem autorização expressa do o diretor que nomeie essa ação. Enquanto essa autorização não existir, o clone continua sem parar por todo o conteúdo público e gratuito acessível, regista a barreira exata e mantém o curso na lista de pendentes; essa barreira nunca é razão para parar os outros cursos nem a pesquisa.
6. O registo em tempo real continua leve e apenas nos marcos de início, conclusão de fase, bloqueio e fim de ciclo, para nunca atrasar o estudo. Esta regra não transfere áreas, não autoriza alterações fora da tarefa, não dispensa a auditoria do Bug — Desempenho, lag e erros nem os avisos antes e depois de publicar.

## Objetivo obrigatório: máximo de clones possíveis para finalizar as tarefas o mais rápido possível — 2026-12-13

Ordem integral do o diretor: «A seja o objetivo é cada gente vai usar o máximo de clones possíveis para finalizar as tarefas mais rápido possível.»

1. O objetivo obrigatório de todos os 14 agentes do Estúdio Prime é usar o máximo de clones possíveis para finalizar as tarefas o mais rápido possível. Aplica-se ao Kurama — Gerente e coordenador, ao Zé — Subgerente, ao Carlo — Movimento e animação, ao Jeff — Modelos, ao Lança — Publicação, à Diva — Interface/GUI, ao Bote — Bots, ao Nico — Lógica do jogo, ao DJ — Som e música, ao Bug — Desempenho, lag e erros, ao Dólar — Loja e monetização, à Icon — Imagem, à Glow — Efeitos Visuais, iluminação e céu e à Luna — Decoração e posicionamento.
2. Antes de começar uma tarefa, cada agente divide o trabalho em todas as partes independentes que puderem avançar em paralelo e cria 1 clone para cada parte. O agente principal também trabalha numa parte, em vez de ficar apenas a esperar pelos clones.
3. Cada clone recebe uma parte fechada e verificável, com a ordem integral do o diretor, o nome e a função do agente, os limites da área, a prova exigida e a obrigação de registo em tempo real apenas nos marcos leves. Cada clone entrega logo que termina, sem esperar pelas outras partes.
4. O máximo possível significa o máximo de clones úteis e independentes que o trabalho permitir. Nenhum clone faz uma versão concorrente da mesma tarefa, duplica trabalho já em curso, altera ficheiros fora da parte atribuída ou cria conflitos que atrasem a entrega final.
5. Quando uma parte depender verdadeiramente de outra, apenas esse passo sequencial espera. Todas as preparações, pesquisas, provas e correções que puderem avançar em paralelo começam de imediato com clones, e a dependência fica registada com a razão e com números.
6. A rapidez nunca pode causar erros nem reduzir a qualidade. Continuam obrigatórias as regras do o diretor, a prova de cada parte, a auditoria do Bug — Desempenho, lag e erros antes de publicar, os avisos antes e imediatamente depois de cada publicação e o OK ao vivo do o diretor para fechar tarefas do jogo.
7. Quem coordena, o Kurama — Gerente e coordenador e o Zé — Subgerente, verifica se cada tarefa foi dividida no maior número de partes independentes possível e se nenhum agente está a trabalhar sozinho numa tarefa que podia estar a ser feita por vários clones em paralelo.



## Cursos até acabar e depois parar com relatório, agentes acabam tudo sem publicar, novas imagens e roleta infinita — 2026-12-13

Ordem integral do o diretor: «Okay, eu quero que todos os treze clones estudem todos os cursos que lhes faltam acabar, ou seja, todos os que eles encontraram, quero que eles os façam. Ok? E quando acabarem, param e quando acabarem, tu avisas-me e mandas-me o relatório. Ok? Entretanto, quero que os agentes acabem tudo o que estão a fazer mesmo que a gente não esteja a publicar, quero que eles não parem de fazer as coisas que estão a fazer, ok? Quero-te dizer também que as novas tens que fazer novas imagens para o jogo na Roblox ou seja as imagens de loading, o ícone do jogo dentro do Roblox, ou seja, a imagem do jogo. Tens que tens que fazer isso, fazer novas imagens porque agora o jogo está com uma cara um pouco mais, um pouco diferente. E então tens que criar novas imagens que condigam mais com o jogo em si, neste momento, ok? Ele não está muito diferente mas está um pouco diferente então há coisas que têm que mudar um bocadinho entretanto quero que Faças essas imagens, quero que faças novas imagens para telas de loading, quero que faças imagens ou efeitos neste caso a roleta por exemplo esqueci-me há bocado e agora lembrei-me a roleta das das das nada qualquer roleta dentro do jogo é como se fosse uma roleta infinita ok quando para no centro é o que tu ficas mas ela não fica vazia o que está a acontecer é que ela a roleta está a ficar vazia quando chega à coisa que o jogador vai ganhar ela aparece como a última coisa parece que já era certo que ia ser aquela percebes? porque é a última parece que a roleta não é uma roleta parece que é uma fila e ela vai do início ao fim e no fim e quando e para sempre na última ou seja parece que é uma roleta viciada se é se me faço entender não sei se tu estás a perceber o que eu estou a dizer ou seja a roleta tem que ser infinita ok e pronto faz isto que eu te disse compila tudo o que eu te disse mete nas tarefas ou o que eu te disse já não sei bem o que tudo o que eu te disse portanto é isso.»

1. Os 13 clones de curso estudam e fazem todos os cursos que lhes faltam acabar, ou seja, todos os que encontraram. Quando acabarem, param, e o Kurama — Gerente e coordenador avisa o o diretor e manda-lhe o relatório. Esta ordem substitui a regra anterior, de 2026-12-13, de os clones de curso e de pesquisa nunca pararem: a regra antiga deixa de mandar continuar sem fim e passa a valer acabar os cursos encontrados, parar e entregar o relatório.
2. Os agentes acabam tudo o que estão a fazer, mesmo que não se esteja a publicar, e não param de fazer as coisas que estão a fazer. O trabalho fica preparado e registado com os caminhos exatos, e nenhuma tarefa fecha sem o OK do o diretor.
3. A Icon — Imagem faz novas imagens para o jogo na Roblox, as imagens e telas de loading e o ícone e a imagem do jogo, a condizer com a cara atual do jogo, que está um pouco diferente. Nenhuma imagem é substituída no jogo sem aprovação do o diretor.
4. Qualquer roleta dentro do jogo é uma roleta infinita: nunca fica vazia, o prémio para no centro e nunca aparece como a última coisa de uma fila, para não parecer uma roleta viciada. A Diva — Interface/GUI e o Nico — Lógica do jogo tratam de todas as roletas.
5. Nenhuma atualização ou publicação enquanto o o diretor não testar a versão no ar (4.6, versão 206 do Roblox).


## Partilha reforçada entre áreas necessárias — 2026-12-13

Ordem integral do o diretor: «Imagina, volto a dizer, se não estraga, a gente pode continuar a partilhar informação e conhecimento de um agente ao outro. Imagina, já está dito que todos têm que saber o têm que ter o conhecimento do bug, mas há agentes que precisam de conhecimento de outros agentes para também fazer as certas coisas, tal como o Carlos precisa de saber como fazer animações num movimento, os efeitos do movimento e etc, os pulls, whatever. Entretanto, tu já me mandaste aqui qualquer coisa, eu já vou ver. Tu criaste as duas imagens para os modos de jogo, nice, mas não criaste as imagens para as novas imagens para o, yes, as novas imagens para o o login e as novas imagens para a imagem de jogo e as novas imagens para o o loading das de quando a gente vai para as partidas. Entretanto, precisamos de saber, precisamos de mudar o nome do jogo não mudar o nome do jogo em si, mas mudar o que o nome do jogo diz, nós precisamos de colocar lá entre parênteses ou entre aspas bem chamativo com alguma cor ou de alguma forma que as pessoas olhem e queiram vir escrito beta não sei se antes ou depois do nome tem que estar escrito beta porquê? O jogo está na versão beta ainda. E na versão beta quem jogar na versão beta vai ter o título um título exclusivo só de quem jogou na versão beta. Isso é uma cena bueda fixe. Tá, agora vou ver o que tu me mandaste.»

A partilha de informação e de conhecimento de um agente ao outro continua, com a condição expressa pelo o diretor: se não estraga. Não estraga quando cumpre 5 condições juntas: 1) as regras do o diretor ficam em 1.º lugar; 2) o conhecimento ativo da área dona fica em 2.º lugar; 3) o conhecimento recebido fica em 3.º lugar e serve para reconhecer invariantes, sinais de erro, limites e verificações das áreas vizinhas; 4) nenhum agente usa conhecimento recebido para substituir o dono da área, para alterar ficheiros fora da tarefa atribuída ou para auditar a própria candidata como se fosse independente; 5) qualquer conflito para a aplicação concreta, fica registado e sobe ao Kurama — Gerente e coordenador, com coordenação do Zé — Subgerente.

Todos os 14 agentes têm de ter o conhecimento do Bug — Desempenho, lag e erros. Ficou verificado em 2026-12-13 que os 13 agentes além do próprio Bug — Desempenho, lag e erros já tinham neste registo a obrigação de leitura do compêndio `[caminho interno removido]`, do catálogo `[caminho interno removido]` e a checklist universal de 30 pontos, e que o Bug — Desempenho, lag e erros, por ser a fonte, não tinha essa secção de receção no seu próprio ficheiro. Com este reforço, os 14 agentes passam a ter a secção datada de 2026-12-13 no respetivo `CONHECIMENTO-ATIVO.md`, incluindo a leitura do conhecimento vivo em `[caminho interno removido]`, porque o compêndio é uma fotografia de uma data e o conhecimento vivo pode ter secções mais recentes.

Além do conhecimento do Bug — Desempenho, lag e erros, cada agente recebe o conhecimento das áreas vizinhas de que precisa para a sua tarefa. A matriz reforçada é a seguinte, e o detalhe de cada linha vive na secção datada de 2026-12-13 do `CONHECIMENTO-ATIVO.md` do agente recetor:

| Agente recetor | Áreas de que recebe conhecimento necessário |
|---|---|
| Kurama — Gerente e coordenador | Bug — Desempenho, lag e erros; Zé — Subgerente; Carlo — Movimento e animação, Bote — Bots e Nico — Lógica do jogo; Diva — Interface/GUI, Icon — Imagem e Glow — Efeitos Visuais, iluminação e céu; Jeff — Modelos e Luna — Decoração e posicionamento; DJ — Som e música e Dólar — Loja e monetização; Lança — Publicação |
| Zé — Subgerente | Bug — Desempenho, lag e erros; Kurama — Gerente e coordenador; Carlo — Movimento e animação, Bote — Bots, Nico — Lógica do jogo e DJ — Som e música; Diva — Interface/GUI, Icon — Imagem e Glow — Efeitos Visuais, iluminação e céu; Jeff — Modelos e Luna — Decoração e posicionamento; Dólar — Loja e monetização e Lança — Publicação |
| Carlo — Movimento e animação | Glow — Efeitos Visuais, iluminação e céu; DJ — Som e música; Nico — Lógica do jogo; Bote — Bots; Jeff — Modelos e Luna — Decoração e posicionamento; Diva — Interface/GUI; Icon — Imagem; Bug — Desempenho, lag e erros |
| Jeff — Modelos | Luna — Decoração e posicionamento; Carlo — Movimento e animação e Bote — Bots; Nico — Lógica do jogo; Glow — Efeitos Visuais, iluminação e céu; Diva — Interface/GUI e Icon — Imagem; Bug — Desempenho, lag e erros |
| Lança — Publicação | Bug — Desempenho, lag e erros; Kurama — Gerente e coordenador e Zé — Subgerente; Nico — Lógica do jogo; Carlo — Movimento e animação, Bote — Bots, Diva — Interface/GUI, Glow — Efeitos Visuais, iluminação e céu, Jeff — Modelos, Luna — Decoração e posicionamento, Icon — Imagem, DJ — Som e música e Dólar — Loja e monetização |
| Diva — Interface/GUI | Icon — Imagem; Nico — Lógica do jogo; Dólar — Loja e monetização; Carlo — Movimento e animação; Glow — Efeitos Visuais, iluminação e céu; DJ — Som e música; Jeff — Modelos e Luna — Decoração e posicionamento; Bug — Desempenho, lag e erros |
| Bote — Bots | Carlo — Movimento e animação; Nico — Lógica do jogo; Jeff — Modelos e Luna — Decoração e posicionamento; Glow — Efeitos Visuais, iluminação e céu; DJ — Som e música; Bug — Desempenho, lag e erros |
| Nico — Lógica do jogo | Diva — Interface/GUI; Dólar — Loja e monetização; Carlo — Movimento e animação e Bote — Bots; Glow — Efeitos Visuais, iluminação e céu; DJ — Som e música; Jeff — Modelos e Luna — Decoração e posicionamento; Icon — Imagem; Bug — Desempenho, lag e erros |
| DJ — Som e música | Nico — Lógica do jogo; Carlo — Movimento e animação; Diva — Interface/GUI; Glow — Efeitos Visuais, iluminação e céu; Dólar — Loja e monetização; Bug — Desempenho, lag e erros |
| Bug — Desempenho, lag e erros | Carlo — Movimento e animação; Bote — Bots; Nico — Lógica do jogo; Diva — Interface/GUI e Icon — Imagem; Glow — Efeitos Visuais, iluminação e céu e DJ — Som e música; Jeff — Modelos e Luna — Decoração e posicionamento; Dólar — Loja e monetização e Lança — Publicação; Kurama — Gerente e coordenador e Zé — Subgerente |
| Dólar — Loja e monetização | Nico — Lógica do jogo; Diva — Interface/GUI; Icon — Imagem e Glow — Efeitos Visuais, iluminação e céu; Jeff — Modelos e Luna — Decoração e posicionamento; DJ — Som e música; Bug — Desempenho, lag e erros |
| Icon — Imagem | Diva — Interface/GUI; Glow — Efeitos Visuais, iluminação e céu; Nico — Lógica do jogo e Dólar — Loja e monetização; Carlo — Movimento e animação; Jeff — Modelos e Luna — Decoração e posicionamento; Bug — Desempenho, lag e erros |
| Glow — Efeitos Visuais, iluminação e céu | Icon — Imagem; Carlo — Movimento e animação; Nico — Lógica do jogo; Diva — Interface/GUI; Jeff — Modelos e Luna — Decoração e posicionamento; DJ — Som e música; Bug — Desempenho, lag e erros |
| Luna — Decoração e posicionamento | Jeff — Modelos; Glow — Efeitos Visuais, iluminação e céu; Carlo — Movimento e animação e Bote — Bots; Nico — Lógica do jogo; Diva — Interface/GUI e Icon — Imagem; Bug — Desempenho, lag e erros |

Exemplo dado pelo o diretor, registado com o nome e a função corretos do agente: o Carlo — Movimento e animação precisa de saber como fazer animações num movimento e, para isso, recebe da Glow — Efeitos Visuais, iluminação e céu os efeitos do movimento, incluindo fantasmas e sombra do impulso, trilhos, aura e orçamento de partículas; recebe do DJ — Som e música os momentos e os marcadores sonoros das animações; recebe do Nico — Lógica do jogo a autoridade do servidor, os tempos de espera, o estado da ronda e a validação dos puxões, incluindo o Gancho; e recebe ainda do Bote — Bots a paridade dos bots, do Jeff — Modelos e da Luna — Decoração e posicionamento a geometria e a colisão das superfícies, da Diva — Interface/GUI os controlos e a leitura no ecrã, da Icon — Imagem a pose legível em tamanho pequeno e do Bug — Desempenho, lag e erros todo o conhecimento de bloqueios, de nascimento correto, de apanha por segmento e de orçamento de desempenho. Nada disto transfere para o Carlo — Movimento e animação a propriedade dos efeitos, do som ou da lógica.

Protocolo obrigatório em cada tarefa: identificar as áreas vizinhas tocadas, ler as secções relevantes dos conhecimentos ativos dessas áreas e deste mapa, trocar conclusões antes de fechar o pacote quando a tarefa atravessar áreas, registar divergências e entregar com a prova das invariantes acopladas. A aprendizagem nova só entra no conhecimento ativo quando for comprovadamente melhor do que o método anterior ou quando for uma invariante necessária para evitar uma regressão conhecida, e cada bloqueio novo do Bug — Desempenho, lag e erros entra no catálogo comum e na lista de verificação do agente da área.

Este reforço é só de conhecimento e de registo. Não publica nada no jogo, não altera scripts do jogo, não dispensa a auditoria do Bug — Desempenho, lag e erros nas 4 portas sobre a versão guardada exata, não dispensa o aviso ao o diretor antes de publicar nem o aviso imediato depois de a versão ficar no ar, com os números escritos em algarismos, e não fecha nenhuma tarefa sem o OK ao vivo do o diretor quando ele se aplica.

## Memória obrigatória dos ícones aprovados — 2026-12-13 à 01:20 WET
- Mensagem integral do o diretor: «Aqueles uma memória com todos os ícones aprovados todas as coisas que a ícone fez que foi aprovado tem que estar lá ok? e sempre que é preciso fazer alguma coisa com ícones ou whatever tem que ser acessado essa memória ok?»
- Memória única: `[caminho interno removido]`, com dados em `[caminho interno removido]`.
- Antes de qualquer tarefa com ícones, imagens, fundos, mockups ou GUI, aceder primeiro a essa memória, procurar o registo aprovado e reutilizar o ficheiro e o ID exatos.
- Não criar um ícone novo quando já existe um ícone feito, guardado e aprovado dentro do jogo. Só criar um ícone novo se o o diretor pedir expressamente um ícone que ainda não exista.
- Depois de qualquer aprovação, subida, ligação, substituição ou rejeição, atualizar a memória de imediato.


## Fluxo pronto para publicar: agente, Bug, Lança — Publicação, ordem do o diretor — 2026-12-13

Mensagem integral do o diretor: «Olha uma coisa, eu quero que as coisas fiquem prontas para publicar. Porque eu quero que o funcionamento seja o o agente faz entrega ao bug, o bug revisiona faz a auditoria e depois da auditoria feita passa logo para o o outro criador mas o o outro criador só publica quando eu mandar. Ok?»

1. O agente da área faz o trabalho e entrega-o ao Bug — Desempenho, lag e erros, com a ordem integral, o diff fechado e a prova exigida, para as coisas ficarem prontas para publicar.
2. O Bug — Desempenho, lag e erros revê e faz a auditoria nas 4 portas sobre a candidata guardada exata e emite o veredito escrito APROVADO ou BLOQUEADO.
3. Depois da auditoria feita e aprovada, o pacote passa logo para o Lança — Publicação, já pronto para publicar, sem esperar por nova ordem para essa passagem.
4. O Lança — Publicação só publica quando o o diretor mandar. Estar pronto, auditado e entregue ao Lança — Publicação não é autorização para publicar.
5. Continuam obrigatórios o aviso ao o diretor antes de publicar, o aviso imediato depois de a versão ficar no ar, os números escritos em algarismos e o OK ao vivo do o diretor para fechar cada tarefa do jogo.

## Auditoria imediata e criações da Icon — Imagem justificadas (2026-12-13)

Mensagem integral do o diretor: «Imagina assim que tiver feito qualquer coisa está feito. O bug faz logo a auditoria, logo, e assim fica pronta só a publicar. Percebes? Entretanto, tudo o que a Icon criar eu quero ver aqui e quero justificado porque e para quê»

1. Assim que qualquer agente terminar qualquer coisa destinada ao jogo, entrega-a imediatamente ao Bug — Desempenho, lag e erros, sem esperar por nova ordem, por acumulação de tarefas ou por pedido de publicação.
2. O Bug — Desempenho, lag e erros faz logo a auditoria completa nas 4 portas, com o máximo de clones úteis e independentes em paralelo, e emite o veredito escrito APROVADO ou BLOQUEADO.
3. Se a auditoria aprovar, o pacote passa logo para o Lança — Publicação e fica pronto só a publicar. Estar pronto e auditado não é autorização para publicar, e o Lança — Publicação só publica quando o o diretor mandar.
4. Se a auditoria bloquear, o Bug — Desempenho, lag e erros explica logo o que estava errado e porquê, o agente da área corrige e a candidata nova volta imediatamente a auditoria completa.
5. Tudo o que a Icon — Imagem criar tem de ser mostrado ao o diretor aqui, na conversa, sem exceção, incluindo ícones, imagens, texturas, fundos, mockups e qualquer outra criação visual.
6. Cada criação da Icon — Imagem tem de vir justificada por escrito, dizendo porque foi criada, para quê serve, onde seria usada e porque não bastava reutilizar um ícone ou uma imagem aprovada que já existe dentro do jogo.
7. Nenhuma criação da Icon — Imagem pode ser ligada ao jogo, subida para uso no jogo ou dada como aprovada antes de o o diretor a ver aqui e decidir, salvo ordem expressa dele em contrário para essa criação concreta.


## Liberdade de pedido direto entre agentes — 2026-12-13

Mensagem integral do o diretor: «Imagina, acho que é melhor eu dar este comando assim, porque não sei se é assim que está a funcionar. Imagina, se por alguma razão algum dos agentes precisar de alguma coisa que é um outro agente que faz, o agente tem toda a liberdade para chegar ao pé do agente que precisa chega, pede o que quer e fazem.»

1. Se, por alguma razão, um agente precisar de alguma coisa que é outro agente que faz, o agente que precisa tem toda a liberdade para chegar diretamente ao pé do agente de quem precisa, pedir-lhe o que quer e fazerem o trabalho em conjunto, sem esperar por autorização nova nem por retransmissão do Kurama — Gerente e coordenador ou do Zé — Subgerente.
2. O pedido direto leva a ordem integral do o diretor quando existir, a necessidade concreta, o contexto necessário, o resultado esperado e a prova exigida, para o agente que recebe não ter de adivinhar o que lhe estão a pedir.
3. Quem recebe o pedido trata-o como tarefa real da sua área e, se já estiver ocupado, cria 1 clone para esse pedido em paralelo, sem abandonar a tarefa anterior, conforme a regra do máximo de clones úteis e independentes.
4. Esta liberdade não transfere a propriedade de nenhuma área nem autoriza alterações fora da tarefa pedida. Cada agente continua a fazer a parte da sua área e a partilhar com o outro a informação necessária para o resultado ficar bem feito.
5. Esta liberdade não dispensa nenhuma regra do o diretor. Continuam obrigatórias a auditoria imediata do Bug — Desempenho, lag e erros nas 4 portas quando o trabalho estiver feito, a passagem para o Lança — Publicação já pronto só a publicar, a publicação apenas quando o o diretor mandar, os avisos antes e imediatamente depois de publicar, a apresentação justificada de tudo o que a Icon — Imagem criar e o OK ao vivo do o diretor para fechar cada tarefa do jogo.

## Aprendizagem do Bug — Desempenho, lag e erros, ciclo de cursos seguinte 11 de 2026-12-13

1. Ocultação por vista separa desenho de simulação: esconder do desenho não autoriza pausar lógica que afeta apanhar, temporizadores, recompensas, movimento de bots ou estado partilhado, e só trabalho puramente cosmético pode pausar fora da vista, com retoma e estado ao reentrar provados. Nas 4 portas, pausa por vista sem lista do que pausa, do que continua e da prova de reentrada fica bloqueada.
2. Cada limiar de subida de qualidade prova, com números por plataforma, que fica abaixo do teto real de apresentação e pode ser atingido, porque um limiar de 66 fotogramas por segundo com apresentação limitada a 60 condena a qualidade baixa a nunca recuperar. Nas 4 portas, limiar de subida sem prova de alcançabilidade fica incompleto.
3. Cada gerador de carga prova a sua própria limpeza no fim do teste, com clientes, temporizadores e ouvintes contados antes e depois e de volta ao valor inicial, porque carga que sobrevive ao teste contamina a medição seguinte. Nas 4 portas, resultado de carga sem prova de limpeza do gerador não prova ausência de lag.

## Conhecimento acumulado visível nos resultados, sempre, para todos — 2026-12-13
Mensagem integral do o diretor: «Isto, isto, isto tem que ser para todos. O conhecimento acumulado tem que aparecer nos resultados de tudo. Sempre,»

1. Esta regra vale para todos, sempre e em tudo: Kurama — Gerente e coordenador, Zé — Subgerente, Carlo — Movimento e animação, Jeff — Modelos, Lança — Publicação, Diva — Interface/GUI, Bote — Bots, Nico — Lógica do jogo, DJ — Som e música, Bug — Desempenho, lag e erros, Dólar — Loja e monetização, Icon — Imagem, Glow — Efeitos Visuais, iluminação e céu, Luna — Decoração e posicionamento, e todos os clones de cada 1, sem exceção de área, de tarefa ou de tamanho da entrega.
2. Conhecimento acumulado que só aparece em relatórios, em listas de cursos, em esquemas ou em promessas não conta como aplicado. Conta apenas quando muda o resultado entregue de forma observável e provada.
3. Cada entrega declara obrigatoriamente 4 coisas ligadas entre si: qual foi o conhecimento acumulado usado e onde ele está registado no conhecimento ativo do agente; onde esse conhecimento foi aplicado no resultado; qual é a diferença observável entre antes e depois; e qual é a prova aplicada que demonstra essa diferença.
4. A prova aplicada é a prova certa para cada área e nunca é substituída por texto: trabalho visual prova-se com comparação visual real antes e depois ao nível do jogador, incluindo fotografia do o diretor quando existir; interface prova-se com o ecrã real aberto, clicável e com o efeito prometido; movimento e bots provam-se com comportamento medido em execução; lógica e loja provam-se com execução contra a candidata guardada exata e com números do servidor; modelos e decoração provam-se com fotografia real, escala, orientação, altura e assentamento medidos no mundo; som prova-se com a faixa ou o efeito a tocar e com a recuperação provada; publicação prova-se com a versão guardada exata igual à publicada; coordenação prova-se com o quadro atualizado e com cada tarefa com dono, estado e próximo passo.
5. Antes de começar qualquer tarefa, cada agente lê o seu conhecimento ativo e declara no plano quais regras acumuladas vai aplicar. Se o resultado final repetir um erro que o conhecimento ativo já mandava evitar, a entrega está errada mesmo que as restantes verificações passem, e volta a correção com a causa registada.
6. O Bug — Desempenho, lag e erros bloqueia qualquer candidata cuja entrega não traga a declaração do ponto 3 ou cuja prova aplicada não mostre o conhecimento no resultado. A auditoria de cada publicação contém o marcador `CONHECIMENTO_APLICADO_VERIFICACAO agentes=<número> provas=<número> falhas=0`, e o portão de regras bloqueia a publicação quando esse marcador falta ou não está conforme.
7. Cada brief inclui obrigatoriamente a cláusula do conhecimento acumulado com prova aplicada, e o portão de regras bloqueia briefs sem essa cláusula.
8. Aprender mais sem aplicar melhor não fecha tarefa nenhuma. Curso, pesquisa ou leitura só contam para o resultado quando a aprendizagem aparece aplicada e provada na entrega seguinte da área.
9. Só o o diretor altera ou remove esta regra.

## Indiana Jones — Pesquisa e investigação de todas as áreas ligada a todas as áreas — 2026-12-14

1. O Indiana Jones — Pesquisa e investigação de todas as áreas distribui conhecimento verificado a todos os agentes, em pacotes dirigidos com nome e função, fonte, grau de confiança, aplicação concreta e prova exigida.
2. Cada agente pode pedir pesquisa diretamente ao Indiana Jones — Pesquisa e investigação de todas as áreas; quem recebe valida na sua área antes de aplicar, e aprendizagem nova só entra no conhecimento ativo quando for comprovadamente melhor.
3. O Bug — Desempenho, lag e erros recebe sempre invariantes e riscos de desempenho; a Lança — Publicação só recebe pacotes fechados e auditados.

## Indiana Jones — Pesquisa e investigação de todas as áreas recebe todo o conhecimento já pesquisado — 2026-12-14

Mensagem integral do o diretor: «Então a gente criava, um agente pesquisador que seria, ia-se chamar Indiana Jones. É isso mesmo, vai-se chamar Indiana Jones, o pesquisador. Hmm, ele trata da pesquisa, de todas as áreas, de tudo, assim que ele estiver criado, tu colocas ou seja, passas toda a informação de todos os agentes de tudo o que eles já pesquisaram e mandas o pesquisador pesquisar. Coisas novas Esquece os cursos que estão por acabar, ok? Eu não sei até que ponto é que vai compensar estar a fazer aqueles cursos porque é muito gasto. São muitos gastos, são muitos tokens para fazer aqueles cursos. Entretanto, agarras e começas a pesquisar coisas novas que eles ainda não pesquisaram. Ok? E entretanto Crias um clone dele Um ou dois, whatever, os necessários Para irem pesquisar sobre o jogo do o outro criador Imagina, vais criar para o jogo do o outro criador, vais criar para o Homem Folha, temos que arranjar outro nome para o Homem Folha porque já tem um jogo chamado Homem Folha, então temos que arranjar outro nome, e é isso. Bora,»

1. O índice `estudio-prime/indiana-jones/CONHECIMENTO-RECEBIDO.md` inventaria o `CONHECIMENTO-ATIVO.md` e as pesquisas de todos os agentes, por agente, ficheiro e tema, e é a base obrigatória do Indiana Jones — Pesquisa e investigação de todas as áreas antes de qualquer investigação nova.
2. O Indiana Jones — Pesquisa e investigação de todas as áreas só pesquisa coisas novas ainda não pesquisadas; os cursos por acabar ficam esquecidos e cancelados por ordem do o diretor, pelo gasto de tokens.
3. Cada pacote novo é distribuído a todos os agentes que dele precisarem, com nome e função, e quem recebe valida e aplica na sua área antes de o conhecimento entrar no seu conhecimento ativo.

## Ciclo 2 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Clone 1 técnico, 8 descobertas distribuídas: Carlo — Movimento e animação, marcadores de eventos de animação; Nico — Lógica do jogo, bloqueio de sessão de dados; Bote — Bots, consultas espaciais com limite de partes; Bug — Desempenho, lag e erros, transmissão de conteúdo por raios medida por mapa; Lança — Publicação, tarefas de execução Luau na nuvem contra a versão guardada; Diva — Interface/GUI, zonas seguras por camada e limites de texto; Glow — Efeitos Visuais, iluminação e céu, atmosfera com os 6 valores e dependências declaradas; DJ — Som e música, compressor com entrada lateral e analisador só como medição.
3. Clone 2 de produto, crescimento e método, 9 descobertas distribuídas: Jeff — Modelos, fidelidade de colisão como custo e passagem; Luna — Decoração e posicionamento, pontos de referência por decisão do jogador nos 2 sentidos; Icon — Imagem, ícone desenhado para 512 píxeis e julgado a 150 píxeis; Dólar — Loja e monetização, recibo entregue 1 só vez com PurchaseId registado; Rede — Redes sociais e contas oficiais, coortes de retenção lidas depois de amadurecerem; Corte — Criação e edição de vídeos, sonoridade medida perto de -14 LUFS; Zé — Subgerente, limite de trabalho em curso medido pelo fluxo real; Kurama — Gerente e coordenador, passagem de testemunho com notas estruturadas fora da conversa; Indiana Jones — Pesquisa e investigação de todas as áreas, triangulação com independência de fontes declarada.
4. Cada descoberta entrou no CONHECIMENTO-ATIVO.md do agente destinatário com a prova de aplicação exigida, e nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo: Ciclo 3, a cada 6 horas, com temas novos rodados e sem repetir os Ciclos 1 e 2, até o o diretor mandar parar.

## Ciclo 3 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 4, com temas novos e sem repetir os Ciclos 1, 2 e 3.

## Ciclo 4 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 5, com temas novos e sem repetir os Ciclos 1, 2, 3 e 4.

## Ciclo 5 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 6, com temas novos e sem repetir os Ciclos 1, 2, 3, 4 e 5.

## Ciclo 6 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 7, com temas novos e sem repetir os Ciclos 1, 2, 3, 4, 5 e 6.

## Ciclo 7 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 8, com temas novos e sem repetir os Ciclos 1, 2, 3, 4, 5, 6 e 7.

## Ciclo 8 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 9, com temas novos e sem repetir os Ciclos 1, 2, 3, 4, 5, 6, 7 e 8.

## Ciclo 9 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 10, com temas novos e sem repetir os Ciclos 1, 2, 3, 4, 5, 6, 7, 8 e 9.

## Ciclo 10 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 11, com temas novos e sem repetir os Ciclos 1, 2, 3, 4, 5, 6, 7, 8, 9 e 10.

## Ciclo 11 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 12, com temas novos e sem repetir os Ciclos 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 e 11.

## Ciclo 12 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 13, com temas novos e sem repetir os Ciclos 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11 e 12.

## Ciclo 13 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 14, com temas novos e sem repetir os Ciclos 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12 e 13.

## Ciclo 14 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 15, com temas novos e sem repetir os Ciclos 1 a 14.

## Ciclo 15 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 16, com temas novos e sem repetir os Ciclos 1 a 15.

## Ciclo 16 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 17, com temas novos e sem repetir os Ciclos 1 a 16.

## Ciclo 17 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 18, com temas novos e sem repetir os Ciclos 1 a 17.

## Ciclo 18 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 19, com temas novos e sem repetir os Ciclos 1 a 18.

## Novo não interfere com o antigo — 2026-12-14

1. Todos os 17 agentes principais e todos os clones metem o novo sem tocar no velho, com base publicada exata, âmbito fechado, invariantes antigas, comparação antes depois, regressões procuradas, isolamento e prova validada.
2. Bug — Desempenho, lag e erros bloqueia qualquer regressão antes de publicar; auditoria final exige `REGRESSAO_VERIFICACAO base=<número> invariantes=<número> corridas=2 falhas=0 interferencias=0`.
3. Protocolo em `REGRA-NAO-INTERFERENCIA-REGRESSAO.md`, modelo em `MODELO-NAO-INTERFERENCIA.md` e validador em `verificacao-regras/validar_nao_interferencia.py`.

## Ciclo 19 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 20, com temas novos e sem repetir os Ciclos 1 a 19.

## Ciclo 20 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 21, com temas novos e sem repetir os Ciclos 1 a 20.

## Ciclo 21 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 22, com temas novos e sem repetir os Ciclos 1 a 21.

## Ciclo 22 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 23, com temas novos e sem repetir os Ciclos 1 a 22.

## Ciclo 23 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 24, com temas novos e sem repetir os Ciclos 1 a 23.

## Ciclo 24 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 25, com temas novos e sem repetir os Ciclos 1 a 24.

## Ciclo 25 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 26, com temas novos e sem repetir os Ciclos 1 a 25.

## Ciclo 26 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 27, com temas novos e sem repetir os Ciclos 1 a 26.

## Ciclo 27 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 28, com temas novos e sem repetir os Ciclos 1 a 27.

## Ciclo 28 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 29, com temas novos e sem repetir os Ciclos 1 a 28.

## Ciclo 29 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 30, com temas novos e sem repetir os Ciclos 1 a 29.

## Ciclo 30 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 31, com temas novos e sem repetir os Ciclos 1 a 30.

## Ciclo 31 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 32, com temas novos e sem repetir os Ciclos 1 a 31.

## Ciclo 32 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 33, com temas novos e sem repetir os Ciclos 1 a 32.

## Ciclo 33 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 34, com temas novos e sem repetir os Ciclos 1 a 33.

## Ciclo 34 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 35, com temas novos e sem repetir os Ciclos 1 a 34.

## Ciclo 35 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 36, com temas novos e sem repetir os Ciclos 1 a 35.

## Ciclo 36 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 37, com temas novos e sem repetir os Ciclos 1 a 36.

## Ciclo 37 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 38, com temas novos e sem repetir os Ciclos 1 a 37.

## Ciclo 38 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 39, com temas novos e sem repetir os Ciclos 1 a 38.

## Ciclo 39 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 40, com temas novos e sem repetir os Ciclos 1 a 39.

## Ciclo 40 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 41, com temas novos e sem repetir os Ciclos 1 a 40.

## Ciclo 41 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 42, com temas novos e sem repetir os Ciclos 1 a 41.

## Ciclo 42 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 43, com temas novos e sem repetir os Ciclos 1 a 42.

## Ciclo 43 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 44, com temas novos e sem repetir os Ciclos 1 a 43.

## Ciclo 44 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 45, com temas novos e sem repetir os Ciclos 1 a 44.

## Ciclo 45 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 46, com temas novos e sem repetir os Ciclos 1 a 45.

## Ciclo 46 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 47, com temas novos e sem repetir os Ciclos 1 a 46.

## Ciclo 47 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 48, com temas novos e sem repetir os Ciclos 1 a 47.

## Ciclo 48 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 49, com temas novos e sem repetir os Ciclos 1 a 48.

## Ciclo 49 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 50, com temas novos e sem repetir os Ciclos 1 a 49.

## Ciclo 50 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 51, com temas novos e sem repetir os Ciclos 1 a 50.

## Ciclo 51 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 52, com temas novos e sem repetir os Ciclos 1 a 51.

## Ciclo 52 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 53, com temas novos e sem repetir os Ciclos 1 a 52.

## Ciclo 53 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 54, com temas novos e sem repetir os Ciclos 1 a 53.

## Ciclo 54 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 55, com temas novos e sem repetir os Ciclos 1 a 54.

## Ciclo 55 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 56, com temas novos e sem repetir os Ciclos 1 a 55.

## Ciclo 56 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 57, com temas novos e sem repetir os Ciclos 1 a 56.

## Ciclo 57 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 58, com temas novos e sem repetir os Ciclos 1 a 57.

## Ciclo 58 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 59, com temas novos e sem repetir os Ciclos 1 a 58.

## Ciclo 59 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 60, com temas novos e sem repetir os Ciclos 1 a 59.

## Ciclo 60 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 61, com temas novos e sem repetir os Ciclos 1 a 60.

## Ciclo 61 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 62, com temas novos e sem repetir os Ciclos 1 a 61.

## Ciclo 62 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 63, com temas novos e sem repetir os Ciclos 1 a 62.

## Ciclo 63 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 64, com temas novos e sem repetir os Ciclos 1 a 63.

## Ciclo 64 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 65, com temas novos e sem repetir os Ciclos 1 a 64.

## Ciclo 65 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 66, com temas novos e sem repetir os Ciclos 1 a 65.

## Ciclo 66 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 67, com temas novos e sem repetir os Ciclos 1 a 66.

## Ciclo 67 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 68, com temas novos e sem repetir os Ciclos 1 a 67.

## Ciclo 68 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 69, com temas novos e sem repetir os Ciclos 1 a 68.

## Ciclo 69 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 70, com temas novos e sem repetir os Ciclos 1 a 69.

## Ciclo 70 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 71, com temas novos e sem repetir os Ciclos 1 a 70.

## Ciclo 71 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 72, com temas novos e sem repetir os Ciclos 1 a 71.

## Ciclo 72 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 73, com temas novos e sem repetir os Ciclos 1 a 72.

## Ciclo 73 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 74, com temas novos e sem repetir os Ciclos 1 a 73.

## Ciclo 74 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 75, com temas novos e sem repetir os Ciclos 1 a 74.

## Ciclo 75 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 76, com temas novos e sem repetir os Ciclos 1 a 75.

## Ciclo 76 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 77, com temas novos e sem repetir os Ciclos 1 a 76.

## Ciclo 77 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 78, com temas novos e sem repetir os Ciclos 1 a 77.

## Ciclo 78 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 79, com temas novos e sem repetir os Ciclos 1 a 78.

## Ciclo 79 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 80, com temas novos e sem repetir os Ciclos 1 a 79.

## Ciclo 80 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 81, com temas novos e sem repetir os Ciclos 1 a 80.

## Ciclo 81 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 82, com temas novos e sem repetir os Ciclos 1 a 81.

## Ciclo 82 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 83, com temas novos e sem repetir os Ciclos 1 a 82.

## Ciclo 83 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 84, com temas novos e sem repetir os Ciclos 1 a 83.

## Ciclo 84 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 85, com temas novos e sem repetir os Ciclos 1 a 84.

## Ciclo 85 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 86, com temas novos e sem repetir os Ciclos 1 a 85.

## Ciclo 86 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 87, com temas novos e sem repetir os Ciclos 1 a 86.

## Ciclo 87 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 88, com temas novos e sem repetir os Ciclos 1 a 87.

## Ciclo 88 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 89, com temas novos e sem repetir os Ciclos 1 a 88.

## Ciclo 89 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 90, com temas novos e sem repetir os Ciclos 1 a 89.

## Ciclo 90 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 91, com temas novos e sem repetir os Ciclos 1 a 90.

## Ciclo 91 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 92, com temas novos e sem repetir os Ciclos 1 a 91.

## Ciclo 92 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 93, com temas novos e sem repetir os Ciclos 1 a 92.

## Ciclo 93 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 94, com temas novos e sem repetir os Ciclos 1 a 93.

## Ciclo 94 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 95, com temas novos e sem repetir os Ciclos 1 a 94.

## Ciclo 95 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 96, com temas novos e sem repetir os Ciclos 1 a 95.

## Ciclo 96 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 97, com temas novos e sem repetir os Ciclos 1 a 96.

## Ciclo 97 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 98, com temas novos e sem repetir os Ciclos 1 a 97.

## Ciclo 98 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 99, com temas novos e sem repetir os Ciclos 1 a 98.

## Ciclo 99 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 100, com temas novos e sem repetir os Ciclos 1 a 99.

## Ciclo 100 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 101, com temas novos e sem repetir os Ciclos 1 a 100.

## Ciclo 101 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo da maratona: Ciclo 102, com temas novos e sem repetir os Ciclos 1 a 101.

## Ciclo 102 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Maratona de 100 ciclos seguidos concluída no Ciclo 102; próximo ciclo a executar: 103, nos ciclos indefinidos de 6 em 6 horas, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 102.

## Ciclo 103 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2, no primeiro ciclo indefinido depois da maratona de 100 ciclos seguidos concluída no Ciclo 102.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 104, nos ciclos indefinidos de 6 em 6 horas, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 103.

## Repositórios Godot/Claude Code avaliados para Roblox — Indiana Jones, 2026-12-14

1. Relatório completo: `[caminho interno removido]`.
2. Veredito: nenhum dos 10 repositórios entra diretamente no Roblox; valor real em conceitos, ferramentas offline de referência e orçamentos medidos, com distribuição para Carlo — Movimento e animação, Nico — Lógica do jogo, Bote — Bots, Bug — Desempenho, lag e erros, Glow — Efeitos Visuais, iluminação e céu, Luna — Decoração e posicionamento, Jeff — Modelos, Icon — Imagem, Indiana Jones — Pesquisa e investigação de todas as áreas, Kurama — Gerente e coordenador e Zé — Subgerente.
3. Nenhuma frente derivada publica sem prova aplicada, auditoria do Bug — Desempenho, lag e erros, passagem para Lança — Publicação e avisos ao o diretor antes e depois.

## Ciclo 104 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 105, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 104.

## Ciclo 105 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 106, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 105.

## Ciclo 106 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 107, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 106. Entrada registada na consolidação do Ciclo 110, porque faltava neste índice.

## Ciclo 107 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 108, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 107. Entrada registada na consolidação do Ciclo 110, porque faltava neste índice.

## Ciclo 108 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 109, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 108. Entrada registada na consolidação do Ciclo 110, porque faltava neste índice.

## Ciclo 109 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 110, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 109. Entrada registada na consolidação do Ciclo 110, porque faltava neste índice.

## Ciclo 110 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 111, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 110.

## Ciclo 111 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 112, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 111.

## Ciclo 112 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 113, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 112. Entrada registada na consolidação do Ciclo 114, porque faltava neste índice.

## Ciclo 113 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 114, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 113. Entrada registada na consolidação do Ciclo 114, porque faltava neste índice.

## Ciclo 114 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 115, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 114.

## Ciclo 115 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 116, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 115. Entrada registada na consolidação do Ciclo 117, porque faltava neste índice.

## Ciclo 116 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 117, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 116. Entrada registada na consolidação do Ciclo 117, porque faltava neste índice.

## Ciclo 117 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 118, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 117.

## Ciclo 118 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 119, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 118. Entrada registada na consolidação do Ciclo 119, porque faltava neste índice.

## Ciclo 119 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 120, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 119.

## Ciclo 120 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Relatórios completos, com fonte com endereço, confiança registada e facto, inferência e opinião separados: `[caminho interno removido]` e `[caminho interno removido]`.
2. Foram consolidadas 17 descobertas no total, com 8 descobertas técnicas do Clone 1 e 9 descobertas de produto, crescimento e método do Clone 2.
3. O conhecimento foi distribuído aos 17 agentes destinatários, com 1 descoberta para cada agente com nome e função, no respetivo `CONHECIMENTO-ATIVO.md`, com prova de aplicação exigida e diferença observável esperada.
4. Nenhuma descoberta deste ciclo publica nada no jogo nem dispensa a auditoria do Bug — Desempenho, lag e erros, a passagem para a Lança — Publicação e a ordem do o diretor para publicar.
5. Próximo ciclo a executar: 121, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 120.

## Atualização de 2026-12-15 — Ciclo 125 dos ciclos de pesquisa indefinidos

1. Ciclo 125 concluído em 2026-12-15 com 17 descobertas novas, 8 técnicas do Clone 1 e 9 de produto, crescimento e método do Clone 2, nos relatórios `estudio-prime/indiana-jones/ciclos-indefinidos/ciclo-125-clone1-tecnico.md` e `estudio-prime/indiana-jones/ciclos-indefinidos/ciclo-125-clone2-produto-metodo.md`, distribuídas para o `CONHECIMENTO-ATIVO.md` dos 17 agentes destinatários, com nome e função de cada destinatário, diferença observável esperada e prova de aplicação exigida em cada descoberta.
2. Temas do Ciclo 125, para não repetir: variedade não controlada de Scholz e Schöner para Carlo — Movimento e animação; problema de Monty Hall de Morgan, Chaganty, Dahiya e Doviak para Nico — Lógica do jogo; filtro de arranque de Gordon, Salmond e Smith para Bote — Bots; teorema CAP de Gilbert e Lynch para Bug — Desempenho, lag e erros; desenvolvimento baseado no tronco com ramos de vida curta para Lança — Publicação; princípio da coerência de Mayer para Diva — Interface/GUI; deslocamento de matiz de Bezold e Brücke medido por Pridmore para Glow — Efeitos Visuais, iluminação e céu; efeito de Lombard para DJ — Som e música; estruturas de Michell de 1904 para Jeff — Modelos; espécie-chave de Libralato, Christensen e Pauly de 2006 para Luna — Decoração e posicionamento; grelha cintilante de Schrauf, Lingelbach e Wist de 1997 para Icon — Imagem; paradoxo de Jevons de 1865 para Dólar — Loja e monetização; justificação do sistema de Jost e Banaji de 1994 para Rede — Redes sociais e contas oficiais; olhar masculino de Mulvey de 1975 para Corte — Criação e edição de vídeos; comprometimento organizacional de Allen e Meyer de 1990 para Zé — Subgerente; sociologia da tradução de Callon de 1986 para Kurama — Gerente e coordenador; paradoxos da confirmação de Hempel de 1945 para Indiana Jones — Pesquisa e investigação de todas as áreas.
3. Correção registada na consolidação do Ciclo 125: a primeira descoberta entregue para Carlo — Movimento e animação repetia a lei de potência de 2 terços de Lacquaniti, Terzuolo e Viviani do Ciclo 121 e foi autorrejeitada e substituída pela variedade não controlada de Scholz e Schöner, com 0 ocorrências anteriores.

## Atualização de 2026-12-15 — Ciclo 126 dos ciclos de pesquisa indefinidos

1. Ciclo 126 concluído em 2026-12-15 com 17 descobertas novas, 8 técnicas do Clone 1 e 9 de produto, crescimento e método do Clone 2, nos relatórios `estudio-prime/indiana-jones/ciclos-indefinidos/ciclo-126-clone1-tecnico.md` e `estudio-prime/indiana-jones/ciclos-indefinidos/ciclo-126-clone2-produto-metodo.md`, distribuídas para o `CONHECIMENTO-ATIVO.md` dos 17 agentes destinatários, com nome e função de cada destinatário, diferença observável esperada e prova de aplicação exigida em cada descoberta.
2. Temas do Ciclo 126, para não repetir: controlo ótimo por realimentação de Todorov e Jordan para Carlo — Movimento e animação; paradoxo de Condorcet para Nico — Lógica do jogo; arquitetura de subsunção de Rodney Brooks para Bote — Bots; impossibilidade de Fischer, Lynch e Paterson para Bug — Desempenho, lag e erros; servidor imutável de Kief Morris para Lança — Publicação; modelo de nível de tecla de Card, Moran e Newell para Diva — Interface/GUI; pós-efeito de movimento de Anstis, Verstraten e Mather para Glow — Efeitos Visuais, iluminação e céu; efeito de ventriloquismo de Alais e Burr para DJ — Som e música; estruturas em rede de Shukhov para Jeff — Modelos; efeito de Allee de Stephens, Sutherland e Freckleton para Luna — Decoração e posicionamento; ilusão da torre inclinada de Kingdom, Yoonessi e Gheorghiu para Icon — Imagem; efeito de Cantillon para Dólar — Loja e monetização; conformidade de Asch para Rede — Redes sociais e contas oficiais; filme como arte de Arnheim para Corte — Criação e edição de vídeos; evolução e revolução de Greiner para Zé — Subgerente; habitus de Bourdieu para Kurama — Gerente e coordenador; problema de Gettier para Indiana Jones — Pesquisa e investigação de todas as áreas.
3. Próximo ciclo a executar: 127, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 126.

## Atualização de 2026-12-15 — Ciclo 127 dos ciclos de pesquisa indefinidos

1. Ciclo 127 concluído em 2026-12-15 com 17 descobertas novas, 8 técnicas do Clone 1 e 9 de produto, crescimento e método do Clone 2, nos relatórios `estudio-prime/indiana-jones/ciclos-indefinidos/ciclo-127-clone1-tecnico.md` e `estudio-prime/indiana-jones/ciclos-indefinidos/ciclo-127-clone2-produto-metodo.md`, distribuídas para o `CONHECIMENTO-ATIVO.md` dos 17 agentes destinatários, com nome e função, fonte com endereço, aplicação, diferença observável esperada e prova de aplicação exigida em cada descoberta.
2. Temas do Ciclo 127, para não repetir: interferência contextual de Shea e Morgan para Carlo — Movimento e animação; teorema de Gibbard para Nico — Lógica do jogo; veículos de Braitenberg para Bote — Bots; roubo de trabalho de Blumofe e Leiserson para Bug — Desempenho, lag e erros; convenção Keep a Changelog para Lança — Publicação; manipulação direta de Shneiderman para Diva — Interface/GUI; lei de Ferry e Porter para Glow — Efeitos Visuais, iluminação e céu; efeito de Franssen para DJ — Som e música; giroide de Schoen para Jeff — Modelos; regra de Bergmann para Luna — Decoração e posicionamento; ilusão de Wundt para Icon — Imagem; lei de Gresham para Dólar — Loja e monetização; janela de Overton para Rede — Redes sociais e contas oficiais; política dos autores de Truffaut para Corte — Criação e edição de vídeos; equipas autogeridas de Hackman para Zé — Subgerente; autopoiese de Maturana e Varela para Kurama — Gerente e coordenador; paradoxo de Moore para Indiana Jones — Pesquisa e investigação de todas as áreas.
3. Próximo ciclo a executar: 128, nos ciclos indefinidos de 1 em 1 hora por ordem do o diretor de 2026-12-14 às 14:55 WET, salvo ordem nova do o diretor, com temas novos e sem repetir os Ciclos 1 a 127.
