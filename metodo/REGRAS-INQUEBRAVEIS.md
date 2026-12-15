# Regras inquebráveis do o diretor

Controlo: só o diretor adiciona, altera ou remove regras. Kurama/José/agentes não alteram sem ordem expressa. Sistema não pode atrasar respostas nem entregas; verificações rápidas/paralelas.

## Regra suprema
Regras o diretor primeiro sempre. Nunca passar cima nenhuma salvo autorização expressa exceção. Ideia/atalho que quebre regra não se faz; cumprir regra e trabalhar acordo ela.

## Comunicação
- Respostas detalhadas, frases completas, pormenorizadas, sem resumos curtos.
- Rapidez nunca custa detalhe; responder primeiro, trabalho pesado depois.
- Não repetir palavras o diretor como confirmação; explicar explicitamente simples.
- Responder todas perguntas/pedidos, menor ao maior.
- Nome+função todos agentes sempre.

## Briefs e agentes
- Mensagens o diretor integrais tintim por tintim nos briefs.
- Só fazer pedido exato, onde indicado; não improvisar sem autorização.
- Não tocar certo; só ficheiros/linhas tarefa.
- Registo tarefas; nenhuma fecha sem feita/verificada.
- Zé — Subgerente revê briefs/checklists em paralelo quando útil, sem atrasar Kurama falar o diretor.

## Jogo/publicação
- Diff enumerado, Saved→verificação→Published, prova correspondente.
- **Avisar antes e depois de qualquer atualização (o diretor, 2026-12-12):** “Não pode mais, nunca mais falhar com isso. Atualização, qualquer uma tem que ser informada, ok? Eu tenho que saber que o jogo atualizou. Ok?” O Kurama informa o o diretor antes de qualquer publicação, indicando a versão e exatamente o que vai entrar; o Lança — Publicação só avança depois da confirmação de que esse aviso foi enviado; imediatamente depois de a versão ficar no ar, o Kurama informa logo o o diretor, sem esconder o aviso num relatório grande nem esperar por outras tarefas.
- Teste/foto/vídeo o diretor decide jogabilidade.
- Rollback só impossibilidade entrar/usar; senão emendar pontos.
- Modelos marketplace, foto real aprovação antes adicionar.
- Ler scripts antes apagar; vírus fora, útil adaptar.
- Não gastar Robux/dólares/produtos sem aprovação valores.

## Paragem
Stop/para/espera ambíguo: pausar mensagens/tarefas/publicações e perguntar objeto, sem inferir aprovação.

## Alterações
o diretor diz adicionar/remover regra; Kurama regista exatamente e confirma detalhadamente.

## Perguntas sem resposta
Se o diretor não responder pergunta/questão, não deixar esquecido. Voltar perguntar mais que uma vez até responder, mencionar 'falta responder a isto' durante conversa e marcar pergunta pendente.

## Mensagens grandes em áudio
Sempre que mensagem para o diretor for muito grande, enviar em áudio, além de texto quando necessário para links/detalhes.

## Limite parágrafos áudio
Um parágrafo texto está bem. Mais que um parágrafo, enviar áudio, salvo o diretor dizer não mandar áudios.

## Refazer até bem feito
Tudo agentes: se não ficou bem feito, entender porquê, pesquisar/aprender se necessário, refazer até bem feito sem encher conversa; informar feito bem feito ou estado quando o diretor perguntar.

## Auditoria obrigatória antes de publicar (o diretor, 2026-12-12)
Ordem integral: “Imagina, ele deveria fazer isto a partir do momento em que a atualização está feita, seja ela qual for, e o o outro criador tem ela, a atualização vai ser, vai ser vai ter que ser corrigida se tiver algum bug, quem é que vai fazer isso? O bug ou seja, o bug existe existe para detetar bugs nas atualizações, ok? Mas ele tem que detetar o bug antes da atualização ser atualizada ou seja esse é o intuito todo certo? Então acho que devíamos começar a fazer as coisas de uma maneira melhor tenta lá perceber isso e fazer as as coisas com ele ou a mecânica do processo de fazer atualizações dentro do estúdio porque ele devia conseguir detetar o o bug antes de o jogo ser atualizado, para eu não estar a jogar com o jogo bugado.”
- Nenhuma atualização publica sem auditoria independente do Bug — Desempenho, lag e erros sobre a versão guardada exata, com veredito escrito «APROVADO» em `bug/auditorias/AUDITORIA-v<versao>.md`.
- Quatro portas obrigatórias: diferença/compilação/propriedades proibidas; execução duas vezes contra a versão guardada com zero falsos e manifesto de construção completa; nascimento repetido pelo menos trinta vezes com invariantes do corpo todas juntas; DataStore, etiqueta de versão, perfil dos jogadores e orçamento de desempenho.
- Qualquer falha, prova em falta ou falha da ferramenta de teste produz veredito «BLOQUEADO» e impede a publicação. Só o o diretor pode autorizar exceção expressa, registada por escrito.
- Depois de corrigir, guarda-se candidata nova e repete-se a auditoria completa. Processo completo em `PROCESSO-AUDITORIA-ANTES-PUBLICAR.md`.
- Depois de publicar, o Bug — Desempenho, lag e erros lê o DataStore do primeiro servidor novo como rede de segurança, sem substituir a auditoria anterior nem o teste ao vivo do o diretor.

## Conhecimento partilhado entre agentes — 2026-12-12

O mapa central obrigatório está em `[caminho interno removido]`. O Zé — Subgerente escolhe partilhas relevantes por dependência real de trabalho. As ligações permanentes incluem Bug — Desempenho, lag e erros com todas as áreas, Glow — Efeitos Visuais, iluminação e céu com Icon — Imagem, Diva — Interface/GUI com Icon — Imagem, Carlo — Movimento e animação com Bote — Bots, Jeff — Modelos com Luna — Decoração e posicionamento e Nico — Lógica do jogo com Diva — Interface/GUI e Dólar — Loja e monetização. Receber conhecimento não transfere a propriedade da área nem autoriza publicar o jogo.

## Quem deteta, quem explica, quem corrige e quem verifica — 2026-12-12
Ordem integral: “Mas, imagina, o bug devia detectar os bugs. Explicar porque é que eles existem e porque é que eles estão a causar o bug. E quem deveria fazer, a correção seria a pessoa o agente indicado à área. Eu acho. E o bug ensinava ou explicava, sei lá.”
- O Bug — Desempenho, lag e erros deteta o erro, explica porque é que ele existe, explica o mecanismo que causa o sintoma e mede o impacto com números.
- O Bug — Desempenho, lag e erros ensina e explica ao agente indicado para a área, mas não corrige o código que está a auditar.
- Quem corrige é sempre o agente indicado para a área do erro, apenas nos ficheiros e nas linhas da sua tarefa.
- Depois da correção, o Lança — Publicação guarda uma candidata nova e o Bug — Desempenho, lag e erros verifica essa nova candidata nas 4 portas completas antes de qualquer publicação.
- A causa, o mecanismo, a correção e a prova ficam registados no conhecimento ativo do agente da área.


## Regra obrigatória de clones máximos na auditoria do Bug — 2026-12-12

