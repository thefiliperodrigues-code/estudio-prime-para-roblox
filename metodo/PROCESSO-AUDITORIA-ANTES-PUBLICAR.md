# Processo obrigatório de auditoria antes de publicar — Estúdio Prime

**Origem:** ordem do o diretor de 2026-12-12, transmitida integralmente:

> “Imagina, ele deveria fazer isto a partir do momento em que a atualização está feita, seja ela qual for, e o o outro criador tem ela, a atualização vai ser, vai ser vai ter que ser corrigida se tiver algum bug, quem é que vai fazer isso? O bug ou seja, o bug existe existe para detetar bugs nas atualizações, ok? Mas ele tem que detetar o bug antes da atualização ser atualizada ou seja esse é o intuito todo certo? Então acho que devíamos começar a fazer as coisas de uma maneira melhor tenta lá perceber isso e fazer as as coisas com ele ou a mecânica do processo de fazer atualizações dentro do estúdio porque ele devia conseguir detetar o o bug antes de o jogo ser atualizado, para eu não estar a jogar com o jogo bugado.”

**Estado:** obrigatório a partir de 2026-12-12 para qualquer atualização do jogo «Foge Se Conseguires», sem exceção para correções urgentes. Só o o diretor pode autorizar uma exceção expressa, e essa exceção fica registada por escrito na auditoria da versão. Nenhum agente pode dispensar este processo por urgência, por quantidade de tarefas em paralelo ou por a versão parecer pequena.

## 1. A ideia em linguagem simples

Até agora, a verificação principal era feita por quem preparava e publicava a versão, e vários erros só apareceram quando o o diretor entrou no jogo. A partir de agora, nenhuma versão chega aos jogadores sem passar primeiro pelas mãos do Bug — Desempenho, lag e erros, que não é o autor da versão e que tem poder real para a bloquear. O Lança — Publicação constrói a versão candidata e guarda-a sem a publicar. O Bug — Desempenho, lag e erros audita exatamente essa versão guardada, com testes repetidos e com invariantes escritos. Só com o veredito escrito «APROVADO» do Bug — Desempenho, lag e erros, com a autorização do o diretor e com o aviso prévio confirmado pelo Kurama — Gerente e coordenador é que o Lança — Publicação pode publicar. Se qualquer teste falhar, se faltar prova ou se a própria ferramenta de teste falhar, o veredito é «BLOQUEADO», a versão não publica, a correção volta ao agente dono e a versão corrigida é auditada outra vez desde o início.

## 2. Papéis de cada agente

1. **Lança — Publicação** constrói o artefacto candidato a partir de uma cópia do projeto, enumera a diferença completa contra a versão anterior, compila todos os scripts, guarda a versão como versão não publicada, regista o número exato devolvido pela plataforma e o resumo criptográfico do artefacto, e entrega o pacote completo ao Bug — Desempenho, lag e erros. O Lança — Publicação não publica antes do veredito do Bug — Desempenho, lag e erros, não publica outra versão diferente da auditada e não tenta publicar outra vez às cegas depois de uma falha.
2. **Bug — Desempenho, lag e erros** é o auditor independente da versão candidata. Ele não corrige o código da versão que está a auditar, porque quem audita não pode ser quem fez, e emite um veredito escrito, «APROVADO» ou «BLOQUEADO», com a lista completa dos testes, dos resultados e das provas em falta. O veredito «BLOQUEADO» impede a publicação, e nenhum outro agente pode passar por cima dele.
3. **Zé — Subgerente** coordena o processo, confirma que o brief da versão traz a ordem integral do o diretor, a lista fechada de ficheiros, as invariantes que não podem partir e a última versão boa, e mantém a fila e o quadro de tarefas atualizados com o estado da auditoria. O Zé — Subgerente não substitui o veredito do Bug — Desempenho, lag e erros nem o transforma num resumo.
4. **Kurama — Gerente e coordenador** informa o o diretor antes de qualquer publicação, indicando a versão, exatamente o que vai entrar e o veredito da auditoria, e só depois dessa confirmação é que o Lança — Publicação pode avançar. Imediatamente depois de a versão ficar no ar, o Kurama informa outra vez o o diretor, sem esconder o aviso num relatório grande.
5. **O agente dono de cada pacote** corrige aquilo que a auditoria bloquear, na sua área, sem tocar em ficheiros fora do âmbito autorizado. Depois da correção, o Lança — Publicação guarda uma versão candidata nova e o Bug — Desempenho, lag e erros repete a auditoria completa, porque uma correção pode partir outra coisa.

