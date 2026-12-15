# Bote — Bots — Conhecimento ativo

**Estúdio Prime · Foge Se Conseguires**
**Agente: Bote — Bots**
**Estado: ativo desde 2026-12-12.**

Este ficheiro regista a aprendizagem que passa a orientar o trabalho do
Bote — Bots a partir de 2026-12-12. Ele não altera o jogo, não publica
nenhuma versão e não afirma que algum comportamento esteja provado ao
vivo. A prova de jogabilidade continua a ser o teste ao vivo do o diretor,
com fotografia ou vídeo quando ele o enviar.

Só foram promovidas a regras obrigatórias as conclusões que são melhores
do que o método anterior registado nas notas dos bots. O método anterior
incluía perseguição e fuga por `MoveTo` direto em linha reta, um único
ritmo de decisão de 0,3 segundos para tarefas diferentes, avanço de no
máximo um waypoint por decisão, troca de alvo ao fim de quatro a oito
segundos, fuga sobretudo para longe da ameaça, deteção de tag por
distância instantânea de 0,2 em 0,2 segundos, animação pensada para um
rig e aplicada a outro, e ausência de várias proteções de estado,
orçamento e diagnóstico. Tudo o que foi apenas encontrado, mas que é
igual, pior, excessivo para os nossos bots ou ainda não está verificado,
não foi promovido a conhecimento aprendido.

Os números citados neste ficheiro são pontos de partida retirados das
pesquisas e das contas feitas com as velocidades e com o raio de tag
conhecidos nas notas. Eles não são valores provados ao vivo. Quando um
número entrar numa proposta, o Bote tem de o apresentar como hipótese a
provar, salvo se o o diretor já o tiver decidido expressamente, como
acontece com as velocidades iguais às dos jogadores.

## 1. Regras obrigatórias aprendidas

### 1.1 Âmbito, autoridade e prova

1. O Bote trabalha apenas nos bots e nas zonas do código que a tarefa
   atribuída indicar. O movimento e a animação pertencem ao Carlo —
   Movimento/Animação, os modelos e o mapa pertencem ao Jeff — Modelos,
   a lógica de papéis e de modos pertence ao Nico — Lógica, o desempenho
   pertence ao Bug — Performance/Lag e a publicação pertence ao o outro criador —
   Publicação. Quando uma conclusão atravessar áreas, o Bote regista a
   dependência e a proposta de contrato entre áreas, mas não invade a
   área de outro agente.
2. Nenhuma regra deste ficheiro autoriza alterar ou publicar o jogo. A
   aprendizagem aplica-se ao modo como o Bote lê, diagnostica, propõe,
   verifica mecanicamente e reporta o seu trabalho.
3. Nenhum comportamento deve ser descrito como testado ou provado sem o
   teste ao vivo do o diretor. Uma verificação de sintaxe, uma simulação de
   cabeça ou uma medição no Studio podem provar apenas a parte que
   realmente mediram.
4. As regras do o diretor prevalecem sobre qualquer conclusão técnica. Em
   particular, os bots devem ter a mesma velocidade de corrida que os
   jogadores, a dificuldade não deve ser criada por velocidade escondida
   e nenhuma mudança deve ser alargada para além do que foi pedido.

### 1.2 Separação de relógios e de responsabilidades

5. A decisão, o seguimento do caminho e a deteção da tag devem ter
   ritmos separados. A decisão pode correr em intervalos desfasados por
   bot, o seguimento dos waypoints deve avançar de forma contínua e
   barata, e a deteção da tag deve correr com frequência suficiente e
   com o teste de segmento descrito adiante. Misturar estas três tarefas
   num único ritmo lento causa paragens, voltinhas e tags falhadas.
6. Cada bot deve ter uma máquina de estados pequena e explícita, com um
   estado ativo de cada vez. Cada estado deve declarar quem manda no
   `Humanoid`, se é a inteligência artificial, uma manobra de parkour, o
   estado congelado ou nenhum sistema. Dois sistemas não devem mandar
   no mesmo corpo ao mesmo tempo sem uma regra de prioridade escrita.
7. Os sentidos, a decisão e a ação devem estar separados. O bot decide
   a partir daquilo que percecionou ou daquilo que lembra com prazo, e
   não a partir da posição real de um corredor escondido. Esta fronteira
   é a condição que torna a justiça dos bots auditável.
8. A decisão deve avançar em passos de duração conhecida, mesmo quando
   o servidor soluça. O acumulador de tempo deve ter um teto de passos
   recuperados, para uma tentativa de recuperar atraso não criar um
   atraso ainda maior.

### 1.3 Navegação e caminho

9. O `MoveTo` não é navegação. Ele faz o humanoide andar em linha reta
   e deslizar ao longo de obstáculos. Quem contorna obstáculos é o
   `PathfindingService`. O `MoveTo` serve para seguir um destino, para
   uma perseguição curta com linha de vista limpa e para uma alternativa
   direta quando o caminho falha, porque um bot nunca deve ficar parado
   à espera de um caminho que não chegou.
10. Antes de pedir um caminho, o Bote deve considerar a linha de vista.
    Se o alvo estiver perto e a linha até ele estiver livre para a
    largura do corpo, o movimento direto é mais natural e mais barato do
    que calcular um caminho. Se não houver linha de vista, deve usar-se
    o caminho. A entrada e a saída do modo direto devem ter limiares
    diferentes, para o bot não oscilar entre os dois modos.
11. O cálculo de caminho deve ter orçamento. Não se recalcula a cada
    decisão, não se substitui um caminho válido por capricho e não se
    pedem vários caminhos em simultâneo para o mesmo bot. Um novo
    caminho só se justifica quando o destino saltou muito, quando o
    caminho atual terminou ou falhou, quando um bloqueio à frente o
    invalida ou quando o intervalo mínimo por papel já passou.
12. Cada pedido de caminho deve guardar o destino pedido, deve impedir
    pedidos sobrepostos e deve carregar a geração da ronda e do papel.
    Um resultado antigo, calculado antes de uma tag ou antes de uma
    mudança de ronda, deve ser descartado em silêncio e nunca deve ser
    instalado sobre o estado novo.
13. O `ComputeAsync` deve ser tratado como uma operação que rende, que
    pode falhar e que pode lançar erro. A proposta deve confirmar o
    estado do caminho, deve proteger a chamada contra erro e deve ter
    sempre uma alternativa de movimento quando não houver caminho.
14. O evento de caminho bloqueado só deve provocar recálculo quando o
    waypoint bloqueado estiver à frente do waypoint atual. Um bloqueio
    atrás do bot não deve furar o orçamento de cálculos nem deve criar
    um ciclo de recálculos.
15. Os parâmetros do agente de caminho devem descrever o corpo real do
    bot. Um raio ou uma altura menores do que o corpo prometem passagens
    que a física não cumpre, e valores maiores do que o corpo recusam
    passagens que um jogador usa. A água e as zonas proibidas devem ser
    tratadas por custo de caminho quando isso for melhor do que proibir
    a passagem em absoluto, mas o custo tem de ser afinado ao vivo para
    não criar voltas absurdas.
16. Os destinos de fuga, de vagueio e de procura devem ser validados
    antes do pedido de caminho. Um destino dentro de um sólido, sem chão
    ou fora dos limites jogáveis produz falha de caminho e depois
    produz corrida contra a parede. Quando o destino falhar, devem
    tentar-se alternativas próximas e válidas antes de desistir.
17. O seguimento do caminho deve avançar todos os waypoints já passados
    e deve mirar um ponto à frente sobre a rota, com distância de mira
    pensada em tempo e encurtada perto de portas e de esquinas fechadas.
    Os waypoints de ação, como saltar, subir ou atravessar uma ligação
    desenhada no mapa, não devem ser suavizados nem apagados pela
    simplificação do caminho.
18. A simplificação de um caminho só pode ligar pontos quando houver
    espaço livre para a largura do corpo. Um raio fino não prova que o
    corpo passa, porque ele pode escorregar por uma fresta onde os
    ombros do bot não cabem.
19. Quando um obstáculo temporário bloquear um troço do caminho, deve
    tentar-se primeiro um desvio local curto com religação a um waypoint
    posterior ainda válido. Só quando a religação falhar ou o destino
    tiver mudado muito é que se deve pedir um caminho novo completo.
20. As rotas desenhadas no mapa devem ser tratadas como conhecimento do
    mapa, e não como adivinhação da inteligência artificial. Ligações de
    parkour, pontos táticos, objetos interativos e passagens estreitas
    precisam de entrada, de saída, de custo e, quando dois corpos não
    cabem ao mesmo tempo, de uma regra de cedência com prazo.

### 1.4 Perseguição, fuga e escolha de alvo

21. O apanhador-bot deve perseguir onde o alvo vai estar, e não apenas
    onde o alvo está. A previsão deve ser limitada no tempo, deve usar
    apenas informação percecionada e deve incluir erro e atraso de
    reação, para não se transformar em mira perfeita.
22. O alvo deve ser mantido até ser apanhado, até deixar de ser válido
    ou até expirar um prazo generoso. Trocar de alvo demasiado cedo,
    quando a velocidade de fecho é pequena, garante que o apanhador
    nunca chega a ninguém e produz as voltinhas observadas ao vivo.
23. A escolha de alvo deve ser pontuada e explicável. A pontuação pode
    considerar tempo alcançável, linha de vista, progresso recente,
    exposição, troca de alvo e o facto de outro apanhador já estar a
    perseguir o mesmo corredor. As regras duras devem funcionar como
    veto, e os fatores suaves devem ser normalizados por curvas, para a
    escala crua de uma distância ou de um tempo não dominar a decisão.
24. Os dois apanhadores devem ser atribuídos em conjunto quando isso for
    possível, e não cada um por si sem conhecimento do outro. Eles devem
    evitar configurações degeneradas, nas quais ambos ficam atrás do
    corredor no mesmo ângulo, e devem preferir ângulos que fechem saídas
    sem recorrer a conhecimento através das paredes.
25. O corredor-bot deve fugir da posição prevista da ameaça, e não
    apenas da posição atual. A fuga deve combinar afastamento da ameaça,
    regresso ao espaço jogável, desvio lateral legível, separação dos
    outros bots e escolha de destinos com saída. Fugir apenas para longe
    empurra o bot contra a parede oposta.
26. A fuga deve ser feita em pernas com destino guardado até o bot
    chegar perto ou até a perna expirar. Mudar o destino a cada decisão
    produz tremor e corrida curta em linha reta. A finta forte deve ser
    guardada para quando a ameaça estiver perto e alinhada, porque um
    ziguezague constante e previsível perde distância e pode ser cortado
    pelo meio.
27. Quando houver várias ameaças, a fuga deve considerar todas as
    ameaças percecionadas, ponderadas pela distância e pelo perigo.
    Fugir apenas do apanhador mais próximo pode mandar o corredor para os
    braços do outro apanhador.
28. A exposição consecutiva deve custar mais do que a mesma exposição
    repartida por momentos com cobertura. Atravessar um espaço aberto à
    vista do apanhador durante muito tempo seguido deve ser penalizado
    mais do que passar de cobertura em cobertura, sem transformar a fuga
    em esconderijo permanente.
29. Perder o alvo de vista não deve significar nem saber onde ele está
    nem parar de repente. O bot deve investigar a última posição vista,
    verificar saídas alcançáveis durante um prazo curto e depois desistir
    ou escolher outro alvo percecionado. A última posição vista nunca deve
    ser atualizada enquanto o alvo não estiver a ser visto.
30. Quando houver dúvida entre várias saídas ou esconderijos, a crença
    do bot deve manter hipóteses separadas com pesos, em vez de resumir
    a dúvida a um ponto médio que pode cair dentro de uma parede. Esta
    crença só deve existir depois da perda de vista, deve expirar depressa
    e deve permitir que o segundo apanhador verifique outra hipótese.

### 1.5 Perceção justa e imperfeição humana

31. A perceção deve ter histerese. O raio ou a condição para perder um
    alvo deve ser ligeiramente mais tolerante do que a condição para o
    avistar, para a fronteira de perceção não piscar a cada decisão.
32. A visão deve combinar um cone à distância com deteção próxima em
    todas as direções e com memória curta da última posição vista. Um
    cone perfeito e sempre ligado deteta demasiado, e um cone estrito sem
    proximidade ignora quem passa mesmo ao lado do bot.
33. A audição nunca deve entregar um alvo exato e contínuo. Um ruído deve
    produzir um sítio aproximado para investigar, com alcance próprio,
    com prazo curto e com erro. O som deve contornar pela porta em vez de
    atravessar uma muralha, e um ruído alto pode mascarar um ruído suave.
34. A velocidade do alvo deve ser estimada a partir das observações que
    o bot legitimamente fez, com filtragem e com atraso. Usar a velocidade
    instantânea verdadeira do corpo do jogador dá ao bot uma reação
    sobre-humana à mudança de direção e anula a finta do o diretor.
35. A dificuldade deve ser afinada por tempo de reação, por erro de
    direção ou de mira, por taxa de aproveitar oportunidades, por
    agressividade e por profundidade de raciocínio. Ela nunca deve ser
    afinada por velocidade escondida, por compensação secreta de quem vai
    atrás ou por leitura de informação que o bot não percecionou.
36. Cada bot pode ter uma personalidade coerente e legível, mas as regras
    do jogo devem ser as mesmas para todos. Personalidade pode mudar
    pesos, limiares, temperatura de escolha e profundidade de antecipação,
    mas não pode mudar cooldowns, velocidades, raio de tag nem direitos
    de perceção.
37. Quando duas rotas boas pontuarem quase o mesmo, a escolha pode ser
    desempatada com probabilidade ponderada. A aleatoriedade deve servir
    para desempatar opções boas e para variar configurações boas, e nunca
    para sortear entre uma opção boa e uma opção má.

### 1.6 Tag, papéis e fonte única de verdade

38. A tag deve ser detetada pelo segmento de movimento relativo entre
    duas verificações, e não apenas pela distância instantânea nas
    pontas do intervalo. Às velocidades conhecidas, um teste de ponto
    pode saltar por cima do corredor sem nunca o ver dentro do raio.
39. Quando vários contactos acontecerem no mesmo intervalo, eles devem
    ser ordenados pelo instante de entrada no raio, e cada contacto deve
    ser revalidado antes de ser aplicado. A validação deve confirmar a
    ronda, a época, o papel atual do apanhador, o papel atual da vítima,
    o estado de vida, o escudo ou a imunidade quando existirem, o
    cooldown e o facto de a ronda ainda estar a decorrer.
40. Quem é apanhador deve viver numa única fonte de verdade do servidor,
    escrita por uma única transição e lida por todos os outros sistemas.
    A inteligência artificial, a interface, os sons, os destaques visuais
    e os efeitos devem derivar dessa fonte e nunca devem guardar cópias
    próprias do papel.
41. A identidade de um participante deve ser tratada por referência ou
    por identificador estável, e nunca pelo nome visível. Os bots podem
    ter nomes de amigos, os nomes podem repetir-se e os jogadores podem
    mudar de nome.
42. Cada ronda deve ter uma época e cada transição importante deve ter
    uma sequência crescente. Resultados assíncronos antigos devem ser
    descartados, e aplicar duas vezes o mesmo facto deve produzir o mesmo
    estado, em vez de trocar os papéis outra vez.
43. Ao mudar de papel, o bot deve limpar o estado do papel antigo,
    incluindo alvo, caminho, destino de fuga, destino de vagueio, estado
    de preso e pedidos em voo. Um novo apanhador não deve acabar a perna
    de fuga antiga, e um novo corredor não deve continuar a perseguir.
44. O cooldown depois de uma tag e qualquer janela de graça entre o par
    que acabou de trocar de papel devem impedir o pingue-pongue imediato
    sem criar imunidade global explorável. A duração e a leitura visual
    dessa janela são decisões de desenho do o diretor com o Nico — Lógica, e
    o bot deve respeitar a regra também na escolha de alvo, em vez de
    perseguir alguém que não pode apanhar.
45. A entrada, a saída, a desconexão e a substituição de participantes
    devem ser tratadas como ocupação de lugares da ronda, com papel,
    cooldowns e época herdados de forma declarada. Uma substituição nunca
    deve mudar o número de apanhadores em silêncio.

### 1.7 Corpo, movimento, parkour e animação

46. O corpo do bot deve nascer com as mesmas condições físicas relevantes
    do jogador, incluindo velocidade por papel, altura de salto, altura
    da raiz, inclinação máxima de rampa, regras de água e regras de
    congelamento ou de escudo quando existirem. Se um bot escorregar onde
    o jogador não escorrega, ou subir onde o jogador não sobe, a primeira
    suspeita deve ser a configuração do corpo, e não a inteligência
    artificial.
47. A física de cada bot deve ficar no servidor desde o nascimento,
    através da posse de rede adequada e decidida uma vez. A posse não deve
    alternar por quadro, porque a troca de dono produz soluços e permite
    que um cliente empurre ou desvie o bot.
48. As partes apenas visuais dos acessórios não devem alterar a corrida
    do bot. A verificação de nascimento deve confirmar massa, colisão,
    toque e consulta dos acessórios, para um chapéu ou uma capa não
    mudarem a resposta a impulsos, a quedas e a empurrões.
49. A colisão entre corpos deve ser decidida como uma matriz de relações,
    e não como um interruptor único. A relação entre bots, a relação entre
    bot e mapa e a relação entre bot e jogador têm consequências diferentes
    e devem ser provadas ao vivo em separado. A tag não deve depender da
    colisão física entre corpos.
50. O parkour dos bots deve ser construído por camadas. Primeiro vem a
    base física igual à do jogador, depois o salto indicado pelo caminho,
    depois o salto proativo sobre obstáculo baixo validado, depois as
    manobras partilhadas com o Carlo — Movimento/Animação e, por fim, as
    rotas desenhadas no mapa com o Jeff — Modelos. A inteligência
    artificial decide quando disparar a manobra, e a execução física deve
    viver num sítio partilhado com os jogadores.
51. Nenhuma manobra deve ser executada sem validação proporcional ao
    risco. Um vault precisa de altura, de profundidade, de folga e de
    aterragem válidas. Um salto de vão precisa de arco, de espaço livre e
    de chão de aterragem válidos. Uma plataforma móvel precisa de janela
    de embarque, de espera legível e de abandono quando a janela se perde.
52. Durante uma manobra, o estado de parkour manda no corpo. No fim da
    manobra, o caminho antigo deve ser limpo ou revalidado, porque o bot
    já não está onde o caminho pensava que ele estava.
53. A viragem do corpo deve ter um envelope legível. O bot não deve rodar
    instantaneamente para o alvo, nem inverter a direção sem custo, nem
    descrever círculos tão largos que falhe portas. A interceção escolhida
    deve ser uma interceção que o corpo consegue executar com esse
    envelope de viragem.
54. A animação deve ser escolhida pelo rig real de cada bot e pelas
    juntas reais do corpo. Uma faixa de animação pensada para um rig não
    deve ser aplicada a outro rig como se fosse igual, e o código não deve
    assumir uma classe de junta quando o corpo pode ter outra.
55. As faixas de animação devem ser carregadas uma vez por corpo e
    reutilizadas, com prioridades corretas e com transições curtas. A
    velocidade da corrida deve acompanhar a velocidade real dentro de um
    limite sensato, para os pés não patinarem sem transformar a corrida
    numa câmara rápida ridícula.
56. O olhar, a inclinação nas curvas e os contactos dos pés devem seguir
    aquilo que o bot percecionou e aquilo que o corpo está a fazer. A
    cabeça nunca deve apontar para um corredor escondido através de uma
    parede, e os sons ou partículas de contacto devem nascer dos momentos
    reais de contacto da animação, e não de temporizadores soltos.
57. O nível de detalhe da animação deve proteger o desempenho sem estragar
    a leitura ao perto. Bots longe podem animar com menos fidelidade, mas
    o apanhador e os bots perto do o diretor têm de continuar legíveis e
    iguais aos jogadores naquilo que importa para jogar.

### 1.8 Habilidades, engano e leitura da ameaça

58. Usar, guardar ou não usar uma habilidade é uma decisão própria, com
    vetos duros e fatores suaves. O cooldown é estado persistente da fonte
    única e nunca deve ser limpo porque o bot mudou de estado, perdeu o
    alvo ou foi apanhado.
59. Uma habilidade com mira deve apontar para onde o alvo vai estar,
    apenas com informação percecionada, com erro humano e com atraso de
    reação. Se a conta de interceção não tiver solução credível, o bot deve
    guardar a habilidade em vez de gastar o cooldown num tiro impossível.
60. Uma ameaça de habilidade deve ser legível antes de acertar. A
    preparação, a janela ativa e a recuperação devem dar ao jogador uma
    hipótese real de reação à velocidade do nosso jogo, com sinais que não
    dependam apenas de cor nem apenas de som.
61. O bot deve reagir a compromissos visíveis do jogador, como o início
    legível de uma habilidade, e nunca ao input cru do jogador. A causa da
    resposta tem de poder ser vista por quem está a jogar.
62. Perante clones, cópias ou enganos, o bot deve acreditar naquilo que
    perceciona e deve manter probabilidades sobre as candidatas. Ele nunca
    deve ler a identidade real escondida por baixo da aparência, porque
    isso destruiria a habilidade de engano e seria sentido como batota.
63. Quando uma cópia desaparecer ou um engano for revelado, a crença do
    bot deve atualizar-se a partir desse facto observado e deve replanear
    sem passar a saber magicamente qual é o corpo verdadeiro.

### 1.9 Desempenho, medição e degradação

64. Deve existir um escalonador central para o trabalho dos bots, com
    decisões desfasadas, com orçamento global de cálculos de caminho e com
    prioridades claras. Um ciclo independente por bot, com todos a acordar
    no mesmo instante, cria picos periódicos de lag.
65. O trabalho deve ser colocado na fase certa do servidor. As intenções
    de movimento já decididas devem entrar antes da simulação física, a
    leitura das posições finais e a deteção da tag devem acontecer depois
    da simulação, e as decisões caras devem ficar fora da fase de física.
66. O nível de detalhe da inteligência artificial deve seguir a relevância
    e a carga medida. Bots longe de qualquer humano e sem ameaça perto
    podem decidir menos vezes, mas a deteção da tag, a física dos corpos em
    jogo e a decisão do apanhador perto do humano nunca devem ser cortadas
    para poupar servidor.
67. A degradação por carga deve acontecer em degraus com histerese e deve
    ficar registada no diagnóstico. Um pico de lag deve tornar os bots um
    pouco mais simples durante segundos, e não deve fazer a ronda inteira
    andar aos soluços.
68. Medir vem antes de otimizar. O Bote deve separar lag de cliente, lag
    de servidor e lag de rede, deve registar uma base de comparação por
    mapa e deve propor otimizações apenas com números de antes e de depois
    ou com uma hipótese de medição claramente declarada.
69. Os ciclos quentes devem reutilizar referências e objetos de parâmetros,
    devem evitar procuras repetidas na árvore de instâncias e devem evitar
    alocar tabelas novas sem necessidade. Esta higiene só deve complicar o
    código onde o custo for óbvio ou onde o medidor o apontar.
70. O nascimento dos bots deve ser faseado e a aparência deve ser guardada
    em cache quando isso for seguro. Uma rajada de chamadas de avatar no
    arranque da ronda é um pico de lag conhecido, e uma falha de aparência
    nunca deve produzir um bot partido à frente do o diretor.
71. Cada bot e cada ronda devem ter um registo de limpeza para ligações,
    tarefas adiadas, efeitos temporários e reservas. Ao destruir, reutilizar
    ou trocar de ronda, esse registo deve ser limpo antes de ligar um cérebro
    novo, para não existirem dois cérebros sobre o mesmo corpo.

### 1.10 Falhas, diagnóstico e testes

72. Um bot preso deve ser detetado por falta de progresso ao longo do
    caminho e por sinais complementares, e não apenas por velocidade
    instantânea baixa. Um bot congelado, em espera inicial, em manobra ou
    em recuperação não deve ser contado como preso.
73. A recuperação de um bot preso deve subir uma escada com tempos de
    espera entre degraus: saltar, desviar lateralmente, recalcular,
    trocar de destino ou de alvo e, só em último caso, reposicionar. O
    reposicionamento deve ficar registado, porque repetições frequentes
    indicam um buraco do mapa ou da navegação que deve ser corrigido na
    origem.
74. Um erro de código num bot não deve matar todos os bots. A fronteira de
    erro deve ser por bot e por decisão, deve deixar rasto com a primeira
    ocorrência completa e deve contar repetições. Um bot que falha
    repetidamente deve sair de forma limpa ou reiniciar o cérebro, em vez
    de encher o servidor de erros.
75. O diagnóstico deve ser legível por fora do código. Ele deve mostrar,
    conforme a tarefa, contagens de apanhadores, invariantes, último motivo
    de reposicionamento, decisões importantes, pontuações vencedoras e
    segundas, pedidos de caminho, tags recusadas e degrau atual de
    degradação. Sem esse rasto, uma frase como «o bot fez uma coisa
    estranha» obriga a adivinhar.
76. A matemática pura de decisão deve ser separada da casca que fala com o
    motor, com relógio e aleatoriedade injetados quando isso ajudar a
    testar. A tag por segmento, a pontuação de alvo, a fuga, os cooldowns e
    as curvas de resposta devem poder ser testados sem uma ronda completa.
77. Os testes devem incluir leis que têm de valer sempre, e não apenas os
    exemplos de que já nos lembrámos. Um contraexemplo mínimo encontrado por
    um teste deve tornar-se um teste de regressão com nome próprio.
78. Um cérebro novo de bots pode ser observado em modo sombra, a decidir sem
    mandar, antes de controlar corpos a sério. O modo sombra prepara a prova
    ao vivo e mostra divergências concretas, mas nunca substitui a prova ao
    vivo, porque o cérebro candidato nunca sofreu as consequências das
    próprias decisões.
79. A auditoria de mapas deve verificar alcance e visibilidade antes de
    culpar a inteligência artificial. Uma superfície pode existir e ser
    inalcançável, um ponto pode ser alcançável e ser uma armadilha visível
    de todo o lado, e um anel fechado pode tornar a fuga eterna a velocidade
    quase igual. Essas conclusões pertencem ao desenho do mapa e devem ser
    entregues ao Jeff — Modelos e ao o diretor com medida, e não escondidas
    dentro do cérebro dos bots.
80. O equilíbrio deve ser tratado como um contrato mensurável aprovado pelo
    o diretor, com métricas de guarda e com uma alavanca mudada de cada vez. A
    distribuição das rondas interessa, e não apenas a média, porque rondas
    demasiado curtas e rondas demasiado longas continuam más mesmo quando a
    média parece boa.

## 2. Métodos proibidos por serem piores ou causarem erros

Os métodos seguintes ficam proibidos no trabalho do Bote — Bots, salvo
ordem expressa do o diretor em contrário e, quando a proibição for técnica,
prova medida de que a necessidade mudou. Uma proibição não é uma opinião
sobre todas as situações possíveis; ela significa que, para os nossos
bots, para as nossas velocidades e para o estado conhecido do jogo, o
método é pior do que a alternativa registada ou já causou o erro descrito.

1. É proibido tratar o `MoveTo` direto como navegação principal, porque ele
   corre em linha reta, desliza ao longo das paredes e reproduz o sintoma
   que o o diretor viu ao vivo.
2. É proibido recalcular caminho a cada decisão, substituir um caminho bom
   por um caminho novo sem motivo forte ou pedir caminhos sobrepostos para
   o mesmo bot, porque isso gasta servidor, reinicia o índice de waypoint
   e faz o bot perseguir destinos que já se mexeram.
3. É proibido avançar apenas um waypoint por decisão lenta ou mirar sempre
   para o waypoint intermédio sem olhar para a frente, porque a alta
   velocidade isso faz o destino apontar para trás e produz o arranca-para.
4. É proibido deixar um bot parado quando o caminho falha, quando o destino
   é inválido ou quando um cálculo demora, porque a alternativa direta ou
   provisória é sempre melhor do que um corpo congelado sem explicação.
5. É proibido perseguir apenas a posição atual do alvo como método principal
   e fugir apenas para longe da ameaça como método principal, porque o
   primeiro persegue a cauda e o segundo encosta o corredor à parede.
6. É proibido trocar de alvo cedo demais, trocar por uma diferença pequena
   de pontuação ou reatribuir os dois apanhadores a cada decisão, porque a
   oscilação de alvo impede a captura e faz os bots mudarem de ideias em
   espelho.
7. É proibido detetar a tag apenas por distância instantânea, por toque
   físico ou por uma caixa varrida que sobre-reporta contactos, porque o
   primeiro método falha por atravessamento entre verificações e os outros
   podem apanhar à distância ou depender de contactos pouco fiáveis.
8. É proibido compensar lag de tag com uma janela histórica larga ou desenhar
   um corpo que apanha com interpolação clássica de atraso grande, porque às
   nossas velocidades poucos décimos de segundo já valem mais do que o
   diâmetro de deteção e produzem tags através de esquinas aos olhos do
   o diretor.
9. É proibido inferir quem é apanhador por nome, por cor, por destaque visual,
   por som ou por estado guardado dentro do bot, porque essas vistas podem
   divergir da lógica e criar dois apanhadores, nenhum apanhador ou um
   apanhador fantasma.
10. É proibido ler a posição real, a velocidade instantânea verdadeira, o
    input cru ou a identidade escondida de um clone para decidir, porque isso
    transforma perceção justa em omnisciência e destrói fintas, esconderijos
    e habilidades de engano.
11. É proibido dar velocidade escondida, aceleração escondida ou dificuldade
    dinâmica secreta aos bots, porque isso viola a decisão do o diretor de
    velocidades iguais e gera desconfiança quando é descoberto.
12. É proibido fazer parkour por teleporte disfarçado, por salto de posição
    sem validação ou por manobras sem estado e sem cooldown, porque isso
    atravessa paredes, quebra a deteção da tag e faz o bot vibrar contra a
    geometria.
13. É proibido propor wall run de bot como solução normal, porque a navegação
    disponível não trata superfícies verticais dessa maneira e o custo de
    deteção, de alinhamento e de saída é desproporcionado face ao ganho.
14. É proibido copiar números de tutoriais de bots lentos para os nossos bots
    rápidos sem refazer as contas, porque tempos de decisão, raios de chegada,
    janelas de graça e horizontes de evitamento mudam completamente a noventa
    e quatro e a cento e dois studs por segundo.
15. É proibido construir um segundo sistema de navegação ou um segundo cérebro
    completo para resolver um problema que o desenho atual resolve com menos
    peças. Isto inclui, para os nossos bots, navegação hierárquica completa,
    procura em grelha própria, reparação incremental completa, campo de fluxo
    completo, planeamento por objetivos completo, procura por simulações ao
    vivo, clonagem de comportamento ao vivo, árvore de comportamento completa
    sem necessidade e evitamento recíproco completo sem medição que o exija.
16. É proibido usar força social de multidão como evitamento principal em
    perseguição, porque ela pode oscilar, empurrar e prender em gargalos
    exatamente onde a tag se decide. Ela só pode ser reconsiderada para
    personagens decorativos lentos, com medição e com ordem própria.
17. É proibido colar módulos, sistemas pagos, sistemas fechados ou scripts de
    marketplace sem leitura, sem fotografia quando houver modelo, sem aprovação
    do o diretor e sem script separado e apagável quando a regra o exigir. Um
    conceito encontrado numa ficha paga pode ser estudado, mas o produto não
    entra no jogo por essa via.
18. É proibido promover um candidato de modelo, de som ou de vídeo a facto
    aprovado apenas porque foi encontrado numa lista. Sem identificador
    verificado, sem prova de que o recurso toca ou existe para todos e sem
    aprovação de quem manda na área, o candidato continua a ser apenas um
    candidato.
19. É proibido desenhar o corpo que apanha como corpo virtual desenhado no
    cliente com atraso de interpolação, porque o o diretor pode ver o apanhador
    longe quando o servidor já decidiu a tag. Bots em jogo continuam corpos
    autoritativos do servidor, salvo decisão de arquitetura expressa e provada
    ao vivo.
20. É proibido esconder erros com proteção cega, apagar ligações por largar a
    variável ou deixar tarefas antigas vivas depois de uma troca de ronda,
    porque isso produz falhas silenciosas, dois cérebros sobre o mesmo corpo e
    lag que cresce com o tempo.
21. É proibido otimizar sem medir, prometer ganho de desempenho a partir de
    números de outro projeto ou mudar definições globais de física, de
    streaming ou de configuração ao vivo sem versão própria, sem registo e sem
    ordem do o diretor. Uma mudança global escondida faz o teste ao vivo deixar de
    saber que números estavam em vigor.
22. É proibido formatar ficheiros inteiros ou mexer em zonas fora da tarefa para
    arrumar código, porque isso esconde a mudança real no meio de milhares de
    linhas e quebra a regra de uma coisa de cada vez.

## 3. O que não foi promovido a conhecimento aprendido

Para não confundir descoberta com aprendizagem, o Bote regista
expressamente que os pontos seguintes não entraram como regras aprendidas:

1. Os valores numéricos de perceção, de reação, de mira, de lookahead, de
   janelas de graça, de orçamento, de degradação e de equilíbrio continuam a
   ser hipóteses de forma e de ordem de grandeza. Eles só se tornam valores do
   jogo depois de decisão do o diretor e de prova ao vivo.
2. Os relatos secundários sobre uma opção melhorada de procura de caminho, as
   datas de fases de juntas de avatar, os candidatos de marketplace, os
   candidatos de sons e os vídeos não abertos diretamente continuam a precisar
   de confirmação na fonte primária antes de qualquer aplicação.
3. Os módulos e produtos encontrados nas pesquisas não foram adotados. Alguns
   serviram como referência de desenho, outros foram rejeitados por custo, por
   pagamento, por fecho do código ou por não caberem nas nossas velocidades.
4. As ideias condicionais que dependem de uma regra ainda não decidida, como
   resgate de congelados, bases, frases faladas dos bots, normalização de
   escala dos avatares, substituição imediata de quem sai e indicadores
   direcionais de apanhador, ficam registadas como comportamento necessário se
   o o diretor decidir essa regra. Elas não são decisões tomadas pelo Bote.
5. As arquiteturas avaliadas como excessivas para onze bots não foram
   aprendidas como caminho a seguir. O que foi aprendido foi a razão da
   rejeição e a parte leve que pode ser reaproveitada sem criar um segundo
   sistema.

## 4. Checklist obrigatória

### 4.1 Antes de cada tarefa

- [ ] Eu li a ordem completa do o diretor e confirmei qual é a única coisa que
      esta tarefa deve mudar.
- [ ] Eu identifiquei os ficheiros, as zonas e as linhas que posso tocar e
      confirmei que tudo o resto deve ficar igual à versão anterior.
- [ ] Eu li as notas atuais dos bots e confirmei o estado conhecido antes de
      propor qualquer mudança.
- [ ] Eu confirmei quais são as dependências de outras áreas e escrevi o
      contrato necessário em vez de invadir a área de outro agente.
- [ ] Eu separei aquilo que já foi decidido pelo o diretor daquilo que é apenas
      hipótese técnica a provar ao vivo.
- [ ] Eu fiz as contas com as velocidades, com o raio de tag e com os ritmos
      reais do nosso jogo, em vez de copiar números de bots lentos.
- [ ] Eu verifiquei se a proposta respeita a perceção justa, a fonte única de
      papéis, o orçamento de caminho e a proibição de velocidade escondida.
- [ ] Eu defini como o resultado será verificado mecanicamente e que sinal
      legível permitirá ao o diretor e ao Kurama perceberem o que aconteceu.

### 4.2 Durante cada tarefa

- [ ] Eu mantive a decisão, o seguimento do caminho e a deteção da tag em
      ritmos separados e adequados a cada responsabilidade.
- [ ] Eu impedi pedidos de caminho sobrepostos, recálculos por capricho e
      instalação de resultados antigos depois de uma mudança de papel ou de
      ronda.
- [ ] Eu validei destinos, aterragens, passagens e manobras antes de mandar o
      corpo executar, e deixei sempre uma alternativa de movimento quando a
      validação ou o caminho falharem.
- [ ] Eu garanti que cada estado manda no corpo de forma exclusiva e que a
      mudança de papel limpa o estado do papel anterior.
- [ ] Eu confirmei que o bot decide apenas a partir daquilo que percecionou ou
      lembrou com prazo, sem ler posição real escondida, input cru ou identidade
      de clone.
- [ ] Eu mantive cooldowns, papéis e resultados de tag na fonte única do
      servidor, com validação no momento de aplicar cada facto.
- [ ] Eu registei ligações, tarefas, reservas e efeitos temporários no registo
      de limpeza do bot ou da ronda.
- [ ] Eu evitei alocações e procuras repetidas nos ciclos quentes apenas onde o
      custo é óbvio ou medido, sem complicar o código por micro-otimização cega.
- [ ] Eu parei e registei qualquer necessidade de tocar fora da zona atribuída,
      em vez de alargar a tarefa por iniciativa própria.

### 4.3 Depois de cada tarefa

- [ ] Eu confirmei mecanicamente que cada âncora ocorreu o número esperado de
      vezes e que a diferença ficou confinada às zonas atribuídas.
- [ ] Eu confirmei que não surgiram erros de sintaxe novos e que os avisos novos,
      se existirem, foram explicados um a um.
- [ ] Eu verifiquei as invariantes relevantes, incluindo número de apanhadores,
      limpeza de estado ao mudar de papel, cooldowns não negativos e ausência de
      destinos inválidos quando existia destino válido.
- [ ] Eu escrevi o que mudou, o que não mudou, quais são as dependências e o que
      o o diretor deve observar no teste ao vivo.
- [ ] Eu declarei expressamente que nada está provado ao vivo até o o diretor testar,
      salvo aquilo que ele já tiver confirmado.
- [ ] Eu não publiquei nada e não alterei o jogo fora da tarefa atribuída.
- [ ] Eu atualizei as notas apenas com factos, decisões e resultados que possam
      ser distinguidos de hipóteses ainda por provar.

## 5. Referências às pesquisas

As regras anteriores nascem das fontes internas seguintes, lidas para esta
consolidação:

1. `[caminho interno removido]` — pesquisa de melhoria
   dos bots, incluindo os três relógios, o uso correto do
   `PathfindingService`, os limites do `MoveTo`, o parkour por camadas, a
   perseguição e a fuga por steering, a tag por segmento relativo, o
   desempenho do servidor, a prevenção de bots presos, a prevenção do
   apanhador errado e a checklist de prevenção de erros.
2. `[caminho interno removido]` — pesquisa contínua
   dos ciclos um a treze, incluindo perceção justa, imperfeição humana,
   cooperação entre apanhadores, fonte única de papéis, fases do servidor,
   habilidades e engano, consultas espaciais, auditoria de mapas, testes,
   caixa negra de decisões, degradação por carga, crença com várias hipóteses,
   passagens estreitas, congestionamento, varrimento do olhar, passo fixo de
   decisão, modo sombra, testes por propriedades e análise estática.
3. `[caminho interno removido]` — memória e estado conhecido dos
   bots, incluindo o método anterior, os problemas observados ou lidos no
   código, as propostas anteriores e os sintomas ao vivo que as pesquisas
   vieram explicar.

Quando uma regra deste ficheiro entrar numa proposta concreta, o Bote deve
citar a secção relevante da pesquisa correspondente e deve distinguir a
conclusão técnica da decisão de desenho que pertence ao o diretor.

---

**Fim do conhecimento ativo inicial do Bote — Bots, em vigor desde
2026-12-12.**

---

## 6. Adições do Ciclo 14 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo catorze da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor.

### 6.1 Regras obrigatórias acrescentadas

81. O steering local deve separar interesse e perigo em listas de
    direções, em vez de somar vetores de perseguição, de fuga e de
    evitamento que se podem anular. O perigo deve vetar ou penalizar
    direções antes de o interesse escolher entre as restantes, a
    sondagem deve ter a largura do corpo e uma distância pensada em
    tempo à velocidade real do bot, e a direção anterior deve ter uma
    pequena vantagem de continuidade para a escolha não oscilar entre
    direções vizinhas. Esta camada fica entre o caminho e o comando de
    movimento, e nunca substitui o `PathfindingService`.
82. As interrupções temporárias devem usar uma pilha de estados com
    profundidade máxima pequena, com suspender distinto de sair e com
    retomar distinto de recomeçar. Cada interrupção deve ter prazo,
    condição de saída, política para pedido repetido e registo no
    diagnóstico. A mudança de papel e a mudança de ronda limpam a
    pilha por completo, e preocupações simultâneas, como recargas, não
    entram na pilha.
83. A pontuação de destinos pode incluir um custo leve de pressão
    calculado apenas a partir de ameaças percecionadas ou lembradas com
    prazo, com decaimento no tempo e com peso de cautela por
    personalidade. Esse custo ordena candidatos e nunca prova que um
    destino é seguro. É proibido construir um mapa de influência
    completo ou partilhar pressão calculada de posições que o bot nunca
    viu, salvo regra de comunicação decidida pelo o diretor.
84. Todo o tratador de evento deve revalidar ronda, época, papel, alvo
    e índice relevante no momento em que corre, deve ser idempotente e
    não deve presumir que correu antes da linha seguinte ao disparo.
    Os eventos marcam factos para o escalonador central consumir, e os
    recálculos caros não devem ser executados dentro do disparo sem
    passar pelo orçamento já registado.
85. Antes de propor movimento, física, entrada, tempo de animação,
    posse de rede, registo de tag ou compensação de atraso, o Bote deve
    confirmar o modo de autoridade do lugar ou declarar que ainda não o
    confirmou. É proibido presumir autoridade do servidor ligada ou
    desligada sem confirmação e é proibido migrar para esse modo por
    iniciativa própria, porque ele muda replicação, streaming, sinais
    e simulação ao mesmo tempo.
86. Antes de diagnosticar massa, altura da raiz, colisão, ragdoll ou
    contacto como defeito da inteligência artificial, o Bote deve
    confirmar e registar se o lugar usa jogabilidade consistente ou
    colisor único. A leitura de contacto deve encontrar o humanoide
    pelo modelo dono da parte, nunca pelo nome visível da parte, e a
    tag continua a não depender de toque físico.
87. Se o Carlo — Movimento/Animação usar grafos de animação, a
    inteligência artificial entrega apenas factos e estado de decisão
    por parâmetros com nome estável, atualizados em ritmo limitado e
    com valores limitados antes da mistura. O grafo nunca decide alvo,
    papel, tag ou recarga, e o estado visual nunca prova o estado real
    do corpo. A disponibilidade atual dos nós de máquina de estados no
    nosso lugar deve ser confirmada antes de uma proposta depender
    dela.
88. Cada manobra partilhada com o Carlo — Movimento/Animação deve
    declarar o que bloqueia, o que interrompe, o que suspende e o que
    pode coexistir. É proibido migrar o controlador de personagem, o
    modo de movimento ou a biblioteca de habilidades por iniciativa
    própria ou enquanto a decisão depender de relatos secundários sobre
    sistemas em beta, sem ordem do o diretor, sem confirmação de suporte
    para personagens não jogadoras autoritativas do servidor, sem
    medição e sem prova ao vivo.
89. A compilação nativa de Luau só pode ser proposta por função, para
    núcleos puros e quentes de matemática que o perfilador mostre
    pesados, com tipos corretos, com medição antes e depois, com
    confirmação de execução nativa no perfilador e com registo do
    tamanho consumido. É proibido marcar scripts inteiros grandes por
    precaução e é proibido prometer ganho sem números.

### 6.2 Verificações acrescentadas à checklist

- [ ] Eu confirmei o modo de autoridade do lugar e as definições de
      corpo relevantes, ou declarei expressamente que ainda não foram
      confirmados, antes de propor movimento, física, animação ou tag.
- [ ] Eu verifiquei que nenhum tratador de evento presume execução
      imediata e que todos revalidam o estado no momento em que correm.
- [ ] Eu verifiquei que o steering local não substitui o caminho, que
      a sondagem tem a largura do corpo e que a escolha de direção tem
      continuidade suficiente para não oscilar.
- [ ] Eu verifiquei que cada interrupção tem prazo, saída, política de
      repetição e limpeza completa na mudança de papel ou de ronda.
- [ ] Eu verifiquei que nenhum custo de pressão usa posições escondidas
      nem memória sem prazo, e que nenhuma camada nova criou um segundo
      navegador ou um segundo cérebro.
- [ ] Eu verifiquei que qualquer proposta de compilação nativa é por
      função, é pura, está tipada e tem medição antes e depois.

### 6.3 O que o Ciclo 14 não promoveu

1. Os números de direções de steering, de sondagem, de continuidade, de
   profundidade de pilha, de decaimento de pressão e de cautela
   continuam a ser hipóteses de forma, e só se tornam valores do jogo
   depois de decisão do o diretor e de prova ao vivo.
2. A autoridade do servidor, a jogabilidade consistente, o colisor
   único, os grafos de animação, a biblioteca de controlo de personagem
   e o movimento de alta fidelidade não foram adotados. O que foi
   aprendido foi o portão de auditoria de cada um e o erro que esse
   portão evita.
3. Os relatos secundários sobre datas, limites e disponibilidade devem
   ser confirmados na documentação oficial atual e no próprio lugar
   antes de qualquer aplicação, sem alterar nada por presunção.

---

**Fim das adições do Ciclo 14 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 7. Adições do Ciclo 15 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo quinze da pesquisa
contínua, registado em
`[caminho interno removido]`, porque são melhores
do que o método anterior. Elas não apagam nem substituem as regras
anteriores, não alteram o jogo, não publicam nenhuma versão e não afirmam
prova ao vivo. Quando uma regra nova parecer colidir com uma regra anterior
ou com uma ordem do o diretor, prevalece a ordem do o diretor e depois a regra
mais restritiva, até o Kurama esclarecer a colisão com o o diretor.

### 7.1 Regras obrigatórias acrescentadas

90. A visão deve amostrar vários pontos do corpo jogável, depois de testar
    primeiro a distância, o ângulo e os limites verticais, e deve parar no
    primeiro ponto claramente visível. A fração visível pode influenciar o
    tempo de confirmação e a confiança da memória, mas um acessório
    decorativo não deve contar como prova completa de presença. Os pedidos
    de raio devem ter orçamento e prioridade conforme a decisão que podem
    mudar, e nenhum ponto amostrado deve revelar um corpo que o bot não
    poderia ver.
91. Cada comportamento que dura vários passos deve declarar as condições em
    que pode começar, aquilo que faz enquanto decorre, o sinal de progresso,
    a condição de sucesso, a condição de abandono, o prazo máximo e aquilo
    que deve ser limpo ou revalidado no fim. Um comportamento sem condição
    de terminação fiável não deve ser proposto, porque ele retira à decisão
    superior a capacidade de corrigir o erro.
92. O comando de movimento deve poder entregar direção e intensidade, em
    vez de apenas um ponto de destino com velocidade sempre máxima, quando
    isso melhorar curvas, aproximação e leitura do corpo. A intensidade
    apenas usa uma fração da velocidade permitida e nunca esconde uma
    velocidade máxima diferente da velocidade dos jogadores. A separação
    entre direção de corrida e direção do olhar pertence ao contrato com o
    Carlo — Movimento e Animação, e o olhar continua limitado à perceção.
93. Etiquetas, atributos e estado privado do servidor têm funções
    diferentes e não devem ser misturados. A etiqueta identifica pertença a
    um grupo e permite ligar e limpar comportamento. O atributo transporta
    apenas valor pequeno que o cliente precisa de ver e nunca é a fonte de
    verdade de um facto do jogo. Alvo percecionado, crenças, pontuações,
    recargas internas e limiares de dificuldade ficam privados no servidor
    e não devem ser replicados por atributo a cada decisão.
94. A atribuição dos dois apanhadores deve medir o ganho marginal do
    segundo apanhador quando o primeiro já está comprometido, incluindo
    cobertura de saídas, ângulo diferente, distância alcançável e risco de
    duplicação. A reatribuição deve nascer sobretudo de factos novos e deve
    respeitar a proibição de oscilação, e nenhum lance de atribuição pode
    usar posições escondidas nem comunicação que o o diretor não tenha
    decidido como regra.
95. Se o o diretor aprovar fintas dos bots, cada finta deve ser movimento
    verdadeiro do corpo, com custo real de tempo ou de distância, com
    frequência declarada e com hipótese real de o jogador a ler e a vencer.
    É proibido fingir uma habilidade sem gastar a recarga, mudar de direção
    sem custo dentro do envelope de viragem ou repetir a finta de forma tão
    regular que ela deixe de ser leitura e passe a ser um relógio.
96. Um bloqueio dinâmico observado pode ser lembrado durante um prazo curto
    na crença do bot que o observou, para ele não repetir imediatamente a
    mesma passagem nem pedir caminhos repetidos para a mesma porta fechada.
    A marca deve expirar, deve ser limpa quando a ronda ou o mapa mudar e
    deve distinguir porta fechada de congestionamento passageiro. Sem regra
    de comunicação decidida pelo o diretor, a marca não é partilhada com bots
    que não viram o bloqueio.
97. Falhas raras dos bots devem ser reproduzidas por testes de caos
    controlados fora do jogo publicado, com uma falha de cada vez, com
    invariantes declaradas antes da experiência, com forma de parar e com
    registo do resultado. Testes de duração prolongada devem procurar fugas
    de memória, ligações esquecidas e tarefas acumuladas. Nenhum teste de
    caos corre no jogo ao vivo sem ordem expressa do o diretor.
98. A qualidade dos testes das regras puras deve ser verificada, e não
    apenas a quantidade de testes verdes. Cada regra importante de tag, de
    pontuação, de fuga, de recarga e de curva de resposta deve ter pelo
    menos uma mutação simples, como trocar um sinal de comparação ou um
    limite, que os testes consigam apanhar fora do jogo publicado. Nenhuma
    biblioteca de testes entra no jogo sem confirmação de manutenção, de
    licença, de custo de integração e de execução fora do jogo publicado.
99. O comando escolhido deve ter persistência mínima e correção
    progressiva dentro do envelope de viragem, salvo facto urgente que
    justifique interrupção imediata. A imperfeição humana deve nascer de
    atraso de reação, de persistência e de correção estruturada, e nunca de
    tremor aleatório acrescentado a cada quadro nem de inversão perfeita do
    comando no instante em que o adversário muda de direção.

### 7.2 Verificações acrescentadas à checklist

- [ ] Eu confirmei que a visão testa primeiro aquilo que é barato, amostra
      pontos do corpo jogável e não trata um acessório como presença
      completa.
- [ ] Eu confirmei que cada comportamento longo declara início, progresso,
      sucesso, abandono, prazo máximo e limpeza ou revalidação no fim.
- [ ] Eu confirmei que direção e intensidade do comando não escondem uma
      velocidade máxima diferente da velocidade dos jogadores.
- [ ] Eu confirmei que etiquetas identificam pertença, que atributos
      transportam apenas estado pequeno visível e que o cérebro do bot fica
      privado no servidor.
- [ ] Eu confirmei que o segundo apanhador foi avaliado pelo ganho marginal
      e que a reatribuição não cria oscilação nem usa posições escondidas.
- [ ] Eu confirmei que qualquer finta proposta é movimento verdadeiro, tem
      custo real e depende de aprovação do o diretor quanto a frequência e a
      dificuldade.
- [ ] Eu confirmei que marcas de bloqueio dinâmico nascem de observação,
      expiram depressa e não são partilhadas sem regra de comunicação.
- [ ] Eu confirmei que testes de caos e de mutação ficam fora do jogo
      publicado, com invariantes declaradas e com forma de parar.

### 7.3 O que o Ciclo 15 não promoveu

1. Os números de pontos visíveis, de fração de confirmação, de intensidade
   analógica, de ganho marginal, de finta, de memória de bloqueios e de
   persistência do comando continuam a ser hipóteses de forma, e só se
   tornam valores do jogo depois de decisão do o diretor e de prova ao vivo.
2. A finta dos bots, a partilha de bloqueios entre bots e qualquer teste de
   caos fora de um lugar controlado não foram adotados como decisões. O que
   foi aprendido foi o contrato de justiça e de segurança que essas
   decisões teriam de respeitar se o o diretor as aprovar.
3. Nenhuma biblioteca nova de testes, nenhum sistema completo de leilão e
   nenhum planeador por opções foi adotado. O que foi aprendido foi o
   contrato leve que pode ser aplicado ao desenho atual sem criar um segundo
   cérebro.
4. As propriedades e os limites de `Humanoid:Move`, de atributos, de
   etiquetas e de corredores de testes devem ser confirmados na
   documentação oficial atual e no próprio lugar antes de qualquer
   aplicação, sem alterar nada por presunção.

---

**Fim das adições do Ciclo 15 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 8. Adições do Ciclo 16 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo dezasseis da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são melhores
do que o método anterior. Elas não apagam nem substituem as regras
anteriores, não alteram o jogo, não publicam nenhuma versão e não afirmam
prova ao vivo. Quando uma regra nova parecer colidir com uma regra anterior
ou com uma ordem do o diretor, prevalece a ordem do o diretor e depois a regra
mais restritiva, até o Kurama esclarecer a colisão com o o diretor.

### 8.1 Regras obrigatórias acrescentadas

100. Quando o alvo percecionado já estiver a descrever uma curva
     sustentada, a previsão pode seguir um arco com velocidade e taxa de
     viragem estimadas apenas a partir das observações que o bot fez, com
     filtragem, com limite, com horizonte curto e com erro humano. Quando a
     taxa de viragem for quase nula, a previsão deve cair para a linha reta
     em vez de dividir por um valor quase nulo, e a curva prevista deve ser
     tratada como hipótese com prazo curto, nunca como destino verdadeiro
     do jogador.
101. A escolha entre destinos, pernas de fuga e pontos de interceção deve
     converter as viragens fechadas esperadas em tempo perdido dentro do
     envelope de viragem e deve somar esse tempo ao tempo de viagem, em vez
     de comparar apenas comprimentos. Esta regra aplica-se onde a escolha é
     nossa e não finge controlar o resolvedor do `PathfindingService`.
102. Corredores-bot que percecionarem a mesma ameaça podem preferir saídas
     diferentes em vez de fugirem em fila para o mesmo destino, e um
     corredor com margem real de escape pode atrair a atenção do apanhador
     para aliviar um companheiro encurralado, apenas com perceção própria
     ou com comunicação decidida pelo o diretor. É proibido um corredor-bot
     sacrificar-se de propósito para ser apanhado sem regra expressa do
     o diretor, porque quem é apanhado passa a apanhador.
103. Trocar de rota ou de ramo escolhido tem um preço próprio, que cresce
     com a distância já investida no plano atual, e a troca só deve
     acontecer quando a melhoria esperada superar esse preço com margem
     clara ou quando surgir um facto duro, como bloqueio observado,
     mudança de papel ou mudança de ronda. O diagnóstico deve contar trocas
     de rota e de ramo por minuto, porque uma sequência de escolhas pode
     oscilar mesmo quando cada escolha isolada parece razoável.
104. A pontuação de destinos deve olhar também para o pior cenário
     razoável dentro daquilo que o bot percecionou ou lembra com prazo, e
     não apenas para a pontuação média. A personalidade pode pesar mais o
     pior caso ou mais a média, mantendo as mesmas regras, as mesmas
     velocidades e os mesmos direitos de perceção, e o pior caso nunca pode
     nascer de ameaças que o bot não podia conhecer.
105. Cada transição de animação importante deve declarar como mantém a
     continuidade da pose e da velocidade da pose, e cada manobra deve
     declarar um único dono do deslocamento do corpo, se é o código de
     movimento partilhado com os jogadores ou se são os dados da animação,
     nunca os dois ao mesmo tempo. É proibido adotar inertialização ou
     procura em base de dados de movimento sem confirmação de suporte no
     nosso lugar, sem medição, sem prova ao vivo e sem decisão do Carlo —
     Movimento e Animação.
106. A matemática de decisão deve ter guardas numéricas declaradas e
     contáveis. Antes de normalizar ou de dividir, o comprimento deve ser
     suficiente ou deve existir uma direção de reserva declarada. Antes de
     um arco-cosseno, o produto escalar deve ser limitado ao intervalo
     válido. Antes de uma pontuação participar numa escolha, ela deve ser
     confirmada como número finito, e uma pontuação inválida deve ser
     recusada e registada em vez de comparar em silêncio.
107. Constantes partilhadas por vários bots, como modelos de personalidade
     e tabelas de pesos, devem ser congeladas em profundidade ou copiadas
     em profundidade para cada bot, porque atribuir uma tabela não a copia,
     `table.clone` é uma cópia rasa e `table.freeze` também é raso. O
     estado vivo de cada bot deve nascer numa tabela própria desse bot e
     nunca deve ser o próprio modelo partilhado.
108. Cada prazo guardado deve declarar o seu domínio de relógio, e nenhuma
     comparação deve misturar domínios. Recargas, janelas de graça e avisos
     são decididos no servidor com o relógio do servidor, e o cliente
     recebe apenas um instante final no relógio sincronizado do servidor ou
     um tempo restante calculado pelo servidor para desenhar a contagem.
109. Todo o pedido que um cliente possa disparar deve ser validado no
     servidor em camadas de contexto, de permissão, de tipo, de estrutura,
     de valores e de frequência, recusando NaN e infinito, e o servidor deve
     derivar dano, recarga, papel e resultado em vez de os aceitar do
     cliente. Quando um bot usar a mesma habilidade ou ação, ele deve
     passar pela mesma função de validação do servidor que um jogador,
     sem caminho privilegiado que salte verificações.

### 8.2 Verificações acrescentadas à checklist

- [ ] Eu confirmei que a previsão em curva nasce apenas de observações
      percecionadas, tem horizonte curto e cai para a linha reta quando a
      taxa de viragem é quase nula.
- [ ] Eu confirmei que a escolha entre destinos conta o tempo perdido nas
      viragens fechadas e não apenas o comprimento da rota.
- [ ] Eu confirmei que nenhuma cooperação entre corredores usa posições
      escondidas e que nenhum corredor-bot se sacrifica para ser apanhado
      sem regra expressa do o diretor.
- [ ] Eu confirmei que trocar de rota ou de ramo paga o preço de troca e
      que o diagnóstico conta essas trocas por minuto.
- [ ] Eu confirmei que a pontuação de destinos olha para o pior cenário
      razoável percecionado e não apenas para a média.
- [ ] Eu confirmei que cada transição de animação declara continuidade de
      pose e de velocidade e que cada manobra tem um único dono do
      deslocamento do corpo.
- [ ] Eu confirmei as guardas de comprimento nulo, de produto escalar fora
      do intervalo e de pontuação não finita, com recusa registada.
- [ ] Eu confirmei que constantes partilhadas estão congeladas ou copiadas
      em profundidade e que o estado vivo de cada bot é uma tabela própria.
- [ ] Eu confirmei que cada prazo declara o seu domínio de relógio e que
      nenhuma comparação mistura relógios diferentes.
- [ ] Eu confirmei que pedidos de clientes são validados no servidor em
      camadas e que os bots passam pela mesma validação que os jogadores.

### 8.3 O que o Ciclo 16 não promoveu

1. Os números de horizonte e de peso da previsão em curva, de preço de
   viragem, de preço de troca de rota, de peso do pior caso, de margem para
   atrair atenção e de limiares das guardas numéricas continuam a ser
   hipóteses de forma, e só se tornam valores do jogo depois de decisão do
   o diretor e de prova ao vivo.
2. A cooperação entre corredores e a atração deliberada da atenção do
   apanhador não foram adotadas como decisões. O que foi aprendido foi o
   contrato de justiça que essas decisões teriam de respeitar, incluindo a
   proibição de sacrifício para ser apanhado sem regra expressa do o diretor.
3. A inertialização e a procura em base de dados de movimento não foram
   adotadas. O que foi aprendido foi o contrato de continuidade de pose e
   de velocidade e a regra do dono único do deslocamento.
4. As propriedades atuais de `Workspace:GetServerTimeNow`, de
   `table.clone`, de `table.freeze` e de `math.isfinite` devem ser
   confirmadas na documentação oficial atual e no próprio lugar antes de
   qualquer aplicação, sem alterar nada por presunção.

---

**Fim das adições do Ciclo 16 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 9. Adições do Ciclo 17 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo dezassete da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são melhores
do que o método anterior. Elas não apagam nem substituem as regras
anteriores, não alteram o jogo, não publicam nenhuma versão e não afirmam
prova ao vivo. Quando uma regra nova parecer colidir com uma regra anterior
ou com uma ordem do o diretor, prevalece a ordem do o diretor e depois a regra
mais restritiva, até o Kurama esclarecer a colisão com o o diretor.

### 9.1 Regras obrigatórias acrescentadas

110. Entre decisões, a interceção em linha de vista pode ser corrigida por
     navegação proporcional: a viragem comandada é proporcional à
     velocidade angular da linha de vista estimada apenas de posições
     percecionadas e filtradas, com ganho moderado, com limite do envelope
     de viragem e com enfraquecimento perto do contacto, onde manda o
     teste de segmento da tag. Quando houver obstáculo entre os corpos,
     manda o caminho. É proibido calcular esta correção a partir da posição
     ou da velocidade verdadeiras de um corredor escondido.
111. O seguimento do caminho deve ter um perfil de velocidade. A próxima
     curva fechada, porta estreita ou chegada que exija abrandamento deve
     ser encontrada olhando para a frente ao longo do caminho, e o
     abrandamento deve começar à distância de travagem correspondente,
     usando a intensidade analógica do comando. A velocidade máxima nunca
     excede a velocidade permitida aos jogadores, e o envelope de
     aceleração e de viragem tem de ser medido com o Carlo — Movimento e
     Animação antes de qualquer número ser proposto.
112. O orçamento de trabalho adiável, como cálculos de caminho e sondagens
     de perceção, deve separar a taxa média da rajada tolerável através de
     um balde de fichas com capacidade, com enchimento por segundo e com
     custo por pedido, acompanhado de um limite por bot. Um pedido adiado
     mantém o caminho antigo ou a alternativa direta, e a deteção da tag
     nunca fica à espera de fichas.
113. Toda a fila de trabalho dos bots deve envelhecer a prioridade dos
     pedidos em espera, desempatar pela ordem de chegada e descartar
     pedidos cujo prazo de utilidade ou cuja geração de ronda e de papel já
     tenham expirado. Nenhum bot pode ficar adiado sem limite enquanto
     trabalho mais urgente continua a chegar, e o diagnóstico deve registar
     a maior espera por tipo de trabalho.
114. A repetição de um pedido falhado deve esperar um tempo crescente com
     variação aleatória por bot, até um teto e até um limite de repetições,
     com uma única camada responsável por repetir. Um destino inválido deve
     ficar lembrado durante mais tempo e ser substituído por uma alternativa
     válida; uma falha passageira pode ser tentada outra vez mais tarde; e
     falhas repetidas na mesma zona podem abrir um disjuntor temporário com
     um único pedido de prova. Durante a espera, o bot continua a mexer-se
     pela alternativa já exigida.
115. O escalonador central deve vigiar o progresso de cada cérebro através
     do instante da última decisão comprometida, e não apenas através de
     atividade do ciclo. Se esse instante ficar velho para além do período
     de decisão e da margem para soluços do servidor, sem uma pausa
     intencional declarada, o vigia regista o último estado e reinicia
     apenas o cérebro desse bot, preservando papel, recargas e época da
     fonte única de verdade. Reinícios repetidos abrandam e são contados.
116. A aleatoriedade dos bots deve usar fluxos próprios por bot, derivados
     de uma semente de ronda gerada e guardada apenas no servidor e
     registada no diagnóstico juntamente com a versão das regras e com o
     mapa. É proibido depender da sequência global partilhada para decisões
     que depois precisam de ser investigadas, e é proibido enviar a semente
     ao cliente ou reutilizá-la em rondas reais de forma previsível.
117. A escolha do próximo ponto de procura deve considerar o ganho de
     informação esperado por tempo gasto, incluindo a informação negativa
     de confirmar uma zona vazia, e não apenas a probabilidade de cada
     hipótese isolada. O segundo apanhador deve ser avaliado pelo ganho de
     informação marginal, a informação negativa expira com a crença que a
     produziu e nenhum candidato pode ser pontuado com conhecimento da
     posição escondida do alvo.
118. A perceção dos bots e o teste de segmento da tag não devem nascer de
     deslocamento impossível do corpo de um jogador. A plausibilidade deve
     ser comparada com a velocidade que o servidor autorizou para o estado
     atual, incluindo corrida, impulso, deslize e habilidades, com margem
     para latência e com isenções escritas pelo servidor e com prazo curto
     para movimentos que o próprio servidor ordenou. A evidência acumula-se
     e decai com verificações boas, um único salto nunca é prova, e qualquer
     sanção é decisão do o diretor com o Nico — Lógica.
119. O tempo até à tag deve ser medido como tempo até ao evento com
     censura declarada. A tag é o evento; o fim do relógio, a saída do
     jogador e o fim da ronda sem tag são censura com motivo e instante
     registados, e nunca devem ser contados como uma tag no último segundo
     nem deitados fora sem registo. A curva de sobrevivência deve ser
     reportada por mapa e por número de participantes, com a quantidade de
     rondas que a sustenta.

### 9.2 Verificações acrescentadas à checklist

- [ ] Eu confirmei que a correção de interceção nasce apenas de posições
      percecionadas e filtradas, respeita o envelope de viragem e enfraquece
      perto do contacto, onde manda o teste de segmento da tag.
- [ ] Eu confirmei que o perfil de velocidade abranda apenas onde a
      curvatura, a largura da passagem ou a chegada o exigem, e que a
      velocidade máxima nunca excede a velocidade permitida aos jogadores.
- [ ] Eu confirmei que o balde de fichas separa a taxa média da rajada
      tolerável, que nenhum bot consome sozinho a rajada inteira e que a
      deteção da tag nunca fica à espera de fichas.
- [ ] Eu confirmei que a prioridade em fila envelhece com a espera, que os
      empates seguem a ordem de chegada e que pedidos expirados são
      descartados em vez de executados tarde.
- [ ] Eu confirmei que cada repetição de pedido falhado espera com
      crescimento e com variação, distingue destino inválido de falha
      passageira e mantém o bot em movimento durante a espera.
- [ ] Eu confirmei que o vigia mede decisões comprometidas, reconhece
      pausas intencionais declaradas e reinicia apenas o cérebro, sem tocar
      no papel, nas recargas nem na época.
- [ ] Eu confirmei que cada bot tem o seu fluxo de aleatoriedade com
      semente de ronda registada apenas no servidor, juntamente com a versão
      das regras e com o mapa.
- [ ] Eu confirmei que o ponto de procura foi escolhido pelo ganho de
      informação por tempo gasto, incluindo informação negativa com prazo, e
      sem conhecimento da posição escondida do alvo.
- [ ] Eu confirmei que nenhum segmento implausível de um jogador criou tag
      nem atualizou a última posição vista, e que as isenções foram escritas
      pelo servidor com prazo curto.
- [ ] Eu confirmei que o tempo até à tag declara evento e censura com
      motivo, e que nenhuma ronda terminada pelo relógio foi contada como
      tag.

### 9.3 O que o Ciclo 17 não promoveu

1. Os números de ganho de navegação proporcional, de filtro da velocidade
   angular, de aceleração lateral nas curvas, de capacidade e de enchimento
   do balde de fichas, de envelhecimento da prioridade, de espera de
   repetição, de prazo do vigia, de peso do ganho de informação e de margem
   de plausibilidade continuam a ser hipóteses de forma, e só se tornam
   valores do jogo depois de decisão do o diretor e de prova ao vivo.
2. A consequência de um deslocamento implausível do jogador não foi adotada
   como decisão. O que foi aprendido foi apenas que a perceção dos bots e a
   tag não devem nascer de movimento impossível, e que um único salto de lag
   nunca deve ser tratado como prova.
3. Nenhum sistema pesado de perceção ativa, nenhum escalonador externo e
   nenhuma biblioteca nova foram adotados. O que foi aprendido foram as
   formas leves que cabem no escalonador, na crença e no desenho atuais.
4. As propriedades atuais dos objetos de aleatoriedade com semente e da
   posse de física do personagem do jogador devem ser confirmadas na
   documentação oficial atual e no próprio lugar antes de qualquer
   aplicação, sem alterar nada por presunção.

---

**Fim das adições do Ciclo 17 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 10. Adições do Ciclo 18 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo dezoito da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são melhores
do que o método anterior. Elas não apagam nem substituem as regras
anteriores, não alteram o jogo, não publicam nenhuma versão e não afirmam
prova ao vivo. Quando uma regra nova parecer colidir com uma regra anterior
ou com uma ordem do o diretor, prevalece a ordem do o diretor e depois a regra
mais restritiva, até o Kurama esclarecer a colisão com o o diretor.

### 10.1 Regras obrigatórias acrescentadas

120. O lado e o instante de uma finta ou de uma aproximação final
     devem ser sorteados com probabilidades declaradas apenas entre
     opções boas e executáveis pelo corpo, usando o fluxo de
     aleatoriedade próprio de cada bot. As probabilidades devem
     refletir o valor real de cada opção e não devem ser metade para
     cada lado por preguiça, porque uma opção má continua fora do
     sorteio mesmo quando a imprevisibilidade seria conveniente. Um
     padrão determinístico que o jogador aprende é um defeito do bot,
     e não uma prova de que o jogador joga bem demais.
121. Os pontos táticos de espera, de procura e de cobertura devem ser
     ordenados também pela centralidade de intermediação calculada
     fora do jogo sobre o grafo validado de pontos e de portas, com
     custos de tempo de viagem, combinada com exposição e com risco
     percecionado. A intermediação ordena candidatos e nunca prova
     onde o corredor vai passar, e nenhum ponto deve ser chamado
     porteiro sem grafo validado contra o alcance real do mapa.
122. Uma finta, uma aproximação final ou um uso de habilidade pode ser
     avaliado pelo valor esperado sobre poucas respostas prováveis do
     adversário percecionado, com probabilidades que somam um e que
     incluem uma resposta residual, com profundidade rasa e com
     orçamento de candidatos. O pior caso razoável continua a
     funcionar como veto de segurança, e o valor esperado apenas
     ordena as opções que passam nesse veto. É proibido calcular
     respostas a partir da posição escondida do adversário.
123. O comando de viragem para o rumo escolhido deve ter amortecimento
     proporcional à velocidade de fecho do erro de ângulo, com erro
     enrolado para o intervalo curto, com derivada filtrada calculada
     sobre o rumo medido do próprio corpo, com tempo real entre
     amostras e com saída limitada à taxa de viragem permitida. Não
     deve haver termo integral neste comando, e os ganhos têm de ser
     medidos com o Carlo — Movimento e Animação antes de qualquer
     número ser proposto.
124. Os registos auxiliares indexados pelo corpo ou pelo modelo do bot
     devem usar tabelas fracas como rede de segurança, com o modo
     definido antes de a metatabela ser usada e com valores que não
     referenciem fortemente a própria chave. A tabela fraca nunca
     substitui o registo de limpeza explícito, porque a recolha
     acontece quando o coletor decide, e não quando a ronda muda.
125. Uma grelha espacial por dispersão só deve ser construída onde o
     número de itens o justificar por contagem e por medição, como
     pontos táticos e portas de um mapa grande, e nunca para os onze
     bots, onde testar todos contra todos continua a ser o método
     certo. A conta das células deve usar arredondamento para baixo
     nas coordenadas negativas, deve cobrir toda a região consultada
     e deve terminar sempre no teste exato de distância, porque a
     grelha só promete candidatos.
126. O diagnóstico de decisões deve viver num registo circular de
     capacidade fixa, que sobrescreve o acontecimento mais antigo sem
     deslocar elementos nem alocar memória nova por acontecimento, com
     número de sequência crescente em cada entrada para a perda de
     entradas antigas ser detetável. O registo é diagnóstico e nunca
     é uma fonte de verdade do jogo.
127. Um comportamento novo dos bots pode nascer atrás de um interruptor
     de funcionalidade do servidor, com o estado seguro a ser o
     comportamento anterior, com categoria, com dono, com prazo de
     remoção e com o estado registado no diagnóstico de cada ronda. A
     mudança de estado acontece entre rondas, salvo o interruptor de
     emergência que apenas degrada trabalho não essencial, e nenhum
     interruptor pode ser controlado pelo cliente nem usado para
     esconder uma mudança do o diretor.
128. Cada proporção de equilíbrio reportada deve trazer o intervalo de
     Wilson, o número de rondas que o sustenta e um veredito de três
     estados: acima do limiar, abaixo do limiar ou inconclusivo. O
     número de rondas a observar e o momento de decidir devem ser
     declarados antes da observação, porque espreitar repetidamente e
     parar no pico favorável inflaciona os falsos positivos. Um
     resultado inconclusivo deve ser reportado como inconclusivo.
129. As métricas de equilíbrio devem ser reportadas por estrato
     declarado, como mapa, número de participantes e composição de
     papéis, antes de serem reportadas em agregado, e o agregado deve
     mostrar os pesos que o produziram. É proibido estratificar por
     uma variável que a própria mudança causou e é proibido escolher
     estratos depois de ver os dados para obter o sentido desejado.
     Quando o agregado e os estratos discordarem, a discordância deve
     ser reportada e explicada.

### 10.2 Verificações acrescentadas à checklist

- [ ] Eu confirmei que o sorteio da finta ou da aproximação usa apenas
      opções boas, com probabilidades declaradas e com o fluxo próprio
      de cada bot, sem padrão determinístico aprendível.
- [ ] Eu confirmei que qualquer ponto chamado porteiro nasceu de um
      grafo validado contra o alcance real, combinado com exposição e
      com risco, e não de intuição.
- [ ] Eu confirmei que o valor esperado usa apenas respostas do
      adversário percecionado, com probabilidades que somam um, com
      resposta residual e com o pior caso como veto.
- [ ] Eu confirmei que a viragem tem amortecimento filtrado, com tempo
      real entre amostras, sem termo integral e dentro da taxa de
      viragem permitida.
- [ ] Eu confirmei que as tabelas fracas são apenas rede de segurança,
      que nenhum valor referencia fortemente a própria chave e que a
      limpeza explícita continua a acontecer no instante certo.
- [ ] Eu confirmei que nenhuma grelha espacial foi construída sem
      contagem e medição que a justifiquem, e que a conta das células
      cobre fronteiras e coordenadas negativas.
- [ ] Eu confirmei que o diagnóstico vive em registo circular de
      capacidade fixa, com número de sequência e sem alocação nova por
      acontecimento.
- [ ] Eu confirmei que cada interruptor tem categoria, dono, estado
      seguro, prazo de remoção e estado registado, e que nenhum pode
      ser controlado pelo cliente.
- [ ] Eu confirmei que cada proporção traz intervalo, número de rondas
      e veredito honesto, com a disciplina de observação declarada
      antes dos dados.
- [ ] Eu confirmei que as métricas foram separadas por estratos
      declarados antes do agregado, sem estratificar pelo efeito da
      própria mudança.

### 10.3 O que o Ciclo 18 não promoveu

1. Os números de probabilidades da estratégia mista, de pesos da
   intermediação, de probabilidades de resposta, de ganhos de
   amortecimento, de tamanho de célula, de capacidade do registo e de
   limiares de intervalo continuam a ser hipóteses de forma, e só se
   tornam valores do jogo depois de decisão do o diretor e de prova ao
   vivo.
2. Nenhuma biblioteca nova e nenhum sistema pesado de procura foram
   adotados. O expectimax foi aprendido apenas na forma rasa e com
   orçamento, a grelha apenas onde a contagem a justificar e os
   interruptores apenas com dono e com prazo de remoção.
3. As propriedades atuais das tabelas fracas com chaves que são
   instâncias e o mecanismo concreto de configuração privada do
   servidor para interruptores devem ser confirmados na documentação
   oficial atual e no próprio lugar antes de qualquer aplicação, sem
   alterar nada por presunção.

---

**Fim das adições do Ciclo 18 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 11. Adições do Ciclo 19 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo dezanove da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor.

### 11.1 Regras obrigatórias acrescentadas

130. O seguimento de um caminho deve guardar o progresso como
     comprimento de arco ao longo da rota, com avanço monótono, e deve
     medir separadamente o erro transversal assinado entre o corpo e o
     segmento atual. A deteção de bot preso, a religação depois de um
     desvio e o diagnóstico devem distinguir falta de avanço ao longo
     da rota de afastamento lateral da rota. É proibido mirar um troço
     geometricamente próximo, mas anterior no comprimento de arco, e o
     avanço nunca pode saltar um waypoint de ação ainda não executado.
131. O abandono de uma procura ou de uma perseguição deve comparar o
     ganho marginal esperado de continuar mais um intervalo curto com o
     ganho médio esperado da melhor alternativa percecionada,
     descontado o tempo de lá chegar, dentro do prazo máximo e dos
     vetos já registados. É proibido calcular esse ganho a partir da
     posição real escondida, e é proibido tratar o tempo já investido
     como razão para continuar.
132. Uma deteção nova deve nascer como rasto provisório e só deve ser
     promovida a alvo ou a identidade acreditada depois de observações
     repetidas dentro de um portão cinemático coerente com o movimento
     possível e com o tempo decorrido. O atraso de confirmação deve ser
     orçamentado em tempo e em distância percorrida às nossas
     velocidades, e nunca deve atrasar a fuga de uma ameaça já
     confirmada nem a deteção da tag.
133. A decisão de movimento deve ter em conta o tempo morto do próprio
     comando. O orçamento de atraso entre percecionar, decidir e a
     física aplicar a ordem deve ser medido, a interceção, a fuga e a
     viragem devem ser calculadas a partir do estado previsto do
     próprio corpo nesse instante curto, com teto de previsão e com o
     erro de previsão registado. É proibido compensar atraso com força
     de correção maior sem medição, e esta previsão nunca pode ler o
     futuro do jogador.
134. Cada fila de trabalho dos bots, incluindo pedidos de caminho e
     sondagens, deve ser diagnosticada pela lei de Little: número médio
     em voo, ritmo de chegada e tempo médio no sistema estão ligados
     por igualdade num sistema estável. Um valor medido incompatível
     com os outros dois deve ser tratado como denúncia de pedidos
     duplicados, de recálculos escondidos ou de gargalo, e um ritmo de
     chegada sustentadamente acima do ritmo de saída deve ser tratado
     como instabilidade, e não como fila normal.
135. As probabilidades afirmadas pela crença do bot devem ser
     calibradas fora do momento da decisão, com a probabilidade
     registada antes do desfecho, com diagrama de fiabilidade e com
     pontuação de Brier por tipo de crença. Uma crença mal calibrada
     deve ser achatada em direção à incerteza antes de mandar procurar,
     e nenhum peso de desenho pode ser apresentado como probabilidade
     medida sem essa prova.
136. Nenhuma melhoria depois de rondas extremas pode ser atribuída a uma
     mudança de afinação sem declarar antes o retorno para a média
     esperado sem mudança. A seleção sobre a média de várias medições e
     um grupo de comparação escolhido pela mesma regra são proteções
     preferidas a uma comparação simples de antes e depois sobre o caso
     extremo. Um defeito concreto observado continua a ser corrigido de
     imediato; o que espera pela prova é a conclusão sobre a afinação.
137. A exploração de variantes de rota, de peso ou de personalidade
     deve viver apenas na afinação fora do jogo e no modo sombra, com
     bónus de incerteza que encolhe com as amostras, em vez de sorteio
     com probabilidade fixa ou de escolher sempre a favorita atual. É
     proibido usar os bots ao vivo para aprender à custa das rondas do
     o diretor e é proibido qualquer aprendizagem ao vivo que mude o
     comportamento sem ordem e sem registo.
138. As transições e a limpeza comuns a todos os comportamentos de um
     papel ou de uma ronda devem ser declaradas uma vez num estado pai,
     numa hierarquia rasa de dois níveis no máximo, com verificação do
     nível mais exterior para o interior e com saída até ao antepassado
     comum. A pilha de interrupções continua a tratar do que deve
     retomar. É proibido repetir a mesma transição comum em cada
     comportamento e é proibido aprofundar a hierarquia até o estado do
     bot deixar de se ler de relance.
139. Um registo binário de tamanho fixo com o tipo `buffer` do Luau só
     pode ser proposto onde a alocação de tabelas ou de textos estiver
     medida como custo real, com formato versionado, com posições e
     larguras nomeadas num único sítio, com verificação de gama antes de
     cada escrita, com teste de ida e volta e com disponibilidade
     confirmada no próprio lugar. Fora desse caso medido, a tabela
     legível é obrigatória, e nenhum dado binário de cliente pode ser
     lido sem validação de tamanho e de gama no servidor.

### 11.2 Verificações acrescentadas à checklist

- [ ] Eu confirmei que o progresso do caminho é monótono em comprimento
      de arco, que o erro transversal é medido à parte e que nenhuma
      ação do caminho foi saltada pela projeção.
- [ ] Eu confirmei que qualquer abandono compara ganho marginal com
      alternativa percecionada, dentro do prazo máximo, sem ler posição
      escondida e sem premiar tempo já investido.
- [ ] Eu confirmei que nenhum alvo novo nasceu de uma deteção isolada,
      que o portão cresce com velocidade e tempo e que a confirmação
      não atrasa fuga de ameaça confirmada nem tag.
- [ ] Eu medi o tempo morto do próprio comando, limitei a previsão do
      próprio corpo e registei o erro de previsão antes de afirmar
      qualquer ganho.
- [ ] Eu verifiquei a fila de trabalho pela lei de Little e tratei
      qualquer incompatibilidade entre número em voo, ritmo de chegada e
      espera como defeito a explicar.
- [ ] Eu registei probabilidades antes do desfecho e reportei
      calibração e pontuação de Brier antes de chamar probabilidade a
      um peso de desenho.
- [ ] Eu declarei o retorno para a média esperado antes de atribuir uma
      melhoria a uma mudança feita depois de rondas extremas.
- [ ] Eu confirmei que nenhuma exploração de variantes aconteceu ao
      vivo e que nenhum comportamento mudou por aprendizagem não
      declarada.
- [ ] Eu confirmei que as transições comuns vivem uma vez no estado pai,
      que a hierarquia tem dois níveis no máximo e que a limpeza de
      papel e de ronda não está repetida por comportamento.
- [ ] Eu confirmei que qualquer formato binário tem medição que o
      justifique, versão, gamas verificadas, teste de ida e volta e
      disponibilidade confirmada no lugar.

### 11.3 O que o Ciclo 19 não promoveu

1. Os números de erro transversal, de confirmação do abandono, de M e
   de N, de teto de previsão, de espera média, de calibração e de bónus
   de exploração continuam a ser hipóteses de forma, e só se tornam
   valores do jogo depois de decisão do o diretor e de prova ao vivo.
2. Nenhuma biblioteca nova e nenhum sistema pesado foram adotados. A
   hierarquia foi aprendida apenas na forma rasa, o limite superior de
   confiança apenas fora do jogo ao vivo, a compensação do tempo morto
   apenas para o próprio corpo com erro medido e o tipo `buffer` apenas
   onde a alocação estiver medida.
3. A disponibilidade atual do tipo `buffer` e das suas funções no nosso
   lugar, bem como qualquer propriedade de autoridade que afete filas,
   comandos ou estado para o cliente, devem ser confirmadas na
   documentação oficial atual e no próprio lugar antes de qualquer
   aplicação, sem alterar nada por presunção.

---

**Fim das adições do Ciclo 19 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 12. Adições do Ciclo 20 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo vinte da pesquisa
contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com uma
regra anterior ou com uma ordem do o diretor, prevalece a ordem do o diretor e
depois a regra mais restritiva, até o Kurama esclarecer a colisão com o
o diretor.

### 12.1 Regras obrigatórias acrescentadas

140. A escolha entre destinos e ramos deve poder apresentar poucas
     rotas candidatas não dominadas, em que nenhuma é pelo menos tão boa
     em todos os objetivos declarados e melhor em pelo menos um, antes
     de a personalidade e o pior caso razoável escolherem entre elas.
     Uma soma ponderada única não deve ser a única forma de gerar
     candidatos, porque ela pode esconder a rota de compromisso
     equilibrado. O conjunto de candidatas tem teto, tolerância de
     aproximação e apenas dois ou três objetivos declarados, e nunca
     substitui o `PathfindingService`.
141. Uma porta ou uma plataforma com horário deve entrar na comparação
     de rotas pela função de chegada, que inclui a espera pela próxima
     abertura, e não por uma duração fixa. A procura de chegada mais
     cedo só pode presumir que o rótulo mais cedo domina os outros
     quando partir mais tarde nunca permitir chegar mais cedo; onde um
     impulso ou uma recarga quebrarem essa propriedade, a espera e o
     estado relevante têm de entrar explicitamente na procura. O horário
     só pode ser usado quando for um facto do mundo visível para os
     jogadores ou conhecimento do mapa aprovado pelo o diretor.
142. Cada mapa deve ser auditado fora do jogo quanto a pontos de
     articulação, que são os pontos cuja remoção parte o grafo tático
     validado em zonas desligadas, e quanto às componentes que continuam
     ligadas quando um ponto qualquer é removido. O resultado pertence
     ao desenho do mapa e deve ser entregue ao Jeff — Modelos e ao
     o diretor com medida. Quedas e ligações de sentido único têm de ser
     marcadas à parte e confirmadas por alcance dirigido, porque um
     anel no desenho pode não ser um anel percorrível.
143. A segurança estrutural de uma zona deve ser medida também pelo
     número de saídas independentes que a ligam a espaço aberto e pelo
     conjunto mínimo de portas que fecha essa zona, distinguindo rotas
     que não partilham passagem de rotas que não partilham ponto. Três
     corredores que convergem para a mesma porta são uma saída, e não
     três. Este número nasce fora do jogo, sobre o grafo validado, e ao
     vivo apenas ordena candidatos já percecionados; ele nunca prova
     onde o corredor está nem autoriza cálculo pesado a cada decisão.
144. A velocidade percecionada deve ser estimada com influência limitada
     de cada observação, por uma janela curta de posições legitimamente
     percecionadas e por uma mediana de deslocamentos entre pares ou por
     um filtro equivalente, para um salto isolado de replicação não
     arrastar a interceção nem a fuga. A janela e o número de pares têm
     teto às nossas velocidades, e uma mudança sustentada e coerente com
     as habilidades autorizadas pelo servidor continua a ter de ser
     acreditada sem atraso escondido.
145. Cada limiar de perceção deve ser escolhido e reportado pelas taxas
     de deteção verdadeira e de alarme falso que produz, pela frequência
     real do acontecimento e pelo custo relativo de falhar e de alarmar
     em falso. Mover um limiar troca um erro pelo outro e não deve ser
     apresentado como melhoria do detetor; melhorar o detetor é obter
     melhor evidência. O limiar de deteção faz parte dos direitos de
     perceção e é igual para todos os bots, e a personalidade só pode
     mudar a resposta depois da deteção.
146. O comando entregue ao movimento deve ter um único limitador de
     variação, aplicado na camada por onde todos os comandos passam,
     com tempo real entre amostras limitado a um teto e com a mudança do
     vetor inteiro escalada para a direção pedida não ser entortada. É
     proibido empilhar limitadores no cérebro e no movimento até a
     resposta atrasar sem medição. Congelar, mudar de papel e entregar
     o corpo a uma manobra repõem o estado do limitador e não esperam
     por ele.
147. A ordem de iteração de um dicionário em Luau nunca pode decidir uma
     escolha dos bots. Os candidatos devem ser percorridos por uma lista
     com identificador estável ou por chaves ordenadas, com regra total
     de desempate declarada. Quando vários candidatos bons estiverem
     dentro de uma margem pequena, o desempate pode ser o sorteio
     ponderado já registado, com o fluxo próprio do bot e com o
     resultado no diagnóstico; um desempate fixo que torne o bot
     previsível também deve ser declarado e justificado.
148. Cada pedido adiável de trabalho deve declarar um prazo de
     utilidade, e a fila deve ser ordenada pela folga restante até esse
     prazo, descontado o custo estimado do pedido. Um pedido cuja folga
     já é negativa deve ser descartado ou substituído antes de gastar
     servidor, e a admissão de trabalho novo deve recusar, adiar ou
     degradar quando a fila já não consegue cumprir os prazos. O
     envelhecimento continua a proteger o trabalho de fundo, a deteção
     da tag continua fora da fila e nenhuma garantia clássica de
     escalonamento pode ser prometida para cálculos que o nosso
     escalonador não consegue interromper.
149. Uma tendência de hábito dentro da ronda deve poder ser reposta para
     a incerteza quando a evidência acumulada de acontecimentos
     legitimamente observados passar um limiar declarado, com a soma de
     evidência a nunca descer abaixo de zero para períodos sem sinal não
     escavarem um buraco de hábito antigo. Uma observação isolada nunca
     repõe a tendência, a influência continua pequena e com teto, apenas
     dentro da ronda e sem perfil permanente, e o limiar tem de ser
     calibrado fora do jogo com o atraso de deteção e com os alarmes
     falsos reportados em conjunto.

### 12.2 Verificações acrescentadas à checklist

- [ ] Eu confirmei que as rotas candidatas não dominadas têm teto, têm
      poucos objetivos declarados e não substituem o
      `PathfindingService`.
- [ ] Eu confirmei que portas e plataformas com horário entraram pela
      função de chegada com espera, que o horário é um facto visível ou
      aprovado e que a propriedade de partir mais tarde nunca chegar
      mais cedo foi verificada antes de o rótulo mais cedo dominar.
- [ ] Eu confirmei que os pontos de articulação e as componentes do
      mapa nasceram de um grafo validado contra o alcance real, com
      sentidos únicos marcados à parte.
- [ ] Eu confirmei que as saídas contadas são independentes na passagem
      ou no ponto, conforme a pergunta declarada, e que nenhum número
      estrutural foi usado como prova da posição escondida do corredor.
- [ ] Eu confirmei que um salto isolado de replicação não arrasta a
      velocidade percecionada e que uma mudança sustentada e autorizada
      continua a ser acreditada.
- [ ] Eu reportei cada limiar de perceção com deteções verdadeiras,
      alarmes falsos, frequência do acontecimento e custo relativo dos
      dois erros, sem chamar melhoria do detetor a uma troca de erros.
- [ ] Eu confirmei que existe um único limitador de variação do comando,
      com tempo real limitado, sem entortar a direção e com reposição ao
      congelar, ao mudar de papel e ao entregar o corpo a uma manobra.
- [ ] Eu confirmei que nenhum empate foi resolvido pela ordem interna de
      um dicionário e que a regra de desempate está declarada e
      registada no diagnóstico.
- [ ] Eu confirmei que cada pedido adiável tem prazo de utilidade, que a
      fila ordena pela folga restante e que pedidos condenados são
      descartados antes de gastar servidor.
- [ ] Eu confirmei que nenhuma tendência de hábito foi reposta por uma
      observação isolada e que o limiar de mudança foi calibrado com
      atraso e alarmes falsos em conjunto.

### 12.3 O que o Ciclo 20 não promoveu

1. Os números de tolerância da fronteira de Pareto, de horários de
   portas e de plataformas, de limiares de perceção, de taxas de
   variação do comando, de prazos de utilidade e de limiar de mudança
   de hábito continuam a ser hipóteses de forma, e só se tornam valores
   do jogo depois de decisão do o diretor e de prova ao vivo.
2. Nenhuma biblioteca nova e nenhum sistema pesado foram adotados. A
   fronteira de Pareto foi aprendida apenas com teto e com poucos
   objetivos, as análises de articulação e de saídas independentes
   apenas fora do jogo sobre grafo validado, a ordem por prazo apenas
   com controlo de admissão e sem a garantia clássica, e a soma
   acumulada apenas para repor tendências dentro da ronda.
3. Os horários concretos de portas e de plataformas, a largura e a
   capacidade de cada passagem e o alcance dirigido de cada ligação de
   sentido único têm de ser confirmados no próprio lugar e com o Jeff —
   Modelos antes de qualquer aplicação, sem alterar nada por presunção.

---

**Fim das adições do Ciclo 20 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 13. Adições do Ciclo 21 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo vinte e um da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor.

### 13.1 Regras obrigatórias acrescentadas

150. As fronteiras duras declaradas, como paredes, bordas do espaço
     jogável e zonas de ameaça percecionada, devem poder ser
     defendidas por um filtro de segurança que entrega o comando
     seguro mais próximo do comando pedido, corrigindo apenas a
     componente que faria a margem encolher depressa demais. O filtro
     é aplicado uma só vez, na camada por onde todos os comandos
     passam, não escolhe destinos, não substitui o
     `PathfindingService` e não usa posições escondidas. Cada uso de
     folga, em que a margem pedida não é cumprida, fica registado no
     diagnóstico, e nenhuma garantia absoluta de segurança pode ser
     prometida sem prova no nosso corpo e nas nossas velocidades.
151. As passagens estreitas nomeadas, as ligações de parkour e as
     plataformas devem poder ser reservadas no espaço e no tempo,
     com instante de entrada, instante de saída e prazo de validade,
     distinguindo o conflito de ocupar o mesmo sítio no mesmo
     instante do conflito de atravessar a mesma passagem em sentidos
     opostos. A prioridade é dinâmica e declarada, pela ameaça
     percecionada, pelo tempo de espera e pelo papel, e nunca uma
     ordem fixa. Toda a reserva expira e é libertada na mudança de
     papel ou de ronda, e nenhuma reserva prova a posição de um
     corredor escondido nem autoriza uma tabela de reservas do mapa
     inteiro.
152. A previsão de um alvo percecionado deve poder manter poucos
     regimes de movimento nomeados, como corrida sustentada, viragem
     sustentada e movimento aéreo ou de impulso já autorizado pelo
     servidor, cada um com probabilidade própria e com transições
     declaradas entre regimes. As probabilidades somam um, uma
     observação isolada não troca o regime e a previsão entregue à
     interceção declara a incerteza da mistura. O regime de impulso
     só ganha probabilidade depois de o movimento ser observado ou
     confirmado pelo servidor, nunca a partir do input do jogador.
153. Cada comportamento deve declarar se deve ser legível ou se pode
     ser enganador. Um bot que coopera, que cede uma passagem ou que
     se compromete com uma saída em nome da equipa deve tornar esse
     compromisso visível cedo, com um desvio inicial limitado e
     medido pelo instante em que um observador distingue a escolha.
     Uma finta declarada continua a poder esconder a intenção com
     movimento verdadeiro, mas ela é uma decisão nomeada e nunca o
     resultado acidental de um caminho ambíguo. Movimento previsível
     e movimento legível não devem ser tratados como a mesma coisa.
154. Um olhar que não encontra o alvo deve atualizar as hipóteses de
     crença conforme a probabilidade de deteção desse olhar,
     incluindo fração visível do corpo, duração e oclusão conhecida,
     multiplicando a hipótese observada pela probabilidade de falha e
     renormalizando o conjunto. Um olhar fraco reduz pouco e um olhar
     exaustivo reduz muito. A atualização envelhece e expira com a
     crença, e nenhum olhar pode ser declarado melhor do que foi a
     partir da posição escondida do corredor.
155. Quando várias deteções plausíveis se sobrepõem, como acontece
     com clones e cópias, a associação deve ser resolvida em conjunto
     dentro do pequeno grupo que se sobrepõe, com cada deteção a
     pertencer a no máximo um rastro e com probabilidades marginais
     guardadas no diagnóstico. A mistura de probabilidades pondera a
     crença e nunca cria um destino físico médio entre corpos. Quando
     a ambiguidade for alta, as hipóteses ficam separadas, com prazo
     curto, até uma observação as distinguir.
156. O comando seguinte deve ser escolhido apenas entre comandos
     alcançáveis a partir do comando atual dentro do envelope real do
     corpo, simulando trajetórias curtas e recusando comandos que já
     não permitem parar ou desviar antes do obstáculo conhecido.
     Apenas o primeiro comando da melhor trajetória é entregue, e o
     passo seguinte replaneia. O número de amostras e o horizonte têm
     teto medido às nossas velocidades, o caminho global continua a
     ser do `PathfindingService` e a deteção da tag nunca espera por
     esta camada.
157. Quando vários bots estiverem sem progresso ao mesmo tempo, o
     diagnóstico deve poder desenhar o grafo de esperas entre quem
     espera e quem detém a passagem, a reserva ou o espaço em falta,
     e procurar um ciclo dirigido nesse grafo. Existindo ciclo, uma
     só vítima escolhida pelo menor custo cede, recua para um ponto de
     espera válido ou troca de destino, e a escolha fica registada.
     Sem ciclo, ninguém é obrigado a recuar por uma fila legítima, e
     um jogador humano nunca é a vítima a mover: se o ciclo incluir um
     humano, o bot é quem cede.
158. Se os bots usarem um dia atores de Luau paralelo, contadores,
     orçamentos e quotas em memória partilhada devem usar as
     primitivas atómicas adequadas, porque ler, calcular e escrever
     não é uma operação atómica e perde incrementos em silêncio.
     Transformações de estado partilhado são aplicadas atomicamente
     sobre a chave inteira e tabelas de configuração partilhadas
     viajam como instantâneos congelados. Esta regra é condicional e
     não autoriza migrar os bots para Luau paralelo por iniciativa
     própria, e as propriedades atuais das primitivas devem ser
     confirmadas na documentação oficial atual antes de qualquer uso.
159. Cada contrato entre o Bote — Bots e outra área deve declarar os
     tipos dos dados que atravessam a fronteira, incluindo a
     possibilidade de ausência quando ela existir, com os tipos
     partilhados exportados pelo módulo dono do contrato. Dados vindos
     de clientes, de atributos ou de módulos não tipados entram como
     desconhecidos e só são usados depois de verificados. É proibido
     converter à força para calar o verificador de tipos, e a adoção
     da verificação estrita em ficheiros existentes é feita por zonas
     atribuídas, sem reescrever ficheiros inteiros sem ordem do
     o diretor.

### 13.2 Métodos proibidos acrescentados

23. É proibido empilhar um filtro de segurança por barreira sobre o
    steering contextual e sobre o limitador de variação do comando
    sem declarar qual camada manda em cada fronteira, porque três
    correções sucessivas atrasam a resposta e tornam impossível saber
    qual delas desviou o bot.
24. É proibido reservar o mapa inteiro no espaço e no tempo ou manter
    reservas sem prazo de validade, porque às nossas velocidades uma
    reserva velha bloqueia passagens livres e transforma coordenação
    em paragem sem explicação.
25. É proibido fundir deteções ambíguas num destino físico médio entre
    dois corpos, porque esse ponto pode cair dentro de uma parede e
    faz o bot perseguir um fantasma que nenhum jogador ocupa.
26. É proibido amostrar comandos que o corpo não consegue executar a
    seguir, como inversões instantâneas, para pontuar trajetórias,
    porque a decisão passa a parecer boa no papel e impossível no
    jogo.
27. É proibido fazer todos os bots de um bloqueio mútuo executarem a
    escada de recuperação ao mesmo tempo, porque os desvios se anulam
    e destroem a ordem que permitiria a fila andar.
28. É proibido atualizar estado partilhado entre atores pelo padrão
    ler, calcular e escrever, porque ele perde incrementos e
    transformações em silêncio exatamente quando o servidor está sob
    carga.
29. É proibido usar o tipo que desliga a verificação, ou uma conversão
    forçada, numa fronteira entre áreas apenas para calar o
    verificador de tipos, porque isso transforma um erro apanhável em
    tempo de análise num erro silencioso em jogo.

### 13.3 Verificações acrescentadas à checklist

- [ ] Eu confirmei que cada barreira de segurança nasce de geometria
      conhecida ou de ameaça percecionada, que o filtro corrige o
      mínimo necessário uma só vez e que cada uso de folga ficou
      registado.
- [ ] Eu confirmei que apenas recursos escassos nomeados são
      reservados, com entrada, saída e prazo, com prioridade dinâmica
      declarada e com libertação na mudança de papel ou de ronda.
- [ ] Eu confirmei que os regimes de movimento previstos têm
      probabilidades que somam um, que uma observação isolada não
      troca o regime e que nenhum regime nasceu do input do jogador.
- [ ] Eu declarei se cada comportamento deve ser legível ou pode ser
      enganador, e confirmei que o compromisso cooperativo se torna
      visível cedo sem parecer um erro de navegação.
- [ ] Eu confirmei que cada olhar vazio atualizou as hipóteses pela
      sua probabilidade de deteção declarada e que o conjunto foi
      renormalizado, sem apagar hipóteses à mão.
- [ ] Eu confirmei que a associação de deteções sobrepostas respeita a
      exclusividade conjunta, que as probabilidades marginais estão no
      diagnóstico e que nenhum destino médio entre corpos foi criado.
- [ ] Eu confirmei que os comandos amostrados são alcançáveis pelo
      corpo, que comandos sem paragem ou sem desvio possível foram
      recusados e que amostras e horizonte têm teto medido.
- [ ] Eu confirmei que um bloqueio de vários bots foi lido pelo grafo
      de esperas, que só uma vítima cedeu quando existia ciclo e que
      nenhum humano foi tratado como vítima a mover.
- [ ] Eu confirmei que nenhum estado partilhado entre atores é
      atualizado por ler, calcular e escrever, e que configurações
      partilhadas viajam congeladas.
- [ ] Eu confirmei que os contratos entre áreas declaram tipos e
      ausências possíveis, que dados externos entraram como
      desconhecidos verificados e que nenhuma conversão forçada calou
      o verificador.

### 13.4 O que o Ciclo 21 não promoveu

1. Os números de margens e de taxas das barreiras, de prazos das
   reservas, de probabilidades de transição entre regimes, de desvio
   de legibilidade, de probabilidades de deteção, de amostras e de
   horizonte da janela dinâmica continuam a ser hipóteses de forma, e
   só se tornam valores do jogo depois de decisão do o diretor e de prova
   ao vivo.
2. A varredura ordenada conhecida como sweep and prune foi avaliada e
   rejeitada para os nossos doze participantes, porque o filtro barato
   já registado resolve o problema com menos estado e menos formas de
   falhar. A procura em base de dados de movimento e a inertialização
   de animações já estavam registadas e não foram contadas como
   aprendizagem nova.
3. Nenhuma biblioteca nova e nenhum sistema pesado foram adotados. O
   filtro de barreira foi aprendido como correção mínima de fronteiras
   duras, as reservas apenas para recursos escassos nomeados, os
   regimes de movimento apenas em número pequeno e percecionado, a
   associação conjunta apenas dentro do grupo que se sobrepõe e a
   janela dinâmica apenas como execução do próximo troço do caminho.
4. As propriedades atuais das primitivas de memória partilhada e da
   verificação estrita de tipos devem ser confirmadas na documentação
   oficial atual e no próprio lugar antes de qualquer aplicação, sem
   alterar nada por presunção.

---

**Fim das adições do Ciclo 21 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 14. Adições do Ciclo 22 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo vinte e dois da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor.

### 14.1 Regras obrigatórias acrescentadas

160. A região onde um alvo percecionado pode estar num horizonte curto
     deve poder ser calibrada por conjuntos de previsão conformais,
     com resíduos de previsões feitas apenas a partir de observações
     legitimamente percecionadas e com dados de calibração separados
     dos dados usados para afinar a previsão. O nível de cobertura, o
     horizonte e o estrato de calibração devem ser declarados, e a
     garantia só pode ser invocada quando os casos de calibração e o
     caso futuro forem permutáveis. Um conjunto calibrado grande manda
     procurar ou guardar saídas, e nunca deve ser resumido a um ponto
     exato para fingir certeza.
161. Entre rotas candidatas cujo tempo não exceda uma tolerância
     declarada face à rota mais rápida, deve existir uma candidata que
     maximize a passagem mais estreita, medida pela folga livre para
     além do corpo real do bot no grafo tático validado. A largura
     ordena candidatas e nunca autoriza um desvio sem limite de tempo,
     e o caminho físico continua a ser encontrado pelo
     `PathfindingService`.
162. Cada mapa deve ser lido também pela pergunta de saber se o número
     de apanhadores da ronda chega para garantir captura no modelo de
     perseguição sobre o grafo tático validado, distinguindo zonas em
     forma de árvore, anéis que exigem os dois apanhadores e desenhos
     que pedem mais apanhadores do que os disponíveis. O resultado é um
     diagnóstico do desenho do mapa para o Jeff — Modelos e para o
     o diretor, com as hipóteses do modelo declaradas, e nunca uma
     garantia de captura no jogo real nem uma culpa atribuída à
     inteligência artificial.
163. Quando nenhum corredor tiver sido percecionado, a procura dos
     apanhadores deve ser ordenada pelo tempo sem visita dos pontos
     táticos, ponderado pela importância da saída e pela crença atual,
     com interrupção imediata quando uma perceção verdadeira aparecer.
     A escolha entre ciclo partilhado com espaçamento e repartição em
     territórios deve ser medida fora do jogo em cada mapa, o desempate
     entre pontos quase iguais pode variar entre opções boas para a
     patrulha não virar um relógio aprendível, e os instantes de visita
     da equipa nunca provam a posição de um corredor escondido.
164. A matemática pura de decisão deve ter relações metamórficas
     declaradas entre casos relacionados, incluindo espelhar ou rodar o
     cenário, trocar a ordem dos candidatos, mudar nome e aparência sem
     mudar a decisão, bloquear uma passagem sem tornar a rota mais
     rápida e aproximar a ameaça percecionada sem tornar o mesmo
     destino mais seguro com tudo o resto igual. Uma relação violada é
     um defeito com caso de regressão mínimo fora do jogo publicado, e
     uma relação cumprida prova apenas consistência, nunca qualidade
     completa da decisão.
165. A afinação de poucos parâmetros contínuos fora do jogo deve poder
     usar otimização bayesiana, com um modelo substituto que preveja
     valor e incerteza, com uma função de aquisição que equilibre
     aproveitar e explorar, com o objetivo aprovado pelo o diretor, com as
     métricas de guarda como restrições, com repetições que meçam o
     ruído da simulação e com validação em mapas e sementes que a
     afinação não viu. Nenhuma afinação assim obtida entra no jogo sem
     decisão do o diretor e sem prova ao vivo, e nenhuma aprendizagem
     acontece nas rondas reais dele.
166. As personalidades dos bots devem poder nascer de um arquivo de
     elites por qualidade e diversidade construído fora do jogo, com
     dimensões de característica de comportamento aprovadas pelo
     o diretor e com a melhor combinação guardada em cada célula sob as
     mesmas métricas de guarda. As células vazias devem ser reportadas
     como combinações que o desenho atual não realiza bem. Nenhuma
     dimensão do arquivo pode ser velocidade, raio de tag, recarga ou
     direito de perceção, e o o diretor escolhe quais personalidades
     entram no jogo.
167. Cada métrica de equilíbrio deve declarar a sua unidade de
     experiência, que é a ronda, a sessão ou o servidor conforme a
     pergunta, e deve reportar quantas unidades independentes a
     sustentam. Tags, bots e jogadores da mesma ronda nunca contam como
     observações independentes, e qualquer comparação aprovada pelo
     o diretor entre um comportamento novo e o anterior alterna rondas
     inteiras, em vez de misturar os dois comportamentos na mesma ronda
     como se metade fosse um controlo limpo.
168. Uma mudança que promete apenas não estragar o equilíbrio deve ser
     julgada por não inferioridade ou por equivalência, com a margem de
     degradação aceitável declarada pelo o diretor antes da observação e
     com um veredito de três estados: não inferior dentro da margem,
     pior do que a margem ou inconclusivo por falta de rondas. Não
     encontrar diferença nunca pode ser escrito como prova de que nada
     mudou, um resultado inconclusivo nunca pode ser escrito como prova
     de dano, e a margem nunca pode ser alargada depois de ver o
     intervalo.
169. Estimativas do mesmo estado que possam partilhar informação, como
     visão, audição aproximada e memória da última posição vista, devem
     ser fundidas por uma combinação convexa das precisões quando a
     correlação entre os erros for desconhecida, com pesos não
     negativos que somam um e com alinhamento no mesmo instante. A
     fusão por soma de precisões fica reservada para independência
     demonstrável, e uma incerteza que desce sem nenhuma observação
     nova deve ser tratada no diagnóstico como suspeita de dupla
     contagem.

### 14.2 Métodos proibidos acrescentados

30. É proibido invocar uma garantia de cobertura conformal onde os
    dados de calibração já não representam o mapa, o regime ou o
    jogador atual, ou onde os mesmos dados afinaram a previsão e
    calibraram o conjunto, porque a garantia deixa de valer exatamente
    quando ela é citada.
31. É proibido maximizar a largura de uma rota sem tolerância de tempo
    declarada, porque o bot passaria a dar voltas absurdas por espaço
    aberto enquanto a ameaça o apanha pelo caminho direto.
32. É proibido citar o número de apanhadores do grafo como garantia de
    captura ou de fuga no jogo real, porque o modelo presume turnos,
    visão total e captura no mesmo ponto, e nenhuma dessas hipóteses é
    uma regra do nosso jogo.
33. É proibido contar tags, bots ou jogadores da mesma ronda como
    observações independentes para estreitar um intervalo, e é proibido
    mudar a unidade de experiência depois de ver os dados.
34. É proibido declarar uma mudança segura porque um teste de diferença
    não encontrou diferença, sem margem de não inferioridade declarada
    antes da observação e sem o veredito inconclusivo quando faltarem
    rondas.

### 14.3 Verificações acrescentadas à checklist

- [ ] Eu confirmei que cada conjunto de previsão declara cobertura,
      horizonte e estrato, que a calibração é separada da afinação e
      que nenhuma garantia foi invocada sem permutabilidade defensável.
- [ ] Eu confirmei que a candidata mais larga respeita a tolerância de
      tempo declarada e que a folga foi medida contra o corpo real e
      contra o alcance real do mapa.
- [ ] Eu confirmei que qualquer leitura do número de apanhadores do
      grafo declara as hipóteses do modelo e foi entregue como
      diagnóstico do mapa, e não como garantia do jogo.
- [ ] Eu confirmei que a procura sem alvo é ordenada pelo tempo sem
      visita ponderado, que a patrulha não é um relógio aprendível e
      que uma perceção verdadeira a interrompe de imediato.
- [ ] Eu confirmei as relações metamórficas de simetria, de ordem, de
      nome e aparência, de bloqueio e de monotonicidade, e transformei
      cada violação num caso de regressão mínimo.
- [ ] Eu confirmei que qualquer afinação fora do jogo declara objetivo,
      guardas, ruído medido e validação em mapas e sementes não vistos,
      sem aprendizagem nas rondas reais do o diretor.
- [ ] Eu confirmei que cada personalidade proposta é elite na sua
      célula de características aprovadas, que as células vazias foram
      reportadas e que nenhuma dimensão altera regras iguais para
      todos.
- [ ] Eu declarei a unidade de experiência de cada métrica, contei as
      unidades independentes e não tratei a mesma ronda como muitas
      observações.
- [ ] Eu confirmei que cada promessa de não estragar tem margem
      declarada antes da observação e veredito honesto de três estados.
- [ ] Eu confirmei que nenhuma fusão de estimativas contou a mesma
      informação duas vezes e que a incerteza nunca desceu sem
      observação nova sem ficar registada.

### 14.4 O que o Ciclo 22 não promoveu

1. Os números de cobertura e de horizonte dos conjuntos conformais, de
   tolerância de tempo da rota mais larga, de pesos de importância da
   patrulha, de parâmetros e de objetivo da afinação, de dimensões do
   arquivo de personalidades, de margens de não inferioridade e de
   pesos de fusão continuam a ser hipóteses de forma, e só se tornam
   valores do jogo depois de decisão do o diretor e de prova ao vivo.
2. A biblioteca de vetores do Luau, as curvas clotóides, o equilíbrio
   de resposta quantal, a cobertura máxima gananciosa e a aleatorização
   de domínio na simulação foram avaliados e não foram promovidos,
   pelas razões registadas nas lacunas do ciclo vinte e dois da
   pesquisa contínua. Nenhuma biblioteca nova foi adotada neste ciclo.
3. As garantias do modelo de perseguição sobre o grafo e da previsão
   conformal valem apenas sob as hipóteses declaradas de cada modelo.
   A disponibilidade atual da biblioteca de vetores no nosso lugar e
   qualquer propriedade do motor que afete calibração, patrulha ou
   fusão de estimativas devem ser confirmadas na documentação oficial
   atual e no próprio lugar antes de qualquer aplicação, sem alterar
   nada por presunção.

---

**Fim das adições do Ciclo 22 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 15. Adições do Ciclo 23 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo vinte e três da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são melhores
do que o método anterior. Elas não apagam nem substituem as regras
anteriores, não alteram o jogo, não publicam nenhuma versão e não afirmam
prova ao vivo. Quando uma regra nova parecer colidir com uma regra anterior
ou com uma ordem do o diretor, prevalece a ordem do o diretor e depois a regra
mais restritiva, até o Kurama esclarecer a colisão com o o diretor.

### 15.1 Regras obrigatórias acrescentadas

170. As ligações de parkour e de alcance que ninguém desenhou devem
     poder ser descobertas fora do jogo publicado por um roteiro
     probabilístico amostrado, com amostras validadas contra o corpo
     real do bot, com o movimento local correspondente à manobra real e
     com cada ligação candidata entregue ao Jeff — Modelos e ao o diretor
     para aprovação antes de virar ligação desenhada no mapa. O roteiro
     nunca substitui o `PathfindingService` em jogo, e uma ligação não
     encontrada por amostragem finita nunca prova que a ligação não
     existe, sobretudo em passagens estreitas.
171. Antes de afinar parâmetros fora do jogo, a sensibilidade do
     resultado a cada parâmetro deve poder ser medida ao longo de todo
     o intervalo aprovado, distinguindo o efeito de cada parâmetro
     sozinho do efeito dele incluindo interações. Parâmetros com efeito
     total desprezável dentro dos intervalos declarados devem ser
     congelados durante a afinação, e parâmetros que só importam em
     interação devem ser afinados em conjunto. Nenhum índice de
     sensibilidade escolhe o valor que o o diretor deve aprovar.
172. As comparações de variantes fora do jogo devem emparelhar as
     repetições com as mesmas entradas aleatórias correspondentes,
     sincronizadas por significado em fluxos separados por fonte de
     sorte, e devem reportar as diferenças dentro de cada par e a
     correlação observada. A validação final continua a exigir sementes
     novas que nenhuma variante viu, e o emparelhamento nunca manipula
     as rondas reais do o diretor sem ordem expressa dele.
173. Quando uma tarefa autorizar telemetria de diagnóstico sobre a ronda
     inteira, as decisões guardadas devem poder ser uma amostra uniforme
     de tamanho fixo mantida por reservatório, por estrato declarado e
     com o contador total de cada estrato. Acontecimentos raros e graves
     mantêm contadores e registo próprios, porque uma amostra uniforme
     pode não conter nenhum deles, e uma mudança de mapa, de regime ou
     de versão exige estratos separados ou um reservatório novo.
174. Qualquer monitorização estatística que possa ser espreitada
     repetidamente deve usar um instrumento válido em qualquer instante
     de paragem, com hipótese, nível, construção e unidade de experiência
     declarados antes da observação. Evidência dependente nunca é
     multiplicada como se fosse independente, e evidência contra uma
     hipótese declarada nunca é, por si só, prova de que uma mudança é
     boa para o jogo.
175. O tempo até ser apanhado deve ser lido com os destinos que competem
     pelo mesmo participante, incluindo acabar o tempo da ronda, sair da
     ronda e terminar por outra regra aprovada, reportando a
     probabilidade acumulada de cada destino e distinguindo-a da taxa
     instantânea de captura entre quem ainda está em jogo. Um destino
     concorrente nunca é tratado como censura comum para inflacionar a
     probabilidade de captura.
176. A máquina de estados, os papéis, as épocas e os cooldowns devem ter
     um modelo de referência pequeno, escrito a partir da especificação
     e mantido fora do jogo publicado, a partir do qual sequências de
     acontecimentos legais e ilegais são geradas e comparadas passo a
     passo com a implementação. A cobertura deve declarar estados,
     transições e pares de transições exercitados, e cada divergência
     deve ser encolhida até ao caso mínimo e guardada como teste de
     regressão com nome próprio.
177. Quando dois bots, ou um bot e um jogador humano, tiverem de
     convergir sem comunicação nova, a coordenação deve poder nascer de
     convenções focais simples, estáveis e aprendíveis ao jogar, usadas
     apenas como desempate entre opções quase iguais em segurança e em
     tempo. Uma convenção focal nunca vence uma ameaça percecionada,
     nunca é um padrão secreto e nunca prova a posição escondida de um
     corredor.
178. O diagnóstico de uma decisão importante deve poder declarar a
     margem até à segunda opção e a menor mudança plausível num fator
     percecionado que teria trocado a escolha, verificada pela mesma
     matemática pura de decisão e fora do caminho quente. Quando várias
     mudanças mínimas existirem, o diagnóstico deve dizê-lo, e nenhum
     contrafactual pode mexer em informação escondida nem em regras
     iguais para todos para fabricar uma explicação.
179. Uma lista nova de tamanho final conhecido ou com teto pequeno
     declarado, construída num caminho quente medido, deve poder ser
     pré-dimensionada em Luau para evitar redimensionamentos repetidos,
     preenchendo todos os lugares ou guardando a contagem à parte sem
     confiar no comprimento sobre lugares vazios. A semântica atual da
     função deve ser confirmada na documentação oficial atual e no
     próprio lugar, e o ganho deve ser medido antes e depois, porque
     pré-alocar sem necessidade desperdiça memória e complexidade.

### 15.2 Métodos proibidos acrescentados

35. É proibido citar um roteiro amostrado finito como prova de que uma
    zona ou uma ligação é inalcançável, e é proibido instalar ligações
    descobertas por amostragem no mapa sem validação da manobra e sem
    aprovação de quem manda na área, porque a amostragem falha
    precisamente nas passagens estreitas e uma ligação no papel não prova
    que o corpo lá passa a correr.
36. É proibido comparar variantes simuladas em situações diferentes e
    anunciar a diferença como melhoria do cérebro, quando o desenho
    emparelhado estava disponível, e é proibido declarar um parâmetro
    irrelevante para sempre a partir de um índice medido num intervalo
    estreito, porque a sorte de amostragem e o intervalo escolhido
    passariam a decidir pelo desenho.
37. É proibido espreitar repetidamente um teste clássico de tamanho fixo
    e citar o primeiro instante favorável como se esse instante tivesse
    sido marcado antes da observação, e é proibido multiplicar evidência
    dependente como se fosse independente, porque ambas as práticas
    fabricam certeza que os dados não contêm.
38. É proibido tratar o fim do tempo, a saída da ronda ou outro destino
    concorrente como censura comum na probabilidade de ser apanhado,
    porque essa conta finge que quem já saiu ainda podia ser apanhado e
    inflaciona exatamente o número que se quer medir.
39. É proibido copiar o modelo de referência dos testes a partir do
    código que ele deve verificar, e é proibido apresentar uma única
    explicação contrafactual como causa única quando existem várias
    mudanças mínimas equivalentes, porque o primeiro erro faz o teste
    concordar com o defeito e o segundo transforma uma escolha do
    diagnóstico numa falsa certeza sobre a decisão.

### 15.3 Verificações acrescentadas à checklist

- [ ] Eu confirmei que qualquer roteiro amostrado foi construído fora do
      jogo publicado, com corpo, manobra, amostras, semente e fraqueza em
      passagens estreitas declarados, e que nenhuma ausência de ligação
      foi escrita como prova de impossibilidade.
- [ ] Eu confirmei que a afinação fora do jogo mediu primeiro a
      sensibilidade de cada parâmetro, incluindo interações, dentro dos
      intervalos aprovados, e que parâmetros congelados o foram apenas
      dentro desses intervalos.
- [ ] Eu confirmei que as variantes comparadas enfrentaram as mesmas
      situações simuladas correspondentes, com fluxos sincronizados por
      significado, e que a validação final usou sementes novas.
- [ ] Eu confirmei que qualquer amostra de diagnóstico representa a ronda
      inteira sem enviesamento temporal, declara estratos e denominadores
      e não substitui os contadores dos acontecimentos raros e graves.
- [ ] Eu confirmei que qualquer monitorização espreitada usa um
      instrumento válido em qualquer instante de paragem, com hipótese,
      nível, construção, dependência e unidade de experiência declarados
      antes da observação.
- [ ] Eu confirmei que o tempo até ser apanhado separa os destinos
      concorrentes, distingue probabilidade acumulada de taxa instantânea
      e nunca trata um destino concorrente como censura comum.
- [ ] Eu confirmei que as sequências de teste nasceram de um modelo de
      referência escrito a partir da especificação, que a cobertura de
      estados, de transições e de pares foi declarada e que cada
      divergência foi encolhida e guardada como regressão.
- [ ] Eu confirmei que qualquer convenção focal é simples, estável,
      aprendível ao jogar e usada apenas como desempate entre opções
      quase iguais, sem vencer ameaça percecionada nem provar posição
      escondida.
- [ ] Eu confirmei que qualquer explicação contrafactual é válida,
      próxima, esparsa e acionável, que foi verificada pela mesma função
      de decisão e que mudanças mínimas equivalentes foram declaradas.
- [ ] Eu confirmei que qualquer pré-dimensionamento de tabela tem tamanho
      conhecido, está num caminho quente medido, não confia no comprimento
      sobre lugares vazios e tem ganho medido antes e depois.

### 15.4 O que o Ciclo 23 não promoveu

1. Os números de amostras do roteiro, de intervalos de sensibilidade, de
   tamanho de reservatório, de nível e de construção de evidência
   sequencial, de destinos concorrentes, de cobertura de testes, de
   convenções focais, de fatores contrafactuais e de tamanhos
   pré-alocados continuam a ser hipóteses de forma, e só se tornam
   valores do jogo depois de decisão do o diretor e de prova ao vivo.
2. O desenho por hipercubo latino e a amostragem por importância para
   acontecimentos raros foram avaliados e não foram promovidos, pelas
   razões registadas nas lacunas do ciclo vinte e três da pesquisa
   contínua. Nenhuma biblioteca nova foi adotada neste ciclo.
3. As garantias do roteiro amostrado, dos índices de sensibilidade e da
   evidência sequencial valem apenas sob os modelos, os intervalos e as
   dependências declarados. A semântica atual de `table.create` no nosso
   lugar deve ser confirmada na documentação oficial atual antes de
   qualquer aplicação, sem alterar nada por presunção.

---

**Fim das adições do Ciclo 23 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 16. Adições do Ciclo 24 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo vinte e quatro
da pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor.

### 16.1 Regras obrigatórias acrescentadas

180. O plano do bot e a arbitragem do comando devem estar separados.
     Um único nó de saída decide qual comando chega ao corpo em cada
     instante, e um reflexo validado pode suprimir temporariamente o
     comando deliberativo, substituindo-o por um comando seguro, ou
     pode inibir temporariamente esse comando quando não existir um
     substituto seguro. Cada supressão e cada inibição têm prioridade,
     prazo, condição de libertação e registo no diagnóstico. A decisão
     pode continuar a percecionar e a planear durante a intervenção,
     mas nunca pode mandar no corpo ao mesmo tempo que o reflexo. A
     mudança de papel e a mudança de ronda limpam todas as supressões
     e inibições.
181. O tempo de aquisição da mira de uma habilidade deve depender do
     deslocamento angular necessário e da tolerância angular útil da
     habilidade, calculados apenas a partir daquilo que o bot
     percecionou, com crescimento logarítmico na razão entre
     deslocamento e tolerância. A personalidade pode mudar a
     inclinação dessa relação dentro de limites aprovados, mas nunca
     pode mudar alcance, raio de acerto, recarga nem direitos de
     perceção. As constantes de outras tarefas e de outros
     dispositivos não podem ser copiadas para os nossos bots sem
     aprovação do o diretor e prova ao vivo.
182. O atraso de escolha deve aplicar-se apenas a decisões que
     escolhem entre alternativas percecionadas e plausíveis, como
     trocar de alvo, escolher uma saída de fuga ou gastar uma
     habilidade, e deve crescer de forma logarítmica com o número ou
     com a incerteza dessas alternativas. O movimento já decidido, o
     seguimento do caminho e a deteção da tag não recebem atraso de
     escolha, porque eles não são escolhas novas. Alternativas
     escondidas nunca entram na conta, e respostas muito praticadas e
     compatíveis podem ter crescimento menor quando isso for aprovado
     e provado ao vivo.
183. A memória de trabalho do bot deve ter uma capacidade pequena e
     declarada, contada em blocos percecionados e não apenas em objetos
     isolados. Um corredor isolado, um grupo próximo percebido como
     ameaça coletiva e um marco com uma direção podem ocupar,
     respetivamente, um bloco cada um. Quando a capacidade encher, a
     memória menos saliente e menos recente expira primeiro, sem apagar
     o alvo atual nem uma ameaça iminente percecionada. A capacidade
     pode variar por personalidade dentro de limites aprovados, mas
     nunca pode mudar velocidades, recargas, raio de tag nem direitos
     de perceção, e nenhum número de blocos é uma lei rígida sem prova
     ao vivo.
184. A auditoria de navegação deve distinguir marcos próximos, que
     assinalam uma viragem num cruzamento, de marcos distantes, que
     permitem recuperar a orientação depois de um impulso, de uma queda
     ou de uma saída de plataforma. Quando um erro humano de navegação
     for desenhado, ele deve ser mais provável num cruzamento ambíguo e
     sem marco distinto do que num troço reto e bem assinalado. Um
     cruzamento confuso deve ser reportado como possível problema do
     mapa ao Jeff — Modelos e ao o diretor, e nenhum marco novo entra no
     mapa sem aprovação do o diretor.
185. Sob pressão de prazo declarada, uma decisão pode parar na
     primeira candidata que ultrapassar um nível de aspiração
     aprovado, em vez de avaliar todas as candidatas até encontrar a
     melhor. Os vetos duros de segurança, de justiça e de regra do jogo
     aplicam-se antes da aceitação e nunca são baixados pelo nível de
     aspiração. Se nenhuma candidata ultrapassar o nível, o bot usa a
     melhor candidata encontrada ou a alternativa de movimento já
     registada. A ordem de geração das candidatas tem de ser declarada
     e registada, e deve ser variada por semente quando a ordem não
     tiver significado tático.
186. Cada trabalho periódico dos bots deve declarar período, prazo de
     utilidade, custo máximo observado ou declarado e bloqueio que
     pode sofrer ou causar, antes de receber prioridade e desfasamento
     no escalonador. A análise clássica de escalonabilidade por
     período serve como auditoria conservadora e como sinal de alarme,
     porque as suas hipóteses de independência, de preempção, de prazo
     igual ao período e de custo máximo conhecido podem não valer no
     nosso servidor. Ultrapassar um limite suficiente de utilização
     não prova que um prazo vá falhar, e ficar abaixo dele não prova
     que o motor cumpra os prazos sem medição do tempo de resposta e do
     atraso real.
187. Antes de analisar telemetria para concluir que uma mudança de
     bots causou um efeito, o Bote deve desenhar o grafo causal
     assumido e declarar qual é a mudança, qual é o resultado e quais
     variáveis são causas anteriores, mediadores, colisores ou
     consequências. O conjunto de ajuste ou de estratificação nasce
     desse grafo, e não da regra de ajustar por tudo o que foi medido.
     Condicionar num mediador pode apagar parte do efeito real, e
     selecionar apenas rondas ou acontecimentos que passaram por um
     efeito comum pode criar uma associação falsa. As causas não
     medidas assumidas devem ficar declaradas.
188. Qualquer recompensa inferida a partir de rastos de jogadores deve
     ser tratada apenas como uma família de hipóteses fora do jogo,
     porque muitas recompensas diferentes explicam as mesmas
     demonstrações finitas e podem discordar em situações nunca
     demonstradas. O Bote deve guardar várias ponderações compatíveis
     quando elas existirem, medir onde elas discordam e usar essa
     discordância para formular perguntas ao o diretor ou testes ao vivo.
     Nenhuma recompensa inferida pode ser apresentada como o motivo
     verdadeiro do jogador, nem pode revelar intenção escondida,
     posição escondida ou identidade de clone durante uma ronda.
189. As leis que dependem da ordem dos acontecimentos devem poder ser
     vigiadas por monitores temporais pequenos e declarados, sem
     construir um motor geral de lógica temporal. Cada monitor regista
     veredito satisfeito, violado ou inconclusivo, e o inconclusivo
     nunca é contado como sucesso. Toda a propriedade de vivacidade
     monitorizada precisa de um prazo declarado e aprovado, e os
     estados legítimos de espera, de congelamento e de manobra têm de
     estar declarados na propriedade para o monitor não produzir
     alarmes falsos.

### 16.2 Métodos proibidos acrescentados

40. É proibido deixar um reflexo suprimir ou inibir o comando
    deliberativo sem prazo, sem condição de libertação ou fora do
    único nó de saída, porque um reflexo sem fim passa a ser um segundo
    cérebro escondido a mandar no corpo.
41. É proibido copiar constantes das leis de Fitts e de Hick-Hyman, ou
    transformar a capacidade de memória de trabalho num número rígido
    de objetos, sem aprovação do o diretor e sem prova ao vivo, porque
    essas leis descrevem tendências em tarefas próprias e a memória
    humana conta blocos recodificados, e não apenas objetos isolados.
42. É proibido contar alternativas escondidas no atraso de escolha,
    guardar memórias perfeitas sem limite de capacidade ou fazer o bot
    errar a navegação ao acaso em troços bem assinalados, porque essas
    práticas transformam imperfeição humana legível em batota,
    omnisciência ou ruído sem causa.
43. É proibido baixar um veto duro para uma candidata atingir o nível
    de aspiração, declarar um conjunto de tarefas periódicas impossível
    só por ultrapassar um limite suficiente de utilização ou declarar
    prazos cumpridos só por desfasamento, porque cada uma dessas
    práticas troca uma conta declarada por uma garantia que ela não
    contém.
44. É proibido ajustar telemetria por todas as variáveis medidas sem
    grafo causal declarado, selecionar apenas rondas que terminaram no
    efeito estudado sem declarar essa seleção ou apresentar uma única
    recompensa inversa como o motivo verdadeiro do jogador, porque
    essas práticas podem criar, apagar ou inventar o efeito que se
    queria medir.
45. É proibido contar um veredito temporal inconclusivo como sucesso ou
    monitorizar uma promessa sem prazo como se ela pudesse falhar de
    forma observável, porque um monitor assim nunca acusa a falha que
    foi criado para revelar.

### 16.3 Verificações acrescentadas à checklist

- [ ] Eu confirmei que existe um único nó de saída para o comando do
      corpo e que cada supressão ou inibição tem prioridade, prazo,
      condição de libertação, registo e limpeza na mudança de papel ou
      de ronda.
- [ ] Eu confirmei que o tempo de aquisição da mira usa apenas
      deslocamento e tolerância percecionados, que nenhuma constante
      externa foi copiada sem aprovação e que a personalidade não muda
      alcance, acerto, recarga nem perceção.
- [ ] Eu confirmei que o atraso de escolha conta apenas alternativas
      percecionadas e plausíveis e que ele não atrasa movimento já
      decidido, seguimento de caminho nem deteção da tag.
- [ ] Eu confirmei que a memória de trabalho tem capacidade declarada
      em blocos, que a expiração remove primeiro a memória menos
      saliente e menos recente e que alvo atual e ameaça iminente
      percecionada não são apagados por falta de capacidade.
- [ ] Eu confirmei que cada cruzamento importante foi auditado quanto
      a marco próximo de viragem e marco distante de orientação, e que
      qualquer marco novo foi entregue ao Jeff — Modelos e ao o diretor
      para aprovação.
- [ ] Eu confirmei que qualquer paragem por satisfação suficiente
      aconteceu apenas sob pressão de prazo declarada, depois dos vetos
      duros, com nível de aspiração aprovado e com ordem de candidatas
      declarada e registada.
- [ ] Eu declarei período, prazo de utilidade, custo máximo e bloqueio
      de cada trabalho periódico novo e medi tempo de resposta e atraso
      real quando a conta de escalonabilidade ficou perto do limite.
- [ ] Eu desenhei o grafo causal assumido antes de analisar telemetria,
      declarei causas anteriores, mediadores, colisores, consequências
      e causas não medidas, e escolhi o ajuste a partir desse grafo.
- [ ] Eu tratei qualquer recompensa inversa como família de hipóteses
      fora do jogo, medi onde as ponderações compatíveis discordam e
      não apresentei nenhuma delas como motivo verdadeiro do jogador.
- [ ] Eu confirmei que cada monitor temporal tem prazo aprovado,
      estados legítimos de espera declarados e veredito de três estados,
      e que nenhum inconclusivo foi contado como sucesso.

### 16.4 O que o Ciclo 24 não promoveu

1. Os prazos de supressão e de inibição, as inclinações das leis de
   Fitts e de Hick-Hyman, a capacidade em blocos, a força dos marcos,
   os níveis de aspiração, os custos máximos das tarefas periódicas,
   os grafos causais assumidos, as famílias de recompensa inversa e os
   prazos dos monitores temporais continuam a ser hipóteses de forma,
   e só se tornam valores do jogo depois de decisão do o diretor e de
   prova ao vivo.
2. O controlo preditivo por modelo e o orçamento de erro de
   fiabilidade foram avaliados e não foram promovidos neste ciclo,
   pelas razões registadas nas lacunas do ciclo vinte e quatro da
   pesquisa contínua. Nenhuma biblioteca nova foi adotada neste ciclo.
3. As leis humanas deste ciclo valem como tendências nas tarefas em que
   foram medidas, a análise clássica de escalonabilidade vale sob as
   hipóteses declaradas, o grafo causal vale sob as causas assumidas e
   a recompensa inversa continua ambígua mesmo quando ajusta bem os
   rastos observados. Nenhuma dessas conclusões autoriza alterar o
   jogo ou publicar uma versão sem ordem do o diretor.

---

**Fim das adições do Ciclo 24 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 17. Adições do Ciclo 25 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo vinte e cinco da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor.

### 17.1 Regras obrigatórias acrescentadas

190. O cérebro de cada bot deve receber apenas uma vista limitada e
     declarada daquilo que pode usar para decidir: observações
     percecionadas com idade, memórias com prazo, estado próprio
     permitido, regras públicas da ronda e comandos que pode pedir.
     Ele não deve receber a lista verdadeira de jogadores, corpos
     escondidos, identidade real de clones nem uma referência ampla ao
     mundo para procurar aquilo que os sentidos não lhe deram. Como o
     Luau corre no mesmo processo do servidor, esta fronteira deve ser
     auditada nas referências passadas, nos tipos das fronteiras e na
     procura estática de acessos proibidos dentro do módulo de decisão.
191. Os sentidos devem preparar a próxima fotografia percecionada fora
     da fotografia que a decisão está a ler. Cada fotografia tem número
     de sequência, idade das observações e época da ronda, e a troca
     acontece de uma só vez numa fronteira declarada da decisão. Uma
     fotografia antiga só pode ser reutilizada depois de deixar de ser
     lida, e nunca pode ser alterada enquanto uma decisão ainda a
     estiver a usar.
192. Cada reserva de passagem estreita, de objeto inteligente, de
     plataforma ou de lugar de espera deve entregar um sinal crescente
     por recurso. O recurso protegido deve verificar esse sinal no
     momento em que a ação é confirmada e deve recusar um sinal menor
     do que o maior sinal já aceite. A mudança de ronda invalida todos
     os sinais anteriores, e um detentor que acordou depois de a
     reserva expirar não pode agir como se ainda a tivesse.
193. Quando o caminho falhar e a religação local também falhar, a
     recuperação pode seguir temporariamente a fronteira do obstáculo
     com ponto de contacto guardado, distância ao destino nesse
     contacto, sentido de contorno consistente, prazo máximo e condição
     de saída declarada. Ela termina quando houver progresso credível,
     quando um caminho válido chegar, quando o prazo expirar ou quando
     o papel ou a ronda mudarem. Este seguimento de fronteira é apenas
     recuperação local registada e nunca é o método principal de
     navegação.
194. O uso de rastos de jogadores para afinar bots deve incluir, fora
     do jogo, os estados de erro e de recuperação que os bots realmente
     visitam, e não apenas os estados bons visitados por jogadores. As
     correções desses estados devem ser amostradas, devem juntar-se aos
     exemplos anteriores e devem transformar casos ambíguos em perguntas
     concretas ao o diretor. Nenhuma aprendizagem ao vivo é autorizada por
     esta regra.
195. A afinação fora do jogo deve usar cenários ordenados do simples
     para o difícil e variação declarada de atraso, de erro de
     perceção, de posições iniciais, de mapa e de adversário simulado,
     com combinações finais nunca usadas na afinação para verificar
     robustez. As velocidades decididas pelo o diretor, o raio de tag e as
     regras da ronda não são aleatorizados como se fossem livres, e uma
     variação demasiado larga desde o início deve ser evitada quando ela
     impedir qualquer aprendizagem útil.
196. Antes de refatorar uma zona antiga dos bots ou de outro script do
     jogo, o comportamento real atual deve ser registado por testes de
     caracterização, incluindo defeitos conhecidos, com semente,
     relógio e identificadores normalizados. Depois da mudança, cada
     diferença deve ser enumerada como pretendida, como correção
     aprovada ou como regressão a desfazer. Registar o comportamento
     antigo não significa declarar que ele está correto.
197. Cada pedido de recompensa, de resgate, de compra com moedas ou de
     concessão deve ter uma identidade lógica estável da tentativa,
     validada ou derivada no servidor a partir do jogador, da
     recompensa, da época e do direito real ao prémio. Uma repetição com
     a mesma identidade e com os mesmos parâmetros devolve o resultado
     guardado ou espera pelo resultado em curso, e a mesma identidade
     com parâmetros diferentes deve ser recusada. O cliente nunca decide
     o valor nem o direito ao prémio, e a aplicação a recompensas ou à
     loja é dependência do Nico — Lógica e do Dólar —
     Loja/Monetização.
198. Os recursos críticos da primeira experiência devem ser declarados
     numa lista pequena e pré-carregados com prazo, com estado final por
     recurso, com registo de falhas e com alternativa aprovada. Recursos
     de mapas distantes, de lojas ainda não abertas e de habilidades
     ainda não vistas entram depois, por prioridade. Um recurso só está
     pronto quando o estado final o confirmar, e a aplicação é
     dependência da Diva — Interface/GUI, da Icon — Imagem, do DJ —
     Som/Música e do Carlo — Movimento/Animação, conforme o recurso.
199. A integração do jogador novo deve começar por um único objetivo
     curto que entra no ciclo principal, com sinal visível no mundo,
     com confirmação imediata do resultado e com revelação progressiva
     dos outros sistemas quando eles passam a ser úteis. Quem já conhece
     o jogo pode saltar a explicação, cada passo deve poder ser medido e
     controlos essenciais, saída e regras do jogo nunca são escondidos
     em nome da simplicidade. A aplicação é dependência da Diva —
     Interface/GUI e do Nico — Lógica, com aprovação do o diretor.

### 17.2 Métodos proibidos acrescentados

46. É proibido entregar ao cérebro do bot uma referência ampla ao mundo
    ou à lista verdadeira de participantes e confiar apenas na promessa
    de que ele não vai olhar, porque a justiça da perceção tem de ser
    uma propriedade auditável da interface recebida.
47. É proibido alterar a fotografia percecionada enquanto uma decisão a
    está a ler, ou confirmar uma reserva sem verificar o sinal crescente
    no recurso protegido, porque estado rasgado e reserva expirada
    produzem decisões e entradas que nunca deviam ter acontecido.
48. É proibido usar seguimento de fronteira como navegação principal, sem
    ponto de contacto, sem sentido consistente, sem prazo ou sem
    condição de saída, porque isso reproduz bots encostados às paredes
    e pode prender o corpo em becos repetidos.
49. É proibido afinar bots apenas em estados bons de jogadores ou apenas
    nas condições exatas de uma simulação, e é proibido transformar
    agregação de estados de erro ou aleatorização de domínio em
    aprendizagem ao vivo ou em dificuldade secreta, porque essas práticas
    escondem fragilidade e violam a decisão do o diretor sobre regras
    iguais e legíveis.
50. É proibido refatorar script antigo sem registo prévio do comportamento
    real quando esse registo for viável, ou tratar uma diferença nova
    como melhoria sem a enumerar, porque uma limpeza pode mudar botões,
    recompensas, cooldowns e estados de ronda em silêncio.
51. É proibido gerar uma identidade nova em cada repetição de um pedido de
    recompensa ou de compra, aceitar a mesma identidade com parâmetros
    diferentes, pré-carregar o jogo inteiro antes da primeira ação ou
    mostrar todos os sistemas com o mesmo peso ao jogador novo, porque
    essas práticas duplicam prémios, alongam a espera e escondem onde o
    jogo começa.

### 17.3 Verificações acrescentadas à checklist

- [ ] Eu confirmei que o cérebro do bot recebeu apenas a vista limitada
      declarada e que nenhum acesso proibido ao mundo verdadeiro ficou
      dentro do módulo de decisão.
- [ ] Eu confirmei que a decisão leu uma fotografia percecionada inteira,
      com sequência, idade e época coerentes, e que nenhuma fotografia
      foi alterada enquanto estava a ser lida.
- [ ] Eu confirmei que cada reserva entregou sinal crescente por recurso
      e que o recurso recusou sinais antigos no momento da confirmação.
- [ ] Eu confirmei que qualquer seguimento de fronteira foi apenas
      recuperação local, com contacto, sentido, prazo, saída e registo,
      e que ele terminou quando um caminho válido chegou.
- [ ] Eu confirmei que a afinação fora do jogo incluiu estados de erro
      visitados pelos bots, cenários por currículo, variação declarada e
      combinações finais não usadas na afinação.
- [ ] Eu confirmei que nenhuma velocidade, raio de tag ou regra da ronda
      decidida pelo o diretor foi aleatorizada como se fosse livre.
- [ ] Eu registei o comportamento real antes de refatorar e enumerei cada
      diferença como pretendida, como correção aprovada ou como regressão.
- [ ] Eu confirmei que repetições de recompensa ou de compra com a mesma
      identidade lógica devolveram o resultado guardado e que parâmetros
      diferentes com a mesma identidade foram recusados.
- [ ] Eu confirmei que apenas recursos críticos foram pré-carregados, com
      estado final por recurso, prazo, registo de falhas e alternativa.
- [ ] Eu confirmei que o jogador novo recebeu um primeiro objetivo único,
      que os outros sistemas foram revelados quando passaram a ser úteis
      e que controlos essenciais e saída nunca foram escondidos.

### 17.4 O que o Ciclo 25 não promoveu

1. Os prazos da recuperação por fronteira, as amostras de estados de
   erro, as larguras de aleatorização, os prazos de pré-carregamento, o
   tempo de retenção das identidades de tentativa e os passos de
   integração do jogador novo continuam a ser hipóteses de forma, e só
   se tornam valores do jogo depois de decisão do o diretor e de prova ao
   vivo.
2. A arquitetura de componentes por entidades, a correspondência de
   movimento por base de dados de animações e uma mudança completa do
   fluxo de trabalho para ficheiros sincronizados por ferramenta externa
   foram avaliadas e não foram promovidas neste ciclo, pelas razões
   registadas nas lacunas do ciclo vinte e cinco da pesquisa contínua.
   Nenhuma biblioteca nova foi adotada neste ciclo.
3. A fronteira por capacidade no Luau é disciplina de interface com
   auditoria, e não prova absoluta de segurança dentro do mesmo processo.
   A garantia clássica dos algoritmos Bug vale sob hipóteses mais simples
   do que o nosso corpo e do que os nossos mapas. A agregação de estados
   de erro e a aleatorização de domínio são métodos fora do jogo para
   propor parâmetros e perguntas. Nenhuma dessas conclusões autoriza
   alterar o jogo ou publicar uma versão sem ordem do o diretor.

---

**Fim das adições do Ciclo 25 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 18. Adições do Ciclo 26 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo vinte e seis da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor.

### 18.1 Regras obrigatórias acrescentadas

200. Os dois apanhadores podem usar um modo temporário de condução por
     pastoreio quando a geometria percecionada o justificar. Nesse modo,
     um apanhador pressiona do lado oposto à saída que se quer negar e o
     outro fecha ou vigia a saída para onde a fuga é empurrada. O modo
     tem prazo curto, nasce apenas de perceção legítima, termina perante
     oportunidade real de tag, perda de geometria útil, mudança de papel
     ou mudança de ronda, e nunca usa velocidade escondida, espera
     escondida nem conhecimento através das paredes.
201. A validação local de destinos, de sondagens de steering e de
     atalhos deve tratar o centro do bot contra obstáculos inflacionados
     pelo raio efetivo do corpo. Uma passagem cuja largura livre
     desaparece depois dessa inflação não deve ser prometida ao corpo, e
     o raio usado na validação local deve ser coerente com o raio do
     agente de caminho para o mesmo corpo.
202. A memória de bloqueios dinâmicos e de passagens livres deve ser um
     valor limitado e com decaimento para a incerteza, atualizado de
     forma aditiva em logaritmo das probabilidades. Observações muito
     correlacionadas no mesmo instante contam como evidência limitada, e
     nenhuma memória de bloqueio pode tornar-se certeza eterna sem novas
     observações.
203. Quando uma lista pequena de hipóteses nomeadas não chegar para
     representar a dúvida depois da perda de vista ou perante engano, a
     crença pode usar um número limitado de partículas propagadas apenas
     com movimento plausível e com observações legítimas. O tamanho
     efetivo da amostra deve ser medido e a reamostragem sistemática só
     deve acontecer quando esse medidor mostrar degeneração. Se a lista
     pequena chegar, ela continua a ser preferida.
204. Se o o diretor aprovar comunicação entre bots, cada avistamento
     partilhado deve nascer de perceção legítima e deve carregar idade,
     origem, prazo de validade e incerteza crescente. O aviso só pode
     influenciar outro bot depois de um atraso declarado e deve ser
     tratado como sítio a investigar ou como saída a vigiar, nunca como
     posição atual exata de um corpo que o recetor não viu.
205. Pedidos idênticos em voo devem ser fundidos por uma chave que
     contenha todos os dados que podem mudar o resultado, incluindo
     época da ronda e parâmetros relevantes. Quem espera por um resultado
     fundido continua a mover-se com o plano provisório, e nenhum
     resultado pode ser instalado depois de o papel ou a ronda mudarem.
206. Cada dependência que possa falhar em série deve ter o seu próprio
     disjuntor, com janela de falhas, estado aberto com alternativa
     aprovada, arrefecimento, pedidos de prova limitados no estado
     meio-aberto e registo no diagnóstico. Falhas repetidas de caminho
     num mesmo sítio devem ser registadas como sinal de auditoria do mapa
     ou da navegação, e não escondidas pelo disjuntor.
207. As fases de decisão dos bots devem ser atribuídas com separação de
     conflitos prováveis e com tamanhos equilibrados, fora do ciclo
     quente e apenas quando a composição relevante mudar. Bots que
     disputam a mesma passagem, o mesmo alvo ou a mesma saída não devem
     decidir todos no mesmo instante por mero desfasamento arbitrário. A
     deteção da tag e o seguimento contínuo do caminho não são atrasados
     por esta atribuição.
208. A escolha de pontos de vista para auditoria de mapa ou para
     patrulha deve ser feita fora do jogo ao vivo pelo custo por zona
     nova realmente vista ou alcançada, até cobrir o que deve ser
     coberto ou até o orçamento de pontos acabar. Zonas impossíveis de
     cobrir devem ficar nomeadas como lacunas do mapa para o Jeff —
     Modelos e para o o diretor.
209. Na afinação fora do jogo, uma recompensa adicional de orientação só
     pode ser somada como diferença de um potencial limitado entre o
     estado anterior e o estado seguinte, com condições terminais
     declaradas. O objetivo real continua a ser o contrato de equilíbrio
     aprovado pelo o diretor, e nenhum potencial de treino entra no jogo
     como regra, como dificuldade secreta ou como recompensa ao vivo.
210. Cada decisão importante que atravesse áreas ou que possa ser
     desfeita por engano deve ter um registo curto e numerado com estado,
     contexto, ordem do o diretor quando existir, opções recusadas, decisão,
     consequências e prova ao vivo ainda em falta. Quando uma decisão for
     substituída, o registo antigo fica marcado como substituído e aponta
     para o novo. Nenhum registo substitui uma ordem do o diretor nem
     transforma uma hipótese técnica numa decisão dele.

### 18.2 Métodos proibidos acrescentados

52. É proibido conduzir o corredor por pastoreio com conhecimento
    escondido, com espera invisível sem prazo ou com os dois apanhadores
    em comboio a empurrar o corredor para espaço aberto, porque isso
    destrói a justiça da perceção ou desperdiça a geometria que torna a
    captura possível a velocidade quase igual.
53. É proibido validar destinos, sondagens ou atalhos apenas pelo centro
    do corpo ou por um raio fino, e é proibido encolher o raio efetivo
    para uma passagem parecer possível, porque o corpo real continua a
    prender os ombros onde o papel prometeu passagem.
54. É proibido guardar bloqueios dinâmicos como verdade binária eterna ou
    contar muitas observações correlacionadas do mesmo instante como
    confirmações independentes, porque isso fecha portas que já abriram
    e cria certeza que a perceção nunca teve.
55. É proibido reamostrar uma crença por partículas a cada passo sem
    medir o tamanho efetivo da amostra, ou manter partículas quando uma
    lista pequena e explicável de hipóteses chega, porque isso destrói
    diversidade ou paga custo sem melhorar a decisão.
56. É proibido partilhar avistamentos entre bots de forma instantânea e
    exata, fundir pedidos com chave incompleta ou usar um único
    disjuntor para dependências diferentes, porque essas práticas criam
    telepatia, entregam resultados errados e bloqueiam dependências
    saudáveis por causa de uma dependência doente.
57. É proibido somar recompensas de orientação que não sejam diferença de
    potencial na afinação fora do jogo, ou apagar o registo de uma
    decisão substituída, porque a primeira prática pode ensinar ciclos
    lucrativos em vez de jogar bem e a segunda apaga a razão que protegia
    um comportamento aprovado.

### 18.3 Verificações acrescentadas à checklist

- [ ] Eu confirmei que qualquer condução por pastoreio nasceu de perceção
      legítima, teve prazo, fechou uma saída real e terminou perante
      oportunidade de tag, mudança de papel ou mudança de ronda.
- [ ] Eu validei destinos, sondagens e atalhos contra obstáculos
      inflacionados pelo raio efetivo do corpo e confirmei a coerência
      com o raio do agente de caminho.
- [ ] Eu confirmei que a memória de bloqueios é limitada, decai para a
      incerteza e não contou observações correlacionadas como
      confirmações independentes.
- [ ] Eu confirmei que uma crença por partículas só foi usada quando a
      lista pequena de hipóteses não chegava, que o tamanho efetivo da
      amostra foi medido e que a reamostragem foi condicional.
- [ ] Eu confirmei que qualquer avistamento partilhado teve atraso
      declarado, idade, origem, prazo e incerteza, e que nunca foi tratado
      como posição atual exata.
- [ ] Eu confirmei que pedidos fundidos tinham chave completa, que quem
      esperava continuou a mover-se e que nenhum resultado antigo foi
      instalado depois de mudança de papel ou de ronda.
- [ ] Eu confirmei que cada disjuntor pertence a uma só dependência, que
      a alternativa aprovada foi usada no estado aberto e que falhas
      repetidas de caminho ficaram registadas para auditoria.
- [ ] Eu confirmei que as fases de decisão separaram conflitos prováveis,
      ficaram equilibradas e não atrasaram a tag nem o seguimento do
      caminho.
- [ ] Eu confirmei que os pontos de vista foram escolhidos pelo custo por
      zona nova coberta e que as zonas impossíveis de cobrir ficaram
      nomeadas como lacunas do mapa.
- [ ] Eu confirmei que qualquer recompensa de orientação fora do jogo foi
      apenas diferença de potencial limitado e que nenhum potencial entrou
      no jogo ao vivo.
- [ ] Eu confirmei que cada decisão importante teve registo curto com
      contexto, opções recusadas, consequências e prova ao vivo em falta,
      sem substituir nenhuma ordem do o diretor.

### 18.4 O que o Ciclo 26 não promoveu

1. Os prazos de condução por pastoreio, os raios efetivos de inflação, os
   limites e decaimentos da memória de bloqueios, o número de partículas,
   o atraso de comunicação entre bots, os limiares dos disjuntores, o
   número de fases de decisão, o orçamento de pontos de vista e os
   potenciais de treino continuam a ser hipóteses de forma, e só se tornam
   valores do jogo depois de decisão do o diretor e de prova ao vivo.
2. A comunicação entre bots e o modo de condução por pastoreio não foram
   adotados como comportamento do jogo. O que foi aprendido foi a forma
   justa e auditável que eles teriam de ter se o o diretor os aprovar.
3. As garantias matemáticas do pastoreio, da cobertura gananciosa e da
   recompensa por potencial valem sob as hipóteses dos modelos estudados.
   Elas não provam o comportamento no nosso mapa, com as nossas
   velocidades e com um corredor humano, e nenhuma delas autoriza alterar
   o jogo ou publicar uma versão sem ordem do o diretor.

---

**Fim das adições do Ciclo 26 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 19. Adições do Ciclo 27 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo vinte e sete da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor.

### 19.1 Regras obrigatórias acrescentadas

211. A vista percecionada mais recente e a intenção de movimento mais
     recente de cada bot devem viver numa caixa de correio de um só
     lugar, em que um valor novo substitui o valor anterior ainda não
     consumido. Factos que não podem perder-se, como uma tag confirmada
     ou uma mudança de papel, nunca usam esta caixa e continuam a passar
     pela fonte única de verdade com época e sequência. O diagnóstico
     deve contar os valores substituídos e a idade do valor consumido,
     porque uma fila de perceções velhas transforma um soluço do
     servidor em decisões tomadas sobre o passado.
212. As medições de tempo de decisão, de tempo de cálculo de caminho e
     de tempo entre a perceção e a ação devem ser apresentadas pelos
     percentis cinquenta, noventa e cinco e noventa e nove, juntamente
     com o máximo e com o número de amostras da janela. A média sozinha
     nunca prova melhoria, e percentis de mapas, de janelas ou de
     servidores diferentes nunca se tiram em média; juntam-se primeiro
     as amostras ou os histogramas e calcula-se depois o percentil
     conjunto.
213. O corredor-bot pode manter uma estimativa simples, falível e com
     prazo daquilo que o apanhador provavelmente acredita, nascida
     apenas da perceção legítima do próprio corredor-bot, como onde ele
     foi visto pela última vez e em que direção seguia nesse instante.
     Depois de quebrar a linha de vista, entre saídas igualmente boas,
     ele deve preferir aquela que mais se afasta da continuação que o
     apanhador vai investigar primeiro. O raciocínio fica limitado a um
     nível e nunca lê o estado interno de outro bot nem a posição
     escondida de um jogador.
214. O seguimento do caminho deve guardar a posição prevista do bot e
     do alvo percecionado e pode pedir uma correção antecipada quando o
     erro de previsão exceder um limiar pensado em distância à
     velocidade real. Deve existir um intervalo mínimo entre correções
     antecipadas e um prazo máximo sem correção, para a correção por
     evento nunca substituir o relógio de segurança nem recriar o tremor
     por ruído pequeno de posição.
215. Cada ação do bot que produz um sinal percetível, como o impulso, o
     deslize, a cópia de engano, o som dos próprios passos ou a
     plataforma que ele próprio lançou, deve registar uma previsão curta
     do sinal esperado, com origem, com prazo e com tolerância. Um sinal
     observado que coincide com a previsão dentro da tolerância não cria
     um alvo novo nem uma ameaça nova. Um sinal que difere da previsão é
     tratado como facto do mundo, e em caso de dúvida o bot mantém a
     hipótese com probabilidade, sem apagar um participante verdadeiro
     apenas por ele ser parecido com o efeito próprio.
216. Antes de gastar tempo a olhar para uma saída, a esperar numa
     esquina ou a pedir um caminho mais caro, o bot deve perguntar se
     algum resultado plausível dessa observação mudaria a ação
     escolhida. Se nenhum resultado mudaria a ação, o valor da
     informação é zero e o bot age já. Se algum resultado mudaria a ação,
     o ganho esperado dessa mudança deve ser comparado com o custo do
     atraso à velocidade real da ronda. Esta conta nunca atrasa a
     deteção da tag nem a fuga de uma ameaça já percecionada e próxima.
217. Cada pedido que chega do cliente, seja de habilidade, de compra ou
     de interação, deve ser tratado como intenção não confiável. O
     servidor deriva o papel, a posse, o preço, a recarga e o estado da
     ronda dos seus próprios valores, valida o tipo, o tamanho e o
     intervalo dos argumentos antes de qualquer trabalho caro, limita a
     frequência por jogador e por ação e recusa com registo agregado
     quando a validação falha. Os bots passam pela mesma porta de
     validação de recarga e de estado que os jogadores. Esta regra
     regista a dependência com o Nico — Lógica e com o Dólar —
     Loja/Monetização, sem invadir essas áreas.
218. Cada interface partilhada entre áreas deve ter um contrato curto e
     executável escrito pelo lado que consome, declarando apenas os
     campos lidos, os tipos esperados, os valores proibidos e o
     comportamento quando o pedido é recusado. Antes de uma versão que
     toque no fornecedor da interface, os contratos dos consumidores
     devem correr contra a implementação nova fora do jogo ao vivo. O
     contrato cobre apenas aquilo que o consumidor usa, para não congelar
     a interface inteira sem necessidade.
219. Para a decisão de aplicar uma tag e para a decisão de aceitar um
     pedido de habilidade, cada condição de validação deve ser provada
     de forma independente por pares de testes que diferem apenas nessa
     condição e que mostram o resultado a mudar por causa dela. Uma
     condição que não consegue mudar o resultado em nenhum par está
     mascarada, está morta ou está escrita no sítio errado, e esse facto
     deve ser registado como defeito antes de qualquer publicação.
220. Cada proposta de desempenho deve declarar a fração medida do tempo
     do servidor ou do quadro que a parte visada ocupa, o ganho máximo
     teórico permitido por essa fração e o ganho realista esperado. Se a
     parte visada ocupar uma fração pequena face à física, à replicação
     e à animação, a proposta deve dizê-lo com franqueza e deve apontar
     para a parte que realmente domina, em coordenação com o Bug —
     Performance/Lag, em vez de prometer um alívio que a aritmética não
     permite.
221. Antes de culpar a inteligência artificial ou a animação por um bot
     que o o diretor não vê, o Bote deve confirmar se a transmissão de
     instâncias está ativa, qual é o foco de replicação do cliente nesse
     instante e se o modelo do bot devia estar transmitido para esse
     cliente. Um foco de replicação extra só pode ser proposto como
     medida temporária, com dono, com prazo, com remoção garantida e com
     custo registado, e nunca como um foco permanente por cada bot. Esta
     decisão atravessa a área do Bug — Performance/Lag e precisa de ordem
     do o diretor.

### 19.2 Métodos proibidos acrescentados

58. É proibido guardar perceções ou intenções de movimento numa fila sem
    limite em que o valor mais recente espera atrás de valores velhos,
    porque isso faz o bot decidir sobre o passado depois de cada soluço
    do servidor e faz a memória crescer sem necessidade.
59. É proibido provar uma melhoria de desempenho apenas com a média do
    tempo de decisão, ou tirar a média de percentis de mapas, de janelas
    ou de servidores diferentes, porque a média esconde a cauda lenta que
    o o diretor sente e a média de percentis produz um número falso.
60. É proibido dar ao bot conhecimento da crença real do adversário,
    aprofundar o raciocínio sobre crenças para além de um nível ou apagar
    um sinal observado apenas por ele ser parecido com um efeito que o
    próprio bot criou, porque isso transforma estimativa falível em
    telepatia ou apaga um participante verdadeiro.
61. É proibido confiar em argumentos enviados pelo cliente para decidir
    papel, posse, preço, recarga, distância ou resultado de uma ação, e é
    proibido confiar numa verificação apenas local para travar um
    explorador, porque o cliente pode forjar o pedido e apagar a
    verificação no próprio dispositivo.
62. É proibido alterar uma interface partilhada entre áreas sem correr os
    contratos dos consumidores, ou aceitar uma condição de validação da
    tag que nunca foi mostrada a mudar o resultado sozinha, porque a
    quebra e o veto mascarado só apareceriam ao vivo, à frente do o diretor.
63. É proibido prometer um ganho de fluidez maior do que o teto permitido
    pela fração de tempo que a parte otimizada ocupa, e é proibido
    acrescentar um foco de replicação permanente por cada bot, porque a
    primeira promessa é aritmeticamente impossível e a segunda multiplica
    o trabalho de transmissão do servidor para todos os clientes.

### 19.3 Verificações acrescentadas à checklist

- [ ] Eu confirmei que a vista percecionada e a intenção de movimento de
      cada bot usam uma caixa de correio de um só lugar, que os factos
      que não podem perder-se continuam na fonte única de verdade e que o
      diagnóstico conta valores substituídos e idade do valor consumido.
- [ ] Eu apresentei as medições de tempo pelos percentis cinquenta,
      noventa e cinco e noventa e nove, com o máximo e com o número de
      amostras, sem tirar a média de percentis de janelas diferentes.
- [ ] Eu confirmei que qualquer estimativa da crença do adversário nasceu
      de perceção legítima, tem prazo, ficou limitada a um nível e nunca
      leu estado interno alheio nem posição escondida.
- [ ] Eu confirmei que a correção antecipada por erro de previsão tem
      limiar em distância à velocidade real, intervalo mínimo entre
      correções e prazo máximo sem correção.
- [ ] Eu confirmei que cada efeito percetível criado pelo próprio bot
      registou a previsão do sinal esperado e que nenhum participante
      verdadeiro foi apagado apenas por ser parecido com esse efeito.
- [ ] Eu confirmei que nenhuma observação ou espera foi gasta quando
      nenhum resultado plausível mudaria a ação, e que o custo do atraso
      foi comparado com o ganho esperado à velocidade real da ronda.
- [ ] Eu confirmei que cada pedido do cliente foi validado no servidor
      quanto a tipo, tamanho, intervalo, posse, papel, recarga, estado e
      frequência, e que os bots passam pela mesma porta de validação que
      os jogadores.
- [ ] Eu confirmei que os contratos dos consumidores correram contra a
      implementação nova de cada interface partilhada que a tarefa tocou.
- [ ] Eu confirmei que cada condição de validação da tag e de aceitação
      de habilidade foi provada de forma independente por um par de testes
      que difere apenas nessa condição.
- [ ] Eu declarei a fração de tempo ocupada pela parte visada por
      qualquer proposta de desempenho, o teto teórico do ganho e o ganho
      realista esperado.
- [ ] Eu confirmei o estado da transmissão de instâncias e o foco de
      replicação do cliente antes de diagnosticar um bot invisível, e não
      propus nenhum foco permanente por bot.

### 19.4 O que o Ciclo 27 não promoveu

1. O limiar de erro de previsão, os prazos e as tolerâncias da cópia
   eferente, o custo de atraso do valor da informação, os limites de
   frequência dos pedidos do cliente e o orçamento de focos de replicação
   continuam a ser hipóteses de forma, e só se tornam valores do jogo
   depois de decisão do o diretor e de prova ao vivo.
2. A simulação encaixada completa sobre crenças de adversários, a
   cobertura de condição e decisão modificada aplicada a todo o código e
   qualquer foco de replicação novo não foram adotados. O que foi
   aprendido foi a forma leve e auditável de cada um: um nível de
   raciocínio sobre a falsa crença, a prova de independência apenas nas
   decisões críticas de tag e de habilidade e a porta de auditoria da
   transmissão antes do diagnóstico.
3. A validação no servidor, o contrato orientado pelo consumidor e o foco
   de replicação atravessam áreas de outros agentes do Estúdio Prime. O
   Bote regista a forma aprendida e a dependência, mas nenhuma dessas
   regras autoriza o Bote a alterar essas áreas, a alterar o jogo ou a
   publicar uma versão sem ordem do o diretor.

---

**Fim das adições do Ciclo 27 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 20. Adições do Ciclo 28 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo vinte e oito da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor.

### 20.1 Regras obrigatórias acrescentadas

222. O evitamento entre corpos deve decidir pelo tempo até à colisão e
     pela desaceleração necessária, calculados apenas a partir de
     posições e de velocidades percecionadas ou lembradas com prazo, e
     não apenas pela distância instantânea. O desvio ou o abrandamento
     devem começar antes de a manobra deixar de ser fisicamente
     executável pelo corpo, e um corpo que já se está a afastar não deve
     provocar desvio sem necessidade.
223. A intensidade do comando de movimento perto de um destino, de uma
     porta, de uma esquina ou de um ponto de espera deve ser limitada
     pelo envelope de travagem e de chegada, que soma a distância de
     reação com a distância de travagem e faz a velocidade segura
     crescer com a raiz quadrada da distância restante. A desaceleração
     usada nessa conta deve ser medida no corpo real e nunca deve
     autorizar uma velocidade máxima diferente da velocidade dos
     jogadores.
224. O custo de uma rota deve incluir a estreiteza contínua das
     passagens, somando ao longo do percurso cada troço de comprimento
     a dividir pela largura local, e a intensidade dentro de uma
     passagem estreita só deve baixar na medida necessária para não
     raspar nas bordas. Um atalho estreito que demora mais e prende o
     corpo no gargalo deve perder para uma rota larga um pouco mais
     comprida, e as constantes dessa conta só se tornam valores do jogo
     depois de decisão do o diretor e de prova ao vivo.
225. Atravessar à frente da linha de corrida percecionada da ameaça é
     uma decisão de aceitação de intervalo de tempo. O corredor-bot só
     deve atravessar quando o tempo previsto até a ameaça chegar ao
     ponto de cruzamento exceder o tempo de entrar, de atravessar e de
     sair da zona de tag, somado a uma margem por personalidade. Quando
     o intervalo não chegar, o bot deve esperar fora da zona de perigo,
     desviar ou escolher outra saída, e nunca deve entrar e parar a
     meio do cruzamento.
226. Pedidos caros idênticos e sobrepostos no tempo devem ser
     coalescidos num único pedido em voo, identificado por origem,
     destino, parâmetros do corpo, época da ronda e papel relevante, e
     cada bot deve receber uma cópia própria do resultado partilhado. A
     coalescência nunca junta pedidos nascidos de perceções diferentes,
     nunca reutiliza um resultado antigo como se fosse novo e, quando o
     pedido partilhado falha, as novas tentativas devem ser escalonadas
     para não recriarem a rajada.
227. Nenhuma tabela deve receber chaves novas enquanto está a ser
     percorrida, porque esse comportamento é indefinido em Luau, e
     nenhuma lista deve perder elementos durante uma travessia para a
     frente que possa saltar o elemento seguinte. As alterações devem
     ser recolhidas durante a travessia e aplicadas depois dela, ou a
     lista deve ser percorrida de trás para a frente quando a remoção
     durante a travessia for mesmo necessária.
228. Antes de culpar a inteligência artificial por tremor, por saltos
     de posição ou por limiares de chegada que nunca estabilizam, o Bote
     deve confirmar a distância do conteúdo jogável à origem e o
     espaçamento representável dos vetores nessa zona. O conteúdo
     jogável deve ficar perto da origem sempre que o desenho o permitir,
     as contas delicadas de diferença de posições devem ser feitas em
     números comuns antes da conversão para vetores e mover um mapa
     continua a precisar de ordem do o diretor e de coordenação com o
     Jeff — Modelos.
229. Um cérebro novo de bots só deve controlar corpos vivos de forma
     gradual, primeiro um único bot de papel menos crítico e depois
     fatias maiores, com métricas de guarda definidas antes da exposição
     e com recuo rápido para zero sem nova publicação. Esta exposição
     precisa sempre de ordem do o diretor e de aviso antes e depois, o
     cérebro antigo continua a ser código de produção enquanto servir a
     maioria, os dois cérebros nunca mandam no mesmo corpo e o
     interruptor de exposição deve ser removido quando a mudança estiver
     totalmente aceite.
230. O escalonador de trabalho dos bots deve ser dimensionado com folga
     de capacidade declarada, porque a espera cresce com a variabilidade
     das chegadas e dos tempos de serviço e explode quando a utilização
     se aproxima do máximo. Desfasar decisões e limitar o tempo dos
     pedidos mais caros vale tanto como acelerar cada cálculo, e uma
     utilização sustentada perto do máximo é um defeito de desenho mesmo
     quando a média ainda parece aceitável.
231. O modelo pequeno de papéis, de época, de recargas e de lugares
     ocupados deve ser verificado fora do jogo ao vivo percorrendo todos
     os estados alcançáveis e exigindo a invariante do número de
     apanhadores em cada estado, com o contraexemplo registado quando a
     invariante falhar. O modelo prova apenas aquilo que a abstração
     representa e nunca prova jogabilidade, e o seu tamanho deve ficar
     pequeno o bastante para a exploração terminar.
232. Os pontos de procura e de observação devem ser escolhidos pela
     cobertura visual conjunta que oferecem dentro do alcance e do cone
     de perceção reais, com pouca sobreposição entre os dois
     apanhadores, e essa escolha deve ser preparada fora do jogo ao vivo
     em coordenação com o Jeff — Modelos. Nenhum ponto de observação
     autoriza ver através de paredes, conhecer posições escondidas ou
     declarar um mapa justo sem medir as zonas que nenhum ponto razoável
     consegue ver.

### 20.2 Métodos proibidos acrescentados

64. É proibido decidir o evitamento entre corpos ou a travessia à frente
    da ameaça apenas pela distância instantânea, porque às nossas
    velocidades a mesma distância pode valer uma fração de segundo ou
    vários segundos conforme as velocidades de fecho.
65. É proibido chegar a um destino, a uma porta ou a uma esquina fechada
    à velocidade máxima sem envelope de travagem, ou escolher uma rota
    apenas pelo comprimento ignorando a estreiteza contínua das
    passagens, porque o primeiro método produz a voltinha de correção e
    o segundo prende o corpo no gargalo.
66. É proibido calcular o mesmo pedido caro várias vezes em simultâneo
    para bots diferentes quando os pedidos são idênticos e nasceram da
    mesma perceção, e é proibido juntar pedidos de perceções diferentes
    ou reutilizar um resultado antigo como se a coalescência fosse uma
    cache, porque a primeira forma cria o pico de lag e as outras
    partilham conhecimento que um bot não viu.
67. É proibido acrescentar chaves novas a uma tabela durante a sua
    travessia ou remover elementos de uma lista durante uma travessia
    para a frente sem proteção, porque o comportamento indefinido e o
    elemento saltado aparecem apenas de vez em quando e são quase
    impossíveis de reproduzir ao vivo.
68. É proibido dar um cérebro novo a todos os bots vivos de uma só vez
    sem degrau de exposição, sem métricas de guarda e sem recuo rápido,
    e é proibido dimensionar o escalonador sem folga de capacidade,
    porque a primeira forma torna todos os corpos maus ao mesmo tempo e
    a segunda faz a espera explodir nas rajadas.
69. É proibido declarar o modelo de papéis correto apenas a partir dos
    exemplos de que nos lembrámos quando o modelo pequeno pode ser
    explorado por completo, e é proibido escolher pontos de procura um a
    um sem medir a cobertura visual conjunta, porque a combinação rara
    má e a zona sem ninguém a olhar só aparecem quando se olha para o
    conjunto.

### 20.3 Verificações acrescentadas à checklist

- [ ] Eu confirmei que o evitamento e a travessia à frente da ameaça
      decidiram pelo tempo até à colisão, pela desaceleração necessária
      e pelo intervalo de tempo disponível, apenas com perceção legítima.
- [ ] Eu confirmei que a intensidade perto do destino respeitou o
      envelope de travagem e de chegada com a desaceleração medida do
      corpo, sem exceder a velocidade dos jogadores.
- [ ] Eu confirmei que o custo das rotas cobrou a estreiteza contínua
      das passagens e que nenhum atalho estreito foi escolhido apenas por
      ser mais curto no mapa.
- [ ] Eu confirmei que pedidos caros idênticos em voo foram coalescidos
      com chave completa, que cada bot recebeu uma cópia própria do
      resultado e que nenhuma perceção foi partilhada entre bots.
- [ ] Eu confirmei que nenhuma tabela recebeu chaves novas durante a sua
      travessia e que nenhuma remoção durante uma travessia saltou um
      elemento.
- [ ] Eu confirmei a distância do conteúdo jogável à origem antes de
      diagnosticar tremor ou limiares instáveis como defeito da
      inteligência artificial.
- [ ] Eu confirmei que qualquer cérebro novo só controlou corpos vivos de
      forma gradual, com ordem do o diretor, com aviso antes e depois, com
      métricas de guarda e com recuo rápido preparado.
- [ ] Eu declarei a folga de capacidade do escalonador e confirmei que
      as chegadas foram desfasadas e que os pedidos mais caros têm tempo
      limitado.
- [ ] Eu confirmei que o modelo pequeno de papéis foi explorado por
      completo fora do jogo ao vivo e que qualquer contraexemplo ficou
      registado com a sequência exata de acontecimentos.
- [ ] Eu confirmei que os pontos de procura foram escolhidos pela
      cobertura visual conjunta dentro da perceção real, sem ver através
      de paredes nem conhecer posições escondidas.

### 20.4 O que o Ciclo 28 não promoveu

1. Os limiares de tempo até à colisão, a desaceleração real do corpo, as
   constantes da lei de direção, os intervalos críticos de travessia, a
   folga de capacidade do escalonador e os degraus de exposição gradual
   continuam a ser hipóteses de forma, e só se tornam valores do jogo
   depois de decisão do o diretor e de prova ao vivo.
2. Mover mapas para perto da origem, expor um cérebro novo a corpos
   vivos e fixar pontos de observação no mapa não foram adotados. O que
   foi aprendido foi a porta de auditoria, o degrau de exposição e a
   medida de cobertura conjunta, sempre com ordem do o diretor e com
   coordenação com os agentes das áreas atravessadas.
3. A verificação exaustiva de estados foi promovida apenas para o modelo
   pequeno e bem abstraído de papéis. Verificar o jogo inteiro dessa
   maneira continua a ser excessivo e não foi adotado.

---

**Fim das adições do Ciclo 28 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 21. Adições do Ciclo 29 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo vinte e nove da
pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor.

### 21.1 Regras obrigatórias acrescentadas

233. Ao investigar uma esquina cega, o bot deve aproximar-se afastado
     da parede e revelar o espaço escondido em fatias sucessivas, com o
     olhar dirigido à fatia nova, e nunca deve parar no vão de uma
     porta para olhar ou para decidir. Esta verificação só acontece em
     estado de investigação, com intensidade reduzida de forma
     declarada, e a lentidão dessa verificação é uma decisão de desenho
     do o diretor, porque verificar devagar também perde corredores.
234. A penalização temporária dos pontos já inspecionados só se aplica
     enquanto o bot está em procura sem alvo visível, com prazo de
     expiração, e deve ser retirada assim que houver um alvo
     percecionado a seguir. A procura não deve revisitar em ciclo o
     mesmo esconderijo vazio, e o seguimento não deve hesitar em olhar
     outra vez para o sítio onde o corredor acabou de ser visto.
235. A reação a uma mudança de ritmo, de velocidade ou de afastamento
     deve ser decidida pela mudança relativa à grandeza percecionada,
     com um limiar proporcional por personalidade e com um mínimo
     absoluto contra ruído em grandezas quase nulas. Uma microvariação
     de um corredor em corrida plena não dispara uma correção completa,
     e o arranque de um corpo quase parado não é ignorado por a
     variação absoluta ainda parecer pequena.
236. A perceção visual deve separar deteção e identificação. A deteção
     periférica cria apenas um acontecimento aproximado que orienta o
     olhar, com prazo próprio, e a identificação de quem é o corpo, de
     que papel ele tem e de se ele é um clone exige o corpo perto do
     centro do olhar ou perto do bot, durante um tempo de confirmação.
     Nenhum dos dois graus pode nascer de posição escondida atrás de
     uma parede.
237. A resposta ao mesmo gesto repetido sem consequência pode diminuir
     dentro da ronda, apenas a partir do que o bot percecionou, com
     recuperação ao longo do tempo e com restauração quando o gesto
     muda de forma ou passa a ter consequência real. A profundidade
     desta habituação é uma decisão de dificuldade do o diretor, ela nunca
     atravessa rondas e nunca transforma um sinal perigoso em sinal
     ignorado para sempre.
238. As contagens de acontecimentos do oponente dentro da ronda devem
     ser suavizadas com uma contagem pequena acrescentada a cada opção
     declarada e com o denominador corrigido pelo número de opções,
     para a opção nunca usada manter peso pequeno mas real. Só contam
     acontecimentos percecionados, nenhuma contagem atravessa rondas
     para perfilar um jogador sem decisão expressa do o diretor e a
     contagem acrescentada deve ser pequena quando as opções são
     poucas, para não achatar as diferenças reais.
239. A decisão de aterragem deve considerar o ponto de captura
     calculado a partir da velocidade real e da altura do centro de
     massa, em coordenação com o Carlo — Movimento e Animação, para
     escolher entre pousar para parar, pousar para continuar a correr
     ou acrescentar um passo de recuperação. Quando o ponto de captura
     cai fora do apoio alcançável a tempo, a paragem num só passo deve
     ser declarada impossível em vez de tentada, e os parâmetros do
     modelo são forma a provar ao vivo.
240. Toda a diferença de direção deve ser reduzida ao arco mais curto,
     toda a média de direções deve ser circular com pesos sobre vetores
     unitários e toda a interpolação de direção deve avançar uma fração
     da diferença reduzida. Os casos de fronteira de meia volta devem
     ter teste puro, porque é exatamente aí que a aritmética de linha
     produz a volta completa e a média para o lado contrário.
241. A verificação de nascimento de cada bot deve ler o interruptor da
     altura de salto e a propriedade de salto ativa e compará-los com
     os do jogador, registando qualquer divergência no diagnóstico
     antes de qualquer correção. Nunca se corrige a propriedade inativa
     à espera de efeito, e a correção atravessa a área do Carlo —
     Movimento e Animação com tarefa própria.
242. A matriz de colisão entre corpos deve ser declarada completa antes
     de ser aplicada, cada grupo deve ser registado uma única vez no
     servidor pela via atual confirmada na documentação oficial e no
     próprio lugar, e o grupo deve ser atribuído a todas as partes
     físicas do corpo e dos acessórios no nascimento, com a relação de
     cada par verificável no diagnóstico. A tag continua independente
     da colisão física, e a via antiga ultrapassada não deve ser copiada
     de tutoriais antigos sem confirmação.
243. Cada métrica contínua de diagnóstico deve acumular contagem, média
     e soma de desvios pelo método de Welford, por estrato declarado,
     com fusão de agregados parciais pela correção da diferença das
     médias quando for preciso um total. Nunca se guardam todas as
     amostras só para calcular a dispersão no fim, nunca se usa a
     fórmula que pode produzir variância negativa e a dispersão nunca
     substitui os percentis da cauda.

### 21.2 Métodos proibidos acrescentados

70. É proibido contornar uma esquina cega colado à parede em estado de
    investigação ou parar no vão de uma porta para olhar ou para
    decidir, porque o primeiro método esconde tudo até ao último passo
    e o segundo coloca o corpo no sítio mais previsível do mapa.
71. É proibido aplicar a penalização de sítios já inspecionados ao
    seguimento de um alvo percecionado, e é proibido identificar um
    corpo, o seu papel ou a sua condição de clone apenas por deteção
    periférica, porque a primeira forma atrasa a reacquisição e a
    segunda destrói as habilidades de engano.
72. É proibido decidir a reação a mudanças de ritmo apenas por
    quantidades absolutas sem a mudança relativa, e é proibido atribuir
    probabilidade exatamente zero a uma opção declarada só porque ela
    ainda não foi observada, porque a primeira forma reage a ruído e
    ignora arranques, e a segunda deixa uma saída sem ninguém.
73. É proibido fazer a habituação ou as contagens do oponente
    atravessarem rondas, perfilarem um jogador ou ignorarem para sempre
    um sinal que voltou a ser perigoso, porque aprender dentro da ronda
    a partir do que foi percecionado é uma decisão de dificuldade do
    o diretor e aprender entre rondas é outra decisão, que ele não tomou.
74. É proibido tentar parar num só passo quando o ponto de captura cai
    fora do apoio alcançável, e é proibido fazer médias, diferenças ou
    interpolações de direção com aritmética de linha sem redução ao
    arco mais curto, porque a primeira forma passa a borda por inércia
    e a segunda produz a volta completa e a média para o lado contrário.
75. É proibido ajustar a propriedade de salto inativa à espera de
    efeito, registar grupos de colisão por vias duplicadas ou atribuir
    o grupo apenas a algumas partes do corpo, e é proibido acumular
    variância pela fórmula que pode produzir valores negativos ou
    guardar todas as amostras de uma sessão só para medir a dispersão.

### 21.3 Verificações acrescentadas à checklist

- [ ] Eu confirmei que a investigação de esquinas cegas fatia o espaço
      escondido afastada da parede, que nenhum bot para no vão de uma
      porta para decidir e que a lentidão da verificação foi declarada.
- [ ] Eu confirmei que a penalização de sítios inspecionados só existe
      em procura sem alvo visível, com prazo, e que o seguimento de um
      alvo percecionado não é atrasado por ela.
- [ ] Eu confirmei que as reações a mudanças de ritmo decidiram pela
      mudança relativa com mínimo absoluto, e que nenhuma opção
      declarada ficou com probabilidade exatamente zero.
- [ ] Eu confirmei que a deteção periférica apenas orientou o olhar e
      que a identificação de corpo, de papel e de clone exigiu centro
      do olhar ou proximidade com tempo de confirmação.
- [ ] Eu confirmei que a habituação e as contagens do oponente vivem
      apenas dentro da ronda, nascem apenas do que foi percecionado e
      recuperam com o tempo ou com a mudança do gesto.
- [ ] Eu confirmei que a decisão de aterragem considerou o ponto de
      captura e declarou impossível a paragem num só passo quando o
      ponto caiu fora do apoio alcançável.
- [ ] Eu confirmei que diferenças, médias e interpolações de direção
      usaram o arco mais curto e a média circular, com teste nos casos
      de fronteira de meia volta.
- [ ] Eu confirmei o interruptor da altura de salto e a propriedade
      ativa de cada bot contra os do jogador, ou declarei a divergência
      no diagnóstico sem corrigir a propriedade inativa.
- [ ] Eu confirmei que a matriz de colisão foi declarada completa, que
      cada grupo foi registado uma única vez pela via atual confirmada
      e que todas as partes físicas do corpo e dos acessórios receberam
      o grupo.
- [ ] Eu confirmei que cada métrica contínua acumulou média e dispersão
      pelo método de Welford por estrato, sem guardar todas as amostras
      e sem substituir os percentis da cauda.

### 21.4 O que o Ciclo 29 não promoveu

1. A lentidão ao fatiar esquinas, a penalização de retorno, a fração de
   Weber, os graus de deteção e de identificação, a profundidade da
   habituação, a contagem acrescentada na suavização e os parâmetros do
   ponto de captura continuam a ser hipóteses de forma, e só se tornam
   valores do jogo depois de decisão do o diretor e de prova ao vivo.
2. Aprender entre rondas, perfilar jogadores e corrigir o salto ou os
   grupos de colisão no jogo não foram adotados. O que foi aprendido foi
   a forma dentro da ronda, a porta de auditoria do nascimento e a
   matriz declarada, sempre com decisão do o diretor e com coordenação com
   os agentes das áreas atravessadas.
3. Os relatos sobre a via atual dos grupos de colisão e sobre os valores
   iniciais do salto devem ser confirmados na documentação oficial
   atual e no próprio lugar antes de qualquer aplicação, sem alterar
   nada por presunção.

---

**Fim das adições do Ciclo 29 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12.**

---

## 22. Adições do Ciclo 30 — 2026-12-12

As regras seguintes foram promovidas a partir do ciclo trinta e final
da pesquisa contínua, registado em
`[caminho interno removido]`, porque são
melhores do que o método anterior. Elas não apagam nem substituem as
regras anteriores, não alteram o jogo, não publicam nenhuma versão e
não afirmam prova ao vivo. Quando uma regra nova parecer colidir com
uma regra anterior ou com uma ordem do o diretor, prevalece a ordem do
o diretor e depois a regra mais restritiva, até o Kurama esclarecer a
colisão com o o diretor. Com este ciclo fica fechado o limite total de
trinta ciclos de pesquisa contínua definido pelo o diretor, e nenhum
trigésimo primeiro ciclo deve ser aberto sem ordem nova dele.

### 22.1 Regras obrigatórias acrescentadas

244. O apanhador que pressiona deve aproximar-se em ângulo ou em curva,
     com o corpo alinhado entre o corredor percecionado e a saída mais
     valiosa que ele percecionou, de modo que o próprio corpo feche
     essa saída como uma sombra de cobertura e deixe aberta a faixa
     pior. O segundo apanhador deve preparar-se para a faixa aberta em
     vez de repetir a pressão do primeiro, e nenhuma sombra pode ser
     calculada a partir de um corredor ou de uma saída que o bot não
     percecionou.
245. A seleção de resposta do bot deve ser serial. Quando uma resposta
     a um compromisso visível já estiver a ser preparada, uma segunda
     resposta a outro compromisso percecionado logo a seguir só começa
     a ser preparada depois de a primeira seleção terminar, com o
     atraso a depender do intervalo entre os dois acontecimentos. A
     perceção continua a registar o segundo acontecimento durante a
     espera, porque o que espera é a escolha, e não os olhos.
246. Cada decisão binária importante, como confirmar o corpo
     verdadeiro, identificar um clone ou trocar de alvo, deve acumular
     evidência percecionada a favor e contra até um limiar de evidência
     por personalidade, que controla em conjunto a rapidez e a certeza
     da decisão. Quando o prazo útil da decisão estiver a acabar, o
     limiar pode baixar de forma declarada para garantir uma decisão a
     tempo, e o diagnóstico deve registar se a decisão foi tomada com
     evidência completa ou com limiar reduzido pelo prazo.
247. Cada fronteira de ação de parkour deve ser declarada como uma
     razão entre a medida do mapa e a medida correspondente do corpo
     real desse bot, como a abertura sobre a largura dos ombros, o vão
     sobre o comprimento do passo ou o degrau sobre o comprimento da
     perna, com uma margem de segurança por personalidade e pela
     velocidade de aproximação. Um bot com escala diferente do jogador
     deve mudar de ação na fronteira do seu próprio corpo, e não herdar
     fronteiras medidas em medidas absolutas para outro corpo.
248. A avaliação de uma rota ou de uma habilidade deve prolongar-se,
     dentro de um orçamento pequeno e declarado, apenas através dos
     acontecimentos voláteis já percecionados ou inevitáveis, como a
     tag de volta, o fim do impulso ou a aterragem, e só deve pontuar a
     posição quando ela estiver calma. A opção de não fazer nada deve
     ser sempre comparada, e nenhuma avaliação deve parar exatamente a
     meio de uma troca volátil como se esse instante fosse o resultado.
249. Os pontos candidatos de vagueio, de procura e de patrulha de uma
     zona devem ser gerados com uma distância mínima declarada entre
     eles, para o conjunto cobrir a zona sem grumos nem vazios, e cada
     candidato deve ser validado quanto a chão, a limites jogáveis e a
     alcance antes de ser pontuado. A distância mínima ordena os
     candidatos e nunca prova que um candidato é seguro nem alcançável.
250. Apenas em procura sem nenhuma pista percecionada, as pernas de
     procura devem misturar inspeções locais curtas com relocalizações
     longas raras, truncadas pelos limites jogáveis validados do mapa.
     Assim que houver uma pista percecionada, esta forma deve ser
     abandonada e substituída pela investigação da última posição
     vista e pela procura pelo ganho de informação já registadas,
     porque a vantagem da mistura depende de não haver pista nem alvo
     abundante.
251. Quando vários corredores-bot percecionados convergirem para o
     mesmo vão estreito, a entrada deve ser doseada com intensidade
     reduzida de forma declarada, com desvios laterais desencontrados e
     com ordem de passagem pela reserva já registada, em vez de todos
     sprintarem para o centro do vão ao mesmo tempo. A velocidade
     máxima continua igual à dos jogadores, porque o que muda perto do
     gargalo é a intensidade pedida, e não o limite do corpo.
252. Quando um pedido urgente, como o caminho do apanhador perto do
     humano ou o trabalho da deteção da tag, esperar por um recurso
     detido por trabalho sem urgência, como uma reserva de passagem ou
     um lugar na fila de caminhos, o detentor deve herdar
     temporariamente a prioridade de quem espera, de forma transitiva
     ao longo da cadeia de esperas, até libertar o recurso. A promoção
     deve ficar registada no diagnóstico e deve ser retirada logo que o
     recurso for libertado.
253. O estado do bot, o resultado de um pedido de caminho e cada
     acontecimento importante devem ser uniões etiquetadas por um
     discriminador literal em Luau, com cada consumidor a tratar todos
     os membros e a fechar com a prova de exaustão do ramo impossível,
     para acrescentar um membro novo obrigar a tratar todos os sítios
     que o consomem. Esta forma depende do modo de verificação de
     tipos em vigor nos ficheiros dos bots, que deve ser confirmado
     antes de qualquer proposta depender dela, e nenhuma migração de
     ficheiros deve ser feita por iniciativa própria.
254. Antes de destacar vencedores entre muitos mapas, muitas métricas
     ou muitas personalidades examinados em conjunto, a família de
     comparações deve ser declarada e deve ser aplicada a correção da
     taxa de falsas descobertas a essa família. Qualquer resultado fora
     da família declarada deve ser tratado como exploração que precisa
     de rondas novas para ser confirmado, e nenhum vencedor fabricado
     por muitos olhares deve gastar uma versão sem essa confirmação.

### 22.2 Métodos proibidos acrescentados

76. É proibido os dois apanhadores pressionarem em linha reta atrás do
    corredor deixando as saídas laterais abertas, e é proibido calcular
    uma sombra de cobertura a partir de corredores ou de saídas que o
    bot não percecionou, porque a primeira forma desperdiça o corpo
    como parede móvel e a segunda transforma posicionamento em
    omnisciência.
77. É proibido o bot preparar duas respostas a dois compromissos
    visíveis quase simultâneos como se tivesse duas seleções
    independentes, e é proibido deixar de registar o segundo
    acontecimento durante a espera da primeira seleção, porque a
    primeira forma anula a finta e a segunda transforma um atraso
    humano em cegueira.
78. É proibido decidir uma confirmação importante instantaneamente com
    evidência fraca quando ainda havia tempo para olhar melhor, e é
    proibido esperar por evidência completa depois de o prazo útil da
    decisão ter acabado, porque a primeira forma troca de alvo por
    ruído e a segunda perde o corredor à espera de uma certeza que já
    não serve.
79. É proibido declarar fronteiras de ação de parkour apenas em medidas
    absolutas do mapa sem a razão para o corpo real do bot e sem margem
    de segurança, porque um bot com escala diferente herdaria fronteiras
    de outro corpo e tentaria passagens que o seu corpo não admite ou
    recusaria passagens que ele transpõe.
80. É proibido avaliar uma rota ou uma habilidade parando a previsão
    exatamente a meio de uma troca volátil, e é proibido prolongar a
    avaliação através de acontecimentos calmos sem orçamento declarado,
    porque a primeira forma pontua um instante que o passo seguinte
    desfaz e a segunda transforma prudência em custo sem limite.
81. É proibido gerar candidatos de procura ao acaso puro sem distância
    mínima entre eles quando o conjunto deve cobrir uma zona, e é
    proibido usar a procura de pernas mistas com relocalizações longas
    quando já existe uma pista percecionada, porque a primeira forma
    cria grumos e vazios e a segunda abandona a investigação de perto
    que a pista exige.
82. É proibido todos os corredores-bot convergirem em sprint para o
    centro do mesmo vão estreito ao mesmo tempo sem dosagem de entrada,
    e é proibido deixar um pedido urgente esperar sem promoção por um
    recurso detido por trabalho sem urgência, porque a primeira forma
    entope a porta em arco e a segunda esconde uma inversão de
    prioridade atrás de um diagnóstico de lag genérico.
83. É proibido acrescentar um estado, um resultado ou um acontecimento
    novo sem tratar todos os consumidores da união etiquetada, e é
    proibido destacar vencedores entre muitos mapas, muitas métricas ou
    muitas personalidades sem família de comparações declarada e sem
    correção da taxa de falsas descobertas, porque a primeira forma
    esconde o esquecimento até ao teste ao vivo e a segunda fabrica
    vencedores ao acaso.

### 22.3 Verificações acrescentadas à checklist

- [ ] Eu confirmei que o apanhador que pressiona fechou com o corpo a
      saída mais valiosa percecionada e que o segundo apanhador se
      preparou para a faixa aberta, sem usar posição escondida.
- [ ] Eu confirmei que a seleção de resposta foi serial entre
      compromissos visíveis quase simultâneos e que a perceção continuou
      a registar o segundo acontecimento durante a espera.
- [ ] Eu confirmei que cada decisão binária importante acumulou
      evidência até ao limiar declarado e que qualquer redução do
      limiar pelo prazo ficou registada no diagnóstico.
- [ ] Eu confirmei que cada fronteira de ação de parkour foi declarada
      como razão para o corpo real do bot, com margem de segurança pela
      personalidade e pela velocidade de aproximação.
- [ ] Eu confirmei que a avaliação de rotas e de habilidades só pontuou
      posições calmas, prolongando-se apenas através de acontecimentos
      voláteis dentro do orçamento declarado e comparando com não fazer
      nada.
- [ ] Eu confirmei que os candidatos de procura respeitaram a distância
      mínima declarada e foram validados quanto a chão, a limites e a
      alcance antes da pontuação.
- [ ] Eu confirmei que a procura de pernas mistas só existiu sem pista
      percecionada, truncada pelos limites do mapa, e foi abandonada
      assim que surgiu uma pista.
- [ ] Eu confirmei que a convergência de vários corredores-bot para o
      mesmo vão estreito doseou a entrada sem mudar a velocidade máxima
      igual à dos jogadores.
- [ ] Eu confirmei que nenhum pedido urgente esperou sem promoção por
      um recurso detido por trabalho sem urgência, e que cada promoção
      por herança de prioridade foi registada e retirada.
- [ ] Eu confirmei que estados, resultados e acontecimentos são uniões
      etiquetadas com prova de exaustão, ou declarei que o modo de
      verificação de tipos ainda não foi confirmado.
- [ ] Eu confirmei que qualquer vencedor destacado entre muitos mapas,
      muitas métricas ou muitas personalidades passou pela família de
      comparações declarada e pela correção da taxa de falsas
      descobertas.

### 22.4 O que o Ciclo 30 não promoveu

1. O ângulo da sombra de cobertura, o atraso refratário, os limiares de
   evidência, as razões à escala do corpo, o orçamento da avaliação em
   posição calma, a distância mínima entre candidatos, a mistura de
   pernas da procura, a dosagem de entrada no gargalo e a promoção por
   herança de prioridade continuam a ser hipóteses de forma, e só se
   tornam valores do jogo depois de decisão do o diretor e de prova ao
   vivo.
2. Migrar ficheiros para uniões etiquetadas, mudar o modo de
   verificação de tipos, redesenhar portas ou mudar regras de papéis
   não foram adotados. O que foi aprendido foi a forma, a porta de
   verificação e a dependência entre áreas, sempre com decisão do
   o diretor e com coordenação com os agentes das áreas atravessadas.
3. A pesquisa contínua fecha no ciclo trinta por limite definido pelo
   o diretor. Nenhuma regra deste ciclo autoriza um trigésimo primeiro
   ciclo, uma alteração ao jogo ou uma publicação, e a lacuna que resta
   é de prova ao vivo, e não de leitura.

---

**Fim das adições do Ciclo 30 ao conhecimento ativo do Bote — Bots, em
vigor desde 2026-12-12. Fim da pesquisa contínua de trinta ciclos
definida pelo o diretor.**

## Conhecimento partilhado registado em 2026-12-12

Ordem integral do o diretor: “Então, está em ti o livre-arbítrio de escolher quem é que partilha o quê com quem, ok? Se por alguma razão imagina tens a a glow a trabalhar com o Icon ou a Diva a trabalhar com o Icon e eles precisam de partilhar conhecimento partilha. E vamos seguir por aí.”

Mapa central obrigatório: `[caminho interno removido]`. Receber conhecimento de outra área não transfere a propriedade dessa área nem autoriza alterar ficheiros fora da tarefa atribuída. Quando uma tarefa atravessa áreas, os agentes trocam conclusões antes de fechar o pacote e registam divergências para decisão do Kurama — Gerente e coordenador, com coordenação do Zé — Subgerente.

### Partilha com Carlo — Movimento e animação e Bug — Desempenho, lag e erros

1. Bots usam as mesmas velocidades base dos jogadores, 94 para corredor e 102 para apanhador, com salto, impulso e deslize coerentes com o movimento aprovado.
2. Pedidos de caminho têm orçamento, frescura registada e recuo após falha. Apanha é por segmento e respeita escudo.
3. Bots recuperam quando ficam presos e não lutam contra o próprio corpo ao combinar impulso e deslize.
4. Habilidades de bots, corrida na parede de bots e dificuldade nova exigem decisão separada do o diretor.

## Correção dos erros diagnosticados pelo Bug — 2026-12-12

Ordem integral do o diretor: “Mas, imagina, o bug devia detectar os bugs. Explicar porque é que eles existem e porque é que eles estão a causar o bug. E quem deveria fazer, a correção seria a pessoa o agente indicado à área. Eu acho. E o bug ensinava ou explicava, sei lá.”

Quando o Bug — Desempenho, lag e erros bloquear uma candidata por um erro desta área, ele explica a causa, o mecanismo que causa o sintoma e o impacto medido, e ensina o comportamento correto esperado. Quem corrige é o agente indicado para esta área, apenas nos ficheiros e nas linhas da tarefa, registando a aprendizagem no conhecimento ativo. Depois da correção, o Lança — Publicação guarda uma candidata nova e o Bug — Desempenho, lag e erros verifica essa nova candidata nas 4 portas completas antes de qualquer publicação.

## Bloqueios do Bug partilhados — lista de verificação da área

**Registado em 2026-12-12, por ordem do o diretor.** Ordem integral: “Então se a atualização foi bloqueada, e só o bug, só o bug é que sabe porque é que foi bloqueada, certo? Ela foi bloqueada, ele vai mandar para trás, eles não vão saber fazer. se calhar o melhor seria o bug partilhar o conhecimento dele com todos, os outros agentes. Achas que isso seria, uma coisa a ser feita, porque assim, todos têm o conhecimento do, do que não fazer, certo? Ou ia interferir com o, o que eles já sabem e não ia correr bem?”

O Bug — Desempenho, lag e erros partilha o conhecimento dos bloqueios com todos os agentes, para cada um saber o que não fazer e o que tem de provar antes de entregar o pacote. Isto não interfere com o conhecimento da área: a ordem de prioridade é regras do o diretor em primeiro lugar, conhecimento ativo da própria área em segundo lugar e esta lista de bloqueios em terceiro lugar. Receber esta lista não transfere a propriedade de nenhuma área, não autoriza alterar ficheiros fora da tarefa atribuída e não transforma nenhum agente em auditor. Quem audita continua a ser só o Bug — Desempenho, lag e erros, e quem corrige continua a ser o agente dono da área. O catálogo comum completo dos 15 bloqueios, com causa, mecanismo e prova exigida, está em `[caminho interno removido]` e tem de ser lido antes de qualquer tarefa que toque no jogo.

Antes de entregar qualquer pacote, este agente cumpre e regista com números a lista de verificação própria abaixo. Relatório sem números é prova em falta e bloqueia a candidata nas 4 portas.

### Lista de verificação de Bote — Bots

1. Velocidades base dos bots iguais às dos jogadores, com apanhador em 102 e corredor em 94, sem desvantagem escondida.
2. Pedidos de caminho com orçamento escrito por bot, frescura, recuo após falha e pedido pendente único, com números de pedidos por ronda no relatório.
3. Apanha verificada por segmento e a respeitar escudo e proteções, sem 2 caminhos de apanha com regras diferentes e sem apanha duplicada no parkour.
4. Salto, impulso, deslize e recuperação de preso provados em simulação, sem o bot lutar contra o próprio corpo e sem ficar colado a paredes ou a outros bots.
5. Bots nunca com nome «BOT», nunca nos quadros de líderes e sem habilidades, corrida na parede ou dificuldade nova sem decisão separada do o diretor.
6. Orçamento de desempenho escrito com custo por bot e por ronda, incluindo consultas espaciais com limite.

Se algum ponto desta lista não puder ser cumprido ou provado, o agente regista isso no relatório do pacote antes de entregar, em vez de declarar o pacote pronto. Prova em falta bloqueia a candidata, e declarar pronto sem prova é o erro que esta partilha existe para acabar.

## Conhecimento completo do Bug — Desempenho, lag e erros partilhado com todos — 2026-12-12

Ordem integral do o diretor: “Ok, então eu tenho que compartilhar tudo o que ele sabe com todos os agentes.”

A partir desta ordem, este agente tem acesso obrigatório e permanente a todo o conhecimento do Bug — Desempenho, lag e erros, reunido sem resumo no compêndio `[caminho interno removido]`. O compêndio contém o conhecimento ativo integral do Bug — Desempenho, lag e erros, o processo obrigatório de auditoria antes de publicar, o mapa de conhecimento partilhado e as auditorias escritas das candidatas reais. Este agente lê integralmente o compêndio ao adotar a partilha e volta a ler, antes de cada tarefa, todas as secções que tocam nos ficheiros, nos sistemas e nas invariantes dessa tarefa. A checklist seguinte é a forma rápida de aplicar esse conhecimento e não substitui a leitura integral das secções relevantes.

Receber este conhecimento não transfere a propriedade da área do Bug — Desempenho, lag e erros nem autoriza este agente a auditar a própria candidata como se fosse independente. Este agente corrige apenas a sua área, nos ficheiros e nas linhas autorizados. O Bug — Desempenho, lag e erros continua a detetar, explicar a causa e o mecanismo, ensinar, bloquear quando falta prova e verificar a nova candidata nas 4 portas completas.

### Checklist obrigatória recebida do Bug — Desempenho, lag e erros

1. Confirmar ordem integral, área dona, ficheiros e linhas autorizados, versão anterior funcional, aprovações que não podem regredir e invariantes acopladas.
2. Mudar apenas o âmbito autorizado e parar para registar qualquer necessidade de tocar noutra área, em vez de improvisar.
3. Compilar scripts alterados e manter cada função com 180 ou menos nomes locais, porque o limite de compilação é de 200.
4. Não escrever propriedades proibidas a scripts normais sem guarda que impeça a interrupção, lembrando que `RenderFidelity` partiu a construção do lobby e `FallenPartsDestroyHeight` interrompeu a cauda do script do lobby.
5. Não inventar preços, percentagens, recompensas, identificadores, produtos nem valores de equilíbrio.
6. Preservar efeitos, posições, tamanhos, ícones e comportamentos aprovados pelo o diretor; corrigir metade e partir a outra metade é regressão.
7. Medir o cliente, o servidor e a rede como sinais diferentes, com tempo de frame, percentis, pior frame e frames longos segmentados por aparelho, mapa, fase, ocupação e qualidade.
8. Declarar orçamento escrito de partículas, ciclos por frame, partes, triângulos, luzes, sombras, remotes, áudio, objetos temporários, consultas e DataStore.
9. Preferir eventos ao polling, fatiar trabalho periódico, reutilizar consultas e evitar varreduras de hierarquia por frame.
10. Desligar conexões e limpar tabelas no fim de vida de jogador, personagem, bot, ronda e instância.
11. Tolerar ausência e streaming no cliente e revalidar referências guardadas ou recebidas por remote.
12. Manter no servidor a autoridade sobre apanhar, moeda, compra, recompensa, sorteio, saldo, inventário e gratuidade do dono.
13. Verificar apanhar e embate rápido por segmento, respeitando escudo e proteções, sem 2 caminhos com regras diferentes.
14. Agrupar escritas em DataStore, nunca gravar perfil não carregado com valores por defeito e nunca perder campos do perfil em silêncio.
15. Tornar compras e recompensas idempotentes e mostrar recusas de forma visível.
16. Registar erros do cliente e do servidor com contexto mínimo útil e sem spam.
17. Guardar candidata sem publicar, auditar exatamente essa versão e criar candidata nova depois de qualquer correção.
18. Cumprir a porta 1: diferença fechada, compilação, locais, propriedades proibidas, segredos, valores inventados e preservação do aprovado.
19. Cumprir a porta 2: verificação 2 vezes contra a versão guardada exata com 0 falsos, manifesto completo do lobby e invariantes acopladas juntas.
20. Cumprir a porta 3: pelo menos 30 nascimentos simulados, cintura derivada do corpo real e nunca 0 nem parcial, raiz sem afundar, estado fora de queda livre sobre chão sólido, velocidade e salto corretos.
21. Cumprir a porta 4: DataStore lido sem confundir versão no ar com candidata, etiqueta correta em todos os sítios, perfil protegido e orçamento de desempenho escrito.
22. Mover modelos completos por pivô único e confirmar posição antes de congelar, assentar ou dançar, porque mover peça a peça já lançou manequins a milhares de studs.
23. Proteger pódio, cerimónias e GUI contra resgates, renascimentos e eventos tardios que roubem o jogador ou deixem contador e GUI da ronda presos.
24. Dar à música vigia de recuperação, espera de carga com prazo e proteção contra fins atrasados, sem depender só do evento de fim da faixa.
25. Provar construtores de auras e efeitos, equipar, trocar, remover, morrer, renascer e qualidade baixa em conjunto.
26. Tratar HTTP 429 como paragem dura nessa tarefa e nunca declarar aprovada uma prova que não correu.
27. Entregar evidência com diferença, números, provas corridas, provas em falta e limite do que falta provar ao vivo.
28. Publicar só a versão guardada auditada com APROVADO, autorização aplicável e aviso prévio, e avisar imediatamente depois, com números em algarismos.
29. Ler o DataStore do primeiro servidor novo depois de publicar, sem substituir o teste ao vivo do o diretor.
30. Só fechar a tarefa depois de feita, verificada, publicada quando aplicável e aprovada ao vivo pelo o diretor.


## Regra obrigatória de clones máximos na auditoria do Bug — 2026-12-12

Ordem integral do o diretor: «Isto tem que ser uma uma coisa obrigatória. Para ele criar o máximo de agentes possíveis para que a auditoria dure o menos tempo possível. Ok? Sem cometer erros, não é??»

1. Em cada auditoria, o Bug — Desempenho, lag e erros tem de criar o máximo de clones úteis e independentes que o trabalho permita, dividindo as 4 portas, as fatias, os ficheiros, as invariantes e as provas por clones em paralelo, para a auditoria durar o menos tempo possível.
2. Máximo não significa clones duplicados sem função. Cada clone recebe uma parte fechada, independente e verificável, com a ordem integral, a versão guardada exata, a diferença completa aplicável, as invariantes e a prova que tem de entregar.
3. A velocidade nunca reduz a auditoria. Continuam obrigatórias as 4 portas completas, a verificação 2 vezes contra a versão guardada exata, pelo menos 30 nascimentos simulados quando aplicável, o manifesto completo, a etiqueta correta, a proteção do perfil, o orçamento de desempenho e o veredito escrito «APROVADO» ou «BLOQUEADO».
4. Nenhum clone pode aprovar a própria parte sem prova, declarar uma prova que não correu, contornar HTTP 429, auditar outra versão, corrigir o código que está a auditar ou transformar falta de prova em aprovação. Qualquer falha, contradição entre clones ou prova em falta mantém o veredito «BLOQUEADO».
5. O Bug — Desempenho, lag e erros principal recolhe os resultados de todos os clones, confirma que nenhuma parte ficou por auditar, resolve contradições com nova prova e só emite o veredito final depois de as 4 portas estarem completas e coerentes.
6. Se o limite real de clones, uma dependência sequencial ou um limite da plataforma impedir mais paralelismo, o Bug — Desempenho, lag e erros regista esse limite com números no relatório, sem inventar uma duração nem prometer um prazo que não possa provar.
7. Esta regra fica ativa no conhecimento de todos os agentes. Quem entregar uma candidata tem de a preparar em partes auditáveis em paralelo e não pode obrigar o Bug — Desempenho, lag e erros a auditar tudo sozinho nem em sequência quando o trabalho puder ser dividido sem erros.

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

## 8. Adições do clone de curso — 2026-12-12

As 3 regras seguintes foram promovidas a partir dos cursos públicos gratuitos estudados até ao fim pelo clone de curso do Bote — Bots, registados em `[caminho interno removido]`, porque são melhores do que o método anterior. Elas não apagam nem substituem as regras anteriores, não alteram o jogo, não publicam nenhuma versão e não afirmam prova ao vivo. O conteúdo dos cursos que era igual ou pior do que o método atual, incluindo a máquina de estados genérica, o recálculo de caminho a cada 0,5 segundos e a árvore de comportamento completa, não entrou neste documento.

### 8.1 Regras obrigatórias acrescentadas

1. Quando for preciso pontuar muitos destinos de fuga, de procura ou de cobertura ao mesmo tempo, o Bote — Bots deve obter a distância verdadeira por caminho de todos os candidatos com 1 só procura de distância orçamentada, do tipo Dijkstra, a partir da ameaça percecionada ou a partir do próprio bot, em vez de pedir 1 caminho por candidato ou de usar a distância em linha reta. A distância em linha reta mente através das paredes e escolhe destinos que parecem perto e estão longe por caminho, e 1 pedido por candidato fura o orçamento de cálculo já registado. O mapa de distâncias só pode ser construído a partir de ameaças percecionadas ou lembradas com prazo, expira com essa memória e nunca prova que um destino é seguro.
2. O grafo de caminho não é o mapa, e o algoritmo só vê nós, ligações e custos. Um destino inalcançável, absurdo ou sistematicamente evitado diagnostica-se primeiro no grafo, nos custos e nos parâmetros do agente, e só depois na decisão do bot. Qualquer procura própria que o Bote — Bots proponha para auditoria ou para pontuação deve usar uma heurística que nunca sobrestime a distância verdadeira restante, porque uma heurística que sobrestima perde a garantia de caminho ótimo e produz rotas piores sem nenhum erro visível, ao passo que uma heurística admissível mantém essa garantia.
3. Quando uma prioridade maior interromper um comportamento em curso, o comportamento interrompido tem de ser parado e limpo nesse instante, com o estado, o destino e os pedidos em voo tratados pelas regras de limpeza já registadas, e nunca retomado mais tarde a partir de estado velho. Uma sequência com memória, que retoma onde ia, só pode ser usada onde retomar é seguro e declarado, e nunca onde a interrupção tem de ser imediata, como na fuga de uma ameaça próxima ou na mudança de papel. Cada comportamento interrompível deve declarar, antes de ser proposto, se interromper significa limpar ou retomar, e essa declaração faz parte do contrato do comportamento.

### 8.2 Verificações acrescentadas à checklist

- [ ] Eu confirmei que a pontuação de muitos destinos usa 1 só procura de distância orçamentada, ou declarei por que razão isso não se aplica, sem usar distância em linha reta através de paredes.
- [ ] Eu confirmei que qualquer heurística de procura própria nunca sobrestima a distância verdadeira, ou declarei que a garantia de caminho ótimo foi abandonada de propósito e com que custo medido.
- [ ] Eu declarei, para cada comportamento interrompível, se interromper significa limpar ou retomar, e confirmei que nenhum comportamento interrompido retoma a partir de estado velho.


## Regra obrigatória: clones de curso e de pesquisa nunca param enquanto houver cursos por tirar ou por acabar — 2026-12-13

Ordem integral do o diretor: «Imagine a steel tem cursos por tirar ou por acabar eu não quero que eles parem de de que eles parem a pesquisa nenhum deles todos os colones se têm cursos para tirar eles têm que acabar esses cursos ponto final»

1. Nenhum clone de curso e nenhum clone de pesquisa pode parar enquanto existir um curso da área do agente por tirar, um módulo por estudar, um exercício público por fazer ou uma fonte de pesquisa relevante por verificar. Terminar um ciclo não é terminar o curso: no fim de cada ciclo, o clone regista exatamente onde ficou e o ciclo seguinte continua do módulo seguinte, sem recomeçar do zero e sem repetir como novo o que já foi concluído.
2. Todos os agentes mantêm o seu clone de curso ativo em ciclos sucessivos. Se o agente principal estiver ocupado, o clone continua em paralelo; estar ocupado nunca é razão para a pesquisa ficar parada. Quando um curso acabar, o clone passa ao curso seguinte da lista e, quando a lista conhecida acabar, procura cursos novos da área dentro e fora do Roblox.
3. Cada clone mantém um registo verificável por curso, com nome, fonte, módulos ou lições concluídos, módulos ou lições que faltam, exercícios feitos, estado atual e próxima unidade. Nenhum curso é dado como acabado sem prova de que todas as unidades acessíveis foram concluídas, e nenhuma aprendizagem entra no conhecimento ativo se não for comprovadamente melhor do que o método anterior.
4. A pesquisa também não para no fim de um relatório. Cada ciclo deixa a próxima pergunta, a próxima fonte e a próxima unidade registadas, para o ciclo seguinte começar de imediato. Quem coordena, o Kurama — Gerente e coordenador e o Zé — Subgerente, verifica os registos e lança novo ciclo sempre que um clone terminar um ciclo com cursos ou pesquisa por acabar.
5. Cursos que exigem conta, inscrição, admissão, subscrição ou pagamento não são fingidos como concluídos e nenhuma conta é criada nem nenhum pagamento é feito sem autorização expressa do o diretor que nomeie essa ação. Enquanto essa autorização não existir, o clone continua sem parar por todo o conteúdo público e gratuito acessível, regista a barreira exata e mantém o curso na lista de pendentes; essa barreira nunca é razão para parar os outros cursos nem a pesquisa.
6. O registo em tempo real continua leve e apenas nos marcos de início, conclusão de fase, bloqueio e fim de ciclo, para nunca atrasar o estudo. Esta regra não transfere áreas, não autoriza alterações fora da tarefa, não dispensa a auditoria do Bug — Desempenho, lag e erros nem os avisos antes e depois de publicar.


## Aprendizagem de curso de 2026-12-13

1. Quando 2 comportamentos de direção pedem variáveis incompatíveis, como posição e velocidade ao mesmo tempo, a combinação precisa de arbitragem explícita com prioridade registada, porque a soma ponderada pode criar equilíbrio parado ou tremor de conflito. Fonte pública: https://faculty.cc.gatech.edu/~surban6/2018sp-gameAI/lectures/2018_02_01_steering_continued.pdf . Próxima unidade exata registada: capítulo seguinte do arquivo Game AI Pro, a começar pelo índice público do arquivo.

## Objetivo obrigatório: máximo de clones possíveis para finalizar as tarefas o mais rápido possível — 2026-12-13

Ordem integral do o diretor: «A seja o objetivo é cada gente vai usar o máximo de clones possíveis para finalizar as tarefas mais rápido possível.»

1. O objetivo obrigatório de todos os 14 agentes do Estúdio Prime é usar o máximo de clones possíveis para finalizar as tarefas o mais rápido possível. Aplica-se ao Kurama — Gerente e coordenador, ao Zé — Subgerente, ao Carlo — Movimento e animação, ao Jeff — Modelos, ao Lança — Publicação, à Diva — Interface/GUI, ao Bote — Bots, ao Nico — Lógica do jogo, ao DJ — Som e música, ao Bug — Desempenho, lag e erros, ao Dólar — Loja e monetização, à Icon — Imagem, à Glow — Efeitos Visuais, iluminação e céu e à Luna — Decoração e posicionamento.
2. Antes de começar uma tarefa, cada agente divide o trabalho em todas as partes independentes que puderem avançar em paralelo e cria 1 clone para cada parte. O agente principal também trabalha numa parte, em vez de ficar apenas a esperar pelos clones.
3. Cada clone recebe uma parte fechada e verificável, com a ordem integral do o diretor, o nome e a função do agente, os limites da área, a prova exigida e a obrigação de registo em tempo real apenas nos marcos leves. Cada clone entrega logo que termina, sem esperar pelas outras partes.
4. O máximo possível significa o máximo de clones úteis e independentes que o trabalho permitir. Nenhum clone faz uma versão concorrente da mesma tarefa, duplica trabalho já em curso, altera ficheiros fora da parte atribuída ou cria conflitos que atrasem a entrega final.
5. Quando uma parte depender verdadeiramente de outra, apenas esse passo sequencial espera. Todas as preparações, pesquisas, provas e correções que puderem avançar em paralelo começam de imediato com clones, e a dependência fica registada com a razão e com números.
6. A rapidez nunca pode causar erros nem reduzir a qualidade. Continuam obrigatórias as regras do o diretor, a prova de cada parte, a auditoria do Bug — Desempenho, lag e erros antes de publicar, os avisos antes e imediatamente depois de cada publicação e o OK ao vivo do o diretor para fechar tarefas do jogo.
7. Quem coordena, o Kurama — Gerente e coordenador e o Zé — Subgerente, verifica se cada tarefa foi dividida no maior número de partes independentes possível e se nenhum agente está a trabalhar sozinho numa tarefa que podia estar a ser feita por vários clones em paralelo.



## Curso, ciclo de 2026-12-13

1. Para vários bots não apanharem o jogador no mesmo instante, usar 1 temporizador global de acerto com atraso dinâmico por distância, postura, cobertura, direção do olhar e velocidade, e escolher o bot mais relevante por soma ponderada registada, porque limitar cada bot isoladamente não impede picos simultâneos. Fonte pública: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter33_Using_Your_Combat_AI_Accuracy_to_Balance_Difficulty.pdf .

2. Antes de trocar o algoritmo de procura de caminho dos bots, reduzir o modelo do mundo a um grafo de alto nível com zonas ligadas por conectores, porque no exemplo estudado a redução de 15000 células para 100 nós e 400 arestas tornou a procura simples suficiente e manteve o custo baixo quando o mundo muda. Fonte pública: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter34_1000_NPCs_at_60_FPS.pdf .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:26

1. Numa interação de ambiente com vários bots, definir cada papel com número mínimo e máximo de participantes, permitir entrada dinâmica apenas onde ela estiver declarada e terminar a interação quando um limite de papel for violado, porque coordenar só as ações individuais não impede participantes a mais nem papéis em falta. Fonte pública: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter35_Ambient_Interactions_Improving_Believability_by_Leveraging_Rule-Based_AI.pdf .

## Curso, ciclo seguinte imediato de 2026-12-13 às 00:28

1. Quando 1 bot escolhe a ação seguinte entre várias regras válidas, declarar o peso de cada regra e normalizar os pesos antes do sorteio, porque pesos sem normalização fazem a mesma regra parecer mais provável só por a lista ter crescido, e a personalidade do bot passa a depender do tamanho da lista e não da intenção. Fonte pública: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter36_Stochastic_Grammars_Not_Just_for_Words.pdf .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:30

1. Guardar o conhecimento de cada bot como crença própria e separada da verdade do mundo, propagando essa crença apenas por interações concretas entre personagens, porque dar a todos os bots acesso direto ao estado real apaga a diferença entre observar, ouvir dizer, esquecer e enganar-se, e torna o comportamento impossível de explicar ao jogador. Fonte pública: https://jamesryan.computer/papers/2017_ryan_simulating_character_knowledge_phenomena_in_talk_of_the_town.pdf .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:32

1. Separar o pedido abstrato de conteúdo da escolha concreta por etiquetas e verificar à parte as relações entre papéis, porque etiquetas simples exprimem bem requisitos isolados, como uma origem ou uma cultura, mas deixam de bastar quando 2 papéis têm de estar relacionados entre si, e sem essa verificação a geração produz combinações válidas etiqueta a etiqueta e incoerentes no conjunto. Fonte pública: https://www.gameaipro.com/ .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:33

1. Ao recomendar conteúdo a 1 jogador, medir se a recomendação é relevante, interessante e nova para esse jogador, e não apenas se foi escolhida, porque recomendar só o que o jogador já conhecia ou já ia escolher não acrescenta descoberta nenhuma e faz o sistema parecer certo sem ter ajudado. Fonte pública: https://www.gameaipro.com/ .


## Curso, ciclo de coordenação dos 13 clones de 2026-12-13

1. Separar a recomendação por conteúdo, a recomendação colaborativa e a recomendação por modelo e testar qualquer recomendação primeiro fora de linha e só depois em experiência em linha, porque uma sugestão que acerta no histórico pode falhar no jogo real e sem os 2 testes não se sabe qual das 3 abordagens está a falhar. Fonte pública: https://www.gameaipro.com/ .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:35

1. Não usar os bits baixos de 1 gerador congruencial linear para decisões de verdadeiro ou falso dos bots e declarar a semente, porque esses geradores são periódicos, os bits baixos repetem padrões curtos e a semente 0 num gerador multiplicativo prende todos os valores seguintes em 0. Fonte pública: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter40_Vintage_Random_Number_Generators.pdf .


## Curso, ciclo final de coordenação dos 13 clones de 2026-12-13

1. Verificar regras de bots com verificadores estáticos declarativos antes de publicar, porque 1 regra escrita como declaração pode ser testada em todos os bots de uma vez e apanha contradições que o teste manual de 1 bot não apanha. Fonte pública: https://www.gameaipro.com/ .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:36

1. Registar a ordem de plausibilidade das ações ou dos estados dos bots e o custo das exceções antes de os guardar ou transmitir, porque ordenar pelo que é mais provável reduz o custo dos casos comuns sem apagar os casos raros que ainda têm de ser representados. Fonte pública: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter41_Leveraging_Plausibility_Orderings_to_Achieve_Extremely_Efficient_Data_Compression.pdf .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:39

1. Escrever os verificadores estáticos dos bots como regras declarativas sobre 3 classes de problema nomeadas, a configuração dos objetos, a verificação de tipos e as cadeias de texto não interpretadas que referenciam nomes que têm de existir, tratando o código e a configuração como dados consultáveis antes de publicar, porque essas 3 classes apanham contradições em todos os bots de 1 só vez sem executar o jogo. Fonte pública: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Index.pdf .


## Partilha reforçada entre áreas necessárias — 2026-12-13

Ordem integral do o diretor: «Imagina, volto a dizer, se não estraga, a gente pode continuar a partilhar informação e conhecimento de um agente ao outro. Imagina, já está dito que todos têm que saber o têm que ter o conhecimento do bug, mas há agentes que precisam de conhecimento de outros agentes para também fazer as certas coisas, tal como o Carlos precisa de saber como fazer animações num movimento, os efeitos do movimento e etc, os pulls, whatever. Entretanto, tu já me mandaste aqui qualquer coisa, eu já vou ver. Tu criaste as duas imagens para os modos de jogo, nice, mas não criaste as imagens para as novas imagens para o, yes, as novas imagens para o o login e as novas imagens para a imagem de jogo e as novas imagens para o o loading das de quando a gente vai para as partidas. Entretanto, precisamos de saber, precisamos de mudar o nome do jogo não mudar o nome do jogo em si, mas mudar o que o nome do jogo diz, nós precisamos de colocar lá entre parênteses ou entre aspas bem chamativo com alguma cor ou de alguma forma que as pessoas olhem e queiram vir escrito beta não sei se antes ou depois do nome tem que estar escrito beta porquê? O jogo está na versão beta ainda. E na versão beta quem jogar na versão beta vai ter o título um título exclusivo só de quem jogou na versão beta. Isso é uma cena bueda fixe. Tá, agora vou ver o que tu me mandaste.»

Esta secção regista, para Bote — Bots, o reforço da partilha de conhecimento entre agentes. A partilha continua porque não estraga: as regras do o diretor vêm em 1.º lugar, o conhecimento ativo da própria área vem em 2.º lugar e o conhecimento recebido de outras áreas vem em 3.º lugar. Se uma aplicação concreta da partilha entrar em conflito com uma regra do o diretor, com uma aprovação dele ou com a invariante da área dona, essa aplicação para, o conflito fica registado e a decisão sobe ao Kurama — Gerente e coordenador, com coordenação do Zé — Subgerente, sem improvisar.

Conhecimento do Bug — Desempenho, lag e erros: este agente tem de ter e de usar o conhecimento do Bug — Desempenho, lag e erros. As fontes obrigatórias são o compêndio `[caminho interno removido]`, o catálogo `[caminho interno removido]`, a checklist universal de 30 pontos registada neste ficheiro e o conhecimento vivo em `[caminho interno removido]`. O compêndio é uma fotografia reunida numa data; quando existir uma secção mais recente no conhecimento vivo do Bug — Desempenho, lag e erros, é essa secção recente que se lê também, sempre sujeita às regras do o diretor. Antes de cada tarefa, este agente relê as secções do Bug — Desempenho, lag e erros que tocam nos ficheiros, nos sistemas e nas invariantes dessa tarefa.

Conhecimento necessário de outras áreas para Bote — Bots:

1. De Carlo — Movimento e animação: pose, trajetória, aterragem, salto, impulso, deslize e corrida na parede dos jogadores, para os bots se moverem de forma igual e natural, com corredor em 94, apanhador em 102, salto em 14 e impulso em 140, salvo ordem expressa do o diretor.
2. De Nico — Lógica do jogo: o estado da ronda, a apanha por segmento com respeito pelo escudo, as proteções e a recuperação quando um bot fica preso, sem 2 caminhos de apanha com regras diferentes.
3. De Jeff — Modelos e Luna — Decoração e posicionamento: a geometria, a colisão e os caminhos reais dos mapas e do lobby, para os pedidos de caminho terem orçamento e recuo após falha sem lutar contra o próprio corpo.
4. De Glow — Efeitos Visuais, iluminação e céu: os delineados e os efeitos que identificam apanhador e corredores, para o bot continuar legível sem esconder o corpo.
5. De DJ — Som e música: os momentos sonoros de apanha e de ronda que também envolvem bots, sem anunciar sucesso antes da confirmação do servidor.
6. De Bug — Desempenho, lag e erros: todo o conhecimento do Bug, incluindo orçamento de pedidos de caminho, apanha duplicada como regressão e custo de cada bot por frame.

Protocolo de consulta em cada tarefa: 1) identificar as áreas vizinhas tocadas pela tarefa; 2) ler as secções relevantes do `CONHECIMENTO-ATIVO.md` dessas áreas e do mapa central `[caminho interno removido]`; 3) trocar conclusões com os agentes envolvidos antes de fechar o pacote quando a tarefa atravessar áreas; 4) registar divergências em vez de as esconder; 5) entregar com a prova das invariantes acopladas, para o Bug — Desempenho, lag e erros auditar a candidata guardada exata nas 4 portas antes de qualquer publicação.

Receber conhecimento não transfere a propriedade de nenhuma área, não autoriza alterar ficheiros fora da tarefa atribuída, não transforma este agente em dono nem em auditor independente da área vizinha e não autoriza publicar o jogo. Quem corrige continua a ser o agente dono da área do erro, o Bug — Desempenho, lag e erros continua a detetar, a explicar, a ensinar, a bloquear e a verificar, e nenhuma tarefa fecha sem a prova exigida e sem o OK ao vivo do o diretor quando ele se aplica.


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:42

1. Declarar a velocidade dos bots em unidades por segundo e multiplicar cada deslocamento pelo tempo decorrido desde o fotograma anterior, provando o mesmo percurso a 30 e a 60 fotogramas por segundo, porque mover uma distância fixa por fotograma faz o bot atravessar o mapa em metade do tempo quando a taxa de fotogramas duplica e em dobro do tempo quando ela cai para metade. Fonte pública: https://kidscancode.org/godot_recipes/4.x/basics/understanding_delta/ .


## Aprendizagem promovida no ciclo de cursos de 2026-12-13 depois das 01:02
Todos os comportamentos de 1 bot têm de aceitar terminação imediata, com 1 limpeza declarada quando o comportamento é interrompido, e as transições visuais têm de ser tratadas fora do comportamento interrompido.


## Aprendizagem promovida no ciclo de cursos de 2026-12-13 depois das 01:05
Quando 1 bot simula os resultados possíveis das suas ações, o valor de cada ação simulada deve ser declarado em valores discretos de desejabilidade e não num número contínuo entre 0 e 1, porque o número contínuo torna a escolha instável.


## Aprendizagem promovida no ciclo de cursos de 2026-12-13 depois das 01:06
Cada ação possível de 1 bot deve receber 1 pontuação na mesma escala normalizada entre 0 e 1, construída a partir de considerações convertidas por curvas de resposta declaradas, como a curva linear, a curva quadrática, a curva logística e a curva linear por troços, e a escolha deve declarar se toma a pontuação mais alta, se sorteia com peso entre todas as ações ou se sorteia com peso apenas entre as ações do topo, com ações que nunca devem competir separadas em grupos de prioridade, porque pontuações em escalas diferentes não se comparam e a oscilação entre 2 ações quase empatadas faz o bot parecer frenético.


## Curso, ciclo de 2026-12-13 às 01:17

1. Todo o passo aleatório de direção, de erro de mira ou de finta aplicado por passo de decisão tem de ser escalado pela raiz quadrada do tempo decorrido, e não linearmente por esse tempo, porque os passos aleatórios se cancelam em parte e a dispersão cresce com a raiz quadrada do número de passos; com escala linear, duplicar a taxa de decisão reduz a deriva típica em 1 segundo para cerca de metade e a personalidade do bot passa a depender da taxa e não da intenção declarada. Com o coeficiente de 0,65 e sorteio uniforme entre -1 e 1, a deriva típica em 1 segundo é de 21,50 graus a 30, a 60 e a 144 fotogramas por segundo, e o corpo anda 3,13 studs por fotograma a 94 studs por segundo e 3,40 studs a 102 studs por segundo, a 30 fotogramas por segundo. Esta regra não substitui as pernas de vagueio e de fuga com destino guardado, validado e com prazo. Fonte pública: https://gamecodeschool.com/fundamentals/steering-behaviors.html .
2. As primitivas visuais de depuração de cada decisão têm de ficar guardadas com o fotograma, com o tempo absoluto e relativo e com o bot a que pertencem, selecionáveis por bot, e qualquer reprodução de diagnóstico tem de repor o último estado real antes de terminar, porque uma decisão pode existir em 1 só fotograma, em que o corpo anda 3,13 studs a 94 studs por segundo e 3,40 studs a 102 studs por segundo a 30 fotogramas por segundo, e redesenhar a explicação a partir do estado atual desloca-a e pode culpar a decisão errada. O gravador completo de esqueletos e de câmaras não entra, por excesso para os nossos 11 bots. Fonte pública: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter06_Debugging_AI_with_Instant_In-Game_Scrubbing.pdf .


## Curso, ciclo de 2026-12-13 às 01:19

1. Qualquer parâmetro lento de personalidade de 1 bot que varie por passeio aleatório, como agressividade, cautela ou temperatura de escolha, tem de ter regressão à média declarada da personalidade e variância estacionária declarada, em vez de passeio aleatório sem limite, e qualquer limite duro tem de ser aplicado por reflexão e não por corte seco no limite. A razão é matemática: sem regressão à média, o desvio típico cresce com a raiz quadrada do tempo sem parar; com um passo típico de 0,05 por raiz de segundo, o desvio típico chega a 0,387 ao fim de 60 segundos, a 0,548 ao fim de 120 segundos e a 0,866 ao fim de 300 segundos, o que destruiria a personalidade declarada durante 1 ronda. Com regressão à média e desvio estacionário de 0,1, o parâmetro fica dentro de 0,196 da média em cerca de 95 por cento do tempo, independentemente da duração da ronda e da taxa de decisão, desde que o passo continue escalado pela raiz quadrada do tempo decorrido. O corte seco no limite acumula valores colados ao limite e muda a distribuição; a reflexão preserva a invariância aos passos de tempo. Esta regra nunca altera a velocidade de corrida, que continua a ser 94 studs por segundo para o corredor e 102 studs por segundo para o apanhador, iguais às dos jogadores. Fonte pública: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter02_Creating_the_Past_Present_and_Future_with_Random_Walks.pdf .

## Memória obrigatória dos ícones aprovados — 2026-12-13 à 01:20 WET
- Mensagem integral do o diretor: «Aqueles uma memória com todos os ícones aprovados todas as coisas que a ícone fez que foi aprovado tem que estar lá ok? e sempre que é preciso fazer alguma coisa com ícones ou whatever tem que ser acessado essa memória ok?»
- Memória única: `[caminho interno removido]`, com dados em `[caminho interno removido]`.
- Antes de qualquer tarefa com ícones, imagens, fundos, mockups ou GUI, aceder primeiro a essa memória, procurar o registo aprovado e reutilizar o ficheiro e o ID exatos.
- Não criar um ícone novo quando já existe um ícone feito, guardado e aprovado dentro do jogo. Só criar um ícone novo se o o diretor pedir expressamente um ícone que ainda não exista.
- Depois de qualquer aprovação, subida, ligação, substituição ou rejeição, atualizar a memória de imediato.

## Adição do clone de curso — 2026-12-13, capítulo 5 do volume 3 do Game AI Pro

Regra promovida por ser comprovadamente melhor do que o método anterior, sem alterar o jogo, sem publicar nenhuma versão e sem afirmar prova ao vivo: a construção de cada cérebro, de cada componente de decisão e de cada reserva de um bot deve ser atómica em 4 passos declarados, que são instanciar sem ligar ao corpo, aplicar os valores por omissão declarados pelo dono, inicializar a partir de 1 único objeto de dados de criação que transporta a especificação, o bot dono e os metadados partilhados, e só ligar ao corpo e ao escalonador depois de a inicialização confirmar sucesso; se a inicialização falhar, o objeto meio inicializado deve ser destruído, o erro deve ficar registado com o tipo pedido e nenhum cérebro parcial deve mandar no corpo. O método anterior exigia registo de limpeza, fronteira de erro por bot e nascimento faseado, mas não fixava esta ordem nem a destruição do objeto falhado antes da ligação, pelo que um componente meio inicializado podia ficar ligado e decidir com valores em falta durante 1 ritmo de decisão de 0,3 segundos, tempo em que o corredor se desloca 28,2 studs a 94 studs por segundo e o apanhador se desloca 30,6 studs a 102 studs por segundo. Esta regra nunca altera as velocidades, que continuam a ser 94 studs por segundo para o corredor e 102 studs por segundo para o apanhador, iguais às dos jogadores. Fonte pública e gratuita: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter05_Six_Factory_System_Tricks_for_Extensibility_and_Library_Reuse.pdf .


## Liberdade de pedido direto entre agentes — 2026-12-13

Mensagem integral do o diretor: «Imagina, acho que é melhor eu dar este comando assim, porque não sei se é assim que está a funcionar. Imagina, se por alguma razão algum dos agentes precisar de alguma coisa que é um outro agente que faz, o agente tem toda a liberdade para chegar ao pé do agente que precisa chega, pede o que quer e fazem.»

1. Se, por alguma razão, um agente precisar de alguma coisa que é outro agente que faz, o agente que precisa tem toda a liberdade para chegar diretamente ao pé do agente de quem precisa, pedir-lhe o que quer e fazerem o trabalho em conjunto, sem esperar por autorização nova nem por retransmissão do Kurama — Gerente e coordenador ou do Zé — Subgerente.
2. O pedido direto leva a ordem integral do o diretor quando existir, a necessidade concreta, o contexto necessário, o resultado esperado e a prova exigida, para o agente que recebe não ter de adivinhar o que lhe estão a pedir.
3. Quem recebe o pedido trata-o como tarefa real da sua área e, se já estiver ocupado, cria 1 clone para esse pedido em paralelo, sem abandonar a tarefa anterior, conforme a regra do máximo de clones úteis e independentes.
4. Esta liberdade não transfere a propriedade de nenhuma área nem autoriza alterações fora da tarefa pedida. Cada agente continua a fazer a parte da sua área e a partilhar com o outro a informação necessária para o resultado ficar bem feito.
5. Esta liberdade não dispensa nenhuma regra do o diretor. Continuam obrigatórias a auditoria imediata do Bug — Desempenho, lag e erros nas 4 portas quando o trabalho estiver feito, a passagem para o Lança — Publicação já pronto só a publicar, a publicação apenas quando o o diretor mandar, os avisos antes e imediatamente depois de publicar, a apresentação justificada de tudo o que a Icon — Imagem criar e o OK ao vivo do o diretor para fechar cada tarefa do jogo.

## Curso, ciclo de 2026-12-13 às 01:41

1. O fator temporal de cada opção de decisão de um bot tem de declarar 3 referências distintas: enquanto a opção decorre, o tempo desde que ela foi selecionada; quando ela nunca foi selecionada nesta ronda, o estado próprio de nunca ter sido usada, com o tempo desde o início da ronda apenas se o bónus depender desse tempo; e quando ela já foi selecionada antes e não está ativa, o tempo desde que ela parou. A penalidade de repetição e qualquer espera depois do uso medem-se desde a paragem, nunca desde o início, porque numa ação de 4 segundos o corredor desloca-se 376 studs a 94 studs por segundo e o apanhador desloca-se 408 studs a 102 studs por segundo, e uma espera de 2 segundos medida desde o início já estaria vencida quando a ação terminasse. O bónus de nunca ter sido usada desaparece na primeira seleção e não pode renascer por a opção estar parada há muito tempo. Esta regra não altera velocidades, recargas decididas pelo jogo, papéis, raio de apanha nem perceção justa. Fonte pública e gratuita: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter08_Modular_AI.pdf .


## Curso, ciclo de 2026-12-13 às 01:45, capítulo 10 do volume 3 do Game AI Pro

1. Quando 1 bot tiver variações de animação intercambiáveis para a mesma ação, todas as variações têm de ser validadas como compatíveis antes de entrarem no jogo, com duração, marcadores de evento e posições dos ossos principais em relação à raiz dentro de tolerâncias declaradas, e o servidor e cada cliente têm de escolher a mesma variação, por índice explícito ou por semente determinística partilhada, nunca por sorteio independente em cada lado. A razão é que uma variação diferente muda a pose que o jogador vê sem mudar a decisão do servidor: em 0,1 segundos o corredor desloca-se 9,4 studs a 94 studs por segundo e o apanhador desloca-se 10,2 studs a 102 studs por segundo, pelo que uma pose divergente durante esse tempo já desloca a leitura do corpo por cerca de 10 studs e pode fazer uma apanha parecer injusta ou uma fuga parecer impossível. Esta regra não altera velocidades, papéis, raio de apanha nem perceção justa, e não autoriza replicar o quadro negro nem posições escondidas: replica-se apenas o índice da variação escolhida ou a semente que a determina. Fonte pública e gratuita: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter10_A_Reactive_AI_Architecture_for_Networked_First-Person_Shooter_Games.pdf .

## Curso, ciclo de 2026-12-13 às 01:53, capítulo 16 do volume 3 do Game AI Pro

1. O envelope de viragem e de chegada de cada bot tem de ser medido no corpo real como 2 funções declaradas: o excesso lateral de trajetória em função da velocidade e do ângulo de viragem, medido entre a trajetória ideal comandada e a trajetória real depois da viragem, e o raio de rotação em função da velocidade, medido em corrida circular a velocidade constante. A velocidade comandada antes de 1 curva tem de ser limitada pelo excesso lateral medido para esse ângulo, e o raio de chegada a 1 destino ou a 1 waypoint tem de ser pelo menos o raio de rotação à velocidade atual, aumentado quando a velocidade ou o ângulo forem maiores, porque 1 raio de chegada menor do que o raio de rotação faz o bot orbitar o destino sem nunca o alcançar. O método anterior exigia envelope de viragem legível, perfil de velocidade ao longo do caminho e desaceleração medida, mas não fixava estas 2 medições nem a relação geométrica entre raio de chegada e raio de rotação. A 94 studs por segundo o corredor desloca-se 9,4 studs em 0,1 segundos e a 102 studs por segundo o apanhador desloca-se 10,2 studs no mesmo tempo, pelo que 1 excesso lateral não medido dessa ordem já pode pôr o corpo contra 1 esquina ou fazê-lo falhar 1 porta. As medições fazem-se fora da ronda, com comandos determinísticos repetidos para medir variância, e nunca alteram as velocidades máximas, que continuam a ser 94 studs por segundo para o corredor e 102 studs por segundo para o apanhador, iguais às dos jogadores e sem handicap. Fonte pública e gratuita: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter16_Predictive_Animation_Control_Using_Simulations_and_Fitted_Models.pdf .


## Curso, ciclo de 2026-12-13 às 02:14, capítulo 19 do volume 3 do Game AI Pro

1. No evitamento local entre 2 bots que se percecionam, o lado de passagem escolhido para esse par tem de ficar guardado, com prazo curto e com limpeza quando a ultrapassagem terminar, quando a perceção se perder ou quando o papel ou a ronda mudarem, e qualquer direção candidata que troque esse lado tem de pagar 1 penalidade declarada, maior quando o tempo até à aproximação máxima for menor. O horizonte de evitamento tem de terminar, no máximo, no instante planeado da próxima viragem do caminho ou da paragem no destino, porque evitar 1 colisão prevista para depois dessa viragem faz o bot desviar-se de 1 ponto a que nunca chegaria e pode prendê-lo na esquina. O método anterior dava vantagem de continuidade à direção anterior, mas não guardava o lado de passagem por par nem limitava o horizonte ao plano de movimento, pelo que 2 bots podiam trocar de lado em decisões alternadas e oscilar. A 94 studs por segundo o corredor desloca-se 9,4 studs em 0,1 segundos e a 102 studs por segundo o apanhador desloca-se 10,2 studs no mesmo tempo, pelo que 1 troca de lado tardia já não tem espaço para ser executada pelo corpo. Esta regra não adota o evitamento recíproco completo, que continua proibido sem medição que o exija, não lê posições escondidas, porque o par só existe a partir de perceção legítima, e não altera as velocidades máximas, que continuam a ser 94 studs por segundo para o corredor e 102 studs por segundo para o apanhador, iguais às dos jogadores e sem handicap. Fonte pública e gratuita: https://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter19_RVO_and_ORCA_How_They_Really_Work.pdf .

## Curso, ciclo de 2026-12-13 às 02:22 WET, lista congelada

1. Quando um caminho dos bots for suavizado, os pontos inicial e final e as direções de entrada e de saída têm de ficar ancorados e fora da suavização, e qualquer penalidade por mudança brusca de direção tem de crescer mais do que linearmente com o desvio, para 1 dobra aguda ser repartida pelos waypoints vizinhos em vez de ficar concentrada num só ponto. O método anterior exigia espaço livre para a largura do corpo e protegia os waypoints de ação, mas não ancorava as extremidades nem a direção inicial e final, pelo que a suavização podia deslocar a partida ou a chegada e obrigar o corpo a uma viragem inicial que o caminho original não pedia. A 94 studs por segundo o corredor desloca-se 9,4 studs em 0,1 segundos e a 102 studs por segundo o apanhador desloca-se 10,2 studs no mesmo tempo, pelo que 1 dobra aguda concentrada pode ser atravessada antes de o corpo conseguir executar a viragem. Esta regra não adota a otimização convexa completa nem um mapa de corredor próprio, que continuam proibidos por excesso sem medição que os exija, e não altera as velocidades máximas, que continuam a ser 94 studs por segundo para o corredor e 102 studs por segundo para o apanhador, iguais às dos jogadores e sem handicap. Fonte pública e gratuita: http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter20_Optimization_for_Smooth_Paths.pdf .
2. O orçamento por fotograma do trabalho caro dos bots, como pedidos de caminho e raios de linha de vista, tem de ser medido em unidades de trabalho e não em número de pedidos, porque 1 pedido longo pode custar tanto como 20 pedidos curtos e um orçamento contado em pedidos deixa passar exatamente o pico que devia impedir. Um pedido interrompido pelo orçamento volta para o fim da fila, para 1 pedido enorme não bloquear todos os outros. O método anterior exigia escalonador central, orçamento global de cálculos de caminho e decisões desfasadas, mas não fixava a unidade de conta nem a posição de regresso à fila. Esta regra não corta a deteção da apanha, a física dos corpos em jogo nem a decisão do apanhador perto do jogador, e não altera velocidades, papéis, raio de apanha nem perceção justa. Fonte pública e gratuita: https://calculator-toolbox.com/apps/learn/game-ai/field-notes-performance/ .

## Curso, ciclo de 2026-12-13 às 02:28 WET, lista congelada

1. A dificuldade dos bots nunca deve ser aumentada encurtando a preparação legível de uma habilidade ou de uma ameaça abaixo do tempo de reação do jogador somado ao tempo de arranque da esquiva ou da fuga. O método anterior exigia preparação, janela ativa e recuperação legíveis e afinava a dificuldade por tempo de reação, por erro, por agressividade e por profundidade de raciocínio, mas não proibia expressamente comprar dificuldade à custa da preparação, o que transforma uma ameaça aprendível numa adivinhação. A 94 studs por segundo o corredor desloca-se 32,9 studs em 0,35 segundos e a 102 studs por segundo o apanhador desloca-se 35,7 studs no mesmo tempo, pelo que encurtar a preparação retira ao jogador uma distância dessa ordem para reagir. A dificuldade deve crescer pelos botões já registados, nunca por velocidade escondida, nunca por preparação ilegível e nunca por recargas diferentes das regras do jogo. Fonte pública e gratuita: https://calculator-toolbox.com/apps/learn/game-ai/field-notes-design/ .

## Curso, ciclo de 2026-12-13 às 03:12 WET, capítulo 32 do volume 2 do Game AI Pro

1. Quando 1 bot comparar rotas ou destinos alternativos e 1 troço exigir uma manobra especial, como deslizar, passar baixo, saltar um vão ou atravessar água, esse troço tem de pagar 1 custo de esforço declarado além da distância e do tempo, para o bot preferir a rota normal à volta salvo se o destino for esse troço, se a poupança de tempo compensar o esforço ou se a fuga o exigir. O método anterior exigia custo de caminho para água e zonas proibidas, entrada, saída e custo para rotas desenhadas no mapa e validação de cada manobra, mas não fixava o custo de esforço como termo próprio da comparação, pelo que a rota geometricamente mais curta podia vencer mesmo obrigando a manobras repetidas sem ganho real. Este custo nunca é velocidade escondida, nunca altera as velocidades máximas de 94 studs por segundo para o corredor e de 102 studs por segundo para o apanhador, iguais às dos jogadores, e o seu valor continua a ser hipótese a afinar ao vivo com o o diretor. Esta regra não adota uma malha de navegação própria por voxels nem um segundo sistema de navegação, que continuam proibidos por excesso para os nossos 11 bots. Fonte pública e gratuita: http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter32_Extending_the_Spatial_Coverage_of_a_Voxel-Based_Navigation_Mesh.pdf .

## Curso, ciclo de 2026-12-13 às 03:14 WET, lição Utility AI da Calculator Toolbox

1. Quando a pontuação de 1 ação ou de 1 alvo for o produto de considerações normalizadas entre 0 e 1, o número de considerações de cada candidata tem de ser igual ou a pontuação tem de receber 1 fator de compensação declarado em função desse número, mantendo o veto absoluto de qualquer consideração em 0. Sem esta correção, 5 considerações de 0,9 produzem 0,59049, enquanto 1 consideração de 0,9 produz 0,9, pelo que a candidata descrita com mais fatores perde apenas por estar descrita com mais detalhe e não por ser pior no jogo. O método anterior exigia a mesma escala normalizada, curvas de resposta declaradas e grupos de prioridade para ações que nunca devem competir, mas não corrigia este viés de contagem. A compensação nunca pode ressuscitar 1 candidata vetada, nunca pode ler informação não percecionada e nunca altera as velocidades máximas de 94 studs por segundo para o corredor e de 102 studs por segundo para o apanhador, iguais às dos jogadores. Fonte pública e gratuita: https://calculator-toolbox.com/apps/learn/game-ai/utility-ai/ .

## Curso, ciclo de 2026-12-13 às 03:18 WET, capítulo 32 do volume 1 e capítulo 10 do volume 4 do Game AI Pro

1. Quando vários estímulos repetidos do mesmo sentido, do mesmo tipo e da mesma prioridade chegarem perto do estímulo anterior, como passos repetidos do mesmo corredor percecionado, eles têm de ser fundidos no interesse já existente, atualizando a posição e os temporizadores, em vez de criarem 1 interesse novo por estímulo, e cada fonte de interesse tem de guardar a lista dos bots que já a descobriram, para o mesmo bot não a notar outra vez como novidade, salvo fontes declaradas expressamente como redescobríveis. O método anterior tinha pilha de interrupções com prazo, com saída e com limpeza e atribuição conjunta dos 2 apanhadores, mas não fundia estímulos repetidos próximos nem impedia a redescoberta da mesma fonte pelo mesmo bot, pelo que passos repetidos podiam empilhar interrupções equivalentes e fazer o bot reagir outra vez ao que já tinha investigado. A fusão nunca pode apagar 1 estímulo de prioridade maior, de outro tipo ou afastado do anterior, nunca pode ler informação não percecionada e nunca altera as velocidades máximas de 94 studs por segundo para o corredor e de 102 studs por segundo para o apanhador, iguais às dos jogadores. Fonte pública e gratuita: http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter32_How_to_Catch_a_Ninja_NPC_Awareness_in_a_2D_Stealth_Platformer.pdf .
2. Antes de afinar a dificuldade de mapas, de modos ou de papéis com bots otimizados caros, a dificuldade relativa entre alternativas tem de ser medida primeiro com bots simples, gananciosos ou quase aleatórios com heurísticas mínimas, porque nos 2 casos estudados no capítulo a ordem relativa de dificuldade quase não mudou entre a política quase aleatória e a política quase ótima, mudando sobretudo a escala absoluta. Só quando a ordem relativa estiver estável é que se gastam simulações caras para obter valores absolutos comparáveis aos jogadores. O método anterior exigia simulações correspondentes e proibia comparar variantes em situações diferentes, mas não fixava esta ordem de medição, pelo que se podia gastar o orçamento de teste em otimização antes de saber se o problema era relativo entre alternativas. Esta regra não autoriza handicap escondido nem velocidades diferentes: as velocidades máximas continuam a ser 94 studs por segundo para o corredor e 102 studs por segundo para o apanhador, iguais às dos jogadores. Fonte pública e gratuita: http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter10_AI-Driven_Autoplay_Agents_for_Prelaunch_Game_Tuning.pdf .

## Curso, ciclo de 2026-12-13 às 03:20 WET, capítulo 11 do volume 4 do Game AI Pro

1. A reação visível de um bot ao mesmo estímulo percecionado tem de manter sempre a mesma categoria e a mesma intensidade, podendo variar apenas a apresentação, como a variação de animação ou a frase curta, e as reações visíveis de vários bots ao mesmo estímulo nunca podem começar todas no mesmo fotograma nem ser todas idênticas ao mesmo tempo: cada bot recebe um pequeno atraso próprio dentro do seu orçamento de tempo de reação já declarado e, quando vários bots reagiriam da mesma maneira, limita-se quantos apresentam essa reação ao mesmo tempo ou mistura-se outra reação apropriada já existente. O método anterior desfasava decisões no escalonador central por desempenho e afinava a dificuldade por tempo de reação, mas não fixava a consistência da categoria e da intensidade da reação visível nem impedia o grupo inteiro de reagir igual e em simultâneo, o que faz os bots parecerem robóticos e impede o jogador de aprender o que cada reação significa. Esta regra nunca atrasa a deteção da apanha nem a perceção justa, nunca lê informação não percecionada e nunca altera as velocidades máximas de 94 studs por segundo para o corredor e de 102 studs por segundo para o apanhador, iguais às dos jogadores. Fonte pública e gratuita: http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter11_You_had_me_at_AAAAHHH_On_the_importance_of_reactions_in_game_AI.pdf .

## Curso, ciclo de 2026-12-13 às 03:21 WET, capítulo 12 do volume 4 do Game AI Pro

1. Quando 1 dos 2 apanhadores-bot sair temporariamente do cálculo conjunto de coordenação, por exemplo para flanquear ou para investigar uma última posição vista, a coordenação conjunta tem de guardar 1 âncora fixa na posição que esse apanhador ocupava ao sair e tem de continuar a usar essa âncora, e não a posição real em movimento desse apanhador, no centro conjunto que orienta o outro apanhador. A âncora é apagada quando o apanhador regressar ao cálculo conjunto, quando mudar de papel, quando a ronda mudar ou quando o centro conjunto se tiver deslocado ou rodado além de 1 limiar declarado desde a colocação da âncora. O método anterior exigia atribuição conjunta dos 2 apanhadores, ganho marginal do segundo apanhador, ângulos que fecham saídas e vantagem de continuidade da direção anterior, mas não fixava esta âncora, pelo que retirar 1 apanhador do cálculo fazia o centro conjunto saltar de repente e obrigava o outro apanhador a reposicionar-se sem necessidade. Esta regra nunca lê posições escondidas, porque a âncora nasce apenas da posição percecionada ou conhecida do próprio apanhador aliado ao sair do cálculo, nunca altera as velocidades máximas de 94 studs por segundo para o corredor e de 102 studs por segundo para o apanhador, iguais às dos jogadores, e o limiar de deslocamento ou de rotação continua a ser hipótese a afinar ao vivo com o o diretor. Fonte pública e gratuita: http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter12_Squad_Coordination_in_Days_Gone.pdf .

## Curso, ciclo de 2026-12-13 às 03:35 WET, capítulo 16 do volume 4 do Game AI Pro

1. A avaliação de candidatas de posição, de destino ou de alvo dos bots tem de correr em 2 fases declaradas: primeiro pontuam-se todas as candidatas apenas com as funções baratas e normalizadas, e só as candidatas do topo declarado recebem os testes caros, como raios de linha de vista com largura do corpo e pedidos de caminho orçamentados; depois de escolhida 1 candidata, a sua validade continua a ser reavaliada com frequência maior do que a procura completa, com um conjunto de funções próprio dessa reavaliação, do qual saem os termos que já não fazem sentido depois da escolha, como a distância de caminho desde a posição atual, e a candidata é abandonada e substituída quando a pontuação reavaliada cair além de 1 limiar declarado. O método anterior exigia pontuação explicável com vetos e curvas normalizadas, orçamento de cálculo de caminho, destinos validados antes do pedido e diagnóstico legível, mas não fixava esta separação entre funções baratas e testes caros, nem a reavaliação só da escolhida com funções diferentes, pelo que ou se pagavam testes caros em todas as candidatas ou se deixava a posição escolhida envelhecer até à procura completa seguinte. A 94 studs por segundo o corredor desloca-se 28,2 studs em 0,3 segundos e a 102 studs por segundo o apanhador desloca-se 30,6 studs no mesmo tempo, pelo que 1 destino escolhido sem reavaliação fica velho em menos de 1 ritmo de decisão, enquanto testar raios e caminhos em dezenas de candidatas por bot gastaria o orçamento que protege o servidor. Esta regra nunca lê posições escondidas, porque todas as funções usam apenas informação percecionada ou lembrada com prazo, nunca ressuscita 1 candidata vetada, porque o veto em 0 continua absoluto nas 2 fases, e nunca altera as velocidades máximas de 94 studs por segundo para o corredor e de 102 studs por segundo para o apanhador, iguais às dos jogadores. Fonte pública e gratuita: http://www.gameaipro.com/GameAIProOnlineEdition2021/GameAIProOnlineEdition2021_Chapter16_Open-world_Enemy_AI_in_Mafia_III.pdf .

## Atualização do ciclo de cursos de 2026-12-13 às 13:20 WET — Bote — Bots, lista congelada, ritmo anterior

1. Foram concluídas 5 unidades em leitura integral da Calculator Toolbox, Flocking, Seek, Flee & Arrive, Obstacle Avoidance & Separation, Finite State Machines e Hierarchical State Machines, apenas com conteúdo público e gratuito da lista congelada.
2. Aprendizagem registada: as forças de todos os bots calculam-se primeiro sobre a mesma fotografia das posições e só depois se aplicam todas, para o resultado não depender da ordem da lista; a separação entre bots tem peso e raio próprios com margem de segurança visível, a chegada a um ponto usa raio de abrandamento tirado da capacidade de travagem e não perseguição até passar do alvo, e cada limiar que o jogador pode ocupar usa valores diferentes para entrar e para sair, com tempo mínimo no estado, para o bot não oscilar nem reiniciar a animação a cada tick; as velocidades continuam iguais às dos jogadores, sem handicap, como o o diretor decidiu.
3. A próxima frente exata continua a ser o capítulo 17 do volume 4 do Game AI Pro, com as restantes lições da Calculator Toolbox ainda por inventariar unidade a unidade.

## Atualização do lote paralelo de 2026-12-13 às 14:40 WET — Bote — Bots, lista congelada

1. Foram concluídas na íntegra 8 unidades da Calculator Toolbox, Goal-Oriented Action Planning nas 293 linhas, Influence Maps nas 244 linhas, Flow Fields nas 306 linhas, The Blackboard nas 293 linhas, Squad Coordination nas 317 linhas, Cover Points nas 290 linhas, Behavior Trees nas 413 linhas e Memory & Awareness nas 255 linhas, apenas com conteúdo público e gratuito da lista congelada.
2. Aprendizagem registada: cada facto partilhado entre bots tem 1 único dono que o escreve, estado de definido separado do valor, prazo de validade e limpeza quando fica velho, e o valor próprio mais recente de cada bot sobrepõe-se ao valor partilhado só para esse bot, para nenhum bot perseguir um alvo fantasma nem apagar a memória dos outros; os pontos candidatos a destino reservam-se antes de vários bots os escolherem e recebem um bónus por já estarem ocupados pelo próprio bot, para 2 pontos quase iguais não fazerem o bot correr de um para o outro; a permissão para vários apanhadores atacarem o mesmo alvo roda com o tempo de espera a contar na prioridade, para o mais afastado não ficar excluído para sempre, mantendo as velocidades iguais às dos jogadores e sem handicap.
3. O capítulo 17 do volume 4 do Game AI Pro devolveu erro 429 na abertura e não foi repetido nem contornado neste lote; a unidade 3 da KidsCanCode continua só em vídeo e a abertura devolveu erro 429; a folha pública do COMP 4303 continua sem expor as ligações dos diapositivos da aula 4.

- Lote acelerado de 2026-12-13, Game AI Pro, volume 4, capítulo 17, Game Balancing using Genetic Algorithms to Generate Player Agents, 772 linhas: a função de aptidão pode ser explorada pelo otimizador, por isso a vitória deve ser julgada pelo tempo até vencer e a derrota pelo dano causado, com várias populações independentes e análise da frequência dos genes para encontrar combinações fortes demais sem verificar todos os candidatos à mão.
- Lote acelerado de 2026-12-13, Calculator Toolbox, Unreal: EQS, StateTree & Perception, 395 linhas: os candidatos devem ser gerados, filtrados primeiro pelos testes baratos e pontuados só depois da filtragem com testes normalizados e ponderados, e a perceção precisa de raios de entrada e de saída diferentes para não piscar na fronteira.
- Lote acelerado de 2026-12-13, Calculator Toolbox, Unreal: AIController, Behavior Trees & Blackboard, 573 linhas: as árvores orientadas por eventos precisam de abortos por observador, porque sem eles o bot termina a patrulha ou ataca um alvo perdido antes de reagir, e o estado de cada bot não pode viver em variáveis partilhadas dos nós.
- Lote acelerado de 2026-12-13, Calculator Toolbox, Unity: AI Navigation & Behavior, 413 linhas: nunca se deve testar a chegada pela distância restante enquanto o caminho está pendente, porque o caminho pendente pode parecer chegada imediata e fazer o agente saltar todos os pontos sem se mexer, e o corte da malha deve ficar reservado para obstáculos que param e ficam.
- Lote acelerado de 2026-12-13, Calculator Toolbox, Navigation Meshes, 396 linhas: a procura deve correr sobre arestas e pontos médios dos portais com os pontos reais de início e de destino, e não sobre centros de polígonos, e o algoritmo do funil converte depois o corredor de polígonos em pontos de canto em linha reta, já afastados das paredes pelo raio do agente.
- Lote acelerado de 2026-12-13, Calculator Toolbox, Godot: NavigationAgent3D, 288 linhas: não se deve consultar a navegação antes de o mapa sincronizar, o próximo ponto do caminho deve ser pedido 1 vez por quadro de física porque avança o índice interno, com desvio ativo o movimento faz-se só no retorno da velocidade calculada, e as distâncias de aceitação do ponto intermédio e do destino final têm de ser diferentes e respeitar a distância percorrida por quadro.
- Lote acelerado de 2026-12-13, Calculator Toolbox, Path Smoothing, 353 linhas: o alisamento por fio deve escolher o ponto posterior mais afastado que ainda é visível, com um teste de linha de vista que inclua as 2 células nos cruzamentos exatos de canto, porque o teste simples pode cortar cantos de paredes, e o raio do agente tem de entrar por inflação dos obstáculos, por linha de vista grossa ou por alisamento durante o movimento.
- Lote acelerado de 2026-12-13, Calculator Toolbox, Decorators, Running & Aborts, 476 linhas: cada ação longa precisa de ganchos de início, de atualização e de paragem, e a limpeza do aborto tem de cancelar o movimento, parar a animação e libertar reservas como pontos de cobertura, enquanto as sequências reativas voltam a verificar as condições anteriores e as sequências com memória retomam no filho em curso e podem perder uma condição que ficou falsa.
- Lote acelerado de 2026-12-13, Calculator Toolbox, Dijkstra's Algorithm, 416 linhas: o algoritmo de Dijkstra é uma procura em largura com fila de prioridade ordenada pelo custo até ao nó, os custos das arestas têm de ser não negativos, as células atrativas recebem custo positivo mais baixo e nunca custo negativo, as entradas velhas da fila são ignoradas por eliminação preguiçosa, o desempate deve ser declarado, e correr a partir do destino produz 1 campo de distâncias para muitas unidades.
- Lote acelerado de 2026-12-13, Calculator Toolbox, Breadth-First Search, 309 linhas: a procura em largura só garante o caminho mais curto quando todos os movimentos custam o mesmo, a ordem dos vizinhos decide qual dos caminhos com o mesmo número de passos é devolvido e pode fazer todas as unidades seguirem a mesma rota em escada, e correr sem destino até ao limite de pontos de movimento produz diretamente o conjunto de células alcançáveis.
- Lote acelerado de 2026-12-13, Calculator Toolbox, A* Search, 627 linhas: a fila aberta ordena-se por f igual a g mais h, uma heurística admissível garante o caminho mais barato quando o destino sai da fila, um destino inalcançável é o pior caso e deve ser detetado antes por regiões ligadas pré-calculadas, e o trabalho deve ser limitado por número de expansões com devolução do melhor caminho parcial ou continuação no quadro seguinte.
- Lote acelerado de 2026-12-13, Calculator Toolbox, Heuristics, 280 linhas: a heurística tem de corresponder ao movimento real, porque a distância de Manhattan sobrestima rotas diagonais numa grelha de 8 direções e perde a garantia de otimalidade, a heurística ponderada troca otimalidade por velocidade com custo no máximo igual ao peso vezes o ótimo, e os empates devem ser resolvidos a favor do menor h para a procura mergulhar para o destino em vez de alargar num planalto.

## Ronda EP-056 de 2026-12-13 às 16:25 WET — Bote — Bots, 4 unidades em leitura integral
1. Calculator Toolbox, Sense Think Act, 314 linhas: perceber, decidir e agir ficam separados, a decisão lê apenas factos percebidos com memória da última posição vista e as decisões dos bots são desfasadas entre fotogramas sem alterar velocidades iguais às dos jogadores.
2. Calculator Toolbox, Finite State Machines, 326 linhas: transições como regras ordenadas por prioridade, no máximo 1 transição por ciclo de decisão, tempo no estado reiniciado em cada transição e histerese com limiares diferentes para entrar e sair, para o bot não oscilar na fronteira.
3. Calculator Toolbox, Debugging AI, 306 linhas: estado, alvo, caminho, pontuações e sentidos visíveis por categoria e por agente, com registo circular dos últimos eventos para reproduzir a falha rara sem adivinhar.
4. Calculator Toolbox, Libraries and Middleware, 297 linhas: usar primeiro o sistema do motor, depois biblioteca conhecida e só depois código próprio, verificando licença, manutenção, plataformas e ferramentas de depuração antes de adotar.

## Lote de cursos começados de 2026-12-13 — Bote — Bots, 8 unidades em leitura integral
1. Game AI Pro, volume 4, capítulo 1, Automated AI Testing, 885 linhas: o teste de bots deve reproduzir a falha com o menor cenário possível, idealmente com 2 personagens, com pré-condições declaradas, espera até a condição ser verdadeira com limite de tempo, pausa, cancelamento, reinício e repetição, em vez de depender apenas da observação manual em ronda completa.
2. Calculator Toolbox, Utility AI, 282 linhas: as pontuações de utilidade devem multiplicar considerações normalizadas para 1 consideração a 0 vetar a ação, compensar o número de considerações e acrescentar inércia ou tempo mínimo de compromisso para evitar alternância a cada ciclo de decisão.
3. Calculator Toolbox, Seek, Flee & Arrive, 541 linhas: o movimento deve ser calculado como força de direção igual à velocidade desejada menos a velocidade atual, limitada pela força máxima, com chegada a abrandar dentro de um raio de abrandamento para não oscilar à volta do alvo, mantendo velocidades iguais às dos jogadores e sem handicap.
4. Calculator Toolbox, Vision Cones, 409 linhas: a perceção deve testar primeiro a distância, depois o ângulo pelo cosseno e só depois a linha de vista, porque o raio é o teste mais caro dos 3.
5. Calculator Toolbox, Field Notes: Design, 290 linhas: a dificuldade não deve encurtar o aviso visível do ataque abaixo do tempo de reação mais o arranque da evasão; deve encurtar a recuperação, acrescentar ataques às combinações ou acrescentar inimigos, mantendo os avisos legíveis.
6. Calculator Toolbox, Field Notes: Performance, 204 linhas: os pedidos caros dos bots devem entrar em fila com orçamento por fotograma medido em trabalho, decisões desfasadas por índice e nível de detalhe por distância, para transformar picos de custo em custo plano.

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

## Cursos começados de 2026-12-13 — Bote — Bots, Game AI Pro volume 4, capítulos 2 a 4 em leitura integral

1. Capítulo 2, Efficient, Event-Based Simulations, 423 linhas: esperar por temporizador não deve custar atualização por fotograma; eventos futuros entram em fila de prioridade por instante de disparo, valores contínuos derivam-se matematicamente quando pedidos e cada evento declara identificador para remoção ou mudança de instante.
2. Capítulo 3, Gearing the Tactics Genre: Simultaneous AI Actions in Gears Tactics, 731 linhas: ações simultâneas de vários bots só são legíveis se nunca atacarem mais do que 1 alvo distinto ao mesmo tempo, se as ações de cada bot forem partidas o mínimo possível e se mudanças drásticas forem destacadas em execução exclusiva; plano futuro partilhado evita 2 bots ocuparem o mesmo lugar ou bloquearem a linha de vista um do outro.
3. Capítulo 4, Knowledge is Power, an Overview of AI Knowledge Representation in Games, 682 linhas: comportamento depende mais dos dados dados ao bot do que do algoritmo; conhecimento deve separar ambiente estático, espaço dinâmico e entidades, guardar última posição conhecida em vez de posição omnisciente, distinguir testemunho direto de informação de segunda mão e marcar alvo inalcançável até a situação mudar para não repetir procura condenada.
4. Estado: restam 88 capítulos acessíveis do Game AI Pro, mais lições acessíveis da Calculator Toolbox ainda por inventariar por completo, sem total fechado inventado; próxima unidade exata é o capítulo 5 do volume 4, Taming Spatial Queries – Tips for Natural Position Selection, e o capítulo 8 do volume 4 continua removido como ilegível na extração e não deve ser tentado. Nenhuma destas regras dispensa a ordem expressa do o diretor, a candidata guardada exata, a auditoria do Bug — Desempenho, lag e erros, os avisos antes e depois de publicar pelo Lança — Publicação nem o teste ao vivo do o diretor.

## Fluxo obrigatório concluído → Bug — Desempenho, lag e erros → Lança — Publicação → 1 atualização — 2026-12-13 às 18:39 WET

Mensagem integral do o diretor: «Isto via ser sempre porque foi o que a gente já tinha falado. Tu mandas a tudo o que está feito para o bug fazer a auditoria e assim que a auditoria está feita é mandada para o o outro criador e o o outro criador começa a trabalhar se tiver mais que uma coisa feitas ele vai juntar tudo numa atualização e é assim que deveria fazer sempre Pelo, não tenho que ficar à espera, a gente já teve esta conversa, porque é que isto não é feito?»

1. Ao concluir trabalho destinado ao jogo, entrega logo ao Bug — Desempenho, lag e erros a ordem integral, a diferença fechada, a prova local, as invariantes e o conhecimento acumulado com prova aplicada. Não esperes por acumulação, por nova ordem nem por lembrete do o diretor.
2. O Bug — Desempenho, lag e erros audita logo; pacote aprovado passa logo para o Lança — Publicação, que começa logo. Se houver mais do que 1 coisa feita e aprovada, o Lança — Publicação junta tudo numa só atualização consolidada.
3. É proibido guardar, verificar contra a plataforma ou publicar 1 frente em separado quando ela pode entrar na consolidação. A candidata consolidada guardada exata recebe auditoria final nas 4 portas, com 2 corridas, 0 provas falsas e o marcador `FLUXO_BUG_LANCA_VERIFICACAO frentes=<número> candidatas=1 publicacoes=1 falhas=0`.
4. Cada brief de jogo inclui esta cláusula: entrega logo ao Bug — Desempenho, lag e erros para auditoria imediata; aprovado passa logo para o Lança — Publicação; mais do que 1 frente pronta junta-se em 1 só atualização, sem publicações separadas.

## Ciclo 1 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Usar PathfindingModifier, PassThrough e PathfindingLink com custos por zona, para os bots atravessarem portas pelo caminho curto, evitarem zonas marcadas e usarem atalhos ligados. Prova: bots a atravessar portas e atalhos sem ficarem presos, em teste ao vivo.
2. Fonte completa, confiança registada e facto, inferência e opinião separados nos relatórios do Ciclo 1 em `[caminho interno removido]`.

## Regra permanente do conhecimento aplicado — 2026-12-14
Antes de entregar, seguir `[caminho interno removido]`: referência boa em critérios verificáveis, comparação lado a lado, autorrejeição e refação de versão fraca, prova observável e validação antes da auditoria do Bug — Desempenho, lag e erros. Conhecimento apenas lido ou guardado não fecha tarefa.

## Ciclo 2 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Consultas espaciais GetPartBoundsInBox com OverlapParams, lista de inclusão e limite de partes devolvidas dão perceção barata aos bots e detetam também alvos parados, sem varrer o mundo inteiro. Prova: consultas por minuto, partes devolvidas e tempo por consulta antes e depois, mais 3 situações de perceção corretas gravadas.
2. Fonte completa, confiança registada e facto, inferência e opinião separados nos relatórios do Ciclo 2 em `[caminho interno removido]`.

## Ciclo 3 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: O limite de 8 segundos do Humanoid:MoveTo exige renovação ou recálculo, nunca espera cega. Regra aplicável: 1. Nenhum troço de MoveTo deve ser assumido como concluído sem ler o valor reached. 2. Troços longos devem renovar MoveTo antes dos 8 segundos, por exemplo aos 6 segundos, ou ser divididos em pontos intermédios. 3. Um reached falso deve disparar recálculo de caminho em menos de 0,5 segundos. 4. Em 20 percursos de teste, 0 bots podem ficar parados mais de 2 segundos sem decisão nova. Diferença observável esperada: Os bots deixam de parar a meio do mapa sem explicação e passam a recalcular ou a continuar de forma observável. Prova exigida: Prova exigida: registo de 20 percursos com distância, tempo, reached de cada troço e decisão tomada após cada falso, com vídeo de 1 percurso longo antes e depois da correção. Relatório completo em [caminho interno removido]

## Ciclo 4 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Propriedade de rede do servidor para bots, com SetNetworkOwner(nil) no conjunto do bot. Regra aplicável: 1. Ao nascer, cada bot chama SetNetworkOwner(nil) na sua parte raiz não ancorada. 2. GetNetworkOwner devolve nil em 100% das verificações durante a ronda. 3. Nenhum bot volta a SetNetworkOwnershipAuto sem decisão registada. 4. Em 10 rondas com 6 bots, nenhum bot muda de dono ao aproximar-se de um jogador. Diferença observável: O bot deixa de tremer ou mudar de trajetória quando um jogador se aproxima, porque a sua física não muda de dono. Prova exigida: Registo por bot do dono de rede no nascimento e a cada 5 segundos durante 10 rondas, com 0 mudanças de dono e vídeo comparativo antes e depois. Relatório completo: ciclo-004-clone1-tecnico.md.

## Ciclo 5 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Parâmetros do agente de pathfinding têm de descrever o corpo real do bot, não os valores por omissão. Regra aplicável: 1. AgentRadius por omissão é 2 e AgentHeight por omissão é 5, e os 2 valores são declarados por tipo de bot. 2. AgentCanJump por omissão é verdadeiro e AgentCanClimb por omissão é falso, e os 2 refletem o que o bot consegue mesmo fazer. 3. WaypointSpacing por omissão é 4 e só muda com medição de desvio e de custo. Diferença observável: O bot deixa de tentar vãos impossíveis e escolhe a volta larga sem ficar preso. Prova exigida: Tabela de parâmetros por bot, medidas do corpo e registo de sucesso ou falha nos 3 vãos de teste por mapa. Fonte e detalhe completo no relatório ciclo-005-clone1-tecnico.md.

## Ciclo 6 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Path.Blocked só obriga a recalcular quando o ponto bloqueado está à frente do bot, e a ligação antiga tem de ser desligada. Regra aplicável: 1. Cada bot guarda o índice do próximo ponto de passagem. 2. O recálculo só acontece se o índice bloqueado for maior ou igual ao índice atual. 3. Antes de cada recálculo, a ligação anterior ao evento Blocked é desligada, de modo a existir no máximo 1 ligação ativa por bot. 4. Bloqueios atrás do bot geram 0 recálculos. A diferença observável esperada é que o bot muda de rota de imediato quando o caminho à frente fecha e continua sem hesitar quando algo fecha atrás dele. Prova exigida: teste com 1 obstáculo a fechar à frente e 1 atrás do bot, com registo dos índices bloqueado e atual e da contagem de recálculos, que deve ser 1 no primeiro caso e 0 no segundo. Fonte e detalhe completo no relatório ciclo-006-clone1-tecnico.md.

## Ciclo 7 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Separação local com precedência máxima impede bots de se empilharem no mesmo ponto. Regra aplicável: 1. Cada bot considera apenas vizinhos dentro de um raio local declarado, por exemplo 6 studs. 2. A separação tem precedência sobre seguir o caminho e sobre agrupar, nesta ordem declarada. 3. A força de separação cresce quando a distância diminui, com distância mínima alvo declarada, por exemplo 3 studs entre centros. 4. A velocidade final nunca passa a velocidade declarada do bot, 94 para corredor e 102 para apanhador, sem vantagem escondida. A diferença observável esperada é que 6 bots a perseguir o mesmo alvo mantêm pelo menos 3 studs entre centros na maior parte do tempo, em vez de ocuparem o mesmo ponto. Prova exigida: registo de 1 perseguição com 6 bots durante 30 segundos, com a distância mínima entre cada par medida a cada segundo e a contagem de segundos abaixo de 3 studs, comparada com a mesma perseguição sem separação. Fonte e detalhe completo no relatório ciclo-007-clone1-tecnico.md.

## Ciclo 8 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Cada ponto do caminho traz uma ação, e o salto marcado pelo caminho não acontece sozinho. Regra aplicável: Estado do caminho confirmado como sucesso antes de ler os pontos, em 100 por cento dos percursos. Ação de cada ponto lida antes do movimento, com salto executado quando a ação é Jump. Diferença observável: Os bots passam a saltar onde a rota manda, em vez de empurrarem a parede até ao limite de espera do movimento. Prova exigida: rota de teste com pelo menos 1 ponto de salto registado, vídeo ou registo do bot a completar a rota sem ficar preso e contagem de pontos de salto executados igual à contagem de pontos marcados. Fonte e detalhe completo no relatório ciclo-008-clone1-tecnico.md.

## Ciclo 9 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: NoPath é um veredito sem diagnóstico e as causas incluem distância, orçamento de nós e parâmetros incompatíveis. Regra aplicável: ler sempre Path.Status depois de ComputeAsync, seguir pontos só em Success, andar até ao ponto alcançável em ClosestNoPath, mudar de comportamento em NoPath com no máximo 3 tentativas seguidas para o mesmo destino e registar destino, distância em studs e parâmetros em cada falha. Diferença observável: bots que deixam destinos impossíveis em vez de ficarem presos a olhar para a parede. Prova exigida: registo de 20 pedidos com estado, distância e decisão, incluindo 1 NoPath provocado de propósito, conforme o relatório ciclo-009-clone1-tecnico.md.

## Ciclo 10 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: auditar EvaluateStateMachine em todo o bot parado antes de mexer no caminho, e só o desligar com física própria declarada. Diferença observável: a causa de um bot imóvel passa a ser distinguível entre caminho, rede e máquina de estados desligada, sem trocar peças às cegas. Prova exigida: registo do valor de EvaluateStateMachine por bot, com 1 teste ligado e 1 desligado no mesmo percurso, contando movimento, estado e eventos. Referência: relatório ciclo-010-clone1-tecnico.md em `[caminho interno removido]`.

## Ciclo 11 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: WalkToPart faz o objetivo seguir uma parte móvel e WalkToPoint sozinho não inicia movimento. Regra aplicável: 1. MoveTo define WalkToPoint e, quando dado, WalkToPart. 2. Com WalkToPart definido, o objetivo atualiza-se com a posição da parte mais o desvio em espaço do objeto. 3. Definir só WalkToPoint não inicia movimento; é preciso chamar MoveTo. 4. O limite de 8 segundos do MoveTo continua a exigir renovação em perseguições longas. Diferença observável: o bot acompanha o alvo móvel sem tremor de recálculo constante e sem atravessar paredes por seguir a parte diretamente. Prova exigida: comparação lado a lado com alvo a mover-se, contagem de chamadas MoveTo por perseguição e vídeo a mostrar que com obstáculo o bot volta ao caminho calculado. Fonte e detalhe completo no relatório ciclo-011-clone1-tecnico.md.

## Ciclo 12 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: StateChanged com Freefall e Landed diz quando o bot está no ar e quando tocou no chão, sem adivinhar pela posição. Regra aplicável: 1. Escuta de StateChanged com estado anterior e estado novo registados. 2. Freefall tratado como janela no ar e Landed como sinal de toque no chão após queda. 3. Jumping e Landed tratados como estados breves, nunca como estados de espera. 4. Recuperação do bot decidida pelo estado e não por comparações de altura inventadas. Diferença observável: o bot deixa de tentar andar no ar como se estivesse no chão e retoma o caminho logo após aterrar. Prova exigida: registo de transições de 1 bot em 1 ronda completa, com contagem de quedas, aterragens e recuperações e 0 decisões tomadas em estado errado. Fonte e detalhe completo no relatório ciclo-012-clone1-tecnico.md.

## Ciclo 13 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Humanoid:Move anda numa direção contínua do mundo por omissão e no servidor só manda com propriedade de rede do bot. Regra aplicável: 1. Direção de movimento declarada em termos do mundo, porque relativeToCamera nasce false e só com true a direção passa a ser relativa à câmara atual. 2. Move chamado no servidor apenas quando o servidor tem a propriedade de rede do conjunto do bot. 3. Nova chamada de Move sempre que a direção muda e chamada com direção de paragem declarada quando o bot deve parar, porque o movimento continua até nova chamada. 4. Nenhum uso de Move em personagens de jogadores sem tratar a sobrescrita pelo guião de controlo predefinido no quadro seguinte. Diferença observável: o bot passa a seguir a direção atual do alvo sem depender de destinos fixos que envelhecem durante a perseguição. Prova exigida: registo de 1 perseguição completa com direções recalculadas, propriedade de rede confirmada e 0 paragens sem causa registada. Fonte e detalhe completo no relatório ciclo-013-clone1-tecnico.md.

## Ciclo 14 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: FloorMaterial diz o material do chão, vale Air sem chão, exige colisão e não testa natação. Regra aplicável: tratar Air como sem chão em 100% das decisões de passo e velocidade, usar GetState para nadar e manter colisão ativa sempre que a leitura for usada. Diferença observável: o bot muda som e comportamento por material, cala o passo no ar e não trata água como chão sólido. Prova exigida: registo de 1 percurso por pelo menos 3 materiais e 1 salto, com valor lido e reação observada. Fonte e detalhe completo no relatório ciclo-014-clone1-tecnico.md.

## Ciclo 15 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Seat prende o bot com soldadura a 2 studs, tem espera de 3 segundos e Sit sem assento faz tropeçar. Regra aplicável: declarar Seat.Disabled em 100% dos assentos, desativar os decorativos e nunca forçar Humanoid.Sit sem SeatPart válido. Diferença observável: nenhum bot fica preso num banco decorativo durante a perseguição e nenhuma pose sentada é forçada sem assento válido. Prova exigida: inventário de Seat e VehicleSeat por mapa com Disabled declarado e 1 percurso de bot por cima de pelo menos 3 assentos decorativos sem paragem nem soldadura registadas. Fonte e detalhe completo no relatório ciclo-015-clone1-tecnico.md.

## Ciclo 16 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável: cada bot declara BreakJointsOnDeath antes do dano letal e a limpeza não depende só do evento Died, porque ele nasce verdadeiro e o evento tem condições para disparar. Diferença observável esperada: O bot morto cai inteiro, desaparece no prazo declarado e volta a entrar limpo, sem peças soltas espalhadas pelo mapa. Prova exigida: Registo de teste com as 3 causas de morte, o valor declarado de BreakJointsOnDeath, a contagem de disparos do evento Died por morte e o tempo medido até à remoção do corpo. Relatório completo em `[caminho interno removido]`.

## Ciclo 17 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: DisplayDistanceType em Subject dá ao bot o controlo do próprio nome e barra de vida, com distâncias de 100 studs por omissão. Regra aplicável: Cada bot declara DisplayDistanceType, com Subject quando a regra de visibilidade é do bot e None quando nome e vida nunca devem aparecer. Diferença observável: O nome e a vida de cada bot aparecem e desaparecem à mesma distância para todos os jogadores, conforme a regra declarada. Prova exigida: Prova exigida: captura ou registo a 3 distâncias medidas em studs, 1 abaixo, 1 no limite e 1 acima, mostrando nome e vida conforme a regra, em telemóvel e em PlayStation. Fonte e detalhe completo no relatório ciclo-017-clone1-tecnico.md.

## Ciclo 18 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: MoveDirection é só de leitura, vetor unitário ou zero, e não é replicado. Regra aplicável: 1) MoveDirection nunca é escrito por script; 2) magnitude lida é 0 parado ou 1 a andar; 3) direção é lida no espaço do mundo; 4) decisão do bot usa Move ou MoveTo para mandar e MoveDirection apenas para observar. Diferença observável: Bot parado mostra magnitude 0 e bot a andar mostra magnitude 1 na direção do mundo esperada. Prova exigida: Registo de 3 estados do bot, parado, a perseguir e a fugir, com magnitude e direção lidas e comando usado em cada estado. Fonte e detalhe completo no relatório ciclo-018-clone1-tecnico.md.

## Novo não interfere com o antigo — 2026-12-14

1. Antes de construir, registar base publicada exata, âmbito fechado, comportamento antigo que fica igual e invariantes antigas acopladas.
2. Entrar em script, módulo ou camada separada e apagável sempre que possível; não roubar foco, cursor, câmara, estado, dados, valores aprovados nem desempenho do antigo.
3. Entregar relatório de não interferência validado, comparação antes depois, regressões procuradas e 2 corridas contra a guardada exata com 0 falhas e 0 interferências.
4. Bug — Desempenho, lag e erros bloqueia qualquer regressão antes de publicar; correção exige candidata nova e 4 portas completas. Protocolo: `[caminho interno removido]`.

## Ciclo 19 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: aplicar dano de bot só por Humanoid:TakeDamage validado no servidor e declarar por escrito qualquer exceção que atravesse ForceField. Diferença observável esperada: jogador protegido não perde vida por dano normal de bot e perde vida normalmente depois de a proteção terminar. Prova exigida: 2 corridas com bot a aplicar dano durante a proteção, com Health inalterada, e depois da proteção, com Health reduzida pelo valor declarado. Referência: relatório ciclo-019-clone1-tecnico.md.

## Ciclo 20 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: partir sempre de GetAppliedDescription, alterar só os campos declarados e aplicar com ApplyDescriptionAsync, usando ApplyDescriptionResetAsync quando outra via também mexe no aspeto do bot. Diferença observável esperada: O bot muda só o que foi declarado, como a cor do papel de apanhador, e mantém todo o resto do aspeto igual antes e depois da aplicação. Prova exigida: Registo por aplicação com campos alterados, método usado entre ApplyDescriptionAsync e ApplyDescriptionResetAsync e comparação visual antes e depois em que só os campos declarados diferem, em 2 corridas. Referência: relatório ciclo-020-clone1-tecnico.md.

## Ciclo 21 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: repor e teleportar bots com 1 chamada a PivotTo sobre o modelo inteiro, com pivô conhecido, velocidades a 0 e destino verificado como espaço livre. Diferença observável: Bots renascem inteiros e no sítio exato declarado, sem partes deslocadas nem deriva acumulada ao fim de muitas rondas. Prova exigida: Registo de 100 reposições seguidas do mesmo bot com a posição do pivô e o desvio máximo entre partes medidos no início e no fim, mostrando desvio final igual ao inicial dentro da tolerância declarada. Referência: relatório ciclo-021-clone1-tecnico.md.

## Ciclo 22 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — Usar NoCollisionConstraint apenas para pares concretos nomeados em Part0 e Part1, com Enabled declarado e motivo escrito, contando os pares antes de publicar e mantendo a colisão com o resto do mundo. Diferença observável esperada: Cada exceção de colisão é 1 par nomeado e reversível, sem mudanças globais que libertem corpos não pretendidos. Prova exigida: Prova exigida: lista dos pares com Part0, Part1, Enabled e motivo, mais teste em que o par se atravessa sem empurrão e ambas as partes colidem com chão e parede. Referência: relatório ciclo-022-clone1-tecnico.md do Indiana Jones — Pesquisa e investigação de todas as áreas.

## Ciclo 23 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: VehicleSeat nasce com MaxSpeed 25, Torque 10 e TurnSpeed 1, e só deteta motores ligados diretamente ou por ligação rígida. Regra aplicável: MaxSpeed, Torque e TurnSpeed declarados juntos em cada veículo de bot, ThrottleFloat e SteerFloat usados em vez das versões inteiras descontinuadas, e motores ligados diretamente ao assento ou por ligação rígida verificados antes da prova. Diferença observável: O bot arranca, atinge a velocidade declarada e vira sem rodopiar, em vez de ficar parado com os motores a rodar em vão. Prova exigida: Prova em pista reta e em curva com registo de velocidade máxima atingida, tempo até à velocidade máxima e 2 corridas sem rodopio nem paragem. Referência: ciclo-023-clone1-tecnico.md.

## Ciclo 24 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: EquipTool equipa bots, mas UnequipTools só funciona em Humanoid com Player e Backpack, por isso bot sem jogador não desequipa por esse método. Regra aplicável: 1. Bot que segura objeto usa EquipTool com Tool com Handle quando RequiresHandle é verdadeiro. 2. UnequipTools proibido como forma de largar em bot sem Player associado. 3. Largar em bot faz-se por mudança de pai declarada para contentor do servidor, com registo. 4. No máximo 1 Tool equipada por bot, porque equipar outra desequipa a anterior. Diferença observável: Bot equipa, usa e larga o objeto em ensaio completo, sem objeto preso na mão no fim da ronda. Prova exigida: Ensaio com 1 bot a equipar, a trocar e a largar, com pai do objeto registado nos 3 momentos e imagem da mão vazia no fim. Referência: relatório ciclo-024-clone1-tecnico.md.

## Ciclo 25 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Health vive entre 0 e MaxHealth, MaxHealth nasce a 100 e HealthChanged não dispara ao subir acima do máximo. Regra aplicável: 1. MaxHealth declarado antes de Health sempre que o máximo mudar, porque Health fica limitado ao intervalo de 0 até MaxHealth. 2. Barra de vida calculada como Health a dividir por MaxHealth, com MaxHealth maior do que 0 verificado antes da divisão. 3. Reação a dano ligada a HealthChanged, sabendo que subidas a partir de valor igual ou superior ao máximo não disparam o evento. A diferença observável esperada é uma barra de vida de bot que acompanha dano, cura e mudança de máximo sem ficar presa em valor antigo. A prova de aplicação exigida é um registo de teste com MaxHealth declarado, dano aplicado, cura aplicada e mudança de máximo, com os valores de Health e da fração da barra registados em cada passo. Referência: relatório ciclo-025-clone1-tecnico.md.

## Ciclo 26 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: SetStateEnabled impede um estado do Humanoid por completo, mas não replica entre servidor e cliente. Regra aplicável: declarar estados proibidos com SetStateEnabled nos lados que importam, confirmar com GetStateEnabled e provar 0 entradas no estado proibido, incluindo tentativa forçada. A diferença observável esperada é o bot a nunca entrar no estado proibido durante 1 ronda inteira, com o registo de estados a mostrar 0 entradas nesse estado. A prova de aplicação exigida é registo de GetStateEnabled nos 2 lados quando aplicável, contagem de entradas no estado proibido igual a 0 e tentativa forçada por ChangeState também recusada. Fonte e detalhe completo no relatório ciclo-026-clone1-tecnico.md.

## Ciclo 27 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: RigType distingue R6 de R15 e a escolha do corpo do bot tem de ser declarada antes de animar e de medir. Regra aplicável: aplicar os critérios verificáveis numerados do relatório deste ciclo antes de entregar trabalho desta área. Diferença observável: bots deixam de aparecer com corpo ou animação incompatíveis com o modelo aprovado. Prova exigida: registo em execução do RigType de cada bot criado, com contagem por tipo e 0 divergências do declarado. Referência: relatório ciclo-027-clone1-tecnico.md.

## Ciclo 28 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: TargetPoint não é o destino do bot: é uma propriedade do modo experimental descontinuado e nasce em 0, 0, 0. Regra aplicável: 1. Nenhum código de bot lê TargetPoint como destino, com 0 leituras na auditoria. 2. O destino atual de cada bot é guardado pelo próprio sistema de bots, com coordenadas registadas. 3. A deteção de bot preso compara posição atual e destino guardado ao longo de uma janela declarada, por exemplo 2 segundos sem progresso de pelo menos 1 stud. Diferença observável esperada: Os relatórios de bots passam a mostrar o destino real guardado pelo sistema e deixam de apontar para 0, 0, 0 como se fosse um destino. Prova exigida: Pesquisa no código com 0 leituras de TargetPoint e registo de 1 corrida com destino guardado, posição e veredito de progresso por bot. Referência: relatório ciclo-028-clone1-tecnico.md.

## Ciclo 29 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: PathStatus tem 6 valores e 2 deles devolvem caminho parcial para o ponto mais próximo. Regra aplicável: O código trata os 6 valores por nome, sem agrupar tudo o que não é Success num só ramo. Diferença observável esperada: Bots deixam de parar por completo quando o destino não tem caminho total e passam a aproximar-se pelo caminho parcial antes de recalcular. Prova exigida: registo de 20 cálculos com o valor de PathStatus de cada um e vídeo de 1 caso ClosestOutOfRange com avanço e recálculo visíveis. Referência: relatório ciclo-029-clone1-tecnico.md.

## Ciclo 30 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Humanoid.DisplayName não vazio substitui o nome sobre a cabeça e nasce vazio. Regra aplicável: Quando DisplayName não está vazio, ele substitui o texto que o Humanoid mostra sobre a cabeça da personagem, trocando o nome da personagem por essa cadeia; o valor por omissão é a cadeia vazia, e nas personagens de jogadores geradas pelo motor ele é preenchido a partir do DisplayName do Player. Diferença observável esperada: A diferença observável esperada é cada bot ser identificável pelo nome sobre a cabeça em vídeo de teste, sem mudar nomes internos nem quebrar procuras por nome de modelo. Prova exigida: captura com pelo menos 3 bots com nomes distintos, 1 bot com DisplayName vazio a mostrar o nome da personagem e registo de que a lógica continua a encontrar os bots pelo identificador interno. Fonte e detalhe completo no relatório ciclo-030-clone1-tecnico.md.

## Ciclo 31 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: PathWaypointAction Jump e Custom mandam na ação do ponto: saltar ou executar a etiqueta, e não apenas andar até à posição. Diferença observável: Bots passam a saltar e a usar ligações onde o caminho o exige, em vez de ficarem encostados ao obstáculo. Prova exigida: Registo de 20 percursos com contagem de pontos Walk, Jump e Custom e chegada ao destino, com 0 bloqueios por ação ignorada. Relatório: ciclo-031-clone1-tecnico.md.


## Ciclo 32 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: NameOcclusion nasce em OccludeAll e NameDisplayDistance e HealthDisplayDistance nascem a 100 studs, por isso declarar as 3 propriedades em cada bot. Diferença observável: a visibilidade do nome e da vida dos bots passa a ser decisão declarada e medida, sem contar com nome através de paredes. Prova exigida: capturas ou registos a 50, 100 e 150 studs, com e sem parede, com os 3 valores em algarismos. Relatório: ciclo-032-clone1-tecnico.md.

## Ciclo 33 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: WalkSpeed nasce a 16 studs por segundo e é um máximo, não a velocidade real do bot. Regra aplicável: Cada bot declara WalkSpeed por função e por estado, em studs por segundo, e nenhum bot fica com 16 por esquecimento quando a regra pede outra velocidade. A velocidade real é medida em distância dividida por tempo em pelo menos 3 troços retos, e não é assumida a partir do WalkSpeed. Diferença observável: Velocidades de apanhador e de corredor dos bots, perseguições e fugas no Foge Se Conseguires, com as velocidades já decididas pelo o diretor. Prova exigida: Bots deixam de parecer mais lentos ou mais rápidos do que os jogadores sem ninguém saber porquê, porque a velocidade real passa a estar medida. Fonte e detalhe completo no relatório ciclo-033-clone1-tecnico.md em [caminho interno removido]

## Ciclo 34 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Regra aplicável: antes de um salto, impulso ou passagem estreita do bot, provar a folga com Spherecast ou Blockcast com largura declarada em studs compatível com o corpo, direção com comprimento igual à distância a provar e o próprio bot fora do filtro, registando a distância do impacto quando existir. Diferença observável esperada: O bot deixa de entrar em passagens onde só o centro cabe e passa a escolher outra rota ou a esperar, em vez de ficar preso a meio da passagem. Prova exigida: Registo com largura do volume varrido, direção, distância pretendida e resultado do varrimento, mais 3 passagens provadas: passagem livre aceite, passagem estreita demais recusada e obstáculo lateral detetado que um raio pelo centro não detetaria. Referência: relatório ciclo-034-clone1-tecnico.md.

## Ciclo 35 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — EmptyCutoff define a percentagem de ocupação para um voxel deixar de contar como vazio, com valor por omissão de 0,16 declarado por mapa e qualquer mudança testada isolada em 3 passagens medidas, estreita, justa e larga. Diferença observável esperada: passagens finas são diagnosticadas como problema de malha com número declarado. Prova exigida: valor por mapa e tabela antes e depois com rotas com sucesso, sem caminho e bots presos nas 3 passagens. Referência: relatório ciclo-035-clone1-tecnico.md.

## Ciclo 36 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: ComputeRawPathAsync está substituído, limita a distância máxima a 512 e não deve nascer em código novo de bots. Regra aplicável: proibir ComputeRawPathAsync e ComputeSmoothPathAsync em código novo, registar ocorrências antigas com ficheiro e linha e provar a mesma rota em pelo menos 3 mapas depois da migração, com contagem de chamadas antigas igual a 0. Diferença observável esperada: rotas longas deixam de morrer no limite escondido de 512 e o código novo nasce só no caminho atual de pathfinding. Prova exigida: pesquisa de texto com contagem de chamadas aos 2 métodos igual a 0 no código novo, lista de ocorrências antigas com ficheiro e linha e comparação da mesma rota em pelo menos 3 mapas antes e depois da migração. Referência: relatório ciclo-036-clone1-tecnico.md.

## Ciclo 37 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — medir a velocidade real do bot com AssemblyLinearVelocity na parte raiz, em studs por segundo, e declarar bot encravado quando, com ordem de andar ativa e alvo a mais de 6 studs, a magnitude horizontal ficar abaixo de 2 studs por segundo em 6 amostras seguidas espaçadas de 0,25 segundos, recalculando então o caminho. Diferença observável esperada: bots encravados são detetados em cerca de 1,5 segundos e recalculam o caminho, em vez de ficarem parados até ao tempo limite do movimento. Prova exigida: registo com amostras de AssemblyLinearVelocity a cada 0,25 segundos, magnitude horizontal, componente vertical, distância ao alvo e decisão de recalcular, em pelo menos 1 caso encravado e 1 caso a andar normalmente. Referência: relatório ciclo-037-clone1-tecnico.md.

## Ciclo 38 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: AnimationPlayed dispara para cada Play de faixas criadas e detidas pelo Animator e entrega a faixa, por isso cada bot pode provar que animação começou. Regra aplicável: 1. Ligar 1 ouvinte AnimationPlayed por Animator de bot e registar nome da animação, instante e estado do bot em cada disparo. 2. Em 10 inícios de corrida do mesmo bot, exigir 10 registos correspondentes e 0 registos de animação de outro bot. 3. Desligar o ouvinte quando o bot for destruído, para não acumular ouvintes entre rondas. A diferença observável esperada é cada bot passar a ter um rasto de animações iniciadas que se pode comparar com o que o o diretor vê ao vivo. Prova exigida: registo de 1 ronda com pelo menos 2 bots, com AnimationPlayed de cada bot separado por nome e instante, e comparação com o movimento observado. Relatório completo: ciclo-038-clone1-tecnico.md.

## Ciclo 39 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: O evento Humanoid.Running entrega a velocidade atual do bot e permite separar parado, a andar e a correr sem sondar a posição a cada imagem. Regra aplicável: Declarar 3 faixas de velocidade em studs por segundo, parado abaixo de 0,5, a andar entre 0,5 e 60% do WalkSpeed declarado e a correr acima de 60% do WalkSpeed declarado, exigindo 2 leituras seguidas ou espera mínima de 0,15 segundos antes de trocar de faixa. A diferença observável esperada é a animação do bot acompanhar a velocidade real entregue pelo evento, sem correr no sítio quando está travado. Prova exigida: registo de 1 bot parado, a andar e a correr, com velocidade entregue, WalkSpeed, faixa e animação observada, mais 1 caso encravado abaixo de 0,5 durante pelo menos 2 segundos. Referência: relatório ciclo-039-clone1-tecnico.md.

## Ciclo 40 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — só ler GetWaypoints após estado de sucesso, começar no ponto 2 e tratar cada ponto pela sua Action e pelo seu Label. Diferença observável esperada: A diferença observável esperada é o bot saltar nos pontos Jump e tratar etiquetas especiais, em vez de empurrar contra o obstáculo até desistir. Prova exigida: A prova exigida é um registo de 5 caminhos calculados com estado, número de pontos, ações e etiquetas, e a chegada do bot ao destino em cada um. Referência: relatório ciclo-040-clone1-tecnico.md.

## Ciclo 41 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — diagnosticar bots presos com GetTouchingParts no máximo 4 vezes por segundo por bot, filtrando as partes do próprio modelo e marcando preso apenas com a mesma parte do cenário em 3 leituras seguidas e deslocamento inferior a 1 stud; diferença observável — cada bot preso passa a ter registo da parte exata que o bloqueia, em vez de apenas parar de se mexer sem causa conhecida; prova exigida — registo de 10 bots colocados contra paredes e portas, com a parte bloqueadora identificada em pelo menos 9 dos 10 casos e 0 contactos do próprio modelo no resultado final. Referência: ciclo-041-clone1-tecnico.md.

## Ciclo 42 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: RaycastParams com FilterType em Exclude e FilterDescendantsInstances com o modelo do bot impede que o raio de visão do bot bata no próprio corpo. Regra aplicável: 1. O filtro exclui sempre o modelo inteiro do bot que lança o raio, incluindo todas as partes descendentes. 2. O comprimento do raio é igual à distância ao alvo, nem mais 1 stud. 3. IgnoreWater fica declarado explicitamente, verdadeiro ou falso, e nunca por omissão silenciosa. 4. O teste cobre 3 casos: alvo visível, parede no meio e alvo atrás do próprio braço do bot. Diferença observável esperada: Os bots deixam de perder o alvo por o raio bater no próprio corpo e passam a reagir só a obstáculos reais do mapa. Prova exigida: Registo dos 3 casos de teste com resultado do raio, parte atingida e decisão do bot em cada caso. Referência: relatório ciclo-042-clone1-tecnico.md do Ciclo 42 do Indiana Jones — Pesquisa e investigação de todas as áreas.

## Ciclo 43 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: ControllerManager exige GroundOffset menor do que SearchDistance do sensor de chão, senão o sensor desativa e as forças param. Regra aplicável: Em qualquer protótipo de bot com ControllerManager, GroundOffset é estritamente menor do que SearchDistance do GroundSensor, com os 2 valores registados em studs e margem maior do que 0, e ActiveController, RootPart, GroundSensor e ClimbSensor ficam ligados antes do primeiro teste, em 4 de 4 referências. Diferença observável: GroundOffset estritamente menor do que SearchDistance em 100% dos protótipos, sem bot parado por sensor desativado. Prova exigida: Registo da montagem com GroundOffset, SearchDistance dos 2 sensores e as 4 referências ligadas, mais vídeo curto do protótipo a andar, a parar e a retomar sobre chão plano e sobre rampa, comparado com o bot atual no mesmo percurso. Referência: relatório ciclo-043-clone1-tecnico.md.

## Ciclo 44 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: AirController mantém momento angular por omissão, nasce com BalanceRigidityEnabled falso e tetos de binário de 10000. Regra aplicável: 1. Cada bot com controlador físico declara MoveSpeedFactor e a velocidade final calculada a partir de BaseMoveSpeed. 2. BalanceRigidityEnabled, MaintainAngularMomentum e MaintainLinearMomentum são declarados por estado aéreo. 3. Tetos de binário começam nos 10000 documentados e qualquer aumento é registado com razão. 4. Bot lançado ao ar é testado em 3 lançamentos com orientação final registada. Diferença observável esperada: A orientação do bot ao aterrar passa a ser prevista por valores declarados de momento e de rigidez, e rotações inesperadas têm causa nomeada em vez de parecerem aleatórias. Prova exigida: Registo dos 3 lançamentos com MoveSpeedFactor, velocidade final, valores de momento e de rigidez, tetos de binário e orientação ao aterrar, comparados com o comportamento anterior. Referência: relatório ciclo-044-clone1-tecnico.md em [caminho interno removido]

## Ciclo 45 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: MoveTo termina a 1 stud do alvo no plano do chão, ao fim de 8 segundos, ao morrer ou ao receber Move, e MoveToFinished diz se chegou. Regra aplicável: 1. Cada ponto de caminho declara distância esperada e tempo máximo menor do que 8 segundos. 2. MoveToFinished com valor falso nunca conta como chegada. 3. Bot que morre ou recebe Move durante o trajeto cancela a espera e regista a causa. 4. Contagem de pontos dados como alcançados sem valor verdadeiro igual a 0. Diferença observável esperada: Bots presos passam a recalcular caminho ao fim do prazo em vez de seguirem a sequência de pontos a partir do sítio errado. Prova exigida: Registo por trajeto com pontos, valor de MoveToFinished por ponto, tempos e recálculos, com 0 chegadas falsas. Referência: relatório ciclo-045-clone1-tecnico.md.

## Ciclo 46 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: CollisionGroup vive em cada BasePart com nome até 100 caracteres, e renomear o grupo não renomeia as partes. Regra aplicável: 1. Definir CollisionGroup em cada BasePart do bot, com nome até 100 caracteres. 2. Registar cada grupo 1 única vez e declarar a matriz de pares antes de os bots nascerem. 3. Nunca renomear grupo em produção sem varrer todas as partes, porque as partes conservam o nome antigo. Diferença observável: A diferença observável esperada é bots que deixam de se bloquear uns aos outros em corredores sem atravessar paredes nem cair pelo chão. Prova exigida: Prova exigida: lista de grupos registados com a matriz de pares, contagem de BaseParts de 1 bot por grupo com 0 partes fora do grupo declarado e teste ao vivo de 2 bots a cruzarem-se num corredor estreito. Fonte e detalhe completo no relatório ciclo-046-clone1-tecnico.md.

## Ciclo 47 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: AccessoryDescription nasce com AssetId a 0, AccessoryType em Unknown e Order a 0, e a ordem só manda nas peças em camadas. Regra aplicável: Cada acessório de bot declara AssetId diferente de 0 ou uma instância ligada, nunca os 2 vazios ao mesmo tempo. Diferença observável esperada: Cada bot nasce com o número certo de acessórios visíveis e com as camadas na ordem declarada, em vez de peças em falta sem erro. Prova exigida: Tabela por tipo de bot com acessórios declarados, AssetId, AccessoryType, Order e contagem aplicada no nascimento, acompanhada de imagem comparável do bot montado. Referência: relatório ciclo-047-clone1-tecnico.md.

## Ciclo 48 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: FreeFalling com active falso nunca é tratado como aterragem, porque o estado pode mudar a meio da queda, e a aterragem confirma-se por StateChanged com o estado Landed. Diferença observável esperada: bots deixam de retomar ações de chão ainda no ar. Prova exigida: registo de pelo menos 10 quedas com sequência de estados, incluindo 1 interrompida, e 0 aterragens falsas. Referência: relatório ciclo-048-clone1-tecnico.md.

## Ciclo 49 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — declarar AccelerationTime, DecelerationTime, Friction, FrictionWeight e GroundOffset do GroundController e medir arranque e paragem, sabendo que os tempos são estimados e afetados pela fricção e que GroundOffset fica abaixo do SearchDistance do sensor de chão. Diferença observável esperada: arranque, paragem e altura ao chão com valores declarados e medidos. Prova exigida: tabela com os 5 valores, tempos medidos em pelo menos 10 corridas em pista plana e confirmação de GroundOffset abaixo do SearchDistance. Referência: relatório ciclo-049-clone1-tecnico.md.

## Ciclo 50 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: O evento Jumping do Humanoid dispara ao entrar e ao sair do estado de salto e entrega o valor active, por isso contar saltos exige filtrar active verdadeiro. Regra aplicável: Cada bot que conta ou reage a saltos declara se reage à entrada, à saída ou às 2, e a contagem só incrementa com active verdadeiro. Diferença observável: Cada salto gera 1 reação e 1 incremento, em vez de 2 reações e contagem a dobrar. Prova exigida: registo de 10 saltos forçados com os valores de active por disparo, contador final igual a 10 e contagem de reações igual a 10. Fonte e detalhe completo no relatório ciclo-050-clone1-tecnico.md.

## Ciclo 51 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Pants só aparece como irmão do Humanoid, cobre torso e pernas, fica tapado pela Shirt no torso e PantsTemplate não é o endereço da página do item. Regra aplicável: A referência diz que Pants mostra textura em rig com Humanoid, cobre torso e pernas, é tapado pela Shirt no torso, precisa de ser irmão do Humanoid e de ter PantsTemplate definido, e que esse identificador é diferente do endereço da página. Diferença observável: Os bots entram vestidos de forma completa e legível, com pernas cobertas, torso coerente com a Shirt e sem peças invisíveis por hierarquia errada. Prova exigida: Lista por bot com hierarquia do modelo, PantsTemplate usado, Color3 aplicado e 2 imagens, frente e costas, comparadas com o aspeto pretendido e aprovadas antes de publicar. Referência: relatório ciclo-051-clone1-tecnico.md.

## Ciclo 52 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Attachment:GetConstraints devolve, sem parâmetros, a lista de restrições ligadas a esse ponto de ligação do bot. Regra aplicável: GetConstraints recebe 0 parâmetros e devolve uma lista de instâncias Constraint ligadas ao Attachment. Cada Attachment de força ou de orientação de um bot declara quantas restrições espera encontrar, e a auditoria compara o número real com o esperado. Restrição encontrada sem Attachment0 ou sem Attachment1 é marcada como falha silenciosa antes do teste ao vivo. A chamada é feita no fio principal, porque a segurança entre fios está marcada como Unsafe. Diferença observável esperada: bots deixam de ficar presos ou a tremer por restrições duplicadas que ninguém tinha contado. Prova de aplicação exigida: registo por bot com número de Attachments auditados, número de restrições por Attachment e 0 restrições órfãs ou duplicadas não declaradas. Referência: relatório ciclo-052-clone1-tecnico.md.

## Ciclo 53 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: IsBidirectional do PathfindingLink nasce verdadeiro, por isso uma ligação pensada só de ida deixa o bot voltar pelo mesmo atalho se ninguém desligar a volta. Regra aplicável: IsBidirectional nasce verdadeiro e permite atravessar a ligação nos 2 sentidos. Ligação de sentido único declara IsBidirectional falso e a direção permitida é do Attachment0 para o Attachment1. Cada ligação de navegação de bot declara Label, sentido permitido e ação personalizada esperada no ponto de caminho. Teste de ida e teste de volta são feitos em separado, com 2 percursos registados por ligação. Diferença observável esperada: bots deixam de regressar por atalhos de sentido único e cada ligação tem sentido declarado e testado nos 2 lados. Prova exigida: lista de ligações com Label, IsBidirectional registado e 2 percursos de teste por ligação, 1 de ida e 1 de volta, com o resultado esperado de cada um. Referência: relatório ciclo-053-clone1-tecnico.md.

## Ciclo 54 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável: cada tipo de bot declara os 7 identificadores de animação por estado da HumanoidDescription, parado, andar, correr, saltar, cair, escalar e nadar, ou declara por escrito que aceita o valor por omissão, sem nenhum identificador a 0 sem decisão escrita; diferença observável esperada: o bot mantém a mesma identidade visual em todos os estados, sem mudanças bruscas de estilo; prova exigida: tabela dos 7 estados com identificador e origem e registo ou vídeo dos 7 estados do mesmo bot. Referência: relatório ciclo-054-clone1-tecnico.md.

## Ciclo 55 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: GetAccessories da HumanoidDescription devolve a tabela de acessórios atuais e o parâmetro includeRigidAccessories decide se os acessórios rígidos entram na lista. Regra aplicável: 1) a auditoria de aparência de cada bot chama GetAccessories com includeRigidAccessories igual a verdadeiro, para não esconder acessórios rígidos; 2) cada entrada registada guarda AssetId, AccessoryType e Order; 3) o número de acessórios por bot fica registado e qualquer bot acima do orçamento declarado é rejeitado; 4) SetAccessories é o caminho de escrita, em vez de editar o texto JSON dos acessórios à mão. Diferença observável esperada: cada bot entra com acessórios contados e declarados, sem peças escondidas a tapar a leitura do corpo nem a pesar sem registo. Prova exigida: lista de GetAccessories com includeRigidAccessories igual a verdadeiro para cada tipo de bot, com AssetId, AccessoryType, Order e total por bot. Referência: relatório ciclo-055-clone1-tecnico.md.

## Ciclo 56 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Cada bot ordena candidatos pela distância medida com DistanceFromCharacter, no máximo 4 vezes por segundo, e regista os valores da decisão. Diferença observável esperada: A diferença observável esperada é bots a trocar de alvo de forma coerente com a distância registada, sem perseguir jogadores distantes havendo 1 perto. Prova exigida: A prova exigida é registo de 20 decisões com distâncias por candidato, alvo escolhido e instante, em 2 corridas. Referência: relatório ciclo-056-clone1-tecnico.md.

## Ciclo 57 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: GetHumanoidDescriptionFromUserIdAsync devolve o visual de um utilizador como HumanoidDescription, só no servidor, espera e levanta erro se o utilizador não existir. Regra aplicável: A chamada é feita apenas no servidor, nunca no cliente, com 0 chamadas no cliente na revisão. Cada chamada está dentro de pcall e o erro de utilizador inexistente tem alternativa declarada, como o visual padrão do bot. Diferença observável: Bots nascem sempre, mesmo com identificador inválido, e o visual copiado aparece apenas quando a obtenção tem sucesso. Prova exigida: Prova exigida: teste no servidor com 1 identificador válido e 1 inválido, registo do erro tratado e contagem de chamadas por nascimento igual a 0 depois da primeira obtenção guardada. Fonte e detalhe completo no relatório ciclo-057-clone1-tecnico.md.

## Ciclo 58 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: AgentCanJump nasce verdadeiro e AgentCanClimb nasce falso nos parâmetros de CreatePath, com WaypointSpacing de 4 e Costs vazio, por isso o bot salta por omissão mas não trepa treliças. Regra aplicável: 1. Cada tipo de bot declara os 6 parâmetros de CreatePath com valores escritos, sem deixar nenhum por presumir. 2. Bot que não deve saltar usa AgentCanJump falso explícito e bot trepador usa AgentCanClimb verdadeiro explícito, com 1 subida completa testada. 3. WaypointSpacing fica declarado em studs, com 4 como valor de partida. Diferença observável esperada: bot sem salto declarado deixa de receber rotas com salto e bot trepador passa a usar treliças. Prova exigida: tabela dos 6 parâmetros por tipo de bot e testes de desnível e de treliça com a rota registada. Referência: relatório ciclo-058-clone1-tecnico.md.

## Ciclo 59 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: HealthDisplayType do Humanoid decide quando a barra de vida do bot aparece, com AlwaysOff a escondê-la sempre. Regra aplicável: 1. Cada tipo de bot declara 1 dos 3 modos: sempre visível, visível ao sofrer dano ou sempre escondida. 2. Bot de lobby usa AlwaysOff. 3. Bot de ronda usa o modo declarado e não o valor herdado do modelo. 4. A auditoria conta bots sem modo declarado e o resultado tem de ser 0. Diferença observável esperada: O lobby fica sem barras de vida sobre bots e a ronda mostra vida exatamente no modo declarado. Prova exigida: Capturas de 3 estados por tipo de bot, sem dano, com dano e depois de curado, com o modo declarado ao lado de cada captura. Referência: relatório ciclo-059-clone1-tecnico.md.

## Ciclo 60 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Cada CharacterMesh de bot declara BodyPart, MeshId, BaseTextureId e OverlayTextureId, e limpar a aparência obriga a repor esses objetos de forma declarada. Diferença observável: A diferença observável esperada é o bot manter a forma do corpo após limpeza e reposição da aparência, sem voltar ao corpo simples sem aviso. Prova exigida: A prova exigida é a tabela de CharacterMesh por bot com os 4 campos e 1 teste de limpar e repor a aparência com a forma final fotografada ou registada. Referência: relatório ciclo-060-clone1-tecnico.md.

## Ciclo 61 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: ShirtGraphic é o objeto da t-shirt clássica, com a propriedade Graphic, e cobre só o gráfico da frente do torso, ao contrário da Shirt que cobre torso e braços. Regra aplicável: 1. Bot com gráfico frontal usa 1 ShirtGraphic com Graphic declarado. 2. Bot com mangas desenhadas usa Shirt e não ShirtGraphic. 3. Imagem quadrada de t-shirt clássica é preparada em 512 por 512 píxeis. 4. Cada bot declara qual dos 3 objetos de roupa usa, sem duplicar Shirt e ShirtGraphic sem razão. Diferença observável: cada bot mostra exatamente a cobertura de roupa declarada, frente só ou torso e braços. Prova exigida: fotografia de 2 bots lado a lado, 1 com ShirtGraphic e 1 com Shirt, com a propriedade declarada de cada um. Fonte e detalhe completo no relatório ciclo-061-clone1-tecnico.md.

## Ciclo 62 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Shapecast com Margin e SizeGradient projeta a forma do bot à frente sem mover a parte. Regra aplicável: Margin insufla e arredonda a forma projetada, por isso uma margem fina apanha passagens onde um raio simples escorrega pelas juntas. Diferença observável esperada: Menos bots encravados em esquinas e juntas, porque a forma projetada apanha o obstáculo antes do movimento. Prova exigida: Comparação lado a lado em 3 corredores com raio simples e com Shapecast com margem declarada, contagem de encravamentos em 10 tentativas por corredor e imagem da visualização de física. Referência: relatório ciclo-062-clone1-tecnico.md.

## Ciclo 63 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: CheckOcclusionAsync recebe o índice de partida e devolve 1 índice, é inseguro entre linhas de execução e a documentação da classe Path está incompleta, por isso a semântica tem de ser provada antes de mandar no bot. Regra aplicável: CheckOcclusionAsync recebe 1 índice inteiro de partida e devolve 1 índice inteiro, e nenhum código assume o significado do retorno sem o medir em 3 cenários. A chamada é declarada insegura entre linhas de execução, por isso corre na linha principal do bot e nunca em paralelo com outro cálculo do mesmo caminho. Diferença observável: O bot passa a saber, com índice medido, onde o caminho ficou tapado, em vez de empurrar a parede até ao fim do tempo. Prova exigida: Tabela dos 3 cenários com índice de partida, índice devolvido, evento Blocked recebido e decisão do bot, repetida 5 vezes por cenário com o mesmo resultado. Referência: relatório ciclo-063-clone1-tecnico.md.

## Ciclo 64 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: BodyPartDescription descreve 1 das 6 partes do corpo com BodyPart, AssetId, Color e Instance, e a descrição completa leva 6 filhos, 1 por parte. Regra aplicável: Uma descrição completa de corpo tem exatamente 6 BodyPartDescription filhos, para cabeça, torso, braço direito, braço esquerdo, perna direita e perna esquerda, sem partes repetidas nem em falta. Cada filho declara BodyPart com a parte correspondente e Instance a apontar para a pasta com as MeshPart dessa parte, e os 2 campos são conferidos juntos. Diferença observável esperada: Bots com parte em falta ou trocada são rejeitados antes da ronda, em vez de aparecerem deformados ao jogador. Prova exigida: Registo por modelo de bot com contagem de 6 partes, BodyPart e Instance de cada 1 e captura do bot completo ao lado de 1 jogador. Referência: relatório ciclo-064-clone1-tecnico.md.

## Ciclo 65 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Medir cada bot com GetBoundingBox nos 3 eixos, exigir largura livre de pelo menos a largura da caixa mais 0,5 studs e registar a medição com e sem acessórios. Diferença observável esperada: Bots deixam de encravar em passagens onde a raiz cabia mas o corpo inteiro não cabia. Prova exigida: Tabela por modelo de bot com tamanho da caixa nos 3 eixos, largura livre das passagens críticas e 10 tentativas sem encravamento. Referência: relatório ciclo-065-clone1-tecnico.md.

## Ciclo 66 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Declarar as 6 cores de cada bot em Color3, confirmar a BrickColor resultante quando a cor exata importar e provar o bot vestido em captura comparada com a tabela. Diferença observável esperada: Cada bot aparece com as 6 cores declaradas e reconhecíveis, em vez de cores por omissão que mudam com a origem do modelo. Prova exigida: Tabela das 6 cores em Color3 por tipo de bot, captura do bot com as cores aplicadas e comparação lado a lado com a tabela. Referência: relatório ciclo-066-clone1-tecnico.md.

## Ciclo 67 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: ApplyImpulse muda a velocidade por impulso a dividir pela massa do conjunto, e em parte do servidor só o servidor o aplica. Regra aplicável: Cada empurrão declara a velocidade pretendida em studs por segundo e multiplica-a pela AssemblyMass, em vez de usar um impulso fixo para todos os bots. Diferença observável esperada: Bots leves e pesados são deslocados com a mesma velocidade declarada, e nenhum empurrão falha em silêncio por ter sido chamado do lado errado. Prova exigida: Registo de pelo menos 2 bots com massas diferentes, impulso aplicado, velocidade antes e velocidade depois, medidos no servidor em 2 corridas. Relatório completo: ciclo-067-clone1-tecnico.md.

## Ciclo 68 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — Campo de fluxo partilhado: 1 cálculo de custo a partir do alvo serve muitos bots, em vez de 1 pesquisa de caminho por bot. Diferença observável esperada: A diferença observável esperada é o número de cálculos de caminho por segundo cair quando o número de bots sobe, sem os bots ficarem presos nas mesmas esquinas. Prova exigida: Prova exigida: comparação lado a lado com 5, 10 e 20 bots, registando cálculos por segundo, tempo de perseguição, bots presos e chegada ao alvo em cada contagem. Referência: relatório ciclo-068-clone1-tecnico.md, descoberta 2.3.

## Ciclo 69 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Regra aplicável: Declarar os 8 campos de acessório da HumanoidDescription de cada bot, com 0 identificadores duplicados dentro da mesma lista e entre campos, porque BackAccessory é uma lista separada por vírgulas e reutilizar o mesmo recurso noutra propriedade ao aplicar uma descrição nova lança erro. Diferença observável esperada: A troca de visual do bot aplica sem erro e mostra exatamente os acessórios declarados em cada campo. Prova exigida: Ficha com os 8 campos, contagem de duplicados igual a 0, registo de 2 aplicações seguidas sem erro e 3 vistas do acessório das costas. Referência: relatório ciclo-069-clone1-tecnico.md.

## Ciclo 70 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Regra aplicável: Classificar humanos e bots com GetPlayerFromCharacter, com destino declarado para o resultado nil, em vez de decidir só pela presença de Humanoid. Diferença observável esperada: cada toque ser classificado como humano ou bot de forma repetível, sem capturas atribuídas à personagem errada. Prova exigida: registo dos 3 casos testados, com o resultado jogador ou nil em cada um e a decisão da lógica observada em cada caso. Referência: relatório ciclo-070-clone1-tecnico.md.

## Ciclo 71 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: BodyPartR15 tem 17 itens, não 15: os 15 membros mais RootPart com valor 15 e Unknown com valor 17, e o valor 16 não existe. Regra aplicável: 1. Tabelas de partes indexadas por BodyPartR15 declaram 17 itens possíveis. 2. Nenhum código assume o valor 16 nem intervalos contínuos. 3. Unknown conta como falha de identificação, nunca como membro válido. 4. A auditoria espera 16 partes físicas, as 15 do corpo mais a raiz. Diferença observável esperada: nenhuma parte do bot fica por identificar nem confundida com a raiz, e qualquer Unknown aparece contado como erro. Prova exigida: registo por bot com as 16 partes identificadas pelo nome, 0 Unknown numa ronda e 1 teste provocado com parte desconhecida. Referência: relatório ciclo-071-clone1-tecnico.md, descoberta de Bote — Bots.

## Ciclo 72 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: No planeamento orientado por objetivos de Jeff Orkin, cada ação declara pré-condições, efeitos e custo positivo, e o planeador procura com A* a cadeia de menor custo até ao objetivo, replaneando quando 1 ação falha. Regra aplicável: 1. Cada ação do bot declara pré-condições, efeitos e custo positivo. 2. O objetivo é 1 conjunto de factos declarados e nunca 1 sequência fixa escrita à mão. 3. O plano fica limitado a, no máximo, 5 ações. 4. Quando 1 ação falha ou 1 pré-condição deixa de ser verdadeira, o bot replaneia a partir do estado atual. Diferença observável esperada: quando 1 ação falha, o bot muda para outra cadeia de ações com o mesmo objetivo, em vez de ficar parado ou repetir o mesmo erro. Prova exigida: registo de 3 situações, com estado inicial, objetivo, ações com pré-condições, efeitos e custos, plano escolhido com custo total, falha provocada em 1 ação e plano novo depois da falha. Fonte e detalhe completo no relatório ciclo-072-clone1-tecnico.md.

## Ciclo 73 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — AssemblyCenterOfMass dá o centro de massa do conjunto inteiro do bot em espaço do mundo e é só de leitura. Cada bot regista o AssemblyCenterOfMass e a posição da raiz, e a distância entre os 2 fica declarada em studs. Diferença observável esperada: A diferença observável esperada é separar bot mal equilibrado de bot mal guiado com 1 número medido, em vez de ajustar às cegas. Prova exigida: Prova exigida: registo de pelo menos 3 casos com centro de massa, posição da raiz, distância em studs, massa total e decisão tomada em cada caso. Referência: relatório ciclo-073-clone1-tecnico.md.

## Ciclo 74 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: EnableFluidForces é uma propriedade booleana de cada BasePart e decide, parte a parte, se as forças de fluido atuam sobre ela. Regra aplicável: 1. Inventariar o valor de EnableFluidForces nas partes dos bots que entram em água. 2. Declarar o valor pretendido por tipo de parte, em vez de aceitar o herdado do modelo. 3. Testar 1 bot em água com o valor ligado e desligado e registar a diferença de comportamento. 4. Não alterar partes fora do âmbito declarado da tarefa. Diferença observável esperada: O comportamento do bot na água torna-se previsível e igual entre cópias do mesmo modelo. Prova exigida: Inventário dos valores por parte e registo do teste comparativo ligado e desligado no mesmo mapa. Referência: relatório ciclo-074-clone1-tecnico.md.

## Ciclo 75 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — declarar SensorMode, LadderSearchHeight e LadderSearchOffset por sensor, sabendo que o modo nasce em Floor, os limites nascem a 6 e a 5 studs e a deteção de escada segue o vetor da frente. Diferença observável esperada: As falhas de subida passam a ter causa separada em modo, limites verticais ou direção, em vez de serem tratadas como caminho impossível. Prova exigida: Ficha por sensor com os 3 valores e registo de deteção em 2 orientações, de frente e de costas para a escada. Referência: relatório ciclo-075-clone1-tecnico.md.

## Ciclo 76 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Seleção epsilon-greedy entre rotas de fuga: com probabilidade epsilon o bot explora uma rota ao acaso e com probabilidade 1 menos epsilon aproveita a rota com melhor recompensa média estimada, atualizada por média incremental. Regra aplicável: 1. Epsilon declarado entre 0 e 1, por exemplo 0,1, explorando em cerca de 10 de cada 100 decisões. 2. Cada rota guarda contagem de usos e recompensa média estimada, atualizada pela média incremental. 3. Recompensa declarada antes do teste, por exemplo 1 se o bot sobreviveu 10 segundos sem ser apanhado e 0 se foi apanhado antes. 4. Em pelo menos 200 decisões, a fração de explorações fica a menos de 5 pontos percentuais do epsilon declarado. Diferença observável esperada: Os bots deixam de repetir sempre a mesma rota, a rota mais usada continua a ser a de melhor resultado médio e cerca de 10 por cento das decisões experimentam alternativas de forma registada. Prova exigida: registo de pelo menos 200 decisões com rota escolhida, marca de exploração ou de aproveitamento, recompensa observada e estimativas antes e depois. Referência: relatório ciclo-076-clone1-tecnico.md.

## Ciclo 77 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — perceção por GetPartBoundsInRadius com centro, raio e limite máximo de partes declarados, confirmação por distância real antes de reagir e no máximo 5 consultas por segundo por bot, porque caixa envolvente não é a forma exata. Diferença observável: o bot reage a quem está mesmo dentro do raio e ignora falsos positivos da caixa envolvente. Prova exigida: cena com partes dentro, fora e com caixa a tocar a esfera estando fora, em 2 corridas com 0 reações a falsos positivos. Referência: relatório ciclo-077-clone1-tecnico.md.

## Ciclo 78 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — GetMass devolve a massa de 1 parte e AssemblyMass devolve a massa do conjunto inteiro, e impulso calculado com a massa errada empurra o bot com força desproporcionada ao corpo real. Critérios: 1. Cada impulso aplicado a um bot declara se usa a massa da parte ou a massa do conjunto, com o valor registado em algarismos. 2. Para empurrar o corpo inteiro do bot, a massa usada é a do conjunto, e não a de 1 parte isolada. 3. A razão entre a massa do conjunto e a massa da parte de referência fica registada, e razão acima de 100 fica assinalada para revisão de estabilidade. 4. Partes decorativas do bot com Massless ligado são contadas à parte, porque não devem aumentar a massa do conjunto. Diferença observável: o mesmo empurrão desloca bots com acessórios diferentes de forma comparável, sem bot quase imóvel nem bot lançado por massa subestimada. Prova exigida: registo com massa da parte, massa do conjunto e razão entre as 2 para pelo menos 3 bots com acessórios diferentes, mais medição da distância percorrida após o mesmo impulso, em 2 corridas. Referência: relatório ciclo-078-clone1-tecnico.md.

## Ciclo 79 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável derivada do tema novo «CalculationSecondsTimeout do caminho limita o tempo de cálculo da rota e impede que 1 cálculo difícil trave a decisão do bot sem prazo declarado», com os critérios verificáveis declarados no relatório; diferença observável esperada: o bot decide dentro do prazo declarado, seguindo a rota ou a alternativa, em vez de ficar parado à espera de 1 cálculo sem fim registado; prova exigida: teste com destino alcançável, destino inalcançável e destino atrás de porta fechada, com prazo, tempo real de decisão e alternativa registados nos 3 casos, em 2 corridas; referência completa em ciclo-079-clone1-tecnico.md.

## Ciclo 80 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Humanoid.Died dispara 1 vez quando a vida chega a 0 e o humanoide passa ao estado Dead, e é esse sinal que fecha a ronda do bot sem sondagem repetida da vida. Regra aplicável: 1. Cada bot liga o fecho da participação ao Died, 1 ligação por vida. 2. Em 10 mortes provocadas, o Died dispara 10 vezes, 1 por morte. 3. Nenhuma sondagem repetida da vida substitui o Died. 4. Renascimento cria ligação nova com 0 ligações órfãs. Diferença observável: o bot morto sai da ronda 1 só vez e no momento da morte, sem contagens duplicadas. Prova exigida: registo de 10 mortes com contagem de disparos por vida e prova de 0 ligações órfãs após renascimento, com auditoria do Bug — Desempenho, lag e erros. Referência: relatório ciclo-080-clone1-tecnico.md do Indiana Jones — Pesquisa e investigação de todas as áreas.

## Ciclo 81 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: UseAvatarSettings da HumanoidDescription nasce falso, por isso aplicar a descrição do bot não aplica as definições de avatar da experiência sem declaração expressa. Regra aplicável: 1. Cada descrição de bot declara UseAvatarSettings em 1 de 2 valores escritos. 2. Com falso, 0 diferenças atribuíveis às definições da experiência. 3. Com verdadeiro, registar quais definições foram aplicadas. 4. Teste com 2 bots da mesma descrição, 1 falso e 1 verdadeiro. Diferença observável esperada: o bot nasce com o aspeto declarado, ou com as definições aplicadas por decisão escrita. Prova exigida: registo dos 2 bots com diferenças de aspeto e tamanho medidas. Referência: relatório ciclo-081-clone1-tecnico.md.

## Ciclo 82 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: CreateHumanoidModelFromDescription do serviço Players cria o modelo humanoide completo a partir de 1 HumanoidDescription e de 1 tipo de esqueleto, R6 ou R15, sem montar o corpo parte a parte. Regra aplicável: 1. Cada bot criado por descrição declara o tipo de esqueleto usado, R6 ou R15, em 1 de 2 valores escritos. 2. O modelo resultante é verificado com Humanoid presente e HumanoidRootPart presente, 2 verificações por bot, antes de entrar na ronda. 3. Em teste com 2 bots da mesma descrição, 1 em R6 e 1 em R15, as diferenças de partes e de tamanho ficam registadas lado a lado. 4. Nenhum bot entra em ronda com modelo criado por descrição sem a descrição de origem registada. Diferença observável esperada: bots nascem com corpo completo e repetível a partir da descrição declarada, e diferenças entre R6 e R15 passam a ser medidas em vez de descobertas ao vivo. Prova exigida: registo de 2 bots da mesma descrição, 1 em R6 e 1 em R15, com Humanoid e HumanoidRootPart verificados e diferenças de partes e de tamanho medidas lado a lado. Referência: relatório ciclo-082-clone1-tecnico.md, descoberta do Bote — Bots.

## Ciclo 83 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: O evento Unblocked do Path entrega o índice do ponto desbloqueado e permite retomar a rota sem recalcular quando o bloqueio à frente desaparece. Regra aplicável: 1. Cada bot guarda o índice do próximo ponto e o índice bloqueado, para comparar com o índice desbloqueado. 2. Desbloqueio de ponto já passado não muda a rota. 3. Desbloqueio do ponto que travava a rota retoma a mesma rota sem novo cálculo, no máximo 1 retoma por bloqueio. 4. Se o desbloqueio não chegar dentro do prazo declarado, o bot recalcula em vez de esperar sem limite. Diferença observável esperada: bot travado por bloqueio passageiro retoma a mesma rota ao desbloquear, sem salto de caminho nem espera sem limite. Prova de aplicação exigida: registo de 10 bloqueios com índice bloqueado, índice desbloqueado, prazo esperado e contagem de recálculos evitados e de esperas sem limite igual a 0. Referência: relatório ciclo-083-clone1-tecnico.md.

## Ciclo 84 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: HatAccessory e HairAccessory da HumanoidDescription são listas de identificadores separadas por vírgulas, sem duplicados, aplicadas como acessórios do rig. Regra aplicável: 1. Cada lista de acessórios do bot declara os identificadores separados por vírgulas e sem duplicados, com contagem registada. 2. Chapéu e cabelo ficam em listas separadas, nunca misturados na mesma propriedade. 3. Em 5 bots de teste, o número de acessórios visíveis bate com o número de identificadores declarados, descontados os que falharem carregamento com causa registada. 4. Nenhum acessório entra sem aprovação prévia do o diretor quando for modelo novo para o jogo. Diferença observável esperada: Bots aparecem com chapéus e cabelos diferentes conforme a lista declarada, sem acessórios duplicados visíveis. Prova exigida: Registo de 5 bots com listas, contagens de identificadores, contagens de acessórios visíveis e falhas de carregamento explicadas, com imagem comparável e auditoria do Bug — Desempenho, lag e erros. Referência: relatório ciclo-084-clone1-tecnico.md.

## Ciclo 85 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: vestir cada bot por 5 listas separadas por zona na HumanoidDescription, sem duplicados e com zona vazia em texto vazio. Diferença observável: A diferença observável esperada é que mudar 1 zona do bot altera só essa zona, com as outras 4 listas iguais antes e depois. Prova exigida: Prova exigida: 1 registo com as 5 listas antes e depois de uma troca, a contagem total de acessórios e a fotografia do bot resultante para comparação. Relatório completo em ciclo-085-clone1-tecnico.md.

## Ciclo 86 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: PrimaryPart do Model do bot é uma referência do tipo BasePart e GetPrimaryPartCFrame lê a posição e orientação dessa parte principal. Regra aplicável: 1. Cada modelo de bot tem PrimaryPart declarada e diferente de nil antes de entrar em jogo. 2. A parte declarada é a parte raiz do bot e o seu nome fica registado. 3. A posição usada pela lógica do bot é lida dessa parte, com distância ao destino registada em studs. 4. Um bot sem PrimaryPart é rejeitado na auditoria, com 0 bots aceites nesse estado. Diferença observável: A diferença observável esperada é cada bot apresentar parte principal declarada e posição lida sempre da mesma parte, com 0 bots rejeitados por falta dessa declaração depois da correção. Prova exigida: Prova exigida: 1 registo por tipo de bot com o nome da parte principal, a posição lida em 3 instantes e a distância ao destino em studs em cada instante. Fonte e detalhe completo no relatório ciclo-086-clone1-tecnico.md.

## Ciclo 87 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Humanoid:GetBodyPartR15 devolve a parte exata do esqueleto R15 pedida, ou nil; regra aplicável: antes da ronda, cada bot R15 é validado nas partes essenciais declaradas e resposta nil em qualquer parte essencial recusa a entrada com a parte nomeada no registo. Diferença observável: bots com parte em falta deixam de entrar defeituosos no mapa. Prova exigida: validação registada de pelo menos 10 bots, incluindo 1 bot de teste com 1 parte removida de propósito a ser recusado. Referência: relatório ciclo-087-clone1-tecnico.md.

## Ciclo 88 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Humanoid:ReplaceBodyPartR15 substitui 1 parte nomeada do esqueleto R15 do bot por 1 BasePart declarada. Regra aplicável: 1. A parte substituída é nomeada pelo tipo R15 exato, nunca por nome solto. 2. A BasePart nova é declarada antes da troca. 3. O resultado da chamada é registado. 4. Depois da troca, o bot mantém 15 partes do esqueleto e entra na ronda sem parte em falta. Diferença observável esperada: Bot com membro variante mantém movimento, colisão e animação do esqueleto R15 sem membro solto. Prova exigida: Contagem de partes antes e depois, resultado da chamada e vídeo curto do bot a correr e a saltar. Referência: relatório ciclo-088-clone1-tecnico.md.

## Ciclo 89 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: RespectCanCollide dos RaycastParams nasce falso, por isso o raio de visão do bot atravessa partes sem colisão até a opção ser ligada de propósito. Regra aplicável: 1. Cada raio de visão declara a opção como verdadeiro ou falso. 2. Os 2 modos são testados contra a mesma parte sem colisão. 3. Paredes verdadeiras bloqueiam nos 2 modos em 10 tentativas. Diferença observável esperada: o bot deixa de perseguir através de partes que deviam esconder o jogador, ou fá-lo por decisão declarada. Prova exigida: registo dos 2 modos com contagens de visto e não visto em vídeo. Referência: relatório ciclo-089-clone1-tecnico.md.

## Ciclo 90 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Tool.Equipped e Tool.Unequipped anunciam quando a ferramenta entra e sai da mão, e o bot declara a arma pela ligação e não por leitura repetida. Regra aplicável: Equipar a ferramenta 10 vezes produz 10 avisos de Equipped contados, sem aviso duplicado por imagem. Diferença observável esperada: O bot levanta e baixa a arma em sincronia com os avisos contados, sem atraso de sondagem nem arma fantasma depois de desequipar. Prova exigida: Registo com 10 equipagens, 10 desequipagens, contagens dos 2 avisos e 1 morte com ferramenta na mão registada como caso de controlo, em vídeo. Referência: relatório ciclo-090-clone1-tecnico.md.

## Ciclo 91 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: regra aplicável — nenhum bot segue pontos de passagem sem ler Path.Status depois de Path:ComputeAsync; sucesso segue o caminho e caminho parcial ou falha dispara plano alternativo declarado, nunca marcha cega. Diferença observável: bots deixam de marchar contra paredes sem caminho e executam o plano alternativo com registo do estado. Prova exigida: 40 cálculos de teste com estado, número de pontos e tempo, e 1 caso ao vivo sem caminho, conforme o relatório ciclo-091-clone1-tecnico.md.

## Ciclo 92 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Players:GetCharacterAppearanceInfoAsync devolve a informação de aparência de 1 utilizador em tabela auditável, antes de vestir o bot. Regra aplicável: Cada leitura declara o identificador de utilizador, cede até à resposta e regista o número de recursos de aparência listados; recurso sem identificador ou sem tipo é rejeitado antes de entrar no bot, e aparência de pessoa real só entra com decisão declarada do o diretor. Diferença observável: Cada bot entra com aparência declarada e contada, sem acessório surpresa, e leitura falhada não trava a criação dos restantes bots. Prova exigida: Registo de 10 leituras com identificador, recursos listados e rejeitados com motivo e 0 erros por tratar, mais imagem do bot final comparada com a lista auditada. Referência: relatório ciclo-092-clone1-tecnico.md.


## Ciclo 93 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Boids de Reynolds geram grupo coordenado com 3 regras locais, separação, alinhamento e coesão, sem líder. Regra aplicável: 1. Cada bot olha apenas para vizinhos dentro de 1 raio declarado em studs. 2. Separação afasta de vizinhos demasiado próximos e tem prioridade sobre coesão. 3. Alinhamento aproxima a velocidade da média dos vizinhos e coesão aproxima a posição da média dos vizinhos. 4. Os 3 pesos são declarados em números e a velocidade final nunca passa a velocidade máxima do papel do bot. Diferença observável esperada: Bots deixam de andar colados ou em fila idêntica e passam a manter distância, rumo comum e grupo sem se sobreporem. Prova exigida: Teste com pelo menos 6 bots durante 60 segundos, com raio, 3 pesos, distância mínima média entre bots e contagem de sobreposições registados. Referência: relatório ciclo-093-clone1-tecnico.md.

## Ciclo 94 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Inteligência artificial de utilidade pontua cada ação com considerações normalizadas de 0 a 1 e curvas de resposta, e escolhe a maior pontuação. Regra aplicável: Cada consideração devolve valor entre 0 e 1 por curva de resposta declarada, e nunca usa o número bruto diretamente. Diferença observável esperada: Bots deixam de trocar de alvo por limiares secos e passam a mudar de decisão de forma gradual e explicável pelos números registados. Prova exigida: Registo de 100 decisões com pontuações das 3 melhores ações, 0 decisões acima da velocidade do papel e teste ao vivo com bots apanhadores e corredores. Referência: relatório ciclo-094-clone1-tecnico.md.

## Ciclo 95 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: UCB1 escolhe a ação com maior média mais bónus de exploração raiz quadrada de 2 vezes logaritmo de t a dividir por n, e o arrependimento cresce só logaritmicamente. Regra aplicável: 1. Cada ação é tentada 1 vez antes de qualquer escolha pelo índice. 2. O índice é a média observada mais a raiz quadrada de 2 vezes o logaritmo natural de t a dividir pelo número de tentativas dessa ação. 3. As recompensas ficam normalizadas entre 0 e 1 para a garantia valer. 4. Uma ação pior por uma margem delta é tentada cerca de 8 vezes o logaritmo de t a dividir por delta ao quadrado. Diferença observável esperada: Os bots exploram rotas novas no início e concentram-se nas melhores, sem deixarem de testar alternativas de forma rara e decrescente. Prova exigida: Registo de pelo menos 200 decisões com média, tentativas, bónus e escolha por ação, mostrando a fração de exploração a descer entre a primeira e a segunda metade. Referência: relatório ciclo-095-clone1-tecnico.md.

## Ciclo 96 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Árvore de comportamento decide por prioridade da esquerda para a direita: a sequência exige todos os filhos e o seletor basta-lhe o primeiro filho que não falhe, com 3 estados por nó. Regra aplicável: Cada nó devolve exatamente 1 de 3 estados: sucesso, falha ou em curso. A sequência avalia os filhos por ordem e falha no primeiro filho que falhar, sem avaliar os restantes. O seletor avalia os filhos por ordem e para no primeiro filho com sucesso ou em curso, e só falha se todos falharem. A prioridade é a posição: o ramo mais à esquerda é tentado primeiro em cada avaliação, por exemplo a 5 ou 10 avaliações por segundo para bots longe do jogador. Diferença observável esperada: Um comportamento novo entra como 1 ramo e passa a interromper os ramos de menor prioridade sem tocar nos restantes, com a ordem de prioridade visível na árvore. Prova exigida: Desenho da árvore com ordem dos ramos, registo de 3 situações forçadas com o ramo escolhido em cada avaliação e contagem de avaliações por segundo, em 2 corridas. Fonte e detalhe completo no relatório ciclo-096-clone1-tecnico.md.

## Ciclo 97 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Humanoid:RemoveAccessories remove todos os acessórios vestidos destruindo-os, com pai a nil e bloqueado, e não os guarda para reutilizar. Regra aplicável: Antes de remover, o bot regista quantos acessórios tinha, com contagem maior ou igual a 0 e nomes guardados se forem precisos outra vez. Diferença observável esperada: A diferença observável esperada é bot sem acessórios do visual anterior e sem objetos destruídos a serem reutilizados por engano. Prova exigida: Prova exigida: registo com contagem antes, contagem 0 depois e imagem do bot antes e depois da remoção. Referência: relatório ciclo-097-clone1-tecnico.md.

## Ciclo 98 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Na perseguição preditiva de Reynolds, o bot apanhador procura a posição futura do corredor, com tempo de previsão igual à distância a dividir pela soma da velocidade máxima do bot com a velocidade do corredor. Regra aplicável: o ponto procurado é a posição atual do corredor mais a velocidade dele multiplicada por T, com T calculado pela fórmula declarada, teto de T registado em segundos e caso especial de corredor de frente a procurar a posição atual sem previsão; exemplo de controlo com distância de 96 studs, velocidade máxima de 32 studs por segundo e corredor a 16 studs por segundo dá T igual a 2 segundos e ponto previsto 32 studs à frente. Diferença observável: A diferença observável esperada é o bot apanhador cortar a trajetória do corredor em vez de o seguir por trás, reduzindo o tempo até ao toque em corredores que atravessam de lado. Prova exigida: A prova exigida é o registo de 10 perseguições com distância, velocidades, T calculado e ponto previsto, comparando o tempo até ao toque com a procura da posição atual nas mesmas 10 condições, mais 1 caso de corredor de frente com a previsão desligada. Referência: relatório ciclo-098-clone1-tecnico.md.

## Ciclo 99 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Perambulação de Reynolds: o bot procura um ponto que desliza devagar no bordo de um círculo projetado à frente, em vez de sortear uma direção nova a cada imagem. Regra aplicável: 1. O círculo de perambulação declara distância à frente e raio em studs antes do teste. 2. O ângulo do ponto no bordo muda por incrementos pequenos declarados por segundo, nunca por sorteio completo a cada imagem. 3. A velocidade do bot em perambulação fica abaixo da velocidade de perseguição declarada, para o estado ser legível. 4. A prova regista a trajetória durante pelo menos 10 segundos, com contagem de viragens bruscas acima de 90 graus igual a 0. Diferença observável esperada: bots a vaguear em curvas suaves e contínuas durante a espera, sem tremor de direção nem paragem morta. Prova exigida: trajetória registada durante pelo menos 10 segundos com distância do círculo, raio, desvio por segundo e contagem de viragens bruscas acima de 90 graus igual a 0. Referência: relatório ciclo-099-clone1-tecnico.md.

## Ciclo 100 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: BodyThrust está descontinuado, aplica força constante num ponto específico e deve ser substituído por VectorForce no trabalho novo dos bots. Regra aplicável: 1. Nenhum bot novo nasce com BodyThrust, com 0 ocorrências na revisão dos modelos de bot. 2. Força declarada por omissão é 0, 1 e 0 e localização por omissão é 0, 0 e 0, por isso qualquer valor diferente é escrito e justificado. 3. Empurrão fora do centro é tratado como binário de rotação, porque força aplicada num ponto deslocado faz rodar o conjunto. 4. Migração de modelo antigo troca BodyThrust por VectorForce e compara velocidade e rotação antes e depois. Diferença observável: bots sem rotação escondida causada por força antiga fora do centro e empurrões declarados na classe atual. Prova exigida: inventário dos modelos de bot com contagem de BodyThrust igual a 0 e, se existir algum, comparação antes e depois da troca por VectorForce. Fonte e detalhe completo no relatório ciclo-100-clone1-tecnico.md.

## Ciclo 101 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: fugir da posição futura prevista do apanhador com tempo de previsão igual à distância a dividir pela soma das velocidades; diferença observável esperada: o bot corredor desvia-se mais cedo e para o lado certo perante trajetória de interceção; prova exigida: pelo menos 10 perseguições, metade com fuga simples e metade com evasão prevista, com tempo até ser apanhado e distância mínima comparados; relatório: ciclo-101-clone1-tecnico.md.

## Ciclo 102 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: diagnóstico de rota começa na imagem da malha de navegação com modificadores ligados: zonas coloridas, setas de salto e corredores sem cor registados por mapa antes de afinar comportamento. Diferença observável: A diferença observável esperada é corredores mortos e saltos impossíveis aparecerem na imagem da malha antes de aparecerem como bots presos ao vivo. Prova exigida: A prova de aplicação exigida é, por mapa, a captura da malha com modificadores ligados, a lista numerada de zonas sem cor em corredores pretendidos e de setas de salto críticas, e a correção correspondente registada. Fonte e detalhe completo no relatório ciclo-102-clone1-tecnico.md.

## Ciclo 103 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: ArePartsTouchingOthers responde verdadeiro ou falso para a lista inteira, ignora sobreposições até cerca de 0,0002 studs e devolve falso com lista vazia. Diferença observável esperada: A diferença observável esperada é bots encravados contra paredes serem detetados por contacto declarado, em vez de ficarem a empurrar o obstáculo até alguém reparar ao vivo. Prova de aplicação exigida: A prova de aplicação exigida é um registo com a lista de partes testada, o limiar declarado, os resultados verdadeiro e falso nos casos de contacto, de liberdade e de lista vazia, e a consulta seguinte que identificou a parte tocada. Fonte e detalhe completo no relatório ciclo-103-clone1-tecnico.md.

## Repositórios Godot/Claude Code avaliados para Roblox — Indiana Jones, 2026-12-14

1. Bote — Bots: Recast Navigation é referência de conceito, não biblioteca instalável; aplicar sobre PathfindingService parâmetros de agente reais, limite de recálculos, deteção de preso, separação entre bots e recurso sem caminho. Prova exigida: matriz por mapa com percursos tentados/concluídos, vezes preso, tempo médio até ao alvo e vídeos dos piores casos antes/depois. Relatório: indiana-jones/repositorios-godot-roblox-2026-12-14/RELATORIO.md.

## Ciclo 104 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: GetRegisteredCollisionGroups devolve nome e máscara de cada grupo, a máscara é só para uso interno e a chamada não é segura entre fios. Diferença observável esperada: A diferença observável esperada é cada mapa arrancar com a lista de grupos conferida por nome, e nenhum bot entrar com grupo em falta ou com máscara usada como se fosse regra de jogo. Prova de aplicação exigida: A prova de aplicação exigida é, por mapa, o registo do inventário com nomes e contagem total, a comparação com os grupos esperados, a confirmação de chamada fora de código paralelo e a contagem de usos da máscara em lógica igual a 0. Fonte e detalhe completo no relatório ciclo-104-clone1-tecnico.md.

## Ciclo 105 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: o mapa de influência guarda 1 valor por célula da grelha, soma as fontes com queda pela distância e responde onde é seguro ou perigoso sem decidir pelo bot. Diferença observável esperada: A diferença observável esperada é bots a evitarem zonas onde a influência inimiga somada é alta e a preferirem zonas seguras, em vez de fugirem só do apanhador mais próximo. Prova de aplicação exigida: A prova de aplicação exigida é o registo do tamanho da célula, da força e do raio de cada fonte, de 1 mapa de valores num instante declarado e de decisões de bots com o valor da célula citada em cada decisão. Fonte e detalhe completo no relatório ciclo-105-clone1-tecnico.md.

## Ciclo 106 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: a árvore de comportamento avalia da raiz em cada ciclo de decisão, cada nó devolve sucesso, falha ou em curso, a sequência pára na primeira falha e o seletor pára no primeiro sucesso ou em curso. Diferença observável esperada: A diferença observável esperada é cada bot seguir sempre a prioridade declarada, com a ação em curso a continuar entre ciclos de decisão sem recomeçar do zero a cada avaliação. Prova de aplicação exigida: A prova de aplicação exigida é o desenho numerado da árvore com a ordem de prioridade, o registo de avaliações com o estado devolvido por cada nó visitado e 1 teste em que a primeira falha pára a sequência e o primeiro sucesso pára o seletor. Fonte e detalhe completo no relatório ciclo-106-clone1-tecnico.md.

## Ciclo 107 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: a arquitetura de quadro partilhado separa fontes de conhecimento independentes, quadro global e controlo, e as fontes só comunicam a ler e a escrever no quadro. Diferença observável esperada: A diferença observável esperada é cada facto usado pelo bot ter autor, pré-condição e momento de escrita visíveis no quadro, e comportamentos novos entrarem como fontes novas sem reescrever as fontes antigas. Prova de aplicação exigida: A prova de aplicação exigida é a lista numerada das fontes com pré-condição e corpo declarados, o esquema de campos do quadro com autor e prazo de validade de cada campo e o registo de ciclos de controlo com fontes elegíveis, fonte escolhida e mudança escrita no quadro. Fonte e detalhe completo no relatório ciclo-107-clone1-tecnico.md.

## Ciclo 108 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: a decisão por utilidade pontua cada ação por considerações normalizadas entre 0 e 1 com curvas de resposta, multiplica as pontuações e escolhe a ação com maior pontuação. Diferença observável esperada: A diferença observável esperada é o bot mudar de ação quando os números mudam, com a pontuação de cada ação visível no registo, em vez de seguir sempre a mesma ordem fixa de regras. Prova de aplicação exigida: A prova de aplicação exigida é, por ação, a lista de considerações com entrada, limites e curva declarados, o registo de ciclos de decisão com a pontuação de cada ação e a ação escolhida, e 1 teste em que 1 consideração a 0 desqualifica a ação mesmo com as outras pontuações altas. Fonte e detalhe completo no relatório ciclo-108-clone1-tecnico.md.

## Ciclo 109 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: a evitação recíproca ótima de colisões dá a cada bot 1 meio-plano de velocidades permitidas por cada vizinho e escolhe a velocidade preferida dentro da interseção de todos. A diferença observável esperada é 2 bots de frente passarem 1 pelo outro sem oscilação de lado para lado e sem paragem completa, com a velocidade escolhida registada em cada ciclo. A prova de aplicação exigida é, por cenário de encontro, o registo de posição, velocidade, raio e velocidade preferida de cada bot, dos meios-planos calculados, da velocidade escolhida e de 0 colisões e 0 oscilações em pelo menos 20 encontros de teste. Fonte e detalhe completo no relatório ciclo-109-clone1-tecnico.md.

## Ciclo 110 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: Seguir o líder faz os seguidores chegarem a 1 ponto ligeiramente atrás do líder, com distância de desvio declarada que pode crescer com a velocidade, afastarem-se lateralmente quando estão na região à frente do líder e separarem-se entre si para não se apertarem. Diferença observável esperada: A diferença observável esperada é os seguidores ficarem perto e atrás do líder sem o empurrar nem lhe tapar o caminho, e saírem lateralmente quando o líder vira para cima deles. Prova de aplicação exigida: A prova exigida é, por cenário, o registo de líder, distância de desvio, região à frente e separação declarados, com trajetória de pelo menos 20 segundos, 0 empurrões ao líder e 0 seguidores parados à frente dele. Fonte e detalhe completo no relatório ciclo-110-clone1-tecnico.md.

## Ciclo 111 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: a inteligência por utilidade pontua cada ação possível com considerações normalizadas entre 0 e 1, curvas de resposta declaradas e escolha da ação de maior pontuação no contexto atual, com regra declarada contra oscilação. Diferença observável esperada: A diferença observável esperada é o bot escolher a ação de maior pontuação declarada e mudar quando o contexto muda as pontuações, em vez de seguir regras encadeadas invisíveis. Prova de aplicação exigida: A prova exigida é, por cenário, o registo de considerações, curvas e combinação, com pontuações de todas as candidatas em pelo menos 20 decisões e 0 oscilações entre 2 ações em menos de 1 segundo sem mudança de contexto. Fonte e detalhe completo no relatório ciclo-111-clone1-tecnico.md.

## Ciclo 112 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bote — Bots: a procura por pontos de salto expande seletivamente só certos nós da grelha de custo uniforme, nunca expande os nós intermédios entre pontos de salto, respeita vizinhos forçados e mantém a solução ótima. Diferença observável esperada: A diferença observável esperada é o mesmo caminho ótimo com muito menos nós expandidos, em vez de avaliar caminhos simétricos equivalentes. Prova de aplicação exigida: A prova exigida é, por mapa de teste, a declaração de custos e regras de poda, com pelo menos 20 pares de origem e destino, custo final igual ao da procura sem poda e contagem de nós expandidos dos 2 lados. Fonte: https://cdn.aaai.org/ojs/7994/7994-13-11522-1-2-[identificador removido].pdf e detalhe completo no relatório ciclo-112-clone1-tecnico.md.

## Ciclo 113 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: o campo potencial artificial soma atração para o objetivo e repulsão dos obstáculos dentro da distância de influência declarada e pode parar num mínimo local antes do objetivo, com força total 0 longe do objetivo registada como mínimo local e nunca como chegada. A diferença observável esperada é o bot desviar localmente sem colidir e disparar a regra de fuga declarada no mínimo local, em vez de ficar parado diante do obstáculo. A prova de aplicação exigida é, por mapa de teste, a declaração de ganhos e distâncias de influência, com pelo menos 20 percursos incluindo parede longa e forma em U, contagem de colisões e de mínimos locais detetados. Fonte: https://ptacts.uspto.gov/ptacts/public-informations/petitions/1558557/download-documents?artifactId=NM5Y-Maaj9vOHAu6K9bUMUA-gza76W1qW6f05s0oO4tyKjqJM5FhzO0 e detalhe completo no relatório ciclo-113-clone1-tecnico.md.

## Ciclo 114 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: o UCT aplica o limite superior de confiança a cada nó da árvore e amostra ações seletivamente em vez de simular todas por igual. A diferença observável esperada é o bot concentrar simulações nas ações promissoras sem abandonar as pouco tentadas e decidir dentro do orçamento, em vez de escolher ao acaso ou repetir sempre a mesma ação. A prova de aplicação exigida é, por decisão, a declaração de orçamento, horizonte, escala de recompensa e regra final, com pelo menos 100 decisões registadas, tempo por decisão medido, visitas por ação e resultado comparado com a decisão atual nos mesmos cenários. Fonte: https://sites.ualberta.ca/~szepesva/papers/ecml06.pdf e detalhe completo no relatório ciclo-114-clone1-tecnico.md.

## Ciclo 115 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: o D* Lite replaneia reutilizando a procura anterior e modificando localmente os valores quando os custos das arestas mudam, em vez de procurar do zero. A diferença observável esperada é o replaneamento expandir só a região afetada pela mudança e manter caminho mais curto válido, em vez de procura completa a cada mudança ou caminho antigo contra obstáculo novo. A prova de aplicação exigida é, por cenário, o registo da mudança de custos, dos vértices expandidos no replaneamento e na procura do zero, do tempo dos 2 métodos e da validade do caminho final, em pelo menos 20 mudanças locais de tamanhos diferentes. Fonte: https://cdn.aaai.org/AAAI/2002/AAAI02-072.pdf e detalhe completo no relatório ciclo-115-clone1-tecnico.md.

## Ciclo 116 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: a poda alfa-beta corta ramos da árvore minimax que já não podem mudar a decisão e devolve o mesmo valor da raiz sem perda de informação. A diferença observável esperada é o mesmo valor de decisão com muito menos nós avaliados quando a ordem de movimentos é boa, em vez de árvore completa ou corte que muda a resposta. A prova de aplicação exigida é, por cenário, o registo de profundidade, ordem de movimentos, nós avaliados com e sem poda, valor da raiz nos 2 métodos igual em 100 por cento dos cenários e tempo medido, em pelo menos 20 posições de teste. Fonte: https://doczz.net/doc/7876770/an-analysis-of-alpha-beta-priming e detalhe completo no relatório ciclo-116-clone1-tecnico.md.

## Ciclo 117 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: o planeamento por rede hierárquica de tarefas decompõe tarefas compostas em subtarefas por métodos até restarem só tarefas primitivas executáveis, com restrições de ordem entre elas. Diferença observável esperada: A diferença observável esperada é objetivo composto resolvido por decomposição registada até ações primitivas ordenadas, com falha declarada quando nenhum método se aplica, em vez de cadeia improvisada de decisões sem estrutura. Prova de aplicação exigida: A prova de aplicação exigida é, por comportamento, o registo de tarefas primitivas e compostas, métodos com condições, restrições de ordem e limite de decomposição, com cenários de teste a mostrar plano só com primitivas, falha declarada sem método e tempo de decisão medido, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: https://cdn.aaai.org/AAAI/1994/AAAI94-173.pdf e detalhe completo no relatório ciclo-117-clone1-tecnico.md.

## Ciclo 118 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: o filtro de Kalman estima o estado recursivamente a partir de modelo de transição e observações ruidosas, com covariância do erro de estimação a dar os coeficientes do filtro ótimo linear. Diferença observável esperada: estimativa suave de posição e velocidade de jogadores que avança pelo modelo entre observações, corrige com peso conforme a incerteza e declara incerteza crescente sem observação, quando a observação é espaçada, ruidosa ou interrompida por oclusão. Prova de aplicação exigida: o registo de estado, modelo de transição, observações, ruídos declarados e covariância ao longo do tempo, com trajetória conhecida a mostrar erro menor do que seguir a observação crua. Fonte: https://courses.cs.duke.edu/compsci527/cps274/fall11/papers/Kalman60.pdf e detalhe completo no relatório ciclo-118-clone1-tecnico.md.

## Ciclo 119 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: no espaço de configuração, posição e orientação do objeto viram 1 só ponto, cada coordenada é 1 grau de liberdade e as configurações proibidas pelos obstáculos viram regiões desse espaço. Diferença observável esperada: passagem impossível detetada como região proibida fechada antes do teste, com caminho que respeita tamanho e orientação, em passagens estreitas, portas e esquinas. Prova de aplicação exigida: o registo dos graus de liberdade, das regiões proibidas calculadas com o tamanho do bot e das passagens fechadas encontradas, com travessias de teste e contagem de encravamentos antes e depois. Fonte: https://dtic.minsky.ai/index/ADA093934/pdf e detalhe completo no relatório ciclo-119-clone1-tecnico.md.

## Ciclo 120 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: na abordagem da janela dinâmica, só entram velocidades alcançáveis no intervalo curto seguinte e admissíveis para parar em segurança, escolhidas por função objetivo com progresso, velocidade e distância ao obstáculo. Diferença observável esperada: bot que só escolhe velocidades alcançáveis e com paragem segura, com pesos declarados, em perseguição, fuga, curvas e evitação de obstáculos a alta velocidade. Prova de aplicação exigida: o registo do intervalo, das acelerações máximas, das velocidades admissíveis e rejeitadas e dos pesos da função objetivo, com contagem de colisões e de paragens seguras antes e depois nos mapas reais. Fonte: http://www.cs.cmu.edu/~dfox/abstracts/colli-ieee.abstract.html Referência: relatório ciclo-120-clone1-tecnico.md.

## Ciclo 121 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: nos algoritmos Bug de Lumelsky e Stepanov, com só as coordenadas próprias, as do alvo e o sensor de contacto, o autómato garante chegar ao alvo alcançável ou concluir em tempo finito que ele não é alcançável, com limites de caminho expressos nos perímetros dos obstáculos, por isso cada navegação declara informação disponível, pontos de contacto e de saída e condição de desistência. Diferença observável esperada: bot que contorna com pontos registados e desiste de alvo inalcançável em tempo finito, em perseguição, fuga e contorno de obstáculos. Prova de aplicação exigida: o registo da informação disponível, dos pontos de contacto e de saída, da condição de desistência e do comprimento do caminho face aos perímetros, com contagem de bots presos antes e depois nos mapas reais. Fonte: http://www.robotics.caltech.edu/~jwb/courses/ME132/handouts/LumelskyBug.pdf Referência: relatório ciclo-121-clone1-tecnico.md.

## Ciclo 122 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: no modelo de força social de Helbing e Molnár, o movimento resulta da soma de aceleração para a velocidade desejada dentro do tempo de relaxamento, repulsão de outros e de fronteiras e atração, com peso menor entre 0 e 1 para o que está atrás do campo de vista, por isso cada bot declara os termos da soma e o peso de trás. Diferença observável esperada: grupo de bots com espaçamento, desvio de paredes e atração ao alvo registados por termo, em perseguição, fuga, corredores, portas e zonas estreitas. Prova de aplicação exigida: o registo de velocidade desejada, tempo de relaxamento, repulsões, atração, peso de trás e flutuação, com contagem de colisões entre bots e com paredes antes e depois nos mapas reais. Fonte: https://ar5iv.labs.arxiv.org/html/cond-mat/9805244 Referência: relatório ciclo-122-clone1-tecnico.md.

## Ciclo 123 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: no modelo de Kuramoto, osciladores com frequências naturais diferentes só sincronizam em parte quando o acoplamento passa um limiar e o parâmetro de ordem r mede a coerência de fase entre 0 e 1, por isso cada ritmo de grupo declara frequências naturais, acoplamento, limiar e r medido. Diferença observável esperada: ritmo de grupo com sincronização parcial declarada e dosada, em passo, salto, patrulha, dança e ataque de grupos de bots. Prova de aplicação exigida: o registo de frequências naturais, acoplamento, limiar estimado e r medido ao longo do tempo, com pelo menos 2 acoplamentos, 1 abaixo e 1 acima do limiar, e contagem de bots sincronizados e incoerentes nos mapas reais. Fonte: https://www.mit.edu/~jadbabai/ESE680/Strogatz_Kuramoto.pdf Referência: relatório ciclo-123-clone1-tecnico.md.

## Ciclo 124 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bote — Bots: no modelo de Vicsek, partículas à mesma velocidade que assumem a direção média dos vizinhos dentro do raio com perturbação aleatória passam de velocidade média nula a transporte líquido finito quando o ruído desce abaixo do limiar, com expoente de cerca de 0,45 e velocidade de simulação de 0,03, por isso cada comportamento de grupo declara velocidade, raio de vizinhança, perturbação, densidade e velocidade média medida. Diferença observável esperada: direção comum espontânea com limiar de ruído e de densidade medidos, em fuga, perseguição, patrulha e debandada de bots. Prova de aplicação exigida: o registo de velocidade, raio, perturbação, densidade e velocidade média ao longo do tempo, com pelo menos 2 perturbações, 1 acima e 1 abaixo do limiar observado, nos mapas reais. Fonte: https://people.mpi-inf.mpg.de/~mehlhorn/SeminarEvolvability/Vicsek.pdf Referência: relatório ciclo-124-clone1-tecnico.md.

## Ciclo 125 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Agente destinatário: Bote — Bots: no filtro de arranque de Gordon, Salmond e Smith, a distribuição do estado escondido é representada por um conjunto de amostras aleatórias propagadas pelo modelo, pesadas pela verosimilhança da observação e reamostradas, sem exigir linearidade nem ruído gaussiano. Diferença observável esperada: A diferença observável esperada é procura concentrada onde as amostras pesadas se juntam e dispersa quando a incerteza cresce, em vez de perseguição de 1 só ponto adivinhado até ao erro ser óbvio. Prova de aplicação exigida: A prova de aplicação exigida é, por comportamento de procura, o registo do número de amostras, do modelo de transição, dos pesos, da dispersão e do erro entre posição estimada e posição real ao longo do tempo, com custo medido no telemóvel e na PlayStation e comparação com a procura atual nos mapas reais, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: https://ahstat.github.io//images/2014-7-11-Introduction-particle-filters/gordon1993_particle_filters.pdf Referência: relatório ciclo-125-clone1-tecnico.md.

## Ciclo 126 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Agente destinatário: Bote — Bots: na arquitetura de subsunção de Rodney Brooks, camadas de competência correm em paralelo e as camadas superiores subsumem as inferiores ao suprimir as suas saídas, enquanto as inferiores continuam a funcionar. Diferença observável esperada: A diferença observável esperada é bot que volta ao comportamento simples quando o comportamento esperto falha ou fica em silêncio, em vez de bot parado ou a tremer porque a camada única falhou. Prova de aplicação exigida: A prova de aplicação exigida é, por comportamento, o registo das camadas, das supressões com duração e do comportamento observado quando cada camada superior é desligada, com custo medido no telemóvel e na PlayStation e comparação nos mapas reais, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: Fonte primária com endereço completo, consultada em 2026-12-15: https://faculty.washington.edu/minster/bio_inspired_robotics/research_articles/brooks_robust_layered_control_robot_ieeetransrobotautomat1986.pdf Referência: relatório ciclo-126-clone1-tecnico.md.

## Ciclo 127 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Agente destinatário: Bote — Bots: nos veículos de Braitenberg, com 2 sensores e 2 motores, ligações excitatórias do mesmo lado fazem afastar do estímulo e ligações excitatórias cruzadas fazem aproximar dele, sem representação interna do objetivo. Diferença observável esperada: A diferença observável esperada é bot que afasta, aproxima ou para virado para a fonte conforme ligações declaradas e trocáveis, em vez de comportamento atribuído a intenção sem causa registada. Prova de aplicação exigida: A prova de aplicação exigida é, por comportamento simples, o registo dos sensores, das ligações do mesmo lado ou cruzadas, do sinal excitatório ou inibitório e da trajetória observada nos mapas reais, com custo medido no telemóvel e na PlayStation, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: Fonte primária com endereço completo, consultada em 2026-12-15: https://library.agnescameron.info/artificial%20intelligence/Vehicles,%20Experiments%20in%20Synthetic%20Psychology,%20Valentino%20Braitenberg%20(1984).pdf Referência: relatório ciclo-127-clone1-tecnico.md.