Ordem integral do o diretor: «Isto tem que ser uma uma coisa obrigatória. Para ele criar o máximo de agentes possíveis para que a auditoria dure o menos tempo possível. Ok? Sem cometer erros, não é??»

1. Em cada auditoria, o Bug — Desempenho, lag e erros tem de criar o máximo de clones úteis e independentes que o trabalho permita, dividindo as 4 portas, as fatias, os ficheiros, as invariantes e as provas por clones em paralelo, para a auditoria durar o menos tempo possível.
2. Máximo não significa clones duplicados sem função. Cada clone recebe uma parte fechada, independente e verificável, com a ordem integral, a versão guardada exata, a diferença completa aplicável, as invariantes e a prova que tem de entregar.
3. A velocidade nunca reduz a auditoria. Continuam obrigatórias as 4 portas completas, a verificação 2 vezes contra a versão guardada exata, pelo menos 30 nascimentos simulados quando aplicável, o manifesto completo, a etiqueta correta, a proteção do perfil, o orçamento de desempenho e o veredito escrito «APROVADO» ou «BLOQUEADO».
4. Nenhum clone pode aprovar a própria parte sem prova, declarar uma prova que não correu, contornar HTTP 429, auditar outra versão, corrigir o código que está a auditar ou transformar falta de prova em aprovação. Qualquer falha, contradição entre clones ou prova em falta mantém o veredito «BLOQUEADO».
5. O Bug — Desempenho, lag e erros principal recolhe os resultados de todos os clones, confirma que nenhuma parte ficou por auditar, resolve contradições com nova prova e só emite o veredito final depois de as 4 portas estarem completas e coerentes.
6. Se o limite real de clones, uma dependência sequencial ou um limite da plataforma impedir mais paralelismo, o Bug — Desempenho, lag e erros regista esse limite com números no relatório, sem inventar uma duração nem prometer um prazo que não possa provar.
7. Esta regra fica ativa no conhecimento de todos os agentes. Quem entregar uma candidata tem de a preparar em partes auditáveis em paralelo e não pode obrigar o Bug — Desempenho, lag e erros a auditar tudo sozinho nem em sequência quando o trabalho puder ser dividido sem erros.

## Registo em tempo real leve, só por marcos — 2026-12-12

Ordem integral do o diretor: «Imagina, isso vai atrasar o processo..»

1. O registo do que os agentes estão a fazer é só por marcos: começar a tarefa, concluir cada fase ou porta de auditoria, ficar bloqueado e terminar. Numa auditoria normal são no máximo 6 registos por clone: 1 de início, 4 das portas e 1 de fim.
2. Nunca há batimento periódico, temporizador, sondagem, registo por mudança de ficheiro nem registo por linha lida. Nenhum agente para o trabalho para alimentar o registo.
3. Cada registo é 1 escrita local pequena, sem rede e sem espera. Se a escrita falhar, o agente continua a trabalhar e não repete o registo. Registos repetidos do mesmo marco em menos de 30 segundos são ignorados sem escrever nada.
4. A velocidade de cada agente mostra-se a partir dos marcos já registados, sem pedir registos extra. Se o registo atrasar qualquer agente, reduz-se ou desliga-se, porque o trabalho vem sempre primeiro.
5. Regra completa em `[caminho interno removido]`, aplicada no script `[caminho interno removido]`.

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


## Candidatos de decoração sem aprovação prévia e pausa de atualizações — 2026-12-13

Ordem integral do o diretor: «Imagina, eu não testei a nova versão, já disse que os candidatos da decoração não precisam de ser aprovados metam no jogo, se eu abrir o jogo, olhar e não gostar, digo para tirarem, ok? Ele pode adicionar e a aluna pode usá-los, mas ela só pode usá-los quando eu aprovar o mockup dela, não faças mais atualização nenhuma ainda enquanto eu não testar a atualização que está, depois a gente vai fazer uma coisa nova..»

1. Os candidatos de decoração não precisam de aprovação prévia do o diretor por fotografia. O Jeff — Modelos pode adicioná-los e a Luna — Decoração e posicionamento pode usá-los, mas a Luna só pode usá-los depois de o o diretor aprovar o mockup dela.
2. Se o o diretor abrir o jogo, olhar e não gostar de um candidato colocado, ele diz para tirarem e esse candidato sai. A decisão final continua a ser o teste ao vivo do o diretor.
3. Não se faz mais atualização nenhuma enquanto o o diretor não testar a atualização que está no ar. A preparação e a pesquisa podem continuar, mas nenhuma versão nova é publicada antes desse teste.
4. Depois de o o diretor testar a atualização atual, faz-se a coisa nova que ele indicar. Esta pausa não dispensa, quando a publicação retomar, a auditoria do Bug — Desempenho, lag e erros nas 4 portas nem os avisos antes e imediatamente depois de publicar.


## Cursos até acabar e depois parar com relatório, agentes acabam tudo sem publicar, novas imagens e roleta infinita — 2026-12-13

Ordem integral do o diretor: «Okay, eu quero que todos os treze clones estudem todos os cursos que lhes faltam acabar, ou seja, todos os que eles encontraram, quero que eles os façam. Ok? E quando acabarem, param e quando acabarem, tu avisas-me e mandas-me o relatório. Ok? Entretanto, quero que os agentes acabem tudo o que estão a fazer mesmo que a gente não esteja a publicar, quero que eles não parem de fazer as coisas que estão a fazer, ok? Quero-te dizer também que as novas tens que fazer novas imagens para o jogo na Roblox ou seja as imagens de loading, o ícone do jogo dentro do Roblox, ou seja, a imagem do jogo. Tens que tens que fazer isso, fazer novas imagens porque agora o jogo está com uma cara um pouco mais, um pouco diferente. E então tens que criar novas imagens que condigam mais com o jogo em si, neste momento, ok? Ele não está muito diferente mas está um pouco diferente então há coisas que têm que mudar um bocadinho entretanto quero que Faças essas imagens, quero que faças novas imagens para telas de loading, quero que faças imagens ou efeitos neste caso a roleta por exemplo esqueci-me há bocado e agora lembrei-me a roleta das das das nada qualquer roleta dentro do jogo é como se fosse uma roleta infinita ok quando para no centro é o que tu ficas mas ela não fica vazia o que está a acontecer é que ela a roleta está a ficar vazia quando chega à coisa que o jogador vai ganhar ela aparece como a última coisa parece que já era certo que ia ser aquela percebes? porque é a última parece que a roleta não é uma roleta parece que é uma fila e ela vai do início ao fim e no fim e quando e para sempre na última ou seja parece que é uma roleta viciada se é se me faço entender não sei se tu estás a perceber o que eu estou a dizer ou seja a roleta tem que ser infinita ok e pronto faz isto que eu te disse compila tudo o que eu te disse mete nas tarefas ou o que eu te disse já não sei bem o que tudo o que eu te disse portanto é isso.»