## 3. O fluxo obrigatório, passo a passo

1. **Candidata fechada.** O Lança — Publicação fecha a candidata com ordem integral do o diretor, lista exata de ficheiros alterados, diferença completa contra a versão anterior funcional, última versão boa identificada e caminho de reposição preparado.
2. **Guardar sem publicar.** O Lança — Publicação guarda a candidata como versão não publicada e regista o número exato devolvido. A partir deste momento, a candidata está congelada: qualquer alteração de código cria uma candidata nova, com número novo e auditoria nova.
3. **Entrega ao Bug — Desempenho, lag e erros.** O Lança — Publicação entrega ao Bug — Desempenho, lag e erros o número exato da versão guardada, o resumo criptográfico do artefacto, a diferença completa, a ordem integral, as invariantes da versão e os resultados das verificações que já tiver feito. Entregar apenas um resumo, sem a diferença completa, bloqueia a auditoria.
4. **Auditoria independente.** O Bug — Desempenho, lag e erros corre as quatro portas da secção seguinte, sempre contra a versão guardada acabada de criar, nunca contra a última versão publicada nem contra outra versão qualquer.
5. **Veredito escrito.** O Bug — Desempenho, lag e erros escreve o veredito em ficheiro próprio da versão, em `[caminho interno removido]`, com cada teste, cada resultado, cada número medido e cada prova em falta. Sem ficheiro de veredito, não há aprovação.
6. **Publicação condicionada.** O Lança — Publicação só publica a mesma versão guardada e auditada, e apenas quando as três condições estiverem juntas: veredito «APROVADO» do Bug — Desempenho, lag e erros, autorização do o diretor para aquela atualização e confirmação do Kurama — Gerente e coordenador de que o o diretor já foi informado antes da publicação.
7. **Aviso imediato e vigia da primeira entrada.** Imediatamente depois de a versão ficar no ar, o Kurama informa o o diretor. Depois, o Bug — Desempenho, lag e erros lê o DataStore de diagnóstico do primeiro servidor novo e confirma as invariantes de entrada descritas na secção seis. Esta vigia é uma rede de segurança, nunca um substituto da auditoria anterior.

## 4. As quatro portas da auditoria

### Porta um — diferença, compilação e propriedades proibidas

1. A lista de ficheiros alterados tem de ser exatamente os ficheiros autorizados, a etiqueta de versão e o nome do projeto. Um ficheiro a mais, mesmo que pareça inofensivo, bloqueia a publicação.
2. Todos os scripts alterados compilam, e nenhum script fica perto do limite de duzentos locais da linguagem: acima de cento e oitenta locais por função, a publicação fica bloqueada até o script ser dividido.
3. Nenhum script normal do jogo pode escrever propriedades que a plataforma só deixa escrever a extensões ou à via de publicação, como aconteceu com a propriedade que interrompeu a construção do lobby e fez desaparecer a fonte e as árvores. O Bug — Desempenho, lag e erros procura essas escritas na diferença completa e bloqueia a versão se encontrar alguma fora de uma guarda que impeça o erro de interromper a construção.
4. Nenhum segredo, nenhuma chave e nenhum valor inventado de preço, de percentagem ou de recompensa pode entrar na candidata. Encontrar qualquer um destes bloqueia a publicação.
5. As aprovações anteriores do o diretor são invariantes: uma correção que apague, esconda ou enfraqueça um efeito aprovado é uma regressão e bloqueia a publicação, mesmo que corrija outra coisa.

### Porta dois — execução contra a versão guardada exata

