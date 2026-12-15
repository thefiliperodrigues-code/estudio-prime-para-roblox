# Bug — Desempenho, lag e erros — Conhecimento ativo

**Agente:** Bug — Desempenho, lag e erros, do Estúdio Prime.
**Estado:** ativo desde 2026-12-12.
**Âmbito:** este documento muda a forma de trabalhar do Bug. Não altera o jogo
«Foge Se Conseguires», não altera o Space e não publica nada. Qualquer técnica
aqui registada só entra no jogo quando o o diretor mandar, uma coisa de cada vez,
nos ficheiros e nas linhas da tarefa atribuída. A prova final de jogabilidade
continua a ser o teste ao vivo do o diretor na PlayStation e no telemóvel, com a
fotografia ou o vídeo que ele enviar. Nenhum relatório, nenhum profiler e
nenhum gate interno substituem essa prova.

## Como este documento deve ser lido

Só entram nas regras obrigatórias os métodos que são melhores do que o método
anterior registado nas notas do Bug. O método anterior media o servidor, que
estava saudável, e não media o cliente, onde o o diretor sente o lag; contava
filhos de topo em vez de partes totais; e permitia concluir «está bem» a
partir de FPS médio do servidor, ping baixo e zero erros registados.

O que foi apenas encontrado nas pesquisas e é pior, igual, prematuro ou ainda
não confirmado não entra como conhecimento aprendido. Esses itens aparecem na
secção de métodos proibidos ou ficam expressamente marcados como hipóteses a
confirmar nos documentos oficiais da Roblox ou em medição própria antes de se
tornarem regras do projeto. Os números citados por fontes comunitárias, como
tetos de emissores, de Highlights, de luzes ou de pedidos, nunca são tratados
como limites oficiais sem essa confirmação.

---

## 1. Regras obrigatórias aprendidas

### 1.1. Medir primeiro, e medir o lado certo

1. Antes de otimizar seja o que for, o Bug classifica o gargalo numa de seis
   classes: servidor, CPU do cliente, GPU do cliente, memória, rede ou tempo
   de carregamento. Cada classe pede uma ferramenta diferente, e tratar a
   classe errada é a forma mais rápida de remover conteúdo aprovado sem
   resolver o sintoma.
2. FPS do cliente, heartbeat do servidor e ping são três sinais diferentes e
   têm de ser registados na mesma janela e no mesmo cenário. Ping baixo não
   prova fluidez, porque o ping mede a viagem de rede e o FPS do cliente mede
   o desenho local. Servidor a sessenta frames por segundo, ping de 29 a
   37 milissegundos e zero erros, com lag sentido pelo o diretor, significam, até
   prova em contrário, que o gargalo está no cliente.
3. A medida principal passa a ser o tempo de frame do cliente em
   milissegundos, com os percentis p50, p95 e p99, o pior frame e a contagem
   de frames acima de 33,33 milissegundos e acima de 50 milissegundos, por
   minuto. A média de FPS esconde exatamente os engasgos que o jogador sente,
   por isso a média nunca é apresentada sozinha como conclusão.
4. Cada registo é segmentado por versão do lugar, plataforma e classe de
   ecrã, mapa e fase do jogo, número de jogadores e de bots, tempo de sessão,
   ação ou percurso executado e modo e nível de qualidade gráfica. Uma média
   global que mistura PlayStation com telemóvel, lobby com ronda e qualidade
   automática com qualidade manual não descreve nenhum dos casos reais.
5. O arranque e o carregamento inicial são registados à parte, como tempo até
   ao jogo estar controlável, e não misturados na janela principal da ronda,
   porque misturar carregamento com ronda contamina os percentis.
6. Percentis nunca se agregam por média. Para juntar sessões ou servidores,
   somam-se primeiro os contadores dos intervalos do histograma, com as mesmas
   fronteiras em todo o lado, e só depois se calculam os percentis do total,
   mostrando sempre o número de frames ao lado de cada percentil. A definição
   de percentil usada fica escrita uma única vez, porque ferramentas diferentes
   produzem valores diferentes a partir dos mesmos dados.
7. Cada percentil exige amostra que o sustente. Em janelas de segundos
   reportam-se o pior frame e as contagens de frames longos; o p99 exige
   janela de minutos ou agregação de histogramas de várias sessões do mesmo
   segmento. Abaixo do piso de amostra, o estado registado é «amostra
   insuficiente», nunca verde nem vermelho. A expressão «1% low» só é usada
   com a fórmula escrita ao lado, porque circulam duas definições diferentes.
8. Ao histograma juntam-se contadores de sequência baratos: a maior sequência
   de frames longos seguidos, o número de transições de frame bom para frame
   mau e a pior soma de três frames consecutivos. Dez frames maus seguidos são
   um congelamento, e dez frames maus espalhados são outra sensação, embora o
   histograma isolado os mostre iguais.
9. As comparações entre versões fazem-se no mesmo dispositivo, no mesmo
   percurso, no mesmo modo e nível de qualidade gráfica e com a mesma duração
   de sessão antes da janela medida. Em qualidade automática, o gestor de
   taxa de frames da plataforma muda a qualidade durante a sessão, por isso
   duas sessões em automático não são o mesmo teste. No telemóvel regista-se
   também se o aparelho já vinha quente, porque o primeiro minuto mede um
   aparelho frio e o vigésimo mede o sistema de arrefecimento.
10. Números do Studio são triagem, nunca prova do cliente real. Em teste a
    solo, servidor e cliente correm no mesmo processo; uma janela sem foco é
    estrangulada; e a memória do Studio inclui o editor. Cada captura regista
    o ambiente, o foco da janela e a unidade de cada contador, porque alguns
    contadores de render se lêem em segundos e outros em milissegundos.

### 1.2. Diagnóstico com ferramentas oficiais e etiquetas próprias

11. A ordem de diagnóstico é fixa: reproduzir o sintoma, classificar o
    gargalo, capturar com a ferramenta da classe certa, encontrar o âmbito
    mais largo do frame mau, atribuir esse âmbito a um sistema concreto,
    corrigir uma coisa e medir outra vez no mesmo cenário.
12. O MicroProfiler responde à pergunta «que sistema comeu este frame?»; o
    Script Profiler só entra depois, quando o MicroProfiler aponta para
    scripts mas não diz qual é a função. Percentagem de atividade de script é
    quota do tempo de scripts, não do frame, e um frame que acaba em espera
    significa que otimizar Luau ganha zero.
13. Os sistemas quentes devem ser etiquetados com `debug.profilebegin` e
    `debug.profileend`, em âmbitos estreitos, sempre emparelhados e sem yield
    lá dentro, e a memória deve ser atribuída por sistema com
    `debug.setmemorycategory`. Sem etiquetas próprias, o profiler mostra
    barras genéricas e a equipa adivinha.
14. A Developer Console serve para erros, memória por categoria, rede e
    heartbeat em servidores ao vivo. A Scene Analysis e as contagens
    programáticas servem para composição de instâncias, triângulos, draw calls
    por passagem de render e memória de scripts, de áudio e de animação. A
    contagem que interessa é a total, por lobby e por mapa e por vista
    nomeada com câmara registada, e não apenas a dos filhos de topo.
15. Como o o diretor não tem computador e joga na PlayStation e no telemóvel, o
    plano principal de medição do cliente não pode depender de atalhos de
    teclado de computador nem do MicroProfiler do telemóvel aberto num
    navegador de outro computador. A via principal, quando for autorizada, é a
    telemetria própria agregada no cliente, complementada pela fotografia ou
    pelo vídeo do menu que a versão atual expõe em cada dispositivo.
16. O painel de desempenho do Creator Hub é complemento futuro e não fonte
    principal enquanto a base de jogadores for pequena, porque as vistas de
    desempenho dependem de utilizadores ativos suficientes e porque os
    percentis de taxa de frames do painel não são os percentis de tempo de
    frame das nossas fichas.

### 1.3. Orçamentos escritos por sistema

17. Cada sistema declara o seu orçamento antes de entrar ou de mudar:
    emissores de partículas, loops por frame, partes e triângulos visíveis,
    luzes com sombra visíveis, remotes por segundo, vozes de áudio, objetos
    temporários vivos e escritas em DataStore. Regressão de desempenho passa a
    ser detetada por número, e não por sensação depois de publicar.
18. O custo de partículas estima-se por partículas vivas, aproximadamente a
    taxa de emissão multiplicada pelo tempo de vida médio, e pelo custo de
    preenchimento de ecrã das camadas transparentes sobrepostas. Quando há
    custo a cortar, reduz-se primeiro a área opaca total, ou seja, o tamanho
    e a opacidade, e só depois a taxa de emissão. O pior caso soma auras,
    habilidades, clones e ambiente ao mesmo tempo, e não um jogador sozinho.
19. Nunca se corrige lag removendo um efeito de que o o diretor gosta sem ele
    mandar. Reduzir o custo mantendo a leitura visual é o trabalho; apagar é
    uma regressão disfarçada, como já aconteceu com os fantasmas do dash.
    Efeitos que são leitura de jogo, como quem está marcado ou a aura de quem
    apanha, não são desligados por distância sem decisão do o diretor.
20. Transparência parcial é tratada como custo, porque objetos transparentes
    são desenhados depois dos opacos, ordenados por objeto e sombreados outra
    vez a cada camada sobreposta. Sempre que o desenho permite, preferem-se
    estados binários, opaco ou totalmente invisível, e superfícies
    transparentes pequenas no ecrã e em poucas camadas no pior caso.
21. O custo de GUI mede-se como cenário próprio, ao abrir e ao fechar cada
    painel. Contam-se grupos de tela e molduras de viewport visíveis ao mesmo
    tempo, guias de mundo com distância máxima definida, etiquetas que
    reatribuem texto por frame e combinações de fonte e tamanho em uso. A
    interface atualiza quando o valor muda, e não por frame.
22. O custo de áudio é orçamento de vozes simultâneas, memória da categoria
    de sons, pré-carregamento seletivo apenas do que é crítico, efeitos por
    fluxo e qualquer loop que leia loudness e atualize objetos por frame.
    Baixar o volume não é otimização de desempenho. A escolha, a mistura e o
    volume percebido continuam a ser do DJ — Som e música e do o diretor; o Bug
    só regista custo, permissão e erro de carregamento.
23. Antes de um modelo de marketplace entrar, regista-se o seu orçamento:
    criador e verificação, classificação com o número de votos, partes e
    instâncias, triângulos e vértices, texturas únicas e aparências de
    superfície, luzes, sombras e emissores, scripts e os seus nomes, colisão e
    fidelidade de colisão, e se é uma montagem móvel grande que faz streaming
    de uma só vez. A fotografia e a aprovação visual continuam a ser do
    o diretor, com o Jeff — Modelos a propor; o Bug regista os números.
24. Scripts de modelos decorativos são lidos antes de serem mantidos.
    Padrões que carregam outro código, como `require` com número,
    `loadstring`, `getfenv`, `setfenv` e carregamento de assets por código,
    são tratados como suspeita de backdoor. Sem necessidade provada, o script
    decorativo é desativado ou removido; nenhum script do jogo é apagado sem
    ser lido primeiro.

### 1.4. Loops, trabalho por frame e limpeza

25. Evento antes de polling. Quando existe um sinal que diz quando algo muda,
    usa-se o sinal mais estreito possível: a propriedade certa, a pasta certa
    ou a etiqueta certa. Ouvintes globais pagam filtragem por cada instância
    que entra, incluindo as que não interessam, e são auditados pelo custo por
    disparo no pior caso.
26. Um escalonador central com taxas de pensamento escalonadas substitui
    muitos loops independentes por jogador. O trabalho periódico é fatiado por
    orçamento em milissegundos e desfasado entre entidades, para os timers não
    acordarem todos no mesmo frame e fabricarem um solavanco regular. O
    movimento e o apanhar continuam por frame, porque são o jogo; as decisões
    e a cosmética é que se fatiam.
27. Cada sistema acorda na fase certa do frame: forças e velocidades que a
    física deve usar nesse frame pertencem à fase anterior à simulação, a
    leitura de posições finais pertence à fase posterior à simulação e a
    câmara e os visuais que têm de casar com o frame desenhado pertencem à
    fase anterior ao desenho. Um handler por frame nunca faz yield sem guarda
    de «já a correr», porque yields empilham threads que acordam juntas.
28. Serviços, instâncias e objetos de parâmetros de consulta são obtidos uma
    vez e reutilizados. Varreduras de hierarquia dentro de loops por frame são
    proibidas como método, porque são um clássico destruidor de taxa de
    frames; substituem-se por conjuntos mantidos ou por etiquetas do
    CollectionService, tratando sempre o que já existe e o que chega depois
    por streaming.
29. Todo o movimento manual usa o delta de tempo recebido, e integrações com
    mola usam subpassos fixos com delta limitado, porque uma mola afinada a
    sessenta frames por segundo pode explodir quando os frames caem no
    telemóvel. O cenário de teste repete a mesma ação com frames baixos e com
    um engasgo forçado.
30. Em caminhos quentes evitam-se tabelas, closures e strings novas por frame,
    reutilizando buffers e pré-alocando quando o tamanho é conhecido.
    Alocação por frame transforma-se em trabalho de recolha de lixo e em
    microengasgos periódicos. A micro-otimização só entra depois de o
    profiler mostrar que os scripts são o gargalo.
31. Cada sistema regista as suas conexões e desliga-as no fim de vida: saída
    do jogador, morte, fim de ronda e destruição da personagem. Tabelas por
    jogador, por personagem, por bot e por instância são limpas explicitamente
    nesses momentos. Uma conexão viva mantém a closure e as instâncias vivas,
    e é a fuga mais frequente nas fontes.
32. A fuga de memória prova-se por ciclos: linha de base, repetição da ação
    ou da ronda várias vezes, regresso ao estado inicial e nova medição.
    Crescimento que não regressa perto da linha de base é retenção provável; o
    pico durante a ronda, sozinho, não prova fuga.
33. Objetos temporários têm dívida de tempo de vida visível: taxa de criação
    no pior caso multiplicada pelo tempo de vida médio dá os objetos vivos em
    simultâneo. Reservas reutilizáveis só entram com limite, reposição
    completa, contador de geração capturado por todos os timers e medição de
    rotatividade antes e depois.
34. Criar ou destruir muitas instâncias de uma só vez é trabalho fatiado por
    orçamento em milissegundos, com a maior fatia ininterrupta registada. As
    instâncias são configuradas antes de entrarem na árvore e o conjunto entra
    uma única vez. Uma libertação começada nunca é cancelada a meio, porque
    uma destruição cancelada deixa um modelo meio destruído e duplicado.
35. Todo o ciclo de espera tem yield em todos os caminhos ou condição de
    saída provada. Um yield dentro de um ramo condicional faz o ciclo girar
    sem pausar quando a condição é falsa, até o watchdog o matar em silêncio.
    Esperas por objetos que podem legitimamente não chegar levam timeout e
    tratamento do valor em falta, com registo de qual elo da cadeia faltou.

### 1.5. Streaming, física e conteúdo

36. Streaming muda o contrato do código do cliente: instâncias do Workspace
    podem ainda não existir ou deixar de existir no cliente. O código tolera
    ausência, revalida referências guardadas e trata referências enviadas por
    remote que chegam vazias porque ainda não fizeram stream-in.
37. Só descendentes do Workspace fazem streaming. Bibliotecas pesadas em
    armazenamento replicado replicam por inteiro e anulam o benefício, por
    isso o conteúdo replicado mantém-se magro e só com o que o cliente
    precisa sempre.
38. Entre o raio mínimo e o raio alvo tem de existir folga, porque o conteúdo
    entre os dois raios é o tampão quando o cliente deixa de receber dados por
    instantes. A afinação faz-se com uma variável de cada vez, no mesmo
    percurso, comparando percentis e tempo até ao mapa estar jogável. Nunca se
    baixa o raio às cegas para um problema de remotes, de memória ou de render.
39. O teleporte é medido como cenário próprio: tempo do comando até estar
    controlável, tempo até ao mapa estar visualmente completo, pré-stream do
    destino com timeout registado, focos extra de replicação e pop-in por
    objeto crítico. Congelar e recuperar, cair no vazio e ficar preso são três
    resultados diferentes e registam-se separados.
40. Modelos persistentes e atómicos são inventariados com motivo, número de
    instâncias e tamanho. Um modelo atómico gigante entra de uma só vez e cria
    exatamente o pico que o streaming devia evitar, e filhos acrescentados
    depois da replicação inicial não têm a mesma garantia de chegada.
41. O custo de física mede-se em contactos, peças acordadas, cadência real da
    física e percentagem de estrangulamento da simulação, e não apenas em
    número de peças. Poucos corpos livres podem gerar milhares de contactos
    com um mapa denso. Montagens estáticas são ancoradas, a colisão é
    simplificada onde a precisão não é necessária e as classes de colisão são
    registadas por modelo.
42. `CanCollide`, `CanTouch` e `CanQuery` são políticas diferentes. Peças
    decorativas que não precisam de ser tocadas nem consultadas saem do
    caminho das consultas, mas só depois de mapear quem consulta o quê, porque
    desligar consultas pode partir miras e habilidades.
43. O dono de rede de uma montagem e as peças acordadas fazem parte do
    diagnóstico de «treme só quando alguém está perto». Objetos de jogo
    crítico têm decisão explícita de autoridade, objeto a objeto, e não uma
    regra global. Efeito puramente visual fica no cliente; movimento autoritativo
    fica no servidor.
44. Animações são auditadas por trilhas acumuladas por animador, prioridades e
    pesos em conflito e lado que carrega e toca cada animador. Animação
    distante aos soluços pode ser a limitação deliberada da plataforma a
    funcionar, e não lag a corrigir desligando-a para todos.

### 1.6. Rede, remotes e autoridade

45. O ping isolado não é a latência da ação. Um ping bom com ação atrasada
    aponta para processamento, fila de remotes, validação, animação, previsão
    ou frame longo. Regista-se a mediana e a variação do ping na mesma janela,
    porque ping médio bom com variação alta sente-se como puxão para trás.
46. Uma sessão de ping alto pode ser colocação do matchmaking, e não o jogo
    nem a linha do jogador. Antes de culpar replicação ou bots, repete-se a
    entrada em servidores diferentes na mesma versão e regista-se se o jogador
    entrou sozinho ou atrás de um amigo.
47. Remotes enviam só o que mudou, com identificadores curtos, cadência
    limitada, agrupamento de mensagens pequenas e limite de taxa por jogador e
    por remote. A validação no servidor vai do mais barato para o mais caro:
    taxa, tipo e forma, identificador conhecido, contexto de distância, estado
    e cooldown, e só depois o trabalho caro.
48. Transporte não fiável serve apenas para dados frequentes e substituíveis,
    como efeitos cosméticos e pré-visualização de mira, com payload pequeno e
    margem abaixo do teto confirmado. Moeda, compra, recompensa, apanhar
    confirmado e estado crítico nunca dependem de transporte descartável.
49. A deteção de apanhar e de embate tem autoridade no servidor. A velocidades
    do jogo, um teste pontual de distância no fim do frame falha embates reais
    em frames longos, por isso a verificação é por segmento, da posição
    anterior à posição atual, ou por consulta varrida ao longo do deslocamento,
    com filtros explícitos e teto de resultados.
50. Qualquer compensação de lag futura é híbrida e limitada: o cliente propõe,
    o servidor confirma contra um passado curto e com teto escrito, e as
    rejeições ficam registadas. Antes de desenhar compensação, mede-se se o
    problema existe, registando o ping dos dois jogadores e as distâncias vista
    e do servidor nos apanhares falhados.
51. A plausibilidade de movimento no servidor compara deslocamento ao longo do
    tempo com a distância máxima plausível do estado legítimo de cada jogador,
    incluindo dash, vault e habilidades, com tolerância para picos de lag,
    pausa após teleporte ou respawn ordenados pelo servidor e acumulação de
    sinais antes de qualquer consequência. Nunca se expulsa ao primeiro sinal.
52. Temporizadores mostram um instante de fim enviado uma única vez e cada
    cliente calcula o progresso localmente, em vez de receberem ticks a cada
    segundo. Duração que vale recompensa conta-se no servidor, e o relógio do
    aparelho do cliente nunca é prova.

### 1.7. Dados, loja e erros que não se veem

53. Escritas em DataStore são agrupadas e feitas por evento ou por flush com
    cadência escrita, consultando o orçamento de pedidos antes de rajadas como
    o fim de ronda. Incrementos de classificações agrupam-se em memória e os
    falhados ficam para o flush seguinte, com nova tentativa espaçada e ordem
    por chave, para uma tentativa velha nunca sobrescrever dados novos.
54. Um perfil que não carregou nunca é gravado com valores por defeito. A
    perda silenciosa de progresso distingue-se por classes: dois servidores a
    acreditarem que são donos do mesmo perfil, carregamento falhado,
    encerramento e migração. O tamanho serializado do perfil é métrica
    registada por versão, para um jogador veterano não perder o save por
    tamanho enquanto os jogadores novos estão bem.
55. Compras e recompensas são idempotentes e confirmadas só depois de
    gravadas. Existe um único manipulador de recibos, a concessão repete-se em
    segurança pelo identificador da compra e a posse é reverificada em vez de
    se confiar num valor vindo do cliente ou numa cache velha.
56. Se a moeda das orações puder um dia ser comprada com Robux, o sorteio
    passa a ser item aleatório pago e exige verificação de política por
    jogador no servidor, recusa em todos os caminhos que podem iniciar o
    sorteio e probabilidades numéricas de todos os resultados antes do gasto.
    Esconder o separador no cliente não fecha o remote.
57. Erros capturam-se nos dois lados, cliente e servidor, porque um registo
    só no servidor é cego para erros do cliente, para erros dentro de chamadas
    protegidas e para mortes por watchdog. Os erros agrupam-se por impressão
    digital da pilha normalizada, com contagem, limite de taxa por impressão e
    teto por sessão, e o sinal mais valioso é a impressão nova nesta versão
    que não existia na anterior.
58. Cada erro leva contexto mínimo útil: versão do lugar, plataforma e classe
    de ecrã, mapa e fase, tempo de sessão e as últimas ações relevantes
    guardadas num pequeno registo circular em memória. Erros, engasgos e
    apanhares falhados guardam-se sempre; resumos de rondas saudáveis é que se
    amostram. A telemetria é sempre a primeira a ser descartada quando o
    orçamento aperta, e nunca recolhe conteúdo pessoal desnecessário.
59. A telemetria valida no servidor qualquer resumo vindo do cliente antes de
    o somar, porque um cliente pode enviar números inventados e envenenar a
    agregação da versão. Resumos acumulam-se em memória por servidor e
    escrevem-se raramente, em chaves repartidas por versão, dia e segmento,
    para uma chave partilhada não se tornar o gargalo.
60. Registos de depuração em produção são contados e limitados por sistema.
    Spam de mensagens enterra o erro verdadeiro e o próprio registador pode
    custar mais do que o sistema que observa.

### 1.8. Prevenção de regressões e prova

61. Uma tarefa muda apenas os ficheiros e as linhas nomeados, e tudo o resto
    fica exatamente como na versão anterior. Diferença fora do âmbito significa
    parar e registar, e não publicar. Esta é também a melhor ferramenta
    anti-regressão da equipa.
62. A prevenção faz-se em camadas, da mais barata para a mais cara: âmbito e
    diferença, análise estática e tipos, contagens estáticas com teto escrito,
    testes de lógica pura, teste de arranque sem jogadores, diagnóstico ao vivo
    e veredicto do o diretor. Nenhuma camada sozinha chega, e cada uma apanha uma
    classe de erro diferente.
63. Funções grandes vigiam a margem até aos limites de compilação do Luau, e
    não apenas o sucesso da compilação de hoje. Uma função encostada ao limite
    de variáveis locais é dívida registada com plano de divisão em módulos.
64. Regras sem APIs da Roblox vivem em módulos puros e são testadas com
    fronteiras exatas, incluindo o valor exato no limiar e um passo abaixo
    dele. A aleatoriedade dos testes é injetada ou semeada. Testes de lógica
    pura não provam jogabilidade, e teste de arranque não é «testado»: é
    «pronto para o o diretor testar».
65. Funcionalidades acopladas verificam-se juntas: o dash move e os fantasmas
    veem-se; o cursor move, clica e fecha; o botão de resgatar parece
    resgatável e o servidor aceita. Corrigir metade e partir a outra metade é
    a regressão típica que esta regra existe para impedir.
66. Cada gate automático novo tem de ser visto a apanhar uma falha plantada
    numa cópia antes de se confiar no seu verde. Um gate que nunca apanhou
    nada pode estar simplesmente desligado.
67. Um gate de desempenho mede primeiro o chão de ruído, correndo a versão
    inalterada várias vezes, e deriva os limiares de aviso e de bloqueio dessa
    dispersão. A linha de base fica guardada e só muda com razão escrita, nunca
    automaticamente para o gate voltar a verde. Com poucos jogadores, sinais
    grosseiros vêm primeiro e deltas finos só entram com piso de amostra
    cumprido, em marcos definidos, com «inconclusivo» como estado registado.
68. Publicar não troca os servidores que já estão a correr. Publicar,
    reiniciar ou migrar servidores e confirmar a versão do lugar num servidor
    ao vivo são passos nomeados separadamente. «Não mudou nada» pode ser um
    teste feito num servidor da versão anterior, e servidores antigos não são
    um grupo de controlo científico.
69. Restaurar uma versão anterior cria uma versão nova e não publica nada por
    si só. O rollback completo é restaurar, publicar e reiniciar servidores, e
    não faz voltar atrás moedas nem progresso dos jogadores. O rollback só se
    faz quando o o diretor não consegue entrar ou usar o jogo; nos outros casos
    corrigem-se apenas os pontos partidos.
70. Nenhuma tarefa fecha sem estar feita e verificada, e nenhuma tarefa nova
    apaga uma antiga da fila. O registo de tarefas é a memória contra o
    esquecimento, e cada regressão confirmada entra no registo com a versão que
    a introduziu e com um teste ou gate novo que a teria apanhado.

### 1.9. Eficiência da equipa

71. Cada entrega traz um pacote de evidência padrão: o que mudou, com
    ficheiros e linhas; os números antes e depois quando é desempenho; como foi
    verificado; e o que não foi provado e precisa do teste ao vivo. Sem
    números, «otimizei» é opinião.
72. O Bug verifica o número de cada área, e não o gosto: Carlo — Movimentação
    entrega invariantes e verificação por segmento; Glow — Efeitos visuais
    entrega orçamento de emissores; Jeff — Modelos entrega contagem de partes,
    triângulos e sombras; Diva — Interface entrega custo por frame e atualização
    por evento; Bote — Bots entrega custo por bot e taxa de pensamento; Nico —
    Lógica entrega testes de lógica pura; Dólar — Loja e monetização entrega
    remotes e escritas por operação; DJ — Som e música entrega memória e vozes
    de áudio; Icon — Imagem entrega tamanho e peso de texturas.
73. Pesquisa e desenho fazem-se em paralelo; a publicação é serializada, uma
    versão de cada vez, pelo Lança — Publicação. As ordens do o diretor passam-se
    integrais, tintim por tintim, com o nome e a função de cada agente, porque
    resumir ordens já causou invenções e regressões.
74. Cada relatório usa o termo certo e a métrica que o prova: lag do cliente,
    ping, servidor lento e streaming são quatro coisas diferentes. Nunca se diz
    «testado» ou «corrigido» sem a prova ao vivo do o diretor; diz-se exatamente o
    que foi verificado e o que falta.
75. Em desempenho muda-se uma variável de cada vez, com hipótese, variável e
    resultado registados. Mudar duas variáveis e melhorar não ensina nada, e
    mudar duas e piorar não diz qual delas foi.

### 1.10. Estado, pré-visualização, ambiente e lote (ciclo 14)

76. Estado pequeno e visível tem um único dono e uma única forma: atributo,
    objeto de valor ou remote, nunca os três ao mesmo tempo para o mesmo
    valor. Atributos replicam do servidor e têm sinal estreito por atributo,
    mas quem liga o ouvinte lê o valor atual uma primeira vez, porque o sinal
    só dispara em mudanças. Atributo definido no cliente nunca é prova de
    moeda, de posse ou de recompensa.
77. Pré-visualizações tridimensionais na interface têm orçamento próprio:
    número de `ViewportFrame` visíveis, tamanho no ecrã e cadência de
    atualização. `WorldModel` só entra quando a animação ou as consultas o
    exigem, é criado quando vai ser mostrado e apagado quando deixa de ser
    usado. Partículas, feixes, rastos e luzes reais não desenham dentro de
    uma pré-visualização, e nenhum efeito aprovado pode depender de lá
    aparecer sem prova visual.
78. A iluminação global é variável de desempenho e de leitura de jogo ao
    mesmo tempo. `GlobalShadows`, estilo de iluminação, prioridade entre
    qualidade de iluminação e distância de desenho e hora do dia ficam
    registados por versão, e uma hora do dia animada por script é trabalho
    contínuo que muda sombras e tem de ser medido. Desligar sombras globais
    para ganhar frames muda também o contraste entre interior e exterior, e
    isso é decisão do o diretor, não uma otimização escondida.
79. Cada personagem tem uma só etiqueta de nome e de vida, a da plataforma
    ou a personalizada, nunca as duas. A distância máxima, o modo de decisão
    entre quem vê e quem é visto e a regra de mostrar a barra de vida ficam
    registados por tipo de personagem. Esconder nomes ou vidas é decisão
    visual do o diretor; o Bug regista o custo das duas opções.
80. Tabelas de configuração partilhadas, como habilidades, recompensas e
    chances, são congeladas nível a nível para uma escrita acidental falhar
    no sítio da escrita em vez de corromper estado em silêncio. Iteração
    generalizada, vetores nativos e leitura de vetor inteiro em `buffer` são
    formas de caminho quente, e só entram onde o profiler mostrar custo,
    nunca como troca de sintaxe em código frio.
81. Trabalho adiado declara a sua semântica: `task.spawn` corre de imediato
    até ao primeiro yield e não tira trabalho do frame atual, `task.defer`
    corre no próximo ponto de retoma mantendo a ordem e `task.wait` retoma no
    próximo heartbeat, que pode ser o mesmo frame ou o seguinte conforme a
    fase. Temporizadores que podem ficar órfãos guardam a pega da thread para
    poderem ser cancelados, e as funções antigas de espera não entram em
    código novo.
82. Vídeo dentro do jogo é orçamento de memória, de vídeos simultâneos e de
    som espacial, contado antes de entrar. Nenhum ecrã de vídeo entra no
    lobby ou num menu sem se saber quantos tocam ao mesmo tempo no pior caso
    e quanto som produzem juntos. Limites citados por fontes comunitárias
    confirmam-se nos documentos oficiais antes de virarem regra.
83. O vento global muda erva, nuvens, fogo, fumo e todos os emissores com
    arrasto sensível ao vento ao mesmo tempo. Emissores de ambiente e
    emissores de leitura de jogo inventariam-se separados, e o vento não
    empurra um efeito que indica quem está marcado ou para onde vai uma
    habilidade sem decisão do o diretor e da Glow — Efeitos visuais. Rajadas
    coerentes entre clientes fazem-se por função do relógio sincronizado, sem
    replicação por rajada.
84. Regiões de pathfinding têm custo registado por etiqueta, incluindo custo
    infinito para o intransponível, passagem livre para portas e ligações
    próprias para falhas da malha. Geometria colidível em movimento pode
    reconstruir a malha de navegação durante a ronda, e esse custo conta-se
    com o custo dos bots. Isto é matéria do Bote — Bots; o Bug conta
    modificadores, ligações e reconstruções por mapa.
85. O tamanho do servidor é orçamento de desempenho. Cada medição regista o
    limite de jogadores do lugar e a ocupação real da sessão, e bots contam
    como personagens para replicação, animação e etiquetas. Nenhuma versão é
    declarada fluida para o servidor cheio a partir de uma sessão com poucos
    jogadores, e nenhum limite de jogadores sobe sem o custo por personagem
    adicional medido no pior caso.
86. Malhas de dupla face contam-se por mapa, com o número de triângulos de
    cada uma, porque desligar o descarte das faces de trás desenha muito
    mais do que a contagem de triângulos sugere. Dupla face é para cartões
    finos que a precisam, como folhas e tecido; malha virada do avesso
    corrige-se na origem, e não com dupla face permanente escondida na
    fotografia aprovada. Isto é matéria do Jeff — Modelos; o Bug regista o
    número.
87. Propriedades físicas personalizadas lêem-se como resultado dos dois
    lados que interagem, com os pesos que decidem qual deles manda e com os
    valores depois de limitados pela plataforma. Afinar um lado sem ver o
    outro não é afinação. Elasticidade alta que mantém objetos a ressaltar e
    acordados é hipótese a medir com peças acordadas e contactos, e qualquer
    mudança de fricção, de densidade ou de elasticidade muda a sensação de
    movimento e precisa de decisão do o diretor e do Carlo — Movimentação.
88. O conteúdo de `ReplicatedFirst` inventaria-se com o seu peso, porque
    esse contentor só ganha tempo por ser pequeno e tudo o que o ecrã de
    carregamento toca tem de viver lá dentro. Qualquer objeto nesse contentor
    faz o ecrã padrão sair ao fim de poucos segundos, mesmo sem ninguém o
    pedir. O tempo de entrada regista-se em três esperas separadas: primeiro
    ecrã nosso, jogo controlável e texturas completas.
89. Balões de conversa têm orçamento de número por utilizador, de distância
    máxima, de distância de redução e de duração, registado como o das
    etiquetas de nome. Valores por defeito sobre os quais as fontes divergem
    confirmam-se nos documentos oficiais ou no lugar antes de serem citados
    como facto do projeto, e reduzir a distância dos balões é decisão de
    leitura social do o diretor.
90. Muitas peças que se movem todos os frames movem-se em lote, com uma
    única chamada que entrega peças e destinos, em vez de centenas de
    escritas individuais de posição escondidas em vários sistemas. Agrupar
    movimentos respeita a ordem de replicação, para um cliente nunca ver uma
    peça antes das propriedades que a deviam acompanhar, e o lote só entra
    onde uma contagem mostrar muitas escritas por frame.

### 1.11. Fitas, interação, classificações, grafo de áudio e arquitetura (ciclo 15)

91. Trilhas e feixes têm orçamento de segmentos, e não apenas de emissores.
    Numa trilha, os segmentos vivos crescem com o tempo de vida e com a
    velocidade e diminuem quando a distância mínima entre segmentos aumenta,
    por isso o pior caso se estima com a velocidade máxima do dash e das
    habilidades, e não com a personagem parada. Desativar a trilha pára os
    segmentos novos, mas os antigos continuam até expirarem; limpar apaga o
    histórico de imediato, mas não desativa o desenho futuro. Um teleporte, um
    respawn ou uma mudança brusca de posição têm de limpar o histórico ou
    desativar a trilha durante o salto, porque, sem esse cuidado, a fita liga
    o ponto de partida ao ponto de chegada e atravessa o mapa inteiro. Isto é
    matéria da Glow — Efeitos visuais; o Bug conta trilhas, feixes, segmentos
    estimados, largura no ecrã e camadas transparentes no pior caso.
92. Detetores de clique e de arrasto inventariam-se por mapa e validam-se no
    servidor como se fossem remotes. A distância máxima de ativação regula o
    uso normal, mas não é uma prova de segurança, porque as fontes indicam que
    os eventos de clique podem chegar sem as verificações que o jogador honesto
    respeita. Cada ação com consequência confirma, no servidor, o jogador vivo,
    a distância, o estado, a permissão e um tempo de espera entre ativações.
    Um detetor de arrasto acrescenta força, binário e rapidez de resposta à
    física, por isso a posição final de um objeto arrastado também é limitada e
    confirmada no servidor. Isto é matéria do Nico — Lógica do jogo; o Bug
    conta detetores, eventos de passagem do cursor e ativações aceites e
    recusadas.
93. Tabelas de classificação globais têm orçamento próprio de leitura e de
    escrita. O armazenamento ordenado guarda apenas valores inteiros, devolve
    páginas ordenadas e consome pedidos que não devem competir, sem registo,
    com as gravações dos perfis dos jogadores. A leitura do topo faz-se numa
    cadência escrita, guarda-se em memória e distribui-se a partir dessa cópia,
    em vez de cada servidor e cada cliente pedirem a mesma página sempre que um
    painel abre. Os nomes e as imagens dos jogadores classificados são dados de
    apresentação separados do valor ordenado e ficam em cache com prazo de
    validade. A posição exata de um jogador fora da primeira página não se
    descobre varrendo páginas sem limite; ou se aceita uma leitura aproximada e
    declarada, ou se desenha um índice próprio com custo medido. Isto é matéria
    do Nico — Lógica do jogo e do Dólar — Loja e monetização; o Bug conta
    pedidos, cadência, tamanho da página e idade da cópia mostrada.
94. O áudio novo é um grafo de nós ligados por fios, e o custo conta-se por
    nós e por ligações. Muitas fontes podem entrar num único efeito partilhado,
    como um barramento de reverberação, em vez de cada fonte criar o seu
    próprio efeito; pelo contrário, uma saída ligada a vários destinos entrega
    uma cópia do fluxo a cada destino. Um efeito contornado continua a existir
    no grafo, um fio que fecharia um ciclo não transporta som e um emissor
    colocado sob um pai inadequado pode ficar silencioso sem produzir erro.
    Ouvintes adicionais somam o que captam, por isso câmaras de espectador e
    ouvintes de personagem contam-se no pior caso. A escolha, a mistura e o
    volume percebido continuam a ser do DJ — Som e música e do o diretor; o Bug só
    regista nós, fios, efeitos partilhados ou duplicados, ouvintes e silêncios
    sem erro.
95. Uma arquitetura de entidades e componentes só se avalia quando o profiler
    mostrar milhares de entidades atualizadas por frame e custo de CPU em Luau
    como gargalo. Para dezenas de jogadores e de bots, trocar a arquitetura
    inteira é um risco de regressão, e não um ganho provado. Nas bibliotecas
    por arquétipos, acrescentar ou retirar um componente copia os dados da
    entidade para outro grupo, por isso estados que mudam muitas vezes por
    segundo, como cooldowns e marcas temporárias, mutam dentro do componente
    existente em vez de entrarem e saírem como componentes novos. Consultas
    reutilizadas guardam-se em cache e os componentes agrupam-se pelos padrões
    de acesso dos sistemas que os lêem juntos. Números de entidades por segundo
    citados por bibliotecas comunitárias são resultados dos testes dessas
    bibliotecas, e não promessas para este jogo.
96. A verificação fora do Studio faz-se por uma escada de degraus baratos:
    análise estática e tipos, formatação, construção do projeto, testes de
    lógica pura num runtime Luau autónomo e, só depois, testes com o motor e o
    teste ao vivo do o diretor. Um runtime autónomo corre testes puros em
    milissegundos e serve para integração contínua gratuita, mas não reproduz
    física, replicação, DataStores nem tempos de espera do motor, por isso um
    teste verde nesse degrau nunca é apresentado como prova de jogabilidade.
    Medições de microcódigo fora do cliente também são apenas comparações
    relativas, porque a versão da máquina virtual e as opções de compilação
    podem diferir das do cliente ao vivo. Cada degrau declara o que apanha e o
    que não pode apanhar.
97. Uma explosão configura-se por completo antes de entrar no mundo, porque
    colocá-la no Workspace é o que a detona. O raio, a pressão, a fração do
    raio que quebra juntas e o comportamento sobre o terreno são decisões
    separadas: pressão alta acorda e atira peças soltas, juntas quebradas podem
    matar personagens e crateras alteram o terreno de forma persistente durante
    a ronda. Esconder o efeito visual incorporado não desliga nenhum desses
    efeitos físicos. O orçamento de uma explosão conta as peças soltas dentro
    do raio no pior caso, os eventos por peça atingida e os detritos criados,
    e não apenas o tamanho da bola de fogo. Nenhuma explosão fica guardada no
    mapa à espera de detonar no arranque.
98. Os contentores de arranque têm custos de clonagem diferentes e
    inventariam-se por nascimento. Os scripts do jogador clonam-se uma vez e
    sobrevivem ao respawn; os scripts da personagem clonam-se em cada
    nascimento e morrem com ela; as interfaces e as ferramentas podem voltar a
    ser clonadas em cada nascimento conforme a configuração. Um sistema que
    vive no jogador e também liga um ouvinte em cada nascimento tem de provar
    que não acumula ligações, e um sistema da personagem tem de provar que o
    seu estado não era suposto sobreviver à morte. A auditoria conta scripts,
    interfaces e ferramentas clonados por nascimento e por jogador, porque um
    custo pequeno multiplicado por todos os respawns de uma ronda deixa de ser
    pequeno.
99. Esconder o que a câmara não vê também custa trabalho. Com milhares de
    peças pequenas espalhadas pelo mapa, a própria verificação de visibilidade
    pode tornar-se o gargalo antes de qualquer desenho acontecer, mesmo quando
    muitas peças estão fora do ecrã. Por isso, moedas, marcas, detritos e
    decorações repetidas não se multiplicam como peças individuais sem um teto
    contado por mapa e por vista. Um sistema próprio de ocultação só entra se
    medir menos do que poupa, com orçamento de tempo, decisões agrupadas por
    zona e degradação suave quando o orçamento aperta; um varrimento por objeto
    e por frame pode custar mais do que o desenho que evita. Os nomes dos
    âmbitos do profiler citados por fontes comunitárias confirmam-se numa
    captura própria antes de virarem diagnóstico do projeto.
100. Malhas com ossos têm orçamento próprio e uma armadilha de colisão. Cada
     vértice pode seguir vários ossos, por isso o custo cresce com vértices,
     influências por vértice, ossos e trilhas de animação, e não apenas com
     triângulos. O movimento dos ossos muda o aspeto da malha, mas não muda a
     forma física que colide, por isso um braço, uma capa ou uma cauda animados
     podem atravessar paredes e falhar embates que o jogador vê acontecer. Um
     modelo de marketplace animado regista ossos, influências, triângulos,
     trilhas e a caixa de colisão real antes de entrar. Isto é matéria do
     Jeff — Modelos e do Carlo — Movimentação; o Bug regista os números e a
     diferença entre o que se vê e o que colide.
101. Projéteis rápidos simulam-se por segmentos, e não como peças físicas com
     evento de toque. Uma peça física veloz pode atravessar geometria fina
     entre frames, replicar com tremor e depender do dono de rede, enquanto um
     projétil simulado avança a posição e a velocidade em cada passo e consulta
     o segmento entre a posição anterior e a nova. O rasto visual pode nascer
     de imediato no cliente de quem dispara, mas o acerto confirmado continua
     a ser decidido no servidor com origem, direção, cadência e distância
     validadas. O objeto que simula os disparos cria-se uma vez e reutiliza-se,
     em vez de nascer um objeto novo por projétil. Isto aplica-se a habilidades
     com mira e a orbes guiados quando forem construídos, sem decidir aqui o
     desenho de nenhuma habilidade.
102. Zonas de área escolhem a precisão pela consequência, e não pelo hábito.
     Eventos de toque disparam por parte do corpo e tremem quando membros
     entram e saem, por isso uma zona construída só com toques pode contar o
     mesmo jogador várias vezes ou perdê-lo quando ele fica parado. Consultas
     espaciais repetidas têm cadência declarada: uma zona de música ou de loja
     tolera uma verificação espaçada, enquanto uma zona que decide apanhar,
     dano ou recompensa exige a cadência e a autoridade que a consequência
     pede. Deteção por ponto central é mais barata do que deteção por volume
     inteiro, mas falha nas fronteiras de personagens grandes e de modelos
     inclinados, e essa diferença regista-se antes de escolher. Bibliotecas de
     zonas só entram com medição própria; números de referência das próprias
     bibliotecas não são adotados como resultados deste jogo.
103. Construir texto grande por concatenação repetida dentro de um ciclo copia
     o texto acumulado em cada passo e pode transformar um registo, um painel
     ou uma serialização num custo quadrático. Quando muitas peças de texto se
     juntam de uma só vez, recolhem-se as peças e juntam-se numa única
     operação; mensagens curtas e isoladas continuam simples e legíveis. Esta
     regra só se aplica onde houver muitas peças, texto grande ou caminho
     quente mostrado pelo profiler, porque trocar sintaxe em código frio é
     trabalho sem ganho. Construtores de texto sobre buffers citados por fontes
     comunitárias são hipóteses a medir, e não dependências a introduzir por
     promessa de velocidade.
104. O modo de oclusão da câmara é uma decisão de leitura e de custo ao mesmo
     tempo. Aproximar a câmara quando um objeto tapa a personagem muda a
     distância e o enquadramento; tornar o objeto semitransparente mantém a
     câmara, mas acrescenta superfícies transparentes desenhadas por camadas e
     pode revelar o que devia estar escondido. A interação com colisão e com
     transparência das peças decide que objetos a câmara ignora, por isso
     esconderijos, telhados, portas e caixas de colisão invisíveis testam-se
     nos mapas reais antes de se declarar o modo certo. Limiares de
     transparência citados por fontes comunitárias confirmam-se nos documentos
     oficiais ou no lugar antes de virarem regra. A escolha é do o diretor, com o
     Carlo — Movimentação; o Bug regista o custo e os casos em que a câmara
     entra na parede ou mostra o que não devia.
105. Cursos e vídeos gratuitos aprendem-se com data de validade. Os documentos
     oficiais são a fonte primária porque a plataforma muda com frequência;
     séries gratuitas de vídeo servem para ver um projeto inteiro a nascer e
     para aprender a ordem de construção, mas uma lista antiga pode ensinar
     funções substituídas, contentores errados ou padrões que hoje seriam
     recusados na revisão. Nenhum script de tutorial entra inteiro no jogo:
     lê-se, confirma-se cada função nos documentos atuais, adapta-se ao âmbito
     da tarefa e verifica-se como código novo. O que um curso afirma sobre
     desempenho é uma hipótese até ser medido nos dispositivos do o diretor, e o
     registo de aprendizagem cita o curso, a idade aproximada do material e o
     que foi confirmado fora dele.

### 1.12. Tempo em frames maus, filas, capacidades e tipos (ciclo 16)

106. Os percentis contam frames, e não tempo. Ao lado dos percentis regista-se
     a fração do tempo total da janela passada em frames acima de 33,33
     milissegundos e acima de 50 milissegundos, porque poucos frames enormes
     podem ser uma percentagem pequena dos frames e uma parte grande do tempo
     jogado. A definição escrita de cada métrica inclui a ponderação, por
     frames ou por tempo, porque ferramentas com ponderações diferentes
     produzem números diferentes a partir da mesma captura.
107. O atraso sentido é uma cadeia de filas, e cada fila tem um dono. A espera
     pela leitura da entrada e pelo frame seguinte é do cliente, a espera numa
     fila de rede saturada é da ligação, a espera pelo próximo passo de
     simulação é do servidor e a espera na fila de desenho e de apresentação
     é do ecrã. Ping em repouso e ping sob carga registam-se separados, porque
     uma ligação saturada por outro aparelho faz o segundo subir sem que a
     ligação esteja avariada, e nenhum dos dois, sozinho, nomeia a fila certa.
108. A contagem de conteúdo faz-se numa só passagem e nomeia os piores
     infratores pelo caminho completo. As partes agrupam-se por fidelidade de
     desenho, com transparentes e projetoras de sombra contadas à parte; os
     emissores estimam-se pelas partículas vivas apenas dos emissores ligados,
     com a taxa multiplicada pelo tempo de vida máximo para o pior caso; e as
     luzes contam-se por tipo, com movimento, alcance e geometria dentro do
     alcance registados. A contagem da árvore de edição é a linha de base e a
     contagem em sessão é outra medição, porque clones, fantasmas e efeitos da
     ronda só existem em jogo.
109. O custo da telemetria paga-se antes da decisão de amostrar. A guarda de
     amostragem fica antes de construir qualquer mensagem, e a telemetria conta
     os registos construídos, amostrados, exportados e descartados, porque uma
     fila limitada descarta em silêncio exatamente durante o pico que se quer
     ver. A prova de que medir não prejudica a jogabilidade é o mesmo cenário
     com a instrumentação ligada e desligada, com a diferença registada.
110. Há propriedades que um script de jogo não pode escrever. A fidelidade de
     desenho, a fidelidade de colisão e o nível de detalhe dos modelos exigem
     uma capacidade que o script comum não detém, e um campo de segurança com
     valor permissivo nos documentos não significa escrita livre. Estes valores
     decidem-se e gravam-se nos modelos e nos modelos de clonagem antes de
     entrarem no jogo, para os clones os herdarem; mudar a fidelidade durante a
     ronda, se um dia for preciso, faz-se reconstruindo a malha, e não
     escrevendo a propriedade. Uma escrita destas dentro de uma chamada
     protegida que engole o erro é uma otimização que nunca aconteceu.
111. Os limites de pedidos de DataStore por servidor configuram-se uma única
     vez por tipo no arranque do servidor, e há tipos que não se podem
     configurar e cuja tentativa produz erro. A consulta de orçamento da
     leitura ordenada das classificações devolve sempre zero, pelo que essa
     leitura se governa por cadência escrita e pela idade da cópia mostrada, e
     nunca por espera desse orçamento. Subir o limite de um servidor não sobe
     o orçamento partilhado da experiência.
112. O estilo e a qualidade da iluminação definem-se no Studio e não são
     escrevíveis por script, pelo que nenhum sistema tenta trocá-los durante a
     ronda. Uma luz local com sombra em movimento redesenha as suas sombras em
     cada frame, por isso o orçamento de luzes regista movimento e alcance, e
     não apenas o número de luzes existentes. Isto é matéria da Glow — Efeitos
     visuais; o Bug regista quais luzes se movem e quanto custa cada uma.
113. Código novo e fronteiras entre sistemas escrevem-se com verificação de
     tipos estrita, com parâmetros e resultados anotados e com o tipo seguro
     para valores desconhecidos, que obriga a confirmar o que o valor é antes
     de o usar. O tipo permissivo e a diretiva que desliga a verificação não
     escondem erros de lógica; ficam reservados a dados gerados e isolados.
     Converter scripts existentes em massa é mudança fora de âmbito e não se
     faz por iniciativa própria.
114. Cursos gratuitos sem registo servem como currículo de consulta para
     aprender padrões e a ordem de construção antes de propor um sistema. O
     material de um curso nunca entra inteiro no jogo, cada função confirma-se
     nos documentos oficiais atuais, e nenhuma afirmação de um curso sobre
     desempenho ou limites vale como prova sem medição própria.
115. Um pico de replicação atribui-se à sua origem antes de se corrigir. O
     envio da física das peças em movimento, o envio do conteúdo de streaming
     e o envio das mudanças de propriedades são três custos diferentes, com
     donos diferentes, e os nomes dos âmbitos citados por fontes comunitárias
     confirmam-se numa captura própria antes de virarem diagnóstico do projeto.

### 1.13. Streaming gravado, sinais diferidos, filas e recuperação (ciclo 17)

116. As propriedades de streaming do `Workspace` definem-se no Studio e não são
     escrevíveis por script, pelo que nenhum sistema adapta raios ou modos em
     tempo de execução conforme o dispositivo. Os valores gravados registam-se
     na auditoria e qualquer afinação é mudança de versão medida no mesmo
     percurso.
117. O modo de integridade e o comportamento de saída de streaming são
     sintomas nomeáveis: pausar fora da área carregada, cair num mapa que ainda
     não chegou e descarregar regiões por pressão de memória ou por
     oportunismo são três comportamentos diferentes. Teste em aparelho folgado
     não substitui teste sob pressão de memória.
118. Com sinais diferidos, o handler corre no ponto de retoma seguinte e não
     dentro do disparo. O estado lê-se dentro do handler, a limpeza captura
     antes da destruição aquilo de que precisa, desligar descarta handlers
     pendentes e ligações de uma só vez usam-se quando só um disparo interessa.
119. Aviso de fila de DataStore e código de descarte são estados diferentes: o
     aviso ainda grava com atraso e nomeia a chave, o que separa chave quente
     de orçamento global excedido; os códigos 301 a 306 são gravação perdida.
     A resposta a uma fila cheia nunca é tentar outra vez de imediato.
120. A função de transformação de `UpdateAsync` é pura, não faz yield, pode
     correr mais do que uma vez e consome orçamento de leitura e de escrita.
     Efeitos como conceder, disparar remotes ou mudar estado acontecem depois
     de a chamada regressar, nunca dentro da transformação.
121. O fecho do servidor é uma fila com prazo total partilhado entre todos os
     callbacks de `BindToClose`. As gravações finais arrancam em paralelo, a
     telemetria é a primeira a ser descartada e o que não couber no prazo fica
     registado como perda conhecida.
122. Chaves em armazenamento normal têm versões de segurança com granularidade
     e expiração citadas pelas fontes, e a recuperação lê a versão ativa no
     instante do incidente e escreve-a de volta como versão nova. O
     armazenamento ordenado não tem versões, e omitir metadados numa escrita
     apaga os metadados anteriores.
123. Estado entre servidores em `MemoryStoreService` tem quotas da experiência
     inteira, prazo de vida declarado em cada escrita e, nas filas, tempo de
     invisibilidade dentro do qual o item processado é removido. Processar
     uma fila desenha-se para poder repetir sem duplicar efeitos.
124. O pré-carregamento conta resolvidos, sucessos e falhas sobre uma lista
     fixa de recursos essenciais, com o estado de obtenção de cada recurso. O
     tamanho da fila de pedidos flutua e nunca é denominador de percentagem, e
     espera terminada não é recurso carregado.
125. Eventos de `AnalyticsService` só saem do servidor de jogo publicado, são
     descartados em silêncio acima da taxa e agregam com atraso. Nomes são
     poucos, valores vão agrupados em intervalos e campos têm baixa
     cardinalidade, sem identificadores nem carimbos de tempo. Estes eventos
     não medem frames e não substituem os resumos próprios de desempenho.
126. Escrita de DataStore com erro pode ter acontecido sem resposta. Antes de
     repetir uma operação que soma ou concede, confirma-se o estado real com
     leitura sem cache; escrever o estado inteiro repete-se em segurança,
     incrementar sem confirmar duplica.
127. O custo de um caminho quente declara a conta multiplicativa completa:
     entidades vezes cadência vezes tamanho da lista verificada. Procura
     linear dentro desse caminho multiplica outra vez, e a troca por conjunto
     indexado decide-se por essa conta e pelo profiler.



### 1.14. Receção, chegada, reconstruções e falhas silenciosas (ciclo 18)

128. Mensagens entre servidores orçamentam-se pela receção total do tópico, e
     não apenas pelo envio de cada servidor, porque uma publicação para todos
     conta uma vez por recetor. O conteúdo leva o identificador do servidor de
     origem para o emissor ignorar o próprio eco, e o recetor trata repetições
     sem duplicar efeitos.
129. Teleporte aceite não é teleporte chegado. Cada jogador tem estado de
     pedido, de chegada confirmada no destino e de prazo esgotado, os campos
     de destino são mutuamente exclusivos e a separação por plataforma sem
     jogo cruzado regista-se como causa própria, e não como falha genérica.
130. Destaques reutilizáveis vivem criados e escondem-se ou recolorem-se por
     propriedades, porque acrescentar e retirar pode reconstruir geometria e
     criar picos. Objetos encaixados destacados e peças transparentes com
     destaque que não desenha contam-se na auditoria. Isto é matéria da
     Glow — Efeitos visuais; o Bug conta reconstruções.
131. Em remotes binários, comprimentos declarados pelo cliente verificam-se
     antes de alocar ou de ler, com tetos de pacote, de eventos e de
     referências e com orçamento de bytes por jogador. Cliente e servidor de
     esquemas incompatíveis recusam-se no arranque, em vez de descodificarem
     eventos trocados.
132. Grupos de colisão têm teto citado, registam-se uma única vez no arranque
     e a matriz completa fica escrita num só sítio. Gastar grupos por mapa ou
     por habilidade até esgotar o teto é dívida registada. Quem colide com
     quem continua a ser decisão do o diretor, com o Carlo — Movimentação.
133. Texto escrito por jogadores filtra-se uma vez na submissão, sem novas
     tentativas por cima das repetições internas do serviço, com o autor
     presente no servidor e com leitura adequada ao espectador. Falha de
     filtragem fecha sem mostrar o original, e método depreciado que devolve
     vazio nunca é lido como texto limpo.
134. Erros capturados nos limites dos sistemas trazem a pilha completa,
     capturada antes de se desfazer, e o contexto da operação. A limpeza de
     recursos corre sempre depois de uma falha protegida, antes de o erro
     voltar a ser lançado. Proteger sistemas inteiros para esconder erros
     continua proibido.
135. Nomes e imagens das classificações guardam-se em cache por identificador,
     obtêm-se em segundo plano sem bloquear o painel e só se escrevem se a
     moldura de destino ainda existir. Imagem ainda a gerar distingue-se de
     imagem falhada pelo sinal de prontidão devolvido pela consulta.
136. Concessão de distintivo que devolve falso sem erro tem causas nomeáveis:
     jogador ausente, posse anterior, distintivo desativado ou de outra
     experiência. Posse e ativação guardam-se em cache por sessão e a
     concessão tenta-se uma única vez por jogador e por distintivo, para a
     verificação não estrangular a concessão verdadeira.
137. O tradutor de cada jogador obtém-se uma vez, com falha protegida, e
     guarda-se em cache. Tradução automática só cobre a interface, chaves em
     falta caem em silêncio para o original e ficam registadas, e região por
     endereço de rede nunca decide sozinha idioma ou conteúdo.
138. Trabalhos externos e chamadas Open Cloud a partir do jogo partilham o
     orçamento de DataStore com os jogadores ao vivo, pelo que o seu ritmo é
     limitado com o orçamento da ronda reservado primeiro. Chaves de acesso
     vivem apenas como segredos guardados e chaves de dados evitam sequências
     que uma via de acesso não consegue ler.
139. Cada fonte de som regista qual dos dois sistemas a toca e onde a sua
     atenuação por distância está definida, porque as propriedades globais
     antigas não afetam o grafo de áudio novo e a escala global não alarga o
     alcance máximo audível. A escolha e a mistura continuam a ser do
     DJ — Som e música e do o diretor.

---

### 1.15. Personagem, aparência, entrada e observabilidade (ciclo 19)

140. Cada tipo de personagem declara se precisa da máquina de estados do
     `Humanoid`. Desligá-la retira forças, sensores de chão e de escadas,
     alterações automáticas de colisão e transições automáticas de estado,
     mas não retira eventos manuais, aparência, câmara nem entrada, por isso
     personagens decorativas não a pagam e bots que andam e saltam não a
     perdem sem um substituto provado. Isto é matéria do Bote — Bots e do
     Carlo — Movimentação; o Bug regista quem a tem ligada e porquê.
141. Mudanças automáticas de física de avatar são regressões possíveis sem
     diferença nossa. Massa que segue o colisor, peças do corpo não
     colidíveis em todas as transições, altura da anca uniforme e uma peça
     invisível de impacto opcional mudam ragdoll, toque, consultas e morte,
     por isso o gate por versão repete os testes de personagem mesmo quando
     a nossa versão não mexeu em movimento, e o uso do preset ou do colisor
     único fica registado por lugar. Datas e âmbito citados por fontes
     comunitárias confirmam-se nos documentos oficiais.
142. A aparência de cada personagem tem um único dono. Aplicar uma descrição
     guarda uma cópia em cache e supõe que nada mais muda a aparência entre
     aplicações; edições externas entre aplicações exigem a variante de
     reposição, e as variantes substituídas não entram em código novo.
     Misturar duas vias de escrita na mesma personagem é proibido como
     método, porque falha em silêncio e sem erro.
143. Roupa em camadas orçamenta-se por camadas, rig e soldadura. A soldadura
     automática exige rig de quinze peças e `Humanoid` ao mesmo tempo; fora
     disso, a soldadura manual documentada faz parte do modelo. Funcionalidade
     em beta que não pode ser publicada nunca sustenta uma versão, e o seu
     estado fica registado com a data em que foi confirmado.
144. Recortes de folhagem, de rede e de renda são opacos ou são custo
     declarado. O modo alfa da aparência de superfície decide o significado
     do canal alfa, e o recorte com a transparência da peça a zero desenha
     com oclusão de profundidade correta; os mapas são pré-processados e não
     se trocam por script em jogo, sendo a cor de tingimento a via viva.
     Isto é matéria do Jeff — Modelos e da Glow — Efeitos visuais; o Bug
     regista o modo alfa por modelo com recorte.
145. Cada efeito de partículas declara o seu modo de emissão e o seu destino
     quando a peça se move: emissão contínua, rajada por chamada ou flipbook
     de uma só passagem, partículas presas à peça ou com velocidade herdada
     ou deixadas onde nasceram, e limpeza imediata quando o efeito acaba. O
     tempo de vida conta-se contra o teto citado, confirmado nos documentos
     oficiais, porque um flipbook mais longo do que o teto toca acelerado.
146. Tweens têm semântica de interrupção escrita. Pausar mantém o progresso,
     cancelar repõe o progresso sem rebobinar o objeto e voltar a tocar
     gasta a duração inteira a partir da posição atual; dois tweens sobre a
     mesma propriedade do mesmo objeto disputam-na e o mais novo cancela o
     mais velho em silêncio, por isso cada propriedade animada tem um dono
     de cada vez e o ciclo infinito usa a contagem de repetições própria.
147. Força afina-se pela massa. Cada restrição de movimento declara a massa
     da montagem, a força máxima e as restrições com que pode lutar, porque
     força infinita em conflito produz tremor e uma peça ancorada não se move
     por restrição nenhuma. Plataformas que transportam jogadores têm
     velocidade física real, e não apenas posição animada. Isto é matéria do
     Carlo — Movimentação; o Bug regista massa, força e conflitos.
148. A altura de destruição de peças caídas e a gravidade do mundo são valores
     do lugar registados por versão, com a cota mais baixa de cada mapa ao
     lado. Detritos e corpos não simulam nem replicam numa queda sem fim, a
     posição de morte copia-se no momento da morte antes de o corpo afundar
     ou ser destruído, e mudar a gravidade muda os saltos definidos por
     potência, pelo que é decisão de sensação do o diretor e do Carlo —
     Movimentação, nunca uma otimização escondida.
149. Os controlos são uma tabela de ações, e não ouvintes espalhados. Cada
     ação declara entradas, prioridade, se consome a entrada ou a deixa
     passar e o que acontece no cancelamento, que não é o mesmo que largar:
     abrir janela, perder foco, desequipar ou desligar o comando cancela
     retenções. O dispositivo preferido observa-se continuamente, e o jogo
     bloqueia enquanto menu, caixa de texto ou seleção da interface está
     ativa. Isto é matéria do Carlo — Movimentação e da Diva — Interface.
150. Sessões reais filtráveis complementam as médias agregadas. Filtrar por
     versão do lugar, memória do dispositivo, taxa de frames mínima e
     eventos desencadeados e abrir os registos do cliente e do servidor da
     mesma sessão é o caminho para investigar uma sessão concreta e má; a
     taxa mínima de uma sessão não é os percentis de tempo de frame das
     nossas fichas, e a disponibilidade na conta confirma-se antes de se
     contar com a ferramenta.
151. A ausência de um erro no relatório de erros não prova limpeza, porque o
     relatório tem tetos citados de erros e de avisos únicos acompanhados,
     de erros novos por versão e de reposição periódica. O ruído repetido
     agrupa-se ou ignora-se por regra para o erro novo desta versão caber na
     lista, e os tetos citados confirmam-se nos documentos oficiais ou no
     Creator Hub antes de virarem regra do projeto.
152. A destruição tem dois lados e os dois se auditam. A definição de
     replicação de destruição decide se a cópia do cliente morre com a do
     servidor ou continua viva com as ligações ligadas, o evento de
     destruição é o momento da limpeza especializada e a rejeição de
     eliminações de personagem decide se um cliente pode apagar personagens
     de jogadores. Os valores gravados no lugar registam-se sem os alterar, e
     o comportamento atual por defeito confirma-se nos documentos oficiais,
     porque as fontes descrevem uma transição faseada.

### 1.16. Consultas, moderação, voz, foco, etiquetas, escala e acústica (ciclo 20)

153. Nenhuma consulta espacial ao vivo usa a opção de força bruta, que ignora
     as propriedades de colisão e de consulta e verifica todas as peças. Se
     uma consulta não encontra uma peça, corrige-se o `CanQuery` da peça ou o
     filtro da consulta, e não se liga a força bruta para compensar.
154. Expulsar não é banir. Banimento faz-se pela API oficial, com a
     propriedade de banimento ligada no Studio, âmbito declarado e
     desbloqueio pelo mesmo âmbito; lista caseira em armazenamento com
     mensagens entre servidores não nasce sem decisão registada. Isto é
     matéria do Nico — Lógica do jogo e decisão do o diretor.
155. Conversa por voz é definição da experiência com elegibilidade do
     jogador, modo espacial, por equipa ou não espacial e lista de acesso do
     microfone declarados, orçamentada por falantes simultâneos no pior caso.
     A escolha é do o diretor, com o DJ — Som e música; o Bug regista o custo.
156. Leitura ordenada em lote conta um pedido por chave, trata chaves
     ausentes como caso normal e confirma a presença antes de ler o valor.
     Lote não é gratuito e não substitui a cópia em cache das classificações.
157. Cada painel declara foco inicial, ordem de seleção e caminho de foco por
     direção quando o desenho não é óbvio, e o que acontece ao foco quando o
     objeto selecionado sai do ecrã, é escondido ou é destruído. Painel aberto
     sem foco declarado não está pronto para a PlayStation. Isto é matéria da
     Diva — Interface e do Carlo — Movimentação.
158. Registo próprio de mensagens assina o sinal de cada mensagem desde o
     arranque e guarda-se em registo circular com teto, cortado em blocos. O
     histórico pedido de uma só vez não é tomado como completo sem confirmação
     no servidor ao vivo, porque pode vir incompleto sem erro.
159. Sistemas por etiqueta ligam primeiro os sinais de chegada e de saída,
     percorrem depois o que já existe e guardam contra ligar a mesma instância
     duas vezes; ligar e desligar repetem-se em segurança quando o streaming
     faz a instância sair e voltar. Etiqueta posta no cliente nunca prova
     estado de jogo.
160. Escala de modelo por script é absoluta, faz-se à volta do pivô e deixa
     valores por corrigir à mão, como alcances de luz citados pelas fontes.
     Cada modelo escalado regista escala gravada, pivô e correções manuais.
     Isto é matéria do Jeff — Modelos; o Bug regista os números.
161. Modelação sólida em tempo de execução é assíncrona e cara: operações de
     geometria contam-se por ronda, fragmentos contam-se como objetos
     temporários com limite e limpeza e preservar ligações da peça substituída
     faz parte da operação. Muitas operações no mesmo frame são proibidas como
     método.
162. Subscrição é benefício revogável: o estado confirma-se no servidor ao
     entrar e em cada mudança de estado, o fim do pedido de compra prova só a
     tentativa e a revogação retira os benefícios concedidos. Isto é matéria
     do Dólar — Loja e monetização e decisão do o diretor.
163. Listar chaves é trabalho paginado com orçamento próprio de listagem,
     cursor e tamanho de página declarados, fora do caminho das gravações dos
     jogadores ao vivo. Apagar chave normal mantém versões recuperáveis;
     apagar entrada ordenada é definitivo.
164. Simulação acústica declara os três interruptores, global, emissor e
     ouvinte, as peças que bloqueiam som e os emissores simulados no pior
     caso, sabendo que a qualidade desce em aparelhos fracos. A escolha e a
     mistura continuam a ser do DJ — Som e música e do o diretor.


### 1.17. Codificação, conversa, vibração, áreas seguras e marcadores (ciclo 21)

165. Compressão, resumos e base sessenta e quatro sobre dados binários fazem-se
     pelo serviço de codificação da plataforma, e não por codificadores
     caseiros diferentes em cada sistema. Dados comprimidos vindos de um
     cliente só se descomprimem depois de perguntar o tamanho esperado e de
     recusar o desconhecido ou o que passar o teto declarado por canal,
     porque um pacote pequeno pode declarar um tamanho descomprimido enorme.
166. A conversa de texto entre jogadores faz-se por canais do serviço de
     conversa de texto, com decisão de entrega no servidor e formatação no
     cliente, e nenhum callback de conversa faz yield. Texto de jogador
     guardado volta a ser filtrado no momento de mostrar. Sistema caseiro de
     conversa por remotes não nasce sem decisão registada.
167. Vibração do comando pergunta primeiro o suporte do motor, declara
     intensidade, duração e desligamento, e protege o desligamento contra
     temporizadores antigos que cortariam uma vibração nova. A escolha dos
     momentos e das intensidades é do o diretor, com o Carlo — Movimentação; o
     Bug regista suporte, duração e desligamento. A via atual de comando
     confirma-se nos documentos oficiais antes de se escrever código.
168. Cada ecrã de interface declara a área segura a que obedece: botões e
     textos interativos na área que evita o núcleo e os recortes, painéis de
     ecrã inteiro na área que evita só os recortes, peças da linha da barra
     superior na área dessa linha e fundos decorativos sem área segura.
     Cálculos em píxeis do ecrã somam o desvio da área reservada. Isto é
     matéria da Diva — Interface; o Bug regista a declaração por ecrã.
169. Toda a ordenação que o jogador vê declara desempate para os iguais,
     porque a ordenação altera a lista original, exige comparador estrito e
     não promete estabilidade. Quando a lista original ainda é precisa,
     ordena-se uma cópia.
170. Eventos de análise declaram a sua semântica: funil de integração com
     passos sequenciais, funil recorrente com identificador de sessão por
     tentativa e economia com entrada ou saída, quantidade e saldo final.
     Registar só metade dos movimentos de moeda é proibido como método,
     porque o painel passa a mentir. Isto é matéria do Dólar — Loja e
     monetização e do Nico — Lógica do jogo; o Bug regista a declaração.
171. Campo de visão regista-se com ângulo, modo e proporção do ecrã, porque
     o ângulo é vertical e o modo decide o que fica constante entre televisão
     e telemóvel. Câmara comandada por script declara o foco que prioriza
     iluminação e detalhe. A escolha é do o diretor, com o Carlo — Movimentação.
172. Colocação exata de modelo faz-se pelo pivô, com posição e orientação
     declaradas. A via antiga de mover para uma posição, que pode levantar o
     modelo obstruído e não preserva a rotação, só se usa onde esse
     levantamento for o comportamento pretendido e declarado. Isto é matéria
     do Jeff — Modelos e do Carlo — Movimentação.
173. O grafo de dependências dos módulos não tem ciclos: o que dois módulos
     partilham vive num terceiro módulo que não pede nenhum deles, ou a
     dependência é entregue de fora na inicialização. Pedir o outro módulo
     dentro da função que o usa é remendo temporário declarado, porque
     esconde a dependência.
174. Limites de texto para o jogador ver contam-se e cortam-se por grafemas,
     e não por bytes nem por pontos de código, e texto inválido recusa-se
     antes de contar. Cada limite declara a sua unidade.
175. O orçamento de partículas soma a emissão contínua e as rajadas pedidas
     por código, que nascem de uma só vez mesmo com o emissor desligado,
     com a quantidade de cada rajada e quantas podem coincidir no pior caso.
     Desligar pára as novas e deixa as vivas acabarem; limpar apaga as vivas.
     Isto é matéria da Glow — Efeitos visuais; o Bug conta as rajadas.
176. Marcadores de animação são o relógio da apresentação: passos, sons,
     rajadas e tremores nascem no marcador, em qualquer velocidade de
     reprodução, e nenhum marcador concede acerto, dano ou recompensa sem
     validação no servidor. Nome de marcador e republicação da animação
     fazem parte da verificação. Isto é matéria do Carlo — Movimentação, da
     Glow — Efeitos visuais e do DJ — Som e música.
177. Notificações da experiência só se pedem a quem a plataforma deixa
     convidar a aderir, só chegam a quem aderiu, têm teto diário declarado e
     entrega não garantida, e os dados de abertura validam-se no servidor
     antes de qualquer recompensa. A decisão é do o diretor, com o Dólar — Loja
     e monetização e o Nico — Lógica do jogo.
178. Chamadas à interface do núcleo da plataforma fazem-se no cliente, com o
     nome exato, repetidas um número limitado de vezes em chamada protegida
     até o nome registar, com comportamento declarado quando nunca regista.
     Isto é matéria da Diva — Interface; o Bug regista nomes e limites.



### 1.18. Versões pendentes, módulos, entradas tardias e contratos silenciosos (ciclo 22)

179. Funcionalidade listada nas notas de versão não é funcionalidade ativa.
     Cada desenho que dependa de uma funcionalidade nova regista o estado
     citado, pendente, beta ou ativo, e a data da confirmação, porque código
     incluído numa versão pode só ser ligado mais tarde e só para parte dos
     aparelhos. Construir sobre estado pendente sem decisão expressa é
     proibido como método.
180. Alcunhas de pedido de módulos por texto têm âmbito declarado e
     configuração única e próxima, e só se adotam depois de confirmar que as
     ferramentas de auditoria e de gate da equipa reconhecem a forma nova.
     Converter pedidos que já funcionam, todos de uma vez e sem essa
     verificação, é mudança fora de âmbito.
181. Sintaxe de beta de Studio não entra em código publicado. Exportações de
     módulo ficam congeladas depois do carregamento e pedidos circulares com
     exportação continuam a ser exceção condicionada, pelo que os ciclos
     partem-se por módulo partilhado ou dependência entregue de fora até a
     funcionalidade sair de beta e ser confirmada nos documentos oficiais.
182. Impedir a incorporação de uma função é instrumento estreito de medição
     e de diagnóstico, com desempenho medido antes e depois, e nunca uma
     otimização espalhada por todo o código. Erro que só aparece compilado
     regista-se como hipótese de compilação antes de se reescrever a lógica.
183. Chegadas tardias e entradas que contornam o lobby têm verificações no
     servidor de destino. Nível, equipa, acesso e estado da ronda confirmam-se
     onde o jogador chega, com a origem da chegada registada, porque dados de
     teleporte e verificações do lobby podem simplesmente não existir nessa
     via. Inscrever um lugar numa via nova de entrada é decisão do o diretor.
184. O tipo de projeção da câmara regista-se com o ângulo, o modo e a
     proporção do ecrã. Projeção ortográfica em beta de Studio não sustenta
     uma versão publicável, e contas de ecrã para mundo declaram a projeção
     para que foram afinadas. A escolha continua a ser do o diretor, com o
     Carlo — Movimentação.
185. Anúncio com recompensa verifica disponibilidade e inelegibilidade antes
     de mostrar o botão, mostra-se por pedido do servidor e concede-se como
     produto de programador pelo caminho normal de recibos, sem recompensa
     aleatória. Conceder a partir do cliente é proibido como método. A
     decisão é do o diretor, com o Dólar — Loja e monetização.
186. Variante de material é ligação pelo nome com material base coincidente,
     registada por mapa com nome, material base e alcance de qualquer
     substituição global, que alcança todas as peças desse material e o
     terreno. Renomear uma variante obriga a reaplicar e a reverificar, e um
     modelo partilhado só entra com a variante presente no lugar. Isto é
     matéria do Jeff — Modelos; o Bug regista nomes e substituições.
187. Recurso carregado em tempo de execução carrega-se só no servidor, a
     partir de lista de identificadores aprovados, com falha protegida,
     inspeção dos scripts incluídos antes de entrar no mundo e versão fixada
     quando a revisão importa. Identificador vindo do cliente nunca é
     carregado como veio.
188. Cada caixa de texto declara o que conta como submissão, se o texto limpa
     ao ganhar foco e o comportamento com o teclado no ecrã. Perder o foco
     não é submeter, e capturar o foco por código não pode apagar o que o
     jogador escreveu. Isto é matéria da Diva — Interface; o Bug regista a
     declaração por caixa.
189. Equipas da plataforma têm contrato de cores único: cor diferente por
     equipa, neutralidade declarada em cada nascimento e efeito declarado da
     troca de equipa sobre a personagem existente, que não se move sozinha.
     Papéis de ronda são decisão do o diretor, com o Nico — Lógica do jogo.
190. Tabela codificada em JSON tem forma única declarada, só lista ou só
     objeto, com a volta completa testada antes de gravar, porque tabela
     mista perde as chaves de texto em silêncio e tabela vazia codifica como
     lista. Resposta de rede rejeita-se pelo estado antes de descodificar o
     corpo, e descodificação de texto não confiável faz-se protegida.
191. Dados da própria plataforma obtêm-se pelas chamadas do motor, nunca por
     pedidos HTTP a domínios da plataforma, que são recusados seja qual for a
     definição ligada. Cada consulta regista cache, prazo de validade e
     comportamento em falha, e papel mais alto numa comunidade não responde
     se o jogador tem um papel concreto.
192. Cada sistema com aleatoriedade consequente tem gerador próprio e
     independente, com semente registada quando o resultado precisa de ser
     reproduzido. Fluxo cosmético não consome números do fluxo de sorteio, e
     mudar a semente global partilhada é proibido como método.



### 1.19. Interação, ambiente, terreno, acessibilidade e entrada preferida (ciclo 23)

193. Interações de proximidade validam-se no servidor como se fossem remotes.
     A distância máxima, a linha de vista a partir da câmara e o modo de
     exclusividade decidem apenas o que o cliente mostra, e o evento de
     ativação é um pedido, e não uma prova de posição, de tempo de espera ou
     de número de tentativas. Cada ação com consequência confirma, no
     servidor, o jogador vivo, a distância com folga declarada, o estado, a
     permissão e um tempo de espera entre ativações, com um único tratador
     central em vez de um script por interação. Isto é matéria do Nico —
     Lógica do jogo; o Bug conta interações por mapa, exclusividade e
     ativações aceites e recusadas.
194. Efeitos de pós-processamento contam-se como passagens de ecrã inteiro.
     Brilho, desfocagem, correção de cor, profundidade de campo, raios de sol
     e graduação de cor aplicam-se à imagem inteira depois do desenho, vivem
     na iluminação quando são para todos e na câmara quando são só para um
     jogador, e cada um declara dono, âmbito, intensidade e o nível de
     qualidade em que desaparece. Um efeito que não aparece no editor pode
     estar apenas escondido pelo nível de qualidade de edição, e isso não
     prova nada sobre o cliente real. Isto é matéria da Glow — Efeitos
     visuais; o Bug regista quantos efeitos estão ativos ao mesmo tempo no
     pior caso.
195. Atmosfera, céu e nuvens inventariam-se como objetos únicos com
     dependências declaradas. A densidade esconde o que está longe, o
     deslocamento decide como o horizonte se mistura com o céu, o brilho à
     volta do sol só aparece com névoa acima de zero e a cor de afastamento
     só aparece com névoa e brilho acima de zero, enquanto o céu guarda sol,
     lua e estrelas e a camada de nuvens vive dentro do terreno com
     cobertura, densidade, cor e interruptor próprios. A distância a que um
     jogador vê quem o persegue é decisão registada, e não efeito colateral
     da densidade. Isto é matéria da Glow — Efeitos visuais; o Bug regista
     valores e distância de leitura resultante.
196. Terreno conta-se em voxels, regiões e chamadas de escrita. Cada voxel
     tem material e ocupação entre zero e um, as formas simples substituem o
     que estiver dentro do volume, as regiões de escrita alinham-se à grelha
     com matrizes do tamanho exato, a água só preenche células vazias sem
     apagar terreno sólido e preencher com ar é a forma de escavar. Geração
     por código declara semente, região, teto de voxels por chamada
     confirmado nos documentos oficiais e pausas entre bocados, para a
     escrita não se concentrar num único frame. Isto é matéria do Jeff —
     Modelos; o Bug regista voxels por mapa e escritas por ronda.
197. Aparências de superfície contam-se em mapas e em memória de textura.
     Cor com opacidade, relevo sem triângulos novos, rugosidade, metalidade
     e máscara de emissão são mapas separados, e cada malha declara quantos
     usa e de que tamanho, porque mapas grandes em objetos repetidos
     multiplicam a memória. Superfícies repetidas preferem um material
     partilhado contável uma vez, e a maior parte destas propriedades não se
     muda por script durante o jogo, pelo que trocar mapas a meio da ronda
     não é um plano. Isto é matéria do Jeff — Modelos e da Icon — Imagem; o
     Bug regista mapas, tamanhos e memória por mapa.
198. Cinemática inversa e cabeças dinâmicas contam-se por personagem. Cada
     cadeia declara tipo de resolução, raiz, extremidade, alvo, peso, tempo
     de suavização, polo e prioridade, e o pior caso soma jogadores e bots
     ao mesmo tempo. Expressões faciais mantêm-se como animação, e não como
     escrita direta de propriedades, até medição própria confirmar o
     comportamento citado pelas fontes. Isto é matéria do Carlo —
     Movimentação; o Bug regista cadeias, pesos, prioridades e a origem de
     cada expressão.
199. Malhas e imagens editáveis têm orçamento próprio de memória do cliente.
     São objetos, e não instâncias, não replicam, só aparecem quando uma
     propriedade de conteúdo aponta para eles, exigem a definição da
     experiência que permite estas interfaces e só carregam recursos do dono
     da experiência ou partilhados com ele. A criação verifica sempre o
     valor devolvido, porque orçamento esgotado devolve valor em falta em
     vez de lançar erro, e destruir liberta a memória de imediato. Conteúdo
     que nunca muda é recurso publicado, e não ocupante do orçamento
     editável.
200. Ausência é um estado declarado, e não um jogador parado sem dono. O
     sinal de inatividade dispara no cliente e repete-se enquanto a
     inatividade durar, por isso o relatório envia-se uma vez por mudança de
     estado, e o limite próprio do jogo, quando existir, fica escrito abaixo
     do desligamento que a plataforma faz por si. Zona de ausência, marca
     visível e recompensa de ausência são decisões do o diretor, com o Nico —
     Lógica do jogo; o Bug regista disparos, relatórios e desligamentos por
     inatividade.
201. Cada reinício diário declara a sua forma antes de existir. Janela
     rolante de vinte e quatro horas depois do resgate anterior e dia de
     calendário em tempo universal são regras diferentes que os jogadores
     sentem de maneira diferente, e a tolerância antes de uma sequência
     quebrar faz parte da declaração. Quem decide é o relógio do servidor,
     dentro da escrita que lê o valor mais recente, e a contagem decrescente
     do cliente calcula-se a partir do instante final enviado pelo servidor.
     Isto é matéria do Nico — Lógica do jogo e do Dólar — Loja e
     monetização; o Bug regista forma, tolerância e resgates recusados.
202. Cada ecrã verifica-se nas preferências de acessibilidade do jogador.
     Movimento reduzido troca deslocamentos por desvanecimentos e cor, a
     transparência preferida torna véus decorativos mais opacos quando o
     jogador assim o pede e o tamanho de texto preferido multiplica a escala
     do texto, pelo que a verificação inclui movimento reduzido ligado,
     transparência preferida aplicada e o maior tamanho de texto. Estado
     importante nunca se comunica só pela cor: raridade, equipa e perigo
     também levam palavra, ícone ou forma. Isto é matéria da Diva —
     Interface; o Bug regista as três preferências em cada verificação.
203. Retratos de jogadores pedem-se uma vez e guardam-se em cache. Cada
     pedido declara tipo de enquadramento e tamanho de entre os suportados,
     verifica o sinal de a imagem estar pronta e mostra imagem de espera
     enquanto não está, e a cópia guardada tem prazo de validade. Pedir o
     tamanho maior para mostrar pequeno é memória e rede desperdiçadas, e
     painel que pede dezenas de retratos cada vez que abre é custo contado.
     Isto é matéria da Diva — Interface; o Bug conta pedidos, tamanhos e
     idade da cópia mostrada.
204. Segredos de serviços externos vivem só no cofre de segredos da
     experiência. O valor secreto lê-se no servidor e entra em cabeçalhos e
     em endereços com prefixo e sufixo sem revelar o texto simples ao código,
     não vai no corpo do pedido e, ao ser impresso, mostra apenas o nome.
     Chave que já tenha vivido num script, em armazenamento ou em dados
     guardados revoga-se e substitui-se, porque apagar a linha não apaga as
     cópias do lugar, dos modelos partilhados nem das versões antigas.
205. A tradução automática já corre sobre a interface e controla-se por
     elemento. Traduções manuais vencem sempre, a tradução automática da
     experiência liga-se por língua e a definição do jogador continua a atuar
     mesmo quando a experiência desliga a sua, pelo que nomes próprios,
     códigos, chances e termos de jogo se protegem com tradução manual ou
     com a propriedade que retira o elemento da localização automática.
     Texto fora da interface traduz-se por código, com tradutor guardado em
     cache, e cada texto dinâmico declara qual das duas vias usa. Isto é
     matéria da Diva — Interface; o Bug regista elementos protegidos e
     textos dinâmicos por código.
206. Os controlos mostrados escolhem-se pela entrada preferida do jogador.
     A entrada preferida segue o aparelho principal e avisa quando muda, e
     é ela que decide botões de toque, indicações e símbolos, e não a
     capacidade de toque lida uma única vez nem o último tipo de entrada,
     que muda a cada toque perdido. O símbolo de cada botão pede-se à
     plataforma pelo código da tecla, em texto ou em imagem, e nunca se
     escreve à mão o nome de um comando de outra consola. Isto é matéria do
     Carlo — Movimentação e da Diva — Interface; o Bug regista a entrada
     preferida em cada medição e as trocas durante a sessão.

### 1.20. Transparência local, testes, ferramentas, escala, listas e núcleo (ciclo 24)

207. Transparência só para um jogador faz-se pelo modificador local da peça,
     que não replica e não altera colisão, toque nem consultas. Cada uso
     declara dono, valor e momento de reposição a zero, e a transparência
     replicada nunca é usada para esconder um objeto só de um cliente. Isto
     é matéria da Glow — Efeitos visuais e do Carlo — Movimentação; o Bug
     regista usos por sistema e reposições em falta.
208. Testes com o motor real correm no serviço de testes do Studio, apenas
     nos contextos em que ele está ativo, com conjuntos e testes nomeados,
     verificação que continua separada de exigência que pára o teste e
     estado final lido por inteiro. Ausência de testes nunca é sucesso, e
     teste do Studio nunca é prova de jogabilidade na PlayStation nem no
     telemóvel.
209. Ferramenta do Studio que altera o lugar abre um registo de alterações
     antes de mexer, fecha o registo no sucesso e cancela o registo no erro,
     tratando a recusa de abertura quando outro registo já está aberto. Sem
     registo, o comando de anular salta a alteração da ferramenta. Este
     serviço é só do editor e nunca entra em código do jogo publicado.
210. Ferramenta equipável declara o ciclo completo: mochila ou personagem,
     pega como filha direta não ancorada ou ausência declarada de pega, se
     pode ser largada, se a ativação é manual, quem desliga o estado ativado
     e que validação o servidor faz antes da consequência. Ativação lida no
     cliente nunca concede nada por si só. Isto é matéria do Nico — Lógica
     do jogo e do Carlo — Movimentação.
211. Escala de personagem declara os valores de escala do humanoide, se a
     escala automática está ligada e a altura da anca lida conforme o tipo
     de rig. Tamanho é decisão de justiça, de colisão e de câmara, e bots e
     jogadores só têm tamanhos diferentes se essa diferença for decidida e
     registada. Isto é matéria do Carlo — Movimentação e do Bote — Bots.
212. Lista com deslocamento declara eixo, tela automática a partir do
     tamanho real do conteúdo, comportamento elástico e ordem de disposição
     das células. Tamanho de tela por defeito sem declaração é proibido como
     método, porque cria espaço vazio ou corta itens. Isto é matéria da
     Diva — Interface; o Bug regista itens visíveis no pior caso.
213. Cada ecrã declara o que é fração do contentor, o que é píxel fixo, onde
     está o ponto de âncora e que restrições de proporção, de tamanho e de
     texto seguram o desenho entre telemóvel e televisão. Painel centrado
     exige âncora ao centro e posição ao centro ao mesmo tempo. Isto é
     matéria da Diva — Interface e da Icon — Imagem.
214. Sequências de cor, de tamanho e de transparência lêem-se inteiras, do
     nascimento à morte do efeito, e o orçamento calcula-se pelo maior
     tamanho que a sequência e o seu envelope permitem. Desvanecimento
     declara-se nos pontos da sequência. Isto é matéria da Glow — Efeitos
     visuais; o Bug regista pontos, envelope e tamanho máximo por efeito.
215. Modos de câmara e de movimento inventariam-se por aparelho, com valores
     por defeito do contentor de arranque, valores vivos de cada jogador,
     escolha do utilizador declarada e distâncias mínima e máxima de zoom.
     Valor que só o servidor define nunca é escrito a partir de script local
     à espera de efeito. A escolha é do o diretor, com o Carlo — Movimentação.
216. Restrição mecânica escolhe-se pelo comportamento: soldadura rígida entre
     peças, dobradiça livre, motor ou servo com limites de ângulo, mola com
     comprimento de repouso, rigidez e amortecimento, corda que só limita a
     distância máxima, haste que mantém a distância exata e deslizante com
     ou sem rotação. Eixo, limites e força declaram-se, e restrição em peça
     ancorada não é mecanismo. Isto é matéria do Carlo — Movimentação e do
     Jeff — Modelos.
217. Som antigo posicional declara o pai, a distância onde o volume começa a
     descer, a distância onde deixa de se ouvir e a curva dessa descida, e
     som que toca ao ser removido declara essa marca. Propriedades antigas
     substituídas não se escrevem em trabalho novo. A escolha e a mistura
     continuam a ser do DJ — Som e música e do o diretor.
218. Locais de nascimento inventariam-se com ativo ou inativo, neutralidade
     ou cor de equipa, mudança de equipa por toque e duração da proteção
     inicial, com duração zero a impedir a proteção. Destino de renascimento
     vive no mundo e é neutro ou da cor da equipa, esconder o efeito da
     proteção não a remove e escrita direta na vida não é travada por ela.
     Isto é matéria do Nico — Lógica do jogo.
219. Fecho da janela de compra e concessão confirmada são estados separados.
     O sinal de fecho liberta a guarda da janela e atualiza o botão; quem
     concede é o recibo tratado no servidor, e o aspeto definitivo de posse
     só muda com a concessão confirmada. Isto é matéria do Dólar — Loja e
     monetização.
220. Convite social verifica primeiro se o jogador pode enviar convites,
     mostra o estado de recusa quando a privacidade recusa e só depois abre
     a janela de convite. Grupo simulado no Studio prova lógica do servidor
     e nunca prova convite real nem viagem entre servidores. A decisão de
     ter convites é do o diretor, com o Nico — Lógica do jogo.
221. Elementos da interface do núcleo, navegação por comando e controlos
     táteis são três interruptores diferentes, e cada ecrã declara quais
     mexe e quando os repõe. Esconder um elemento não pára o foco por
     comando, e esconder os controlos táteis exige alternativa de movimento
     no telemóvel. Isto é matéria da Diva — Interface e do Carlo —
     Movimentação.

### 1.21. Comunicação interna, assentos, treliças, páginas, movimento e lugares (ciclo 25)

222. Comunicação interna declara o lado: evento ligável anuncia sem resposta
     e sem memória, função ligável pede resposta a um único tratador e quem
     invoca espera por ele, e nenhum dos dois atravessa a fronteira entre
     servidor e cliente. Atravessar a fronteira é trabalho de remote
     validado no servidor. Isto é matéria do Nico — Lógica do jogo.

223. Assento e assento de veículo declaram ocupante, entrada contínua de
     aceleração e de direção, controlador próprio quando o veículo é de
     restrições, dono de rede e limite de veículos vivos por jogador.
     Propriedades inteiras antigas não entram em código novo e roda que roda
     ou que vira nunca é soldada ao chassis. Isto é matéria do Carlo —
     Movimentação e do Jeff — Modelos.

224. Treliças inventariam-se por mapa como vias de subida, com dimensões
     dentro dos limites da peça, estilo de suportes, entrada, saída e
     alternativa para bots declaradas. Treliça decorativa que os jogadores
     escalam é uma via de fuga contada, e não decoração. Isto é matéria do
     Jeff — Modelos e do Bote — Bots.

225. Interface com páginas tem uma única fonte de verdade para a página
     atual, com animação, circulação e sinais de entrada, de saída e de
     paragem declarados. Página escondida não atualiza valores por frame e o
     foco de comando segue a página ativa. Isto é matéria da Diva —
     Interface.

226. Restrição de movimento escolhe-se pelo comportamento: velocidade
     linear, alinhamento de posição, alinhamento de orientação, velocidade
     angular, força vetorial ou força em linha, sempre com ponto de ligação,
     força ou binário máximos realistas, velocidade máxima, resposta,
     rigidez e força de reação declarados. Força máxima infinita em peça
     leve é proibida como método. Isto é matéria do Carlo — Movimentação.

227. Animação declara prioridade definida pelo código que a carrega, peso de
     mistura, velocidade proporcional à velocidade real e marcadores para
     instantes exatos. Trilha em ciclo tem dono que a pára, duração só se lê
     depois de carregar e prioridade herdada de pacote nunca é assumida.
     Isto é matéria do Carlo — Movimentação.

228. Lugar, universo e servidor em execução nomeiam-se sem confusão em cada
     registo: o lugar principal é a entrada, os outros lugares alcançam-se
     por teleporte, lugares do mesmo universo partilham armazenamentos e
     permissões e cada lugar publicado e visível é uma versão própria para
     verificar. A decisão de separar lugares é do o diretor, com o o outro criador —
     Publicação.

229. Expressão corporal declara posse verificada no servidor, tempo de
     espera entre pedidos, ciclo ou disparo único e regra de paragem ao
     mover ou ao usar outra ação. Esconder o botão na roda nunca é a
     verificação de posse. A decisão é do o diretor, com o Dólar — Loja e
     monetização e o Carlo — Movimentação.

230. Cargo de grupo consulta-se no servidor uma vez por sessão, guarda-se em
     cache com prazo de validade e distingue cargo mais alto de cargo
     específico. Falha de consulta é ausência de benefício, nunca benefício
     concedido. Isto é matéria do Nico — Lógica do jogo.

231. Controlos organizam-se em contextos de entrada com prioridade e consumo
     declarados, que ligam e desligam esquemas inteiros entre jogo, menu e
     veículo. Ação antiga desliga-se pelo nome ao deixar de se aplicar e
     botão tátil tem um único dono. Isto é matéria do Carlo — Movimentação e
     da Diva — Interface.

232. Cada relógio declara a sua pergunta: duração de função mede-se com
     relógio monotónico, instante partilhado usa o tempo do servidor da
     plataforma e data real usa tempo universal no servidor. Relógio do
     aparelho do cliente nunca decide recompensa, reinício nem contagem
     partilhada.

233. Erro de lógica isola-se no Studio por ponto de paragem, com condição
     quando o erro é raro, vigilância dos valores vivos e pilha de chamadas
     registada, antes de se encher o código de mensagens de depuração.
     Mensagem de depuração que fica em produção é contada e limitada como
     qualquer registo. O depurador nunca prova o cliente real.

234. Servidor privado declara se está ligado, se é gratuito ou mensal, quem
     é o dono e como se distingue de servidor normal e de servidor reservado
     em código. Mudar o preço é uma decisão com consequência sobre todas as
     subscrições e nunca um ajuste casual. A decisão é do o diretor, com o
     Dólar — Loja e monetização.

235. Anúncio dentro do jogo declara elegibilidade verificada, formato de
     painel de imagem, de painel de vídeo ou de portal, sítio, custo de
     desenho e efeito sobre a leitura do jogo. Portal que teleporta para
     fora da ronda nunca fica perto de nascimento nem de percurso sem
     decisão do o diretor. Isto é matéria do Dólar — Loja e monetização.

236. Editor de avatar dentro do jogo declara permissão de leitura do
     inventário, resultado de cada pedido de guardar e posse de cada item,
     separados da pré-visualização aplicada à personagem. Aspeto vestido não
     é aspeto guardado nem item possuído. Isto é matéria da Diva — Interface
     e do Dólar — Loja e monetização.

### 1.22. Entrada perdoada, comando, luzes, recursos, rascunhos e orientação (ciclo 26)

237. Pressão de ação tem janela de graça declarada dos dois lados: uma
     janela curta depois de sair do chão ainda aceita o salto e uma janela
     curta antes de aterrar guarda a pressão e executa-a ao tocar, e cada
     janela consome-se ao ser usada. Valores citados por fontes são pontos
     de partida a afinar no teste ao vivo. Isto é matéria do Carlo —
     Movimentação; o Bug conta pressões guardadas, executadas e expiradas.

238. Entrada analógica do comando declara zona morta interior, zona morta
     exterior e curva de resposta, medidas no comando concreto em repouso
     e em inclinação total. A zona certa é a mais pequena que pára a deriva
     sem matar correções pequenas, e deriva do comando não se diagnostica
     como lag. Isto é matéria do Carlo — Movimentação e da Diva —
     Interface.

239. Luz local escolhe-se pela forma da fonte: pontual em todas as
     direções, foco em cone com ângulo e face, superfície a partir de uma
     face. Alcance, ângulo e sombras declaram-se por luz, e sombra só onde
     a sombra é leitura de jogo. Isto é matéria da Glow — Efeitos visuais e
     do Jeff — Modelos; o Bug conta luzes por tipo no pior caso.

240. Recurso essencial tem estado de obtenção registado por recurso, com
     identificador, dono e causa de falha distinguida entre identificador
     mal construído, tipo errado, recurso retirado e moderação pendente.
     Ecrã completo com ícones mortos não é ecrã completo. Isto é matéria da
     Icon — Imagem, do DJ — Som e música e do Jeff — Modelos.

241. Ícones pequenos partilham folha de imagem com retângulo e margens
     declarados por ícone, e painel com bordas usa imagem em nove fatias
     com cantos fixos e centro que estica. Tamanho da folha e sangramento
     entre vizinhos contam-se antes de entrar. Isto é matéria da Icon —
     Imagem e da Diva — Interface.

242. Rascunho de script em edição colaborativa tem dono de cada vez,
     confirma-se em bocados pequenos e nomeados e distingue-se de guardar
     na nuvem e de publicar para os jogadores. Rascunho nunca confirmado
     não é entrega. Isto é matéria do Lança — Publicação; o Bug regista
     rascunhos abertos, confirmados e descartados.

243. Interruptor de funcionalidade declara tipo, dono, valor seguro por
     defeito escrito no código, caminho antigo testado e data de remoção.
     Desligar não desfaz dados gravados nem substitui o rollback quando o
     o diretor não consegue entrar. Isto é matéria do Nico — Lógica do jogo e
     do Lança — Publicação.

244. Definições de segurança da experiência inventariam-se uma a uma:
     pedidos HTTP para fora, acesso do Studio aos serviços de dados e
     código carregado de texto são portas diferentes, cada uma com dono e
     necessidade declarados, e nenhuma torna um script desconhecido seguro.
     Isto é matéria do Nico — Lógica do jogo e do Lança — Publicação.

245. Regressão entre versão boa e versão má conhecidas procura-se por
     eliminação binária, com o mesmo teste reproduzível e veredicto
     registado em cada passo, até sobrar a primeira versão má. Veredicto
     errado a meio invalida a procura e repete-se o passo. Isto é matéria
     do Bug — Desempenho, lag e erros e do Lança — Publicação.

246. Efeito com clarões declara clarões por segundo, área e vermelho
     saturado dentro do limite de segurança de referência, e som com
     consequência tem equivalente visível em legenda ou ícone. Isto é
     matéria da Glow — Efeitos visuais, do DJ — Som e música e da Diva —
     Interface; o Bug conta clarões e sons legendados.

247. Caminho de bot declara o corpo que o vai andar: raio, altura,
     capacidade de saltar e de escalar por tipo de bot, estado do cálculo
     confirmado antes dos pontos, ação de cada ponto e bloqueio tratado só
     quando está à frente. Isto é matéria do Bote — Bots; o Bug conta
     parâmetros, estados e bloqueios.

248. Queda de ligação é um terceiro estado entre ligado e ido, com janela
     de graça declarada, estado da ronda guardado no servidor com prazo,
     regresso do mesmo jogador e recompensas idempotentes. Na Roblox não
     se promete o mesmo corpo nem o mesmo lugar no servidor. A duração e o
     efeito da saída voluntária são decisões do o diretor, com o Nico —
     Lógica do jogo.

249. Chave de API declara aplicação, sistemas, operações e experiências
     mínimas, restrição de endereços quando o endereço é fixo e data de
     expiração quando o uso é curto, com uma chave separada por aplicação.
     O Bug regista âmbitos e expirações, nunca valores. Isto é matéria do
     Lança — Publicação.

250. Sons do mesmo papel nivelam-se pelo volume percebido medido, com
     teto de pico contra distorção, leitura do momento mais alto para sons
     curtos e leitura integrada para música e ambientes, e os grupos
     equilibram-se depois na mistura. Valores alvo confirmam-se a ouvir
     nos aparelhos do o diretor. Isto é matéria do DJ — Som e música.

251. Mapa orienta sem setas: nascimento virado para o caminho, marco alto
     e distinto visível ao longe, luz e contraste como linguagem e cada
     mecânica ensinada em segurança antes de ser testada e variada. Isto é
     matéria do Jeff — Modelos, da Diva — Interface e do Nico — Lógica do
     jogo; o Bug regista onde os jogadores param e se perdem.

### 1.23. Salto, passada, perceção, amostragem, experiências e mapas de calor (ciclo 27)

252. Salto declara três mecanismos separados: altura conforme o tempo de
     pressão do botão, suspensão breve perto do ponto mais alto e descida
     com peso próprio, afinados por altura alcançada e por tempo até ao
     ponto mais alto. Toque curto, pressão longa, tempo total no ar e
     regresso ao chão registam-se separados. Isto é matéria do Carlo —
     Movimentação; o Bug regista os quatro números e nenhum valor de fonte
     externa vira constante sem prova ao vivo do o diretor.
253. Cada animação de locomoção declara a sua velocidade natural, medida
     pelo deslocamento do pé apoiado durante o contacto, e a velocidade de
     reprodução acompanha a razão entre a velocidade real do corpo e essa
     velocidade natural. Deslize do pé apoiado mede-se durante todo o
     contacto, e não apenas no início e no fim do ciclo. Isto é matéria do
     Carlo — Movimentação; o Bug regista velocidade natural, razão aplicada
     e deslize medido.
254. Abanão de câmara guarda uma única intensidade limitada entre zero e
     um, soma parcelas por acontecimento, desce em tempo real e aplica
     deslocamento proporcional ao quadrado dessa intensidade, amostrado com
     ruído suave. Quem aplica o abanão aplica apenas a diferença entre o
     valor novo e o valor anterior, para não apagar deslocamentos de outros
     sistemas, e existe sempre forma de o jogador reduzir ou desligar o
     movimento da câmara. Isto é matéria da Glow — Efeitos visuais e do
     Carlo — Movimentação; o Bug conta intensidade máxima e tempo até zero.
255. Pausa de impacto é efeito local de leitura, com duração por tipo de
     acontecimento, teto máximo e regra de ficar com a maior pausa pedida
     em vez de somar pausas simultâneas. Nunca para o servidor, nunca para
     a simulação dos outros jogadores e nunca congela a leitura das
     entradas. Sem decisão expressa do o diretor, nenhuma pausa destas entra
     no jogo. O Bug regista duração pedida, duração aplicada e entradas
     guardadas durante a pausa.
256. Conhecimento de bot é separado da verdade do mundo: cada bot decide a
     partir do que observou dentro de alcance, cone de visão e linha sem
     parede, guarda última posição observada com tempo decorrido e certeza
     decrescente, e declara tempo de reação antes de responder. Dificuldade
     afina-se por alcance, cone, memória e reação, e não apenas por
     velocidade. Isto é matéria do Bote — Bots; o Bug conta recusas por
     alcance, por cone e por parede.
257. Cintilação de textura à distância diagnostica-se como amostragem:
     resolução da textura, tamanho típico no ecrã e inclinação da superfície
     registam-se antes de qualquer mudança, porque aumentar resolução não
     corrige amostragem e amostras extra em superfícies inclinadas custam
     tempo e largura de banda. O que a plataforma faz sozinha confirma-se
     nos documentos oficiais. Isto é matéria do Jeff — Modelos e da Icon —
     Imagem; o Bug regista os sítios onde a cintilação foi vista.
258. Nenhum estado importante do jogo é comunicado apenas pela cor: quem
     está marcado, quem apanha, perigo e segurança levam pelo menos um
     segundo canal, como forma, ícone, padrão, posição ou movimento, e o
     teste em tons de cinzento faz parte da verificação. Trocar a paleta sem
     acrescentar canal não resolve. Isto é matéria da Diva — Interface, da
     Glow — Efeitos visuais e da Icon — Imagem; o Bug regista canais por
     estado e resultado do teste.
259. Experiência com grupos declara antes de começar hipótese, métrica
     principal, tamanho da amostra, duração, regra de paragem e regra de
     decisão. Verificar se a experiência está a correr não é olhar para o
     resultado para decidir parar, e amostra insuficiente produz estado
     inconclusivo, nunca vencedor nem empate provado. O Bug regista amostra
     prevista e amostra obtida ao lado de qualquer leitura.
260. Retenção lê-se por coortes de entrada e como curva, com a definição
     escrita uma única vez, o tamanho do grupo e a maturidade do grupo ao
     lado de cada percentagem. Duração de sessão reporta-se pela mediana,
     e números lidos apenas nos jogadores que ficaram nunca descrevem todos
     os jogadores que entraram. Comparações entre versões separam grupo,
     versão e segmento antes de concluir.
261. Repetição de pedido falhado declara espera crescente sorteada dentro
     da janela, número máximo de tentativas, orçamento total de repetições
     e disjuntor que deixa de chamar um serviço em baixo durante um período,
     com sondagem de recuperação. Pedido que não pode repetir-se em
     segurança, como compra ou recompensa, nunca se repete às cegas. O Bug
     conta tentativas, repetições recusadas pelo orçamento e aberturas do
     disjuntor.
262. Regras de lógica pura declaram leis que têm de valer sempre, como
     conservação de total, ida e volta de codificação e idempotência, e são
     testadas com entradas geradas que reduzem qualquer falha ao
     contraexemplo mais pequeno, com semente guardada. Entradas hostis para
     fronteiras de confiança geram-se apenas em ambiente de teste. Isto é
     matéria do Nico — Lógica do jogo; o Bug regista lei, semente e
     contraexemplo reduzido.
263. Teste de carga nomeia a pergunta que responde: pico esperado, falha
     acima do pico e recuperação, degradação em carga sustentada, subida
     brusca ou limite por degraus. Cada teste declara forma da carga,
     duração, condição de paragem e tempo de recuperação, e procura de
     limite faz-se em lugar de teste, nunca ao vivo. Bots sintéticos medem
     o servidor e não provam o cliente da PlayStation nem do telemóvel.
264. Objetivo de fiabilidade escreve-se como acontecimentos bons entre
     acontecimentos válidos, com orçamento de erro, janela e piso de
     amostra declarados. Alertas combinam janela longa e janela curta sobre
     a velocidade de gasto do orçamento, para apanhar tanto a queima rápida
     como a degradação lenta e constante. A política do que acontece quando
     o orçamento se esgota é decisão do o diretor, e amostra insuficiente é
     inconclusivo, nunca verde.
265. Falha reproduzível guarda versão do código, semente por sistema e
     decisões tomadas, com soma de verificação por passo que nomeia o
     primeiro desvio entre execução original e repetição. Fluxos aleatórios
     separados por sistema impedem que uma chamada nova desloque os números
     de todos os outros. Onde a física e a rede não forem determinísticas,
     o desenho limita-se à lógica pura e às decisões dos bots, sem recolher
     conteúdo pessoal.
266. Acontecimentos espaciais importantes contam-se em células de grelha
     fixa por mapa, com causa de lista fechada, tempo desde o início da
     ronda, versão e exposição de cada célula, sem identificar jogadores e
     com envio em lotes. Aglomerado apertado com desistências e
     acontecimentos espalhados por zona difícil são leituras diferentes, e
     comparar versões faz-se na mesma grelha para saber se o aglomerado
     encolheu ou apenas mudou de sítio. Isto é matéria do Jeff — Modelos e
     do Nico — Lógica do jogo; o Bug regista grelha, causa e exposição.

### 1.24. Previsão, filas, amostragem no fim e detalhe por ecrã (ciclo 28)

267. Previsão da própria personagem, se um dia for avaliada em cópia do
     lugar, declara entradas numeradas, entradas guardadas até confirmação
     e resposta do servidor com a última entrada processada, reaplicando
     apenas as posteriores. Correção sem reaplicação é salto para trás, e
     a autoridade do servidor não muda. O Bug regista entradas em voo e
     tamanho do salto de correção.
268. Personagens remotas desenham-se entre dois estados conhecidos, com
     tampão de atraso declarado e extrapolação limitada no tempo.
     Desenhar cada estado à chegada transforma variação de rede em tremor,
     e extrapolar sem teto atravessa paredes. Valores de outras fontes
     não são constantes do projeto.
269. Simulação nossa avança em passos de tamanho fixo com acumulador de
     tempo real, teto ao tempo acumulado por fotograma e desenho que
     mistura estado anterior e atual pela fração restante. Sem teto, um
     fotograma lento pede mais passos e cria a espiral que congela o
     seguinte. A física da plataforma continua a ser da plataforma.
270. Cada fila declara limite pequeno, idade máxima e ordem de descarte
     por prioridade escrita antes da sobrecarga. Rejeitar cedo o menos
     importante mantém o aceite dentro do prazo, e quem produz abranda
     quando avisado. Fila sem limite guarda atraso e memória, não resolve
     sobrecarga persistente.
271. Qualidade adaptativa nossa, se existir, desce depressa e sobe
     devagar, com limiares diferentes nos dois sentidos, tempo mínimo em
     cada nível e lista exata do que cada nível muda. Um único limiar
     oscila e troca efeitos várias vezes por segundo. O que pode baixar
     é decisão do o diretor, e a qualidade automática da plataforma não se
     duplica sem prova.
272. A decisão de guardar detalhe de telemetria faz-se no fim da
     operação, quando já se sabe se falhou ou demorou: erros e casos
     lentos guardam-se, casos saudáveis amostram-se. Contadores de
     totais, erros e duração calculam-se sobre tudo, antes da
     amostragem, para as taxas continuarem verdadeiras.
273. Ação que atravessa cliente, remote, servidor e gravação leva um
     identificador de correlação único, copiado para cada registo, com
     cada passo a declarar o passo que o causou. Em ação com
     consequência, o identificador gera-se e valida-se no servidor e
     nunca transporta conteúdo pessoal.
274. Antes de traduzir, os textos passam por pseudo-localização: versão
     mais comprida, com acentos e marcas de início e de fim, para
     revelar texto cortado, frases montadas por bocados e caracteres em
     falta na fonte. Isto é matéria da Diva — Interface e da Icon —
     Imagem; o Bug regista painéis verificados e textos cortados.
275. Muitos bots com o mesmo destino avaliam-se para campo de fluxo: uma
     procura a partir do destino guarda a direção em cada célula e serve
     todos os que a lêem. O custo passa a depender de destinos distintos
     e de reconstruções, e destino que se mexe depressa pode anular o
     ganho. Isto é matéria do Bote — Bots.
276. Classificação de habilidade guarda estimativa e incerteza, com a
     incerteza a diminuir com resultados e a crescer sem jogar. Jogador
     novo e veterano com a mesma estimativa não merecem a mesma
     confiança. Nenhuma classificação foi criada; o desenho é do Nico —
     Lógica do jogo, com decisão do o diretor.
277. Regressão de desempenho procura-se também por comparação
     diferencial de capturas do mesmo cenário, normalizadas para o mesmo
     total, mostrando o que cresceu, o que encolheu e o que ficou igual.
     Sem normalização, captura mais longa parece pior em tudo, e a
     função mais larga pode já o ser na versão boa.
278. Falha injetada de propósito só em lugar de teste, com hipótese
     escrita antes, âmbito pequeno, condição de paragem e forma de
     desfazer. Caminho de recuperação nunca exercitado é hipótese, não
     prova. Nunca em servidores com jogadores sem decisão expressa do
     o diretor.
279. Incidente regista-se sem culpa: impacto, linha do tempo com horas,
     fatores contribuintes, o que correu bem e ações com dono, prazo e
     critério de conclusão. Fechar com «foi corrigido», sem dono nem
     prazo, é como a mesma causa regressa duas versões depois.
280. Representação de objeto escolhe-se pelo tamanho no ecrã, com
     limiares diferentes para baixar e para subir de detalhe e banda
     entre eles contra trocas repetidas no limiar. Nenhuma representação
     simplificada substitui em silêncio um modelo aprovado pelo o diretor.
     Isto é matéria do Jeff — Modelos; o Bug regista limiares e trocas.

### 1.25. Propriedades proibidas, minimização, sombra e taxa base (ciclo 29)

281. Propriedades escritas por construções em massa classificam-se antes
     da escrita: permissão exigida, apenas de leitura, escondida,
     obsoleta, não replicada e não acessível a scripts. A construção
     isola-se para uma escrita recusada não matar a sequência inteira a
     meio, e o erro regista a propriedade culpada. Classificações
     comunitárias confirmam-se nos documentos oficiais antes de virarem
     lista fechada do projeto.
282. Falha reproduzível minimiza-se por remoção sistemática: divide-se o
     conjunto de mudanças, objetos ou passos, testa-se a remoção de cada
     parte com granularidade crescente e guarda-se o conjunto mínimo em
     que retirar qualquer elemento faz a falha desaparecer. Esse
     conjunto é o caso de regressão, e reverter tudo sem minimizar perde
     trabalho bom.
283. Comparações de desempenho entre versões correm entrelaçadas na
     ordem antiga, nova, nova, antiga, repetida, para a deriva do
     aparelho, como o aquecimento do telemóvel, pesar o mesmo dos dois
     lados. A correção do resultado verifica-se antes de cronometrar,
     e registam-se ordem, instantes e dispersão de cada lado.
284. Lógica nova pode correr em modo sombra ao lado da atual, com
     pedidos reais amostrados, resultado apenas comparado e registado,
     nenhum efeito secundário irreversível e interruptor para desligar
     de imediato. Divergências por tipo e custo por pedido sombreado
     registam-se antes de qualquer jogador depender da lógica nova.
285. Cada verificação declara se falha aberta ou fechada conforme a
     consequência: compras, concessões, sorteios pagos e permissões
     falham fechados; telemetria, cosmética e verificações apenas
     aconselhadoras falham abertos com alarme. Quem ataca pode provocar
     a falha, pelo que falhar aberto sem alarme é uma porta, e uma
     alternativa local grosseira pode substituir a verificação completa.
286. Texto vindo de jogador entra escapado em etiquetas com texto
     formatado, construídas a partir de moldes nossos com espaços
     reservados. Nome ou mensagem concatenados diretamente na marcação
     podem apagar a etiqueta, mostrar marcação crua ou herdar
     formatação escolhida pelo jogador. Isto é matéria da Diva —
     Interface e da Icon — Imagem.
287. Muitos prazos pendentes avaliam-se para roda de temporizadores:
     prazos guardados em intervalos conforme a expiração tornam
     inserir, cancelar e expirar aproximadamente constantes, e o
     trabalho por fotograma depende dos que expiram. Resolução e
     alcance declaram-se, e para dezenas de prazos a lista simples
     continua mais legível.
288. Sorteio ponderado frequente com muitos resultados avalia-se para
     tabela de alias pré-construída, com sorteio em tempo constante e
     probabilidades exatas dos pesos. Pesos que mudam a cada sorteio
     pedem outro método, porque a tabela se reconstrói a cada mudança.
     Nenhuma chance foi alterada; isto é matéria do Nico — Lógica do
     jogo e do Dólar — Loja e monetização.
289. A placa gráfica do telemóvel lê-se como trabalho por mosaicos em
     memória dentro do chip, com custo dominante em mover dados e em
     trocar de destino de desenho. Efeitos de ecrã inteiro encadeados e
     leituras da imagem já desenhada contam-se como passagens completas
     sobre o ecrã por vista. Isto é matéria da Glow — Efeitos visuais;
     o Bug regista passagens e camadas sobrepostas.
290. Suspeita de falha acumula conforme o ritmo normal de cada ligação,
     em nível contínuo de escala logarítmica, em vez de prazo fixo igual
     para ligações estáveis e irregulares. Cada sistema escolhe o limiar
     conforme o custo de se enganar, com ações graduais antes de
     expulsar ou substituir. Limiares de outras fontes não são
     constantes do projeto.
291. Apagar dado com várias cópias escreve marcador de eliminação com
     versão, que vence o valor antigo de cópias atrasadas e só se remove
     depois de todas convergirem, com prazo de retenção declarado.
     Remover sem marcador destrói a prova da eliminação e deixa o
     apagado ressuscitar. Isto é matéria do Nico — Lógica do jogo e do
     Dólar — Loja e monetização.
292. Alarme avalia-se com a taxa base real: sensibilidade e taxa de
     falsos alarmes no mesmo limiar convertem-se para a prevalência do
     jogo antes de decidir a consequência. Detetor quase perfeito em
     teste equilibrado pode acusar sobretudo casos saudáveis quando o
     acontecimento é raro, e alarme ruidoso passa a ser ignorado.
293. Suavização por aproximação ao alvo usa exponencial do tempo
     decorrido, com taxa declarada em meias-vidas por segundo, e nunca
     fração fixa por fotograma, que converge mais depressa quanto maior
     for a taxa de fotogramas. Conversões de frações antigas declaram a
     taxa de referência para não mudar a sensação aprovada. Isto é
     matéria do Carlo — Movimentação e da Glow — Efeitos visuais.
294. Solucionador de física lê-se por convergência: arranque quente com
     impulsos do passo anterior, subpassos em vez de parte das
     iterações e ilhas de corpos em repouso adormecidas. Tremor e
     afundamento de pilhas contam-se em contactos e corpos acordados, e
     forças pequenas contínuas não acordam o que dorme sem razão. O
     solucionador é da plataforma; propriedades do lugar só mudam com
     decisão do o diretor.
295. Decisão difícil de reverter regista-se em documento curto e datado,
     com estado, contexto, decisão em frases completas, consequências
     incluindo o que fica mais difícil, alternativas consideradas e
     condição de reabertura. Mudança de decisão escreve registo novo que
     substitui o antigo sem o reescrever. As decisões do o diretor são dele
     e nenhuma é inventada neste registo.

### 1.26. Teto paralelo, estimativas, precisão, controlo e escolha (ciclo 30)

296. Trabalho paralelo declara a fração em série antes de qualquer
     reescrita, incluindo preparar dados, sincronizar e aplicar
     resultados ao mundo, porque o ganho máximo é o inverso dessa
     fração e nenhum número de trabalhadores o ultrapassa. Só se
     paraleliza quando a parte repartível domina o total medido.
297. Contagem de únicos em grande escala pode ser estimada com
     registos de memória fixa fundidos entre servidores pelo máximo
     de cada registo, com erro relativo declarado, sem guardar
     identificadores e sem somar únicos de servidores como se fossem
     conjuntos disjuntos. Com poucos jogadores a contagem exata é
     melhor, e estimativa nunca decide recompensa nem permissão.
298. Cada mapa regista a maior coordenada absoluta que usa, porque a
     precisão de vírgula flutuante piora longe da origem e o tremor
     resultante imita lag e física partida. Mapas grandes constroem-se
     perto da origem ou dividem-se por lugares, e limiares de outros
     motores confirmam-se antes de virarem regra. Isto é matéria do
     Jeff — Modelos; o Bug regista a coordenada máxima por mapa.
299. Cordas, tecidos e capas simulados por nós guardam posição atual
     e anterior, com velocidade implícita, e corrigem distâncias
     diretamente em passagens contadas, em vez de molas rígidas que
     explodem quando o passo cresce. Pontos, ligações e passagens são
     o orçamento, e a rigidez troca-se por custo de forma declarada.
     Isto é matéria do Carlo — Movimentação e da Glow — Efeitos
     visuais.
300. Controlador que persegue um alvo com termo acumulado declara
     limites de saída, trava ou recalcula o acumulado durante a
     saturação, deriva a medição em vez do alvo e filtra essa
     derivada, com tempo de amostragem escrito. Sem isto, o acumulado
     dispara quando o obstáculo sai e a derivada amplifica ruído.
     Isto é matéria do Carlo — Movimentação; o Bug regista ganhos,
     tempo saturado e ultrapassagem.
301. Medição de posição ruidosa pode ser estimada com posição e
     velocidade guardadas, projetadas e corrigidas por frações
     declaradas do erro de previsão, com ganhos que trocam rapidez
     por calma de forma medida em erro de seguimento. A estimativa
     nunca decide apanhar, dano ou recompensa, e intervalos longos
     reiniciam a estimativa em vez de extrapolar.
302. Comportamento de bot organizado em árvore declara nós que
     devolvem sucesso, falha ou em curso, quadro de dados por bot e
     árvore imutável partilhada, com custo contado em nós avaliados
     por bot e por segundo e perceção em cadência própria. Seletor
     reativo sem orçamento reavalia tudo em cada fotograma. Isto é
     matéria do Bote — Bots; o Bug conta avaliações e interrupções
     sem limpeza.
303. Espalhamento de objetos com aspeto natural declara distância
     mínima entre pontos e semente registada, gerado com grelha de
     fundo e lista de pontos ativos, em vez de aleatório independente
     que aglomera e deixa clareiras. Nenhum ponto gerado entra num
     mapa sem fotografia e aprovação do o diretor. Isto é matéria do
     Jeff — Modelos e do Nico — Lógica do jogo.
304. Embaralhamento justo troca cada posição, da última para a
     primeira, apenas por uma posição ainda não fixada, porque trocar
     por qualquer posição da lista enviesa as ordens possíveis.
     Quando só interessam os primeiros lugares, o embaralhamento
     parcial pára ao fixá-los. Isto é matéria do Nico — Lógica do
     jogo.
305. Efeito que vive noutra chave ou noutro serviço nasce como
     intenção pendente gravada na mesma escrita atómica da decisão,
     entregue depois com repetições e identificador que recusa
     duplicados, com tentativas, idade e limpeza declaradas. Dentro
     do mesmo perfil, um campo de estado continua a ser mais simples.
     Isto é matéria do Nico — Lógica do jogo e do Dólar — Loja e
     monetização.
306. Cache de valor muito pedido guarda o pedido de renovação em
     curso por chave, para os pedidos seguintes esperarem pelo mesmo
     resultado em vez de dispararem todos o trabalho caro na
     expiração, e pode servir o valor antigo declarado enquanto um
     único pedido renova. O pedido em curso tem prazo e sai também
     quando falha, e a coalescência é por servidor.
307. Força dos testes de lógica pura mede-se também por mutação numa
     cópia: pequenas alterações deliberadas, como trocar um limiar
     estrito por um inclusivo ou negar uma condição, têm de fazer
     algum teste falhar, e cada sobrevivente aponta uma afirmação
     fraca ou uma fronteira não testada. Alterações equivalentes
     registam-se sem se perseguirem, e a pontuação é mapa de
     lacunas, não meta. Isto é matéria do Nico — Lógica do jogo.
308. Ajuda à mira no comando separa fricção, rotação com o alvo e
     magnetismo do disparo, cada mecanismo com ângulo, alcance e
     força declarados por entrada e medidos em taxa de acerto por
     aparelho, porque são pontos diferentes da cadeia entre o
     manípulo e o acerto. O servidor confirma acertos com os limites
     declarados, e a força é decisão do o diretor com o Carlo —
     Movimentação.
309. Recompensa aleatória de chance baixa declara a cauda de má
     sorte: contador de tentativas sem o resultado raro no servidor,
     subida de chance ou garantia num teto conhecido, regra de
     reinício e de transporte, e chances efetivas recalculadas e
     mostradas, porque a proteção muda a probabilidade média. Isto é
     matéria do Dólar — Loja e monetização e decisão do o diretor.
310. Botões e escolhas lêem-se por tamanho, distância ao ponto de
     partida do dedo ou do cursor e número de opções igualmente
     prováveis por camada, com tempo de acerto e de escolha medido
     por aparelho. Isto não autoriza mover botões aprovados pelo
     o diretor. Isto é matéria da Diva — Interface e da Icon — Imagem;
     o Bug regista as medidas por tarefa.

## 2. Métodos proibidos

Os métodos seguintes foram encontrados nas pesquisas ou já foram usados e são
piores do que o método ativo, causam erros, ou ainda não têm prova que os
torne melhores. Não são conhecimento aprendido e não devem ser aplicados sem
uma decisão nova, expressa e medida.

### 2.1. Medição e diagnóstico proibidos

- Concluir que não há lag a partir de FPS do servidor, ping baixo e zero erros
  registados, sem medir o cliente onde o sintoma é sentido.
- Apresentar FPS médio sozinho, média de percentis, percentil sem número de
  frames, ou «1% low» sem fórmula, como se fossem conclusões.
- Comparar sessões com dispositivos, percursos, modos de qualidade, durações
  de sessão ou temperaturas de aparelho diferentes como se fossem o mesmo
  teste, e declarar melhoria ou regressão dessa comparação.
- Tratar números do Studio, do simulador de dispositivos ou de ferramentas de
  Studio como prova de FPS, memória ou ping na PlayStation e no telemóvel.
- Depender, como plano principal, de atalhos de computador ou do MicroProfiler
  do telemóvel aberto noutro computador, quando o o diretor só tem telemóvel e
  PlayStation.
- Prometer desbloquear FPS na PlayStation ou no telemóvel com base em guias de
  computador, ou dar instruções de computador a quem não tem computador.
- Usar ajustes e descarregamentos de terceiros para o jogador, vistos em
  vídeos não oficiais de «mais FPS», como se fossem otimização do jogo.
- Instalar plugins, módulos ou modelos de marketplace para medir desempenho sem
  verificar autor, preço, scripts e necessidade, e sem aprovação. Uma
  heurística de estrutura não é medição em tempo de execução.
- Citar tópicos, autores, datas ou endereços do DevForum que não foram abertos
  e verificados. Pistas sem fonte verificável registam-se como lacunas, nunca
  como fontes.
- Transformar tetos e limiares de fontes comunitárias em gates do projeto sem
  confirmação nos documentos oficiais ou no Creator Hub.
- Contar apenas filhos de topo e apresentar esse número como custo de render
  de um lobby ou de um mapa.
- Declarar uma versão sem erros porque nada ficou vermelho, quando sistemas
  podem estar parados à espera de um filho que nunca chega, erros podem estar
  dentro de chamadas protegidas, ou o watchdog pode ter morto um sistema sem
  disparar o registo de erros.

### 2.2. Otimização proibida

- Otimizar por palpite ou micro-otimizar código frio antes de o profiler
  mostrar onde o frame é gasto.
- Remover ou tornar invisível um efeito aprovado para «corrigir» lag, sem
  ordem do o diretor. Uma correção que apaga o que ele gosta é uma degradação.
- Baixar só a taxa de emissão de partículas mantendo partículas enormes e
  transparentes, e declarar o custo resolvido.
- Tornar peças meio-transparentes como forma de otimização, ou deixar decals
  visíveis em peças totalmente invisíveis.
- Baixar raios de streaming, trocar comportamento de streaming ou ligar
  streaming por frustum às cegas, sem medição antes e depois no mesmo
  percurso e sem versão própria. Streaming não corrige scripts caros,
  partículas excessivas, servidor sobrecarregado nem remotes ineficientes.
- Esconder conteúdo pesado em armazenamento replicado como se isso o tornasse
  gratuito para o cliente.
- Juntar formas repetidas em unions a pensar que «uma peça só» é mais leve,
  quando as unions repetidas não agrupam em draw calls como cópias da mesma
  malha e podem tapar passagens com a forma de colisão.
- Espalhar `--!native` por todos os scripts à espera de FPS no cliente. O
  ganho possível é estreito, em matemática pesada medida função a função, e
  compilar custa memória e tempo de arranque.
- Paralelizar trabalho pequeno ou conversador com muitos Actors, duplicando
  máquinas virtuais, módulos e estado, quando a sincronização pode anular o
  ganho e criar bugs de estado duplicado.
- Adotar autoridade total do servidor com previsão e resimulação, replicação
  personalizada, solver de física em beta ou desfocagem de interface em beta
  como se fossem ganhos provados. São avaliações futuras em cópia do lugar,
  com prova própria, e alguns ainda nem podem ser publicados ao vivo.
- Desligar a limitação de animação distante para todos, subir precisão de
  colisão em centenas de adereços pequenos, ou ligar forças aerodinâmicas
  experimentais sem registo, como respostas rápidas a sintomas não medidos.
- Cortar alcance de sons ou de efeitos de leitura de jogo às cegas, até o
  jogador deixar de ouvir ou de ver quem o persegue.
- Baixar o volume de um som como se fosse otimização, ou ler loudness por
  frame e atualizar centenas de objetos em resposta.
- Pré-carregar a biblioteca inteira de sons, ícones ou modelos para evitar
  engasgos, enchendo a memória do telemóvel com o que talvez nunca seja usado.
- Ligar a força bruta numa consulta espacial ao vivo para compensar peças com
  `CanQuery` errado, varrendo o mapa inteiro em vez de corrigir as peças.
- Fazer muitas operações de modelação sólida no mesmo frame ou deixar
  fragmentos sem limite nem limpeza, como se geometria em tempo de execução
  fosse gratuita.
- Ligar simulação acústica global sem declarar emissores, ouvintes e peças que
  bloqueiam som, abafando leitura de jogo por acidente.
- Auditar partículas só pela taxa contínua e declarar barato um efeito que
  dispara rajadas grandes por código em todos os jogadores ao mesmo tempo.
- Empilhar efeitos de pós-processamento de ecrã inteiro a pensar que são
  gratuitos por não serem peças, ou desfocar a vista de todos para abrir o
  menu de um só jogador.
- Esconder quem persegue atrás de névoa densa, de nuvens ou de profundidade
  de campo sem decisão do o diretor, chamando a isso ambiente.
- Declarar leve um modelo com poucos triângulos e muitos mapas físicos
  grandes, ou ocupar o orçamento editável do cliente com decoração que
  nunca muda.
- Comandar vibração do comando sem perguntar o suporte, sem duração e sem
  desligamento garantido, deixando o motor a vibrar sem parar.

### 2.3. Código e arquitetura proibidos

- Polling quando existe evento, loops independentes por jogador sem
  escalonador, timers todos na mesma fase e trabalho pesado concentrado num
  único frame.
- Varreduras de hierarquia, consultas espaciais sem teto e alocações novas
  dentro de loops por frame.
- Yield dentro de handler por frame sem guarda, yield em ramo condicional de
  ciclo de espera e yield no topo de um módulo de que muitos sistemas
  dependem.
- Confiar na ordem imediata de handlers sem confirmar o comportamento de
  sinais do lugar, ou «corrigir» um bug de ordem com uma espera arbitrária.
- Configurar instâncias depois de as parentar, clonar templates com scripts e
  conexões desnecessários, ou cancelar uma libertação a meio.
- Usar tabelas fracas para registar existência de instâncias, porque a chave
  pode cair enquanto a instância ainda vive e trocar uma fuga por um bug
  intermitente.
- Reservas reutilizáveis sem limite, sem reposição completa ou com timers
  antigos capazes de matar a utilização nova.
- Um script copiado em dezenas de peças quando um sistema central por etiqueta
  resolve, e o erro gémeo de ligar só o sinal de chegada ou só a lista inicial
  e deixar objetos de streaming sem comportamento.
- Estado «partilhado» num módulo assumido como atravessando a rede, quando
  servidor e cada cliente têm cópias independentes.
- Scripts que correm duas vezes por contexto de execução ou por contentor mal
  escolhido, duplicando conexões e trabalho por frame sem ninguém registar.
- Ligar comportamento por etiqueta só ao que já existe, ou só ao sinal de
  chegada, sem ordem segura nem guarda contra duplicação, perdendo objetos
  tardios ou ligando o mesmo objeto duas vezes.
- Pedir escala um a um modelo a pensar que é neutro, quando a escala é
  absoluta e repõe o tamanho original, ou escalar sem registar pivô e valores
  que a escala não acompanha.
- Abrir um painel na PlayStation sem foco inicial nem caminho de foco
  declarados, deixando o jogador com um cursor que paira sem clicar.
- Ordenar para mostrar sem desempate declarado, com comparador que aceita
  igualdade como ordem, ou destruindo a lista original que ainda era precisa.
- Dois módulos a pedirem-se um ao outro ao carregar, ou o remendo de pedir
  dentro da função sem o declarar como temporário.
- Contar ou cortar texto do jogador por bytes, partindo emojis e letras
  acentuadas a meio e mostrando símbolos partidos.
- Colocar modelo pela via que levanta e roda sozinha quando a colocação
  tinha de ser exata, e chamar a isso nascimento no sítio mandado.
- Pôr botões interativos sem área segura declarada, debaixo da barra
  superior, do entalhe ou dos controlos táteis, e calcular posições em
  píxeis sem somar o desvio da área reservada.
- Chamar a interface do núcleo uma única vez no arranque e declarar o
  aparelho lento avariado quando o nome ainda não tinha registado, ou
  repetir sem limite à espera de um nome que nunca regista.
- Confiar na ativação de uma interação de proximidade como prova de posição,
  de tempo de espera ou de estado, sem validar no servidor.
- Guiar os controlos mostrados pela capacidade de toque lida uma vez ou pelo
  último tipo de entrada, e desenhar à mão símbolos de botão de outra
  consola.
- Comunicar raridade, equipa, perigo ou quem está marcado só pela cor, sem
  palavra, ícone ou forma que acompanhe.

### 2.4. Rede, dados e loja proibidos

- Confiar em origem, direção, velocidade, posse, preço ou estado vindos do
  cliente como validação. Tudo o que replica para o cliente é legível por ele.
- Enviar estado inteiro a alta cadência quando só mudou um valor, comprimir
  eventos raros e críticos até ninguém conseguir depurar, ou usar transporte
  descartável para moeda, compra, recompensa e estado crítico.
- Chamar função remota do servidor para o cliente esperando resposta que pode
  nunca chegar, em vez de pedido e resposta por eventos com timeout e estado.
- Gravar por cada moeda ou por cada apanhar até esgotar o orçamento de
  DataStore e perder gravações em silêncio no fecho do servidor.
- Gravar valores por defeito por cima de um perfil que não carregou, conceder
  compra a partir de evento do cliente, ou confirmar um recibo antes de a
  concessão estar gravada.
- Esconder uma roleta paga no cliente e deixar o remote aberto, mostrar
  probabilidades que não somam os resultados reais, ou usar uma lista própria
  de países em vez das flags de política devolvidas pela plataforma.
- Guardar chave de serviço externo em script, em armazenamento ou em dados
  guardados, ou apagar a linha e manter a mesma chave em uso.
- Decidir recompensa diária, sequência de dias ou reinício pelo relógio do
  aparelho do cliente, ou sem declarar se o reinício é janela rolante ou
  dia de calendário.
- Prometer recompensa de ausência para lá do desligamento que a plataforma
  faz por inatividade, ou inundar um remote com relatórios repetidos de
  inatividade.
- Construir estado crítico sobre mensagens entre servidores sem garantia nem
  ordem, ou tratar uma mensagem perdida como bug de rede do jogador.
- Enviar um pedido externo por evento ou por jogador para telemetria, até a
  fila de novas tentativas se tornar ela própria fonte de atraso e memória.
  Segredos nunca vivem em scripts replicados.
- Filtrar texto por tecla, fazer yield dentro de callbacks de chat, ou mostrar
  texto por filtrar porque o filtro falhou e o código seguiu em frente.
- Construir lista caseira de banidos em armazenamento com mensagens entre
  servidores sem confirmar a API oficial de banimento, o seu âmbito e o
  desbloqueio pelo mesmo âmbito.
- Conceder benefício de subscrição a partir do fim do pedido de compra, que
  prova só a tentativa, ou manter o benefício depois da revogação.
- Listar todas as chaves de um armazenamento sem paginação nem orçamento,
  competindo com as gravações dos jogadores ao vivo.
- Descomprimir dados de um cliente sem perguntar o tamanho esperado e sem
  teto declarado, aceitando que um pacote pequeno obrigue a alocar memória
  desproporcionada no servidor.
- Conversa entre jogadores por sistema caseiro de remotes que contorna
  canais, filtragem, privacidade e denúncia, ou callback de conversa que
  faz yield e bloqueia a entrega.
- Registar só ganhos ou só gastos de moeda nos eventos de economia, misturar
  tentativas diferentes no mesmo funil, ou tirar conclusões de equilíbrio de
  metade dos movimentos.
- Conceder acerto, dano ou recompensa porque um marcador de animação
  disparou no cliente, sem validação no servidor.
- Pedir adesão a notificações a quem a plataforma não deixa convidar,
  prometer entrega que não é garantida, ou conceder recompensa a partir de
  dados de abertura não validados.

### 2.5. Publicação e prova proibidas

- Publicar com diferença fora do âmbito da tarefa, com gate nunca visto a
  falhar, ou com linha de base subida em silêncio para o gate voltar a verde.
- Dizer «testado», «corrigido» ou «otimizado» a partir de compilação, teste de
  arranque, Studio, simulador ou relatório interno, sem o teste ao vivo do
  o diretor.
- Declarar rollback feito depois de restaurar, sem publicar e sem reiniciar
  servidores, ou declarar uma correção ao vivo sem confirmar a versão num
  servidor ao vivo.
- Fazer rollback por funcionalidades individuais partidas quando o o diretor
  consegue entrar e usar o jogo. Nesse caso corrigem-se os pontos partidos.
- Mudar duas variáveis de desempenho na mesma experiência e tirar conclusões
  sobre qual delas causou o resultado.
- Resumir as ordens do o diretor ao passar trabalho a outro agente, omitir o nome
  ou a função do agente, ou deixar uma tarefa cair porque outra começou.
- Usar evento ou função ligável à espera de atravessar a fronteira entre servidor e cliente, ou invocar função ligável sem tratador registado e deixar quem invoca à espera para sempre.
- Esperar que um assento de veículo conduza um modelo arbitrário, soldar rodas que devem rodar ou virar, ou ler as propriedades inteiras antigas de aceleração e de direção em código novo.
- Colocar treliças decorativas escaláveis sem as contar como vias de subida, ou redimensionar treliças para lá dos limites da peça à espera do mesmo comportamento.
- Mostrar e esconder páginas de interface botão a botão sem fonte única de verdade para a página atual, deixando páginas escondidas a atualizar por frame.
- Pôr força ou binário máximos infinitos numa restrição de movimento de peça leve, ou deixar força de reação ligada sem decisão e empurrar o alvo para trás.
- Confiar na prioridade de animação herdada de um pacote, sincronizar impacto por espera aproximada em vez de marcador, ou deixar trilha em ciclo sem dono que a pára.
- Confundir identificador de lugar, de universo, de recurso e de servidor em execução, ou publicar e verificar um lugar enquanto os jogadores entram por outro.
- Vender ou desbloquear expressão corporal escondendo apenas o botão na roda, sem verificação de posse no servidor e sem tempo de espera entre pedidos.
- Conceder benefício ou permissão de grupo a partir de consulta falhada, de cargo mais alto lido como cargo específico ou de valor vindo do cliente.
- Deixar contextos de entrada de jogo e de menu ligados ao mesmo tempo a consumirem o mesmo botão, ou ações antigas ligadas depois de deixarem de se aplicar.
- Decidir recompensa, reinício ou contagem partilhada pelo relógio do aparelho do cliente, ou medir duração de função com relógio de parede.
- Encher o código de mensagens de depuração em vez de isolar o erro por ponto de paragem no Studio, e deixar essas mensagens em produção sem limite.
- Mudar o preço de servidores privados como ajuste casual, cancelando todas as subscrições, ou tratar servidor reservado como servidor privado com dono.
- Colocar painel ou portal de anúncio sem elegibilidade verificada e sem decisão sobre o sítio, tirando jogadores da ronda ou escondendo leitura de jogo.
- Mostrar aspeto de avatar como guardado ou item como possuído a partir da pré-visualização, sem permissão, sem resultado do pedido e sem posse verificada.
- Deitar fora pressões de salto, de impulso ou de deslizamento feitas um pouco cedo ou um pouco tarde sem janela de graça declarada, ou deixar a janela por consumir e oferecer um salto extra no ar.
- Copiar uma zona morta gigante de um guia sem medir o comando concreto, matando as correções pequenas e chamando lag à deriva do analógico.
- Espalhar luzes pontuais com sombra em todas as direções para fontes que só deviam iluminar para a frente, lavando o contraste que mostra o caminho.
- Declarar recursos carregados sem estado por recurso, com ícones mortos, malhas invisíveis ou sons mudos por descobrir ao vivo.
- Esticar uma imagem de painel inteira e deformar as bordas, ou carregar dezenas de imagens separadas para ícones que cabiam numa folha partilhada.
- Dar um rascunho de script nunca confirmado como entregue, ou confirmar um bocado grande que sobrescreve a correção de outro agente sem ver a diferença.
- Ligar uma funcionalidade arriscada sem interruptor com valor seguro por defeito, dono e data de remoção, ou deixar interruptores eternos a virar ramos que ninguém compreende.
- Deixar definições de segurança da experiência ligadas sem dono nem necessidade, confundindo pedidos HTTP, acesso do Studio aos dados e código carregado de texto.
- Procurar a versão que introduziu uma regressão por memória ou por palpite quando existe uma última versão boa e uma primeira versão má para eliminar por metades.
- Empilhar clarões rápidos sem contar clarões por segundo, área e vermelho saturado, ou avisar um perigo só por som sem equivalente visível.
- Calcular caminhos para bots sem declarar raio, altura, salto e escalada do corpo, ou ignorar o bloqueio à frente e deixar o bot a empurrar uma parede.
- Tratar uma queda de ligação como abandono e apagar a ronda e as recompensas, ou prometer o mesmo corpo e o mesmo lugar no servidor que a plataforma não reserva.
- Usar uma única chave de API com poder total para publicar, ler dados e automatizar, sem âmbito mínimo, sem expiração e sem chave separada por aplicação.
- Nivelar sons pelo pico e declarar volumes iguais, com moedas a gritar, avisos a sussurrar e distorção por falta de teto de pico.
- Acrescentar setas e marcadores a um mapa que não se explica, sem nascimento orientado, sem marco visível e sem ensinar cada mecânica em segurança antes de a testar.

---

## 3. Checklist de cada tarefa

### 3.1. Antes de começar

- [ ] A ordem do o diretor está registada integralmente, com o âmbito exato, os
      ficheiros e as linhas que podem mudar e o que fica proibido tocar.
- [ ] A tarefa tem dono com nome e função, e as fronteiras com os outros
      agentes estão escritas quando o problema atravessa áreas.
- [ ] O sintoma está descrito nas palavras do o diretor e classificado por
      hipótese: cliente, servidor, rede, streaming, memória ou carregamento.
- [ ] Existe linha de base comparável ou está registado que ela não existe.
      Sem linha de base, a primeira entrega é medição, e não otimização.
- [ ] O cenário de medição está definido: dispositivo, versão, mapa e fase,
      percurso ou ação, jogadores e bots, qualidade gráfica, duração da janela
      e tempo de sessão antes da janela.
- [ ] As métricas da tarefa estão escolhidas antes da mudança: tempo de frame
      com percentis e contagens, heartbeat, ping com variação, memória,
      contagens de conteúdo ou erros, conforme a classe do gargalo.
- [ ] Os orçamentos afetados estão escritos, incluindo o pior caso simultâneo,
      e qualquer teto citado por fonte comunitária está marcado para
      confirmação oficial antes de virar gate.
- [ ] Os sistemas acoplados que têm de continuar a funcionar juntos estão
      listados, para a correção de metade não partir a outra metade.
- [ ] Está confirmado o que não vai ser feito nesta tarefa, incluindo efeitos
      aprovados que não serão removidos e variáveis que não serão mudadas ao
      mesmo tempo.

### 3.2. Durante a tarefa

- [ ] Só os ficheiros e as linhas do âmbito estão a mudar. Qualquer
      necessidade de tocar fora do âmbito pára a tarefa e fica registada para
      aprovação, em vez de ser feita por iniciativa própria.
- [ ] Cada hipótese é testada com uma variável de cada vez, no mesmo cenário,
      e o resultado fica registado mesmo quando é «igual» ou «inconclusivo».
- [ ] Nenhum número é inventado. Valores de fontes são citados como valores de
      fontes, fichas em branco continuam em branco e lacunas de medição são
      nomeadas como lacunas.
- [ ] Loops novos ou alterados declaram cadência, fase do frame, custo por
      chamada e comportamento quando fazem yield. Ouvintes novos são os mais
      estreitos possível.
- [ ] Conexões, tabelas por entidade, timers e objetos temporários novos têm
      fim de vida escrito e limpeza no momento certo.
- [ ] Remotes novos ou alterados declaram cadência humana plausível, tamanho
      típico, transporte, limite de taxa e ordem de validação no servidor.
- [ ] Conteúdo novo declara o orçamento completo antes de entrar: partes,
      triângulos, texturas, luzes, emissores, scripts, colisão e streaming.
- [ ] A própria medição não cria lag: resumos agregados, cadência baixa, teto
      de tamanho, limite de taxa e descarte da telemetria antes de qualquer
      dado de jogo.
- [ ] Se a evidência mostrar que a hipótese estava errada, a tarefa muda de
      classe de gargalo de forma registada, em vez de continuar a otimizar o
      sistema errado.

### 3.3. Depois da tarefa, antes de publicar

- [ ] A diferença final foi revista linha a linha contra o âmbito. Diferença
      fora do âmbito bloqueia a entrega.
- [ ] Análise estática, tipos e contagens estáticas passaram, incluindo a
      margem de variáveis locais dos scripts grandes alterados.
- [ ] Testes de lógica pura das regras alteradas passaram, incluindo fronteiras
      exatas, e cada gate novo já foi visto a apanhar uma falha plantada numa
      cópia.
- [ ] O inventário de loops por frame, emissores, remotes e escritas da versão
      foi listado, com a taxa de cada um. Loop novo sem taxa justificada não
      passa.
- [ ] Os pares acoplados foram verificados juntos, e não cada metade isolada.
- [ ] Os números antes e depois, no mesmo cenário, estão registados com
      número de frames, segmento e condições. Sem nova medição, o estado é
      «preparado e não provado», nunca «corrigido».
- [ ] O pacote de evidência diz o que mudou, como foi verificado e o que
      continua por provar no teste ao vivo do o diretor.
- [ ] Consultas novas não usam força bruta, painéis novos declaram foco
      inicial e caminho de foco, sistemas por etiqueta provaram ordem segura
      sem duplicação, modelos escalados registam escala e pivô, operações de
      geometria e fragmentos estão contados e subscrições, banimentos e
      listagens de chaves declaram âmbito, revogação e paginação.
- [ ] Dados comprimidos de clientes têm teto de tamanho descomprimido,
      conversa usa canais sem yield nos callbacks, vibração declara suporte,
      duração e desligamento, ecrãs de interface declaram área segura,
      ordenações visíveis declaram desempate, funis e economia declaram
      sessões e saldos, campo de visão regista modo e proporção, nascimentos
      de modelos declaram a via de colocação, módulos não têm ciclos, limites
      de texto contam grafemas, rajadas de partículas estão no orçamento,
      marcadores não concedem consequência, notificações respeitam adesão e
      teto diário e chamadas ao núcleo repetem com limite.
- [ ] Interações de proximidade validam no servidor, efeitos de
      pós-processamento contam-se por ecrã inteiro e âmbito, atmosfera, céu
      e nuvens estão inventariados com dependências, terreno conta-se em
      voxels e escritas, mapas físicos contam-se em memória, cadeias
      inversas e cabeças dinâmicas contam-se por personagem, orçamento
      editável verifica o valor devolvido, ausência e reinício diário estão
      declarados, ecrãs verificam-se nas preferências de acessibilidade,
      retratos estão em cache por tipo e tamanho, segredos vivem só no
      cofre, tradução automática está controlada por elemento e controlos
      mostrados seguem a entrada preferida com símbolos da plataforma.
- [ ] Transparência local tem reposição declarada, testes nativos do Studio
      têm estado final lido e ausência de testes não é sucesso, ferramentas
      do Studio registam alterações anuláveis, ferramentas equipáveis
      declaram o ciclo completo, escala de personagem e altura da anca estão
      registadas por rig, listas com deslocamento têm tela automática,
      ecrãs declaram âncora, frações, desvios e restrições, sequências de
      efeitos estão contadas pelo tamanho máximo com envelope, modos de
      câmara e de movimento e limites de zoom estão inventariados por
      aparelho, restrições mecânicas declaram tipo, eixo e limites, sons
      posicionais declaram distâncias e curva de atenuação, locais de
      nascimento declaram equipa e duração da proteção, fecho de janela de
      compra está separado da concessão, convites verificam privacidade e
      os três interruptores da interface do núcleo estão declarados por ecrã.
- [ ] Comunicação interna declara o lado e o tratador, assentos e veículos
      declaram ocupante, entrada contínua, controlador e dono de rede,
      treliças estão inventariadas como vias de subida, páginas têm fonte
      única de verdade para a página atual, restrições de movimento declaram
      força máxima realista, animações declaram prioridade, peso, velocidade
      e marcadores, lugar, universo e servidor estão nomeados sem confusão,
      expressões verificam posse no servidor, cargos de grupo estão em cache
      com falha tratada, contextos de entrada declaram prioridade e consumo,
      cada relógio declara a sua pergunta, erros de lógica foram isolados por
      ponto de paragem quando aplicável, servidores privados declaram preço e
      deteção, anúncios declaram elegibilidade, formato e sítio e o editor de
      avatar declara permissão, resultado e posse.
- [ ] Entrada declara janelas de graça consumidas ao usar, comando declara
      zonas mortas e curva medidas, luzes locais declaram tipo, alcance,
      ângulo e sombras, recursos essenciais declaram estado por recurso,
      ícones declaram folha e retângulo e painéis declaram nove fatias,
      rascunhos declaram dono e confirmação, interruptores declaram valor
      seguro, dono e remoção, definições de segurança estão inventariadas,
      regressões entre versões procuram-se por eliminação, clarões e
      legendas estão contados, bots declaram o corpo ao calcular caminhos,
      quedas declaram janela de graça, chaves de API declaram âmbito
      mínimo, sons declaram volume percebido e mapas declaram marco e
      ordem de ensino.
- [ ] A publicação, quando ordenada, é feita pelo Lança — Publicação, uma
      versão de cada vez, com a decisão sobre servidores antigos registada.

### 3.4. Depois de publicar

- [ ] A versão do lugar foi confirmada num servidor ao vivo antes de se
      declarar a correção disponível para teste.
- [ ] As primeiras sessões foram comparadas com a versão anterior no mesmo
      segmento: percentis do cliente, heartbeat, ping, memória e erros novos.
- [ ] Erro novo ou percentil degradado entra no registo com a versão que o
      introduziu, a classe do gargalo e um teste ou gate novo que o teria
      apanhado.
- [ ] O veredicto ao vivo do o diretor, com fotografia ou vídeo quando aplicável,
      fecha ou reabre a tarefa. Relatório interno sozinho nunca fecha
      jogabilidade.
- [ ] Se o o diretor não conseguir entrar ou usar o jogo, aplica-se a regra de
      rollback completo: restaurar, publicar e reiniciar servidores. Se ele
      conseguir entrar e usar várias coisas, corrigem-se apenas os pontos
      partidos.
- [ ] As notas do Bug e este conhecimento ativo são atualizados apenas com o
      que a medição ou o teste ao vivo provou ser melhor. O que foi apenas
      encontrado continua marcado como hipótese, lacuna ou método proibido.

---

## 4. Referências às pesquisas

Este conhecimento ativo resume e operacionaliza as três fontes seguintes, que
continuam a ser o registo completo das evidências, das fichas em branco e das
lacunas:

- `[caminho interno removido]` — memória anterior do Bug: estado
  conhecido do jogo, diagnóstico existente centrado no servidor, números
  históricos da sessão registada, trabalho já feito contra o lag, pesos
  conhecidos por mapa e a grande falta da medição do FPS do cliente.
- `[caminho interno removido]` — pesquisa de melhoria
  de 2026-12-12: medição do cliente com percentis, orçamentos por sistema,
  streaming, emissores, loops, diagnóstico contínuo com carimbo de versão,
  deteção de embate por segmento, prevenção de regressões em camadas,
  eficiência da equipa e roteiro priorizado, com fontes oficiais e
  comunitárias citadas.
- `[caminho interno removido]` — pesquisa contínua de
  2026-12-12, ciclos 1 a 29: fichas de medição do cliente e protocolo mínimo,
  memória e fugas por ciclos, rede e replicação, física e contactos, GUI e
  texto, áudio por custo e permissão, marketplace por orçamento e scripts,
  dados e loja sem perda silenciosa, telemetria com impressão digital e
  amostragem que guarda sempre os erros, gates com chão de ruído e piso de
  amostra, atributos e estado com um só dono, pré-visualizações
  tridimensionais na interface, sombras globais e hora do dia, etiquetas de
  nome e de vida sem duplicação, Luau moderno com tabelas congeladas,
  semântica de `task.spawn`, `task.defer` e `task.wait`, vídeo com orçamento
  de memória e de som, vento global partilhado, modificadores de
  pathfinding, tamanho do servidor como orçamento, malhas de dupla face,
  propriedades físicas ponderadas, ecrã de carregamento em `ReplicatedFirst`,
  balões de conversa com limites próprios, movimento de peças em lote, trilhas
  e feixes com orçamento de segmentos, detetores de clique e de arrasto
  validados no servidor, tabelas de classificação com leitura em cache, grafo
  de áudio com efeitos partilhados, limiar de adoção de arquitetura de
  entidades e componentes, escada de verificação fora do Studio, explosões
  configuradas antes de detonarem, clonagem por nascimento nos contentores de
  arranque, custo da própria verificação de visibilidade, malhas com ossos e
  colisão que não segue o aspeto, projéteis simulados por segmentos, zonas com
  precisão escolhida pela consequência, construção de texto sem cópias
  quadráticas, oclusão da câmara como decisão de leitura e de custo, cursos e
  vídeos gratuitos com data de validade, propriedades de streaming gravadas no Studio e modos de integridade e de saída, sinais diferidos com limpeza capturada antes da destruição, filas de DataStore com códigos de descarte, transformação pura de `UpdateAsync`, fecho do servidor com prazo partilhado, recuperação por versões, quotas e prazos do `MemoryStoreService`, contadores honestos de pré-carregamento, eventos de análise com cardinalidade limitada, escrita falhada que pode ter acontecido e custo contado por multiplicação, compressão nativa com guarda contra
  descompressão abusiva, conversa por canais sem yield nos callbacks,
  vibração do comando com desligamento garantido, áreas seguras da interface
  declaradas por ecrã, ordenação com desempate, funis e economia com
  semântica própria, campo de visão dependente da proporção do ecrã,
  colocação exata pelo pivô, módulos sem ciclos, texto contado por grafemas,
  rajadas de partículas no orçamento, marcadores de animação como relógio da
  apresentação, notificações com adesão prévia, chamadas ao núcleo com
  repetições limitadas, estado pendente contra estado ativo nas notas de
  versão, alcunhas de módulos, modularidade em beta, entrada direta em
  servidores reservados, câmara ortográfica em beta, anúncios com
  recompensa, variantes de material pelo nome, carregamento de recursos só
  no servidor, caixas de texto, equipas pela cor, tabelas JSON com forma
  única, domínios da plataforma inacessíveis por HTTP, geradores aleatórios
  por sistema, interações de proximidade validadas no servidor, efeitos de
  pós-processamento por ecrã inteiro, atmosfera, céu e nuvens como objetos
  únicos, terreno em voxels, mapas físicos contados em memória, cinemática
  inversa e cabeças dinâmicas por personagem, malhas e imagens editáveis
  com orçamento do cliente, inatividade e ausência declarada, reinício
  diário declarado, acessibilidade verificada, retratos em cache, segredos
  no cofre, tradução automática controlada por elemento, controlos pela
  entrada preferida, transparência local com reposição, testes nativos do
  Studio, registo de alterações anulável, ferramentas equipáveis, escala de
  avatar, listas com deslocamento, âncoras e restrições de interface,
  sequências com envelope, modos por aparelho, restrições mecânicas,
  atenuação de som, nascimento e proteção, fecho de janela de compra,
  convites sociais, interruptores da interface do núcleo, comunicação
  interna no mesmo lado, assentos e veículos, treliças escaláveis, páginas
  de interface, restrições de movimento modernas, mistura de animações por
  prioridade e por peso, vários lugares numa experiência, expressões
  corporais com posse verificada, cargos de grupo com cache, contextos de
  entrada, três relógios, depuração por pontos de paragem, servidores
  privados, anúncios dentro do jogo, editor de avatar com permissão e
  resultado, entrada perdoada por janelas de graça, zona morta e curva do
  comando, luzes locais pela forma da fonte, estado de obtenção por
  recurso, folha de ícones e nove fatias, rascunhos de script confirmados,
  interruptores de funcionalidade com valor seguro, definições de
  segurança inventariadas, procura binária de regressões, limite de
  clarões e legendas, corpo do bot declarado, janela de graça após queda,
  chaves de API com âmbito mínimo, volume percebido nivelado, mapas que
  orientam por marcos visuais, e lacunas que continuam por medir.

As fontes primárias citadas dentro dessas pesquisas são, em primeiro lugar, os
documentos oficiais de criador da Roblox sobre identificação de problemas de
desempenho, MicroProfiler, Developer Console, Scene Analysis, uso de memória,
Script Profiler, streaming, emissores de partículas e modos de teste. As
fontes comunitárias e os repositórios de conhecimento citados nas pesquisas
servem como hipóteses e listas de verificação; qualquer número crítico vindo
delas tem de ser confirmado nos documentos oficiais, no Creator Hub ou em
medição própria antes de se tornar regra do projeto.

## 5. Lacunas que continuam abertas

- O tempo de frame real da PlayStation e do telemóvel, por mapa, fase, versão
  e qualidade, continua por medir. As fichas de medição existem e continuam em
  branco, e nenhuma regra deste documento substitui essa medição.
- As contagens totais por lobby e por mapa, incluindo instâncias, partes,
  triângulos, draw calls por vista, luzes com sombra, emissores no pior caso e
  corpos por personagem, continuam por registar.
- Os valores atuais das propriedades de plataforma do lugar, incluindo
  streaming, iluminação, solver de física, replicação física e comportamento
  de destruição de personagem, continuam por auditar sem alterar o jogo.
- O acesso legível a sobreposições de desempenho na PlayStation e a
  disponibilidade real dos painéis do Creator Hub para este jogo continuam por
  confirmar ao vivo e na conta.
- A flag de manutenção dos mapas do pré-carregamento continua por rever com
  autorização, porque os modelos já estão embutidos e a flag ficou ligada.
- Os valores atuais do ciclo 14 continuam por auditar sem alterar o jogo:
  objetos de valor e atributos que mudam por segundo, molduras de
  pré-visualização visíveis, sombras globais, prioridade de iluminação e hora
  do dia animada, etiqueta de nome e de vida por tipo de personagem, tabelas
  de configuração por congelar, funções antigas de espera e temporizadores
  sem pega de cancelamento, vídeos e quantos tocam ao mesmo tempo, emissores
  sensíveis ao vento, modificadores de pathfinding por mapa, limite de
  jogadores e custo por personagem adicional, malhas de dupla face por mapa,
  propriedades físicas e os seus pesos, conteúdo e peso de `ReplicatedFirst`
  e valores reais dos balões de conversa, incluindo a duração por defeito
  sobre a qual as fontes divergem.

- Os valores atuais do ciclo 15 continuam por auditar sem alterar o jogo:
  trilhas e feixes por personagem e segmentos no pior caso, detetores de
  clique e de arrasto por mapa e validações no servidor, cadência e pedidos
  das tabelas de classificação e idade da cópia mostrada, nós e fios do grafo
  de áudio e ouvintes simultâneos, entidades atualizadas por frame que
  justificariam ou recusariam uma arquitetura nova, degraus de verificação
  fora do Studio já disponíveis para a equipa, explosões e peças soltas dentro
  do raio, scripts e interfaces clonados em cada nascimento, peças pequenas
  por mapa e custo da verificação de visibilidade, ossos e influências dos
  modelos animados, projéteis simulados e objetos reutilizados, zonas e a sua
  cadência de deteção, construções de texto grandes em caminhos quentes, modo
  de oclusão da câmara nos esconderijos e telhados dos mapas, e idade e
  confirmação oficial do material de cursos e vídeos usado pela equipa.

- Os valores atuais do ciclo 16 continuam por auditar sem alterar o jogo:
  fração do tempo passada em frames maus por mapa e por dispositivo, ping em
  repouso e sob carga na ligação do o diretor, piores infratores de contagem
  nomeados por caminho no lobby e em cada mapa, contadores de telemetria
  construídos e descartados quando ela existir, fidelidades de desenho e de
  colisão e nível de detalhe gravados nos modelos e nos modelos de clonagem,
  limites de DataStore por servidor configurados no arranque, luzes com sombra
  que se movem e o alcance de cada uma, modo de verificação de tipos dos
  scripts de fronteira, e nomes reais dos âmbitos de replicação numa captura
  do servidor.

- Os valores atuais do ciclo 17 continuam por auditar sem alterar o jogo:
  valores gravados das propriedades de streaming e modos de integridade e de
  saída, valor de `Workspace.SignalBehavior`, avisos de fila e códigos de
  descarte de DataStore já ocorridos, efeitos secundários dentro de
  transformações de `UpdateAsync`, gravações no fecho do servidor, chaves com
  e sem versionamento, estado entre servidores em `MemoryStoreService`, lista
  de recursos essenciais pré-carregados e os seus estados de obtenção, e
  contas multiplicativas dos loops por frame existentes.

- Os valores atuais do ciclo 18 continuam por auditar sem alterar o jogo:
  mensagens entre servidores e receção por tópico, teleporte entre lugares e
  chegada confirmada, destaques criados e retirados por ronda, tetos de
  comprimento e de bytes dos remotes, grupos de colisão e a sua matriz, texto
  de jogadores e a sua filtragem, erros sem pilha capturada, consultas de
  identidade das classificações, distintivos, tradutores e chaves em falta,
  trabalhos externos sobre o orçamento partilhado e fontes de som por sistema.

- Os valores atuais do ciclo 19 continuam por auditar sem alterar o jogo:
  personagens com a máquina de estados ligada ou desligada e porquê, uso do
  preset de jogabilidade consistente ou do colisor único e modo de deteção de
  toque e de consulta, dono da aparência de cada tipo de personagem, camadas
  de roupa e soldaduras, modos alfa dos modelos com recorte, modos de emissão
  e prisão de partículas por efeito, tweens que disputam a mesma propriedade,
  massas e forças das restrições de movimento, altura de destruição e
  gravidade gravadas e cota mais baixa de cada mapa, tabela de ações de
  entrada e casos de cancelamento, disponibilidade das sessões de
  observabilidade na conta, tetos e ruído do relatório de erros e valores das
  definições de destruição replicada e de rejeição de eliminações.

- Os valores atuais do ciclo 20 continuam por auditar sem alterar o jogo:
  consultas com força bruta ligada, propriedade de banimento e âmbito,
  definição de conversa por voz e falantes simultâneos, leituras ordenadas em
  lote por chave, foco inicial e caminho de foco de cada painel, fiabilidade
  do histórico de registos no servidor ao vivo, ordem de ligação por etiquetas
  e comportamento do sinal de chegada com streaming, escala e pivô dos modelos
  escalados, operações de geometria e fragmentos por ronda, subscrições e
  revogação, listagens de chaves paginadas e interruptores de simulação
  acústica com as peças que bloqueiam som.

- Os valores atuais do ciclo 21 continuam por auditar sem alterar o jogo:
  dados comprimidos recebidos de clientes e tetos de tamanho descomprimido,
  canais de conversa de texto e callbacks sem yield, vibração do comando com
  suporte, duração e desligamento, área segura declarada de cada ecrã de
  interface e cálculos em píxeis com desvio somado, ordenações visíveis com
  desempate declarado, funis e eventos de economia com sessões e saldos
  finais, campo de visão e modo por dispositivo com a proporção do ecrã, via
  de colocação de cada nascimento de modelo, ciclos no grafo de dependências
  dos módulos, unidade de cada limite de texto, rajadas de partículas e
  disparos simultâneos no pior caso, marcadores por animação e o que cada um
  dispara, notificações da experiência com adesão e teto diário, e nomes
  pedidos à interface do núcleo com limite de repetições.

- Os valores atuais do ciclo 23 continuam por auditar sem alterar o jogo:
  interações de proximidade por mapa com exclusividade e validações no
  servidor, efeitos de pós-processamento ativos e o seu âmbito, valores de
  atmosfera, céu e nuvens e a distância de leitura resultante, voxels de
  terreno por mapa e escritas por ronda, mapas físicos por malha e os seus
  tamanhos, cadeias de cinemática inversa e cabeças dinâmicas por tipo de
  personagem, uso de malhas e de imagens editáveis e a definição que as
  permite, estado de ausência e limite próprio, forma do reinício diário de
  cada recompensa e de cada missão, verificação dos ecrãs nas preferências
  de acessibilidade do jogador, retratos pedidos por painel com tipo e
  tamanho, segredos externos e onde vivem, elementos protegidos de tradução
  automática e textos dinâmicos por código, e entrada preferida registada
  em cada medição com símbolos pedidos à plataforma.

- Os valores atuais do ciclo 24 continuam por auditar sem alterar o jogo:
  usos do modificador local de transparência e as suas reposições, testes
  nativos do Studio existentes e o seu estado final, ferramentas internas
  que escrevem no lugar e os seus registos de alterações, ferramentas
  equipáveis e o seu ciclo de vida, valores de escala e altura da anca por
  tipo de personagem, listas com deslocamento e a sua tela automática,
  âncoras, frações, desvios e restrições de cada ecrã, sequências e
  envelopes dos efeitos, modos de câmara e de movimento e limites de zoom
  por aparelho, restrições mecânicas por tipo e os seus limites, distâncias
  e curvas de atenuação dos sons posicionais, locais de nascimento ativos
  com cores e durações de proteção, sinais de fecho de janela de compra por
  resultado, convites sociais e grupos de jogadores, e os três interruptores
  da interface do núcleo por ecrã.

- Os valores atuais do ciclo 25 continuam por auditar sem alterar o jogo:
  eventos e funções ligáveis por lado e invocações sem tratador, assentos e veículos com ocupante, entrada contínua, controlador e dono de rede, treliças por mapa com dimensões e vias de subida, páginas por ecrã com página atual e atualizações escondidas, restrições de movimento por sistema com forças máximas, prioridades, pesos, velocidades e marcadores das trilhas, lugares da experiência com identificadores e lugar principal, expressões com posse, tempo de espera e regra de paragem, cargos de grupo consultados com cache e falhas, contextos de entrada ativos com prioridades e ligações duplicadas, relógio declarado de cada temporizador e de cada medição, erros isolados por pontos de paragem com valores vigiados, servidores privados ligados com preço e deteção, unidades de anúncio com elegibilidade, sítio e custo, e pedidos do editor de avatar com permissão, resultado e posse.

- Os valores atuais do ciclo 26 continuam por auditar sem alterar o jogo:
  janelas de entrada por ação, valores analógicos em repouso do comando do
  o diretor, luzes locais por tipo, alcance, ângulo e sombras, estados de
  obtenção dos recursos essenciais, folhas de ícones e painéis em nove
  fatias, rascunhos abertos e confirmados, interruptores de funcionalidade
  vivos com valores por defeito e datas de remoção, definições de
  segurança ligadas e os seus donos, clarões por segundo de cada efeito e
  sons com legenda, parâmetros do corpo de cada tipo de bot e bloqueios à
  frente, quedas e regressos dentro e fora da janela de graça, chaves de
  API por aplicação com âmbitos e expirações, leituras de volume percebido
  por grupo de sons e sítios onde os jogadores param e se perdem nos mapas.

- Os valores atuais do ciclo 29 continuam por auditar sem alterar o jogo:
  propriedades escritas por construções em massa e escritas recusadas,
  conjuntos de mudanças ainda por minimizar, ordem das corridas nas
  comparações já feitas, lógicas candidatas a modo sombra e os seus
  efeitos secundários, verificações sem decisão de falhar aberta ou
  fechada, etiquetas formatadas que recebem texto de jogador, prazos
  pendentes no pior caso, tabelas de pesos e sorteios por segundo,
  passagens de ecrã inteiro e camadas sobrepostas por vista, intervalos
  entre respostas por ligação, cópias de dados que podem ressuscitar
  apagados, prevalência real dos acontecimentos alarmados, suavizações
  por fração fixa e as suas taxas de referência, contactos e corpos
  acordados por mapa e decisões sem registo.

- Os valores atuais do ciclo 30 continuam por auditar sem alterar o jogo:
  fração em série dos sistemas candidatos a paralelismo, contagens de
  únicos e se precisam de estimativa ou de contagem exata, maior
  coordenada absoluta por mapa, pontos e ligações de tecidos ou cordas
  existentes, seguidores sem limites de saída declarados, medições
  ruidosas suavizadas a olho, decisões e transições dos bots no pior
  caso, espalhamentos aleatórios sem distância mínima nem semente,
  embaralhamentos atuais e o seu viés, concessões entre chaves sem lista
  de pendentes, chaves quentes de cache e expirações simultâneas,
  mutações sobreviventes nas regras puras, ajuda à mira existente por
  entrada, contadores de tentativas sem resultado raro e tamanho,
  distância e número de escolhas dos ecrãs principais.

## Auditoria obrigatória antes de publicar (o diretor, 2026-12-12)
Ordem integral do o diretor: “Imagina, ele deveria fazer isto a partir do momento em que a atualização está feita, seja ela qual for, e o o outro criador tem ela, a atualização vai ser, vai ser vai ter que ser corrigida se tiver algum bug, quem é que vai fazer isso? O bug ou seja, o bug existe existe para detetar bugs nas atualizações, ok? Mas ele tem que detetar o bug antes da atualização ser atualizada ou seja esse é o intuito todo certo? Então acho que devíamos começar a fazer as coisas de uma maneira melhor tenta lá perceber isso e fazer as as coisas com ele ou a mecânica do processo de fazer atualizações dentro do estúdio porque ele devia conseguir detetar o o bug antes de o jogo ser atualizado, para eu não estar a jogar com o jogo bugado.”
O Bug — Desempenho, lag e erros é o auditor independente de todas as versões candidatas: recebe do Lança — Publicação a versão guardada exata, corre as quatro portas do processo, incluindo pelo menos trinta nascimentos simulados com as invariantes do corpo todas juntas, e emite veredito escrito «APROVADO» ou «BLOQUEADO» em `bug/auditorias/AUDITORIA-v<versao>.md`. O Bug — Desempenho, lag e erros não corrige o código da versão que audita, falha fechado na dúvida e repete a auditoria completa depois de qualquer correção. Depois de publicar, lê o DataStore do primeiro servidor novo como rede de segurança, dizendo sempre que essa leitura não substitui a auditoria anterior nem o teste ao vivo do o diretor.
O processo completo está em `[caminho interno removido]` e é obrigatório antes de qualquer publicação, sem exceção para correções urgentes. Só o o diretor pode autorizar uma exceção expressa, registada por escrito na auditoria da versão.

## Conhecimento partilhado registado em 2026-12-12

Ordem integral do o diretor: “Então, está em ti o livre-arbítrio de escolher quem é que partilha o quê com quem, ok? Se por alguma razão imagina tens a a glow a trabalhar com o Icon ou a Diva a trabalhar com o Icon e eles precisam de partilhar conhecimento partilha. E vamos seguir por aí.”

Mapa central obrigatório: `[caminho interno removido]`. Receber conhecimento de outra área não transfere a propriedade dessa área nem autoriza alterar ficheiros fora da tarefa atribuída. Quando uma tarefa atravessa áreas, os agentes trocam conclusões antes de fechar o pacote e registam divergências para decisão do Kurama — Gerente e coordenador, com coordenação do Zé — Subgerente.

### Conhecimento recebido de todas as áreas

1. Movimento correto exige raiz assente, altura da anca derivada do corpo real e nunca a 0, estado fora de queda livre sobre chão sólido, corredor a 94, apanhador a 102, salto a 14 e impulso a 140.
2. Interface correta mantém posicionamento aprovado, botões da direita iguais aos da esquerda, ícone principal dentro da caixinha, clique com efeito real e TagGUI com 180 ou menos nomes locais de topo.
3. Lógica correta põe servidor a decidir resultado, prémio, preço, chance, saldo e gratuidade do dono. O cliente apenas mostra e anima.
4. Modelos físicos vêm do marketplace com fotografia e aprovação. Folhas não colidem, estátuas colidem apenas na própria estátua e bases enterradas não mostram quadrado.
5. Decoração do lobby fica virada para o centro e para a fonte, nunca para a parede.
6. Efeitos têm orçamento, não escondem corpo nem delineados e mantêm aura presa ao peito com anel do chão separado.
7. Música não depende apenas do evento de fim da faixa e precisa de vigia de recuperação.
8. Nenhum preço, produto, percentagem ou recompensa inventados pode passar. Bloqueio é sempre comunicado com o motivo exato.

## Detetar, explicar, ensinar e verificar — 2026-12-12

Ordem integral do o diretor: “Mas, imagina, o bug devia detectar os bugs. Explicar porque é que eles existem e porque é que eles estão a causar o bug. E quem deveria fazer, a correção seria a pessoa o agente indicado à área. Eu acho. E o bug ensinava ou explicava, sei lá.”

1. O Bug — Desempenho, lag e erros deteta o erro exato e nunca entrega apenas o sintoma: explica porque é que o erro existe, o mecanismo pelo qual ele causa o sintoma, o impacto medido com números, a invariante partida e a prova recolhida.
2. O Bug — Desempenho, lag e erros ensina o agente indicado para a área, indicando o comportamento correto esperado e aquilo que a correção tem de provar.
3. O Bug — Desempenho, lag e erros não corrige o código que está a auditar, porque a auditoria tem de continuar independente.
4. Depois de o agente da área corrigir e de o Lança — Publicação guardar uma candidata nova, o Bug — Desempenho, lag e erros verifica a nova candidata nas 4 portas completas e emite veredito escrito novo.

## Correção dos erros diagnosticados pelo Bug — 2026-12-12

Ordem integral do o diretor: “Mas, imagina, o bug devia detectar os bugs. Explicar porque é que eles existem e porque é que eles estão a causar o bug. E quem deveria fazer, a correção seria a pessoa o agente indicado à área. Eu acho. E o bug ensinava ou explicava, sei lá.”

Quando o Bug — Desempenho, lag e erros bloquear uma candidata por um erro desta área, ele explica a causa, o mecanismo que causa o sintoma e o impacto medido, e ensina o comportamento correto esperado. Quem corrige é o agente indicado para esta área, apenas nos ficheiros e nas linhas da tarefa, registando a aprendizagem no conhecimento ativo. Depois da correção, o Lança — Publicação guarda uma candidata nova e o Bug — Desempenho, lag e erros verifica essa nova candidata nas 4 portas completas antes de qualquer publicação.

## Bloqueios do Bug partilhados — lista de verificação da área

**Registado em 2026-12-12, por ordem do o diretor.** Ordem integral: “Então se a atualização foi bloqueada, e só o bug, só o bug é que sabe porque é que foi bloqueada, certo? Ela foi bloqueada, ele vai mandar para trás, eles não vão saber fazer. se calhar o melhor seria o bug partilhar o conhecimento dele com todos, os outros agentes. Achas que isso seria, uma coisa a ser feita, porque assim, todos têm o conhecimento do, do que não fazer, certo? Ou ia interferir com o, o que eles já sabem e não ia correr bem?”

O Bug — Desempenho, lag e erros partilha o conhecimento dos bloqueios com todos os agentes, para cada um saber o que não fazer e o que tem de provar antes de entregar o pacote. Isto não interfere com o conhecimento da área: a ordem de prioridade é regras do o diretor em primeiro lugar, conhecimento ativo da própria área em segundo lugar e esta lista de bloqueios em terceiro lugar. Receber esta lista não transfere a propriedade de nenhuma área, não autoriza alterar ficheiros fora da tarefa atribuída e não transforma nenhum agente em auditor. Quem audita continua a ser só o Bug — Desempenho, lag e erros, e quem corrige continua a ser o agente dono da área. O catálogo comum completo dos 15 bloqueios, com causa, mecanismo e prova exigida, está em `[caminho interno removido]` e tem de ser lido antes de qualquer tarefa que toque no jogo.

Antes de entregar qualquer pacote, este agente cumpre e regista com números a lista de verificação própria abaixo. Relatório sem números é prova em falta e bloqueia a candidata nas 4 portas.

### Lista de verificação de Bug — Desempenho, lag e erros

1. Cada bloqueio entregue com causa, mecanismo, impacto medido com números, versão guardada exata, ficheiros e linhas envolvidos e invariante partida.
2. Ensinar o agente da área com o comportamento correto esperado e com aquilo que a correção tem de provar, sem escrever a correção do código auditado.
3. Auditoria sempre contra a versão guardada exata, 2 vezes, com 0 verificações falsas nas 2 corridas, manifesto completo, pelo menos 30 nascimentos simulados e orçamento de desempenho escrito.
4. Falha fechada na dúvida: teste falhado, prova em falta, ferramenta falhada ou HTTP 429 produzem veredito «BLOQUEADO», sem repetir pedidos a martelar.
5. Depois da correção, repetir as 4 portas completas na candidata nova, sem auditoria parcial só da parte corrigida.
6. Cada bloqueio novo acrescentado ao catálogo comum e à lista de verificação do agente da área, para o mesmo erro não voltar por desconhecimento.
7. Depois de publicar, ler o DataStore do primeiro servidor novo e confirmar etiqueta, cintura, raiz, estado, velocidade, salto, erros, fotogramas por segundo e ping.

Se algum ponto desta lista não puder ser cumprido ou provado, o agente regista isso no relatório do pacote antes de entregar, em vez de declarar o pacote pronto. Prova em falta bloqueia a candidata, e declarar pronto sem prova é o erro que esta partilha existe para acabar.

## Partilha integral do conhecimento do Bug — Desempenho, lag e erros — 2026-12-12

Ordem integral do o diretor: “Ok, então eu tenho que compartilhar tudo o que ele sabe com todos os agentes.”

Todo o conhecimento ativo do Bug — Desempenho, lag e erros passou a estar reunido, sem resumo, em `[caminho interno removido]`, juntamente com o processo obrigatório de auditoria, o mapa de conhecimento partilhado e as auditorias escritas. Todos os agentes receberam no respetivo `CONHECIMENTO-ATIVO.md` a obrigação de ler o compêndio e a checklist universal de 30 pontos. Sempre que o Bug — Desempenho, lag e erros aprender, corrigir ou auditar alguma coisa nova, o compêndio e as checklists têm de ser atualizados na mesma tarefa, para a partilha nunca ficar desatualizada.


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

## Aprendizagem do clone de curso de 2026-12-12 — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas estudadas neste ciclo: o módulo "Performance" do curso "Luau and Roblox Development", a página oficial "Improve performance" da documentação da Roblox, o tutorial "The Optimization Process" do Unity Learn e o tutorial "Profiling Tools" do Unity Learn, de 30 minutos. O registo completo, com cursos encontrados, concluídos e pendentes, está em `[caminho interno removido]`. Nenhum certificado foi obtido nem fingido, nenhuma conta foi criada e nada foi publicado.

1. **Ficha de experiência de desempenho em 5 campos.** Cada otimização proposta pelo Bug — Desempenho, lag e erros passa a trazer, na mesma ficha, a ação repetível executada, o aparelho e a qualidade gráfica usados, a linha de base medida antes da mudança, a única variável mudada e a medição posterior no mesmo cenário, com o resultado visível confirmado ao lado do número. Esta ficha é melhor do que um relatório solto de números porque impede as 3 falsificações mais comuns: comparar cenários diferentes, mudar 2 variáveis ao mesmo tempo e declarar vitória num número enquanto a funcionalidade aprovada desapareceu.
2. **Classificação da instabilidade antes da quarentena.** Um teste que passa e falha sobre o mesmo código é primeiro classificado pela causa provável, entre estado partilhado, tempo de relógio, aleatoriedade sem semente, rede, ordem de execução e ambiente, com a contagem de corridas e de falhas registada, e só depois ganha dono e prazo de correção. Repetir até passar, apagar o teste ou escondê-lo das 4 portas continua proibido, e a classificação nunca transforma falta de prova em aprovação.
3. **Editor não é aparelho.** Medições feitas em ambiente de edição são triagem, e a medição que decide é a do aparelho real de destino ou a telemetria agregada do cliente real, porque o editor esconde exatamente o custo que o telemóvel e a PlayStation mostram. Esta regra reforça, sem a substituir, a regra anterior sobre números do Studio.


## Adições do clone de curso agrupado — 2026-12-12

As 3 regras seguintes foram promovidas a partir dos cursos públicos gratuitos registados em `[caminho interno removido]`, porque acrescentam obrigações novas ao método anterior. Elas não apagam nem substituem as regras anteriores, não alteram o jogo, não publicam nenhuma versão e não afirmam prova ao vivo.

1. Antes de propor paralelismo, o Bug — Desempenho, lag e erros deve declarar o trabalho total e o caminho crítico dependente, porque só a parte fora do caminho crítico pode ser repartida. Paralelizar sem essa conta pode acrescentar sincronização, replicação e erros de corrida sem reduzir o tempo que o jogador sente.
2. Antes de micro-otimizar uma função quente, o Bug — Desempenho, lag e erros deve aplicar a lista de fazer menos trabalho, por esta ordem: eliminar trabalho inútil, pré-computar o que não muda, criar um caminho rápido para o caso comum, agrupar trabalho repetido e só depois afinar a função que resta. Otimizar trabalho que devia desaparecer é desperdício e esconde a causa maior.
3. Os dados quentes lidos em conjunto devem ser organizados para localidade, isto é, devem ficar próximos na mesma estrutura e ser percorridos em ordem previsível, em vez de obrigar a saltos repetidos entre tabelas e instâncias distantes. A prova continua a ser a medição no aparelho e no cenário reais, porque localidade sem medição é apenas uma hipótese.

### Verificações acrescentadas à checklist

- [ ] Eu declarei o trabalho total e o caminho crítico dependente antes de propor qualquer paralelismo.
- [ ] Eu apliquei a lista de fazer menos trabalho, por ordem, antes de propor qualquer micro-otimização.
- [ ] Eu organizei os dados quentes para localidade ou declarei por que razão isso não se aplica, e confirmei o efeito por medição no aparelho e no cenário reais.


## Regra obrigatória: clones de curso e de pesquisa nunca param enquanto houver cursos por tirar ou por acabar — 2026-12-13

Ordem integral do o diretor: «Imagine a steel tem cursos por tirar ou por acabar eu não quero que eles parem de de que eles parem a pesquisa nenhum deles todos os colones se têm cursos para tirar eles têm que acabar esses cursos ponto final»

1. Nenhum clone de curso e nenhum clone de pesquisa pode parar enquanto existir um curso da área do agente por tirar, um módulo por estudar, um exercício público por fazer ou uma fonte de pesquisa relevante por verificar. Terminar um ciclo não é terminar o curso: no fim de cada ciclo, o clone regista exatamente onde ficou e o ciclo seguinte continua do módulo seguinte, sem recomeçar do zero e sem repetir como novo o que já foi concluído.
2. Todos os agentes mantêm o seu clone de curso ativo em ciclos sucessivos. Se o agente principal estiver ocupado, o clone continua em paralelo; estar ocupado nunca é razão para a pesquisa ficar parada. Quando um curso acabar, o clone passa ao curso seguinte da lista e, quando a lista conhecida acabar, procura cursos novos da área dentro e fora do Roblox.
3. Cada clone mantém um registo verificável por curso, com nome, fonte, módulos ou lições concluídos, módulos ou lições que faltam, exercícios feitos, estado atual e próxima unidade. Nenhum curso é dado como acabado sem prova de que todas as unidades acessíveis foram concluídas, e nenhuma aprendizagem entra no conhecimento ativo se não for comprovadamente melhor do que o método anterior.
4. A pesquisa também não para no fim de um relatório. Cada ciclo deixa a próxima pergunta, a próxima fonte e a próxima unidade registadas, para o ciclo seguinte começar de imediato. Quem coordena, o Kurama — Gerente e coordenador e o Zé — Subgerente, verifica os registos e lança novo ciclo sempre que um clone terminar um ciclo com cursos ou pesquisa por acabar.
5. Cursos que exigem conta, inscrição, admissão, subscrição ou pagamento não são fingidos como concluídos e nenhuma conta é criada nem nenhum pagamento é feito sem autorização expressa do o diretor que nomeie essa ação. Enquanto essa autorização não existir, o clone continua sem parar por todo o conteúdo público e gratuito acessível, regista a barreira exata e mantém o curso na lista de pendentes; essa barreira nunca é razão para parar os outros cursos nem a pesquisa.
6. O registo em tempo real continua leve e apenas nos marcos de início, conclusão de fase, bloqueio e fim de ciclo, para nunca atrasar o estudo. Esta regra não transfere áreas, não autoriza alterações fora da tarefa, não dispensa a auditoria do Bug — Desempenho, lag e erros nem os avisos antes e depois de publicar.

## Aprendizagem do clone de curso de 2026-12-13 — Bug — Desempenho, lag e erros

Fonte comunitária lida integralmente: módulo 32 da Luau Academy, «Performance & Optimization», cruzado com a documentação oficial da Roblox sobre melhorar desempenho e com a referência oficial de `UnreliableRemoteEvent`. O registo completo está em `[caminho interno removido]` e em `[caminho interno removido]`. Só entrou a regra seguinte, porque o restante conteúdo confirmado já estava registado com mais profundidade e porque o multiplicador de velocidade do código nativo afirmado pela fonte comunitária não foi confirmado oficialmente.

1. **Estacionar uma reserva reutilizável não é escondê-la de graça.** Cada reserva declara o lado onde vive, o pai onde os objetos estacionados ficam, se replicam, se fazem transmissão por distância, se colidem, se podem ser tocados e se respondem a consultas, e quantas instâncias estacionadas existem no pior caso. Mover peças para longe dentro do `Workspace` não apaga nenhum destes custos e não é adotado como forma barata de esconder sem medição que o prove no cenário real, com a contagem de instâncias, a replicação e as consultas registadas antes e depois. Isto completa a regra anterior das reservas reutilizáveis, que limitava tamanho, reposição e geração, mas não obrigava a declarar o custo do estacionamento.

### Verificação acrescentada à checklist

- [ ] Eu declarei lado, pai, replicação, transmissão por distância, colisão, toque, consultas e número de objetos estacionados de cada reserva reutilizável, sem tratar distância como invisibilidade gratuita.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas estudadas neste ciclo: as unidades 9, 10, 11, 12 e 13 do curso «Intro to C++ Game Programming» em https://cursa.app/en/free-course/intro-to-c-game-programming-ebdg , cruzadas com as notas públicas do curso COMP 4300 da Memorial University em https://happywalkers.github.io/2026/10/10/comp4300-game-programming.html , e o tutorial «HTML5 Canvas Game Performance: Find and Fix Lag» em https://spicyyoghurt.com/tutorials/javascript/game-performance . O registo completo está em `[caminho interno removido]` e em `[caminho interno removido]`. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi fingido, nada foi publicado e as 4 portas de auditoria não foram enfraquecidas. Só entraram as 3 regras seguintes, porque o restante conteúdo confirmado já estava registado com mais profundidade, porque os multiplicadores de velocidade do tutorial são medições dos aparelhos dos autores e porque o painel que desliga sistemas um a um ficou como hipótese, uma vez que desligar um sistema muda o comportamento e o profiler com etiquetas próprias já atribui o custo sem essa alteração.

1. **Mudanças estruturais esperam pela fronteira do frame.** Em listas percorridas por frame, como bots, projéteis, efeitos e zonas, as entidades novas esperam numa fila de entrada, as entidades destruídas são primeiro marcadas como mortas e a entrada e a remoção reais acontecem num ponto único e declarado do frame, nunca a meio da iteração que as está a percorrer. Remover ou inserir a meio da iteração salta elementos, processa elementos 2 vezes ou invalida a travessia, e estes erros aparecem como bot que não atualiza, apanhar falhado ou efeito que fica vivo sem dono. Isto completa as regras anteriores de limpeza e de reservas reutilizáveis, que obrigavam a desligar ligações e a limpar tabelas, mas não declaravam o momento seguro da mudança estrutural.
2. **Lista densa sem ordem remove por troca com o último elemento.** Quando a ordem de uma lista percorrida por frame não interessa, e isso fica declarado na ficha do sistema, a remoção troca o elemento removido com o último elemento e encurta a lista, pagando 1 escrita em vez de deslocar todos os elementos seguintes. No exercício prático deste ciclo, fora do jogo, remover 10000 elementos de uma lista de 20000 demorou 22,448 milissegundos deslocando e 1,585 milissegundos trocando, o que prova apenas a ordem de grandeza do algoritmo e não é medição de Luau. Quando a ordem interessa, como numa fila de espera ou numa sequência de animação, a troca é proibida e a remoção ordenada declara o seu custo.
3. **Recurso partilhado tem dono, tempo de vida e contagem por identificador único.** Cada textura, imagem, som ou animação declara o dono, o tempo de vida e o número de instâncias que o usam, e a contagem faz-se por identificador único em todo o lugar, ao lado do número de instâncias que apontam para ele. A mesma imagem carregada com identificadores diferentes conta como recursos diferentes em memória, e um recurso destruído com utilizadores vivos parte o desenho ou o som sem erro claro. Carregar 1 vez e partilhar é a regra, e duplicar um recurso exige justificação escrita com os 2 números, identificadores únicos e instâncias utilizadoras. Isto completa a regra anterior do orçamento de modelos, que contava texturas únicas por modelo, mas não obrigava à contagem em todo o lugar nem à declaração do dono e do tempo de vida.

### Verificações acrescentadas à checklist

- [ ] Eu declarei a fronteira do frame onde entradas e remoções estruturais acontecem, com fila de entrada e marca de morto, sem mudar a lista a meio da iteração.
- [ ] Eu declarei se a ordem de cada lista densa interessa ou não interessa, e usei remoção por troca com o último elemento apenas onde a ordem não interessa.
- [ ] Eu contei recursos por identificador único em todo o lugar, com dono, tempo de vida e número de instâncias utilizadoras, e justifiquei por escrito qualquer duplicação.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 2 — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas estudadas neste ciclo: as unidades 14, 15, 16, 17, 21 e 22 do curso «Intro to C++ Game Programming» em https://cursa.app/en/free-course/intro-to-c-game-programming-ebdg , cruzadas com as notas públicas do curso COMP 4300 da Memorial University em https://happywalkers.github.io/2026/10/10/comp4300-game-programming.html , e o módulo 33 da Luau Academy, «Design Patterns & Clean Code», em https://lua-academy.netlify.app/learn/patterns/ . O registo completo está em `[caminho interno removido]` e em `[caminho interno removido]`. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi fingido, nada foi publicado e as 4 portas de auditoria não foram enfraquecidas. A confirmação contra a documentação oficial da Roblox esteve bloqueada nesta ferramenta de leitura neste ciclo, por isso nenhum teto comunitário de partículas entrou como limite oficial. Só entraram as 3 regras seguintes, porque o custo por píxel dos shaders, a gravação atómica, a separação entre bloquear movimento e bloquear visão, o desenho orientado por dados e a lista de revisão já estavam registados com mais profundidade.

1. **Direção local dos bots separada da procura global, com chegada sem oscilação.** A direção local declara velocidade desejada, correção máxima por segundo, raio de chegada com redução de velocidade e zona morta de paragem, separada da procura de caminho global. Sem redução na chegada, o bot ultrapassa o alvo, inverte a direção e oscila, e cada oscilação pode disparar novas procuras e novas animações. No exercício prático deste ciclo, fora do jogo, com alvo a 100 studs, velocidade máxima de 94 studs por segundo e 600 frames a 60 frames por segundo, a chegada com redução terminou em 100,000 studs com 0 inversões de direção, enquanto a velocidade constante com inversão ao passar o alvo produziu 536 inversões nos mesmos 600 frames, o que prova apenas o mecanismo e não é medição de Luau. A oscilação mede-se por inversões de direção por minuto e por novas procuras por minuto, ao lado do custo por bot e da taxa de pensamento. Isto completa as regras anteriores de procura de caminho e de taxas de pensamento, que contavam regiões, ligações e reconstruções, mas não declaravam a camada local de chegada nem a métrica de oscilação. Isto é matéria do Bote — Bots e do Carlo — Movimentação; o Bug — Desempenho, lag e erros conta inversões, procuras e custo.
2. **Limpeza por registo único do dono, em ordem inversa, idempotente e com reposição.** Cada objeto que cria ligações, instâncias, threads ou mudanças de estado regista tudo num único registo de limpeza do dono, limpo em ordem inversa da criação, com destruição idempotente que pode ser chamada 2 vezes sem erro e com reposição dos valores alterados capturados antes da mudança, como velocidade, transparência ou estado. A limpeza tem de ser segura mesmo quando é chamada de dentro da própria thread temporizadora do objeto, porque o temporizador que termina a habilidade é muitas vezes quem chama a destruição. Isto completa a regra anterior de desligar ligações no fim de vida, que obrigava a registar e a desligar, mas não declarava a ordem, a idempotência, a reposição do estado alterado nem a segurança de destruir a partir da própria thread.
3. **Efeito repetido declara a representação e nunca é 1 instância ou 1 script por partícula.** Cada efeito repetido declara antes de entrar se vive como emissor do motor, fita, lote de dados ou instâncias individuais, com o número de itens vivos no pior caso e o custo por item de cada representação. Itens muitos, iguais e de vida curta, como partículas, faíscas e detritos, vivem como dados desenhados pelo motor, porque 100, 1000, 10000 e 100000 itens custam esse mesmo número de instâncias ou de scripts na representação individual e custam 1 emissor ou 1 lote na representação por dados. Instâncias individuais para itens repetidos exigem justificação escrita com o teto contado, incluindo o crescimento com jogadores, bots e habilidades ao mesmo tempo. Isto completa as regras anteriores de orçamento de partículas, de movimento em lote e de teto de peças repetidas, que contavam partículas vivas e escritas por frame, mas não obrigavam a declarar a representação nem proibiam a representação individual por item. Isto é matéria da Glow — Efeitos visuais; o Bug — Desempenho, lag e erros conta itens, representação e chamadas de desenho.

### Verificações acrescentadas à checklist

- [ ] Eu declarei velocidade desejada, correção máxima, raio de chegada e zona morta da direção local dos bots, e medi inversões de direção e novas procuras por minuto.
- [ ] Eu registei ligações, instâncias, threads e mudanças de estado num único registo de limpeza do dono, com ordem inversa, destruição idempotente e reposição dos valores alterados.
- [ ] Eu declarei a representação de cada efeito repetido, com itens vivos no pior caso, sem 1 instância ou 1 script por partícula, faísca ou detrito.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 3 — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas estudadas neste ciclo: o módulo 34 da Luau Academy, «Professional Tooling», em https://lua-academy.netlify.app/learn/tooling/ , e o módulo 35, «Capstone: Build Coin Rush», em https://lua-academy.netlify.app/learn/capstone/ . O registo completo está em `[caminho interno removido]` e em `[caminho interno removido]`. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido, nada foi construído no jogo nem no Studio, nada foi publicado e as 4 portas de auditoria não foram enfraquecidas. Só entraram as 3 regras seguintes, porque a lógica pura testável, a análise estática, a limpeza por jogador, a validação de remotes, a dívida de tempo de vida dos objetos temporários e a medição de memória durante 10 minutos já estavam registados com mais profundidade. Como as 3 regras são relevantes para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa.

1. **Teste e produção têm espaços de dados separados e verificados pelo nome.** Qualquer teste que escreva dados, teste de carga ou falha injetada corre num lugar ou numa experiência de teste distinto e com nomes de armazenamento distintos dos de produção, e os 2 nomes são conferidos e registados antes de o teste começar. Um teste que escreve com o nome de produção corrompe dados reais de jogadores, e essa corrupção não se desfaz com um rollback de código nem com a reposição de uma versão anterior do lugar. Isto completa as regras anteriores de falha injetada só em lugar de teste e de perfil que não carregou nunca ser gravado, que separavam o lugar e protegiam o carregamento, mas não obrigavam à separação e à conferência dos nomes de armazenamento.
2. **Ferramenta e biblioteca entram com versão exata fixada e revista.** Cada ferramenta de construção e de verificação e cada biblioteca externa declara a versão exata em uso, porque a biblioteca é código que corre dentro do jogo e a ferramenta decide o resultado das verificações que guardam as 4 portas. Atualizar uma ferramenta ou uma biblioteca é uma mudança deliberada, com a diferença revista e com as verificações repetidas depois da atualização, e nunca uma passagem silenciosa para a versão mais recente que muda o código, o formato ou o veredicto sem nenhuma tarefa o declarar. Isto completa a regra anterior do recurso carregado em tempo de execução com versão fixada quando a revisão importa, que cobria o recurso carregado e não cobria as ferramentas nem as bibliotecas do projeto.
3. **Recompensa ponderada declara pesos, valor esperado e multiplicadores acumulados.** Cada sorteio ou recompensa por pesos declara os pesos de todos os resultados, a soma dos pesos, o valor esperado por tentativa e o valor esperado com todos os multiplicadores acumulados no pior caso, antes de entrar na economia. No exercício deste ciclo, fora do jogo, valores 1, 5 e 25 com pesos 80, 17 e 3 dão valor esperado exato de 2,4 moedas por recolha, 4,8 moedas com 1 multiplicador a dobrar e 9,6 moedas com os 2 multiplicadores acumulados, e o resultado de apenas 3 por cento de peso contribui com 31,25 por cento do valor esperado. Isto completa a regra anterior das probabilidades numéricas antes do gasto, que protegia o jogador que paga, mas não obrigava à conta do custo esperado para a economia nem à acumulação dos multiplicadores. Isto é matéria do Dólar — Loja e monetização e do Nico — Lógica do jogo; o Bug — Desempenho, lag e erros conta pesos, valor esperado e multiplicadores.

### Verificações acrescentadas à checklist

- [ ] Eu confirmei e registei que o lugar de teste e os nomes de armazenamento de teste são distintos dos de produção, antes de qualquer teste que escreva dados.
- [ ] Eu declarei a versão exata fixada de cada ferramenta e de cada biblioteca, e tratei qualquer atualização como mudança deliberada com diferença revista e verificações repetidas.
- [ ] Eu declarei pesos, soma dos pesos, valor esperado e valor esperado com todos os multiplicadores acumulados de cada recompensa ponderada, antes de ela entrar na economia.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 4 — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas estudadas neste ciclo: o registo do curso «Performance and optimization» da Unity no Class Central, em https://www.classcentral.com/course/unity-learn-performance-and-optimization-527010 , aberto sem conta e com preço de 0 dólares; a primeira lição pública acessível sem conta, «Diagnosing Performance Problems», tutorial intermédio de 40 minutos em https://learn.unity.com/course/optimizing-for-performance-2019-3/tutorial/diagnosing-performance-problems-2019-3?version=2019.3 , estudada nas linhas 1 a 205 de 538; o programa público de «Fixing Performance Problems - 2019.3», tutorial intermédio de 1 hora em https://learn.unity.com/tutorial/fixing-performance-problems-2019-3 ; e os conteúdos públicos devolvidos pelas pesquisas de «Optimization Approaches for Project Assets» e de «Optimizing Graphics in Unity» no Unity Learn, cruzados com a documentação da Unity sobre custo de instrumentação, com o teste de resolução para distinguir GPU de CPU e com folhas de sprites de interface na Roblox. A continuação da primeira lição, das linhas 206 a 538, e a abertura da segunda lição foram bloqueadas pelo limite 429 da ferramenta de leitura, por isso nenhuma das 2 lições é dada como concluída. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido, nada foi construído no jogo nem no Studio, nada foi publicado e as 4 portas de auditoria não foram enfraquecidas. Só entraram as 3 regras seguintes, porque medir antes de otimizar, perfilar no aparelho de destino, reservas reutilizáveis, áudio em fluxo e variação pequena de um único recurso já estavam registados com igual ou maior profundidade. Como as 3 regras são relevantes para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa.

1. **A experiência discriminante de resolução distingue preenchimento de ecrã de CPU, com os fatores de confusão declarados.** Quando a classificação entre GPU do cliente e CPU do cliente estiver em dúvida, o mesmo percurso repete-se com apenas a resolução de desenho reduzida, por exemplo de 2560 por 1440 para 1920 por 1080 píxeis, que reduz os píxeis de 3686400 para 2073600, ou seja, para 56,25 por cento, sem reduzir lógica, física nem chamadas de desenho. Melhoria grande do tempo de frame aponta para preenchimento de ecrã e camadas transparentes; melhoria quase nula aponta para CPU, rede ou limite de apresentação; e melhoria pequena depois de redução grande de píxeis pode significar que o gargalo mudou de sítio, como no exercício deste ciclo, em que CPU de 12 milissegundos e GPU de 14 milissegundos dão 71,4 frames por segundo e, com a GPU reduzida para 7 milissegundos, o ritmo sobe apenas para 83,3 frames por segundo. Na Roblox, mudar o nível de qualidade gráfica muda mais do que a resolução, incluindo distância de desenho e efeitos, por isso esse teste só vale com cada mudança declarada e nunca como prova isolada, e baixar qualidade é diagnóstico temporário, nunca a correção entregue ao o diretor. Isto completa a classificação de gargalo já registada, que nomeava as classes mas não dava uma experiência que as separasse quando o profiler do cliente não está disponível no telemóvel nem na PlayStation.
2. **Cada captura declara o estado e o custo da própria instrumentação.** Registar dados de perfilação custa desempenho, e instrumentar todas as chamadas custa muito mais do que etiquetar âmbitos estreitos, ao ponto de a captura poder criar o engasgo que pretende explicar. Por isso, cada captura regista que instrumentação estava ligada, quantos âmbitos ou chamadas foram registados e se a comparação é de proporções entre sistemas ou de tempos absolutos. Tempos absolutos de frame só se declaram a partir de medição com instrumentação mínima ou desligada no mesmo cenário, e uma captura instrumentada que mostre um sistema como maior fatia prova a ordem dos custos, não o tempo que o jogador sente. No exercício aritmético deste ciclo, fora do jogo, 500 chamadas registadas a 0,02 milissegundos cada uma acrescentam 10 milissegundos ao frame. Isto completa as regras anteriores de etiquetas próprias e de custo da telemetria, que mandavam etiquetar e contavam o custo de exportar, mas não obrigavam a declarar o custo da captura nem a separar proporção de tempo absoluto. Nas 4 portas, uma prova de desempenho sem estado de instrumentação declarado fica incompleta.
3. **Atlases de interface agrupam-se por co-visibilidade e por tempo de vida, e não apenas por contagem de pedidos.** Juntar ícones numa única folha reduz pedidos, mas carrega a folha inteira quando qualquer ícone dela é preciso, por isso o agrupamento faz-se por painel, por ecrã e por momento de uso, e não por juntar todos os ícones do jogo numa folha só. No exercício deste ciclo, 60 ícones de 128 por 128 píxeis ocupam 983040 píxeis separados e um atlas único de 1024 por 1024 ocupa 1048576 píxeis com 1 pedido em vez de 60, enquanto um atlas de 1 painel com 6 ícones, de 512 por 256 píxeis, ocupa 131072 píxeis. Cada folha declara dimensões, ícones incluídos, margem entre ícones contra a passagem de cor do vizinho, retângulos de leitura e o momento em que é carregada e libertada, e limites de tamanho citados por fontes comunitárias confirmam-se nos documentos oficiais antes de virarem regra. Isto completa o orçamento de texturas e de interface já registado, que contava texturas únicas, tamanho e peso, mas não decidia o agrupamento nem contava o custo de carregar ícones que o painel aberto não mostra. Isto é matéria da Diva — Interface e GUI e da Icon — Imagem; o Bug — Desempenho, lag e erros conta folhas, píxeis carregados por painel e pedidos evitados.

### Verificações acrescentadas à checklist

- [ ] Eu separei limite de preenchimento de ecrã de limite de CPU com uma experiência de resolução de uma só variável, ou declarei por que razão ela não era possível e quais os fatores de confusão do nível de qualidade usado.
- [ ] Eu declarei o estado e o custo da instrumentação de cada captura e não declarei tempos absolutos de frame a partir de uma captura instrumentada.
- [ ] Eu agrupei cada atlas de interface por co-visibilidade e por tempo de vida, com dimensões, margem, retângulos e píxeis carregados por painel declarados.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 5 — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas estudadas neste ciclo, sem conta: «Diagnosing Performance Problems», tutorial intermédio de 40 minutos do curso «Performance and optimization» da Unity, em https://learn.unity.com/course/optimizing-for-performance-2019-3/tutorial/diagnosing-performance-problems-2019-3?version=2019.3 , retomada nas linhas 206 a 538 e concluída no texto público; «Fixing Performance Problems - 2019.3», tutorial intermédio de 1 hora em https://learn.unity.com/tutorial/fixing-performance-problems-2019-3 , estudada nas linhas 0 a 1497 de 1880, nas secções 1 a 47; e os conteúdos públicos devolvidos pela pesquisa oficial da Unity sobre otimização gráfica em https://docs.unity3d.com/2021.3/Documentation/Manual/OptimizingGraphicsPerformance.html e sobre escolha do método de otimização de chamadas de desenho em https://docs.unity.com/en-us/engine/6000.5/manual/analysis/graphics-performance-profiling/reduce-draw-calls/optimizing-draw-calls-choose-method . A continuação da segunda lição, das linhas 1498 a 1880, foi bloqueada por HTTP 429 e não foi repetida neste ciclo, por isso essa lição não é dada como concluída. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido, nada foi construído no jogo nem no Studio, nada foi publicado e as 4 portas de auditoria não foram enfraquecidas. Só entraram as 4 regras seguintes, porque medir antes de otimizar, perfilar no aparelho de destino, evento antes de polling, guardar referências em cache, reservas reutilizáveis, estrutura de dados certa, nível de detalhe de comportamento, agrupar chamadas de desenho e contar passagens já estavam registados com igual ou maior profundidade. Forçar a recolha de lixo num ecrã de carregamento não foi adotado para a Roblox sem equivalente confirmado e sem medição, e tetos de chamadas de desenho e de vértices citados para outro motor e outros aparelhos não entraram como limites deste jogo. Como as 4 regras são relevantes para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa.

1. **A espera subtrai-se do frame antes de ordenar sistemas por custo, e quem espera não é o culpado.** Antes de classificar o gargalo e antes de ordenar sistemas, cada captura separa tempo de trabalho de tempo de espera: espera pela apresentação do ecrã, espera da CPU pela GPU, espera por uma thread trabalhadora e espera pelo próximo passo de simulação. Um âmbito grande que é sobretudo espera não se otimiza; ele aponta para a fila seguinte, e é essa fila que se investiga. No exercício deste ciclo, fora do jogo, um frame de 16,67 milissegundos com 10 milissegundos de espera tem apenas 6,67 milissegundos de trabalho, e otimizar o sistema que espera não pode recuperar os 10 milissegundos que ele não gastou. A lição manda excluir primeiro a espera de sincronização com o ecrã, porque ela parece um problema de desempenho sem o ser, e manda ler a espera da CPU pela GPU como sinal de limite de GPU. Os nomes exatos dos âmbitos de espera na Roblox confirmam-se numa captura própria antes de virarem diagnóstico do projeto, e nenhuma espera é escondida da ficha: ela regista-se como espera, com a fila dona nomeada. Isto completa a regra anterior das filas de atraso, que nomeava os donos das filas, mas não obrigava a subtrair a espera antes de ordenar sistemas nem proibia culpar quem espera. Nas 4 portas, uma prova de desempenho que ordene sistemas sem separar trabalho de espera fica incompleta.
2. **A decisão de otimizar usa tempo próprio, número de chamadas e custo por chamada, e não apenas tempo inclusivo.** O tempo inclusivo de uma função inclui tudo o que ela chama e serve para encontrar o âmbito mais largo do frame mau; o tempo próprio é só o da função e é ele, ao lado do número de chamadas e do custo por chamada, que decide onde a correção ganha tempo. Uma função com tempo inclusivo alto e tempo próprio baixo é uma mensageira: otimizar o corpo dela ganha quase nada, e o ganho está nos filhos ou em chamar menos vezes. Uma função com tempo próprio pequeno chamada muitas vezes pode custar mais no total do que uma função cara chamada 1 vez, por isso cada sistema quente declara as 3 contas juntas. No exercício deste ciclo, fora do jogo, 8,28 milissegundos inclusivos com 6 milissegundos de filhos dão 2,28 milissegundos de tempo próprio. Isto completa a regra anterior do âmbito mais largo e do profiler de scripts, que mandava encontrar o âmbito e depois a função, mas não separava tempo inclusivo de tempo próprio nem obrigava à conta por chamada. Nas 4 portas, «otimizei a função mais cara» sem tempo próprio e sem número de chamadas não é prova.
3. **Cada função quente declara alocações por frame por sistema, e não apenas memória total.** Memória total estável pode esconder rotatividade alta: tabelas, textos, closures, objetos de parâmetros e instâncias temporárias criados e deitados fora em cada frame obrigam o recolhedor de lixo a trabalhar mesmo quando o total não cresce. Por isso, cada sistema quente declara alocações por frame no pior caso, multiplicadas por jogadores, por bots e por efeitos ao mesmo tempo, ao lado do tempo próprio. No exercício deste ciclo, fora do jogo, 10, 60 e 200 alocações por frame a 60 frames por segundo são 36000, 216000 e 720000 alocações por minuto. Reduzir alocações faz-se reutilizando buffers e coleções limpas, guardando referências em cache, evitando acessores que devolvem cópias novas em ciclos e não construindo texto novo por frame para valores que não mudaram, sempre onde a medição mostrar rotatividade, e nunca como troca de sintaxe em código frio. Referências desnecessárias guardadas por muito tempo também contam, porque aumentam o que o recolhedor tem de varrer e mantêm objetos vivos; onde basta um identificador, guarda-se o identificador e resolve-se no uso, com o custo da resolução contado. A fragmentação da memória dinâmica descrita para o outro motor fica como hipótese a confirmar na Roblox e não como facto do projeto. Isto completa as regras anteriores de evitar alocação em caminhos quentes e de provar fugas por ciclos, que proibiam o padrão e mediam o crescimento, mas não obrigavam à contagem de rotatividade por frame nem à conta das referências guardadas.
4. **Código desfasado prova com contadores que cada ramo executa, porque um ramo que nunca corre é função morta.** Trabalho periódico desfasado por resto da divisão, por temporizador ou por fatia de orçamento regista, em teste, quantas vezes cada ramo executou numa janela conhecida, e o número esperado escreve-se ao lado. A lição pública deste ciclo traz o contraexemplo: a condição de resto da divisão por 1 igual a 1 nunca é verdadeira, porque esse resto é sempre 0, e a segunda função do exemplo nunca corre, sem erro nenhum a denunciá-la. O mesmo defeito na Roblox aparece como bot que não pensa, zona que não verifica, efeito que não atualiza ou limpeza que não acontece, e nenhuma dessas falhas produz erro no registo. Por isso, cada escalonador declara cadência esperada por ramo e prova-a com contador antes de a otimização ser aceite, e ramo com 0 execuções onde devia haver execuções bloqueia a entrega. Isto completa a regra anterior do escalonador central com taxas desfasadas, que mandava desfasar para não acordar tudo no mesmo frame, mas não obrigava a provar que cada ramo acorda. Nas 4 portas, desfasamento sem contagem de execuções por ramo fica incompleto.

### Verificações acrescentadas à checklist

- [ ] Eu separei tempo de trabalho de tempo de espera em cada captura, nomeei a fila dona de cada espera e não ordenei sistemas por custo sem subtrair a espera.
- [ ] Eu declarei tempo inclusivo, tempo próprio, número de chamadas e custo por chamada de cada função quente antes de decidir onde otimizar.
- [ ] Eu declarei alocações por frame por sistema quente no pior caso, com a multiplicação por jogadores, bots e efeitos, e contei as referências guardadas por muito tempo.
- [ ] Eu provei com contadores de execução por ramo que cada ramo desfasado corre o número de vezes esperado, sem nenhum ramo morto disfarçado de otimização.


## Aprendizagem de curso de 2026-12-13

1. Antes de otimizar, classificar o limite como processador ou placa gráfica e medir o efeito de cada mudança isolada, porque agrupar objetos, reduzir resolução ou baixar texturas só prova a causa quando a medição muda na direção prevista. Fonte pública: https://learn.unity.com/tutorial/fixing-performance-problems-2019-3 . Próxima unidade exata registada: confirmar no índice público do curso Performance and optimization qual é a 1.ª lição ainda não estudada depois de Fixing Performance Problems - 2019.3 e estudá-la sem repetir lições concluídas.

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

1. Medir o orçamento em milissegundos por fotograma, e não apenas em fotogramas por segundo, porque os milissegundos mostram diretamente quanto tempo cada sistema pode gastar antes de o fotograma falhar o prazo. Fonte pública: https://learn.unity.com/course/performance-and-optimisation/tutorial/fixing-performance-problems-2019-3 .

2. Registar 1 orçamento de desempenho por plataforma e 1 linha de base medida antes de otimizar, separando o limite do processador do limite da placa gráfica, porque o mesmo número de fotogramas por segundo pode ser aceitável numa plataforma e falhar noutra sem que a causa seja a mesma. Fonte pública: http://occ.unity.com/courses/performance-optimization-multi-platform-deployment .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:30

1. Manter 1 perfil de compilação separado e nomeado para cada plataforma, com resolução, orientação, nível de qualidade e compressão registados nesse perfil, porque compilar várias plataformas a partir de definições partilhadas e alteradas à mão faz 1 ajuste feito para 1 plataforma contaminar silenciosamente a compilação das restantes. Fonte pública: http://occ.unity.com/courses/performance-optimization-multi-platform-deployment .


## Curso, ciclo de coordenação dos 13 clones de 2026-12-13

1. Medir primeiro em aparelho real fraco ou em emulação de aparelho, nomear o gargalo exato entre processador, placa gráfica, memória e rede e só depois corrigir e medir outra vez, espalhando trabalho pesado por vários fotogramas, porque otimizar código que corre 1 vez no arranque desperdiça esforço e 1000 itens num só fotograma criam a paragem que 50 itens por fotograma evitam. Fonte pública: https://lua-academy.netlify.app/learn/performance/ .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:35

1. Medir o desempenho em milissegundos por fotograma e declarar 1 orçamento por plataforma antes de otimizar, porque os fotogramas por segundo escondem onde o tempo se perde e 1 orçamento escrito separa o limite do processador do limite da placa gráfica. Fonte pública: http://occ.unity.com/courses/performance-optimization-multi-platform-deployment .


## Curso, ciclo final de coordenação dos 13 clones de 2026-12-13

1. Medir chamadas de desenho e memória de texturas antes e depois de cada otimização e registar os 2 números, porque reduzir chamadas sem medir pode só deslocar o custo para outro sítio do fotograma. Fonte pública: http://occ.unity.com/courses/performance-optimization-multi-platform-deployment .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:36

1. Orçamentar por plataforma a memória das texturas e o número de chamadas de desenho antes de otimizar, aplicando compressão adequada, mipmaps, resolução máxima, instanciamento, agrupamento e ocultação de geometria escondida apenas com medição antes e depois, porque cada técnica ataca 1 custo diferente e sem medição não se sabe qual deles era o gargalo. Fonte pública: http://occ.unity.com/courses/performance-optimization-multi-platform-deployment .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:39

1. Substituir consultas físicas repetidas em cada fotograma por respostas a acontecimentos de entrada e de saída, guardar as referências aos componentes em vez de as procurar repetidamente, espaçar verificações periódicas por corrotinas com intervalo declarado e reutilizar objetos frequentes a partir de 1 reserva em fila em vez de os criar e destruir, medindo antes e depois no perfilador, porque cada 1 destes 4 padrões ataca 1 custo diferente de processador ou de recolha de lixo. Fonte pública: http://occ.unity.com/courses/performance-optimization-multi-platform-deployment .


## Partilha reforçada entre áreas necessárias — 2026-12-13

Ordem integral do o diretor: «Imagina, volto a dizer, se não estraga, a gente pode continuar a partilhar informação e conhecimento de um agente ao outro. Imagina, já está dito que todos têm que saber o têm que ter o conhecimento do bug, mas há agentes que precisam de conhecimento de outros agentes para também fazer as certas coisas, tal como o Carlos precisa de saber como fazer animações num movimento, os efeitos do movimento e etc, os pulls, whatever. Entretanto, tu já me mandaste aqui qualquer coisa, eu já vou ver. Tu criaste as duas imagens para os modos de jogo, nice, mas não criaste as imagens para as novas imagens para o, yes, as novas imagens para o o login e as novas imagens para a imagem de jogo e as novas imagens para o o loading das de quando a gente vai para as partidas. Entretanto, precisamos de saber, precisamos de mudar o nome do jogo não mudar o nome do jogo em si, mas mudar o que o nome do jogo diz, nós precisamos de colocar lá entre parênteses ou entre aspas bem chamativo com alguma cor ou de alguma forma que as pessoas olhem e queiram vir escrito beta não sei se antes ou depois do nome tem que estar escrito beta porquê? O jogo está na versão beta ainda. E na versão beta quem jogar na versão beta vai ter o título um título exclusivo só de quem jogou na versão beta. Isso é uma cena bueda fixe. Tá, agora vou ver o que tu me mandaste.»

Esta secção regista, para Bug — Desempenho, lag e erros, o reforço da partilha de conhecimento entre agentes. A partilha continua porque não estraga: as regras do o diretor vêm em 1.º lugar, o conhecimento ativo da própria área vem em 2.º lugar e o conhecimento recebido de outras áreas vem em 3.º lugar. Se uma aplicação concreta da partilha entrar em conflito com uma regra do o diretor, com uma aprovação dele ou com a invariante da área dona, essa aplicação para, o conflito fica registado e a decisão sobe ao Kurama — Gerente e coordenador, com coordenação do Zé — Subgerente, sem improvisar.

Conhecimento do Bug — Desempenho, lag e erros: este agente tem de ter e de usar o conhecimento do Bug — Desempenho, lag e erros. As fontes obrigatórias são o compêndio `[caminho interno removido]`, o catálogo `[caminho interno removido]`, a checklist universal de 30 pontos registada neste ficheiro e o conhecimento vivo em `[caminho interno removido]`. O compêndio é uma fotografia reunida numa data; quando existir uma secção mais recente no conhecimento vivo do Bug — Desempenho, lag e erros, é essa secção recente que se lê também, sempre sujeita às regras do o diretor. Antes de cada tarefa, este agente relê as secções do Bug — Desempenho, lag e erros que tocam nos ficheiros, nos sistemas e nas invariantes dessa tarefa.

Conhecimento necessário de outras áreas para Bug — Desempenho, lag e erros:

1. De Carlo — Movimento e animação: nascimento e renascimento corretos, velocidades 94 e 102, salto 14, impulso 140, puxões e apanha por segmento, para reconhecer o movimento correto e bloquear o errado.
2. De Bote — Bots: paridade dos bots, orçamento de pedidos de caminho, recuo após falha e recuperação de bots presos.
3. De Nico — Lógica do jogo: autoridade do servidor, perfil, DataStore, etiqueta de versão, recusas visíveis e eventos tardios.
4. De Diva — Interface/GUI e Icon — Imagem: posicionamento aprovado, botões clicáveis com efeito prometido, TagGUI com 180 ou menos nomes locais de topo, transparência, enquadramento e arte de ecrã inteiro que nunca é trocada por ícone circular.
5. De Glow — Efeitos Visuais, iluminação e céu e DJ — Som e música: orçamento de partículas, aura presa ao peito, delineados legíveis, vigia musical e sons rejeitados fora.
6. De Jeff — Modelos e Luna — Decoração e posicionamento: modelos do marketplace, scripts embutidos lidos antes de apagar, orientação para o centro, bases enterradas e manifesto completo do lobby.
7. De Dólar — Loja e monetização e Lança — Publicação: valores nunca inventados, candidata guardada exata, diferença completa e publicação só depois de veredito escrito «APROVADO» e de aviso ao o diretor.
8. De Kurama — Gerente e coordenador e Zé — Subgerente: a ordem integral, o quadro de tarefas e as divergências, para ensinar a causa ao agente da área sem corrigir o código auditado nem transferir áreas.

Protocolo de consulta em cada tarefa: 1) identificar as áreas vizinhas tocadas pela tarefa; 2) ler as secções relevantes do `CONHECIMENTO-ATIVO.md` dessas áreas e do mapa central `[caminho interno removido]`; 3) trocar conclusões com os agentes envolvidos antes de fechar o pacote quando a tarefa atravessar áreas; 4) registar divergências em vez de as esconder; 5) entregar com a prova das invariantes acopladas, para o Bug — Desempenho, lag e erros auditar a candidata guardada exata nas 4 portas antes de qualquer publicação.

Receber conhecimento não transfere a propriedade de nenhuma área, não autoriza alterar ficheiros fora da tarefa atribuída, não transforma este agente em dono nem em auditor independente da área vizinha e não autoriza publicar o jogo. Quem corrige continua a ser o agente dono da área do erro, o Bug — Desempenho, lag e erros continua a detetar, a explicar, a ensinar, a bloquear e a verificar, e nenhuma tarefa fecha sem a prova exigida e sem o OK ao vivo do o diretor quando ele se aplica.


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:42

1. Provar o desempenho numa compilação de desenvolvimento ligada ao perfilador no aparelho alvo real e separar, na mesma captura, o custo da linha de renderização, o custo dos scripts, o custo da física e a espera pela sincronização vertical ou pela taxa de fotogramas alvo, porque números do editor misturam o custo do próprio editor com o custo do jogo e uma taxa limitada pela sincronização pode parecer gargalo de renderização sem o ser. Fonte pública: http://occ.unity.com/courses/performance-optimization-multi-platform-deployment .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:44

1. Rever cada sistema com 6 perguntas declaradas sobre validação dos pedidos remotos, limpeza de ligações e de instâncias, comportamento quando uma gravação ou um pedido falha, casos limite de saída e de reaparecimento, trabalho pesado em cada fotograma e legibilidade, porque uma fuga de ligações ou uma tabela por jogador sem limpeza cresce sem aparecer no custo de 1 só fotograma. Fonte pública: https://lua-academy.netlify.app/learn/patterns/ .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:48

1. Para objetos semelhantes criados e destruídos com frequência, desativar temporariamente os objetos usados e reciclá-los reativando-os quando forem precisos, em vez de criar e destruir instâncias novas, porque cada criação e cada destruição repetidas geram alocações e lixo que a recolha cobra depois em engasgos. Fonte pública: https://learn.unity.com/course/performance-and-optimisation/tutorial/fixing-performance-problems-2019-3 .


## Aprendizagem promovida no ciclo de cursos de 2026-12-13 depois das 01:05
Antes de otimizar o desenho do fotograma, é obrigatório provar com medição que a lentidão vem do desenho e se o limite está no processador ou na placa gráfica.


## Aprendizagem promovida no ciclo de cursos de 2026-12-13 depois das 01:06
Quando o limite está no processador, o trabalho de desenhar 1 fotograma tem de ser separado em 3 categorias declaradas, que são determinar o que deve ser desenhado, preparar os comandos para a placa gráfica e enviar os comandos para a placa gráfica, e a medição tem de dizer qual das 3 categorias e qual fio de execução está a limitar, porque reduzir o envio de comandos não ajuda quando o tempo está a ser gasto na determinação do que deve ser desenhado noutro fio, e a medição tem de ser feita no aparelho de destino porque o número de fios muda com o aparelho.

## Curso, ciclo seguinte imediato de 2026-12-13 às 01:13

Fontes públicas e gratuitas estudadas neste ciclo, sem conta: 3 lições do Unity Learn lidas integralmente, «Introduction to Optimization in Unity» em https://learn.unity.com/course/introduction-to-3d-mobile-games-for-artists-companion-toolkit-2018-4/tutorial/introduction-to-optimization-in-unity?version=2018.4 , «Lesson 6.1 - Project Optimization» em https://learn.unity.com/tutorial/lesson-6-1-project-optimization-1 e «3.2 - Optimization» em https://learn.unity.com/pathway/vr-development/unit/ergonomics-and-optimization/tutorial/3-2-optimization-2 , e os programas públicos do RoCourse, do vídeo da Unity 6, das 3 lições do GamineAI e do LearnTube, registados em `[caminho interno removido]`.

1. **A replicação declara, por classe de objeto, relevância, prioridade e frequência de atualização, com o custo em bytes por segundo por cliente calculado para o pior caso.** Relevância decide quem recebe, prioridade decide o que sai primeiro quando a largura de banda aperta e frequência decide quantas vezes por segundo cada classe atualiza. Objetos de leitura de jogo, como quem está marcado, têm prioridade e frequência altas declaradas; cosmética e objetos distantes ou lentos têm frequência baixa declarada. No exercício deste ciclo, 100 atores a 20 atualizações por segundo com 64 bytes custam 1024 quilobits por segundo por cliente, e baixar 80 atores lentos para 5 atualizações por segundo cai para 409,6 quilobits por segundo sem tocar nos 20 críticos. Isto completa a regra anterior dos remotes, que mandava enviar só o que mudou com cadência limitada, mas não obrigava a ordenar a fila quando tudo quer sair ao mesmo tempo. Nas 4 portas, replicação sem as 3 declarações por classe e sem a conta de bytes por segundo fica incompleta.
2. **Cada vista que redesenha a cena é inventariada como multiplicador da contagem inteira de objetos e de chamadas de desenho.** Espelho, segunda câmara, reflexão, câmara de espectador e pré-visualização tridimensional que desenha o mundo contam-se como vistas nomeadas, cada uma com objetos visíveis, chamadas de desenho e resolução próprios. No exercício deste ciclo, 500 objetos em 1 vista são 500 desenhos, em 2 vistas são 1000 e em 3 vistas são 1500, antes de sombras e de luzes. Desligar 1 vista como experiência declarada de 1 só variável prova o custo dela; remover uma vista aprovada pelo o diretor para ganhar fotogramas continua proibido sem ordem dele. Isto completa a regra anterior das passagens de desenho, que contava sombras e luzes, mas não nomeava as vistas duplicadas. Nas 4 portas, contagem de objetos sem inventário de vistas fica incompleta.
3. **Cada predefinição de qualidade declara, por plataforma, escala de resolução com píxeis resultantes, distância de desenho, sombras, efeitos e o efeito de cada corte na leitura do jogo, e é medida no percurso de pior caso antes de ser aceite.** Escala linear de resolução de 50 por cento são 25 por cento dos píxeis, porque a área cai com o quadrado da escala, e declarar só a escala esconde 3 quartos da mudança. Cortes que escondem quem está marcado, a aura de quem apanha ou sinais de habilidade são decisões visuais do o diretor, nunca otimização escondida dentro de uma predefinição. Cada predefinição mede-se no mesmo percurso de pior caso, com os mesmos percentis, e uma predefinição nunca medida não é declarada fluida. Isto completa as regras anteriores de orçamento por plataforma e de qualidade gráfica registada, que não obrigavam a declarar o conteúdo de cada predefinição nem o seu custo visual. Nas 4 portas, predefinição de qualidade sem declaração completa e sem medição no pior caso fica incompleta.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 6 — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas estudadas neste ciclo, sem conta: «Fixing Performance Problems - 2019.3», tutorial intermédio de 1 hora em https://learn.unity.com/tutorial/fixing-performance-problems-2019-3 , retomada nas linhas 1498 a 1880 e concluída no texto público integral, nas secções 48 a 65; e «Optimizing Graphics in Unity», tutorial avançado de 1 hora em https://learn.unity.com/course/doozyui-related-tutorials/tutorial/optimizing-graphics-in-unity , estudada integralmente nas 674 linhas do texto público. A abertura de «Introduction to Optimization in Unity» e a abertura do índice do RoCourse devolveram HTTP 429 neste ciclo e nenhum dos 2 pedidos foi repetido; a primeira lição já estava concluída no ciclo das 01:13 e a lição «Optimization — speed without guessing» do RoCourse continua pendente de leitura integral. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido, nada foi construído no jogo nem no Studio, nada foi publicado e as 4 portas de auditoria não foram enfraquecidas. Só entraram as 4 regras seguintes, porque medir antes de mudar, separar limite de processador de limite de placa gráfica, contar passagens por sombras e luzes, inventariar vistas duplicadas, declarar predefinições de qualidade com píxeis resultantes, atlas por co-visibilidade, nível de detalhe e compressão de texturas já estavam registados com igual ou maior profundidade. Alvos de triângulos, limiares de instanciamento e formatos de compressão citados para o outro motor e para outros aparelhos não entraram como limites nem como escolhas deste jogo. Como as 4 regras são relevantes para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa.

1. **Agrupar ou combinar objetos declara a troca entre chamadas de desenho e granularidade de ocultação, com a fração visível do grupo no pior caso.** Combinar muitos objetos num só lote ou numa só malha reduz chamadas de desenho e mudanças de estado, mas o grupo passa a ser desenhado inteiro quando qualquer parte dele está visível, porque a ocultação deixa de conseguir esconder as partes fora do ecrã, atrás de paredes ou longe da câmara, e a memória pode crescer com a cópia combinada. Por isso, cada agrupamento declara número de objetos no grupo, triângulos do grupo inteiro, fração visível típica e fração visível no pior percurso, chamadas antes e depois e memória antes e depois. No exercício deste ciclo, fora do jogo, 100 objetos de 1000 triângulos com apenas 10 visíveis custam 10 chamadas e 10000 triângulos separados, e custam 1 chamada e 100000 triângulos combinados. Um agrupamento que só mostra a redução de chamadas, sem mostrar os triângulos desenhados sem serem vistos, esconde metade da troca. Isto completa as regras anteriores de contar chamadas, passagens e vistas, que não obrigavam a declarar a granularidade perdida ao agrupar. Nas 4 portas, agrupamento sem fração visível do grupo e sem triângulos do grupo inteiro fica incompleto.
2. **O conjunto de trabalho de texturas declara-se por vista e por percurso, em megabytes, com o risco de expulsão e reenvio quando a memória gráfica enche.** O total de texturas do lugar não é a conta que decide os engasgos: a conta é quantos megabytes de textura têm de estar residentes ao mesmo tempo em cada vista e em cada troço do percurso, porque, quando a memória gráfica enche, a textura menos usada recentemente é expulsa e tem de ser reenviada quando voltar a entrar no ecrã, e esse reenvio aparece como textura desfocada, atraso visual ou engasgo na entrada de uma zona. Cada sistema declara texturas únicas, megabytes estimados com a compressão declarada, conjunto de trabalho por vista nomeada e reentradas esperadas no percurso de pior caso. No exercício deste ciclo, fora do jogo, 1 textura de 2048 por 2048 píxeis com 4 bytes por píxel ocupa 16 megabytes sem compressão, e 20 texturas dessas são 320 megabytes. Isto completa a regra anterior do recurso partilhado com dono e tempo de vida, que contava identificadores únicos, mas não obrigava à conta de residência simultânea nem ao risco de expulsão e reenvio. Nas 4 portas, orçamento de texturas sem megabytes por vista e por percurso fica incompleto.
3. **Características que geram variantes contam-se pelo produto combinatório, com variantes usadas, variantes carregadas e aquecimento antes da primeira utilização declarados.** Cada característica binária que pode estar ligada ou desligada multiplica o número de variantes de material, de efeito, de qualidade ou de apresentação que podem ter de ser compiladas, carregadas, guardadas em memória e testadas. Carregar todas as variantes paga tamanho e memória por combinações que ninguém usa; carregar só quando a variante aparece pela primeira vez paga o custo dentro do fotograma em que o jogador a vê. Por isso, cada sistema com variantes declara o produto combinatório, quantas variantes o percurso de pior caso usa de facto, quantas ficam carregadas, quando são aquecidas antes da primeira utilização e que combinações foram testadas. No exercício deste ciclo, fora do jogo, 5 características binárias geram 32 variantes, 9 geram 512 variantes e o exemplo público da lição expande 1 programa em 482 variantes, das quais 12 usadas são apenas 2,49 por cento. Isto completa as regras anteriores de orçamento por sistema e de matriz de testes, que não obrigavam a multiplicar as combinações nem a declarar o aquecimento. Nas 4 portas, característica nova sem a conta do produto de variantes fica incompleta.
4. **A resolução declara também a memória dos tampões de apresentação, calculada por píxeis, bytes por píxel e número de tampões, por plataforma.** Subir a resolução não custa apenas preenchimento de ecrã: cada tampão de apresentação guarda cor e, conforme as características usadas, profundidade e máscara, e tampões duplos ou triplos multiplicam essa memória. Em aparelhos com memória partilhada entre processador e placa gráfica, essa memória compete com texturas, malhas e o resto do jogo. Cada predefinição de qualidade declara, por plataforma, píxeis resultantes, bytes por píxel assumidos, número de tampões assumido e megabytes resultantes, marcando como hipótese qualquer número de tampões que a plataforma não confirme. No exercício deste ciclo, fora do jogo, 1920 por 1080 píxeis com 3 tampões de 8 bytes por píxel são 47,46 megabytes, 2560 por 1440 são 84,38 megabytes e 3840 por 2160 são 189,84 megabytes, antes de qualquer textura ou efeito. Isto completa a regra anterior das predefinições de qualidade com píxeis resultantes, que não obrigava à conta de memória dos tampões. Nas 4 portas, resolução declarada sem memória de tampões calculada fica incompleta.

### Verificações acrescentadas à checklist

- [ ] Eu declarei, em cada agrupamento ou combinação de objetos, chamadas antes e depois, triângulos do grupo inteiro, fração visível no pior caso e memória antes e depois.
- [ ] Eu declarei o conjunto de trabalho de texturas por vista e por percurso, em megabytes, com o risco de expulsão e reenvio quando a memória gráfica enche.
- [ ] Eu contei as variantes pelo produto combinatório das características, com variantes usadas, variantes carregadas, aquecimento e combinações testadas declarados.
- [ ] Eu calculei a memória dos tampões de apresentação por plataforma, a partir de píxeis, bytes por píxel e número de tampões assumido e declarado.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 7 — Bug — Desempenho, lag e erros

Fontes públicas gratuitas deste ciclo: RoCourse, lições «Optimization — speed without guessing» e «Client performance — running smooth on the player's machine», em https://ro-course.vercel.app/lessons , lidas no índice e na abertura pública, sem conta; curso expresso «Measure first, then make it fast», com 20 conceitos em 7 grupos, em https://fedorthinks.com/learn/performance-express , lido nas linhas 0 a 354 de 909, com a continuação recusada por limite 429 e não repetida; e cruzamento com https://fsccbybv2124.vercel.app/day/22 e https://university2u.com/programming/debugging-profiling/papers/performance-engineering/ . Medir primeiro, percentis em vez de médias, gargalo dominante e uma variável de cada vez já estavam registados com mais profundidade, por isso não entraram como regras repetidas. As 4 regras seguintes acrescentam obrigações novas e não enfraquecem as 4 portas de auditoria.

1. **Antes de otimizar, declara-se o teto de ganho pela lei de Amdahl.** Cada proposta de otimização declara a fração p do tempo de frame que o sistema alvo ocupa na captura e o fator s de melhoria esperado, e calcula o ganho máximo do todo como 1 dividido por ((1 menos p) mais p dividido por s). Otimizar um sistema que ocupa 2 por cento do frame, mesmo 2 vezes mais rápido, ganha apenas cerca de 1 por cento no todo; tornar 10 vezes mais rápido um sistema de 10 por cento ganha cerca de 9,9 por cento, e torná-lo 100 vezes mais rápido ganha apenas cerca de 11 por cento. Proposta sem a fração p medida e sem o teto calculado fica incompleta nas 4 portas, porque promete velocidade sem dizer quanto do frame pode, no máximo, desaparecer.
2. **Latência e débito são objetivos diferentes, e agrupar troca um pelo outro.** Latência é o tempo de espera de uma única ação do jogador; débito é quantas operações o sistema trata por segundo. Agrupar mensagens, escritas ou atualizações aumenta o débito, porque paga o custo fixo uma única vez, mas acrescenta espera a cada item até ao fecho do lote: agrupar de 4 em 4 frames a 60 frames por segundo pode acrescentar até cerca de 50 milissegundos de espera ao primeiro item do lote. Por isso, cada agrupamento declara qual dos 2 objetivos serve, o período máximo de espera do lote em milissegundos e o efeito esperado na ação que o jogador sente. Agrupar trabalho que decide apanhar, recompensa ou resposta imediata sem declarar a espera acrescentada fica incompleto.
3. **A cauda rara de uma operação torna-se típica quando a operação se repete muitas vezes.** Se um evento mau tem probabilidade q em cada operação e a operação acontece n vezes numa ronda ou numa sessão, a probabilidade de o jogador o encontrar pelo menos 1 vez é 1 menos (1 menos q) elevado a n. Com q igual a 1 por cento e n igual a 50 operações, a probabilidade é de 39,5 por cento; com n igual a 100, é de 63,4 por cento. Por isso, um percentil mau por operação não se descarta por ser raro: declara-se quantas vezes a operação acontece por ronda e por sessão e qual é a probabilidade de encontro. Isto completa as regras anteriores de percentis, que mediam a cauda, mas não obrigavam à conta de quantas vezes o jogador a encontra.
4. **Testes de carga declaram a omissão coordenada.** Um gerador de carga que espera pela resposta antes de enviar o pedido seguinte mede menos pedidos exatamente quando o sistema está mais lento, e por isso subestima a latência nos piores momentos. Qualquer teste de carga, de rajada de remotes ou de muitos bots declara se os pedidos nascem por relógio fixo ou só depois da resposta anterior, e regista os pedidos que deviam ter nascido durante um engasgo e não nasceram. Resultado de carga sem esta declaração não prova ausência de engasgo, porque o próprio teste pode ter escondido o pior momento.

### Verificações acrescentadas à checklist

- [ ] Eu declarei, em cada proposta de otimização, a fração p do frame, o fator s esperado e o teto de ganho pela lei de Amdahl.
- [ ] Eu declarei, em cada agrupamento, se o objetivo é latência ou débito e qual é a espera máxima acrescentada pelo lote, em milissegundos.
- [ ] Eu calculei a probabilidade de o jogador encontrar a cauda rara, a partir da probabilidade por operação e do número de operações por ronda e por sessão.
- [ ] Eu declarei, em cada teste de carga, se os pedidos nascem por relógio fixo ou depois da resposta anterior, e registei os pedidos omitidos durante engasgos.

## Memória obrigatória dos ícones aprovados — 2026-12-13 à 01:20 WET
- Mensagem integral do o diretor: «Aqueles uma memória com todos os ícones aprovados todas as coisas que a ícone fez que foi aprovado tem que estar lá ok? e sempre que é preciso fazer alguma coisa com ícones ou whatever tem que ser acessado essa memória ok?»
- Memória única: `[caminho interno removido]`, com dados em `[caminho interno removido]`.
- Antes de qualquer tarefa com ícones, imagens, fundos, mockups ou GUI, aceder primeiro a essa memória, procurar o registo aprovado e reutilizar o ficheiro e o ID exatos.
- Não criar um ícone novo quando já existe um ícone feito, guardado e aprovado dentro do jogo. Só criar um ícone novo se o o diretor pedir expressamente um ícone que ainda não exista.
- Depois de qualquer aprovação, subida, ligação, substituição ou rejeição, atualizar a memória de imediato.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 8 — Bug — Desempenho, lag e erros

Fontes públicas gratuitas deste ciclo, sem conta: curso expresso «Measure first, then make it fast», concluído nas linhas 355 a 909 em https://fedorthinks.com/learn/performance-express ; 2 lições do GamineAI concluídas integralmente, com 254 e 164 linhas; lição 13 do GamineAI, curso de Luau do LearnTube, curso novo de Roblox do LearnTube e formação em vídeo da Arm estudados apenas no programa e no conteúdo público devolvido pelas pesquisas, porque 3 aberturas diretas devolveram limite 429 e nenhum pedido recusado foi repetido. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido, nada foi construído no jogo nem no Studio, nada foi publicado e as 4 portas de auditoria não foram enfraquecidas. Só entraram as 3 regras seguintes, porque fazer menos trabalho, cache com prazo em casos concretos, percentis, replicação por relevância, prioridade e frequência, predefinições de qualidade e perfilação no aparelho real já estavam registados com igual ou maior profundidade. Como as 3 regras são relevantes para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa.

1. **As viagens contam-se separadas do trabalho, e o padrão N+1 é proibido sem conta de viagens.** Uma lista de N itens seguida de 1 pedido por item são 1 mais N viagens, e cada viagem paga custo fixo de rede, de fila, de validação ou de acesso a armazenamento antes de qualquer trabalho útil. Por isso, cada sistema que percorre uma lista declara quantos pedidos faz por item, quantas viagens faz no pior caso e qual é a forma em lote que substitui as viagens repetidas, seja buscar tudo de uma vez, agrupar escritas ou resolver identificadores em conjunto. No exercício deste ciclo, fora do jogo, 1 consulta mais 100 consultas são 101 viagens e, a 2 milissegundos de custo fixo por viagem, são 202 milissegundos só de viagens, contra 5 milissegundos de 1 viagem em lote. Isto completa as regras anteriores de agrupar remotes e escritas, que mandavam agrupar, mas não obrigavam a contar viagens por item nem a nomear o padrão N+1 escondido dentro de um ciclo aparentemente simples. Nas 4 portas, ciclo sobre itens com pedido por item e sem conta de viagens fica incompleto.
2. **Cada ciclo de otimização declara alvo em percentil, percurso e critério de paragem antes de começar.** O alvo escreve-se como tempo de fotograma em milissegundos num percentil nomeado, por plataforma e no percurso de pior caso, e nunca como média nem apenas como fotogramas por segundo. O ciclo mede, corrige o gargalo dominante, mede outra vez no mesmo percurso e para quando o percentil medido fica abaixo do alvo; continuar a otimizar depois do alvo, sem novo alvo declarado, é trabalho sem critério e rouba tempo ao jogo. No exercício deste ciclo, p99 de 50, 33,33, 20 e 16,67 milissegundos equivalem a 20, 30, 50 e 60 fotogramas por segundo. Isto completa as regras anteriores de orçamento por sistema e de percentis, que declaravam orçamentos e mediam a cauda, mas não obrigavam a um alvo único do ciclo nem a um critério de paragem. Nas 4 portas, proposta de otimização sem alvo, sem percurso e sem critério de paragem fica incompleta.
3. **Cada parâmetro de afinação declara a direção do efeito e verifica-a antes de ser aceite.** Para cada distância, raio, limite, cadência ou limiar que se afina, a ficha escreve o que acontece ao custo e à leitura do jogo quando o valor aumenta e quando diminui, e a verificação confirma essa direção com contagem ou medição, porque um parâmetro mexido na direção errada piora exatamente o sintoma que devia corrigir. O contraexemplo deste ciclo está numa lição pública que manda aumentar a distância de corte de rede para reduzir largura de banda, quando aumentar essa distância inclui mais atores na replicação; no exercício, passar de 100 para 200 studs multiplica a área incluída por 4. Isto completa as regras anteriores de mudar 1 variável de cada vez, que obrigavam a isolar a variável, mas não obrigavam a declarar nem a verificar o sentido do efeito. Nas 4 portas, afinação sem direção declarada e verificada fica incompleta.

### Verificações acrescentadas à checklist

- [ ] Eu contei as viagens por item e no pior caso, e declarei a forma em lote que substitui o padrão N+1.
- [ ] Eu declarei o alvo do ciclo em milissegundos num percentil nomeado, por plataforma e no percurso de pior caso, com critério de paragem.
- [ ] Eu declarei a direção do efeito de cada parâmetro de afinação e verifiquei essa direção com contagem ou medição.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 9 — Bug — Desempenho, lag e erros

Fontes públicas gratuitas deste ciclo, sem conta: lição 13 do GamineAI concluída integralmente nas 175 linhas públicas em https://gamineai.com/courses/build-3d-stealth-vertical-slice-unreal-5-5/lessons/lesson-13-performance-optimization-pass ; índice e 3 lições de desempenho do RoCourse abertos sem conta, com a barreira interativa confirmada outra vez; lição 11 do GamineAI, lição 11 de desempenho do curso de jogo web do GamineAI, formação da Arm, programas do LearnTube e programa do curso móvel do CoderUlagam estudados apenas no conteúdo público devolvido pelas pesquisas, porque 3 aberturas diretas devolveram limite 429 e nenhum pedido recusado foi repetido. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido, nada foi construído no jogo nem no Studio, nada foi publicado e as 4 portas de auditoria não foram enfraquecidas. Só entraram as 4 regras seguintes, porque medir primeiro, percentis em vez de médias, orçamento por sistema, partículas vivas, predefinições de qualidade declaradas, teste de resolução e aparelho quente registado já estavam registados com igual ou maior profundidade. Como as 4 regras são relevantes para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa.

1. **A captura de diagnóstico declara e, quando a plataforma o permite, desliga o que esconde picos.** Suavização de taxa de fotogramas, desfocagem de movimento, limites de apresentação e qualquer opção que espalhe ou disfarce engasgos ficam registados na ficha de cada captura, com o estado ligado ou desligado, porque uma média aceitável com essas opções ligadas pode esconder exatamente os fotogramas longos que o o diretor sente. Desligar durante a medição é diagnóstico temporário e nunca autoriza desligar na experiência entregue sem decisão do o diretor, porque a leitura visual também é dele. Isto completa as regras anteriores de percentis e de segmentação, que obrigavam a medir a cauda, mas não obrigavam a declarar as opções que escondem a cauda antes de ela ser medida. Nas 4 portas, captura sem estado declarado das opções que escondem picos fica incompleta.
2. **O alvo de desempenho no telemóvel declara margem sustentada e prova-se com o aparelho quente.** O alvo escreve-se abaixo do orçamento do fotograma, com a margem declarada em percentagem ou em milissegundos, e a prova de fluidez no telemóvel exige sessão sustentada, com a mesma cena medida no início e depois de minutos de carga contínua, registando duração, estado de carga da bateria e se o aparelho já vinha quente. No exercício deste ciclo, margem de 20 por cento sobre 16,67 milissegundos dá alvo de 13,34 milissegundos, margem de 30 por cento dá 11,67 milissegundos, e um fotograma frio de 12 milissegundos passa a cerca de 21,82 milissegundos se a capacidade sustentada cair para 55 por cento da capacidade de pico. Percentagens de queda citadas por fontes comunitárias são hipóteses de exercício e nunca limites deste jogo; o que fica como regra é a margem declarada e a prova sustentada. Isto completa a regra anterior do alvo em percentil com critério de paragem, que declarava o alvo, mas não obrigava a margem nem a duração sustentada. Nas 4 portas, proposta de desempenho para telemóvel sem margem declarada e sem prova sustentada fica incompleta.
3. **Tempo de jogo, tempo de desenho e tempo de placa gráfica registam-se separados, porque desenho alto é submissão e não sombreamento.** Quando a ferramenta o expõe, a ficha separa o tempo da lógica e dos scripts, o tempo de preparar e submeter o desenho no processador e o tempo de sombrear na placa gráfica, e nomeia qual dos 3 está mais perto do tempo do fotograma. No exercício deste ciclo, jogo de 8 milissegundos, desenho de 15 milissegundos e placa gráfica de 10 milissegundos são limitados pelos 15 milissegundos do desenho, e reduzir a placa gráfica para 5 milissegundos ganha zero. Corrigir sombreamento quando quem manda é a submissão, ou corrigir scripts quando quem manda é a placa gráfica, é o erro que esta regra existe para impedir. Isto completa a classificação de gargalo já registada, que separava processador do cliente e placa gráfica do cliente, mas não separava a submissão do desenho dentro do processador. Nas 4 portas, diagnóstico de cliente sem os 3 tempos separados, quando a ferramenta os expõe, fica incompleto.
4. **Cada efeito repetível declara teto de nascimentos, teto de ativos e política quando o teto enche.** Para impactos, faíscas, moedas, marcas, detritos e qualquer efeito que nasce muitas vezes por segundo, a ficha declara nascimentos por segundo no pior caso, tempo de vida, ativos em simultâneo, teto de ativos e o que acontece quando o teto enche: descartar o nascimento novo, reutilizar o mais antigo ou expandir com limite e limpeza declarados. No exercício deste ciclo, 100 impactos por segundo com 0,5 segundos de vida são 50 ativos, e um teto de 20 limita o custo a 20. Efeito que é leitura de jogo, como quem está marcado ou a aura de quem apanha, nunca é descartado pelo teto sem decisão do o diretor; o teto aplica-se primeiro ao cosmético. Isto completa as regras anteriores de partículas vivas e de objetos temporários, que estimavam os vivos, mas não obrigavam a teto nem a política de cheio. Nas 4 portas, efeito repetível sem teto e sem política de cheio fica incompleto.

### Verificações acrescentadas à checklist

- [ ] Eu declarei o estado das opções que escondem picos em cada captura e desliguei-as durante a medição quando a plataforma o permitiu.
- [ ] Eu declarei a margem sustentada do alvo no telemóvel e provei a fluidez em sessão sustentada com o aparelho quente.
- [ ] Eu separei tempo de jogo, tempo de desenho e tempo de placa gráfica e nomeei qual dos 3 manda no fotograma.
- [ ] Eu declarei teto de nascimentos, teto de ativos e política de cheio de cada efeito repetível, sem descartar leitura de jogo.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 10 — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas deste ciclo, sem conta: lição 11 de efeitos visuais do GamineAI concluída integralmente nas 146 linhas públicas em https://gamineai.com/courses/3d-first-person-shooter/lessons/lesson-11-visual-effects-particle-systems e lição 11 de desempenho do curso de jogo web do GamineAI estudada nas linhas 0 a 700 de 1057 em https://gamineai.com/courses/web-game-with-ai/lessons/lesson-11-performance-scalability , com a continuação das linhas 701 a 1057 recusada por limite 429 e não repetida. As aberturas diretas do LearnTube e do CoderUlagam também foram recusadas por limite 429 e nenhum pedido foi repetido nem contornado. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido, nada foi construído no jogo nem no Studio, nada foi publicado e as 4 portas de auditoria não foram enfraquecidas. Só entraram as 2 regras seguintes, porque teto de efeitos ativos, partículas vivas, redução por distância, ativos partilhados, limpeza de ouvintes, reservas de objetos e espera máxima do agrupamento já estavam registados com igual ou maior profundidade. Números de partículas e de distâncias do outro motor não entraram como limites deste jogo. Como as 2 regras são relevantes para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa.

1. **Marcas persistentes no mundo têm orçamento próprio, separado do orçamento de partículas.** Buracos, queimaduras, pegadas, marcas de habilidade e qualquer marca que fica no mundo depois do impacto declaram número vivo no pior caso, área que cada marca cobre no ecrã, camadas transparentes sobrepostas quando muitas marcas caem no mesmo sítio, tempo de vida, forma de desaparecimento e política quando o teto enche: descartar a marca nova, reutilizar a mais antiga ou encurtar a vida das mais velhas. Uma marca pequena repetida 1000 vezes no mesmo corredor pode custar mais preenchimento de ecrã do que o efeito de impacto que a criou, porque o impacto morre em frações de segundo e a marca fica. Isto completa as regras anteriores de partículas vivas e de objetos temporários, que contavam o efeito que nasce e morre depressa, mas não obrigavam a contar o que fica colado ao mundo. Nas 4 portas, marca persistente sem teto, sem área e sem política de cheio fica incompleta.
2. **Cada efeito de 1 disparo prova a desativação automática mesmo quando tudo o resto falha.** Clarões, explosões, impactos e qualquer efeito que se liga por instantes declaram como se desligam sem depender de 1 único temporizador: emissão que acaba sozinha, prazo máximo de vida com vigia, ou limpeza do dono que desliga o efeito na morte, na saída e no fim da ronda. No exercício deste ciclo, 10 disparos por segundo com clarão de 0,15 segundos são apenas 1,5 clarões vivos em média, mas, se a desativação falhar, cada clarão esquecido continua a emitir e o custo cresce com o número de disparos em vez de ficar limitado. A prova exigida é cancelar o temporizador, matar o dono e acabar a ronda durante o efeito e confirmar que nada continua a emitir sem dono. Isto completa as regras anteriores de limpeza e de registo único do dono, que obrigavam a registar e a limpar, mas não obrigavam a provar a desativação quando o caminho normal de desligar é interrompido. Nas 4 portas, efeito de 1 disparo sem desativação automática provada fica incompleto.

### Verificações acrescentadas à checklist

- [ ] Eu declarei teto, área no ecrã, camadas, tempo de vida e política de cheio de cada marca persistente no mundo.
- [ ] Eu provei a desativação automática de cada efeito de 1 disparo com temporizador cancelado, dono morto e ronda acabada durante o efeito.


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

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 11 — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas deste ciclo: lição 11 de desempenho do curso de jogo web do GamineAI, concluída nas linhas 700 a 1057 de 1057, em https://gamineai.com/courses/web-game-with-ai/lessons/lesson-11-performance-scalability ; página completa do curso de Luau do LearnTube, com 379 linhas, 10 módulos e 36 lições em vídeo, em https://learntube.ai/learn/course/luau ; página completa do curso móvel do CoderUlagam, com 111 linhas e 50 tópicos, em https://coderulagam.com/course/gamedev-mobile ; e passo 1 de 7 da lição de otimização do RoCourse, em https://ro-course.vercel.app/lessons/optimization . Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido e nenhum vídeo é declarado visto. Só entraram regras que acrescentam uma obrigação nova ao método anterior, porque qualidade adaptativa com limiares diferentes, percentis em vez de médias, omissão coordenada, orçamento sustentado com o aparelho quente e separação de tempos já estavam registados com igual ou maior profundidade.

1. **Ocultação por vista separa desenho de simulação.** Esconder uma entidade do desenho porque está fora do ecrã, longe da câmara ou atrás de uma parede não autoriza pausar a lógica dessa entidade quando ela afeta apanhar, temporizadores, recompensas, movimento de bots ou qualquer estado partilhado entre jogadores. Só trabalho puramente cosmético, como partículas decorativas e animação que ninguém pode usar para decidir, pode pausar fora da vista, e mesmo esse prova a retoma e o estado correto ao reentrar no ecrã, sem salto, sem acumulação escondida e sem efeito duplicado. O exemplo público estudado neste ciclo atualizava apenas as entidades visíveis, o que pouparia 90 por cento das atualizações com 100 entidades e 10 visíveis, mas congelaria o apanhador fora do ecrã. Nas 4 portas, qualquer pausa por vista sem lista do que pausa, do que continua e da prova de reentrada fica bloqueada.
2. **Cada limiar de subida de qualidade prova que é alcançável sob o teto real de apresentação.** A regra anterior de qualidade adaptativa já obrigava a limiares diferentes nos dois sentidos, a tempo mínimo em cada nível e à lista exata do que cada nível muda, mas não obrigava a provar que o limiar de subida pode alguma vez ser atingido na plataforma. Com alvo de 60 fotogramas por segundo, um limiar de subida acima de 110 por cento do alvo exige mais de 66 fotogramas por segundo, e se a apresentação estiver limitada a 60, a qualidade baixa nunca recupera, mesmo depois de o problema desaparecer e de o aparelho arrefecer. Por isso, cada limiar declara o seu valor em fotogramas por segundo e em milissegundos por frame, o teto de apresentação assumido por plataforma e a conta que mostra o limiar abaixo desse teto, com margem para variação normal. Nas 4 portas, limiar de subida sem prova de alcançabilidade fica incompleto.
3. **Cada gerador de carga prova a sua própria limpeza no fim do teste.** As regras anteriores de teste de carga já obrigavam a declarar a forma da carga, a duração, a condição de paragem, o tempo de recuperação e a omissão coordenada, mas não obrigavam a provar que o gerador desaparece quando o teste acaba. O exemplo público estudado neste ciclo criava 100 clientes simulados, cada um com o seu temporizador de 100 milissegundos, o que gera 1000 mensagens por segundo, e não mostrava limpeza nenhuma. Clientes, temporizadores, ouvintes e bots de teste que sobrevivem ao teste continuam a gastar processador e rede e contaminam a medição seguinte, que passa a medir o teste anterior em vez do jogo. Por isso, cada teste de carga conta clientes, temporizadores e ouvintes antes e depois, declara quem os desliga e prova os contadores de volta ao valor inicial antes de qualquer medição seguinte ser aceite. Nas 4 portas, resultado de carga sem prova de limpeza do gerador não prova ausência de lag.

### Verificações acrescentadas à checklist

- [ ] Eu separei, em cada ocultação ou pausa por vista, o que deixa de ser desenhado do que continua a ser simulado, e provei a retoma e o estado ao reentrar.
- [ ] Eu provei, com números por plataforma, que cada limiar de subida de qualidade fica abaixo do teto real de apresentação e pode ser atingido.
- [ ] Eu contei clientes, temporizadores e ouvintes do gerador de carga antes e depois do teste e provei a limpeza completa antes da medição seguinte.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 12 — Bug — Desempenho, lag e erros

Só entraram regras que acrescentam uma obrigação nova ao método anterior. Medir primeiro, separar tempo de processador e de placa gráfica, margem sustentada com o aparelho quente, reservas reutilizáveis com limite e reposição, teto de efeitos repetíveis e limpeza de conexões já estavam registados com igual ou maior profundidade e não entraram como regras repetidas. Os números citados por fontes comunitárias, como usar apenas 65 por cento do orçamento do fotograma no telemóvel, teto de memória móvel de 1 a 1,5 gigabytes e redução térmica para 50 a 70 por cento do pico, ficam registados como hipóteses a confirmar nos documentos oficiais ou em medição própria, e não como limites oficiais do projeto.

1. **A energia por fotograma e os fotogramas descartados entram na conta do telemóvel.** As regras anteriores já obrigavam a margem sustentada e a sessão com o aparelho quente, mas não obrigavam a contar a energia de cada fotograma nem os fotogramas desenhados que o ecrã nunca mostra. Desenhar acima da taxa de atualização do ecrã, ou numa taxa que não é divisor exato dessa taxa, gasta processador, placa gráfica e bateria em fotogramas descartados ou apresentados com trepidação, e esse gasto transforma-se em calor que depois reduz a capacidade sustentada. Por isso, cada alvo de taxa declara a taxa de atualização assumida por plataforma, se o alvo é essa taxa ou um divisor exato dela, quantos fotogramas por segundo seriam desenhados sem serem mostrados no pior caso e qual é a política em menus e em inatividade, onde desenhar à taxa máxima sem necessidade só produz calor. Nas 4 portas, alvo de taxa sem esta conta fica incompleto no telemóvel.
2. **O aviso de memória baixa do servidor tem manipulador barato, idempotente e confirmado antes de ser ligado.** As regras anteriores já obrigavam a provar fugas por ciclos e a limpar tabelas e conexões no fim de vida, mas não tratavam o sinal de aviso de memória baixa do servidor que as fontes públicas deste ciclo descrevem como repetido enquanto a pressão durar e sem garantia de salvar o servidor. Antes de qualquer código depender desse sinal, o nome, o lado onde dispara, a cadência e a semântica confirmam-se nos documentos oficiais da Roblox ou numa medição própria, porque fonte comunitária não é contrato da plataforma. Confirmado o sinal, o manipulador é barato e idempotente: pode disparar muitas vezes seguidas sem custo crescente, liberta apenas caches reconstruíveis e efeitos cosméticos declarados, nunca apaga moeda, progresso, posse nem estado de ronda, e regista quantas vezes disparou e quanta memória cada libertação recuperou. Nas 4 portas, manipulador de memória baixa que possa apagar estado com consequência, ou que custe mais do que liberta, bloqueia a candidata.
3. **A política de expulsão de uma reserva reutilizável declara-se por classe de consequência.** As regras anteriores já obrigavam a reserva a ter limite, reposição completa e contador de geração, e o teto de efeitos repetíveis a ter política quando enche, mas não separavam a política pelo que acontece quando o objeto expulso ainda fazia falta. Roubar o objeto ativo mais antigo só é aceitável para cosmética substituível, como faíscas, pegadas e texto de dano flutuante; descartar o nascimento novo quando o teto enche só é aceitável para cosmética dispensável; e objeto que decide apanhar, dano, recompensa ou leitura de jogo nunca é roubado nem descartado em silêncio, porque a poupança compraria um erro de lógica. Para essa classe, a reserva declara capacidade prévia suficiente para o pior caso, ou expansão com corte declarado no fim da ronda, com o pico de memória registado. Nas 4 portas, reserva sem política por classe fica incompleta.

### Verificações acrescentadas à checklist

- [ ] Eu declarei, por plataforma, a taxa de atualização assumida, se o alvo é essa taxa ou um divisor exato dela, os fotogramas desenhados sem serem mostrados e a política em menus e em inatividade.
- [ ] Eu confirmei o sinal de aviso de memória baixa do servidor nos documentos oficiais ou em medição própria e provei que o manipulador é barato, idempotente e incapaz de apagar estado com consequência.
- [ ] Eu declarei a política de expulsão de cada reserva por classe de consequência e provei que nenhum objeto de apanhar, de dano, de recompensa ou de leitura de jogo é roubado ou descartado em silêncio.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 13 — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas deste ciclo: página do curso móvel do CoderUlagam, com 111 linhas, 50 tópicos, capítulos 1 e 2 incluídos e capítulos 3 em diante apenas com subscrição Pro, em https://coderulagam.com/course/gamedev-mobile ; tópico 1 do capítulo 1 tentado pela ligação pública e devolvido em apenas 4 linhas sem texto da lição extraível; tópico 2 do capítulo 1 recusado com limite 429 e não repetido; programa das 6 lições interativas do RoCourse e programa do curso de desenvolvimento de jogos do LearnTube devolvidos pelas pesquisas; e fontes públicas de cruzamento da Arm sobre desenho por mosaicos e de Android sobre eliminação de passagens de desenho desnecessárias, estudadas apenas no conteúdo devolvido pelas pesquisas, com a abertura direta da página da Arm recusada com limite 429 e não repetida. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido, nenhum vídeo é declarado visto e nada foi publicado no jogo. Só entrou 1 regra, porque desenho por mosaicos em memória dentro do chip, custo dominante em mover dados e em trocar de destino de desenho, passagens de ecrã inteiro contadas por vista, camadas transparentes sobrepostas, margem sustentada com o aparelho quente e separação de tempo de processador e de placa gráfica já estavam registados com igual ou maior profundidade.

1. **Cada passagem de desenho declara o consumidor da sua saída.** As regras anteriores já obrigavam a contar passagens de ecrã inteiro e camadas sobrepostas por vista e a tratar a placa gráfica do telemóvel como trabalho por mosaicos com custo dominante em mover dados, mas não obrigavam a provar que cada passagem tem quem use o resultado. Uma passagem sem chamadas de desenho, uma passagem cuja saída nenhum ecrã, vista ou passagem seguinte consome, um efeito de ecrã inteiro com intensidade nula ou âmbito vazio e 2 passagens seguidas que podem ser fundidas sem mudar a imagem são trabalho de mover dados sem benefício, e no telemóvel esse movimento é exatamente o custo dominante. Por isso, cada efeito de pós-processamento, cada vista duplicada e cada passagem declarada registam dono, âmbito, consumidor da saída e o nível de qualidade em que desaparecem, e a auditoria pergunta, por esta ordem, se a passagem desenha alguma coisa, se alguém consome a saída e se pode ser fundida com a vizinha sem mudar a leitura aprovada pelo o diretor. Remover ou desligar só se aplica a passagem provada sem consumidor ou sem efeito visível, com medição antes e depois no mesmo cenário, e nunca a efeito aprovado de que o o diretor gosta, porque apagar efeito aprovado continua a ser regressão e não otimização. Isto é matéria da Glow — Efeitos visuais e da Diva — Interface e GUI; o Bug — Desempenho, lag e erros conta passagens, consumidores e píxeis movidos por segundo. Nas 4 portas, passagem de desenho sem consumidor declarado fica incompleta.

### Verificações acrescentadas à checklist

- [ ] Eu declarei, para cada passagem de desenho e cada efeito de ecrã inteiro, o consumidor da saída, e provei que nenhuma passagem sem chamadas, sem consumidor ou sem efeito visível continua ativa sem justificação medida.

## Chão duplicado da 4.8 — exatamente 1 camada visível, 2026-12-13

1. Na 4.8 publicada, versão Roblox 209, ficaram 2 camadas de chão visíveis e opacas com o topo em Y igual a 0: 1 `ChaoLobby` antigo de 300 por 1 por 300 studs, na linha 1264 do TagLobby, e 100 `ChaoQuadriculadoV7` novos de 30 por 0,22 por 30 studs, nas linhas 1196 a 1209 do mesmo script, sobrepostos em 90000 studs quadrados com z-fighting. A reconciliação que baixou o topo dos quadrados de 0,22 studs para 0 pôs os 2 topos coplanares.
2. A auditoria falhou porque o manifesto esperava as 100 peças novas e a peça antiga ao mesmo tempo, nas linhas 285, 319 e 320, e contava presença por nome sem topos Y, sem transparência e sem área visível. Contar que o novo existe não prova que o antigo saiu.
3. Regra ativa: em toda a porta 2, contar camadas por nome com peças, topo Y, transparência, colisão e área visível; a área visível no plano de andamento tem de ser 90000 studs quadrados e nunca 180000; 2 superfícies opacas visíveis com topos a menos de 0,05 studs bloqueiam; toda a substituição visual prova a saída do substituído; o manifesto declara o estado final com 1 camada visível e nunca a soma do antigo com o novo.
4. Correção de referência: o chão antigo passa a `Transparency` igual a 1 depois de os quadrados existirem e fica como estrutura e colisão, porque os quadrados não têm colisão e porque o TagJogo, o TagLoading e o TagV25Diagnostico procuram o `ChaoLobby` pelo nome. O vigia do diagnóstico repõe posição, tamanho, ancoragem e colisão, mas não repõe a transparência.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 18 — Bug — Desempenho, lag e erros

Fontes públicas e gratuitas deste ciclo, apenas da lista congelada e sem conta: página do curso móvel do CoderUlagam, com 111 linhas e 50 tópicos, em https://coderulagam.com/course/gamedev-mobile , e tópico 1 do capítulo 1, «CPU vs GPU on Mobile», concluído em leitura integral nas 67 linhas públicas em https://coderulagam.com/learn/gamedev-mobile/gamedev-mobile-ch01-topic01 . Os tópicos 2 a 5 do capítulo 1 foram obtidos sem texto legível extraível, os restantes tópicos do capítulo 2 continuam por enumerar, o índice do RoCourse e 4 páginas de vídeos registados foram recusados com erro 429 e nenhum pedido recusado foi repetido nem contornado na mesma fonte neste ciclo. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido, nenhum vídeo é declarado visto e nada foi publicado no jogo. Só entrou 1 regra, porque desenho por mosaicos em memória dentro do chip, custo dominante em mover dados e em trocar de destino de desenho, passagens de ecrã inteiro com consumidor declarado, camadas transparentes sobrepostas e separação de tempo de processador e de placa gráfica já estavam registados com igual ou maior profundidade. Como a regra é relevante para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa, sem enfraquecer as 4 portas.

1. **No telemóvel, a ficha de desenho declara os despejos e as recargas de imagem e os custos que só existem fora do mosaico.** As regras anteriores já obrigavam a ler a placa gráfica do telemóvel como trabalho por mosaicos, a contar passagens de ecrã inteiro e camadas transparentes sobrepostas e a declarar o consumidor de cada passagem, mas não obrigavam a separar o que fica dentro do mosaico do que é despejado para a memória principal e recarregado. Na lição concluída neste ciclo, cor e profundidade vivem em memória rápida dentro do chip durante o mosaico e apenas a cor final é escrita; trocar de destino de desenho a meio do fotograma força despejo e recarga; a suavização de bordas por amostras múltiplas pode ser quase gratuita dentro do mosaico quando resolvida sem guardar a imagem com amostras, e cara quando essa imagem é guardada e relida fora dele; e a transparência sobreposta quebra a remoção de superfícies ocultas que o desenho por mosaicos faria de graça. Por isso, cada efeito de ecrã inteiro, cada vista duplicada e cada nível de qualidade no telemóvel declaram quantas vezes a imagem completa é despejada e recarregada por fotograma, se profundidade e amostras são guardadas fora do mosaico ou descartadas no fim da passagem, e que camadas transparentes impedem o descarte precoce das superfícies ocultas. Nenhum custo de suavização de bordas é assumido como caro nem como barato a partir de outro motor ou de outro aparelho: o que a plataforma faz com amostras e com profundidade confirma-se nos documentos oficiais ou em medição no aparelho do o diretor, e os intervalos de largura de banda citados pela lição para outros aparelhos nunca entram como limites deste jogo. Isto é matéria da Glow — Efeitos visuais e da Diva — Interface e GUI; o Bug — Desempenho, lag e erros conta despejos, recargas e camadas que derrotam o descarte precoce. Nas 4 portas, ficha de telemóvel sem despejos, recargas e destino da profundidade e das amostras declarados fica incompleta.

### Verificações acrescentadas à checklist

- [ ] Eu declarei, por vista e por nível de qualidade no telemóvel, quantas vezes a imagem completa é despejada e recarregada por fotograma, se profundidade e amostras são guardadas fora do mosaico ou descartadas, e que camadas transparentes impedem o descarte precoce das superfícies ocultas, sem assumir custo de suavização de bordas de outro motor ou de outro aparelho.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 19 — Bug — Desempenho, lag e erros

Fonte pública e gratuita deste ciclo, apenas da lista congelada e sem conta: tópico 2 do capítulo 1 do CoderUlagam, «Memory Constraints (RAM)», concluído em leitura integral nas 70 linhas públicas em https://coderulagam.com/learn/gamedev-mobile/gamedev-mobile-ch01-topic02 , a partir da página do curso com 111 linhas e 50 tópicos em https://coderulagam.com/course/gamedev-mobile . O tópico 3, «Thermal Throttling», foi obtido sem texto legível extraível, o tópico 4, «Battery Life Impacts», foi recusado com erro 429 e não foi repetido nem contornado, e por isso o tópico 5, «Architecture (ARM)», e os restantes tópicos do capítulo 2 não foram tentados neste ciclo nessa fonte. O índice do RoCourse abriu nas linhas 0 a 65 de 91 e a continuação foi recusada com erro 429 e não foi repetida, por isso as 6 lições interativas continuam por concluir. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube, com 379 linhas, da Arm, com 12 linhas, e da Class Central, com 65 linhas, abriram neste ciclo apenas como programas e descrições; nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido e nada foi publicado no jogo. Só entrou 1 regra, porque orçamento de memória por sistema, prova de fuga por ciclos, limpeza de conexões e tabelas, aviso de memória baixa do servidor e orçamento de texturas com mipmaps já estavam registados com igual ou maior profundidade. Os tetos de memória por escalão de aparelho citados pela lição ficam registados como afirmação da fonte, e não como limites deste jogo. Como a regra é relevante para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa, sem enfraquecer as 4 portas.

1. **No telemóvel, o pico de memória do cliente declara-se por escalão de aparelho e conta a transição inteira, porque o sistema operativo pode matar o processo em silêncio.** As regras anteriores já obrigavam a orçamento de memória por sistema, a prova de fuga por ciclos e a manipulador barato do aviso de memória baixa do servidor, mas não obrigavam a declarar o teto do cliente por escalão de aparelho nem o pico durante a troca de mapa. Na lição concluída neste ciclo, a memória do telemóvel é uma só reserva partilhada entre processador, placa gráfica, sistema operativo e aplicações em segundo plano, sem ficheiro de troca que amorteça picos; ao cruzar a marca de água do sistema operativo, o processo pode ser terminado de imediato e sem pilha de erro gerida, o que faz uma morte por memória parecer um fecho sem causa nos registos. Por isso, cada mapa e cada transição declaram, por escalão de aparelho e como hipótese a confirmar em medição própria e nos documentos oficiais, o pico de memória do cliente e não apenas a memória em regime; o pico da transição conta o conteúdo que sai ainda vivo mais o conteúdo que entra, e carregar o mapa seguinte antes de libertar o anterior é proibido como método quando essa soma cruza o teto declarado; caches reconstruíveis e cosmética declarada são a primeira libertação perante pressão de memória, e nunca moeda, progresso, posse nem estado de ronda; e um desaparecimento do cliente sem erro registado entra na taxonomia de erros como classe própria de morte silenciosa provável por memória, separada de queda de rede e de erro de script, com o último pico e o escalão do aparelho registados quando a plataforma o permite. No exercício deste ciclo, 1 textura de 2048 por 2048 píxeis com 4 bytes por píxel ocupa [identificador removido] bytes, ou seja, 16 mebibytes, e com mipmaps, multiplicando por 4 terços, cerca de 21,33 mebibytes; 10 texturas dessas são cerca de 213,33 mebibytes só em texturas. Se o mapa que sai ocupar 800 megabytes e o mapa que entra ocupar outros 800 megabytes, carregar antes de libertar faz pico de 1600 megabytes, enquanto libertar primeiro mantém o pico perto de 800 megabytes mais o tampão declarado. Estes números são aritmética de ordem de grandeza fora do jogo e não são medição do cliente da Roblox nem do telemóvel do o diretor. Nas 4 portas, mapa ou transição sem pico de memória do cliente por escalão, sem soma do que sai com o que entra e sem classe de morte silenciosa declarados fica incompleto.

### Verificações acrescentadas à checklist

- [ ] Eu declarei, por escalão de aparelho, o pico de memória do cliente de cada mapa e de cada transição, contei o conteúdo que sai ainda vivo mais o conteúdo que entra, provei que não carrego o mapa seguinte antes de libertar o anterior quando a soma cruza o teto declarado e registei o desaparecimento sem erro como classe própria de morte silenciosa provável por memória.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 21 — Bug — Desempenho, lag e erros

Fonte pública e gratuita deste ciclo, apenas da lista congelada e sem conta: tópico 3 do capítulo 1 do CoderUlagam, «Thermal Throttling», concluído em leitura integral nas 97 linhas públicas em https://coderulagam.com/learn/gamedev-mobile/gamedev-mobile-ch01-topic03 , a partir da página do curso com 111 linhas e 50 tópicos em https://coderulagam.com/course/gamedev-mobile . Os tópicos 4 e 5 do capítulo 1, «Battery Life Impacts» e «Architecture (ARM)», foram abertos 1 vez cada um e obtidos sem texto legível extraível, e nenhum pedido foi repetido neste ciclo. Os restantes tópicos do capítulo 2 continuam por enumerar, porque 1 pesquisa pública dentro do mesmo curso só devolveu outra vez o tópico 1 do capítulo 2, «Object Pooling», já estudado no ciclo seguinte 12. O índice do RoCourse abriu nas linhas 0 a 65 de 91 e a continuação foi recusada com erro 429 e não foi repetida nem contornada, por isso as 6 lições interativas continuam por concluir. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube, com 379 linhas, da Arm, com 12 linhas, e da Class Central, com 65 linhas, abriram neste ciclo apenas como programas e descrições; nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido e nada foi publicado no jogo. Só entrou 1 regra, porque margem sustentada com o aparelho quente, energia por fotograma, fotogramas descartados, política em menus e qualidade adaptativa com limiares diferentes já estavam registados com igual ou maior profundidade. Os intervalos de potência, de temperatura e de queda de relógio citados pela lição ficam registados como afirmação da fonte, e não como medição nem como limites deste jogo. Como a regra é relevante para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa, sem enfraquecer as 4 portas.

1. **O estado térmico é sinal de entrada próprio, com tabela de níveis e alívio preventivo antes do penhasco, e a sua exposição pela plataforma confirma-se antes de ser usado.** As regras anteriores já obrigavam a margem sustentada, a prova com o aparelho quente, a energia por fotograma e a qualidade adaptativa que desce depressa e sobe devagar a partir de limiares de desempenho, mas não tratavam o estado térmico do aparelho como sinal distinto do tempo de fotograma. Na lição concluída neste ciclo, o telemóvel dissipa calor sem ventoinha, sustenta muito menos potência do que o pico curto e, ao atingir o limite de temperatura, o sistema operativo reduz os relógios do processador e da placa gráfica de uma só vez, transformando um teste curto e frio de 60 fotogramas por segundo numa sessão longa e aos soluços. Por isso, se um governador térmico nosso existir um dia, a ficha declara a tabela completa de níveis térmicos, do nominal ao crítico, com o que cada nível muda em escala de resolução com píxeis resultantes, distância de sombras e teto de taxa, a ordem de alívio do menos visível para o mais visível, o tempo mínimo em cada nível, a recuperação com limiar diferente para não oscilar e o arrefecimento em menus e no lobby entre rondas. O alívio é preventivo e gradual, antes de o sistema operativo cortar os relógios de forma violenta, e nunca apaga efeito aprovado nem leitura de jogo sem decisão do o diretor. Antes de qualquer código depender desse sinal, confirma-se nos documentos oficiais da Roblox ou em medição própria se o cliente expõe estado térmico ao jogo, com que nomes, cadência e semântica, porque as interfaces citadas pela lição são de outro motor e de sistemas operativos móveis, e fonte comunitária não é contrato da plataforma. Sem essa confirmação, o estado térmico continua a ser variável de medição registada por fora, com duração da sessão, estado de carga e aparelho quente ou frio, e não um sinal inventado dentro do jogo. No exercício deste ciclo, escala linear de resolução de 85 por cento são 72,25 por cento dos píxeis e escala de 70 por cento são 49 por cento dos píxeis, porque a área cai com o quadrado da escala; e um fotograma frio de 10 milissegundos passa a cerca de 16,67 milissegundos se a capacidade cair para 60 por cento e a 25 milissegundos se cair para 40 por cento. Estes números são aritmética de ordem de grandeza fora do jogo e não são medição do telemóvel do o diretor. Nas 4 portas, governador térmico ou alvo sustentado de telemóvel sem tabela de níveis, sem ordem de alívio, sem recuperação e sem confirmação da exposição do sinal fica incompleto.

### Verificações acrescentadas à checklist

- [ ] Eu confirmei nos documentos oficiais ou em medição própria se o cliente expõe estado térmico ao jogo e, se um governador térmico existir, declarei a tabela de níveis com escala de resolução e píxeis resultantes, distância de sombras, teto de taxa, ordem de alívio, tempo mínimo em cada nível, recuperação sem oscilação e arrefecimento em menus e no lobby, sem apagar efeito aprovado nem leitura de jogo.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 22 — Bug — Desempenho, lag e erros

Fonte pública e gratuita deste ciclo, apenas da lista congelada e sem conta: tópico 5 do capítulo 1 do CoderUlagam, «Architecture (ARM)», concluído em leitura integral nas 77 linhas públicas em https://coderulagam.com/learn/gamedev-mobile/gamedev-mobile-ch01-topic05 , a partir da página do curso com 111 linhas e 50 tópicos em https://coderulagam.com/course/gamedev-mobile . O tópico 4, «Battery Life Impacts», foi obtido sem texto legível extraível e nenhum pedido foi repetido neste ciclo. Os restantes tópicos do capítulo 2 continuam por enumerar, porque 1 pesquisa pública dentro do mesmo curso só devolveu outra vez o tópico 1 do capítulo 2, «Object Pooling», já estudado no ciclo seguinte 12. O índice do RoCourse abriu nas 91 linhas públicas, BUG-ROC-U0001 expôs apenas 7 linhas de título, descrição e introdução e a abertura de BUG-ROC-U0002 foi recusada com erro 429 e não foi repetida nem contornada, por isso as 6 lições interativas continuam por concluir. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube, com 379 linhas, da Arm, com 12 linhas, e da Class Central, com 65 linhas, abriram neste ciclo apenas como programas e descrições; nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido e nada foi publicado no jogo. Só entrou 1 regra, porque evento antes de polling, escalonador central desfasado, yield em todos os caminhos, localidade dos dados quentes, margem sustentada com o aparelho quente, energia por fotograma e estado térmico já estavam registados com igual ou maior profundidade. Vetorização, compilação antecipada, ordenação fraca de memória e binários de 32 bits não foram adotados, porque são de outro motor e de código nativo e não têm equivalente confirmado no Luau da Roblox. Como a regra é relevante para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa, sem enfraquecer as 4 portas.

1. **Os acordares sem trabalho contam-se e a espera ativa é proibida, com prova de silêncio em inatividade.** As regras anteriores já obrigavam a evento antes de polling, a escalonador central com taxas desfasadas e a yield em todos os caminhos de espera, mas não obrigavam a contar quantas vezes cada sistema acorda para descobrir que não tem trabalho, nem a provar que o jogo fica silencioso quando nada está a acontecer. Na lição concluída neste ciclo, esperas ativas em ciclo e sobrecarga contínua mantêm os núcleos grandes do telemóvel em tensão máxima e provocam redução térmica em minutos, enquanto tarefas curtas que terminam depressa deixam os núcleos voltar a estados de baixo consumo. Na Roblox, o equivalente não é controlar núcleos, que a plataforma não expõe, e sim não acordar sem necessidade: cada sistema periódico declara acordares por minuto, acordares com trabalho, acordares vazios e a percentagem de vazios, por fase do jogo, e declara o seu estado em inatividade no lobby, em menus, entre rondas e depois da morte, onde o esperado é dormir sobre evento ou sobre cadência longa declarada, e nunca verificar em cada fotograma se já aconteceu alguma coisa. Espera ativa, ciclo que gira à espera de uma condição e verificação por fotograma de uma condição que muda raramente são proibidos como método, mesmo quando cada verificação isolada é barata, porque o custo está em acordar e em impedir o descanso, e não apenas no tempo de cada verificação. A prova exigida é um contador em janela conhecida, com o número esperado escrito ao lado: no exercício deste ciclo, 20 sistemas a verificar em cada fotograma a 60 fotogramas por segundo acordam 1200 vezes por segundo e 72000 vezes por minuto, e, se cada um só tiver trabalho útil 1 vez por segundo, 1180 desses acordares por segundo, ou seja, 98,33 por cento, são vazios. Estes números são aritmética de ordem de grandeza fora do jogo e não são medição do cliente da Roblox nem do telemóvel do o diretor, e os intervalos de minutos até à redução térmica citados pela lição ficam como afirmação da fonte. Nas 4 portas, sistema periódico sem acordares por minuto, sem percentagem de vazios e sem estado de inatividade declarado fica incompleto.

### Verificações acrescentadas à checklist

- [ ] Eu declarei, por sistema periódico e por fase do jogo, acordares por minuto, acordares com trabalho, acordares vazios e percentagem de vazios, provei o silêncio em inatividade no lobby, em menus, entre rondas e depois da morte, e confirmei que nenhuma espera ativa nem verificação por fotograma de condição rara ficou no caminho.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 25 — Bug — Desempenho, lag e erros

Fonte pública e gratuita deste ciclo, apenas da lista congelada e sem conta: tópico 4 do capítulo 1 do CoderUlagam, «Battery Life Impacts», concluído em leitura integral nas 90 linhas públicas em https://coderulagam.com/learn/gamedev-mobile/gamedev-mobile-ch01-topic04 , a partir da página do curso com 111 linhas e 50 tópicos em https://coderulagam.com/course/gamedev-mobile . Com esta unidade, os 5 tópicos do capítulo 1 ficam concluídos em leitura integral. O tópico 5 do capítulo 2, «Memory Profiling», e a primeira das 6 lições interativas do RoCourse foram recusados com erro 429 e nenhum pedido recusado foi repetido nem contornado na mesma fonte neste ciclo; os tópicos 2, 3 e 4 do capítulo 2 continuam por enumerar. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, da Arm, com 12 linhas, e da Class Central, com 65 linhas, abriram apenas como programas e descrições; nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido e nada foi publicado no jogo. Só entrou 1 regra, porque energia por fotograma, política em menus e em inatividade, acordares vazios, espera ativa proibida, agrupamento de remotes, flush agrupado de dados guardados e proibição de pedido externo por evento já estavam registados com igual ou maior profundidade. Os intervalos de potência por subsistema e a duração da cauda de rádio citados pela lição ficam registados como afirmação da fonte e como hipótese de exercício, e não como medição nem como limites deste jogo. O tema escuro de interface para ecrãs OLED citado pela lição não foi adotado como regra, porque a cor e a leitura da interface aprovada são decisão do o diretor e da Diva — Interface e GUI, e nenhuma poupança de bateria autoriza mudar a interface aprovada sem essa decisão. Como a regra é relevante para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa, sem enfraquecer as 4 portas.

1. **Os acordares de rede contam-se pela cauda de energia, e não apenas por pedidos e por bytes.** As regras anteriores já obrigavam a agrupar remotes e escritas, a descartar telemetria antes de a construir e a proibir pedido externo por evento, mas não obrigavam a contar quanto tempo cada acordar de rede mantém o rádio do telemóvel em estado de alta potência depois de o pedido terminar. Na lição concluída neste ciclo, cada pedido isolado de telemetria ou de análise acorda o modem celular e a cauda de energia mantém-no acordado durante 10 a 15 segundos, por isso um gotejar de pedidos pequenos e frequentes pode manter o rádio acordado sem parar, mesmo quando cada pedido é barato em bytes e em processador. Por isso, todo o tráfego não urgente, como telemetria, análise, relatórios e sinais de vida, declara acordares de rede por minuto por fase do jogo, a janela de agrupamento declarada, o gatilho de descarga por tamanho, por tempo ou por pausa e por fim de sessão, e a fração estimada do tempo em cauda de rádio com a hipótese escrita ao lado; tráfego urgente de jogo, que decide apanhar, compra ou recompensa, fica fora desta janela e declara-se como exceção com a sua cadência própria. Gotejar pedido pequeno a cada poucos segundos é proibido como método para tráfego não urgente, mesmo quando cada pedido isolado passa em todos os orçamentos de bytes. No exercício deste ciclo, com a cauda hipotética de 10 a 15 segundos citada pela fonte, 1 pedido a cada 5 segundos são 12 acordares por minuto e a cauda cobre 100 por cento do tempo, porque cada cauda nova começa antes de a anterior terminar; descarregar 1 vez a cada 60 segundos cobre 16,67 a 25 por cento do tempo em cauda, e 1 vez a cada 120 segundos cobre 8,33 a 12,5 por cento. Estes números são aritmética de ordem de grandeza fora do jogo, com a cauda da fonte como hipótese, e não são medição do cliente da Roblox nem do telemóvel do o diretor; o que a plataforma e a ligação reais fazem confirma-se em medição própria antes de qualquer cadência ser declarada ótima. Nas 4 portas, tráfego não urgente sem acordares de rede por minuto, sem janela de agrupamento e sem fração de cauda estimada fica incompleto no telemóvel.

### Verificações acrescentadas à checklist

- [ ] Eu declarei, para todo o tráfego não urgente, acordares de rede por minuto por fase do jogo, janela de agrupamento, gatilho de descarga por tamanho, por tempo ou por pausa e por fim de sessão, fração estimada do tempo em cauda de rádio com a hipótese escrita ao lado e as exceções urgentes de jogo com cadência própria, sem gotejar pedidos pequenos e frequentes.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 26 — Bug — Desempenho, lag e erros

Fonte pública e gratuita deste ciclo, apenas da lista congelada e sem conta: tópico 5 do capítulo 2 do CoderUlagam, «Memory Profiling», concluído em leitura integral nas 65 linhas públicas em https://coderulagam.com/learn/gamedev-mobile/gamedev-mobile-ch02-topic05 , a partir da página do curso com 111 linhas e 50 tópicos em https://coderulagam.com/course/gamedev-mobile . Os tópicos 2, 3 e 4 do capítulo 2 existem pelos identificadores estáveis do próprio curso, mas os títulos e o texto continuam sem ser expostos na página pública, que só mostra o capítulo 1. No RoCourse, BUG-ROC-U0001 e BUG-ROC-U0002 expuseram apenas 7 linhas cada um e a abertura de BUG-ROC-U0003 foi recusada com erro 429 e não foi repetida nem contornada, por isso as 6 lições interativas continuam por concluir. Nenhuma transcrição pública integral dos vídeos registados foi obtida, nenhum vídeo é declarado visto, nenhuma conta foi criada, nada foi pago, nenhum certificado foi pedido nem fingido e nada foi publicado no jogo. Só entrou 1 regra, porque prova de fuga por ciclos com regresso à linha de base, orçamento de memória por sistema, pico de transição por escalão de aparelho, conjunto de trabalho de texturas por vista e limpeza de conexões e tabelas já estavam registados com igual ou maior profundidade. As ferramentas de outro motor, o intervalo de 30 a 60 megabytes por destino de desenho e a percentagem de mortes por falta de memória citados pela lição ficam registados como afirmação da fonte, e não como medição nem como limites deste jogo. Como a regra é relevante para a auditoria, o compêndio partilhado `[caminho interno removido]` foi atualizado na mesma tarefa, sem enfraquecer as 4 portas.

1. **A prova de fuga faz-se por diferença de instantâneos por categoria e por contagem, com a cadeia de referências até ao dono que reteve.** As regras anteriores já obrigavam a provar a fuga por ciclos, com linha de base, repetição da ação e regresso ao estado inicial, mas um total que não regressa diz apenas que algo ficou, e não diz o que ficou nem quem o reteve. Na lição concluída neste ciclo, o protocolo é instantâneo no menu, entrada e saída do nível, regresso ao menu, segundo instantâneo e diferença entre os 2, em que qualquer recurso do nível ainda presente no segundo instantâneo é fuga com nome, e a memória separa-se em reservas distintas, a gerida, a nativa do motor e a gráfica ou do controlador, porque olhar só para uma reserva esconde as outras. Na Roblox, a tradução é declarar, para cada prova de fuga, o estado inicial nomeado, o percurso repetido com o número de ciclos, o estado final depois de sair e de esperar a libertação declarada, e a diferença por categoria e por contagem, e não apenas por megabytes totais: instâncias por classe, scripts e ligações vivas, tabelas por jogador, por personagem e por bot, texturas únicas, sons, animações e memória por categoria onde a plataforma a expõe. Cada diferença positiva que sobrevive aos ciclos nomeia a cadeia de referências até ao dono que reteve, ou declara expressamente que a plataforma não expõe essa cadeia e que a atribuição foi feita por eliminação controlada de 1 sistema de cada vez. Números do editor ou do Studio nunca provam a memória do cliente real, e destinos de desenho e vistas duplicadas contam-se na reserva gráfica com largura, altura e bytes por píxel declarados, porque uma vista escondida pode reter dezenas de megabytes sem aparecer em nenhuma contagem de instâncias. No exercício deste ciclo, 2796 por 1290 píxeis são 3606840 píxeis, que são 14,43 megabytes com 4 bytes por píxel, 28,85 megabytes com 8 bytes, 43,28 megabytes com 12 bytes e 57,71 megabytes com 16 bytes; e uma diferença de mais 2 texturas e mais 10 instâncias depois de sair do nível, com malhas e sons iguais, aponta para o dono dessas 2 texturas e dessas 10 instâncias, enquanto o total sozinho não apontaria para nada. Estes números são aritmética de ordem de grandeza fora do jogo e não são medição do cliente da Roblox nem do telemóvel do o diretor. Nas 4 portas, prova de fuga só com total de memória, sem diferença por categoria e por contagem e sem dono que reteve nomeado ou impossibilidade declarada, fica incompleta.

### Verificações acrescentadas à checklist

- [ ] Eu provei cada fuga, ou a ausência dela, por diferença de instantâneos entre estado inicial nomeado e estado final depois de sair e de esperar a libertação declarada, por categoria e por contagem e não apenas por megabytes totais, nomeei a cadeia de referências até ao dono que reteve ou declarei que a plataforma não a expõe, separei as reservas gerida, nativa e gráfica e não usei números do editor ou do Studio como prova da memória do cliente real.

## Aprendizagem do clone de curso de 2026-12-13, ciclo seguinte 27 — Bug — Desempenho, lag e erros

Fonte pública e gratuita deste ciclo, apenas da lista congelada e sem conta: tópico 3 do capítulo 2 do CoderUlagam, «Asset Sizes (Textures/Models)», concluído em leitura integral nas 80 linhas públicas em https://coderulagam.com/learn/gamedev-mobile/gamedev-mobile-ch02-topic03 . As afirmações da fonte de que as texturas são 60 a 75 por cento da memória em 90 por cento dos jogos móveis, de que a disciplina de orçamento corta 70 por cento da memória sem perda visual e os formatos e tetos de outro motor ficam registados como afirmação da fonte, e não como medição nem como limites deste jogo. O questionário de 5 perguntas não foi feito.

1. **O orçamento de recursos impõe-se na entrada e conta as cópias escondidas e os atributos por vértice.** As regras anteriores já obrigavam a declarar orçamento por sistema, conjunto de trabalho de texturas por vista e por percurso em megabytes, atlas por co-visibilidade e contagem de recursos por identificador único, mas tratavam o orçamento como declaração revista depois de o recurso existir. A lição concluída neste ciclo impõe o orçamento no momento da importação, por classe de uso, e nomeia 3 cópias que a contagem por identificador não vê: a cópia legível pelo processador que duplica a textura já residente na placa gráfica quando nenhum código precisa de ler píxeis, os atributos de vértice que nenhum material usa, como tangentes, cores ou canais de coordenadas extra, que pagam memória e largura de banda por vértice, e os objetos importados que ninguém desenha, como câmaras e luzes trazidas dentro do modelo. Na Roblox, a tradução é declarar, para cada modelo e cada textura que entra, a classe de uso e o tamanho máximo dessa classe, os mapas e canais realmente usados, os atributos de vértice realmente consumidos com bytes por vértice calculados, e a lista do que foi removido na entrada por não ser desenhado nem consultado, com a remoção verificada e não presumida. No exercício deste ciclo, 1 textura de 2048 por 2048 píxeis com 4 bytes por píxel são 16 megabytes, e 21,33 megabytes com mipmaps; 20 dessas texturas são 426,7 megabytes com mipmaps, contra 106,7 megabytes se forem de 1024 por 1024; e 100000 vértices com 64 bytes de atributos são 6,10 megabytes, contra 3,05 megabytes com 32 bytes depois de retirar os atributos não usados. Estes números são aritmética de ordem de grandeza fora do jogo e não são medição do cliente da Roblox nem do telemóvel do o diretor. Isto é matéria do Jeff — Modelos e da Icon — Imagem; o Bug — Desempenho, lag e erros conta classe, tamanho, cópias e bytes por vértice. Nas 4 portas, recurso que entra sem classe de uso, sem tamanho máximo dessa classe, sem cópias escondidas contadas e sem atributos por vértice declarados fica incompleto.

### Verificações acrescentadas à checklist

- [ ] Eu declarei, para cada modelo e cada textura que entrou, a classe de uso e o tamanho máximo dessa classe imposto na entrada, contei a cópia legível pelo processador quando ela existe, declarei os atributos de vértice realmente consumidos com bytes por vértice calculados e listei o que foi removido na entrada por não ser desenhado nem consultado, com a remoção verificada.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 31 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo, com 1 pedido a cada uma de 6 fontes, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. O tópico 2 do capítulo 2 do CoderUlagam devolveu apenas 4 linhas da casca da aplicação, sem título nem texto da lição, e o tópico 4 do capítulo 2 não foi tentado, pela regra de apenas 1 pedido por fonte. BUG-ROC-U0004, «Optimization — speed without guessing», expôs 9 linhas públicas com o passo 1 de 7, que apenas confirma medir primeiro e os 3 custos já registados, peças, ciclos e eventos. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube, com 476 linhas no total, da Arm, com 12 linhas, e da Class Central, com 65 linhas, abriram apenas como programas e descrições; nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Foram recusados 0 pedidos com erro 429 e nenhum pedido foi repetido. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Faltam exatamente os tópicos 2 e 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata é o tópico 2 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 31.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 32 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. O tópico 2 do capítulo 2 do CoderUlagam devolveu apenas 4 linhas da casca da aplicação, sem título nem texto da lição, e 1 pesquisa dentro do mesmo curso não expôs o título nem o texto do tópico 4 do capítulo 2. O índice do RoCourse abriu nas linhas 0 a 65 de 91 e a continuação foi recusada com erro 429, sem repetição nem contorno, por isso BUG-ROC-U0001 a BUG-ROC-U0006 não foram tentados neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, da Arm, com 12 linhas, e da Class Central, com 27 linhas, abriram apenas como programas e descrições; a abertura seguinte do LearnTube e a abertura seguinte da Class Central foram recusadas com erro 429, sem repetição nem contorno, nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Foram recusados 3 pedidos com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Faltam exatamente os tópicos 2 e 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata é o tópico 2 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 32.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 33 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. O tópico 2 do capítulo 2 do CoderUlagam devolveu apenas 4 linhas da casca da aplicação, sem título nem texto da lição, 1 pesquisa dentro do mesmo curso não expôs o título nem o texto do tópico 4 do capítulo 2 e a página do curso, com 111 linhas e 50 tópicos, expôs apenas o capítulo 1 enumerado. BUG-ROC-U0005 expôs 8 linhas públicas e BUG-ROC-U0006 expôs 10 linhas públicas, apenas com título, descrição e introdução que confirmam o método já registado sem o melhorar, o índice do RoCourse abriu nas linhas 0 a 65 de 91 e a continuação foi recusada com erro 429, sem repetição nem contorno. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de desenvolvimento de jogos, com 476 linhas lidas na íntegra como programa, do LearnTube de Luau, com 379 linhas, da Arm, com 12 linhas, e da Class Central, com 65 e 27 linhas, abriram apenas como programas e descrições; a abertura seguinte do LearnTube foi recusada com erro 429, sem repetição nem contorno, nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Foram recusados 2 pedidos com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Faltam exatamente os tópicos 2 e 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata é o tópico 2 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 33.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 34 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. O tópico 2 do capítulo 2 do CoderUlagam devolveu apenas 4 linhas da casca da aplicação, sem título nem texto da lição, 1 pesquisa dentro do mesmo curso não expôs o título nem o texto do tópico 4 do capítulo 2 e a abertura seguinte da página do curso foi recusada com erro 429, sem repetição nem contorno. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006, e a abertura seguinte de BUG-ROC-U0001 foi recusada com erro 429, sem repetição nem contorno, por isso BUG-ROC-U0002 a BUG-ROC-U0006 não foram tentados neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, do LearnTube de Roblox, com 353 linhas, da Arm, com 12 linhas, e da Class Central, com 65 e 27 linhas, abriram apenas como programas e descrições; a abertura seguinte do LearnTube foi recusada com erro 429, sem repetição nem contorno, nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida nas 3 pesquisas de transcrição dentro dos cursos já registados. Foram recusados 3 pedidos com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Faltam exatamente os tópicos 2 e 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata é o tópico 2 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 34.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 35 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. O tópico 2 do capítulo 2 do CoderUlagam devolveu apenas 4 linhas da casca da aplicação, sem título nem texto da lição, a página do curso, com 111 linhas e 50 tópicos, expôs apenas o capítulo 1 enumerado e 1 pesquisa dentro do mesmo curso não expôs o título nem o texto do tópico 4 do capítulo 2. BUG-ROC-U0004 expôs 9 linhas públicas com o passo 1 de 7 e BUG-ROC-U0005 expôs 8 linhas públicas, apenas com título, descrição e introdução que confirmam o método já registado sem o melhorar, e a abertura seguinte de BUG-ROC-U0006 foi recusada com erro 429, sem repetição nem contorno, por isso BUG-ROC-U0001 a BUG-ROC-U0003 não foram tentados neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, do LearnTube de Roblox, com 353 linhas, da Arm, com 12 linhas, e da Class Central, com 65 e 27 linhas, abriram apenas como programas e descrições; a abertura seguinte do LearnTube foi recusada com erro 429, sem repetição nem contorno, nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Foram recusados 2 pedidos com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Faltam exatamente os tópicos 2 e 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata é o tópico 2 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 35.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 36 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. Os tópicos 2 e 4 do capítulo 2 do CoderUlagam devolveram apenas 4 linhas da casca da aplicação cada um, sem título nem texto da lição, e 1 pesquisa dentro do mesmo curso não expôs os títulos nem o texto. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006, e a abertura seguinte de BUG-ROC-U0002 foi recusada com erro 429, sem repetição nem contorno. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, do LearnTube de desenvolvimento de jogos, com as linhas 0 a 383 de 476, da Arm, com 12 linhas, e da Class Central, com 65 e 27 linhas, abriram apenas como programas e descrições; a abertura seguinte do LearnTube foi recusada com erro 429, sem repetição nem contorno, nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Foram recusados 2 pedidos com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Faltam exatamente os tópicos 2 e 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata é o tópico 2 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 36.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 37 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. Os tópicos 2 e 4 do capítulo 2 do CoderUlagam devolveram apenas 4 linhas da casca da aplicação cada um, sem título nem texto da lição, e 1 pesquisa dentro do mesmo curso não expôs os títulos nem o texto. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006; BUG-ROC-U0001 e BUG-ROC-U0002 expuseram apenas 7 linhas cada um, BUG-ROC-U0003 expôs apenas 14 linhas e a abertura seguinte de BUG-ROC-U0004 foi recusada com erro 429, sem repetição nem contorno, pelo que BUG-ROC-U0005 e BUG-ROC-U0006 não foram tentados neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, do LearnTube de desenvolvimento de jogos, com as linhas 0 a 383 de 476, do LearnTube de Roblox, com 353 linhas, da Arm, com 12 linhas, e da Class Central, com 65 e 27 linhas, abriram apenas como programas e descrições, nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Foi recusado 1 pedido com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Faltam exatamente os tópicos 2 e 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata é o tópico 2 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 37.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 38 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. Os tópicos 2 e 4 do capítulo 2 do CoderUlagam devolveram apenas 4 linhas da casca da aplicação cada um, sem título nem texto da lição, e 1 pesquisa dentro do mesmo curso não expôs os títulos nem o texto. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006, e a abertura seguinte de BUG-ROC-U0001 foi recusada com erro 429, sem repetição nem contorno. As páginas públicas dos vídeos registados abriram apenas como programas e descrições, sem nenhum vídeo declarado visto e sem transcrição pública integral, e a abertura do curso de Roblox do LearnTube foi recusada com erro 429, sem repetição nem contorno. Resultado honesto: 0 unidades concluídas em leitura integral, 0 aprendizagens novas promovidas, 2 pedidos recusados com erro 429, e a próxima unidade exata continua a ser o tópico 2 do capítulo 2 do CoderUlagam. A paragem definitiva não ficou confirmada.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 39 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. Os tópicos 2 e 4 do capítulo 2 do CoderUlagam devolveram apenas 4 linhas da casca da aplicação cada um, sem título nem texto da lição, e 1 pesquisa dentro do mesmo curso não expôs os títulos nem o texto. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006, e a abertura seguinte de BUG-ROC-U0001 foi recusada com erro 429, sem repetição nem contorno. As páginas públicas dos vídeos registados abriram apenas como programas e descrições, sem nenhum vídeo declarado visto e sem transcrição pública integral, e a abertura do curso de Roblox do LearnTube foi recusada com erro 429, sem repetição nem contorno. Resultado honesto: 0 unidades concluídas em leitura integral, 0 aprendizagens novas promovidas, 2 pedidos recusados com erro 429, e a próxima unidade exata continua a ser o tópico 2 do capítulo 2 do CoderUlagam. A paragem definitiva não ficou confirmada.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 40 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. Os tópicos 2 e 4 do capítulo 2 do CoderUlagam devolveram apenas 4 linhas da casca da aplicação cada um, sem título nem texto da lição, e 1 pesquisa dentro do mesmo curso não expôs os títulos nem o texto. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006; BUG-ROC-U0001 expôs apenas 7 linhas e a abertura seguinte de BUG-ROC-U0002 foi recusada com erro 429, sem repetição nem contorno, pelo que BUG-ROC-U0003 a BUG-ROC-U0006 não foram tentados neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, do LearnTube de desenvolvimento de jogos, com as linhas 0 a 383 de 476, do LearnTube de Roblox, com 353 linhas, da Arm, com 12 linhas, e da Class Central, com 65 e 27 linhas, abriram apenas como programas e descrições, nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida nas 2 pesquisas de transcrição dentro dos cursos já registados. Foi recusado 1 pedido com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Faltam exatamente os tópicos 2 e 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata é o tópico 2 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 40.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 41 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. Os tópicos 2 e 4 do capítulo 2 do CoderUlagam devolveram apenas 4 linhas da casca da aplicação cada um, sem título nem texto da lição, e 1 pesquisa dentro do mesmo curso não expôs os títulos nem o texto. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006; a abertura seguinte de BUG-ROC-U0001 foi recusada com erro 429, sem repetição nem contorno, pelo que BUG-ROC-U0002 a BUG-ROC-U0006 não foram tentados neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, do LearnTube de desenvolvimento de jogos, com as linhas 0 a 383 de 476, da Arm, com 12 linhas, e da Class Central, com 65 e 27 linhas, abriram apenas como programas e descrições; a abertura do curso de Roblox do LearnTube foi recusada com erro 429, sem repetição nem contorno; nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida nas 2 pesquisas de transcrição dentro dos cursos já registados. Foram recusados 2 pedidos com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Faltam exatamente os tópicos 2 e 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata é o tópico 2 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 41.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 42 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. O tópico 2 do capítulo 2 do CoderUlagam abriu finalmente na íntegra, com 68 linhas públicas, enumerado como «Avoiding Garbage Collection», e ficou concluído em leitura integral; o tópico 4 do capítulo 2 devolveu apenas 4 linhas da casca da aplicação, sem título nem texto da lição. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006; BUG-ROC-U0001 e BUG-ROC-U0002 expuseram apenas 7 linhas cada um, BUG-ROC-U0003 expôs apenas 14 linhas e a abertura seguinte de BUG-ROC-U0004 foi recusada com erro 429, sem repetição nem contorno, pelo que BUG-ROC-U0005 e BUG-ROC-U0006 não foram tentados neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, do LearnTube de desenvolvimento de jogos, com as linhas 0 a 383 de 476, do LearnTube de Roblox, com 353 linhas, da Arm, com 12 linhas, e da Class Central, com 65 e 27 linhas, abriram apenas como programas e descrições, nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Foi recusado 1 pedido com erro 429 no total. Como a unidade concluída confirma o método já registado sem o melhorar de forma comprovada, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Falta exatamente o tópico 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata passa a ser o tópico 4 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 42.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 43 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. O tópico 2 do capítulo 2 do CoderUlagam já estava concluído em leitura integral no ciclo seguinte 42, pelo que a próxima unidade exata real era o tópico 4 do capítulo 2, que devolveu apenas 4 linhas da casca da aplicação, sem título nem texto da lição; 1 pesquisa dentro do mesmo curso não expôs o título nem o texto e a abertura seguinte da página do curso foi recusada com erro 429, sem repetição nem contorno. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006; a abertura seguinte de BUG-ROC-U0001 foi recusada com erro 429, sem repetição nem contorno, pelo que BUG-ROC-U0002 a BUG-ROC-U0006 não foram tentados neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, da Arm, com 12 linhas, e da Class Central, com 65 linhas, abriram apenas como programas e descrições; as aberturas seguintes do LearnTube de desenvolvimento de jogos e do vídeo de Android na Class Central foram recusadas com erro 429, sem repetição nem contorno; nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Foram recusados 4 pedidos com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Falta exatamente o tópico 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata continua a ser o tópico 4 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 43.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 44 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. O tópico 4 do capítulo 2 do CoderUlagam devolveu apenas 4 linhas da casca da aplicação, sem título nem texto da lição, e nem a pesquisa dentro do mesmo curso nem a página do curso, com 111 linhas públicas, expuseram o título nem o texto. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006; BUG-ROC-U0001 e BUG-ROC-U0002 expuseram apenas 7 linhas cada um e a abertura seguinte de BUG-ROC-U0003 foi recusada com erro 429, sem repetição nem contorno, pelo que BUG-ROC-U0004 a BUG-ROC-U0006 não foram tentados neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, do LearnTube de desenvolvimento de jogos, com as linhas 0 a 383 de 476, do LearnTube de Roblox, com 353 linhas, da Arm, com 12 linhas, e da Class Central, com 65 e 27 linhas, abriram apenas como programas e descrições; a continuação das linhas 383 a 476 do LearnTube de desenvolvimento de jogos foi recusada com erro 429, sem repetição nem contorno; nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Foram recusados 2 pedidos com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Falta exatamente o tópico 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata continua a ser o tópico 4 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 44, e em `[caminho interno removido]`.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 45 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. O tópico 4 do capítulo 2 do CoderUlagam devolveu apenas 4 linhas da casca da aplicação, sem título nem texto da lição, e nem a pesquisa dentro do mesmo curso nem a página do curso, com 111 linhas públicas, expuseram o título nem o texto. O índice do RoCourse abriu nas 91 linhas públicas e confirmou as 6 lições enumeradas BUG-ROC-U0001 a BUG-ROC-U0006; BUG-ROC-U0001 expôs apenas 7 linhas e a abertura seguinte de BUG-ROC-U0002 foi recusada com erro 429, sem repetição nem contorno, pelo que BUG-ROC-U0003 a BUG-ROC-U0006 não foram tentados neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, do LearnTube de Roblox, com 353 linhas, do LearnTube de desenvolvimento de jogos, com as linhas 0 a 383 de 476, da Arm, com 12 linhas, e da Class Central, com 65 e 27 linhas, abriram apenas como programas e descrições; a continuação das linhas 383 a 476 do LearnTube de desenvolvimento de jogos foi recusada com erro 429, sem repetição nem contorno; nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida nas 2 pesquisas de transcrição dentro dos cursos já registados. Foram recusados 2 pedidos com erro 429 no total. Como 0 unidades novas ficaram concluídas em leitura integral, 0 regras novas foram promovidas neste ciclo, e o compêndio partilhado não foi alterado. Falta exatamente o tópico 4 do capítulo 2 do CoderUlagam, as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata continua a ser o tópico 4 do capítulo 2 do CoderUlagam, quando houver via de leitura que exponha o texto ou navegador vivo autorizado sem conta. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 45.

## Verificação do clone de curso de 2026-12-13, ciclo seguinte 46 — Bug — Desempenho, lag e erros

Neste ciclo, 6 frentes da lista congelada foram executadas em paralelo no arranque, com 1 pedido de cada vez por fonte, apenas conteúdo público e gratuito, sem conta, sem pagamento, sem admissão, sem instalação, sem certificado pedido nem fingido, sem publicar e sem enfraquecer as 4 portas de auditoria. O tópico 4 do capítulo 2 do CoderUlagam, «Compressed Formats (ASTC/ETC2)», foi finalmente lido na íntegra nas 79 linhas públicas em https://coderulagam.com/learn/gamedev-mobile/gamedev-mobile-ch02-topic04 , e deixou de faltar. O índice do RoCourse abriu nas linhas 0 a 65 de 91 e a continuação foi recusada com erro 429, sem repetição nem contorno, pelo que nenhuma das 6 lições BUG-ROC-U0001 a BUG-ROC-U0006 foi tentada nem concluída neste ciclo. As páginas públicas dos vídeos registados do Cursa, com 185 linhas, do LearnTube de Luau, com 379 linhas, da Arm, com 12 linhas, e da Class Central, com 65 linhas, abriram apenas como programas e descrições; as aberturas do curso de Roblox do LearnTube, do vídeo de Android na Class Central e da página do curso do CoderUlagam foram recusadas com erro 429, sem repetição nem contorno; nenhum vídeo é declarado visto e nenhuma transcrição pública integral foi obtida. Foram recusados 4 pedidos com erro 429 no total. Só entrou a regra seguinte, porque orçamento de texturas em megabytes por vista e por percurso, mipmaps e cópia legível pelo processador já estavam registados com igual ou maior profundidade. Os formatos ASTC e ETC2, os tamanhos de bloco e os bits por píxel citados pela lição ficam registados como afirmação da fonte para motores e aparelhos onde o criador escolhe o formato, e não como escolha disponível nem como limite deste jogo na Roblox.

1. **O orçamento de texturas declara o tamanho do ficheiro separado da memória em tempo de execução, com formato e bits por píxel assumidos por classe de uso e com intervalo de pior caso quando a plataforma não expõe o formato.** As regras anteriores já obrigavam a declarar megabytes de textura por vista e por percurso, a contar mipmaps e a contar a cópia legível pelo processador que duplica a textura residente, mas não proibiam a conta falsa mais comum, que é tratar os quilobytes do ficheiro carregado como se fossem a memória ocupada a jogar. Na lição concluída neste ciclo, uma imagem guardada em formato de ficheiro comum tem de ser descomprimida para ser amostrada pela placa gráfica, salvo quando o formato em memória é um formato de bloco de hardware que fica comprimido e é descodificado no ato da amostragem, e o custo em memória passa então a ser largura vezes altura vezes bits por píxel a dividir por 8, com a classe de uso a decidir a fidelidade: interface, atlas de texto e mapas de normais pedem bloco fino, porque a sobrecompressão parte arestas e reflexos; albedo de personagens e de adereços em destaque pede bloco médio; terreno distante, céu, máscaras de ambiente e efeitos suaves admitem bloco grosso. Na Roblox, a tradução é declarar, para cada textura ou conjunto de texturas que entra, 5 números separados e nunca confundidos: tamanho do ficheiro carregado, dimensões em píxeis, memória estimada em tempo de execução com o formato e os bits por píxel assumidos escritos ao lado, acréscimo de mipmaps quando existirem e cópia legível pelo processador quando algum código precise mesmo de ler píxeis. Como não está provado que o criador escolha ASTC ou ETC2 na Roblox, nenhum orçamento deste jogo pode afirmar esse formato como facto: ou os documentos oficiais atuais e uma medição própria o confirmam, ou o orçamento declara a hipótese e apresenta o intervalo entre a hipótese comprimida e o pior caso descomprimido de 32 bits por píxel, e é o pior caso que decide se o mapa cabe no escalão de aparelho declarado. No exercício deste ciclo, fora do jogo, 1 textura de 1024 por 1024 píxeis são 1048576 píxeis: a 32 bits por píxel são 4194304 bytes, ou seja, 4 mebibytes, e cerca de 5,33 mebibytes com mipmaps; a 3,56 bits por píxel são cerca de 466616 bytes, ou seja, cerca de 0,44 mebibytes, e cerca de 0,59 mebibytes com mipmaps, uma razão de cerca de 9 para 1; a 8 bits por píxel são 1 mebibyte, e a 2 bits por píxel são 0,25 mebibytes, sem mipmaps. Estes números são aritmética de ordem de grandeza fora do jogo e não são medição do cliente da Roblox nem do telemóvel do o diretor. Isto é matéria da Icon — Imagem e do Jeff — Modelos quanto à escolha e à classe de cada textura; o Bug — Desempenho, lag e erros conta ficheiro, píxeis, formato assumido, mipmaps, cópias e intervalo de pior caso. Nas 4 portas, orçamento de texturas que apresente só o tamanho do ficheiro, ou 1 número único de memória sem formato e bits por píxel assumidos, ou formato de hardware afirmado sem confirmação oficial e sem medição, fica incompleto.

Faltam exatamente as 6 lições interativas do RoCourse, BUG-ROC-U0001 a BUG-ROC-U0006, e os vídeos registados por ver na íntegra. A próxima unidade exata passa a ser BUG-ROC-U0001, «Debugging — reading errors like a pro», do RoCourse, em navegador vivo autorizado sem conta ou quando houver via de leitura que exponha os passos completos. A paragem definitiva não ficou confirmada. O registo completo está em `[caminho interno removido]`, na secção do ciclo seguinte 46, e em `[caminho interno removido]`.

## Símbolo do Robux em todas as compras — invariante de auditoria — 2026-12-13
Mensagem integral do o diretor: «Entretanto, quero que a partir de agora, tudo o que seja comprado a Robux dentro do jogo, tenha o símbolo do Robux. É o nosso símbolo do Robux. Ok?»
1. O Bug — Desempenho, lag e erros trata o símbolo do Robux como invariante nas 4 portas e enumera, na candidata guardada exata, todas as superfícies de compra a Robux com contagens de superfícies com símbolo e sem símbolo.
2. A auditoria confirma o asset exato [identificador removido], confirma 0 ocorrências do asset rejeitado [identificador removido] no código e contém o marcador `SIMBOLO_ROBUX_VERIFICACAO superficies=<número> asset=[identificador removido] rejeitado=0`.
3. Faltar 1 símbolo, faltar o marcador ou existir o asset rejeitado produz veredito BLOQUEADO, com causa, mecanismo e impacto explicados ao agente da área.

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

1. Ao concluir trabalho destinado ao jogo, entrega logo ao Bug — Desempenho, lag e erros a ordem integral, a diferença fechada, a prova local, as invariantes e o conhecimento acumulado com prova aplicada. Não esperes por acumulação, por nova ordem nem por lembrete do o diretor.
2. O Bug — Desempenho, lag e erros audita logo; pacote aprovado passa logo para o Lança — Publicação, que começa logo. Se houver mais do que 1 coisa feita e aprovada, o Lança — Publicação junta tudo numa só atualização consolidada.
3. É proibido guardar, verificar contra a plataforma ou publicar 1 frente em separado quando ela pode entrar na consolidação. A candidata consolidada guardada exata recebe auditoria final nas 4 portas, com 2 corridas, 0 provas falsas e o marcador `FLUXO_BUG_LANCA_VERIFICACAO frentes=<número> candidatas=1 publicacoes=1 falhas=0`.
4. Cada brief de jogo inclui esta cláusula: entrega logo ao Bug — Desempenho, lag e erros para auditoria imediata; aprovado passa logo para o Lança — Publicação; mais do que 1 frente pronta junta-se em 1 só atualização, sem publicações separadas.

## Ciclo 1 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Usar o MicroProfiler com marcadores próprios debug.profilebegin e debug.profileend nos 5 sistemas mais suspeitos, para cada relatório de lag dizer qual o sistema que consome os milissegundos. Prova: relatório de auditoria com milissegundos por sistema medidos, não estimados.
2. Fonte completa, confiança registada e facto, inferência e opinião separados nos relatórios do Ciclo 1 em `[caminho interno removido]`.

## Regra permanente do conhecimento aplicado — 2026-12-14
Antes de entregar, seguir `[caminho interno removido]`: referência boa em critérios verificáveis, comparação lado a lado, autorrejeição e refação de versão fraca, prova observável e validação antes da auditoria do Bug — Desempenho, lag e erros. Conhecimento apenas lido ou guardado não fecha tarefa.

## Ciclo 2 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: A transmissão de conteúdo do mundo por raios, com raio mínimo de 64 e raio alvo de 1024, faixa de reserva e modo de integridade, afina-se por medição contra o tamanho real de cada mapa e nunca por cópia de valores de outro jogo. Prova: tempo de entrada, memória e engasgos antes e depois no mesmo percurso e aparelho, com vídeo completo e veredicto ao vivo do o diretor em servidor novo.
2. Fonte completa, confiança registada e facto, inferência e opinião separados nos relatórios do Ciclo 2 em `[caminho interno removido]`.

## Ciclo 3 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Luau paralelo com Actors só rende com dessincronização explícita e escrita de volta em fase serial. Regra aplicável: 1. Só trabalho de cálculo pesado, independente e maioritariamente de leitura pode entrar em fase paralela. 2. Cada Actor deve ter trabalho suficiente para justificar a passagem, medido em milissegundos antes e depois. 3. Nenhuma escrita proibida pode acontecer em fase paralela e nenhum require pode correr dessincronizado. 4. O ganho mínimo para aceitar a complexidade é 20 por cento de redução do tempo do troço medido, sem aumento de erros. Diferença observável esperada: O tempo de cálculo do troço escolhido desce de forma medida e o tempo de imagem principal ganha margem, sem mudar o comportamento visível do jogo. Prova exigida: Prova exigida: medição antes e depois do mesmo troço, com número de Actors, milissegundos por imagem em telemóvel, lista de escritas feitas só em fase serial e teste de erros durante 10 minutos de ronda. Relatório completo em [caminho interno removido]

## Ciclo 4 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: UnreliableRemoteEvent apenas para dados efémeros substituíveis, com teto de 1000 bytes e número de sequência. Regra aplicável: 1. Só dados substituíveis em menos de 0,5 segundos usam UnreliableRemoteEvent. 2. Cada mensagem fica abaixo de 900 bytes por margem de segurança face ao teto de 1000 bytes. 3. Cada fluxo leva número de sequência crescente e descarta amostras antigas. 4. Compras, dano, captura e estado da ronda usam sempre RemoteEvent fiável. 5. A frequência por cliente fica abaixo de 60 mensagens por segundo neste canal, longe do limite aproximado de 500 por segundo. Diferença observável: Menos tráfego fiável congestionado e efeitos que recuperam na amostra seguinte quando 1 pacote se perde, sem estados errados persistentes. Prova exigida: Inventário de todos os remotos classificados como fiáveis ou efémeros, medição de bytes e de mensagens por segundo por cliente e teste com perda simulada sem captura nem recompensa duplicada. Relatório completo: ciclo-004-clone1-tecnico.md.

## Ciclo 5 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Cada trabalho por quadro pertence a uma fase nomeada do quadro, com deltaTime sempre usado. Regra aplicável: 1. Câmara e visual do próprio quadro ficam em PreRender ou RenderStepped, só no cliente. 2. Forças e velocidades para a física deste quadro ficam em PreSimulation. 3. Lógica geral depois da física fica em Heartbeat. 4. Todo o movimento por quadro multiplica a velocidade por segundo pelo deltaTime, para 30 e 240 quadros por segundo darem o mesmo resultado. Diferença observável: A câmara deixa de ir 1 quadro atrás e a mesma velocidade por segundo mantém-se em telemóvel fraco e forte. Prova exigida: Inventário de ligações por quadro com fase, deltaTime usado ou não e medição antes e depois em 2 taxas de quadros. Fonte e detalhe completo no relatório ciclo-005-clone1-tecnico.md.

## Ciclo 6 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: PreloadAsync só para recursos essenciais, com estado de cada recurso lido na função de retorno, porque a falha não gera erro. Regra aplicável: 1. A lista de pré-carregamento contém apenas recursos dos primeiros segundos de jogo e nunca o Workspace inteiro. 2. Cada recurso tem o estado final lido na função de retorno e os falhados são contados e registados. 3. O ecrã de carregamento espera no máximo o tempo declarado e abre mesmo com falhas registadas. 4. SurfaceAppearance e MaterialVariant ficam fora da lista, porque não são suportados por este método. A diferença observável esperada é que o menu abre com ícones e sons já prontos, sem imagens a aparecerem atrasadas, e com uma contagem honesta de recursos falhados quando existirem. Prova exigida: registo com o número de recursos da lista, o tempo total de pré-carregamento em telemóvel, a contagem de sucessos e de falhas por estado e 0 recursos do Workspace inteiro na lista. Fonte e detalhe completo no relatório ciclo-006-clone1-tecnico.md.

## Ciclo 7 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Eventos diferidos mudam a ordem de execução e o código não pode depender de efeito imediato. Regra aplicável: 1. Nenhum código lê, logo depois de disparar um evento ou de mudar uma propriedade, um valor que só o tratador desse evento atualiza. 2. Cada sistema declara se o lugar usa comportamento imediato ou diferido, porque os 2 modos executam os tratadores em momentos diferentes. 3. Tratadores que precisam de ordem garantida usam uma fila própria numerada e não a ordem de ligação. 4. A auditoria procura o padrão disparar e ler a seguir em 100% dos ficheiros novos. A diferença observável esperada é que mudar o modo de sinais do lugar deixa de alterar o resultado de apanhar, de usar habilidades e de terminar rondas. Prova exigida: lista dos sítios onde se dispara um evento e se lê a seguir um valor atualizado pelo tratador, com 0 sítios restantes depois da correção e com o mesmo teste de ronda a passar nos 2 modos. Fonte e detalhe completo no relatório ciclo-007-clone1-tecnico.md.

## Ciclo 8 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Tabelas fracas com __mode não seguram objetos, mas também não provam que uma instância ainda existe. Regra aplicável: __mode declarado com k, v ou kv conforme o lado que deve ser fraco, sabendo que o lado omitido fica forte. Nenhuma tabela fraca usada para decidir se uma instância ainda existe no modelo de dados. Diferença observável: A memória de caches descartáveis passa a libertar-se sozinha, e desaparecem falsos vivos de instâncias já destruídas. Prova exigida: lista dos caches convertidos com o __mode de cada 1, medição de memória antes e depois numa sessão longa de teste e confirmação de que nenhuma decisão de existência de instância depende de tabela fraca. Fonte e detalhe completo no relatório ciclo-008-clone1-tecnico.md.

## Ciclo 9 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Debris:AddItem agenda a destruição com vida por omissão de 10 segundos e Destroy desliga ligações que Parent igual a nil mantém. Regra aplicável: todo o objeto temporário nasce com vida declarada em segundos, nenhum AddItem depende dos 10 segundos por omissão sem declaração, objeto acabado para sempre usa Destroy e Parent igual a nil só serve reutilização escrita no código. Diferença observável: contagem de objetos temporários estável entre rondas seguidas, sem crescimento acumulado. Prova exigida: contagem antes, durante e 15 segundos depois do fim em 3 rondas seguidas, com lista dos sobreviventes e razão de cada um, conforme o relatório ciclo-009-clone1-tecnico.md.

## Ciclo 10 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: declarar FallenPartsDestroyHeight por mapa, pelo menos 50 studs abaixo do ponto jogável mais baixo, e confirmar FallHeightEnabled verdadeiro. Diferença observável: partes caídas desaparecem num ponto previsível e deixam de simular em queda invisível durante tempo desnecessário. Prova exigida: registo da altura declarada, do ponto jogável mais baixo e de 1 objeto de teste removido ao cruzar a altura, com contagem de objetos vivos antes e depois. Referência: relatório ciclo-010-clone1-tecnico.md em `[caminho interno removido]`.

## Ciclo 11 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: EvaluationThrottled diz quando a pose foi reutilizada e os desvios procedurais devem saltar esse quadro. Regra aplicável: 1. EvaluationThrottled é só de leitura e indica se a avaliação da animação foi saltada neste quadro. 2. Quando é verdadeiro, a pose do quadro anterior foi reutilizada. 3. Desvios procedurais sobre Transform são aplicados apenas quando EvaluationThrottled é falso. 4. PreferLodEnabled falso força fidelidade total e só se usa em personagens-chave, com custo registado. Diferença observável: menos tremor em personagens distantes e menos trabalho procedural em quadros com pose reutilizada. Prova exigida: contagem de quadros com EvaluationThrottled verdadeiro e falso numa ronda, com comparação de vídeo antes e depois em personagens distantes. Fonte e detalhe completo no relatório ciclo-011-clone1-tecnico.md.

## Ciclo 12 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: task.spawn corre já, task.defer corre no fim do ciclo atual e task.delay corre no Heartbeat seguinte ao prazo. Regra aplicável: 1. task.spawn apenas quando o trabalho tem de começar já, no mesmo ciclo. 2. task.defer quando o trabalho deve esperar pelo fim do ciclo de retoma atual, dentro do mesmo quadro. 3. task.delay com prazo em segundos declarado, sabendo que corre no Heartbeat seguinte ao prazo. 4. Nenhuma função antiga de espera ou arranque sem a biblioteca task em código novo. Diferença observável: os trabalhos passam a correr no momento declarado e os erros de ordem deixam de ser confundidos com lag. Prova exigida: lista auditada dos usos novos com a escolha justificada e 1 teste de ordem com 3 registos numerados que provam spawn antes de defer e delay depois do prazo. Fonte e detalhe completo no relatório ciclo-012-clone1-tecnico.md.

## Ciclo 13 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: BulkMoveTo move muitas partes numa só chamada, mas só deve entrar quando o movimento de partes for o gargalo provado. Regra aplicável: 1. Listas de partes e de posições com o mesmo número de entradas, ligadas pelo mesmo índice, começando no índice 1. 2. Modo de evento declarado, sabendo que o valor por omissão dispara todos os eventos e que FireCFrameChanged dispara apenas o evento de mudança de CFrame. 3. Uso apenas com gargalo de movimento de partes provado por medição, nunca como otimização preventiva sem números. 4. Contagem de partes movidas por chamada registada, para comparar custo antes e depois com o mesmo número de partes. Diferença observável: o custo de mover muitas partes passa a ser medido e reduzido apenas onde era realmente o gargalo, sem quebrar sistemas que dependem de eventos. Prova exigida: medição antes e depois com o mesmo número de partes, modo de evento declarado e registo de 0 sistemas dependentes de eventos quebrados. Fonte e detalhe completo no relatório ciclo-013-clone1-tecnico.md.

## Ciclo 14 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: ModelStreamingMode decide se o modelo chega inteiro, nunca sai ou chega aos pedaços. Regra aplicável: modelo lido por dentro pelo cliente é Atomic, Persistent fica reservado a modelos pequenos indispensáveis com contagem declarada e meta de 0 sem justificação, e decoração dispersa fica Nonatomic. Diferença observável: modelos interativos aparecem inteiros ou não aparecem e a memória do telemóvel não paga modelos distantes para sempre. Prova exigida: inventário de modelos por modo, contagem de Persistent justificada e 1 teste de entrada e afastamento no telemóvel sem objeto em falta. Fonte e detalhe completo no relatório ciclo-014-clone1-tecnico.md.

## Ciclo 15 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: PhysicsSteppingMethod decide entre 240 Hz fixos e taxas adaptativas de 60, 120 e 240 Hz, e não se muda por código. Regra aplicável: registar PhysicsSteppingMethod por lugar, nunca o tentar mudar por código e medir 60, 120 e 240 Hz no mapa mais pesado antes de decidir. Diferença observável: o custo de física passa a ser comparado com o método declarado, e nenhum diagnóstico promete ganho adaptativo sem contar os conjuntos ligados. Prova exigida: registo do método por lugar e medição antes e depois no mesmo mapa, com tempo de quadro e número de conjuntos móveis declarados, em servidor novo. Fonte e detalhe completo no relatório ciclo-015-clone1-tecnico.md.

## Ciclo 16 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável: ReplicationFocus só muda no servidor, volta a nil no fim da vista especial e cada foco adicional conta como 1 jogador extra no orçamento de desempenho. Diferença observável esperada: A zona vista à distância carrega sem buracos e nenhum foco esquecido continua a custar rede depois de a vista terminar. Prova exigida: Registo com a contagem de focos ativos por jogador e por servidor, os tempos de ativação e de remoção e a comparação de tráfego antes e depois de cada foco adicional. Relatório completo em `[caminho interno removido]`.

## Ciclo 17 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: GetTotalMemoryUsageMb mede a memória total da sessão pelo sistema operativo e não bate certo com a soma das categorias. Regra aplicável: Cada auditoria regista GetTotalMemoryUsageMb em megabytes no início, no meio e no fim da sessão de teste. Diferença observável: Versões que fazem a memória crescer sem parar são bloqueadas com números, antes de o telemóvel do o diretor ficar lento. Prova exigida: Prova exigida: tabela com 3 amostras do total em megabytes, espaçadas de 60 segundos, na mesma cena e no mesmo aparelho, com a variação calculada. Fonte e detalhe completo no relatório ciclo-017-clone1-tecnico.md.

## Ciclo 18 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: GetPhysicsThrottling mede entre 0 e 100 a percentagem do tempo real a que a física está estrangulada, e objetos de Humanoid estão isentos. Regra aplicável: 1) cada auditoria de física regista GetPhysicsThrottling como inteiro entre 0 e 100, com mapa, jogadores, bots e fase da ronda; 2) 100 é o valor esperado em ronda saudável e descida repetida em 3 amostras seguidas, espaçadas de 1 segundo, abre investigação das peças acordadas e dos contactos; 3) o movimento das personagens nunca prova ausência de estrangulamento, porque objetos de Humanoid estão isentos; 4) servidor e cliente lêem-se separados, sem média entre os 2. Diferença observável: o estrangulamento de física é detetado por número e deixa de ser confundido com lag de rede, e objetos físicos do mapa deixam de abrandar sem explicação registada. Prova exigida: 3 amostras seguidas, espaçadas de 1 segundo, no servidor e no cliente durante 1 ronda em cada mapa com peças móveis, mostrando 100 nas 3 amostras ou a causa identificada e a nova medição depois da correção. Fonte e detalhe completo no relatório ciclo-018-clone1-tecnico.md.

## Novo não interfere com o antigo — 2026-12-14

1. Antes de construir, registar base publicada exata, âmbito fechado, comportamento antigo que fica igual e invariantes antigas acopladas.
2. Entrar em script, módulo ou camada separada e apagável sempre que possível; não roubar foco, cursor, câmara, estado, dados, valores aprovados nem desempenho do antigo.
3. Entregar relatório de não interferência validado, comparação antes depois, regressões procuradas e 2 corridas contra a guardada exata com 0 falhas e 0 interferências.
4. Bug — Desempenho, lag e erros bloqueia qualquer regressão antes de publicar; correção exige candidata nova e 4 portas completas. Protocolo: `[caminho interno removido]`.

## Ciclo 19 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: declarar StreamingIntegrityMode e os 2 raios em conjunto e provar dash e teleporte sem queda em mapa não carregado. Diferença observável esperada: jogador rápido pausa de forma declarada em vez de cair em mapa vazio, e a pausa termina quando a área chega. Prova exigida: registo do modo declarado e dos 2 raios, mais 2 corridas de dash ou teleporte para zona distante com GameplayPaused observado e sem queda através do mapa. Referência: relatório ciclo-019-clone1-tecnico.md.

## Ciclo 20 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: registar GetRealPhysicsFPS do servidor e do cliente em separado em cada auditoria de lag, marcando cliente acima de 70 como anormal e nunca expulsando por 1 leitura isolada. Diferença observável esperada: Cada relatório de lag passa a dizer se a física estava a simular ao ritmo esperado ou estrangulada, em vez de dizer apenas que o jogo estava lento. Prova exigida: Registo por auditoria com GetRealPhysicsFPS do servidor e do cliente, mapa, número de jogadores e duração da medição, mais a decisão tomada quando o valor sai do intervalo normal de 65 a 70 no cliente ou cai de forma sustentada no servidor. Referência: relatório ciclo-020-clone1-tecnico.md.

## Ciclo 21 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: usar LogService só para diagnóstico contado por tipo de mensagem, com recolha limitada, e nunca para lógica importante do jogo, conforme o aviso expresso da documentação. Diferença observável: Erros passam a ser contados e mostrados sem o jogo depender do texto dos registos, e o diagnóstico deixa de poder criar o lag que devia medir. Prova exigida: Relatório de auditoria com contagem de MessageError, MessageWarning e MessageOutput numa sessão de teste, limite de recolha declarado e confirmação de 0 decisões de lógica baseadas em texto de registo. Referência: relatório ciclo-021-clone1-tecnico.md.

## Ciclo 22 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — Nunca usar RequestQueueSize como barra de progresso; medir resolvidos sobre pedidos contados antes do pré-carregamento. Diferença observável esperada: A percentagem mostrada passa a subir sempre até 100 e nunca recua quando recursos novos entram na fila. Prova exigida: Prova exigida: registo de 1 carregamento com a percentagem a subir sem recuos e a contagem de resolvidos sobre pedidos a fechar em igualdade. Referência: relatório ciclo-022-clone1-tecnico.md do Indiana Jones — Pesquisa e investigação de todas as áreas.

## Ciclo 23 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: HeartbeatTimeMs está descontinuado a favor de HeartbeatTime, e valor alto significa tarefas do escalonador a consumir recursos. Regra aplicável: Usar HeartbeatTime e nunca HeartbeatTimeMs em código novo, registar a medida em milissegundos com o contexto de jogadores e de mapa, e declarar um limiar de alerta antes da medição, por exemplo acima de 16,7 milissegundos sustentado. Diferença observável: Os registos de desempenho passam a usar a propriedade atual e mostram se o escalonador está a atrasar o quadro. Prova exigida: Amostra registada em 2 corridas com HeartbeatTime, número de jogadores, mapa e limiar declarado, comparada antes e depois da mudança auditada. Referência: ciclo-023-clone1-tecnico.md.

## Ciclo 24 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: GetNumAwakeParts conta as partes fisicamente ativas e separa custo de física viva de custo de mapa parado. Regra aplicável: 1. Cada auditoria de desempenho regista GetNumAwakeParts no lobby e em cada mapa, em 3 momentos por mapa. 2. Parte ancorada conta como adormecida e não entra na conta de física viva. 3. Subida de partes acordadas sem subida de jogadores é regressão a investigar antes de publicar. 4. O número entra ao lado de tempo de quadro e de ping, nunca sozinho como veredito. Diferença observável: Auditoria passa a dizer quantas partes estão acordadas em cada mapa, e regressão de física aparece como número. Prova exigida: Tabela por mapa com 3 leituras de GetNumAwakeParts, tempo de quadro e ping no mesmo ensaio, antes e depois da mudança auditada. Referência: relatório ciclo-024-clone1-tecnico.md.

## Ciclo 25 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: GetMemoryUsageMbForTag devolve 0 com aviso quando MemoryTrackingEnabled é falso, e 0 não significa memória livre. Regra aplicável: 1. MemoryTrackingEnabled lido e registado antes de qualquer leitura por categoria. 2. Leitura igual a 0 com rastreio desligado marcada como sem dados e nunca como consumo nulo. 3. Categorias comparadas sempre as mesmas entre medições, em megabytes, com o mesmo intervalo de tempo declarado. A diferença observável esperada é nenhuma auditoria declarar memória saudável com base em zeros sem rastreio, e fugas por categoria passarem a ser comparáveis entre versões. A prova de aplicação exigida é um registo com MemoryTrackingEnabled, pelo menos 3 categorias em megabytes e 2 medições separadas no tempo, com a variação calculada e o veredito ligado a essa variação. Referência: relatório ciclo-025-clone1-tecnico.md.

## Ciclo 26 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: DataReceiveKbps, DataSendKbps e PhysicsReceiveKbps medem kilobytes por segundo e separam rede total de rede de física. Regra aplicável: medir DataReceiveKbps, DataSendKbps e PhysicsReceiveKbps em kilobytes por segundo, com perspetiva declarada, pelo menos 60 segundos por cenário e divisão entre física e resto da rede. A diferença observável esperada é cada relatório de lag passar a declarar quanto da rede é física e quanto é o resto, em kilobytes por segundo. A prova de aplicação exigida é tabela por cenário com os 3 valores, perspetiva declarada de servidor ou de cliente, duração de pelo menos 60 segundos e comparação antes e depois de cada correção de rede. Fonte e detalhe completo no relatório ciclo-026-clone1-tecnico.md.

## Ciclo 27 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: InstanceCount conta as instâncias em memória e crescimento consistente denuncia referências não libertadas. Regra aplicável: aplicar os critérios verificáveis numerados do relatório deste ciclo antes de entregar trabalho desta área. Diferença observável: fugas de instâncias aparecem como crescimento medido antes de o o diretor sentir o servidor a degradar. Prova exigida: 3 leituras datadas de InstanceCount por corrida, com condições declaradas e explicação de qualquer crescimento. Referência: relatório ciclo-027-clone1-tecnico.md.

## Ciclo 28 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: MovingPrimitivesCount, PrimitivesCount e ContactsCount separam componentes em movimento, componentes físicos existentes e contactos entre partes. Regra aplicável: 1. Cada medição regista os 3 números juntos, nunca 1 isolado. 2. A comparação antes e depois usa a mesma cena, o mesmo número de bots e a mesma duração, por exemplo 60 segundos. 3. Subida de ContactsCount sem subida de jogadores nem de bots é sinal de investigação, porque indica mais contactos físicos a simular. Diferença observável esperada: A auditoria passa a distinguir custo de existência, custo de movimento e custo de contacto, em vez de atribuir todo o lag à física em geral. Prova exigida: Tabela antes e depois com os 3 números, número de bots, mapa e duração iguais nas 2 corridas, com 0 diferenças de cenário não declaradas. Referência: relatório ciclo-028-clone1-tecnico.md.

## Ciclo 29 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: PhysicsStepTime mede o passo de física em segundos e PhysicsStepTimeMs está descontinuado. Regra aplicável: Toda a leitura nova usa PhysicsStepTime e converte para milissegundos multiplicando por 1000, com a unidade escrita no registo. Diferença observável esperada: Relatórios de lag passam a dizer quanto do tempo vai para a física, com unidade certa, em vez de atribuírem tudo a ping ou a scripts. Prova exigida: registo de 60 segundos com PhysicsStepTime convertido, contactos e partes ativas, antes e depois de 1 mudança de física. Referência: relatório ciclo-029-clone1-tecnico.md.

## Ciclo 30 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: PhysicsSendKbps mede os quilobytes de física enviados por segundo e um valor 0 não prova que a replicação parou. Regra aplicável: Stats é um serviço que fornece informação de desempenho em tempo real da instância em execução; PhysicsReceiveKbps é descrito como uma medida aproximada dos quilobytes de dados de física recebidos por segundo, e PhysicsSendKbps é a medida gémea do lado do envio. Diferença observável esperada: A diferença observável esperada é cada relatório de lag dizer se o gargalo está no envio do servidor, na receção do cliente ou em nenhum dos 2, com números por segundo. Prova exigida: série de pelo menos 60 leituras de 1 em 1 segundo com envio, receção, jogadores, bots, tempo de quadro e ping, antes e depois de qualquer otimização de física. Fonte e detalhe completo no relatório ciclo-030-clone1-tecnico.md.

## Ciclo 31 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: StreamOutBehavior tem 3 modos: Default, LowMemory só liberta com memória baixa e Opportunistic liberta o que está bem fora do StreamingTargetRadius. Diferença observável: Falhas por conteúdo libertado aparecem em teste controlado e não apenas no telemóvel do o diretor. Prova exigida: 2 corridas comparáveis por modo, com memória, contagem de instâncias, erros e vídeo ou registo do percurso. Relatório: ciclo-031-clone1-tecnico.md.


## Ciclo 32 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Workspace.InterpolationThrottling está descontinuado, por isso bloquear qualquer correção de lag apoiada nele e registar ocorrências antigas com ficheiro e linha. Diferença observável: deixam de entrar correções sem efeito provado e cada diagnóstico cita apenas alavancas atuais e medidas. Prova exigida: pesquisa textual nos 3 jogos com contagem de ocorrências e remoção ou justificação de cada 1. Relatório: ciclo-032-clone1-tecnico.md.

## Ciclo 33 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: RenderCPUFrameTime e RenderGPUFrameTime separam o custo de desenho do processador e da placa gráfica. Regra aplicável: Cada diagnóstico de lag visual regista RenderCPUFrameTime e RenderGPUFrameTime em segundos e convertidos para milissegundos, com 0,0085 segundos a valer 8,5 milissegundos. Valor perto de 0 na placa gráfica dentro do Studio não é tratado como prova de desenho barato no telemóvel. Diferença observável: Auditorias de desempenho do lobby, dos mapas e dos efeitos do Foge Se Conseguires, do jogo da folha e do Alvo Noturno. Prova exigida: Correções passam a atacar a parte certa do quadro e deixam de retirar efeitos quando o problema era objetos a mais, ou o contrário. Fonte e detalhe completo no relatório ciclo-033-clone1-tecnico.md em [caminho interno removido]

## Ciclo 34 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Regra aplicável: em cada diagnóstico de lag, amostrar Player:GetNetworkPing pelo menos 5 vezes, converter segundos para milissegundos multiplicando por 1000, tratar 0 como ping desconhecido e registar valor mínimo, médio e máximo junto do tempo de quadro e da taxa de fotogramas do mesmo período. Diferença observável esperada: Episódios de lag passam a ser classificados como rede, quadro ou ambos, com números, e deixam de gerar correções no sítio errado. Prova exigida: Registo de 1 episódio com pelo menos 5 amostras de ping em milissegundos, valor mínimo, médio e máximo, tempo de quadro, taxa de fotogramas e classificação escrita da causa dominante. Referência: relatório ciclo-034-clone1-tecnico.md.

## Ciclo 35 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — collectgarbage nos scripts da Roblox só aceita a opção count e devolve kilobytes em uso pelo Luau, não a memória total, por isso a conclusão usa tendência de pelo menos 5 leituras com instante e separa memória do Luau de memória total. Diferença observável esperada: relatórios dizem qual das 2 memórias subiu e com que tendência. Prova exigida: série de 5 leituras em kilobytes, memória total no mesmo período e conclusão separada. Referência: relatório ciclo-035-clone1-tecnico.md.

## Ciclo 36 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: ScriptContext.Error entrega mensagem, rasto e script de cada erro não tratado, mas não apanha erros do limite de tempo de execução. Regra aplicável: ligar 1 ouvinte a ScriptContext.Error em servidor e cliente de teste, registar mensagem, rasto e script agrupados com contagem por minuto e declarar que erros de limite de tempo de execução ficam fora deste evento. Diferença observável esperada: erros não tratados passam a deixar registo com mensagem, rasto, script e contagem, em vez de dependerem de memória ou de capturas de ecrã. Prova exigida: registo do erro controlado de teste com os 3 parâmetros, agrupamento por script e mensagem com contagem por minuto e declaração escrita de que erros de limite de tempo ficam fora deste evento. Referência: relatório ciclo-036-clone1-tecnico.md.

## Ciclo 37 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — declarar CollisionFidelity em cada MeshPart, usar Box em objeto pequeno ou não interativo e exigir justificação escrita para PreciseConvexDecomposition. Diferença observável esperada: colisão precisa fica reservada a formas que o jogador usa e o resto passa a Box ou Hull, com contagem comparável por mapa. Prova exigida: contagem de MeshPart por modo de CollisionFidelity em cada mapa, lista dos modos precisos com justificação e medição de física antes e depois. Referência: relatório ciclo-037-clone1-tecnico.md.

## Ciclo 38 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Uma ligação a objeto longevo mantém a função e tudo o que ela referencia vivos até Disconnect, por isso cada Connect por ronda exige dono e fim declarados. Regra aplicável: 1. Cada Connect criado por ronda, por jogador ou por personagem tem dono nomeado e 1 ponto de Disconnect ou de destruição do objeto dono. 2. Após 5 rondas seguidas, o número de ouvintes ativos de cada sistema volta ao valor da ronda 1, com tolerância de 0. 3. Ligações a serviços, ao Workspace e ao Player nunca dependem da destruição da personagem para desaparecer. A diferença observável esperada é o desempenho deixar de degradar com o número de rondas jogadas na mesma sessão. Prova exigida: contagem de ligações ativas por sistema na ronda 1 e na ronda 5, com a lista dos Disconnect executados entre rondas e 0 crescimento inexplicado. Relatório completo: ciclo-038-clone1-tecnico.md.

## Ciclo 39 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: BindToRenderStep só existe no cliente, corre por prioridade numérica antes da imagem e prioridades iguais executam por ordem aleatória. Regra aplicável: Manter 1 tabela única de prioridades de imagem sem empates, com nome e remoção declarados para cada ligação. A diferença observável esperada é a ordem de desenho ficar determinística e auditável, sem tremores que aparecem só em algumas sessões. Prova exigida: tabela de todas as ligações de imagem com nome e prioridade, 0 empates e registo de arranque e de paragem de 1 sistema com a sua ligação removida. Referência: relatório ciclo-039-clone1-tecnico.md.

## Ciclo 40 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — declarar o modo de streaming de cada modelo lido por inteiro, contar os sempre carregados e tratar a ausência parcial sem erro no cliente. Diferença observável esperada: A diferença observável esperada é menos erros de objetos em falta no cliente e uma contagem conhecida de modelos sempre carregados. Prova exigida: A prova exigida é a lista de modelos por modo de streaming, a contagem de modelos sempre carregados e 2 corridas sem erros de modelo parcial. Referência: relatório ciclo-040-clone1-tecnico.md.

## Ciclo 41 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — definir a categoria de memória de cada sistema principal no arranque, repô-la depois da inicialização e auditar o crescimento por categoria; diferença observável — a vista de memória passa a mostrar quanto cada sistema consome e qual deles cresce, em vez de 1 só total sem dono; prova exigida — captura ou registo da vista de memória com as categorias dos sistemas principais e comparação de 2 momentos separados por 10 minutos. Referência: ciclo-041-clone1-tecnico.md.

## Ciclo 42 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: CanSetNetworkOwnership diz se a posse de rede de uma parte pode ser mudada e devolve a razão quando não pode, e parte ancorada é sempre do servidor. Regra aplicável: 1. Antes de qualquer SetNetworkOwner, o código chama CanSetNetworkOwnership e regista o resultado e a razão. 2. Partes ancoradas têm 0 tentativas de mudança de posse. 3. A posse de objetos de jogo críticos fica no servidor, com dono igual a nenhum jogador. 4. A auditoria lista quantas partes não ancoradas estão na posse de clientes em cada mapa. Diferença observável esperada: Erros de posse desaparecem do registo e objetos críticos passam a comportar-se igual para todos os jogadores. Prova exigida: Lista de partes auditadas com resultado de CanSetNetworkOwnership, razão quando falso e dono final de cada parte crítica. Referência: relatório ciclo-042-clone1-tecnico.md do Ciclo 42 do Indiana Jones — Pesquisa e investigação de todas as áreas.

## Ciclo 43 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Archivable falso faz Clone devolver nulo na raiz e ignorar descendentes não arquiváveis na cópia. Regra aplicável: Cópia com contagem de descendentes igual à do original, ou diferença declarada e justificada; resultado nulo tratado em 100% dos pontos de clonagem. Diferença observável: Cópia com contagem de descendentes igual à do original, ou diferença declarada e justificada; resultado nulo tratado em 100% dos pontos de clonagem. Prova exigida: Registo por modelo clonado com contagem antes e depois, mais 1 teste com raiz não arquivável a provar que o nulo é tratado sem erro. Referência: relatório ciclo-043-clone1-tecnico.md.

## Ciclo 44 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: RenderingCacheOptimizations do Workspace é modo de enumeração não programável por script e tem de ser auditado como definição do lugar. Regra aplicável: 1. O valor é registado 1 vez por candidata antes de publicar. 2. Scripts que tentam escrever a propriedade contam 0. 3. Mudança do valor exige comparação da mesma cena em pelo menos 2 corridas antes e depois. 4. Diferença de desempenho sem registo do valor reprova a auditoria. Diferença observável esperada: Cada candidata declara esta definição e mudanças de desenho deixam de ser atribuídas a scripts sem prova. Prova exigida: Valor registado por candidata, contagem de escritas por script igual a 0 e comparação em 2 corridas quando o valor mudar. Referência: relatório ciclo-044-clone1-tecnico.md em [caminho interno removido]

## Ciclo 45 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: NameDisplayDistance e HealthDisplayDistance nascem a 100 studs e valor 0 esconde nome e barra de vida. Regra aplicável: 1. Cada candidata regista NameDisplayDistance e HealthDisplayDistance com números em studs. 2. Valor 0 só aparece com decisão declarada de esconder nome ou barra. 3. Teste visual a 50, a 100 e a 150 studs confirma onde nome e barra aparecem e desaparecem. 4. Diferença entre valor registado e comportamento a 100 studs reprova a auditoria. Diferença observável esperada: Nome e barra passam a aparecer e a desaparecer a distâncias declaradas e testadas, em vez de herdarem 100 studs sem decisão. Prova exigida: Registo dos 2 valores por candidata e capturas ou registo do teste a 50, a 100 e a 150 studs. Referência: relatório ciclo-045-clone1-tecnico.md.

## Ciclo 46 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: RenderPriority põe a entrada do jogador a 100 e a câmara a 200, prioridades iguais correm por ordem aleatória e o valor exige .Value. Regra aplicável: 1. Declarar prioridade inteira de cada BindToRenderStep em relação a 100 da entrada e a 200 da câmara. 2. Nunca empatar prioridades entre ligações dependentes, porque o empate corre por ordem aleatória. 3. Usar sempre o campo Value do enumerado RenderPriority e nome único removível. Diferença observável: A diferença observável esperada é ordem de execução determinística entre entrada, câmara e efeitos, sem tremores intermitentes causados por empate de prioridade. Prova exigida: Prova exigida: tabela de todas as ligações BindToRenderStep com nome, prioridade e motivo, contagem de empates entre ligações dependentes igual a 0 e registo de ordem em 60 fotogramas seguidos sem troca. Fonte e detalhe completo no relatório ciclo-046-clone1-tecnico.md.

## Ciclo 47 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: NetworkSettings simula latência, variação e perda de pacotes nos 2 sentidos das ligações de teste, em vez de se testar só com ligação perfeita. Regra aplicável: Cada auditoria de lag declara 3 cenários de rede: sem atraso acrescentado, com latência acrescentada declarada em milissegundos e com perda de pacotes declarada em percentagem. Diferença observável esperada: Versões que só funcionam com ligação perfeita passam a falhar na auditoria, e o sintoma relatado ao vivo passa a ter cenário de teste correspondente. Prova exigida: Registo dos 3 cenários com latência, variação e perda declaradas nos 2 sentidos, o mesmo percurso repetido e a contagem de apanhões e de correções visíveis por cenário. Referência: relatório ciclo-047-clone1-tecnico.md.

## Ciclo 48 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: PhysicsSettings.AllowSleep tem segurança de plugin e não é interruptor dos scripts do jogo, por isso nenhum plano de correção de lag pode depender de o ligar ou desligar em produção, e objetos decorativos imóveis são ancorados. Diferença observável esperada: auditorias passam a contar objetos dinâmicos, ancorados e decorativos ainda dinâmicos. Prova exigida: contagens por mapa e 0 tentativas de escrita de AllowSleep nos scripts. Referência: relatório ciclo-048-clone1-tecnico.md.

## Ciclo 49 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — transformar esperas infinitas em falhas visíveis e tratadas, em vez de scripts parados sem erro. Diferença observável esperada: falhas de objeto em falta passam a aparecer em segundos com nome e pai registados, em vez de ecrãs parados sem explicação. Prova exigida: pesquisa no código com contagem de WaitForChild sem prazo igual a 0 e registo de 1 teste com filho removido a devolver nil dentro do prazo declarado. Referência: relatório ciclo-049-clone1-tecnico.md.

## Ciclo 50 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: GetDescendants devolve todos os descendentes numa tabela nova a cada chamada, por isso varrer a árvore inteira por quadro é custo repetido sem necessidade. Regra aplicável: Nenhum código de quadro chama GetDescendants sobre Workspace, mapa ou personagem sem declarar o número de descendentes varridos por chamada, e lista que muda pouco é construída 1 vez e atualizada por entrada e saída. Diferença observável: O custo por quadro de sistemas que só precisavam da lista 1 vez cai para perto de 0 entre mudanças da árvore, e o tempo de quadro fica mais estável. Prova exigida: registo das chamadas com árvore, descendentes por chamada e chamadas por segundo antes e depois, com 0 varrimentos de árvore inteira por quadro sem justificação e medição de tempo de quadro em 3 corridas. Fonte e detalhe completo no relatório ciclo-050-clone1-tecnico.md.

## Ciclo 51 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: RootPriority muda a parte raiz do conjunto físico, e AssemblyRootPart é nil fora do Workspace. Regra aplicável: AssemblyRootPart é a parte escolhida automaticamente como raiz, a raiz muda ao alterar RootPriority, fora do Workspace esse valor é nil e partes com o mesmo AssemblyRootPart estão no mesmo conjunto, por isso a raiz pretendida declara RootPriority estritamente maior do que as restantes partes. Diferença observável: A raiz de cada conjunto móvel passa a ser a peça declarada, com AssemblyRootPart igual ao esperado em 100% das leituras feitas já dentro do Workspace. Prova exigida: Lista numerada por modelo móvel com raiz pretendida, RootPriority da raiz, maior RootPriority das restantes partes e AssemblyRootPart lido dentro do Workspace, em 2 corridas com 0 divergências. Referência: relatório ciclo-051-clone1-tecnico.md.

## Ciclo 52 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: WorldRoot:GetPartsInPart faz verificação geométrica exata do volume partilhado e MaxParts nasce a 0, ou seja, sem teto declarado. Regra aplicável: GetPartsInPart é reservado para quando a exatidão geométrica importa, porque faz verificação completa de colisão. Toda a consulta repetida declara MaxParts com número fechado maior do que 0, em vez de aceitar o valor por omissão igual a 0. A parte consultada existe no mesmo WorldRoot das partes procuradas, condição declarada na referência. Consultas de zona ampla usam caixa envolvente primeiro e só confirmam com GetPartsInPart nos candidatos que restarem. Diferença observável esperada: consultas espaciais repetidas têm custo limitado e previsível, sem picos quando muitos jogadores e bots se juntam no mesmo sítio. Prova de aplicação exigida: lista de todas as chamadas GetPartsInPart com MaxParts declarado, frequência por segundo e medição de tempo antes e depois em mapa denso. Referência: relatório ciclo-052-clone1-tecnico.md.

## Ciclo 53 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: PostSimulation dispara depois da simulação física e entrega deltaTimeSim, por isso medir ou corrigir depois da física é diferente de preparar antes dela. Regra aplicável: PostSimulation entrega 1 parâmetro, deltaTimeSim, em segundos. Trabalho que tem de afetar a física da imagem atual não fica em PostSimulation, porque esse evento corre depois da simulação. Leitura de posições finais para auditoria faz-se depois da simulação e declara esse momento no registo. Cada ligação por imagem declara evento, lado cliente ou servidor e custo medido, com 0 ligações por imagem sem dono. Diferença observável esperada: correções que têm de afetar a física atual deixam de chegar 1 imagem tarde e leituras finais passam a ser feitas depois da simulação. Prova exigida: lista de ligações por imagem com evento declarado, lado de execução e custo medido, e teste comparando a mesma correção em PreSimulation e em PostSimulation. Referência: relatório ciclo-053-clone1-tecnico.md.

## Ciclo 54 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável: cada auditoria regista o valor de StreamingPauseMode lido das propriedades do lugar, Default igual a 0, Disabled igual a 1 ou ClientPhysicsPause igual a 2, porque a propriedade não é programável por script e nenhum relatório pode afirmar tê-la lido ou mudado por código; diferença observável esperada: relatórios passam a declarar o modo de pausa real do lugar publicado; prova exigida: captura ou transcrição datada das propriedades do Workspace e comparação de entrada em mapa em telemóvel antes e depois de qualquer mudança. Referência: relatório ciclo-054-clone1-tecnico.md.

## Ciclo 55 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: AncestryChanged dispara quando qualquer antepassado muda e entrega 2 argumentos, o filho cuja ascendência mudou e o novo pai. Regra aplicável: 1) o evento entrega exatamente 2 argumentos, child e parent, e o código de auditoria lê os 2; 2) parent igual a nil é tratado como saída da árvore e registado, não ignorado; 3) objetos temporários auditados têm 1 ligação AncestryChanged no máximo, para não multiplicar custo; 4) o teste move 1 objeto entre 2 pais e depois para nil, contando 3 disparos esperados. Diferença observável esperada: objetos que saem da árvore deixam de receber trabalho dos sistemas e as limpezas passam a ser observáveis em registo. Prova exigida: registo de 1 objeto movido entre 2 pais e depois para nil, com os 2 argumentos de cada disparo e a confirmação de 0 ligações restantes. Referência: relatório ciclo-055-clone1-tecnico.md.

## Ciclo 56 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: A auditoria usa DescendantAdded temporário, agrega por classe em janelas de 1 segundo, marca picos acima de 500 por segundo e desliga o ouvinte no fim. Diferença observável esperada: A diferença observável esperada é picos de nascimento visíveis por classe e por segundo, com a origem da fuga identificável na mesma ronda. Prova exigida: A prova exigida é tabela por classe em janelas de 1 segundo durante 1 ronda completa, com picos marcados e ouvinte desligado no fim. Referência: relatório ciclo-056-clone1-tecnico.md.

## Ciclo 57 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: GetMemoryUsageMbAllCategories devolve a memória por todas as categorias de uma só vez, em vez de somar chamadas separadas por etiqueta. Regra aplicável: Cada auditoria de memória regista a tabela completa de categorias numa só leitura, com data, mapa e número de jogadores. A soma das categorias nunca é apresentada como memória total do processo, porque a referência avisa que o total do sistema operativo tende a diferir significativamente dessa soma. Diferença observável: Um crescimento de memória passa a ter categoria nomeada e variação em megabytes, em vez de um total sem causa. Prova exigida: Prova exigida: 2 leituras antes e 2 depois no mesmo mapa, tabela de categorias guardada e as 3 maiores variações calculadas em megabytes. Fonte e detalhe completo no relatório ciclo-057-clone1-tecnico.md.

## Ciclo 58 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: A barra Performance Stats mostra memória, CPU, GPU, dados enviados e recebidos e ping em simultâneo, e separar rede de CPU e de GPU evita tratar lag de rede como lag de desenho. Regra aplicável: 1. Cada relatório de lag regista 5 números juntos: imagens por segundo, ping em milissegundos, memória, dados enviados e dados recebidos. 2. Abaixo de 30 imagens por segundo é tratado como corte visível e entre 45 e 60 como jogável com quebras, sem esconder o número exato. 3. Ping alto com imagens por segundo estáveis é investigado como rede ou replicação, e não como desenho. 4. A mesma cena é medida em 2 aparelhos ou em 2 servidores antes de declarar a causa. Diferença observável esperada: relatórios de lag passam a separar rede, CPU e GPU com números, e correções deixam de atacar a camada errada. Prova exigida: 1 registo por queixa com os 5 números, aparelho, servidor novo ou antigo e causa declarada a partir dos números. Referência: relatório ciclo-058-clone1-tecnico.md.

## Ciclo 59 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: AirDensity e AirTurbulenceIntensity do Workspace são propriedades numéricas do ambiente físico e têm de ser registadas antes de culpar o código por arrasto ou turbulência inesperados. Regra aplicável: 1. Cada auditoria física regista os 2 valores lidos do lugar. 2. Mudança num dos 2 valores exige teste de queda e de projétil antes e depois, em 2 corridas. 3. Diferença de tempo de queda superior a 5 por cento sem mudança declarada bloqueia a conclusão de que a causa é lag. Diferença observável esperada: A mesma queda medida em 2 versões só muda quando um valor declarado mudou, e a mudança fica atribuída à causa certa. Prova exigida: Registo dos 2 valores, tempo de queda de 1 objeto de teste em 2 corridas e comparação com a versão anterior. Referência: relatório ciclo-059-clone1-tecnico.md.

## Ciclo 60 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: SchedulerDutyCycle e ThreadPoolSize são diagnóstico só de leitura e sem replicação: registam-se por lado, cliente ou servidor, e nunca se tentam modificar. Diferença observável: A diferença observável esperada é cada registo de lag declarar SchedulerDutyCycle e ThreadPoolSize do lado certo, sem promessas de afinação que o código não pode cumprir. Prova exigida: A prova exigida é 1 registo com os 2 valores lidos no cliente e no servidor em separado, com a origem de cada leitura nomeada. Referência: relatório ciclo-060-clone1-tecnico.md.

## Ciclo 61 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: ClientAnimatorThrottling do Workspace reduz animações de modelos simulados remotamente segundo visibilidade, FPS e número de animações ativas. Regra aplicável: 1. O valor de ClientAnimatorThrottling é declarado na auditoria de cada versão candidata. 2. Animação distante ou fora da câmara pode ser reduzida sem ser tratada como erro de animação. 3. Teste de fluidez regista 3 dados juntos: FPS, número de animações ativas e distância à câmara. 4. Comparação antes e depois usa o mesmo percurso e o mesmo número de bots animados. Diferença observável: animações distantes reduzidas passam a ter causa nomeada e o custo de animação fica separado do custo de rede. Prova exigida: registo do valor declarado e comparação do mesmo percurso com FPS, número de animações ativas e distância registados antes e depois. Fonte e detalhe completo no relatório ciclo-061-clone1-tecnico.md.

## Ciclo 62 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: BruteForceAllSlow ignora as propriedades de colisão e verifica todas as partes, por isso não entra em jogo publicado. Regra aplicável: BruteForceAllSlow verdadeiro encontra partes mesmo com CanQuery falso, porque ignora as propriedades de colisão da parte. Diferença observável esperada: Consultas espaciais rápidas e previsíveis, sem varreduras de força bruta escondidas no código publicado. Prova exigida: Pesquisa de texto em todo o código publicado com contagem de BruteForceAllSlow igual a 0, ou justificação escrita e medição de custo quando existir exceção no Studio. Referência: relatório ciclo-062-clone1-tecnico.md.

## Ciclo 63 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: SimulationRadiusChanged entrega o raio de simulação em número decimal quando ele muda, e registar esse raio separa lag de simulação de lag de rede e de desenho. Regra aplicável: SimulationRadiusChanged entrega 1 só argumento, o raio em número decimal, e cada registo guarda esse valor com a hora e o mapa. O registo guarda no máximo 1 linha por mudança de raio e nunca 1 linha por quadro, para a auditoria não criar o lag que mede. Diferença observável: Relatórios de lag passam a mostrar se o raio encolheu, quantas vezes e para que valor, em vez de culpar a rede por omissão. Prova exigida: Registo de 1 ronda completa com cada mudança de raio, valor em studs, ping e quadros por segundo do mesmo minuto, e contagem de mudanças. Referência: relatório ciclo-063-clone1-tecnico.md.

## Ciclo 64 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: StatsItem não se cria, lê-se com GetValue em número decimal e GetValueString em texto, e ProfilingItem herda esses 3 membros sem definir nenhum próprio. Regra aplicável: Nenhum código cria StatsItem com Instance.new, com contagem de criações igual a 0, porque a classe está marcada como não criável. Cada leitura de desempenho regista o nome do item, o valor de GetValue em número decimal e a unidade, e GetValueString só serve para mostrar, nunca para calcular. Diferença observável esperada: Medições passam a ser comparáveis em número decimal com unidade, em vez de textos formatados que não se podem subtrair nem ordenar. Prova exigida: Registo de 3 leituras do mesmo item com nome, GetValue, unidade, mediana e contagem de criações de StatsItem igual a 0. Referência: relatório ciclo-064-clone1-tecnico.md.

## Ciclo 65 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Declarar aparelho e ajuste automático em cada medição, nunca apresentar nível do Studio como nível do jogador e exigir medição separada fora do Studio. Diferença observável esperada: Medições passam a declarar aparelho e ajuste automático, e fluidez do Studio deixa de ser vendida como fluidez do telemóvel. Prova exigida: Relatório de auditoria com aparelho de cada medição, estado do ajuste automático quando aplicável e medição separada em telemóvel ou PlayStation. Referência: relatório ciclo-065-clone1-tecnico.md.

## Ciclo 66 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Declarar PlayerCharacterDestroyBehavior na auditoria, copiar os dados antes de qualquer espera em CharacterRemoving, limpar tabelas indexadas por personagem e provar 10 renascimentos sem referências antigas. Diferença observável esperada: Renascimentos e saídas deixam de deixar referências antigas nem leituras tardias, e a memória deixa de crescer ronda após ronda. Prova exigida: Registo de auditoria com valor declarado, contagem de leituras tardias igual a 0 e prova de 10 renascimentos sem referências antigas retidas. Referência: relatório ciclo-066-clone1-tecnico.md.

## Ciclo 67 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: xpcall com debug.traceback guarda a pilha completa do erro, enquanto pcall sozinho a descarta. Regra aplicável: Cada ponto de entrada principal, chamada agendada e tratador de ligação declara se usa pcall ou xpcall com debug.traceback, sem mistura silenciosa. Diferença observável esperada: Cada erro passa a trazer o caminho completo das chamadas, e o diagnóstico deixa de depender de adivinhação ou de repetir o erro à sorte. Prova exigida: Erro forçado em teste com o registo completo da pilha anexado à auditoria, em 2 corridas, e inventário dos pontos de entrada com o método de proteção declarado. Relatório completo: ciclo-067-clone1-tecnico.md.

## Ciclo 68 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — PhysicsSimulationRate tem 3 ritmos fixos declarados, 60 Hz, 120 Hz e 240 Hz, e o ritmo escolhido é uma decisão de desempenho auditável. Diferença observável esperada: A diferença observável esperada é saber, com números, se um ritmo maior reduz atravessamentos e tremores sem piorar o tempo de quadro no telemóvel. Prova exigida: Prova exigida: tabela com 3 ritmos, mesmo mapa, mesmo número de bots e jogadores, tempo médio de quadro, pior tempo de quadro e contagem de atravessamentos observados. Referência: relatório ciclo-068-clone1-tecnico.md, descoberta 2.4.

## Ciclo 69 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Regra aplicável: Usar string.pack, string.packsize e string.unpack apenas com cadeia de formato literal verificada pelo analisador do Luau e registar o tamanho em bytes de cada formato antes de ele entrar num canal de rede frequente. Diferença observável esperada: Cada formato tem tamanho em bytes declarado e medido, e o canal escolhido mostra menos bytes por mensagem sem mudar o comportamento do jogo. Prova exigida: Registo do formato literal, do tamanho devolvido por string.packsize, de 100 ciclos de ida e volta sem diferenças fora da precisão declarada e da comparação de bytes antes e depois. Referência: relatório ciclo-069-clone1-tecnico.md.

## Ciclo 70 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Regra aplicável: Orçamentar e medir cada operação de GeometryService, com teto de partes criadas e destino declarado para cada parte devolvida, antes de a usar em ronda. Diferença observável esperada: cada operação geométrica ter tempo, número de partes e destino registados, sem picos de lag nem partes órfãs. Prova exigida: registo das 3 repetições com tempo em milissegundos, partes devolvidas, teto declarado respeitado e contagem de partes órfãs igual a 0. Referência: relatório ciclo-070-clone1-tecnico.md.

## Ciclo 71 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: table.clear esvazia uma tabela reutilizável sem criar outra, para listas temporárias de cada quadro não gerarem lixo para o coletor. Regra aplicável: 1. Listas temporárias criadas mais de 60 vezes por segundo reutilizam 1 tabela esvaziada com table.clear. 2. Após esvaziar, a contagem é 0 antes de voltar a encher. 3. Nenhum outro sistema guarda referência a essa tabela entre quadros. 4. A auditoria conta tabelas novas por minuto nos caminhos quentes, antes e depois. Diferença observável esperada: menos lixo de memória por segundo e menos pausas do coletor em telemóveis fracos, com o mesmo comportamento. Prova exigida: contagem de tabelas novas por minuto antes e depois, contagem 0 após table.clear e resultado igual numa ronda completa. Referência: relatório ciclo-071-clone1-tecnico.md, descoberta de Bug — Desempenho, lag e erros.

## Ciclo 72 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: debug.info com nível 1 devolve a função atual e com nível 2 devolve quem chamou, com seletores como f para a função e n para o nome. Regra aplicável: 1. Registo de erro reutilizável declara quem chamou com nível 2 e seletor n. 2. Nível 1 nunca é apresentado como chamador, porque é a própria função. 3. Teste com 2 funções encadeadas mostra os 2 nomes certos. 4. debug.info não entra em caminho quente executado em cada quadro sem medição de custo. Diferença observável esperada: erros com origem nomeada e menos tempo a procurar qual sistema chamou a função que falhou. Prova exigida: teste com 2 funções encadeadas mostrando nível 1, nível 2 e nomes devolvidos, mais medição de custo se o registo for frequente. Fonte e detalhe completo no relatório ciclo-072-clone1-tecnico.md.

## Ciclo 73 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — coroutine.resume devolve falso e a mensagem quando há erro, e uma corrotina morta nunca volta a arrancar. Cada coroutine.resume verifica o primeiro valor devolvido, e 0 erros de corrotina ficam sem registo. Diferença observável esperada: A diferença observável esperada é o primeiro erro real aparecer no registo, em vez de uma sequência de tentativas sobre uma corrotina já morta. Prova exigida: Prova exigida: registo com 1 corrotina que falha de propósito, o falso e a mensagem devolvidos, o estado morto lido depois e 0 retomas posteriores. Referência: relatório ciclo-073-clone1-tecnico.md.

## Ciclo 74 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: os.clock devolve uma aproximação do tempo de processador usado pelo programa, em segundos, e só a diferença entre 2 leituras mede uma duração. Regra aplicável: 1. Medir durações sempre como diferença entre 2 leituras, nunca como valor absoluto. 2. Repetir a medição pelo menos 5 vezes e registar a mediana, não a melhor corrida. 3. Declarar a unidade em segundos e converter para milissegundos só na apresentação. 4. Não usar esta leitura como relógio de parede nem como tempo de rede. Diferença observável esperada: Números de desempenho comparáveis entre corridas e entre versões. Prova exigida: Registo de pelo menos 5 medições com mediana, unidade e descrição exata do trecho medido. Referência: relatório ciclo-074-clone1-tecnico.md.

## Ciclo 75 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — declarar RenderFidelity por MeshPart, com Precise só onde a forma tem de se ler ao longe e prova às 3 distâncias de câmara, abaixo de 250 studs, entre 250 e 500 studs e a partir de 500 studs. Diferença observável esperada: O custo de desenho dos modelos ganha decisão declarada por distância e as simplificações ao longe deixam de ser surpresa. Prova exigida: Lista de MeshParts por mapa com RenderFidelity declarado, contagem de Precise justificada e imagens do mesmo modelo às 3 distâncias. Referência: relatório ciclo-075-clone1-tecnico.md.

## Ciclo 76 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Biblioteca bit32: extract e replace trabalham em campos de bits com início entre 0 e 31 e largura predefinida de 1, permitindo guardar vários interruptores num só número de 32 bits. Regra aplicável: 1. Início do campo entre 0 e 31. 2. Largura de pelo menos 1 e início mais largura no máximo 32. 3. Escrever um campo com replace não altera os outros campos, verificado por leitura com extract dos campos vizinhos. 4. Um número guarda no máximo 32 interruptores de 1 bit, e esse limite fica escrito junto do código que o usa. Diferença observável esperada: O mesmo conjunto de estados passa a ocupar 1 número, e ligar ou desligar 1 interruptor não altera os restantes. Prova exigida: teste automático com escrita e leitura dos 32 campos, incluindo os campos 0 e 31, mostrando que nenhum campo vizinho muda. Referência: relatório ciclo-076-clone1-tecnico.md.

## Ciclo 77 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — table.create só para listas de tamanho conhecido, com capacidade registada em algarismos, preenchimento sequencial de 1 até à capacidade sem buracos e 0 usos para dicionário. Diferença observável: a lista final é construída com 1 alocação de capacidade declarada em vez de crescer por realocações sucessivas. Prova exigida: comparação com 1000 e 10000 elementos contra tabela vazia crescida por inserções, com tempos, memória, 2 corridas e 0 diferenças no conteúdo final. Referência: relatório ciclo-077-clone1-tecnico.md.

## Ciclo 78 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — ErrorDetailed do ScriptContext tem 6 parâmetros e segurança RobloxScriptSecurity, por isso código do jogo não deve contar com esse evento para diagnosticar erros, e o evento utilizável é Error, com 3 parâmetros. Critérios: 1. Nenhum diagnóstico do jogo depende de ErrorDetailed, com 0 ligações a esse evento na auditoria de código. 2. O registo de erros do jogo liga-se a Error e guarda os 3 valores declarados, mensagem, rasto de pilha e script. 3. Cada erro registado guarda ainda a versão publicada e o lugar onde ocorreu, porque o evento sozinho não declara esses 2 dados. 4. Erro repetido com a mesma mensagem e o mesmo script é agrupado com contagem, para 100 repetições não esconderem 1 erro novo. Diferença observável: os erros ao vivo passam a ficar registados com mensagem, rasto, script, versão e contagem, em vez de dependerem de um evento que o código do jogo não pode usar. Prova exigida: teste com 1 erro provocado em servidor de teste, registo dos 3 valores do evento Error, agrupamento de pelo menos 3 repetições do mesmo erro e pesquisa textual com 0 dependências de ErrorDetailed. Referência: relatório ciclo-078-clone1-tecnico.md.

## Ciclo 79 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável derivada do tema novo «SharedTableRegistry guarda tabelas partilhadas por nome entre contextos de execução, e chaves e valores dessa tabela têm tipos limitados declarados», com os critérios verificáveis declarados no relatório; diferença observável esperada: o estado partilhado passa a ter 1 sítio declarado e auditável, em vez de cópias silenciosas por Actor que divergem sem erro; prova exigida: teste com 2 Actors a escrever e a ler a mesma tabela pelo registo, lista de chaves e tipos de valores, e medição de tempo por quadro antes e depois, em 2 corridas; referência completa em ciclo-079-clone1-tecnico.md.

## Ciclo 80 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: IsRunning e IsEdit são inversos com 1 exceção declarada: com a simulação em pausa, os 2 devolvem falso ao mesmo tempo. Regra aplicável: 1. Diagnóstico de contexto regista IsRunning e IsEdit juntos, e nunca só 1 dos 2. 2. Os 2 valores falsos ao mesmo tempo são lidos como simulação em pausa, e não como erro de leitura. 3. Código de teste que só deve correr com o jogo a correr exige IsRunning verdadeiro antes de medir. 4. Em 3 contextos, edição, pausa e jogo a correr, os pares de valores ficam registados e batem com a tabela. Diferença observável: medições feitas em pausa deixam de ser lidas como medições do jogo a correr, e o contexto passa a acompanhar cada número. Prova exigida: registo dos pares IsRunning e IsEdit em 3 contextos, edição, pausa e jogo a correr, junto da medição auditada, com a exceção da pausa identificada quando aparecer. Referência: relatório ciclo-080-clone1-tecnico.md do Indiana Jones — Pesquisa e investigação de todas as áreas.

## Ciclo 81 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: FindFirstChildOfClass não tem parâmetro recursivo na assinatura, ao contrário de FindFirstChild e FindFirstChildWhichIsA, por isso procura de classe exata em profundidade com este método devolve nil em silêncio. Regra aplicável: 1. Procura em profundidade usa método com parâmetro recursivo declarado ou descida explícita, nunca FindFirstChildOfClass à espera de recursão. 2. Resultado nil de FindFirstChildOfClass é registado como não encontrado nos filhos diretos, e não como inexistente na árvore. 3. Em auditoria, cada procura em árvore com mais de 100 descendentes declara método, profundidade e custo medido. 4. Em teste com 1 alvo em 3 níveis de profundidade, os 3 métodos devolvem o resultado esperado e registado. Diferença observável esperada: objetos em profundidade deixam de ser dados por inexistentes e procuras caras passam a declarar profundidade e custo. Prova exigida: teste com alvo a 3 níveis de profundidade e registo dos 3 métodos, mais lista de procuras em árvores com mais de 100 descendentes com método e custo. Referência: relatório ciclo-081-clone1-tecnico.md.

## Ciclo 82 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: SceneDrawcallCount e SceneTriangleCount do Stats são legíveis por script no cliente e medem chamadas de desenho e triângulos da cena em separado. Regra aplicável: 1. Cada auditoria visual regista SceneDrawcallCount e SceneTriangleCount juntos, nunca 1 isolado, no mesmo ponto e com a mesma câmara. 2. A comparação antes e depois usa o mesmo mapa, o mesmo ponto de vista e a mesma duração, por exemplo 60 segundos. 3. Subida de chamadas de desenho sem subida de triângulos é investigada como problema de muitos objetos pequenos, e subida de triângulos sem subida de chamadas é investigada como geometria pesada. 4. Cada mapa tem os 2 números registados em pelo menos 3 pontos de vista declarados. Diferença observável esperada: mapas pesados a desenhar passam a ter causa separada em chamadas ou em triângulos, em vez de um lag genérico sem número. Prova exigida: registo dos 2 contadores em 3 pontos de vista por mapa, antes e depois de cada mudança visual, com a mesma câmara e duração declaradas e auditoria do Bug — Desempenho, lag e erros. Referência: relatório ciclo-082-clone1-tecnico.md, descoberta do Bug — Desempenho, lag e erros.

## Ciclo 83 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: UniqueId identifica cada instância mas não é legível por scripts e GetDebugId é protegido, por isso os relatórios de erro precisam de identificador próprio. Regra aplicável: 1. Nenhum script do jogo lê UniqueId nem chama GetDebugId, com contagem de usos igual a 0 na auditoria. 2. Objetos que precisam de identidade estável recebem identificador próprio declarado, único dentro do mapa. 3. Relatórios de erro registam caminho, classe e identificador próprio do objeto, nunca só o nome. 4. Nomes repetidos no mesmo mapa são contados e nenhum relatório depende de nome único sem prova. Diferença observável esperada: cada erro aponta para 1 objeto identificável sem ambiguidade, mesmo quando 2 objetos têm o mesmo nome. Prova de aplicação exigida: auditoria com contagem de usos de UniqueId e de GetDebugId igual a 0, lista de nomes repetidos por mapa e 3 relatórios de exemplo com caminho, classe e identificador próprio. Referência: relatório ciclo-083-clone1-tecnico.md.

## Ciclo 84 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: SavedQualityLevel do UserGameSettings guarda o nível de qualidade gráfica definido pelo cliente e só faz sentido no cliente, nunca no servidor. Regra aplicável: 1. Cada relatório de desempenho regista o SavedQualityLevel lido no cliente, ao lado de aparelho e de fotogramas por segundo. 2. Nenhuma decisão de servidor depende desse valor, porque ele não atravessa a rede por si só. 3. Em 3 níveis de qualidade testados no mesmo mapa, fotogramas e distância de leitura são registados lado a lado. 4. Queixa de lag sem nível de qualidade registado fica marcada como incompleta. Diferença observável esperada: Relatórios de lag passam a mostrar se o problema acompanha o nível de qualidade ou se acontece em todos os níveis. Prova exigida: Tabela com 3 níveis de qualidade no mesmo mapa e no mesmo percurso, com fotogramas por segundo, ping quando existir e objetos visíveis contados, auditada antes de qualquer publicação. Referência: relatório ciclo-084-clone1-tecnico.md.

## Ciclo 85 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: registar SchedulerRate e SchedulerDutyCycle juntos, com o lado da leitura declarado, sem escrever em nenhum dos 2 valores. Diferença observável: A diferença observável esperada é um relatório de lag com taxa e ciclo de trabalho lado a lado, em vez de um único número sem contexto. Prova exigida: Prova exigida: 1 tabela com pelo menos 5 amostras, cada uma com lado da leitura, SchedulerRate, SchedulerDutyCycle e o momento da amostra em segundos. Relatório completo em ciclo-085-clone1-tecnico.md.

## Ciclo 86 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: FrameNumber do RunService é um contador inteiro de 64 bits que permite numerar amostras de desempenho quadro a quadro. Regra aplicável: 1. Cada amostra de desempenho regista o FrameNumber em que foi tirada. 2. Amostras da mesma corrida têm FrameNumber crescente, sem repetições nem saltos por explicar. 3. A diferença entre 2 amostras é declarada em quadros e em segundos. 4. Comparações antes e depois usam intervalos com o mesmo número de quadros, por exemplo 600 quadros. Diferença observável: A diferença observável esperada é cada tabela de amostras mostrar quadros numerados e intervalos comparáveis entre corridas. Prova exigida: Prova exigida: 1 tabela com pelo menos 5 amostras, cada uma com FrameNumber, instante em segundos e a métrica medida, em 2 corridas com o mesmo intervalo de quadros. Fonte e detalhe completo no relatório ciclo-086-clone1-tecnico.md.

## Ciclo 87 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: BasePart:CanCollideWith pergunta a 2 partes concretas se podem colidir; regra aplicável: cada auditoria de mapa declara pelo menos 10 pares nomeados com comportamento esperado escrito antes da medição, e qualquer divergência bloqueia a publicação até causa registada e corrigida ou aprovada pelo o diretor. Diferença observável: barreiras que não bloqueiam e decoração que bloqueia aparecem no relatório antes de o jogador as encontrar. Prova exigida: tabela de 1 mapa com pelo menos 10 pares, esperado, medido e 0 divergências por explicar. Referência: relatório ciclo-087-clone1-tecnico.md.

## Ciclo 88 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: gcinfo devolve a memória usada pelo Luau em kilobytes e permite medir crescimento entre 2 leituras. Regra aplicável: 1. Cada medição regista valor em kilobytes e instante. 2. Crescimento é a diferença entre 2 leituras separadas por tempo declarado. 3. Leitura isolada nunca é apresentada como fuga de memória. 4. Medições comparadas correm no mesmo contexto, cliente ou servidor, nunca misturadas. Diferença observável esperada: Fugas de memória aparecem como crescimento medido em kilobytes entre leituras, e não como sensação de lag. Prova exigida: Tabela com 3 leituras, instantes, contexto cliente ou servidor e diferença calculada, repetida em 2 corridas. Referência: relatório ciclo-088-clone1-tecnico.md.

## Ciclo 89 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: ReceiveAge da BasePart diz há quantos segundos chegou a última atualização física da parte, e separa atraso de rede de atraso de desenho. Regra aplicável: 1. ReceiveAge é registado em segundos com 2 casas decimais. 2. Valor acima de 0,5 segundos em 3 leituras seguidas é atraso de chegada. 3. Nenhuma conclusão usa ReceiveAge sem ping e tempo de imagem ao lado. Diferença observável esperada: relatórios de lag separam atraso de chegada de atraso de desenho. Prova exigida: tabela com parte, ReceiveAge em 3 leituras, ping e tempo de imagem em telemóvel e PlayStation em servidor novo. Referência: relatório ciclo-089-clone1-tecnico.md.

## Ciclo 90 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: typeof distingue tipos da Roblox como Vector3, CFrame e Instance, enquanto type devolve apenas userdata para todos eles. Regra aplicável: Validação de entrada de rede usa typeof quando espera Vector3, CFrame ou Instance, e nunca type para esses tipos. Diferença observável esperada: Entradas erradas são rejeitadas na fronteira com o tipo nomeado, em vez de explodirem dentro da lógica da ronda. Prova exigida: Registo com 10 entradas erradas rejeitadas, tipos esperados declarados e 0 rondas paradas por erro de tipo. Referência: relatório ciclo-090-clone1-tecnico.md.

## Ciclo 91 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: regra aplicável — cada sistema suspeito de custo por imagem tem etiqueta estável com debug.profilebegin e fecho correspondente com debug.profileend em todos os caminhos, fechando etiquetas aninhadas na ordem inversa da abertura. Diferença observável: relatórios nomeiam o sistema mais caro com duração medida e correções mostram a mesma etiqueta mais curta depois. Prova exigida: registo do MicroProfiler com pelo menos 3 etiquetas e durações, comparação antes e depois e 0 etiquetas abertas sem fecho, conforme o relatório ciclo-091-clone1-tecnico.md.

## Ciclo 92 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: a geração de código nativo do Luau compila funções quentes declaradas para código de máquina e só se prova com medição antes e depois na mesma cena. Regra aplicável: Cada função candidata é declarada pelo nome e pelo motivo de ser quente, a medição regista tempo antes e depois na mesma cena e com a mesma carga, e ganho só é declarado se o número descer. Diferença observável: O tempo das funções declaradas desce de forma medida, ou a marcação é retirada por não haver ganho, sem mudança de comportamento. Prova exigida: Tabela antes e depois nas 3 corridas de 60 segundos, mesma cena e mesma carga, resultado funcional idêntico e contagem de erros novos igual a 0. Referência: relatório ciclo-092-clone1-tecnico.md.


## Ciclo 93 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Omissão coordenada esconde os piores tempos quando quem mede espera pela resposta antes de medir outra vez. Regra aplicável: 1. Medição de latência declara se é de ciclo fechado, à espera da resposta, ou de ritmo fixo independente. 2. Tempo conta desde o instante planeado e não só desde o instante real de envio. 3. Relatório mostra mediana, percentil 99 e máximo, e não só a média. 4. Paragem artificial de 1 segundo durante o teste tem de aparecer nos percentis altos. Diferença observável esperada: Paragens de 1 segundo deixam de desaparecer do relatório e passam a aparecer no percentil 99 corrigido. Prova exigida: 2 corridas comparáveis, 1 de ciclo fechado e 1 de ritmo fixo, com pausa artificial de 1 segundo, mediana, percentil 99 e máximo registados nas 2. Referência: relatório ciclo-093-clone1-tecnico.md.

## Ciclo 94 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Partilha falsa faz 2 fios abrandarem ao escrever variáveis diferentes na mesma linha de cache de 64 bytes. Regra aplicável: Linha de cache típica tem 64 bytes, e escrever 1 byte invalida a linha inteira nos outros núcleos. Diferença observável esperada: Um abrandamento misterioso em trabalho paralelo passa a ter hipótese testável com 2 disposições de memória comparadas. Prova exigida: Medição repetida das 2 disposições na mesma máquina e na mesma carga, com mediana, percentil 99 e número de fios declarados. Referência: relatório ciclo-094-clone1-tecnico.md.

## Ciclo 95 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Hash espacial guarda cada objeto em todas as células que ele toca e só testa pares dentro da mesma célula, trocando o custo quadrático por custo proporcional às células tocadas. Regra aplicável: 1. O lado da célula é declarado em studs e a célula de um ponto é o chão de x a dividir pelo lado e de y a dividir pelo lado. 2. Um objeto com lado menor ou igual ao lado da célula toca no máximo 4 células em 2 dimensões e 8 em 3 dimensões. 3. Só células ocupadas gastam memória, porque as células vivem numa tabela de hash e não numa grelha fixa. 4. Pares repetidos entre células vizinhas são eliminados por 1 teste de ponto de referência, para cada par sair exatamente 1 vez. Diferença observável esperada: O número de testes de distância por passo desce de forma mensurável quando há muitos objetos espalhados pelo mapa. Prova exigida: Contagem de testes por passo antes e depois, com o mesmo número de objetos, lado de célula declarado, ocupação média por célula e 2 corridas com 0 pares perdidos face à comparação completa. Referência: relatório ciclo-095-clone1-tecnico.md.

## Ciclo 96 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Bufferbloat é latência criada por filas demasiado grandes e cheias: 1 megabyte em fila numa ligação de 10 megabits por segundo acrescenta cerca de 800 milissegundos de espera. Regra aplicável: A espera em fila é o tamanho da fila em bits a dividir pela velocidade da ligação; latência mede-se com a ligação parada e saturada e a diferença é o número que interessa; subida sob carga abaixo de 30 milissegundos é boa e acima de 200 milissegundos torna o jogo interativo impraticável. Diferença observável esperada: O relatório de lag passa a dizer quanto do ping é fila sob carga, em milissegundos, em vez de atribuir tudo ao servidor ou ao código. Prova exigida: Tabela com ping em repouso e ping sob carga de transferência declarada, em 2 corridas, com a diferença calculada e a fila estimada em megabytes. Fonte e detalhe completo no relatório ciclo-096-clone1-tecnico.md.

## Ciclo 97 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: Player:RequestStreamAroundAsync pede transmissão à volta de 1 posição com tempo limite de 0 por omissão e sem garantia do que chega, antes de mover a personagem para longe. Regra aplicável: Antes de teletransporte interno para mapa distante, o pedido é feito com posição de destino e tempo limite declarado maior que 0, por exemplo 2 segundos registados. Diferença observável esperada: A diferença observável esperada é menos chegada a zona vazia e registo do tempo de espera antes do movimento. Prova exigida: Prova exigida: registo de 3 entradas em mapa com tempo limite declarado, tempo real de espera e confirmação visual da zona à chegada. Referência: relatório ciclo-097-clone1-tecnico.md.

## Ciclo 98 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: SetPartCollisionGroup está descontinuado e o grupo de colisão escreve-se hoje na propriedade CollisionGroup da parte. Regra aplicável: Contagem de chamadas novas a SetPartCollisionGroup igual a 0. Diferença observável: A diferença observável esperada é menos erros de grupo inexistente em jogo e colisões configuradas pelo caminho atual suportado. Prova exigida: A prova exigida é a pesquisa textual com 0 chamadas novas e a lista de grupos registados comparada com os nomes escritos nas partes. Referência: relatório ciclo-098-clone1-tecnico.md.

## Ciclo 99 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: ElasticityWeight das PhysicalProperties decide quanto a elasticidade de cada parte manda na colisão, numa média ponderada entre 0 e 100. Regra aplicável: 1. Cada superfície com ressalto declarado regista elasticidade e ElasticityWeight juntos, nunca só a elasticidade. 2. O peso fica entre 0 e 100, porque valores fora desse intervalo são cortados para o limite. 3. A elasticidade efetiva de um par de partes é calculada pela média ponderada dos 2 pesos antes de culpar a física. 4. A prova compara o mesmo impacto com peso baixo e peso alto, mantendo elasticidade, massa e velocidade iguais. Diferença observável esperada: ressalto previsível nas superfícies especiais, calculado pela média ponderada declarada e não descoberto por tentativa ao vivo. Prova exigida: cálculo da média ponderada para o par de partes e registo de 2 impactos iguais, com peso baixo e peso alto, medindo a altura ou a velocidade de saída. Referência: relatório ciclo-099-clone1-tecnico.md.

## Ciclo 100 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: CollisionGroupsAreCollidable devolve verdadeiro também quando 1 dos 2 grupos não está registado, e a forma atual é o método do WorldRoot e não o do PhysicsService descontinuado. Regra aplicável: 1. Antes de perguntar se 2 grupos colidem, os 2 nomes são confirmados como registados, em 100% das auditorias. 2. Resultado verdadeiro com grupo não registado é tratado como erro de registo e nunca como prova de colisão declarada. 3. Trabalho novo chama o método no WorldRoot, que o Workspace herda, e não no PhysicsService descontinuado. 4. A matriz de colisão auditada declara cada par de grupos com o resultado esperado e o resultado lido, par a par. Diferença observável: matriz de colisão provada par a par, sem verdadeiros falsos vindos de grupos inexistentes. Prova exigida: tabela de auditoria com cada par de grupos, registo confirmado dos 2 nomes, resultado esperado e resultado lido, incluindo 1 par deliberadamente não registado a mostrar o verdadeiro falso. Fonte e detalhe completo no relatório ciclo-100-clone1-tecnico.md.

## Ciclo 101 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: declarar o SignalBehavior de cada lugar e escrever código de eventos válido em Immediate e em Deferred, porque Default é Immediate hoje e passará a Deferred; diferença observável esperada: erros de ordem de tratadores aparecem na prova controlada e não ao vivo após mudança da plataforma; prova exigida: valor declarado de cada lugar e pelo menos 5 eventos encadeados corridos nos 2 modos com ordem comparada; relatório: ciclo-101-clone1-tecnico.md.

## Ciclo 102 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: auditoria procura a mensagem de tempo esgotado do vigilante fora do evento Error, corrige ciclos sem cedência com cedência ou fatias e nunca tenta SetTimeout a partir do jogo. Diferença observável: A diferença observável esperada é tempos esgotados do vigilante aparecerem no relatório de auditoria em vez de ficarem escondidos atrás de uma contagem de 0 erros. Prova exigida: A prova de aplicação exigida é o registo da procura da mensagem de tempo esgotado na saída, a contagem encontrada e a correção por cedência ou por fatias de cada ciclo culpado. Fonte e detalhe completo no relatório ciclo-102-clone1-tecnico.md.

## Ciclo 103 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: ScriptProfilerService captura perfis por amostragem da execução Luau, mas os seus 11 membros próprios são de plugin ou só da Roblox e nenhum é de script de jogo. Diferença observável esperada: A diferença observável esperada é nenhum plano de medição nascer impossível por segurança, e cada perfil chegar com lado e amostragem declarados. Prova de aplicação exigida: A prova de aplicação exigida é, por auditoria, o registo do lado medido, da frequência de amostragem quando existir, das funções mais pesadas encontradas e da correção correspondente, com contagem de chamadas ao serviço a partir de scripts de jogo igual a 0. Fonte e detalhe completo no relatório ciclo-103-clone1-tecnico.md.

## Repositórios Godot/Claude Code avaliados para Roblox — Indiana Jones, 2026-12-14

1. Bug — Desempenho, lag e erros: nenhum dos 10 repositórios autoriza atalho de publicação; transformar Jolt/Terrain3D/Effekseer/meshoptimizer em orçamentos medidos de física, detalhe, partículas vivas e triângulos. Prova exigida: base publicada exata, âmbito fechado, invariantes, 2 corridas, 0 falhas, 0 interferências e comparação antes/depois. Relatório: indiana-jones/repositorios-godot-roblox-2026-12-14/RELATORIO.md.

## Ciclo 104 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: FrustumStreaming tem 4 modos por jogador e o modo Default comporta-se agora como Disabled, por isso ligar sem medir é pagar memória sem prova. Diferença observável esperada: A diferença observável esperada é cada modo entrar ou ficar de fora por medição registada, sem ninguém presumir que Default já está a transmitir a vista da câmara. Prova de aplicação exigida: A prova de aplicação exigida é, por modo testado, o registo de memória e de tempo de quadro no telemóvel e na PlayStation, no mesmo mapa e em condições comparáveis, com a decisão final e o modo declarado por jogador. Fonte e detalhe completo no relatório ciclo-104-clone1-tecnico.md.

## Ciclo 105 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: GetFullName devolve o caminho da instância desde a raiz sem incluir a raiz, e é esse caminho que deve ir nos registos de erro em vez do nome solto. Diferença observável esperada: A diferença observável esperada é cada erro apontar para a morada completa da instância na árvore, sem procuras por nomes repetidos. Prova de aplicação exigida: A prova de aplicação exigida é uma amostra de registos de erro com caminho completo, a contagem de registos só com nome solto igual a 0 e o registo de 1 caso de nomes iguais no mesmo pai tratado como caminho não único. Fonte e detalhe completo no relatório ciclo-105-clone1-tecnico.md.

## Ciclo 106 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: o registo estruturado guarda cada evento com campos nomeados e esquema consistente, em vez de frase livre, para filtrar e contar sem expressões regulares. Diferença observável esperada: A diferença observável esperada é poder filtrar e contar eventos por campo, como sistema, versão e gravidade, em vez de procurar palavras dentro de frases escritas de maneiras diferentes. Prova de aplicação exigida: A prova de aplicação exigida é a lista de campos do esquema com o significado de cada 1, exemplos de registos de pelo menos 3 sistemas diferentes com os mesmos nomes de campo e 1 contagem por campo feita sem expressões regulares. Fonte e detalhe completo no relatório ciclo-106-clone1-tecnico.md.

## Ciclo 107 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: o gráfico de chama mostra a população de pilhas ordenada alfabeticamente no eixo horizontal e a profundidade no eixo vertical, e a largura de cada quadro diz quantas vezes ele estava presente. Diferença observável esperada: A diferença observável esperada é os caminhos de código mais frequentes aparecerem como retângulos largos com ascendência legível, em vez de listas de funções sem quem as chamou. Prova de aplicação exigida: A prova de aplicação exigida é, por investigação, o número de amostras, a declaração dos 2 eixos, a percentagem dos 5 quadros mais largos da borda superior com a ascendência de cada 1 e a comparação antes e depois da correção com o mesmo método de amostragem. Fonte e detalhe completo no relatório ciclo-107-clone1-tecnico.md.

## Ciclo 108 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: a localidade temporal e a localidade espacial dizem que dados usados há pouco e dados vizinhos em memória são os mais prováveis de serem usados a seguir. Diferença observável esperada: A diferença observável esperada é o mesmo ciclo quente gastar menos tempo por volta com os dados quentes juntos e em sequência, medido no mesmo cenário, em vez de tempos iguais ou piores sem explicação. Prova de aplicação exigida: A prova de aplicação exigida é, por ciclo otimizado, o inventário de dados tocados por volta, a disposição antes e depois, a medição de tempo por volta antes e depois no mesmo cenário com pelo menos 3 corridas de cada lado e a declaração de 0 mudanças de comportamento. Fonte e detalhe completo no relatório ciclo-108-clone1-tecnico.md.

## Ciclo 109 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: a previsão de ramo especula o caminho seguinte e, quando a previsão falha, as instruções do caminho errado são anuladas e a conduta é esvaziada. A diferença observável esperada é o mesmo ciclo quente gastar menos tempo por volta com condições previsíveis e dados agrupados, medido no mesmo cenário, em vez de tempos iguais ou piores sem explicação. A prova de aplicação exigida é, por ciclo otimizado, o inventário de condições por volta com a taxa de cada resultado, a disposição dos dados antes e depois, a medição de tempo por volta antes e depois no mesmo cenário com pelo menos 3 corridas de cada lado e a declaração de 0 mudanças de comportamento. Fonte e detalhe completo no relatório ciclo-109-clone1-tecnico.md.

## Ciclo 110 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: A reserva de objetos cria instâncias 1 vez, entrega-as ao uso, recebe-as de volta para limpar ou desativar, só cria nova quando a reserva está vazia e destrói devoluções acima do tamanho máximo declarado, com devolução dupla detetada como erro. Diferença observável esperada: A diferença observável esperada é a contagem de criações estabilizar depois do arranque da ronda e os soluços de criação e destruição desaparecerem do tempo de quadro medido. Prova de aplicação exigida: A prova exigida é, por reserva, a declaração de criar, tirar, devolver e tamanho máximo, a contagem de criações e de reutilizações por ronda e a medição de tempo de quadro antes e depois no mesmo cenário com pelo menos 3 corridas de cada lado. Fonte e detalhe completo no relatório ciclo-110-clone1-tecnico.md.

## Ciclo 111 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: a falsa partilha acontece quando 2 fios de execução acedem a palavras diferentes na mesma linha de cache e a linha tem de viajar entre processadores, podendo demorar centenas de ciclos, e só se invoca com paralelismo real e medição. Diferença observável esperada: A diferença observável esperada é dados quentes de fios diferentes deixarem de disputar a mesma linha de cache, com tempo medido menor no mesmo cenário. Prova de aplicação exigida: A prova exigida é, por caso, o registo dos fios concorrentes, dos dados vizinhos, do tamanho da linha de cache em bytes e da medição antes e depois da separação em pelo menos 3 corridas de cada lado. Fonte e detalhe completo no relatório ciclo-111-clone1-tecnico.md.

## Ciclo 112 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Bug — Desempenho, lag e erros: o modelo roofline limita o desempenho atingível ao menor valor entre pico de cálculo e largura de banda de memória vezes intensidade operacional em operações por byte depois das caches, com ponto de cume a separar regime limitado por cálculo de regime limitado por memória. Diferença observável esperada: A diferença observável esperada é cada trabalho pesado ser classificado pelo recurso que trava, com otimização dirigida a esse recurso. Prova de aplicação exigida: A prova exigida é, por caso, o registo de operações, bytes, intensidade, picos, teto calculado e desempenho medido em pelo menos 3 corridas. Fonte: https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/EECS-2008-134.pdf e detalhe completo no relatório ciclo-112-clone1-tecnico.md.

## Ciclo 113 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: a previsão errada de desvio deita fora o trabalho especulativo, com penalização típica de 15 a 20 ciclos, e os mesmos dados ordenados correram 11,5 vezes mais depressa do que aleatórios, com a mesma soma final. A diferença observável esperada é lentidão dependente dos dados ser demonstrada com ordem aleatória contra ordenada e soma igual, em vez de atribuída genericamente a lag. A prova de aplicação exigida é, por caso, o registo de distribuição dos dados, tempos em pelo menos 3 corridas de cada ordem, soma de verificação igual e estimativa de penalização com a fração de erros declarada. Fonte: https://lowlevellabs.in/articles/branch-prediction-speculative-execution.html e detalhe completo no relatório ciclo-113-clone1-tecnico.md.

## Ciclo 114 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: a falha de página suave resolve-se sem entrada e saída e a falha de página dura exige entrada e saída, e só a segunda esconde espera de disco dentro de um acesso à memória. A diferença observável esperada é pausa de disco ser demonstrada por falhas duras no mesmo intervalo e arranque normal deixar de ser acusado, em vez de lag genérico atribuído a memória. A prova de aplicação exigida é, por caso, o registo de falhas suaves e duras antes e depois do intervalo medido, com pelo menos 3 corridas, tempos correspondentes e declaração do conjunto de trabalho. Fonte: https://manpages.debian.org/bookworm/manpages-dev/getrusage.2.en.html e detalhe completo no relatório ciclo-114-clone1-tecnico.md.

## Ciclo 115 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: o tampão de tradução guarda traduções recentes de endereços virtuais para físicos e cada falha obriga a percorrer a tabela de páginas em memória. A diferença observável esperada é custo de varrimento explicado por páginas tocadas e conjunto de trabalho, com estruturas concentradas a custar menos do que espalhadas com os mesmos bytes, em vez de lag genérico atribuído a cálculo. A prova de aplicação exigida é, por caso, o registo de páginas tocadas, conjunto de trabalho, falhas do tampão quando a plataforma as expuser e tempos em pelo menos 3 corridas, comparando disposição concentrada e espalhada com os mesmos bytes. Fonte: https://docs.kernel.org/admin-guide/mm/concepts.html e detalhe completo no relatório ciclo-115-clone1-tecnico.md.

## Ciclo 116 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: a marcação tricolor mantém o invariante de nenhuma aresta apontar de nó preto para nó branco enquanto o coletor corre ao mesmo tempo que o programa. A diferença observável esperada é varrimento repartido com invariante declarado e nenhum alcançável perdido, em vez de paragem completa imprevisível ou varrimento por partes que perde o que foi ligado a meio. A prova de aplicação exigida é, por caso, o registo de raízes, cores por fase, arestas criadas durante o varrimento com alvo tornado pelo menos cinzento, passagem final sem cinzentos e contagem de alcançáveis perdidos igual a 0, com tempos por parte e pausa máxima medida. Fonte: https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD496B.html e detalhe completo no relatório ciclo-116-clone1-tecnico.md.

## Ciclo 117 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: a estrutura de vetores guarda 1 vetor por campo e torna o acesso sequencial a 1 campo mais favorável à cache do que o vetor de estruturas, que intercala os campos de cada elemento. Diferença observável esperada: A diferença observável esperada é varrimento de 1 campo a tocar só os dados desse campo em sequência, com tempo medido menor, em vez de arrastar todos os campos de cada elemento para usar 1. Prova de aplicação exigida: A prova de aplicação exigida é, por varrimento, o registo de disposição, campos lidos, número de elementos e tempo medido nos 2 desenhos sobre os mesmos dados, com resultado idêntico nos 2 e custo no telemóvel e na PlayStation, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-core-xeon/2018/efficient-data-layout.html e detalhe completo no relatório ciclo-117-clone1-tecnico.md.

## Ciclo 118 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: a previsão de desvios usa o histórico de resultados para buscar e executar instruções antes de o resultado condicional ser conhecido, e o contador de 2 bits acerta frequentemente melhor do que o de 1 bit sem que contadores maiores melhorem necessariamente. Diferença observável esperada: ramo quente com caso frequente no caminho previsto e alternância removida ou separada, com tempo medido menor, em verificações de estado de bots, jogadores, moedas e habilidades com condição alternada. Prova de aplicação exigida: o registo do padrão de resultados, da frequência de cada caso e do tempo medido nos 2 desenhos sobre os mesmos dados, com resultado idêntico e custo no telemóvel e na PlayStation. Fonte: https://safari.ethz.ch/digitaltechnik/spring2019/lib/exe/fetch.php?media=jsmith.pdf e detalhe completo no relatório ciclo-118-clone1-tecnico.md.

## Ciclo 119 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: na anomalia de Belady, aumentar os quadros de página pode aumentar as faltas de página com substituição pela ordem de chegada, ao contrário do que se acreditava. Diferença observável esperada: aumento de limite aceite só com faltas medidas menores na mesma sequência de acessos, em memórias intermédias de modelos, sons, imagens e dados. Prova de aplicação exigida: o registo da política, da sequência de acessos de teste e das faltas medidas em pelo menos 2 tamanhos, com tempo medido no telemóvel e na PlayStation. Fonte: https://doi.org/10.1145/363011.363155 e detalhe completo no relatório ciclo-119-clone1-tecnico.md.

## Ciclo 120 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: na inversão de prioridade, trabalho urgente fica bloqueado por trabalho pouco urgente que detém o recurso e tarefas intermédias podem prolongar o bloqueio sem limite, por isso cada recurso partilhado declara dono possível, urgências e pior bloqueio. Diferença observável esperada: pior bloqueio do trabalho urgente medido e limitado com tarefas intermédias a correr, em dados partilhados, filas de trabalho e carregamentos. Prova de aplicação exigida: o registo de donos possíveis, urgências, duração das secções críticas e pior bloqueio medido com tarefas intermédias, com tempo medido no telemóvel e na PlayStation antes e depois. Fonte: https://cpen432.github.io/resources/P6-priority-inheritance-sha.pdf Referência: relatório ciclo-120-clone1-tecnico.md.

## Ciclo 121 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: no thrashing de Denning, quando a soma dos conjuntos de trabalho excede a memória disponível, o sistema passa o tempo a paginar e o desempenho colapsa em vez de degradar devagar, com aumento brusco da probabilidade de falta depois do número crítico de programas, por isso cada carga simultânea declara o conjunto de trabalho de cada parte ativa e a soma face ao limite. Diferença observável esperada: ponto de saturação conhecido e soma de conjuntos de trabalho abaixo do limite, em sistemas ativos ao mesmo tempo, bots, efeitos e carregamentos. Prova de aplicação exigida: o registo do conjunto de trabalho de cada parte ativa, da soma, do limite e do desempenho medido ao acrescentar partes 1 a 1 até à saturação, com tempo medido no telemóvel e na PlayStation antes e depois. Fonte: http://www.cs.uwaterloo.ca/~brecht/courses/702/Possible-Readings/vm-and-gc/thrashing-denning-afips-1968.pdf Referência: relatório ciclo-121-clone1-tecnico.md.

## Ciclo 122 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: nas falhas metaestáveis de Bronson e colegas, um gatilho mete o sistema num estado mau que persiste depois de o gatilho desaparecer, sustentado por amplificação de trabalho ou por perda de eficiência, com estado vulnerável acima de um limiar de carga, por isso cada falha persistente declara gatilho e efeito sustentador em separado. Diferença observável esperada: falha persistente com gatilho, sustentador, limiar vulnerável e recuperação declarados, em carregamentos, dados, filas de trabalho, novas tentativas de rede e bots. Prova de aplicação exigida: o registo do limiar vulnerável, da amplificação por falha e do empurrão de recuperação, com teste de gatilho breve seguido de remoção do gatilho e medição do tempo até recuperar, no telemóvel e na PlayStation. Fonte: https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf Referência: relatório ciclo-122-clone1-tecnico.md.

## Ciclo 123 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: na cauda à escala de Dean e Barroso, esperar por muitas respostas em paralelo transforma a latência rara de cada parte na latência comum do todo, com 63 por cento dos pedidos acima de 1 segundo quando 100 partes têm cada 1 percentil 99 de 1 segundo e com os últimos 5 por cento a responderem por metade da latência de percentil 99 no serviço medido, por isso cada espera em paralelo declara número de partes, probabilidade de parte lenta, percentis e prazo. Diferença observável esperada: espera com cauda calculada, prazo e resultado parcial declarados, em carregamentos, dados, modelos, sons e bots. Prova de aplicação exigida: o registo do número de partes, da latência típica e de percentil 99 de cada parte, da probabilidade calculada de pelo menos 1 parte lenta e dos percentis do todo com todas e com 95 por cento das partes, com tempo medido no telemóvel e na PlayStation antes e depois. Fonte: https://cseweb.ucsd.edu/classes/sp18/cse291-c/post/schedule/p74-dean.pdf Referência: relatório ciclo-123-clone1-tecnico.md.

## Ciclo 124 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Bug — Desempenho, lag e erros: na lei de escalabilidade universal de Gunther, a capacidade relativa é função racional com 2 parâmetros, contenção por serialização ou espera em fila e coerência por cópias inconsistentes de dados, tem máximo e além dele o débito regride, por isso cada sistema que escala declara capacidade por número de participantes, os 2 coeficientes ajustados e o número do máximo. Diferença observável esperada: limite de participantes justificado pelo máximo medido, em bots, jogadores, tarefas em paralelo e cópias de estado. Prova de aplicação exigida: o registo da capacidade medida em pelo menos 3 números de participantes, dos 2 coeficientes, do máximo calculado e da capacidade acima e abaixo dele, com tempo medido no telemóvel e na PlayStation antes e depois. Fonte: https://archive.org/stream/arxiv-0808.1431/0808.1431_djvu.txt Referência: relatório ciclo-124-clone1-tecnico.md.

## Ciclo 125 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Agente destinatário: Bug — Desempenho, lag e erros: no teorema CAP provado por Gilbert e Lynch, consistência, disponibilidade e tolerância a partições não podem ser garantidas as 3 ao mesmo tempo numa rede assíncrona que pode perder mensagens. Diferença observável esperada: A diferença observável esperada é comportamento durante falha de comunicação previsto e igual ao declarado, em vez de valores divergentes ou pedidos pendurados descobertos pelos jogadores. Prova de aplicação exigida: A prova de aplicação exigida é, por dado partilhado, o registo da garantia que cede, do comportamento durante a partição e da reconciliação, com teste de mensagens perdidas e atrasadas e contagem de leituras desatualizadas, de pedidos sem resposta e de cópias reconciliadas, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: https://doi.org/10.1145%2F564585.564601 Referência: relatório ciclo-125-clone1-tecnico.md.

## Ciclo 126 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Agente destinatário: Bug — Desempenho, lag e erros: na impossibilidade de Fischer, Lynch e Paterson, nenhum protocolo de consenso completamente assíncrono tolera sequer 1 processo que morre sem aviso, mesmo com mensagens fiáveis. Diferença observável esperada: A diferença observável esperada é espera limitada e decisão por omissão declarada quando um processo não responde, em vez de espera sem fim descoberta pelos jogadores. Prova de aplicação exigida: A prova de aplicação exigida é, por acordo, o registo do pressuposto de tempo, do limite de espera, da decisão por omissão e da contagem de acordos terminados, de esperas esgotadas e de decisões divergentes em teste com mensagens atrasadas e processo parado, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: Fonte primária com endereço completo, consultada em 2026-12-15: https://www.researchgate.net/publication/220431045_Impossibility_of_distributed_consensus_with_one_faulty_process Referência: relatório ciclo-126-clone1-tecnico.md.

## Ciclo 127 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Agente destinatário: Bug — Desempenho, lag e erros: no roubo de trabalho de Blumofe e Leiserson, processadores sem trabalho roubam fios de outros processadores e o tempo esperado em P processadores é o tempo serial a dividir por P mais termo da ordem do tempo com processadores infinitos. Diferença observável esperada: A diferença observável esperada é tempo que desce com processadores até ao limite do caminho crítico e depois estabiliza com causa declarada, em vez de paralelização que não acelera e ninguém sabe porquê. Prova de aplicação exigida: A prova de aplicação exigida é, por computação paralela, o registo do trabalho total, do caminho crítico, do tempo medido com números diferentes de trabalhadores, do espaço usado e dos roubos e sincronizações contados, no telemóvel e na PlayStation, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: Fonte primária com endereço completo, consultada em 2026-12-15: https://www.cs.utexas.edu/~venkatar/sys_perf_analysis/ws_theory.pdf Referência: relatório ciclo-127-clone1-tecnico.md.