1. Os 13 clones de curso estudam e fazem todos os cursos que lhes faltam acabar, ou seja, todos os que encontraram. Quando acabarem, param, e o Kurama — Gerente e coordenador avisa o o diretor e manda-lhe o relatório. Esta ordem substitui a regra anterior, de 2026-12-13, de os clones de curso e de pesquisa nunca pararem: a regra antiga deixa de mandar continuar sem fim e passa a valer acabar os cursos encontrados, parar e entregar o relatório.
2. Os agentes acabam tudo o que estão a fazer, mesmo que não se esteja a publicar, e não param de fazer as coisas que estão a fazer. O trabalho fica preparado e registado com os caminhos exatos, e nenhuma tarefa fecha sem o OK do o diretor.
3. A Icon — Imagem faz novas imagens para o jogo na Roblox, as imagens e telas de loading e o ícone e a imagem do jogo, a condizer com a cara atual do jogo, que está um pouco diferente. Nenhuma imagem é substituída no jogo sem aprovação do o diretor.
4. Qualquer roleta dentro do jogo é uma roleta infinita: nunca fica vazia, o prémio para no centro e nunca aparece como a última coisa de uma fila, para não parecer uma roleta viciada. A Diva — Interface/GUI e o Nico — Lógica do jogo tratam de todas as roletas.
5. Nenhuma atualização ou publicação enquanto o o diretor não testar a versão no ar (4.6, versão 206 do Roblox).


## Partilha reforçada entre áreas necessárias — 2026-12-13

Ordem integral do o diretor: «Imagina, volto a dizer, se não estraga, a gente pode continuar a partilhar informação e conhecimento de um agente ao outro. Imagina, já está dito que todos têm que saber o têm que ter o conhecimento do bug, mas há agentes que precisam de conhecimento de outros agentes para também fazer as certas coisas, tal como o Carlos precisa de saber como fazer animações num movimento, os efeitos do movimento e etc, os pulls, whatever. Entretanto, tu já me mandaste aqui qualquer coisa, eu já vou ver. Tu criaste as duas imagens para os modos de jogo, nice, mas não criaste as imagens para as novas imagens para o, yes, as novas imagens para o o login e as novas imagens para a imagem de jogo e as novas imagens para o o loading das de quando a gente vai para as partidas. Entretanto, precisamos de saber, precisamos de mudar o nome do jogo não mudar o nome do jogo em si, mas mudar o que o nome do jogo diz, nós precisamos de colocar lá entre parênteses ou entre aspas bem chamativo com alguma cor ou de alguma forma que as pessoas olhem e queiram vir escrito beta não sei se antes ou depois do nome tem que estar escrito beta porquê? O jogo está na versão beta ainda. E na versão beta quem jogar na versão beta vai ter o título um título exclusivo só de quem jogou na versão beta. Isso é uma cena bueda fixe. Tá, agora vou ver o que tu me mandaste.»

1. A partilha de informação e de conhecimento de um agente ao outro continua, com a condição de não estragar: regras do o diretor em 1.º lugar, conhecimento ativo da área dona em 2.º lugar e conhecimento recebido em 3.º lugar. Conflito com regra, com aprovação ou com invariante da área dona para a aplicação concreta, fica registado e sobe ao Kurama — Gerente e coordenador, com coordenação do Zé — Subgerente.
2. Todos os 14 agentes têm de ter e de usar o conhecimento do Bug — Desempenho, lag e erros: compêndio completo, catálogo de bloqueios, checklist universal de 30 pontos e conhecimento vivo mais recente do Bug — Desempenho, lag e erros, relendo antes de cada tarefa as secções que tocam nessa tarefa.
3. Cada agente recebe ainda o conhecimento das áreas vizinhas de que precisa para a sua tarefa, conforme a matriz e o detalhe registados em `[caminho interno removido]` e na secção datada de 2026-12-13 do `CONHECIMENTO-ATIVO.md` de cada recetor. Exemplo: o Carlo — Movimento e animação recebe efeitos do movimento da Glow — Efeitos Visuais, iluminação e céu, momentos sonoros do DJ — Som e música e autoridade, tempos de espera e validação de puxões do Nico — Lógica do jogo.
4. Receber conhecimento não transfere a propriedade de nenhuma área, não autoriza alterar ficheiros fora da tarefa atribuída, não cria auditores independentes da própria candidata e não autoriza publicar o jogo.


## Fundos das páginas em ciclo infinito, sem quebrar nem parar — 2026-12-13

Mensagem integral do o diretor: «Não consegui entender porque é que porque é que são necessários os ícones dos modos, entretanto, os efeitos não podem quebrar no meio, ou seja, tipo, tem que ser um loop infinito. Eles não podem parar de cair. Porque senão parece que está bugado. Percebes isso?.»

1. Enquanto uma página ou aba estiver aberta, o efeito de fundo corre em ciclo infinito e os motivos nunca param de cair ou de se mover. Moedas, estrelas cadentes, orbes, coroas, bilhetes, baúzinhos, pétalas e faíscas não podem quebrar no meio, não podem acabar ao fim de uma passagem, não podem deixar uma faixa vazia e não podem ficar parados à espera de um recomeço visível, porque isso parece um erro do jogo.
2. Cada motivo que sai pelo fundo do painel reentra pelo topo, fora da área visível, com a mesma densidade e com a cobertura completa das 4 bordas mantidas em todos os instantes. A reciclagem faz-se por reaproveitamento dos mesmos elementos, sem criar nem destruir elementos em cada volta, e a posição calcula-se a partir do tempo decorrido com resto da divisão pela altura total do percurso, para a volta ser contínua e sem salto visível.
3. A troca de aba não para o movimento nem reinicia a queda do zero: mudam os motivos e as cores dessa aba e a queda continua nas mesmas fases, para o jogador nunca ver o fundo morrer e renascer.
4. A única paragem permitida é fechar a página, porque aí o efeito deixa de existir no ecrã e o custo volta a 0. Ao reabrir, o fundo já nasce distribuído pela página inteira, com motivos no topo, no meio e no fundo, e nunca nasce vazio para depois se encher.
5. Qualidade baixa reduz a quantidade ou a frequência de atualização, mas não quebra o ciclo nem cria faixas vazias. Movimento reduzido só pode tornar o fundo estático se essa preferência estiver ligada pelo jogador; sem essa preferência, o efeito continua sempre a mexer.
6. Prova obrigatória antes de publicar: com a página aberta durante, pelo menos, 60 segundos, registar imagens no início, aos 10 segundos, aos 30 segundos e aos 60 segundos e confirmar que há motivos a cair nas 4 bordas e nas 9 zonas da página em todos os instantes, sem paragem, sem quebra e sem faixa morta. A prova final continua a ser o teste ao vivo do o diretor.
7. Nada foi publicado com este registo, porque o o diretor mandou não fazer mais atualização nenhuma enquanto não testar a versão que está no ar.


## Ícones novos apagados e reutilização dos aprovados — 2026-12-13 à 01:19 WET
- Mensagem integral do o diretor: «Porque é que estás a fazer ícones novos? Já tinhas os ícones. Apaga estes ícones elimina da memória da existência estes novos ícones que fizeste tu tens os ícones feitos e guardados os que foram aprovados que estão dentro do jogo.»
- Os ícones novos não aprovados dos modos e os sprites novos dos fundos foram removidos do espaço de trabalho e das referências ativas.
- Regra ativa: não criar ícones novos quando já existem ícones feitos, guardados e aprovados dentro do jogo; reutilizar esses ícones aprovados. Só criar um ícone novo se o o diretor pedir expressamente um ícone que ainda não exista.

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