1. A verificação automática corre contra o número exato da versão guardada, duas vezes, e tem de terminar com zero verificações falsas nas duas corridas. Uma só corrida não chega, porque há falhas intermitentes que só aparecem em algumas entradas, como a cintura dentro do chão.
2. O manifesto de construção completa tem de bater certo por contagem e por presença: fonte no centro do lobby, árvores, estátuas, loja, placares, pódios, base de jogar, chão, paredes e ponto de nascimento presentes e nos lugares esperados. Um lobby que existe mas está sem fonte ou sem árvores é uma construção parcial e bloqueia a publicação.
3. Os remotos, os manipuladores e os donos únicos de cada sistema têm de estar prontos e sem duplicados: uma só interface principal, um só dono da música, um só dono de cada estado. Um sistema duplicado ou escondido que possa voltar bloqueia a publicação.
4. O caminho de entrada prova-se por ordem: chão e ponto de nascimento prontos antes de a personagem ser libertada, raiz da personagem não ancorada, velocidade e salto repostos depois do carregamento e barra de carregamento a avançar com marcos reais, sem ficar presa.
5. As invariantes acopladas verificam-se sempre juntas, nunca um lado sozinho: o impulso move a personagem e mostra os fantasmas; o botão existe, pode ser clicado e resgata a recompensa; o modelo carrega, fica virado para o centro e fica na escala certa; o delineado muda de cor no instante em que o papel muda. Verificar apenas a existência do código não prova nada.

### Porta três — nascimento repetido e invariantes do corpo

Esta porta existe por causa do erro da cintura dentro do chão, que não acontece em todas as entradas e que por isso escapou a verificações de uma só corrida.

1. O Bug — Desempenho, lag e erros simula nascimentos repetidos da personagem, pelo menos trinta nascimentos seguidos na verificação automática, incluindo nascimento inicial, renascimento depois de morte, nascimento com o sinal de personagem nova disparado duas vezes seguidas e regresso ao lobby depois de uma ronda.
2. Em cada nascimento simulado, as invariantes do corpo têm de se cumprir todas juntas: a altura da cintura deriva do comprimento real da perna e nunca nasce a zero nem parcial; a raiz da personagem assenta à altura certa sobre o chão, sem afundar até aos joelhos; o estado do humanoide sai de queda livre e entra em corrida ou em repouso sobre chão sólido; a velocidade de andar e a altura do salto ficam nos valores decididos pelo o diretor; e nenhum vigia de correção fica a lutar contra o controlador em ciclo.
3. A guarda do cliente que repõe a altura da cintura tem de existir no código da candidata, com limiar escrito e com reposição a partir do comprimento da perna, e a reescrita do servidor que força a replicação tem de estar presente e ser idempotente, ou seja, repeti-la não pode partir nada.
4. Se um único nascimento dos trinta falhar qualquer invariante, o veredito é «BLOQUEADO». Não existe aprovação por maioria, porque o o diretor só precisa de entrar uma vez na entrada má para jogar com o jogo bugado.

### Porta quatro — DataStore, desempenho e orçamento

1. Antes de aprovar, o Bug — Desempenho, lag e erros lê o DataStore de diagnóstico, nas chaves de telemetria total e de último arranque, e regista a etiqueta de versão, os erros recentes e as invariantes de entrada dos servidores atuais. Estes dados são prova da versão que está no ar, nunca prova da candidata, e o relatório da auditoria tem de dizer isso expressamente, para ninguém confundir evidência antiga com evidência nova.
2. A candidata tem de escrever a etiqueta interna de versão correta no diagnóstico, para a primeira entrada depois da publicação ser identificável sem dúvidas. Etiqueta errada ou antiga bloqueia a publicação, porque sem ela não se sabe que servidor está em que versão.
3. Nenhum campo do perfil guardado dos jogadores pode mudar de nome, desaparecer ou mudar de significado sem ordem expressa do o diretor. A auditoria compara os campos lidos e escritos na diferença e bloqueia qualquer perda silenciosa de progresso.
4. O desempenho tem orçamento escrito por versão: nenhum ciclo novo por fotograma sem custo medido, nenhum emissor de partículas sem orçamento, nenhuma consulta espacial repetida sem limite e nenhuma escrita em DataStore por evento frequente sem agrupamento. Ultrapassar o orçamento, ou não ter orçamento escrito, bloqueia a publicação.
5. Os limiares de alerta da versão ficam escritos antes da publicação, com aquilo que cada limiar desencadeia, que é parar e reportar ao Kurama — Gerente e coordenador e ao o diretor com números. Nenhum limiar desencadeia uma reposição automática contra as regras do o diretor.

## 5. Bloqueio, correção e nova auditoria

1. Qualquer teste falhado, qualquer prova em falta, qualquer ferramenta de teste que falhe ou qualquer dúvida razoável sobre um ato da publicação produz o veredito «BLOQUEADO». A auditoria falha fechada: na dúvida, não publica.
2. Com o veredito «BLOQUEADO», o Lança — Publicação não publica, o Kurama — Gerente e coordenador informa o o diretor do bloqueio e da causa, e a correção volta ao agente dono da área. Não se publicam remendos seguidos com a versão má no ar.
3. Depois da correção, guarda-se uma candidata nova e o Bug — Desempenho, lag e erros repete as quatro portas completas. Não existe auditoria parcial só da parte corrigida, porque a correção pode partir outra coisa, como já aconteceu quando arranjar o movimento fez desaparecer os fantasmas do impulso.
4. A regra de reposição do o diretor continua intacta: se ele não conseguir entrar ou usar o jogo de todo, a primeira publicação seguinte é a reposição exata da versão anterior funcional e o diagnóstico faz-se depois, em segundo plano; se ele conseguir entrar e fazer várias coisas, emendam-se apenas os pontos partidos, sem reposição.

## 6. Vigia da primeira entrada depois de publicar

1. A auditoria anterior reduz muito o risco, mas há comportamentos que só existem com um cliente real ligado, como a replicação da altura da cintura para a PlayStation ou para o telemóvel do o diretor. Fingir que a verificação automática prova esses comportamentos foi parte do erro anterior, e por isso este processo diz a verdade sobre o limite da prova.
2. Por essa razão, depois de cada publicação o Bug — Desempenho, lag e erros lê o DataStore de diagnóstico do primeiro servidor novo e confirma, com números, a etiqueta de versão, a altura da cintura no cliente, a altura da raiz, o estado do humanoide, a velocidade, o salto, os erros novos e os fotogramas por segundo e o ping.
3. Se alguma invariante de entrada estiver partida nesse primeiro servidor, o Bug — Desempenho, lag e erros avisa imediatamente o Kurama — Gerente e coordenador, que informa logo o o diretor, e aplica-se a regra de reposição ou de emenda conforme o o diretor consiga ou não entrar e usar o jogo.
4. A tarefa continua aberta no quadro até ao OK do o diretor ao vivo. Nem a auditoria aprovada, nem a vigia do DataStore, nem o relatório do Lança — Publicação fecham uma tarefa: quem decide a jogabilidade é o teste do o diretor, com fotografia ou com vídeo.

## 7. Registo obrigatório de cada auditoria

Cada auditoria fica registada em `[caminho interno removido]` com a ordem integral do o diretor, o número exato da versão guardada, o resumo criptográfico do artefacto, a lista de ficheiros da diferença, o resultado de cada uma das quatro portas com os números medidos, o veredito, as provas em falta e aquilo que continua por provar ao vivo. A fila do Lança — Publicação regista o estado da auditoria de cada pacote, e o quadro de tarefas só mostra uma versão como publicada depois de o veredito «APROVADO», da autorização do o diretor e do aviso prévio estarem todos registados.

## 8. Quem deteta, quem explica, quem corrige e quem verifica — 2026-12-12

Ordem integral do o diretor: “Mas, imagina, o bug devia detectar os bugs. Explicar porque é que eles existem e porque é que eles estão a causar o bug. E quem deveria fazer, a correção seria a pessoa o agente indicado à área. Eu acho. E o bug ensinava ou explicava, sei lá.”