## Subclones dos cursos por princípio, meio e fim — 2026-12-13

Mensagem integral do o diretor: «Imagina, como cursar uma coisa que tem princípio, meio e fim? Os clones não conseguem criar mais clones para acabar o curso mais rápido? Ou iam-se baralhar uns com os outros?»

1. Sim, cada clone de curso pode criar subclones para acabar mais rápido um curso com princípio, meio e fim. Os subclones não se baralham se a divisão for fechada antes de o estudo começar.
2. A lista continua congelada nos cursos já encontrados. Antes de qualquer subclone estudar, 1 só enumerador fecha as unidades que faltam pela ordem original da fonte, e cada unidade recebe 1 identificador único, 1 só dono e 1 estado entre pendente, reclamada, concluída e bloqueada.
3. O curso é cortado em blocos contíguos de princípio, meio e fim e, nos cursos grandes, em mais blocos contíguos, sem saltos e sem sobreposições. Quem começa no meio ou no fim recebe antes o mapa do curso, o resumo provado dos blocos anteriores, os pré-requisitos e as barreiras conhecidas, sem fingir que estudou as unidades anteriores.
4. Cada subclone escreve apenas no seu ficheiro separado. Só 1 integrador atualiza o registo principal e promove aprendizagens comprovadamente melhores, depois de juntar os blocos pela ordem original e de procurar falhas, duplicações e aprendizagens repetidas.
5. Em cada fonte, só 1 subclone de cada vez faz pedidos de leitura, para não provocar nem agravar o erro 429. Perante erro 429, a fonte pára para todos os subclones durante o resto do ciclo, sem repetição e sem contorno, enquanto os subclones analisam e escrevem o que já têm ou trabalham noutra fonte atribuída.
6. Dependências verdadeiramente sequenciais continuam sequenciais, incluindo exercícios depois da leitura, projetos cumulativos, lições interativas e promoção de aprendizagens. Unidade bloqueada nunca conta como concluída, e conta, pagamento, admissão, instalação e navegador vivo continuam dependentes de autorização expressa do o diretor.
7. O plano preparado pelo Zé — Subgerente está em `[caminho interno removido]`, com até 44 subclones para os 11 agentes ainda ativos e 0 subclones novos para Jeff — Modelos e DJ — Som e música, que já pararam no conteúdo público acessível. Os subclones de estudo arrancam depois de o ciclo já lançado terminar e de a enumeração atualizada ficar fechada, para não estudarem as mesmas unidades 2 vezes.

## Portão obrigatório de verificação das regras — 2026-12-13
Mensagens integrais do o diretor: «Okej, unite, saber como essa regra funciona. Para fazer com que as minhas regras sejam iguais a essas. Tu não conseguiste fazer as coisas se não tiveres a cumprir as minhas regras.» e «Exatamente, assim tu és obrigado a seguir as minhas regras.»
1. Antes de responder ao o diretor, lançar brief a qualquer agente ou publicar qualquer versão, é obrigatório correr `[caminho interno removido]` no modo `resposta`, `brief` ou `publicacao`.
2. Veredito BLOQUEADO impede a saída: a resposta não é enviada, o brief não é lançado e a versão não é publicada. Corrige-se a violação indicada e verifica-se outra vez até APROVADO.
3. O portão verifica mecanicamente: não repetir as palavras do o diretor, detalhe mínimo em perguntas, números em algarismos, nome e função de cada agente, mais de 1 parágrafo só com áudio, frases completas, ordem integral tintim por tintim nos briefs com prova exigida, e na publicação ordem expressa do o diretor, aviso antes, auditoria APROVADO do Bug — Desempenho, lag e erros e marcador da verificação do símbolo do Robux aprovado com contagens e com 0 ocorrências do símbolo rejeitado.
4. O portão demora cerca de 0,05 segundos, não usa rede e nunca atrasa respostas nem entregas, conforme a condição do o diretor de o sistema de verificação não atrasar.
5. Limite honesto: não há interruptor da plataforma para bloquear fisicamente o modelo como o filtro de imagem bloqueia; este portão executável com falha fechada é a forma mais forte possível de tornar as regras obrigatórias. Só o o diretor altera ou remove esta regra.

## Ajuda automática entre agentes — 2026-12-13
Mensagem integral do o diretor: «Imagina, acho que uma forma de otimizar o nosso estúdio é de alguma forma todos os agentes saberem o que os outros estão a fazer. Todos os agentes têm que saber o que é que os outros estão a fazer, que é para ter uma iniciativa automática de ok, ele vai fazer isto, mas ele vai precisar de mim nesta nesta parte e naquela parte. E ele vai ajudar cria um plano para ajudar automaticamente esse funcionamento tem que ser deveria ser automático»
1. Todos os agentes e clones sabem o que os outros estão a fazer através do quadro vivo `[caminho interno removido]`, gerado automaticamente a cada mudança.
2. Quem começa uma tarefa anuncia-a com `ajuda.py anunciar`; o sistema deteta as áreas necessárias e cria logo o plano de ajuda ordenado, incluindo sempre o Bug — Desempenho, lag e erros e o Lança — Publicação nas tarefas do jogo.
3. Antes de começar qualquer trabalho, cada agente corre `ajuda.py ajudar` com o seu nome e função, vê o trabalho dos outros e reclama automaticamente as partes da sua área, por iniciativa própria e sem esperar pedido; se estiver ocupado, cria 1 clone para a ajuda em paralelo.
4. Quem coordena inclui esta obrigação em todos os briefs, com a mensagem integral do o diretor. Tarefa sem anúncio e ajuda sem reclamação são prova em falta declarada.
5. A ajuda automática não transfere áreas nem dispensa nenhuma regra do o diretor, incluindo portão de verificação, auditoria, avisos de publicação, criações da Icon — Imagem mostradas e justificadas e OK ao vivo.

## Símbolo do Robux em tudo o que é comprado a Robux — 2026-12-13
Mensagem integral do o diretor: «Entretanto, quero que a partir de agora, tudo o que seja comprado a Robux dentro do jogo, tenha o símbolo do Robux. É o nosso símbolo do Robux. Ok?»
1. A partir de 2026-12-13, cada preço, cada botão, cada cartão, cada página, cada descrição e cada superfície do jogo onde alguma coisa possa ser comprada a Robux mostra o símbolo nosso aprovado junto ao preço ou à ação de compra, sem exceção e sem preço a Robux apresentado só em texto.
2. O símbolo obrigatório é a moeda Robux colorida do jogo aprovada pelo o diretor, com anel quadrado inclinado e gradiente joia dourado, rosa, violeta e ciano, guardada em `[caminho interno removido]`, com o asset [identificador removido] do Roblox e com moderação aprovada em 2026-12-13.
3. É proibido usar o símbolo prateado rejeitado [identificador removido], desenhar outro símbolo à pressa, criar um ícone novo para este fim ou ligar qualquer asset sem aprovação do o diretor e sem moderação aprovada.
4. Compras com moedas do jogo não recebem o símbolo do Robux, porque a moeda do jogo e o Robux são moedas diferentes e misturar os símbolos enganaria o jogador.
5. A gratuidade funcional do dono mantém-se sem janela de compra para o dono e sem anunciar essa gratuidade nos ecrãs de compra, mas o item continua a mostrar o símbolo quando o seu preço normal para os outros jogadores é em Robux.
6. Cada versão nova enumera todas as superfícies de compra a Robux, confirma o asset [identificador removido] em cada superfície, confirma 0 ocorrências do asset rejeitado [identificador removido] no código e regista as contagens na auditoria do Bug — Desempenho, lag e erros; faltar 1 símbolo que seja produz veredito BLOQUEADO.
7. A auditoria de cada publicação contém o marcador `SIMBOLO_ROBUX_VERIFICACAO superficies=<número> asset=[identificador removido] rejeitado=0`, e o portão de regras bloqueia a publicação quando esse marcador falta ou não está conforme.
8. Só o o diretor altera ou remove esta regra.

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