1. **O Bug — Desempenho, lag e erros deteta e diagnostica.** Em cada bloqueio, ele identifica o erro exato, explica porque é que esse erro existe, explica o mecanismo pelo qual ele causa o sintoma no jogo e mede o impacto com números, indicando a versão guardada, os ficheiros e as linhas envolvidos, a invariante partida e a prova recolhida. Um bloqueio sem causa, sem mecanismo e sem impacto não está completo e não pode ser entregue como diagnóstico.
2. **O Bug — Desempenho, lag e erros ensina o agente da área.** A explicação é entregue ao agente indicado para essa área, com o comportamento correto esperado, a razão pela qual a forma atual falha e aquilo que a correção tem de provar. Ensinar não é corrigir por ele: o Bug — Desempenho, lag e erros não escreve a correção do código que está a auditar, porque quem audita tem de continuar independente de quem fez.
3. **O agente indicado para a área corrige.** A correção pertence sempre ao dono da área do erro, por exemplo movimento ao Carlo — Movimento e animação, interface à Diva — Interface/GUI, modelos ao Jeff — Modelos, decoração à Luna — Decoração e posicionamento, lógica ao Nico — Lógica do jogo, efeitos à Glow — Efeitos Visuais, iluminação e céu, imagem à Icon — Imagem, bots ao Bote — Bots, som ao DJ — Som e música e loja ao Dólar — Loja e monetização. Esse agente corrige apenas os ficheiros e as linhas da sua tarefa, sem tocar no que já está aprovado.
4. **O Lança — Publicação guarda uma candidata nova.** Depois da correção, nenhuma alteração entra na candidata bloqueada: o Lança — Publicação guarda uma versão candidata nova, com número novo, e entrega-a ao Bug — Desempenho, lag e erros com a diferença completa e as invariantes.
5. **O Bug — Desempenho, lag e erros verifica a nova candidata.** Ele repete as 4 portas completas, confirma que a causa diagnosticada desapareceu e que nenhuma invariante vizinha partiu, e emite um veredito escrito novo. Só com veredito «APROVADO», autorização aplicável do o diretor e aviso prévio confirmado é que a mesma versão auditada pode ser publicada, com aviso imediato depois de ficar no ar e números escritos em algarismos.
6. **A aprendizagem fica registada.** A causa, o mecanismo, a correção e a prova entram no conhecimento ativo do agente da área e no conhecimento partilhado quando forem relevantes para outros agentes, para o mesmo erro não voltar a ser cometido nem voltar a ser bloqueado por desconhecimento.


## Regra obrigatória de clones máximos na auditoria do Bug — 2026-12-12

Ordem integral do o diretor: «Isto tem que ser uma uma coisa obrigatória. Para ele criar o máximo de agentes possíveis para que a auditoria dure o menos tempo possível. Ok? Sem cometer erros, não é??»

1. Em cada auditoria, o Bug — Desempenho, lag e erros tem de criar o máximo de clones úteis e independentes que o trabalho permita, dividindo as 4 portas, as fatias, os ficheiros, as invariantes e as provas por clones em paralelo, para a auditoria durar o menos tempo possível.
2. Máximo não significa clones duplicados sem função. Cada clone recebe uma parte fechada, independente e verificável, com a ordem integral, a versão guardada exata, a diferença completa aplicável, as invariantes e a prova que tem de entregar.
3. A velocidade nunca reduz a auditoria. Continuam obrigatórias as 4 portas completas, a verificação 2 vezes contra a versão guardada exata, pelo menos 30 nascimentos simulados quando aplicável, o manifesto completo, a etiqueta correta, a proteção do perfil, o orçamento de desempenho e o veredito escrito «APROVADO» ou «BLOQUEADO».
4. Nenhum clone pode aprovar a própria parte sem prova, declarar uma prova que não correu, contornar HTTP 429, auditar outra versão, corrigir o código que está a auditar ou transformar falta de prova em aprovação. Qualquer falha, contradição entre clones ou prova em falta mantém o veredito «BLOQUEADO».
5. O Bug — Desempenho, lag e erros principal recolhe os resultados de todos os clones, confirma que nenhuma parte ficou por auditar, resolve contradições com nova prova e só emite o veredito final depois de as 4 portas estarem completas e coerentes.
6. Se o limite real de clones, uma dependência sequencial ou um limite da plataforma impedir mais paralelismo, o Bug — Desempenho, lag e erros regista esse limite com números no relatório, sem inventar uma duração nem prometer um prazo que não possa provar.
7. Esta regra fica ativa no conhecimento de todos os agentes. Quem entregar uma candidata tem de a preparar em partes auditáveis em paralelo e não pode obrigar o Bug — Desempenho, lag e erros a auditar tudo sozinho nem em sequência quando o trabalho puder ser dividido sem erros.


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