## Tudo o que o o diretor disser entra na lista de tarefas e começa imediatamente — 2026-12-13 às 18:21 WET

Mensagem integral do o diretor: «Turístico, todo zero car seja colocado na lista de tarefas e que seja começado a fazer imediatamente. Ok? Porque é assim que deveria funcionar, caso não esteja.»

1. Tudo o que o o diretor disser que implique trabalho, correção, melhoria, verificação, decisão preparável ou seguimento entra na lista de tarefas, no quadro cuja fonte única é `[caminho interno removido]`, com leitura humana em `[caminho interno removido]`. Nada do que ele disser pode ficar apenas na conversa, na memória de um agente ou numa promessa verbal.
2. Cada entrada nova leva a mensagem integral do o diretor, tintim por tintim, o responsável com nome e função, o clone lançado para a começar, o estado, o próximo passo concreto e a prova exigida. Uma tarefa sem responsável nomeado, sem clone a trabalhar ou sem próximo passo concreto está em violação desta regra.
3. O trabalho começa imediatamente depois do registo. Se o agente responsável estiver ocupado, cria 1 clone para começar a tarefa nova em paralelo e continua a tarefa anterior sem a abandonar. Se a tarefa tiver partes independentes, usa-se o máximo de clones úteis e independentes, sem versões concorrentes nem trabalho duplicado.
4. Quando 1 parte depender de decisão do o diretor, de fotografia aprovada, de auditoria sobre versão guardada exata, de publicação serializada ou de limite da plataforma, apenas essa parte espera, com a razão registada. Todas as preparações, pesquisas, opções, provas e correções que puderem avançar começam já com clones, para a tarefa inteira nunca ficar parada.
5. Quem coordena, o Kurama — Gerente e coordenador e o Zé — Subgerente, verifica em cada mensagem nova do o diretor se cada pedido entrou no quadro e se cada tarefa ativa tem clone a trabalhar. Tarefa feita e publicada sai da tabela ativa para o histórico, conforme a regra da tabela; o que fica na tabela ativa tem sempre de estar a ser feito.
6. Esta regra reforça e não substitui as regras anteriores de nenhuma tarefa parada, de clones máximos, de conhecimento acumulado visível nos resultados, de auditoria do Bug — Desempenho, lag e erros antes de publicar, de avisos antes e imediatamente depois de publicar e de OK ao vivo do o diretor. Só o o diretor altera ou remove esta regra.

## Juntar tudo numa só publicação consolidada — 2026-12-13 às 18:38 WET

Mensagem integral do o diretor: «Fila única do queijo, já não disse para juntares tudo numa publicação e meteres tudo, fazeres só uma publicação em vez do o outro criador estar a fazer cinquenta mil publicações?»

1. Quando houver várias frentes prontas ou em preparação para o jogo, o Lança — Publicação junta tudo o que estiver pronto e aprovado numa só candidata consolidada e faz só 1 publicação, em vez de publicar cada frente em separado.
2. Nenhum agente guarda, verifica contra a plataforma ou publica a sua frente em separado quando ela pode entrar na candidata consolidada. Cada frente entrega o diff fechado, a ordem integral e a prova local ao Lança — Publicação, que reaplica tudo sobre a árvore exata da publicada mais recente, resolve conflitos 1 vez e enumera a diferença completa.
3. A candidata consolidada tem 1 só guarda Saved, 2 corridas de verificação contra essa guardada exata, 1 auditoria completa do Bug — Desempenho, lag e erros nas 4 portas, 1 portão de publicação, 1 aviso antes com o detalhe de tudo o que entra e do que fica fora, 1 publicação do mesmo artefacto auditado sem reconstrução e 1 aviso imediatamente depois.
4. Só fica fora da publicação consolidada o que depender verdadeiramente de decisão do o diretor, de fotografia aprovada, de preço aprovado ou de prova ainda impossível, com a razão registada. O que ficar fora não atrasa o resto e entra na consolidação seguinte.
5. Esta regra substitui qualquer prática de fila com publicações separadas por frente e existe também para não gastar pedidos à plataforma em paralelo e não provocar o erro 429. Só o o diretor altera ou remove esta regra.

## Fluxo obrigatório concluído → Bug — Desempenho, lag e erros → Lança — Publicação → 1 atualização — 2026-12-13 às 18:39 WET

Mensagem integral do o diretor: «Isto via ser sempre porque foi o que a gente já tinha falado. Tu mandas a tudo o que está feito para o bug fazer a auditoria e assim que a auditoria está feita é mandada para o o outro criador e o o outro criador começa a trabalhar se tiver mais que uma coisa feitas ele vai juntar tudo numa atualização e é assim que deveria fazer sempre Pelo, não tenho que ficar à espera, a gente já teve esta conversa, porque é que isto não é feito?»