## Verificação obrigatória anti-duplicação de camadas — chão do lobby da 4.8, 2026-12-13

Mensagem integral do o diretor: «E o jogo está com bugs. O chão está bugado, está tipo, deve ter dois layers um em cima do outro. Ela simplesmente construiu não tirou o que lá estava acho eu Entretanto tens que falar com o bug para rever para entender porque é que não esse bug lhe passou ao lado»

1. Na versão 4.8 publicada, versão Roblox 209, o lobby ficou com 2 camadas de chão visíveis e opacas com o topo exatamente no mesmo plano, em Y igual a 0: 1 peça antiga `ChaoLobby` de 300 por 1 por 300 studs e 100 quadrados novos `ChaoQuadriculadoV7` de 30 por 0,22 por 30 studs, sobrepostos em 90000 studs quadrados, com z-fighting em todo o lobby. A auditoria das 4 portas aprovou porque o manifesto esperava ao mesmo tempo as 100 peças novas e a peça antiga visível, e contava presença por nome sem contar camadas, topos Y nem transparência.
2. A partir de agora, a porta 2 inclui obrigatoriamente a verificação de exatamente 1 camada de chão visível no lobby, com contagem de peças por camada, tamanho, centro Y, topo Y, transparência, colisão e área visível de cada camada. A área visível e opaca com topo no plano de andamento tem de ser igual à área jogável do lobby, que são 90000 studs quadrados, e nunca o dobro.
3. Qualquer par de superfícies opacas e visíveis com topos a menos de 0,05 studs um do outro e com sobreposição no plano X e Z bloqueia a candidata, porque é z-fighting garantido. Esta regra vale para chão, paredes, tetos, painéis e qualquer superfície grande substituída, e não só para o lobby.
4. Em qualquer substituição visual, o agente da área tem de provar a saída do substituído, que pode ser destruição, transparência igual a 1, descida para fora do plano ou saída da área. Acrescentar o novo sem provar a saída do antigo bloqueia a candidata na porta 1, na leitura da diferença, e outra vez na porta 2, na execução.
5. O manifesto declara sempre o estado final pretendido, com 1 camada visível, e nunca a soma do antigo com o novo. Um manifesto que espera o antigo e o novo visíveis ao mesmo tempo é, por si só, motivo de bloqueio, mesmo que todas as contagens batam certo.
6. O código executável desta verificação está em `[caminho interno removido]` e o diagnóstico completo está em `[caminho interno removido]`.

## Invariante do símbolo do Robux — 2026-12-13
Mensagem integral do o diretor: «Entretanto, quero que a partir de agora, tudo o que seja comprado a Robux dentro do jogo, tenha o símbolo do Robux. É o nosso símbolo do Robux. Ok?»
1. Na porta 1, o Bug — Desempenho, lag e erros enumera todas as superfícies de compra a Robux da candidata guardada exata, confirma o símbolo aprovado [identificador removido] em cada superfície e confirma 0 ocorrências do asset rejeitado [identificador removido] no código.
2. A auditoria contém `SIMBOLO_ROBUX_VERIFICACAO superficies=<número> asset=[identificador removido] rejeitado=0`; faltar 1 símbolo ou faltar o marcador produz BLOQUEADO.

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

## Fluxo obrigatório concluído → Bug — Desempenho, lag e erros → Lança — Publicação → 1 atualização — 2026-12-13 às 18:39 WET

Mensagem integral do o diretor: «Isto via ser sempre porque foi o que a gente já tinha falado. Tu mandas a tudo o que está feito para o bug fazer a auditoria e assim que a auditoria está feita é mandada para o o outro criador e o o outro criador começa a trabalhar se tiver mais que uma coisa feitas ele vai juntar tudo numa atualização e é assim que deveria fazer sempre Pelo, não tenho que ficar à espera, a gente já teve esta conversa, porque é que isto não é feito?»