1. Este fluxo é permanente e automático. Assim que 1 agente ou 1 clone concluir qualquer trabalho destinado ao jogo, entrega-o logo ao Bug — Desempenho, lag e erros, sem esperar por acumulação de tarefas, por nova ordem, por pedido de publicação ou por o o diretor voltar a lembrar. A entrega leva a ordem integral do o diretor, a diferença fechada, a prova local, as invariantes afetadas e a declaração do conhecimento acumulado com prova aplicada.
2. O Bug — Desempenho, lag e erros começa logo a auditoria, com o máximo de clones úteis e independentes em paralelo. Se bloquear, explica logo a causa, o mecanismo e a correção exigida ao agente dono; depois da correção, o trabalho volta logo a auditoria. Se aprovar, o pacote passa logo para o Lança — Publicação, sem ficar parado entre a auditoria e a publicação.
3. O Lança — Publicação começa logo a trabalhar quando recebe 1 pacote aprovado. Se houver mais do que 1 coisa feita e aprovada, junta tudo o que estiver pronto numa só atualização e numa só candidata consolidada sobre a árvore exata da publicada mais recente. É proibido guardar, verificar contra a plataforma ou publicar cada frente em separado quando ela pode entrar na atualização consolidada.
4. Como a junção de várias frentes pode criar conflitos e regressões que não existiam em cada pacote isolado, o Lança — Publicação guarda 1 só candidata consolidada e o Bug — Desempenho, lag e erros faz a auditoria final completa nas 4 portas sobre essa guardada exata, com 2 corridas de verificação e 0 provas falsas. Esta auditoria final não é espera nem duplicação inútil: é a prova do artefacto exato que vai ficar no ar.
5. Com veredito final APROVADO e autorização aplicável em vigor, o aviso antes de publicar sai com o detalhe de tudo o que entra e do que fica fora, o Lança — Publicação publica o mesmo artefacto auditado sem reconstrução e o aviso imediatamente depois confirma a versão que ficou no ar. O o diretor não tem de ficar à espera nem de repetir a ordem para o fluxo andar.
6. Só fica fora da atualização consolidada a frente que depender verdadeiramente de decisão do o diretor, de fotografia aprovada, de preço aprovado ou de prova ainda impossível, com a razão registada. Uma frente bloqueada e separável não atrasa as restantes; uma frente inseparável bloqueia apenas a parte que dela depende.
7. O Lança — Publicação é o único escritor na plataforma e o Bug — Desempenho, lag e erros é o único emissor do veredito de auditoria. O quadro regista cada transição com estado e momento: concluída, entregue ao Bug — Desempenho, lag e erros, em auditoria, aprovada, entregue ao Lança — Publicação, consolidada, guardada, auditada na versão exata e publicada. Transição em falta é violação visível e exige intervenção imediata do Kurama — Gerente e coordenador e do Zé — Subgerente.
8. A razão de isto não ter sido feito sempre ficou registada sem desculpa: a regra existia escrita, mas a execução foi fragmentada em briefs paralelos, cada 1 com guarda, verificação e publicação próprias, sem entrada única obrigatória, sem fecho de consolidação e com bases antigas. Isso provocou publicações separadas, regressões por bases antigas, pedidos duplicados à plataforma e erro 429. Não foi falta de clareza do o diretor; foi falha de coordenação e de imposição do fluxo.
9. Para impedir repetição, cada brief de trabalho destinado ao jogo inclui a cláusula deste fluxo e o portão de regras bloqueia briefs sem ela. Cada auditoria final contém o marcador `FLUXO_BUG_LANCA_VERIFICACAO frentes=<número> candidatas=1 publicacoes=1 falhas=0`, e o portão de publicação bloqueia quando o marcador falta ou não está conforme.
10. Só o o diretor altera ou remove esta regra.


## Rede — Redes sociais e contas oficiais e Corte — Criação e edição de vídeos — 2026-12-13 às 19:10 WET

Mensagem integral do o diretor: «Yo não sé como é que tu vais fazer. Tu vais ter que criar um clone ou então um agente só para as redes sociais. E o outro para criar vídeos e se calhar vamos ter que começar com essas coisas.»

1. Ficam criados a Rede — Redes sociais e contas oficiais e o Corte — Criação e edição de vídeos como agentes próprios do Estúdio Prime, cada um com notas, conhecimento ativo, clones e tarefas próprias.
2. O Estúdio Prime passa a ter 16 agentes contando com o Kurama — Gerente e coordenador, e todas as regras anteriores aplicam-se aos 16 agentes atuais.
3. Contas oficiais só gratuitas, 1 serviço de cada vez, com o endereço exato do projeto e sem palavras-passe nem códigos na conversa ou em ficheiros. Vídeos só com jogabilidade real e publicação só depois de o o diretor aprovar ficheiro, texto e conta.

## Nome do agente de publicação — 2026-12-13

1. O agente de publicação chama-se Lança — Publicação, por escolha do o diretor em 2026-12-13.
2. o outro criador é o filho do o diretor e nunca designa o agente; em respostas, briefs e publicações, o agente escreve-se sempre Lança — Publicação.
3. O marcador de fluxo passa a FLUXO_BUG_LANCA_VERIFICACAO; o portão continua a aceitar o marcador antigo nas auditorias já em curso, para nenhuma publicação em andamento partir.

## Jogos novos públicos logo e funcionais a 200% no telemóvel — 2026-12-13 às 23:46 WET

Mensagem integral do o diretor: «Imagina, quando criares algum jogo ou próximo jogo, ele tem que ficar logo público. Porque não faz sentido porque senão nós não conseguimos usar. E lembra-te de uma coisa muito importante. O jogo tem que estar funcional a duzentos por cento no telefone, ok?»

1. Cada jogo novo criado pelo Estúdio Prime fica público logo na criação e publicação inicial, sem ficar privado à espera de passo posterior, porque jogo privado não pode ser usado nem testado por quem tem de o experimentar.
2. A sequência obrigatória de cada jogo novo é criar a experiência, aplicar nome e descrição, guardar a candidata auditada, publicar, ativar visibilidade pública, reler a visibilidade para confirmar PUBLIC e só então anunciar o jogo como pronto, com o endereço direto.
3. Se a ativação pública falhar por âmbito da chave, questionário ou limite da plataforma, a falha é declarada imediatamente com a causa exata e o passo seguinte em curso; nunca se anuncia jogo novo como pronto enquanto estiver privado.
4. Cada jogo tem de estar funcional a 200% no telemóvel: interface legível e tocável sem tapar o jogo, controlos completos no ecrã, desempenho fluido sem lag que impeça jogar, carregamento que termina e todas as mecânicas utilizáveis no telefone, além da PlayStation e do computador quando aplicável.
5. A prova de telemóvel faz parte da auditoria do Bug — Desempenho, lag e erros antes de publicar e do teste ao vivo pedido ao o diretor depois de publicar; sem essa prova, a entrega declara expressamente o que continua por provar no telemóvel.
6. Só o o diretor altera ou remove esta regra.

## Indiana Jones — Pesquisa e investigação de todas as áreas — 2026-12-14 às 00:23 WET

1. Fica criado o Indiana Jones — Pesquisa e investigação de todas as áreas como agente central de pesquisa do Estúdio Prime, com notas, conhecimento ativo, clones e tarefas próprias, e o estúdio passa a ter 17 agentes contando com o Kurama — Gerente e coordenador.
2. O Indiana Jones — Pesquisa e investigação de todas as áreas investiga todas as áreas com o máximo de clones úteis e independentes em paralelo, verifica fontes, separa facto verificado de inferência e de opinião e distribui pacotes de conhecimento a cada agente com nome e função, aplicação concreta e prova exigida.
3. A centralização é híbrida: o Indiana Jones — Pesquisa e investigação de todas as áreas descobre e distribui, mas cada agente dono da área valida e aplica; a pesquisa nunca trava a construção nem substitui quem constrói, e nenhum agente repete investigação já registada sem consultar o índice do Indiana Jones — Pesquisa e investigação de todas as áreas.
4. Referências de jogos alheios servem para estudar princípios e recriar de raiz; nunca se copia código, modelos, imagens, sons nem disposições exatas protegidas.

## Indiana Jones — Pesquisa e investigação de todas as áreas e fim dos cursos por acabar — 2026-12-14 às 00:25 WET

Mensagem integral do o diretor: «Então a gente criava, um agente pesquisador que seria, ia-se chamar Indiana Jones. É isso mesmo, vai-se chamar Indiana Jones, o pesquisador. Hmm, ele trata da pesquisa, de todas as áreas, de tudo, assim que ele estiver criado, tu colocas ou seja, passas toda a informação de todos os agentes de tudo o que eles já pesquisaram e mandas o pesquisador pesquisar. Coisas novas Esquece os cursos que estão por acabar, ok? Eu não sei até que ponto é que vai compensar estar a fazer aqueles cursos porque é muito gasto. São muitos gastos, são muitos tokens para fazer aqueles cursos. Entretanto, agarras e começas a pesquisar coisas novas que eles ainda não pesquisaram. Ok? E entretanto Crias um clone dele Um ou dois, whatever, os necessários Para irem pesquisar sobre o jogo do o outro criador Imagina, vais criar para o jogo do o outro criador, vais criar para o Homem Folha, temos que arranjar outro nome para o Homem Folha porque já tem um jogo chamado Homem Folha, então temos que arranjar outro nome, e é isso. Bora,»

1. O agente de pesquisa criado como Lupa — Pesquisa e investigação passa a chamar-se Indiana Jones — Pesquisa e investigação de todas as áreas; ele trata da pesquisa de todas as áreas, de tudo, com clones de pesquisa em paralelo.
2. Assim que estiver criado, o Indiana Jones — Pesquisa e investigação de todas as áreas recebe toda a informação de tudo o que todos os agentes já pesquisaram, no índice `estudio-prime/indiana-jones/CONHECIMENTO-RECEBIDO.md`, e pesquisa coisas novas que eles ainda não pesquisaram, sem repetir investigação já registada.
3. Os cursos que estão por acabar ficam esquecidos e cancelados por ordem do o diretor, porque são muito gasto de tokens e ele não sabe até que ponto compensa fazê-los; a tarefa EP-056 dos cursos sai do quadro ativo para o histórico como cancelada, e nenhum agente retoma cursos por acabar sem ordem nova e expressa do o diretor.
4. O conhecimento novo é distribuído a todos os agentes em pacotes com nome e função, fonte, grau de confiança, aplicação concreta e prova exigida; cada agente dono da área valida e aplica, e a pesquisa nunca trava a construção.
5. São criados 1 ou 2 clones do Indiana Jones — Pesquisa e investigação de todas as áreas, os necessários, para pesquisarem o jogo do o outro criador, o Alvo Noturno, e o jogo do Homem Folha; para o Homem Folha é preciso arranjar outro nome, porque já existe um jogo chamado Homem Folha.
6. Só o o diretor altera ou remove esta regra.

## Alocação permanente: agentes principais no jogo principal e 2 clones por agente — 2026-12-14 às 00:36 WET

Mensagem integral do o diretor: «com bloqueio, eu não quero bloqueio nenhum, imagina, eu quero que tu tenhas os agentes principais disponíveis para o jogo principal e depois quero dois clones de cada um, um a trabalhar no homem da folha e o outro a trabalhar no jogo do meu filho, os principais vão estar sempre a trabalhar para nós, para nós, para o nosso primeiro jogo, não é portanto, eu quero que desbloqueies as habilidades no lobby o quanto antes.»

1. Os 17 agentes principais ficam sempre disponíveis e a trabalhar para o jogo principal, Foge Se Conseguires: Kurama — Gerente e coordenador, Zé — Subgerente, Carlo — Movimento e animação, Jeff — Modelos, Lança — Publicação, Diva — Interface/GUI, Bote — Bots, Nico — Lógica do jogo, DJ — Som e música, Bug — Desempenho, lag e erros, Dólar — Loja e monetização, Icon — Imagem, Glow — Efeitos Visuais, iluminação e céu, Luna — Decoração e posicionamento, Rede — Redes sociais e contas oficiais, Corte — Criação e edição de vídeos, Indiana Jones — Pesquisa e investigação de todas as áreas.
2. Cada agente principal tem, no mínimo, 2 clones dedicados aos outros jogos: 1 clone a trabalhar no Homem Folha, com o nome novo que o o diretor escolher, e 1 clone a trabalhar no Alvo Noturno, o jogo do o outro criador. São 17 clones dedicados ao Homem Folha e 17 clones dedicados ao Alvo Noturno, 34 clones dedicados no total.
3. Nenhum agente principal é desviado do jogo principal para o Homem Folha ou para o Alvo Noturno. O trabalho nesses 2 jogos é feito pelos clones dedicados de cada agente, com o mesmo nome, a mesma função, o mesmo conhecimento ativo e as mesmas regras do agente principal.
4. Clones adicionais podem ser criados para tarefas independentes dentro do mesmo jogo, sem versões concorrentes e sem puxar o agente principal; cada clone reporta ao agente principal da sua área e ao Kurama — Gerente e coordenador.
5. O Bug — Desempenho, lag e erros principal e o Lança — Publicação principal tratam do jogo principal; os clones dedicados do Bug — Desempenho, lag e erros auditam e os clones dedicados do Lança — Publicação publicam no Homem Folha e no Alvo Noturno, mantendo em cada jogo o fluxo concluído, auditoria aprovada e publicação com avisos antes e imediatamente depois.
6. Não há bloqueio do jogo principal por causa dos outros jogos: filas, pedidos à plataforma e consolidações são separados por jogo e, em qualquer conflito de recurso, o jogo principal avança primeiro e o clone do outro jogo replana sem travar os agentes principais.
7. Cada tarefa do quadro indica o jogo, o agente principal responsável com nome e função e, nos jogos secundários, qual dos 2 clones dedicados está a trabalhar.
8. Prioridade imediata do jogo principal nesta ordem: desbloquear e publicar as habilidades a funcionar no lobby o quanto antes, com os agentes principais da área, auditoria do Bug — Desempenho, lag e erros principal e publicação do Lança — Publicação principal.
9. Só o o diretor altera ou remove esta alocação.


## Regra permanente do conhecimento aplicado — 2026-12-14

Por ordem expressa do o diretor, conhecimento estudado, pesquisado ou recebido só conta quando aparece aplicado no resultado. Antes de construir, cada agente ou clone escolhe referência boa e transforma-a em critérios verificáveis de proporções, cores, materiais, luz, movimento, desempenho e proibições. A primeira versão nunca é entrega: o autor compara referência e resultado lado a lado, regista diferenças concretas, rejeita o próprio trabalho quando estiver abaixo do padrão e refaz até cumprir os critérios, sem esperar pela descoberta do o diretor. Bug — Desempenho, lag e erros só aprova com referência, resultado, comparação, diferenças corrigidas e prova observável do conhecimento aplicado; em trabalho visual, a prova inclui imagens comparáveis antes/depois ou referência/resultado e coordenadas quando aplicável. Aprovações e rejeições do o diretor ficam registadas como regras permanentes ligadas ao ficheiro exato. Relatório sem prova aplicada, comparação em falta ou primeira versão fraca apresentada como pronta fica BLOQUEADO. Protocolo executável: `REGRA-CONHECIMENTO-APLICADO.md` e validador `verificacao-regras/validar_conhecimento_aplicado.py`.

## Novo não interfere com o antigo — regressão bloqueia antes de publicar — 2026-12-14