1. A auditoria começa no momento em que o trabalho fica concluído: o agente dono entrega logo ao Bug — Desempenho, lag e erros a ordem integral, a diferença fechada, a prova local, as invariantes e o conhecimento acumulado com prova aplicada. Nenhum pacote concluído espera por acumulação, por nova ordem ou por lembrete do o diretor.
2. O Bug — Desempenho, lag e erros audita logo com clones em paralelo. Veredito BLOQUEADO volta logo ao agente dono com causa e correção exigida; veredito APROVADO passa logo para o Lança — Publicação.
3. O Lança — Publicação começa logo. Havendo mais do que 1 pacote aprovado, junta todos os pacotes prontos numa só candidata consolidada sobre a publicada mais recente e faz 1 só guarda Saved. Frentes individuais não guardam nem verificam contra a plataforma em separado.
4. O Bug — Desempenho, lag e erros audita a candidata consolidada guardada exata nas 4 portas, com 2 corridas de verificação, 0 provas falsas e o marcador `FLUXO_BUG_LANCA_VERIFICACAO frentes=<número> candidatas=1 publicacoes=1 falhas=0`. Sem esse marcador, o veredito não pode ser APROVADO para publicação.
5. Depois do veredito final APROVADO e com autorização aplicável em vigor, saem o aviso antes, a publicação do mesmo artefacto sem reconstrução e o aviso imediatamente depois. Frente bloqueada e separável fica fora com razão registada e não atrasa o resto.
6. A causa registada do incumprimento anterior é fragmentação da execução: briefs paralelos com candidatas separadas, bases antigas, pedidos duplicados à plataforma, regressões e erro 429, apesar de a regra já estar escrita. A prevenção é entrada única, consolidação obrigatória, estados registados no quadro e bloqueio executável no portão de regras.

## Porta do conhecimento aplicado — 2026-12-14

Antes de APROVADO, Bug — Desempenho, lag e erros exige relatório validado por `verificacao-regras/validar_conhecimento_aplicado.py`, com referência, critérios verificáveis, resultado, comparação lado a lado, diferenças encontradas, refações feitas e prova observável. Em frentes visuais exige ainda referência e resultado em imagens comparáveis, antes/depois quando existir versão anterior e coordenadas do código/runtime quando aplicável. Qualquer elemento em falta, comparação vaga ou primeira versão fraca sem refação produz BLOQUEADO.

Reforço automático de 2026-12-14: a porta do conhecimento aplicado corre sem o o diretor repetir a regra. O validador bloqueia relatório visual sem critérios de luz, cor/material/textura, escala e desempenho, sem comparação numerada, sem refação ou sem referência, antes e depois distintos. No Alvo Noturno, a auditoria lê o relatório atual declarado e o publicador corre validador e auditoria antes de Saved; falha em qualquer um impede guardar e publicar.

## Novo não interfere com o antigo — regressão bloqueia antes de publicar — 2026-12-14

Mensagem integral do o diretor: «Imagine tudo que vocês estão a fazer cada mudança está a criar erros novos isso gera uma regra que não havia metes o novo não tocas no velho ou seja tudo o que entra novo não pode interferir com o antigo o jogo está a passar pelo pelo bug antes pela vistoria do bug auditoria, desculpa antes de ser publicado..»

1. Mete-se o novo sem tocar no velho: comportamento antigo aprovado continua igual, salvo alteração exata ordenada e declarada no âmbito fechado.
2. Funcionalidade nova entra em script, módulo ou camada separada e apagável sempre que possível; toque em ficheiro antigo é enumerado linha a linha, justificado e protegido por invariantes antigas.
3. Cada candidata declara base publicada exata, ficheiros alterados, invariantes antigas, comparação antes depois, regressões procuradas, isolamento, prova e decisão, no modelo `MODELO-NAO-INTERFERENCIA.md`, validado por `verificacao-regras/validar_nao_interferencia.py`.
4. Verificação cumulativa corre 2 vezes contra a guardada exata, com 0 falhas e 0 interferências; provas antigas não são apagadas para fazer a candidata passar e adaptações são declaradas.
5. Bug — Desempenho, lag e erros faz vistoria e auditoria antes de publicar e bloqueia qualquer regressão, interferência, prova em falta, base antiga ou aprovação anterior apagada, escondida ou enfraquecida.
6. Auditoria final contém `REGRESSAO_VERIFICACAO base=<número> invariantes=<número> corridas=2 falhas=0 interferencias=0`; sem marcador conforme, o portão de regras bloqueia a publicação.
7. Depois de corrigir, guarda-se candidata nova e repetem-se as 4 portas completas, sem auditoria parcial. Protocolo completo em `REGRA-NAO-INTERFERENCIA-REGRESSAO.md`. Só o o diretor altera ou remove esta regra.