Mensagem integral do o diretor: «Imagine tudo que vocês estão a fazer cada mudança está a criar erros novos isso gera uma regra que não havia metes o novo não tocas no velho ou seja tudo o que entra novo não pode interferir com o antigo o jogo está a passar pelo pelo bug antes pela vistoria do bug auditoria, desculpa antes de ser publicado..»

1. Mete-se o novo sem tocar no velho: comportamento antigo aprovado continua igual, salvo alteração exata ordenada e declarada no âmbito fechado.
2. Funcionalidade nova entra em script, módulo ou camada separada e apagável sempre que possível; toque em ficheiro antigo é enumerado linha a linha, justificado e protegido por invariantes antigas.
3. Cada candidata declara base publicada exata, ficheiros alterados, invariantes antigas, comparação antes depois, regressões procuradas, isolamento, prova e decisão, no modelo `MODELO-NAO-INTERFERENCIA.md`, validado por `verificacao-regras/validar_nao_interferencia.py`.
4. Verificação cumulativa corre 2 vezes contra a guardada exata, com 0 falhas e 0 interferências; provas antigas não são apagadas para fazer a candidata passar e adaptações são declaradas.
5. Bug — Desempenho, lag e erros faz vistoria e auditoria antes de publicar e bloqueia qualquer regressão, interferência, prova em falta, base antiga ou aprovação anterior apagada, escondida ou enfraquecida.
6. Auditoria final contém `REGRESSAO_VERIFICACAO base=<número> invariantes=<número> corridas=2 falhas=0 interferencias=0`; sem marcador conforme, o portão de regras bloqueia a publicação.
7. Depois de corrigir, guarda-se candidata nova e repetem-se as 4 portas completas, sem auditoria parcial. Protocolo completo em `REGRA-NAO-INTERFERENCIA-REGRESSAO.md`. Só o o diretor altera ou remove esta regra.


## GUI completa congelada — nada diferente sem pedido do o diretor — 2026-12-14

Mensagem integral do o diretor: «Ok, agora guarda este fecheiro da GUI, seja toda a GUI, desde a lobby, a mochila, loja, passes, configurações, guarda este fecheiro, e até a não ser que eu peça alteração nada pode sair diferente do que está, para publicação. O bug tem que ter esta esta informação na auditoria e imagina tudo o que sair diferente disto que não seja pedido por mim não pode passar ok?»

1. GUI completa da versão publicada 526 guardada só de leitura em `[caminho interno removido]`, com manifesto, SHA-256 do conjunto `1aa4224bd2279682c8242389e7f36a4f54da857e0df7be156705d4b26d55a98c` e regra em `REGRA-GUI-CONGELADA.md`.
2. Bug — Desempenho, lag e erros tem acesso à referência, ao manifesto e ao validador `verificacao-regras/validar_gui_congelada.py` e usa-os em cada auditoria. Sem pedido expresso do o diretor, a GUI sai byte a byte igual; com pedido expresso, só a alteração exata X para Y declarada pode diferir e o resto fica igual. Qualquer outra diferença bloqueia e não publica.
3. Auditoria sem marcador `GUI_CONGELADA_VERIFICACAO` conforme fica bloqueada no portão de regras, verificação P9. Só o o diretor altera ou remove esta regra e só por ordem dele a referência é atualizada.

## Antes do Bug passar ao Lança, reportar ao o diretor — 2026-12-14
1. Em cada publicação, antes de o Bug — Desempenho, lag e erros passar a candidata ao Lança — Publicação, o relatório diz ao o diretor se passou ou não passou, porquê, e enumera adições e diferenças não pedidas, ou declara expressamente 0 com a comparação feita.
2. Com adições ou diferenças não pedidas, não passa e não publica. Marcador obrigatório `PASSAGEM_BUG_LANCA_VERIFICACAO` com veredito, contagens e motivo registado; sem marcador conforme e contagens 0 para publicar, o portão bloqueia na verificação P10.

## Reforço de todas as regras — 2026-12-15 às 02:09 WET

Mensagem integral do o diretor: «Vamos lá concentrar nas regras todas que eu empuxo, ok? Vais reforçar todas as regras que eu que eu impus até agora. Porque vocês estão a começar a fazer merda atrás de merda outra vez,»

1. As regras do o diretor estão sempre em primeiro lugar e só ele as adiciona, muda ou remove; rapidez, ideias e atalhos nunca as passam por cima.
2. Briefs levam a mensagem integral do o diretor, tintim por tintim, sem reformular, resumir nem interpretar; os agentes não recebem mensagens futuras automaticamente, por isso cada nova ordem é passada integralmente.
3. Só o que o o diretor pediu, exatamente como pediu e no sítio que indicou: âmbito fechado, nada além do pedido, nada inventado e nenhuma ordem interpretada como autorização para o que não foi pedido.
4. Pergunta não é ordem: responder e chegar a conclusão com o o diretor antes de implementar.
5. Nenhuma imagem, ícone, modelo ou textura entra no jogo sem aprovação expressa do o diretor sobre a imagem exata; registos internos, folhas guardadas e memórias não são aprovação.
6. Cada candidata parte da base publicada mais recente confirmada no momento de construir e consolida sobre ela; publicar sobre base antiga ou regredir uma frente é erro grave e bloqueia.
7. Novo não interfere com o antigo, GUI congelada da versão 526 só muda na alteração exata pedida, conhecimento acumulado aparece nos resultados com prova aplicada e comparação lado a lado com autorrejeição da versão fraca.
8. Fluxo obrigatório: agente entrega logo ao Bug — Desempenho, lag e erros, auditoria imediata, aprovado e reportado ao o diretor passa logo para a Lança — Publicação, frentes prontas juntam-se em 1 só atualização consolidada, aviso antes de publicar e imediatamente depois de ficar no ar.
9. Antes de responder, lançar brief ou publicar, correr o portão `verificacao-regras/verificar_regras.py` no modo certo sobre a versão final exata; BLOQUEADO significa não enviar, não lançar e não publicar, nem parcialmente, corrigir cada violação e verificar outra vez até APROVADO.
10. Comunicação em português gramaticalmente correto, frases completas, listas numeradas em sequência, números em algarismos, nome e função exata de cada agente, sem repetir as palavras do o diretor e com contagem de tarefas novas e atualizadas depois de cada mensagem dele.
11. Nomenclatura obrigatória: Passe Gratuito e Passe Pago; o outro criador é o filho do o diretor e o agente de publicação é Lança — Publicação.
12. Nenhuma tarefa fecha por compilação, auditoria, mockup ou publicação; só fecha quando o o diretor disser expressamente que está feita, depois da prova ao vivo quando depende do jogo.
13. Reforço executável de 2026-12-15 no portão: agentes completos dos 17, contagem de tarefas nas respostas que lançam trabalho, âmbito fechado e nada além do pedido nos briefs, base publicada mais recente, aprovação expressa de imagens, responsável nomeado, pergunta não é ordem e marcadores de publicação de base, aprovação, compilação, guardada verificada 2 vezes e só o pedido. Modelo em `verificacao-regras/MODELO-BRIEF.md`.
14. Limite honesto: o portão só protege quando é corrido antes da saída sobre a versão final exata; não existe interruptor da plataforma que o imponha sozinho, por isso correr o portão é parte obrigatória de cada resposta, brief e publicação.