## GUI completa congelada — referência obrigatória em cada auditoria — 2026-12-14

Mensagem integral do o diretor: «Ok, agora guarda este fecheiro da GUI, seja toda a GUI, desde a lobby, a mochila, loja, passes, configurações, guarda este fecheiro, e até a não ser que eu peça alteração nada pode sair diferente do que está, para publicação. O bug tem que ter esta esta informação na auditoria e imagina tudo o que sair diferente disto que não seja pedido por mim não pode passar ok?»

1. Referência guardada da versão publicada 526 em `[caminho interno removido]`, só de leitura, com manifesto e SHA-256 em `MANIFESTO-GUI-CONGELADA.json` e regra completa em `REGRA-GUI-CONGELADA.md`. Ficheiros: TagGUI com toda a GUI do lobby, Mochila, Loja, Passe, Configurações, Menu, Auras, Missões, Diário, AFK, votação e GUI da ronda; TagLoading; TagTraducoes; TagLetras. SHA-256 do conjunto: `1aa4224bd2279682c8242389e7f36a4f54da857e0df7be156705d4b26d55a98c`.
2. O Bug — Desempenho, lag e erros tem acesso direto à referência, ao manifesto e ao validador `[caminho interno removido]`, e corre o validador contra a árvore exata da candidata guardada em cada auditoria, antes de qualquer veredito APROVADO.
3. Sem ordem expressa do o diretor para alteração concreta da GUI, os 4 ficheiros têm de estar byte a byte iguais à referência. Com ordem expressa, só a alteração exata X para Y declarada na autorização pode diferir; o validador reconstrói o esperado a partir da referência e todo o resto tem de continuar byte a byte igual. Qualquer outra diferença, ficheiro em falta, autorização incompleta ou erro produz BLOQUEADO e não publica.
4. Cada auditoria contém o marcador `GUI_CONGELADA_VERIFICACAO versao=526 ficheiros=4 iguais=<n> diferentes_autorizados=<n> diferentes_nao_autorizados=0 falhas=0 sha256=1aa4224bd2279682c8242389e7f36a4f54da857e0df7be156705d4b26d55a98c`. Sem marcador conforme, o portão de regras bloqueia a publicação na verificação P9.
5. A referência só é atualizada por nova ordem do o diretor para guardar a nova GUI depois de alteração pedida, publicada e confirmada. Só o o diretor altera ou remove esta regra.

## Relatório ao o diretor antes da passagem do Bug para o Lança — 2026-12-14

1. Antes de o Bug — Desempenho, lag e erros passar qualquer candidata ao Lança — Publicação, o relatório de auditoria tem de trazer, para o o diretor, o veredito passou ou não passou, o porquê com causa e números, e a enumeração completa das adições e diferenças não pedidas encontradas nessa publicação, incluindo diferenças na GUI congelada.
2. Se não houver adições nem diferenças não pedidas, o relatório diz expressamente 0 e enumera que foi comparado contra a base publicada exata e contra a GUI congelada da versão 526. Silêncio sobre adições não pedidas conta como prova em falta e bloqueia.
3. Se houver 1 ou mais adições ou diferenças não pedidas, o veredito é BLOQUEADO, a candidata não passa ao Lança — Publicação e não publica, até a parte não pedida sair ou o o diretor a pedir expressamente.
4. Cada auditoria contém o marcador `PASSAGEM_BUG_LANCA_VERIFICACAO veredito=<APROVADO|BLOQUEADO> adicoes_nao_pedidas=<n> diferencas_nao_pedidas=<n> motivo_registado=1`, coerente com o veredito final. Para publicar, só passa com veredito APROVADO, adições não pedidas igual a 0 e diferenças não pedidas igual a 0; sem marcador conforme, o portão de regras bloqueia na verificação P10.
