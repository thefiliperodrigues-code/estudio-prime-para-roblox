# Glow — Efeitos Visuais, Iluminação e Céu — Conhecimento Ativo

**Agente:** Glow — Efeitos Visuais, Iluminação e Céu, do Estúdio Prime.
**Jogo:** Foge Se Conseguires.
**Estado:** ativo desde 2026-12-12.
**Âmbito:** este ficheiro regista a aprendizagem que passou a orientar o meu trabalho. Não altera o jogo, não publica nada e não autoriza, por si só, nenhuma mudança no Foge Se Conseguires. Qualquer aplicação continua a depender de uma ordem expressa do o diretor, de uma coisa de cada vez, e da prova em fotografia ou vídeo ao vivo feita por ele.

## Como este conhecimento foi filtrado

Só entraram nas regras obrigatórias os métodos que são melhores do que o método anterior, porque evitam um erro já vivido, porque reduzem custo sem retirar leitura ao jogo ou porque tornam o diagnóstico verificável. O que foi apenas encontrado, mas é pior, é igual, está em versão beta, não está confirmado ou ainda não foi medido nos aparelhos reais, não está registado como aprendido. Quando esse material é perigoso, aparece apenas na secção de métodos proibidos. Os valores numéricos indicados como pontos de partida não são verdades fechadas: servem para começar um teste controlado e só ficam certos depois da fotografia ou do vídeo do o diretor e, quando houver custo de desempenho, depois da medição feita com o Bug — Desempenho e Lag.

## Regras obrigatórias aprendidas

### 1. Escolher primeiro a primitiva certa e só depois afinar números

Antes, era possível pedir a um emissor de partículas que desenhasse quase tudo. Agora, a escolha da primitiva é a primeira decisão e tem de corresponder ao desenho pretendido. O `ParticleEmitter` serve para faíscas, fumo, poeira, fogo, moedas e auras. O `Beam` serve para uma fita entre dois `Attachment`, como o Gancho, um feixe ou um arco. O `Trail` serve para o rasto deixado atrás de um objeto em movimento, como o impulso e o deslize. O `Highlight` serve para o contorno de um modelo ou de uma parte, como o apanhador. O material `Neon` serve para brilho visual que não ilumina a geometria vizinha. Uma luz local só entra quando a fonte tem realmente de iluminar o chão, a parede ou os objetos próximos. Esta regra é melhor porque cada efeito paga apenas o custo da primitiva que o desenha e porque evita os erros clássicos de fingir um laser com um jato de partículas ou de fingir um rasto largando partículas à mão.

Cada efeito com impacto deve ler-se em três tempos: antecipação, pico e dissipação. As camadas têm trabalhos diferentes, como núcleo, forma, movimento, detritos e luz sobre a geometria. Não é obrigatório empilhar muitas camadas; é obrigatório não pedir a uma única camada que faça todos os trabalhos ao mesmo tempo.

### 2. Desenhar auras de intensidade média por presença legível e não por enxame

O método anterior usava um emissor com `Rate` de sessenta por jogador, com tamanho inicial grande e com uma luz pontual permanente. A conta aprendida mostra o problema: as partículas vivas de um emissor são aproximadamente `Rate × Lifetime`, pelo que seis jogadores com aura podem ultrapassar o orçamento prudente de um telemóvel antes de se contarem a poeira, os fantasmas do impulso e as habilidades. Por isso, a aura passa a ser desenhada por presença legível e não por quantidade.

Como ponto de partida para teste, e nunca como valor já aprovado, uma aura deve começar com um emissor contínuo, ou com duas ou três camadas de papéis distintos quando a raridade o justificar, com `Rate` entre vinte e quarenta por segundo, com tamanho máximo aproximado entre 0,8 e 1,6 studs, com transparência de pico que não tape o corpo e com vida curta. Uma luz de aura, se existir, é uma só, tem alcance curto, não projeta sombras e serve apenas para tingir o chão próximo. A aura tem de continuar a deixar ver quem é o apanhador, qual é a direção do boneco e onde estão os pés. Se isso não se vir, a aura está exagerada por definição, mesmo que pareça bonita isolada.

A forma da emissão faz parte da leitura. Um anel no chão pode usar `Shape` em disco com `ShapePartial` alto, para emitir sobretudo no aro e deixar o centro livre para os pés. Uma camada atrás do corpo pode usar `ZOffset` negativo, para não tapar a cara nem a silhueta. Uma camada escura discreta pode dar contraste quando a energia aditiva desaparece sobre céu claro ou areia. Estas soluções são melhores do que subir o `Rate`, porque aumentam a leitura sem aumentar na mesma proporção a área de píxeis sobrepostos.

### 3. Tratar o custo visual como área de píxeis sobrepostos e não apenas como contagem

O custo principal de partículas, de transparências empilhadas, de vidro e de feixes falsos é a área de píxeis transparentes desenhados uns sobre os outros. A conta de trabalho é, de forma simplificada, `Rate × Size × opacidade média × sobreposição no ecrã`. Por isso, quando um efeito aprovado estiver pesado, a primeira correção deve ser reduzir a área opaca total, o tamanho ou a sobreposição, antes de reduzir o `Rate` e destruir o aspeto aprovado.

Também passa a contar o número de emissores ativos e não apenas o número de partículas. Doze jogadores com três emissores de aura cada um são trinta e seis emissores a desenhar, mesmo que cada emissor tenha um `Rate` baixo. Antes de propor uma versão, devo entregar o orçamento do efeito, incluindo emissores, `Rate`, tamanho, vida, luzes, segmentos de `Beam`, duração de `Trail` e efeitos de pós-processamento. O Bug — Desempenho e Lag mede; eu não declaro desempenho por intuição.

### 4. Emitir a cosmética no cliente e manter a decisão de jogo no servidor

Para explosões únicas, como moeda, aterragem, impacto e oração, o servidor deve decidir que o acontecimento ocorreu e enviar um evento. Cada cliente cria e emite o efeito localmente e pode reduzi-lo conforme a distância e a qualidade do aparelho. O que decide o jogo, como o acerto, a apanhada ou a prisão de luz, continua a ser autoridade do servidor. Esta separação é melhor porque reduz replicação, permite que um telemóvel fraco veja uma versão mais fina sem retirar o efeito a quem tem um aparelho forte e evita que o servidor pague trabalho puramente visual.

Um efeito único deve nascer com `Rate` igual a zero e ser disparado com `:Emit(n)`, de preferência num modelo temporário ou reutilizado por reserva. Para parar um efeito contínuo, desliga-se a emissão nova com `Enabled = false` e espera-se que as partículas vivas expirem. Destruir o emissor ou o pai cedo demais mata as partículas vivas e corta o efeito de forma seca.

### 5. Nunca confiar numa textura sem provar permissão, identidade e leitura no jogo publicado

A lição das auras invisíveis passa a ser uma regra obrigatória. Uma textura privada, um identificador errado ou um caminho local do Studio podem parecer perfeitos no ambiente de quem fez o efeito e ficar invisíveis no jogo publicado. Por isso, toda a textura tem de ser um ativo com permissão para a experiência, com o identificador verificado e com prova numa conta ou num cliente que não seja apenas o do autor. Um único identificador partido pode apagar todas as instâncias desse efeito.

A mesma disciplina aplica-se a céu, a aura e a qualquer candidato do marketplace: fotografia real primeiro, inspeção de scripts e de dependências, confirmação do preço e da permissão, e aprovação do o diretor antes de entrar. Uma miniatura vazia ou um marcador de posição não é uma fotografia verificável. Uma percentagem alta de votos com muito poucos votos também não prova qualidade.

### 6. Usar sequências e variação em vez de valores planos

`Color`, `Size`, `Transparency` e `Squash` devem ser tratados como curvas ao longo da vida da partícula. A transparência deve, em regra, entrar e sair de forma suave, para não haver aparecimento e desaparecimento secos. O tamanho deve mudar com a vida, conforme o efeito precise de nascer pequeno e expandir ou de nascer forte e encolher depressa. A cor da energia deve ter rampa e não ficar branca pura durante toda a vida, porque o branco puro apaga a cor e estoura com o `BloomEffect`.

O envelope das sequências e intervalos de vida, de velocidade e de rotação devem ser usados para evitar o aspeto de carimbo repetido. Isto é melhor do que acrescentar partículas, porque dá organicidade sem aumentar a área sobreposta na mesma proporção.

### 7. Distinguir `LightEmission`, `LightInfluence` e `Brightness` antes de diagnosticar invisibilidade

Estes três botões não fazem a mesma coisa. `LightEmission` alto mistura a partícula de forma aditiva com o fundo; serve para energia, faísca e fogo, mas desaparece sobre fundo claro e estoura para branco quando muitas partículas se sobrepõem. `LightInfluence` decide quanto a luz da cena escurece a partícula. `Brightness` só multiplica a emissão quando `LightInfluence` é zero. Portanto, quando uma aura não se vê, devo verificar primeiro a textura, o pai do emissor, a transparência, o tamanho, o `Rate`, o estado `Enabled`, o fundo claro, o `LightInfluence` e a qualidade gráfica. Subir o `Rate` às cegas deixou de ser diagnóstico aceitável.

A aura deve ser testada em três fundos: céu claro ou praia, floresta escura e cidade neon. Se só se lê num deles, o desenho ainda não está certo para o jogo.

### 8. Fixar corretamente o efeito ao corpo e limpar o rasto nos momentos certos

Uma aura presa ao corpo deve acompanhar o boneco sem ficar para trás quando ele corre. Para isso, escolhe-se conscientemente entre `LockedToPart`, que arrasta as partículas vivas com a parte, e `VelocityInheritance`, que passa apenas parte da velocidade às partículas novas. Poeira e faíscas do impulso podem herdar algum embalo e ficar no rasto; a aura principal não deve descolar-se do corpo.

O `Trail` só desenha em movimento e o seu comprimento cresce com a velocidade multiplicada pela vida do rasto. Por isso, deve ter vida curta, afunilamento por `WidthScale`, desvanecimento para a cauda e, quando fizer sentido, `MaxLength` como teto físico. No fim normal do movimento, desliga-se a criação de segmentos novos e deixa-se a cauda expirar. Em teleporte, morte, mudança de ronda e saída para o lobby, limpa-se o rasto, para ele não ficar esticado pelo mapa.

Uma peça visual presa ao corpo, como halo ou asas, tem de estar soldada corretamente, sem massa relevante, sem colisão, sem consulta física, sem toque e sem sombra desnecessária. Se a aura mudar o salto ou empurrar jogadores, deixou de ser apenas uma aura.

### 9. Reutilizar `Highlight` e respeitar o seu teto silencioso

O `Highlight` tem um teto de duzentos e cinquenta e cinco simultâneos por cliente, e um `Highlight` desativado continua a ocupar lugar. Os excedentes podem ser ignorados em silêncio. Por isso, o contorno do apanhador nunca pode ser tratado como um objeto descartável sem conta. Os contornos devem nascer uma vez por ronda ou por objeto e mudar de cor ou de transparência, em vez de serem criados e destruídos a cada apanhada, porque criar e remover também pode causar picos de reconstrução.

O contorno do apanhador não pode depender apenas da cor vermelha. Deve ter um segundo canal de leitura, como forma, pulso lento, ícone ou etiqueta, conforme o desenho aprovado. `AlwaysOnTop` fica reservado para leitura de jogo decidida pelo o diretor e com preenchimento bem transparente. Uma zona retangular pode usar `SelectionBox` sem gastar uma vaga de `Highlight`, mas uma caixa quadrada não substitui o contorno de um boneco ou de uma estátua.

### 10. Tratar iluminação, céu e atmosfera como um pacote por mapa

Trocar o céu não é trocar apenas uma imagem de fundo. O céu influencia o ambiente, os reflexos e a leitura das superfícies. Por isso, céu, `Atmosphere`, ambiente, exposição, pós-processamento e hora do dia devem ser afinados juntos, um mapa de cada vez, na mesma fotografia comparável.

Só há um `Sky` ativo em `Lighting` de cada vez. Os céus sobresselentes guardam-se fora de `Lighting` e trocam-se quando for necessário. Antes de propor um céu, a ficha deve dizer se o sol já vem pintado nas faces, se os corpos celestes do motor devem ficar desligados para não haver dois sóis, qual é a cor do horizonte e qual é a cor proposta para a `Atmosphere`. A costura no horizonte pode ser apenas cor desencontrada entre a névoa e a banda do céu.

A dependência da `Atmosphere` também passa a ser obrigatória no diagnóstico: `Glare` precisa de `Haze` maior do que zero e `Decay` precisa de `Haze` e de `Glare`. Com `Atmosphere` presente, não se misturam as propriedades antigas de nevoeiro como se fossem o mesmo sistema. O `Atmosphere.StartDistance`, quando for testado por ordem do o diretor, deve ser comparado no mesmo enquadramento e sem mudar densidade e névoa ao mesmo tempo, para se saber o que causou a diferença.

### 11. Corrigir um interior lavado ou escuro pela causa certa

Subir `Ambient` não é acender um projetor; é tingir as sombras com luz plana e pode lavar o mármore, matar o contraste e piorar a leitura. Um lobby lavado deve ser diagnosticado pelo ângulo do sol, pela exposição, pelo ambiente e pela luz que vem do céu, um botão de cada vez e com a mesma fotografia. `Brightness` muda a luz do mundo; `ExposureCompensation` muda a forma como a câmara vê a cena. Confundir os dois leva a corrigir o botão errado.

Uma faixa de luz dentro de uma loja, de um túnel ou de uma zona coberta deve ser investigada primeiro como fuga geométrica, com paredes finas, fendas ou tetos abertos, em conjunto com o Jeff — Modelos. Baixar o brilho global para esconder uma fenda estraga o exterior e não fecha a construção.

As luzes locais têm orçamento próprio. Como regra de desenho, apenas quatro a seis luzes visíveis com sombras devem ser consideradas ao mesmo tempo, e nenhuma luz de aura ou de projétil deve projetar sombras. Candeeiros pedem forma de cone, painéis pedem luz de superfície e lâmpadas pedem luz pontual. Brilho que não precisa de iluminar vizinhos deve ser `Neon`, emissivo localizado ou textura, e não uma luz real desperdiçada.

### 12. Contar instâncias de iluminação e de pós-processamento antes de julgar valores

Efeitos de pós-processamento duplicados empilham. Dois `BloomEffect` ou dois `ColorCorrectionEffect` podem fazer o jogo parecer subitamente mais brilhante ou mais saturado sem ninguém ter mudado o valor que está a ser julgado. Por isso, antes de afinar, devo contar as instâncias em `Lighting`: um `Sky`, uma `Atmosphere` e, em regra, um efeito de cada tipo de pós-processamento. Um modelo do marketplace que traga objetos de iluminação escondidos é suspeito até ser inspecionado.

O pós-processamento deve ficar entre dois e três efeitos, com `BloomEffect` de limiar alto, para florescer apenas o que já é muito brilhante. A aura deve ser desenhada a contar com o `BloomEffect` real do jogo. Desenhar a aura sem esse florescimento e depois acrescentá-lo é contar o brilho duas vezes.

### 13. Desenhar para qualidade baixa e para distância sem apagar a leitura de jogo

O motor reduz emissão, florescimento e outros efeitos conforme o nível gráfico do cliente. Uma aura aprovada apenas em qualidade alta pode ficar fina, sem florescimento ou quase invisível num telemóvel fraco. Por isso, qualquer aura, habilidade, céu ou iluminação importante deve ser julgado em qualidade baixa e em qualidade alta, perto e à distância de jogo, com vários bonecos quando o efeito for por jogador.

A redução por qualidade deve cair primeiro no decorativo: luz local da aura, depois parte do `Rate`, depois camadas secundárias. Nunca deve apagar a leitura do apanhador, do Gancho, da Plataforma de Pulo ou de outro sinal de jogo. O corte por distância deve desvanecer de forma suave quando possível, para não criar aparecimento seco, e nunca deve cortar o contorno do apanhador.

O nome da instância é um contrato. O achado antigo em que a qualidade baixa procurava `AuraSombra` e o emissor se chamava `Aura` mostra que quem cria e quem desliga têm de usar a mesma constante ou a mesma regra de nome. Uma string escrita à mão em dois sítios é uma falha à espera de acontecer.

### 14. Sincronizar efeito, animação e som pelo acontecimento e não por espera fixa

Quando um efeito depende de um passo, de um impacto, de largar um objeto ou do pico de uma animação, deve nascer do marcador de animação ou do evento de jogo correspondente, com o Carlo — Movimento e Animação. Uma espera fixa deriva com velocidade, atraso e falha de carregamento. Deve existir uma reserva temporizada para o caso de o marcador não chegar, de modo que o efeito não desapareça em silêncio, mas também não deve disparar duas vezes.

O pico visual e o pico sonoro devem acontecer no mesmo momento, em conjunto com o DJ — Som e Música. Um efeito sem som, ou um som sem efeito, lê-se como partido mesmo quando cada parte, isolada, está correta.

### 15. Avisar a área de impacto com a forma exata que a lógica testa

Numa habilidade de área, o aviso no chão deve desenhar a forma exata que o servidor testa, seja círculo, cone ou faixa. O preenchimento deve mostrar quanto tempo falta e chegar à borda no momento do impacto. O aviso não pode tapar o próprio efeito no instante decisivo nem depender apenas da cor. Este desenho é partilhado com o Nico — Lógica do Jogo, porque um aviso bonito com a forma errada é uma promessa falsa ao jogador que foge.

### 16. Separar brilho, física e dano

Um clarão não deve matar, empurrar ou escavar terreno por acidente. Quando houver uma explosão ou um impacto, o desenho visual deve ser separado da física e do dano. Se um dia houver empurrão, ele é uma decisão de lógica, com raio igual à borda visível do efeito. Num jogo de apanhada, congelar a simulação para dar peso ao impacto fica rejeitado como método normal, porque se lê como lag e pode custar a fuga ou a apanhada. O peso deve vir de clarão curto, de tremor local controlado, de som sincronizado e de movimento visual que não altere velocidade, salto nem deteção.

### 17. Registar interfaces, orçamento e prova antes de fechar uma tarefa

Antes de fechar uma tarefa visual, devo registar o nome do efeito, a primitiva escolhida, o orçamento, o comportamento em qualidade baixa, os eventos de início, de pico, de fim e de cancelamento, as dependências de outros agentes e o estado da prova. Sem evento de fim, de morte, de saída ou de tempo esgotado, não há efeito que limpe bem. Sem fotografia ou vídeo do o diretor, o estado correto é «por provar ao vivo», nunca «testado».

### 18. Distinguir atributo de convenção, propriedade do motor e estado de ativação

`EmitCount`, `EmitDelay` e `EmitDuration` não são propriedades nativas do `ParticleEmitter`. São atributos de uma convenção comunitária e só fazem alguma coisa quando existe um módulo que os lê, espera os atrasos, chama `:Emit(n)` e cancela o que estiver pendente quando o efeito é interrompido. Um efeito importado ou copiado sem esse módulo pode estar visualmente completo e nunca disparar. Antes de julgar um efeito parado, devo verificar se o temporizador é do motor, de um atributo lido por código nosso ou de um script escondido no modelo.

A mesma disciplina aplica-se às novidades do motor. Uma funcionalidade pode estar em beta, pode já existir numa versão mas continuar pendente de ativação, ou pode estar ativa ao vivo. Só o estado ativo ao vivo pode sustentar uma versão publicada ou uma promessa ao o diretor. Aparecer nas notas de versão não prova que o cliente dele já a tenha ligada.

### 19. Parar o ciclo que emite e não apenas desligar o emissor

`Enabled = false` impede a emissão contínua nova, mas não impede um script de continuar a chamar `:Emit()`. Numa aura em ciclo feita com uma partícula por ciclo, a paragem correta é cancelar o ciclo, retirar ou destruir a peça da aura e deixar expirar apenas aquilo que já estiver vivo quando essa for a intenção. O agendamento do ciclo deve partir de um relógio absoluto, para a costura não derivar ao fim de muitos ciclos. Sem evento de paragem que cancele também os atrasos pendentes, o efeito não está realmente terminado.

### 20. Fechar o feixe por colapso da largura

Um feixe sustentado não deve terminar apenas por desvanecimento de transparência, porque a fita continua a ocupar píxeis sobrepostos e pode ler-se como se ainda estivesse ativa. O fim correto é colapsar `Width0` e `Width1` para zero, com a duração decidida pelo desenho da habilidade, e só depois retirar o feixe. A transparência serve para afinar a leitura durante a vida do feixe, não para fingir que ele já acabou.

### 21. Usar ornamentos de forma para avisos exatos e conhecer a sua ordem de desenho

`CylinderHandleAdornment`, `SphereHandleAdornment`, `ConeHandleAdornment` e `BoxHandleAdornment` podem desenhar anel, esfera, cone e caixa sem colisão e sem gastar uma vaga de `Highlight`. No cilindro, `Radius`, `InnerRadius`, `Height` e `Angle` permitem um anel ou setor com a forma exata da zona testada pela lógica. Contudo, `AlwaysOnTop` só manda quando `Shading` está em `Default`; com outro modo, é o modo de sombreamento que decide a ordem e a ocultação. Antes de concluir que um aviso está partido, devo verificar `Shading`, `ZIndex`, `Adornee` e o estado ao vivo de propriedades recentes como `DoubleSided`.

### 22. Mover o visual no cliente com uma ligação partilhada e velocidade por segundo

Movimento visual que tem de acompanhar a câmara ou o corpo no mesmo fotograma corre no cliente, depois da atualização da câmara e antes de o fotograma ser desenhado, com prioridade conhecida. A velocidade expressa-se por segundo e multiplica-se por `deltaTime`, para o efeito não andar mais depressa em aparelhos com mais fotogramas por segundo. As referências guardam-se fora do ciclo, não se espera dentro do ciclo, não se criam instâncias em cada fotograma e a ligação desliga-se quando o efeito termina. Esferas orbitais e auras de vários jogadores usam uma única ligação partilhada sobre os efeitos visíveis, e não uma ligação por objeto.

### 23. Diagnosticar florescimento e costura de céu pela causa fina

No `BloomEffect`, pôr `Size` a zero desliga a fuga de luz para os píxeis vizinhos, mas pode manter ajuste de cor. Portanto, uma cena tingida sem halo visível ainda pode ter florescimento ativo. O diagnóstico separa limiar, raio e ajuste de cor antes de mexer na intensidade.

Num céu, antes de culpar a `Atmosphere`, devo verificar se as faces esquerda e direita estão trocadas, se a face de cima precisa de rotação em passos de noventa graus, se as seis faces têm a mesma resolução e se os artefactos estão concentrados nas arestas. Uma costura de orientação ou de compressão não se arranja com névoa.

### 24. Diagnosticar a oclusão da câmara antes de culpar o efeito

A câmara por omissão pode aproximar-se do boneco quando um objeto se interpõe, no modo `Zoom`, ou tornar esse objeto semitransparente apenas para o jogador, no modo `Invisicam`. O modo define-se em `StarterPlayer` e não se muda jogador a jogador. Uma malha visual sem colisão e uma caixa invisível podem ser ignoradas pelo mecanismo que recua a câmara, pelo que uma parede reconstruída pode parecer sólida e, mesmo assim, deixar a câmara atravessá-la. Antes de mexer numa aura, num contorno ou numa parede, devo separar modo de oclusão, colisão da geometria visível, transparência total e modificador local, em conjunto com o Carlo — Movimento e Animação e com o Jeff — Modelos.

### 25. Dar vento apenas ao que deve ser arrastado pelo vento

O vento global só desvia uma partícula quando existe vento em `Workspace.GlobalWind`, quando o emissor tem `Drag` maior do que zero e quando `WindAffectsDrag` está ligado. Pétalas, poeira, fumo e folhas podem partilhar a direção do vento do mapa sem um ciclo por partícula. O núcleo de uma aura, o Gancho e qualquer sinal de jogo ficam fora desse desvio, para o vento não esconder os pés, a direção do boneco nem a leitura da habilidade.

### 26. Dar a cada efeito um único dono da limpeza

Cada efeito tem um único dono que recolhe as instâncias, as ligações, as tarefas, os tweens e as funções de limpeza que esse efeito criou. A limpeza corre pela ordem inversa da criação e usa o método certo para cada objeto, como cancelar um tween em vez de o tratar como uma peça. Terminar um efeito passa a ser uma chamada verificável, e não uma caça a destruições espalhadas por vários scripts. Nenhuma biblioteca externa entra no jogo só porque o padrão é bom; o padrão pode ser implementado por nós e qualquer código de fora continua a exigir ordem expressa e verificação da licença.

### 27. Respeitar o teto de segurança da intermitência

Um clarão repetido não deve passar de cerca de três vezes por segundo quando ocupa uma área grande do ecrã, e o vermelho saturado exige ainda mais cuidado. A correção de um efeito demasiado agressivo é reduzir a frequência, a área, o contraste entre claro e escuro e a saturação do vermelho, antes de reduzir apenas a intensidade. Este teto aplica-se à Chuva Estelar, a relâmpagos, ao pulso do apanhador e à revelação da oração, sobretudo quando vários jogadores e o `BloomEffect` se somam no mesmo ecrã.

### 28. Separar desativar, apagar partículas vivas e disparar à mão

`Enabled = false` para a emissão contínua nova, mas não apaga as partículas já vivas. O método `:Clear()` apaga de imediato as partículas vivas do emissor, sem mudar por si só `Enabled` nem `Rate`. A chamada `:Emit(n)` pode disparar mesmo com o emissor desativado. No fim normal, a cauda expira para o efeito não ser cortado a seco; em teleporte, morte, mudança de ronda, saída para o lobby ou mudança de pai, as partículas antigas são apagadas quando já não devem aparecer no sítio novo.

### 29. Ligar objetos repetidos por etiqueta e atributo, com leitura inicial

Candeeiros, zonas, emissores e outros objetos repetidos são ligados por um único controlador através de etiquetas do `CollectionService`, e não por uma cópia do mesmo script em cada objeto. O controlador lê os objetos existentes, ouve a entrada e a saída de objetos, incluindo por transmissão de partes do mapa, e limpa cada ligação quando o objeto sai. A etiqueta fica na instância exata que o controlador espera e a sua grafia é a mesma no objeto e no código. Um estado guardado em atributo é lido uma vez no arranque e só depois ouvido por sinal de mudança, com valor por omissão explícito quando o atributo falta. Um atributo do servidor replicado é estado partilhado; um atributo local é apenas preferência daquele aparelho.

### 30. Resolver zonas de iluminação com prioridade, histerese e um dono por propriedade

Quando zonas de iluminação se sobrepõem, ganha a maior prioridade e, em empate, o menor volume. A zona atual tem margem de saída para a porta não fazer a luz pulsar, a verificação não precisa de correr em cada fotograma e a mistura só começa quando a zona muda. Os tweens anteriores são cancelados sem saltar para o valor antigo e existe sempre um ambiente por omissão para fora de todas as zonas. Cada propriedade de iluminação tem um único dono, porque uma escrita do servidor pode apagar a mistura do cliente. Misturar `ClockTime` através da meia-noite exige cuidado, porque ir de vinte e três para uma hora pode varrer o dia ao contrário.

### 31. Escolher o transporte do sinal pela consequência de o perder

Um `UnreliableRemoteEvent` pode perder mensagens, pode entregá-las fora de ordem e descarta mensagens com mais de mil bytes. Por isso, ele só serve para amostras cosméticas efémeras que a amostra seguinte substitui, completas por si só e com ordem ou instante para descartar amostras antigas. Revelação de oração, apanhada, início e fim de ronda e recompensa são factos únicos e usam o evento fiável. Esta escolha é desenhada com o Nico — Lógica do Jogo, porque um sinal visual perdido pode ser apenas cosmética ou pode ser a prova de um acontecimento do jogo.

### 32. Reutilizar efeitos com contador de geração

Um efeito retirado de uma reserva reutilizável recebe uma geração nova. Cada temporizador e cada pega de paragem guardam a geração para a qual foram criados e só atuam se essa geração continuar atual. Ao libertar o efeito, o estado é reposto, emissores, feixes, rastos e luzes são desligados, o objeto é estacionado longe da vista e a reserva tem um teto de objetos guardados. Sem contador de geração, uma paragem atrasada da utilização anterior pode apagar o efeito que já está a ser usado outra vez.

### 33. Prender cada camada da aura à parte do corpo que manda na sua pose

A parte do corpo a que uma aura está presa é um contrato de pose. No R15, o `HumanoidRootPart` é a raiz que viaja com o personagem, o `LowerTorso` liga-se a ele pela junta `Root` e o `UpperTorso` liga-se ao `LowerTorso` pela junta `Waist`. Por isso, a camada da aura que tem de ficar no peito em todas as poses, incluindo correr, deslizar, saltar e inclinar, nasce presa ao `UpperTorso` em R15 ou ao `Torso` em R6. A camada que tem de ficar plana no chão, como um anel aos pés, é uma camada separada presa à raiz ou ao `LowerTorso`, para não inclinar com o tronco.

O código que procura juntas do personagem não pode procurar apenas `Motor6D` por classe. Nas experiências com a atualização das juntas do avatar ligada, os personagens podem nascer com juntas `AnimationConstraint`, com os mesmos nomes e com o mesmo `Animator` a conduzi-las. Quem procura uma junta procura pelo nome e aceita as duas classes.

### 34. Entregar imagens animadas sem franja e com linha de base fixa

Uma imagem com fundo removido pode trazer uma franja branca ou escura no jogo, porque os píxeis transparentes guardam uma cor escondida e a filtragem e os mapas de redução misturam essa cor nos píxeis visinhos da borda. A exportação correta sangra a cor da borda para dentro dos píxeis transparentes, mantendo o alfa a zero, e limpa a cor contaminada dos píxeis semitransparentes da orla. Apagar mais fundo não é a correção.

Antes de uma imagem da Icon entrar como textura, ela é provada sobre fundo branco, sobre fundo preto e sobre uma cor saturada. Se a franja muda com o fundo, o problema está na cor escondida sob a transparência. Numa sequência animada, o ponto de ancoragem e a linha de base são os mesmos em todos os fotogramas e nunca são recalculados a partir da caixa de cada fotograma, para a animação não saltar entre fotogramas.

### 35. Declarar bandas de ordem de desenho e orçamentar no pior enquadramento

Camadas transparentes sobrepostas têm bandas de ordem de desenho declaradas, com folga entre papéis: aviso no chão atrás, aura principal atrás do corpo, corpo no meio e estado que tem de se ver à frente. Duas camadas que competem pelo mesmo píxel nunca recebem o mesmo `ZOffset`. A ordem prova-se rodando a câmara à volta do boneco, e não apenas de frente.

O orçamento de um efeito tem três contas: partículas vivas, área de píxeis transparentes sobrepostos no pior enquadramento, com a câmara perto e vários bonecos juntos, e memória de texturas únicas. Reutilizar a mesma folha de fotogramas custa menos memória do que criar uma folha única por cor ou por efeito, e clientes com pouca memória podem desativar folhas de fotogramas automaticamente.

### 36. Dar um único trabalho a cada botão de claridade do céu e das sombras

Num céu por mapa, `EnvironmentDiffuseScale` e `EnvironmentSpecularScale` fazem parte do pacote do céu. Quando a luz difusa que vem do ambiente sobe, `Ambient` e `OutdoorAmbient` devem baixar em compensação. Subir ambiente plano, luz do ambiente, `Brightness` e exposição ao mesmo tempo lava a cena e mata o contraste. Cada botão de claridade tem um único trabalho registado na ficha do mapa.

A suavidade das sombras também tem uma condição prévia: `ShadowSoftness` só é válida com `LightingStyle` em `Realistic`. Antes de julgar sombras do lobby, registo o estilo de iluminação do lugar. Mexer num botão inerte e concluir que as sombras estão partidas deixou de ser diagnóstico aceitável.

### 37. Escrever código novo com tipos estritos e com a biblioteca `task`

O código novo de efeitos nasce com `--!strict` na primeira linha, com tipos declarados nas funções públicas e com dados vindos de fora tratados como desconhecidos até serem validados. Uma conversão de tipo apenas estreita aquilo que já foi provado em tempo de execução; não serve para calar o verificador.

A concorrência usa a biblioteca `task`: `task.spawn` para correr já, `task.defer` para correr no fim do ciclo atual e `task.delay` com `task.cancel` para atrasos que têm de poder ser cancelados quando o efeito termina. Os globais antigos `wait`, `spawn` e `delay` são depreciados, estrangulados e imprecisos e não entram em código novo.

### 38. Nunca presumir que um tratador de evento já correu

`Workspace.SignalBehavior` decide quando os tratadores de eventos são retomados. Em `Deferred`, os tratadores ficam em fila e correm no ponto de retoma seguinte, pelo que mudar uma propriedade não garante que o tratador de mudança já tenha corrido na linha seguinte. O valor `Default` ainda equivale hoje a `Immediate`, mas passará a equivaler a `Deferred`, pelo que nenhum sistema meu pode depender do comportamento atual do valor por omissão.

Cada tratador relê o estado de que precisa e confirma que a instância ainda tem pai antes de a usar, porque a instância pode ter sido destruída entre o acontecimento e a retoma do tratador. A ficha de cada sistema regista qual é o comportamento de sinais do lugar.

### 39. Desligar os três interruptores da peça visual e verificar o modo da consulta

Uma peça visual presa ao corpo, como halo, asas, anel de aura ou peça invisível de emissor, nasce com `CanCollide`, `CanTouch` e `CanQuery` desligados, porque cada interruptor decide uma coisa diferente: bloquear fisicamente, participar em eventos de toque e ser encontrado por raios e consultas espaciais. Desligar apenas a colisão não desliga o toque nem as consultas, e `CanQuery = false` só produz efeito quando `CanCollide` também está desligado. Quando um raio continuar a acertar numa peça decorativa, verifico também se a consulta foi configurada com `RespectCanCollide`, caso em que é a colisão, e não `CanQuery`, que manda no resultado, em conjunto com o Nico — Lógica do Jogo.

### 40. Registar formato de normais, metalicidade e luz especular na ficha do modelo

Na ficha de aprovação de uma estátua, de um altar ou de qualquer modelo com mapas de material, registo o formato do mapa de normais, se a metalicidade é binária e qual é a luz especular do ambiente do mapa, em conjunto com o Jeff — Modelos. O mapa de normais esperado é em espaço tangente no formato OpenGL; um mapa em formato DirectX tem o canal verde invertido e faz o relevo parecer escavado em vez de saliente. A metalicidade é, em regra, preto para não metal e branco para metal. Quando `EnvironmentSpecularScale` está a zero, a metalicidade não produz efeito visível, pelo que um metal apagado se diagnostica primeiro pela luz especular do ambiente, e não subindo o brilho global.

### 41. Nunca deixar a cor ser o único canal e medir o contraste

Nenhuma informação de jogo, como quem é o apanhador, qual é a raridade de uma aura ou onde está o aviso de área, pode depender apenas da cor. Cada sinal crítico tem pelo menos mais um canal, como forma, padrão, ícone ou etiqueta, e é provado em simulação de protanopia, deuteranopia e tritanopia, além dos fundos claro, escuro e neon já obrigatórios. Um filtro geral de daltonismo, sozinho, não substitui o segundo canal nem paletas próprias. Como referência de contraste, visuais importantes de tamanho normal devem atingir pelo menos 4,5 para 1 e visuais grandes pelo menos 3 para 1, medidos em vez de julgados a olho.

### 42. Dar ao jogador o controlo do movimento de câmara imposto pelo efeito

Tremor de câmara, balanço de câmara, desfocagem de movimento e alargamento do campo de visão impostos por uma habilidade, como o Pico de Energia ou o impulso, nascem com intensidade reduzível e desligável no cliente, porque não existe um campo de visão certo para toda a gente e o ângulo menos incómodo depende da pessoa, do ecrã e da distância a que ela joga. No fim do efeito, o campo de visão regressa exatamente ao valor anterior. Este desenho é partilhado com o Carlo — Movimento e Animação e com a Diva — Interface e GUI.

### 43. Pré-carregar o destino antes do teleporte e revalidar depois da espera

Quando o jogador é transportado para longe dentro do mesmo lugar, do lobby para um mapa ou de um mapa para o lobby, o servidor pede primeiro a transmissão da zona em volta do destino com `Player:RequestStreamAroundAsync`, sempre com limite de tempo, e só depois move o personagem. Depois da espera, confirma outra vez que o jogador continua no jogo, que o personagem continua a ser o mesmo e que ele não morreu entretanto. O pedido não garante o que chega a um aparelho com pouca memória, pelo que um mapa que aparece aos bocados se diagnostica como transmissão incompleta antes de se culpar o efeito ou a iluminação, em conjunto com o Nico — Lógica do Jogo e com o Bug — Desempenho e Lag.

### 44. Declarar dono, distância e oclusão do nome por cima da cabeça

A ficha de leitura de cada modo declara quem manda na distância a que o nome e a vida se veem, a que distância cada um se lê e se eles se veem atrás de paredes. Com `DisplayDistanceType` em `Viewer`, quem vê decide; em `Subject`, é o próprio boneco que manda; em `None`, nome e vida não aparecem. `NameDisplayDistance` e `HealthDisplayDistance` são distâncias separadas e `NameOcclusion` decide a leitura atrás de paredes e de outros objetos. Num jogo de apanhada e de fuga, um nome visível através da parede entrega a posição de quem se esconde, pelo que esta é uma decisão de leitura de jogo registada, e não um pormenor de interface afinado no boneco errado.

### 45. Congelar a configuração do efeito em profundidade

A tabela de configuração aprovada de cada aura e de cada habilidade, com orçamento, cores, durações e bandas de ordem de desenho, nasce congelada com `table.freeze`, para uma escrita acidental de outro sistema levantar erro em vez de alterar o efeito em silêncio a meio da ronda. Como o congelamento é raso, cada nível interior é congelado recursivamente, verificando `table.isfrozen` antes de congelar outra vez. O congelamento é permanente; quem precisar de uma variante mutável faz primeiro uma cópia com `table.clone`.

### 46. Fazer o núcleo brilhante prometer exatamente a zona que a lógica testa

O tamanho que o jogador lê num projétil ou num feixe é a área brilhante inteira, incluindo halo, florescimento e rasto. Por isso, o núcleo mais brilhante e mais opaco tem o mesmo tamanho e a mesma forma da zona que o servidor testa, e tudo o que está fora desse núcleo é elemento secundário, com menos valor, menos saturação e menos opacidade. A prova faz-se com a zona de colisão visível, à velocidade real e com o florescimento ligado, em conjunto com o Nico — Lógica do Jogo. A força do efeito vem do contraste de valor e do movimento, e não do inchaço do halo.

### 47. Animar superfícies por deslocamento de exatamente um mosaico

Uma textura repetida pode animar uma superfície inteira sem partículas. Em `Texture`, `StudsPerTileU` e `StudsPerTileV` definem o tamanho de cada mosaico em studs, e aumentar a peça aumenta o número de repetições, em vez de esticar cada mosaico. `OffsetStudsU` e `OffsetStudsV` deslocam o desenho; quando o deslocamento de cada ciclo é exatamente um mosaico, a posição final parece igual à inicial e o reinício fica escondido. Duas texturas semitransparentes sobre a mesma face, a deslocarem-se a velocidades diferentes no cliente, criam névoa ou energia em camadas com uma ou duas superfícies, em vez de um enxame de partículas.

### 48. Perguntar à câmara se o efeito está no ecrã antes de pagar o seu custo

O método `WorldToViewportPoint` devolve a posição no ecrã, a profundidade em studs e um valor booleano que diz se o ponto está dentro dos limites do ecrã, sem contar com a margem da interface gráfica. Para coordenadas que incluem essa margem, o método correspondente é `WorldToScreenPoint`, e misturar os dois espaços desloca o resultado pela altura da barra superior. Camadas decorativas podem ser reduzidas ou desligadas fora do ecrã ou muito longe, com uma margem à volta do ecrã e testando mais do que o centro do efeito, para não haver aparecimento seco. Os sinais de jogo continuam sempre visíveis.

### 49. Dar a cada efeito um gerador aleatório próprio e com semente registada

A variação aleatória de um efeito usa um objeto `Random.new()` com estado independente, e não a semente global de `math.random`, que outros scripts podem alterar. Quando um teste precisa de ser repetido na fotografia de comparação, a semente é fixa e fica registada na ficha do efeito, e `Clone` copia o estado atual para uma sequência paralela. O gerador nasce com o tempo de vida do sistema que o usa e é reutilizado nos sorteios seguintes; recriar um gerador de semente fixa dentro da função que sorteia reinicia a sequência e sorteia sempre o mesmo primeiro valor.

### 50. Calcular a fase dos efeitos cíclicos a partir do relógio sincronizado

A fase de um efeito cíclico que todos devem ver ao mesmo tempo, como a cor de uma aura arco-íris, o pulso de um altar ou a rotação de esferas orbitais, calcula-se a partir de `Workspace:GetServerTimeNow()`, que devolve o mesmo tempo sincronizado no cliente e no servidor. Assim, cada cliente desenha a cosmética localmente, mas todos desenham a mesma fase no mesmo instante, incluindo quem entra a meio da ronda, sem replicar cor ou rotação em cada fotograma. A estimativa do cliente pode oscilar alguns milissegundos e saltar depois de uma paragem da rede, pelo que esse relógio serve para a fase visual e não substitui a autoridade do servidor nas decisões de jogo.

### 51. Reservar antecipadamente o tamanho das listas conhecidas

Uma lista cujo tamanho final já se conhece nasce com `table.create(n)`, que reserva antecipadamente os lugares da parte de lista da tabela e evita o crescimento por duplicações sucessivas, em que cada crescimento reserva memória nova e copia tudo o que já lá estava. As chaves inteiras sequenciais a começar em um ficam nessa parte rápida da tabela. As listas de efeitos visíveis, de esferas orbitais e de jogadores com aura nascem reservadas uma única vez, pelo orçamento conhecido, e são reutilizadas, em vez de crescerem e de serem recriadas em cada fotograma durante a ronda.

### 52. Agendar a destruição apenas para objetos únicos de vida conhecida

O método `Debris:AddItem(objeto, segundos)` agenda a destruição de uma instância ao fim do prazo indicado, com dez segundos por omissão quando o prazo é omitido. A destruição é permanente: retira o pai, bloqueia a propriedade do pai, desliga as ligações e destrói os filhos. Por isso, esse método só serve para objetos únicos, descartáveis e com vida conhecida à nascença, como detritos e marcas de impacto. Um efeito guardado numa reserva reutilizável, um contorno que muda de cor ou qualquer efeito que possa terminar mais cedo por morte, por saída ou por fim de ronda continua a precisar do dono único da limpeza, porque o prazo agendado não sabe cancelar nem reutilizar.

### 53. Dar nome ao custo do código de cada efeito no MicroProfiler

As funções `debug.profilebegin(nome)` e `debug.profileend()` envolvem uma secção de código e fazem-na aparecer como uma faixa própria e mensurável no MicroProfiler. Sem essa etiqueta, o código aparece como um bloco anónimo dentro da etapa que o chamou e não se sabe qual dos sistemas consumiu o fotograma. As etiquetas têm nomes estáveis para as capturas poderem ser comparadas, abrem e fecham sempre aos pares e não atravessam uma espera. A atualização partilhada das auras, o corte por distância e a mistura de iluminação por zona são medidos pelo nome, em conjunto com o Bug — Desempenho e Lag, antes de se reduzir qualquer valor visual aprovado.

### 54. Guardar os casos degenerados da mira antes de apontar a peça

Apontar uma peça visual a um alvo faz-se com `CFrame.lookAt(origem, alvo, cima)` ou, a partir de uma direção, com `CFrame.lookAlong(origem, direção, cima)`. Quando o alvo coincide com a origem, não existe direção de mira e a chamada não deve acontecer. Quando a mira é quase vertical, o vetor de cima por omissão fica paralelo à direção e a orientação pode virar de forma brusca, pelo que esse caso pede um vetor de cima próprio e escolhido. A mesma regra de mira serve o Gancho, um feixe, um marcador e uma plataforma, incluindo tiros para cima e para baixo, sem rodar a peça à mão com ângulos soltos.


### 55. Registar o tipo do ativo e não apenas o número

O identificador de um `Decal` não é o identificador da imagem que ele contém. Colar o número do `Decal` nas propriedades do Studio pode convertê-lo automaticamente, mas atribuir esse número por script a uma propriedade que espera uma imagem não faz essa conversão e pode deixar a textura invisível ou cinzenta sem um erro claro. A ficha de cada textura de aura, de céu, de feixe ou de interface regista o tipo do ativo, o número da imagem, a permissão para a experiência e o estado da moderação. Quando uma textura não se vê, o tipo errado de identificador é uma causa própria, distinta da falta de permissão e da moderação pendente.

### 56. Pré-carregar com prova de sucesso ou de falha por ativo

Pré-carregar não é o mesmo que provar que carregou. A lista de ativos essenciais de um efeito, de uma oração ou de uma troca de céu é seletiva e cada ativo é contado como sucesso ou como falha através do estado devolvido pela função de retorno do `ContentProvider:PreloadAsync`. O fim da espera, sozinho, não declara sucesso de tudo. A fila de pedidos do motor não é uma percentagem de prontidão da nossa lista, porque novos pedidos podem entrar enquanto ela é observada. Quando um ativo essencial falha, o efeito precisa de uma alternativa legível ou de um registo claro da falha, e não de um vazio silencioso.

### 57. Calcular o chão do boneco pela altura real da raiz

Um anel de aura aos pés, uma sombra falsa, uma marca de aterragem ou um aviso preso ao boneco nasce da altura real da raiz desse personagem quando ele está de pé, e não de um afastamento fixo copiado de um avatar de teste. Em R15, essa altura usa metade da altura do `RootPart` somada ao `HipHeight`. Em R6, soma-se também a altura da perna, porque o `HipHeight` tem um significado diferente nos dois esqueletos. A prova faz-se em avatares altos e baixos, para o anel não entrar no chão num jogador e não flutuar noutro.

### 58. Nunca mexer na posse de rede de uma peça decorativa soldada

A posse de rede atua sobre todo o conjunto ligado por soldaduras e juntas rígidas, e não apenas sobre a peça onde a chamada é feita. Peças ancoradas, ou soldadas a uma peça ancorada, pertencem ao servidor e recusam essa chamada. Depois de a posse ser fixada manualmente, a transferência automática deixa de acontecer até ser reposta. Por isso, uma peça de aura, um halo ou umas asas soldadas ao personagem nunca são tratados como um objeto físico independente só para tentar suavizar o movimento. A cosmética presa ao corpo continua sem massa relevante, sem colisão, sem toque e sem consulta, e não muda o dono da simulação do personagem.

### 59. Contar bonecos e não peças numa consulta espacial

Uma consulta espacial por limites devolve peças, e o mesmo personagem pode aparecer muitas vezes, uma por cada parte do corpo dentro do volume. Antes de disparar um clarão, uma prisão de luz, uma recompensa visual ou qualquer efeito por alvo, os resultados são deduplicados por modelo ou por personagem. Os parâmetros da consulta são reutilizados e atualizados, em vez de serem criados em cada chamada. Um teto de peças é um limite que pode truncar o resultado e tem de ser registado como tal. A consulta pela forma exata da peça só se paga quando a forma exata muda a decisão, porque a consulta por caixas envolventes é mais barata.

### 60. Esperar um passo antes de mover ou destruir quem acabou de mudar de pai

Um tratador de `ChildAdded`, de `AncestryChanged` ou de um acontecimento equivalente não move nem destrói de imediato a mesma instância cuja mudança de pai ainda está a acontecer. Quando a reação tem mesmo de mudar o pai ou destruir o objeto, ela espera um passo com `task.defer`, volta a confirmar o estado e só depois age. Um objeto já destruído não volta a ser colocado na árvore. Esta regra protege a limpeza de auras, de rastos e de peças visuais quando o personagem nasce, morre, muda de ronda ou sai para o lobby.

### 61. Repartir as atualizações decorativas por orçamento de tempo e urgência

Muitos objetos decorativos a pedir uma pequena atualização em cada fotograma, como candeeiros a tremeluzir, estátuas a pulsar, placas a brilhar ou pétalas a rodar, são atualizados por uma ligação partilhada com orçamento de tempo, e não todos sempre. Atualiza-se primeiro o que está visível e ocupa mais ecrã, a urgência do que foi adiado cresce a cada fotograma e existe um ritmo mínimo para nenhum objeto visível ficar congelado para sempre. Cada objeto avança pelo tempo passado desde a sua última atualização, com um teto para esse passo, para um adiamento não virar um salto visual. Nenhuma biblioteca externa entra no jogo só porque este padrão é bom; o padrão pode ser implementado por nós e qualquer código de fora continua a exigir ordem expressa e verificação da licença.

### 62. Não prometer código nativo onde o cliente não o executa

A diretiva `--!native` não é um acelerador geral do código visual do cliente e não deve ser prometida como melhoria de desempenho na PlayStation. O orçamento de desempenho de um sistema de efeitos calcula-se para o aparelho real onde ele vai correr, com o código interpretado quando é esse o modo desse cliente. Quando a geração de código nativo for considerada num módulo de cálculo pesado, as anotações de tipo dos argumentos fazem parte do método e o ganho tem de ser medido, porque código demasiado grande ou argumentos fora do tipo anotado podem voltar ao interpretador.

### 63. Afastar faces coplanares o suficiente e provar em movimento

Duas faces visíveis no mesmo plano, ou quase no mesmo plano, lutam pela mesma profundidade e podem cintilar quando a câmara se mexe. Um afastamento demasiado pequeno pode continuar a cintilar, pelo que placas, molduras, pisos sobrepostos, marcas no chão e peças decorativas sobrepostas nascem com uma separação real entre faces e são provados à distância de jogo e em movimento. Cintilação de faces coplanares não se trata com transparência, com florescimento nem com uma luz nova, e não deve ser confundida com lag, com aura fraca ou com iluminação partida.


### 64. Declarar o contrato completo de visibilidade do aviso de proximidade

Um `ProximityPrompt` de estátua, de loja ou de oração declara o pai onde vive, a distância de ativação, se exige linha de vista da câmara, qual é a regra de exclusividade quando vários avisos estão ao alcance, se o indicador distante está ligado e qual é a tecla de comando e de teclado. Um modelo sem `PrimaryPart` não oferece um ponto de distância fiável. Mostrar sempre vários avisos com a mesma tecla pode fazê-los disparar todos com uma só pressão. Quando um aviso não aparece, verifico também o interruptor geral e os tetos do serviço global antes de culpar o modelo ou a interface, em conjunto com a Diva — Interface e GUI e com o Nico — Lógica do Jogo.

### 65. Nomear a fase do fotograma em que cada sistema visual corre

O código novo usa os nomes que dizem o momento exato: `PreRender` antes do desenho, `PreAnimation` antes da animação, `PreSimulation` antes da física e `PostSimulation` depois da física. Um marcador que segue a câmara liga-se depois da prioridade da câmara e antes do desenho. A leitura de uma pose que a física acabou de mover faz-se depois da simulação. Quem preparar velocidade para a física corre antes dela. O evento antigo `Stepped` entrega tempo e intervalo, pelo que não deve ser lido como se entregasse apenas o intervalo.

### 66. Escalar halo, asas e aura pelo corpo real do jogador

Em R15, a escala do personagem vive nos valores numéricos filhos do `Humanoid` e só muda o corpo e os acessórios quando a atualização automática de escala está ligada. Halo, asas, anel aos pés e camadas de aura nascem proporcionais a essa escala real, com prova em avatares altos, baixos, largos e estreitos. Em R6, não presumo o mesmo comportamento e uso a medida real das peças do corpo.

### 67. Encaixar peças do corpo pelo ponto nomeado e com reserva declarada

Halo, asas e outras peças rígidas do corpo nascem no ponto nomeado que o esqueleto oferece para esse papel, como o ponto do chapéu para o halo e o ponto das costas para as asas. O nome do ponto dentro da peça é exatamente igual ao nome do ponto do corpo. Quando esse ponto não existir naquele personagem, a reserva é declarada na ficha do efeito, em vez de a peça desaparecer ou nascer num afastamento medido à mão sem registo.

### 68. Tremeluzir com ruído suave, afastamento próprio e fase partilhada

O tremeluzir de candeeiros, a respiração de auras e o brilho de estátuas usam ruído suave e repetível, com entrada fracionária escalada e um afastamento próprio para cada objeto, em vez de sorteio independente em cada fotograma. Quando todos devem ver o mesmo tremeluzir, a fase vem do relógio sincronizado já registado. Coordenadas apenas inteiras não servem de entrada, porque nelas o ruído é zero.

### 69. Distinguir conclusão de cancelamento em cada tween

O acontecimento de conclusão de um tween também dispara quando ele é cancelado, pelo que cada fase seguinte verifica o estado final antes de avançar, de destruir uma peça ou de declarar sucesso. Cancelar deixa a propriedade onde estava e repõe o progresso interno; pausar congela o progresso para continuar depois. Um segundo tween sobre a mesma propriedade da mesma instância cancela o primeiro, e um tween infinito precisa de um dono que o pare.

### 70. Fazer conjuntos importantes entrarem inteiros na transmissão

Uma estátua, um altar, um balcão de loja ou outro conjunto cuja leitura depende de todas as peças é avaliado como candidato a transmissão atómica, para entrar e sair como um todo, em conjunto com o Jeff — Modelos, com o Nico — Lógica do Jogo e com o Bug — Desempenho e Lag. Quando o jogador sai da zona já carregada, a pausa de integridade da transmissão entra no diagnóstico antes de o soluço ser chamado lag gráfico ou efeito partido.

### 71. Declarar a lista de filtro de cada mira

Cada raio de mira declara se exclui ou se inclui instâncias e quais são elas, incluindo o personagem inteiro e os efeitos decorativos que não devem bloquear a própria mira. A decisão sobre a água do terreno faz parte dessa declaração. Os parâmetros do raio são reutilizados e atualizados quando o conjunto muda, em vez de serem criados em cada chamada, em conjunto com o Nico — Lógica do Jogo.

### 72. Diagnosticar o corte próximo da câmara antes de culpar a peça

Quando uma aura, um halo ou umas asas desaparecem apenas muito perto da câmara, verifico o plano de corte próximo, que é apenas de leitura e varia por plataforma, afastando a câmara para provar a causa. Não prometo uma correção por um afastamento pequeno e fixo, porque esse plano não é igual em todos os aparelhos.

### 73. Sincronizar o primeiro fotograma das camadas animadas

Camadas de folhas de fotogramas que representam o mesmo acontecimento começam no mesmo fotograma, com início aleatório desligado, emissão no mesmo momento e vida, tamanho, orientação e definições fixas correspondentes. Se uma camada precisar de começar noutro fotograma, esse desfasamento é uma decisão registada na ficha do efeito, e não um acidente de arranque.



### 74. Esperar pela aparência completa quando a peça depende do avatar

O nascimento do personagem e a chegada da aparência completa são acontecimentos separados. `CharacterAdded` anuncia o personagem, ao passo que `CharacterAppearanceLoaded`, apenas no servidor, anuncia que acessórios, roupa e restantes peças da aparência já foram inseridos. Uma aura, um halo ou umas asas aplicados pelo servidor e dependentes do cabelo, do chapéu ou de outro acessório esperam por esse segundo acontecimento. Num personagem personalizado, o tratamento dos acessórios é declarado na ficha, sem presumir a mesma ordem.

### 75. Varrer a forma que o núcleo brilhante promete

Quando um projétil, o Gancho ou uma habilidade rápida tem volume, a consulta varre esse volume com `Spherecast`, `Blockcast` ou `Shapecast`, com o tamanho do núcleo que a lógica testa e com a lista de filtro já declarada. Uma linha fina não substitui um projétil grosso. Como a consulta varrida ignora sobreposições já existentes no volume inicial, uma sobreposição no ponto de partida é testada por consulta de volume separada quando também conta como acerto, em conjunto com o Nico — Lógica do Jogo.

### 76. Registar a forma invisível de colisão de cada malha

A ficha de uma estátua, de um altar ou de qualquer modelo com malha regista a fidelidade de colisão, a forma invisível inspeccionada na visualização de decomposição e o custo físico esperado, em conjunto com o Jeff — Modelos e com o Bug — Desempenho e Lag. `Box` é a opção mais barata, `Hull` fecha aberturas e concavidades, `Default` aproxima com várias peças e `PreciseConvexDecomposition` é a mais próxima da forma visível e a mais cara. Decoração que ninguém atravessa não paga a decomposição mais precisa sem necessidade provada.

### 77. Declarar a matriz de colisão em vez de desligar tudo

Quando um detrito deve bater no chão sem empurrar jogadores, ou quando cópias decorativas devem atravessar bonecos sem atravessar paredes, a relação declara-se por grupos de colisão registados uma vez no servidor, dentro do teto de grupos, com a matriz completa escrita na ficha. Os nomes atuais da interface confirmam-se na documentação antes de aplicar, porque os métodos antigos foram substituídos. Uma decisão sobre jogadores que se atravessam é decisão de jogo do o diretor, com o Carlo — Movimento e Animação e com o Nico — Lógica do Jogo, e nunca um ajuste escondido de efeito. Os grupos não substituem desligar colisão, toque e consulta nas peças de aura presas ao corpo.

### 78. Declarar o tempo de vida do contentor de cada script e de cada molde

O controlador persistente de efeitos vive onde corre uma vez por jogador, o código que só pertence ao personagem atual vive onde nasce uma vez por personagem e nenhum `LocalScript` é colocado onde nunca corre. Um molde que o cliente tem de clonar vive num sítio replicado para o cliente, nunca apenas em armazenamento do servidor. Um script de cliente dentro de contentor inicial ou dentro de molde clonado só entra com o número de cópias declarado, porque pode correr no original, no clone e em cada cópia do molde.

### 79. Configurar a instância inteira antes de lhe dar pai

Uma instância nova, um clone de efeito e um modelo construído por script são completamente configurados antes de entrarem no mundo, e o pai é a última atribuição. Nome, tamanho, cor, transparência, colisão, toque, consulta, estado do emissor e restantes valores nascem certos antes da entrada, para não haver clarão de objeto por omissão, replicação de valores intermédios nem tratadores acordados a meio da construção.

### 80. Esperar com prazo e ouvir apenas a propriedade que interessa

Uma espera por filho direto que pode nunca chegar tem prazo, trata o resultado vazio e regista a falha ou mostra alternativa legível. O aviso de espera possivelmente infinita não é um prazo. O valor inicial de uma propriedade é lido antes de se ouvir a sua mudança, e o sinal escolhido é o da propriedade exata quando só ela interessa. Mudanças físicas de posição e de orientação não se seguem pelo acontecimento geral de mudança.

### 81. Reutilizar listas de trabalho sem apagar listas partilhadas

Uma lista de trabalho de cada fotograma, com um único dono e com tamanho máximo conhecido pelo orçamento, nasce reservada e é esvaziada com `table.clear` para reutilizar a capacidade. Uma lista partilhada nunca é esvaziada por um sistema que não seja o seu dono, porque todas as referências passam a vê-la vazia. Capacidade guardada sem limite não é otimização, porque a tabela grande vazia continua a ocupar memória.

### 82. Escolher o caminho de transição entre cores

A passagem entre cores de raridade, estados de aura ou tons de céu declara se o caminho é em vermelho, verde e azul ou em matiz, saturação e valor. O primeiro caminho pode passar por um meio cinzento entre cores complementares. O segundo mantém vivacidade, mas pode atravessar matizes não pedidos, pelo que a diferença de matiz segue o caminho circular mais curto, salvo volta longa decidida e registada. Com saturação perto de zero, o matiz não manda na transição.

### 83. Sortear direções uniformes sobre a esfera

Faíscas e detritos que devem espalhar-se em todas as direções usam `Random:NextUnitVector`, com o gerador próprio e com semente registada quando o teste precisa de repetição. Ângulos sorteados de forma independente e componentes sorteadas num cubo e normalizadas não substituem a distribuição uniforme, porque concentram direções nos polos ou nos cantos. Hemisfério e cone estreito são desenhos declarados à parte.

### 84. Escalar o modelo pelo ponto de referência e auditar depois

Um modelo que muda de tamanho muda por escala do modelo inteiro, a partir de um ponto de referência declarado, com a base conferida pela caixa envolvente depois da escala, em conjunto com o Jeff — Modelos. Depois da escala, emissores, luzes, avisos de proximidade, colisão e custo visual são auditados outra vez, porque não se presume que todos os valores de efeito acompanham as peças. A escala do personagem continua a seguir a regra do corpo real e não esta regra de modelo.

### 85. Dar à vibração suporte, paragem, combinação e opção do jogador

A vibração do comando só entra depois de confirmado o suporte naquele aparelho, com motor e intensidade declarados, com paragem garantida no fim, no cancelamento, na morte e na saída, e com regra de combinação quando vários efeitos pedem vibração ao mesmo tempo. Nasce reduzível e desligável no cliente e nunca é o único canal de uma informação de jogo. O nome exato do método confirma-se na documentação atual antes de aplicar, e o pico tátil sincroniza-se com o pico visual e com o pico sonoro, em conjunto com o Carlo — Movimento e Animação e com o DJ — Som e Música.

### 86. Nunca deixar a ronda à espera de uma resposta visual do cliente

O servidor não chama um cliente por função remota à espera de confirmação visual para continuar a ronda, a revelação ou o fim de uma habilidade. Quando uma resposta for indispensável, pedido e resposta são acontecimentos separados, com prazo, com geração e com decisão por omissão no fim do prazo. Um facto de jogo é calculado ou confirmado pelo servidor, em conjunto com o Nico — Lógica do Jogo, e nunca pela palavra de quem apenas desenha a cosmética.


### 87. Declarar a ordem de desenho da interface em três níveis

A ordem de desenho da interface declara-se em três níveis: entre contentores `ScreenGui` irmãos manda `DisplayOrder`, dentro de um contentor em modo `Sibling` o `ZIndex` só ordena elementos com o mesmo pai e cada filho se desenha à frente do pai, e a margem do ecrã protege a interface interativa da barra superior e das zonas inseguras do telemóvel. O modo `Global`, em que o `ZIndex` compete em toda a árvore, não é a correção para um elemento escondido atrás de um painel sem relação com ele. Fundos que ocupam mesmo o ecrã inteiro são a exceção declarada à margem segura, em conjunto com a Diva — Interface e GUI.

### 88. Preservar a interface entre renascimentos pelas duas condições

Um contentor de interface que deve sobreviver à morte nasce diretamente sob `StarterGui` e com `ResetOnSpawn` desligado, porque as duas condições são necessárias ao mesmo tempo. Um contentor dentro de uma pasta dentro de `StarterGui` volta a ser reposto no renascimento mesmo com a propriedade desligada. Um ecrã temporário pode repor-se de propósito, mas essa escolha fica registada e nenhum estado necessário pode viver dentro de um contentor que se repõe.

### 89. Dar à navegação com comando um contrato de foco

Na PlayStation, cada painel declara quais são os elementos selecionáveis, qual é o primeiro foco quando o painel abre, para onde o foco se move em cada direção quando o caminho visual não é óbvio e se o foco para nas bordas do grupo ou escapa para fora dele. O primeiro foco só é atribuído depois de o elemento existir e estar visível, porque a seleção pode ficar vazia se o objeto estiver fora do ecrã. Um painel aberto sem foco previsível não está pronto, em conjunto com a Diva — Interface e GUI.

### 90. Colocar o enfeite rodado fora da caixa que o corta

Um brilho rodado, uma fita ou um ícone inclinado que tenha de sair da caixa do pai nasce como irmão do elemento que corta os descendentes, com ordem de desenho superior, e não como filho à espera de escapar ao corte. O comportamento atual do corte de filhos rodados confirma-se na documentação e no Studio antes de aplicar, porque esse comportamento mudou e a opção antiga de o desligar foi retirada.

### 91. Declarar o dono da câmara e devolver a câmara no fim

A câmara tem um único dono de cada vez. Enquanto o modo for o normal, os scripts de câmara por omissão escrevem a câmara em cada fotograma e apagam posições escritas à mão. Num momento especial, o modo programável entrega a posição, a orientação e o ponto de foco ao nosso código, e o fim desse momento repõe obrigatoriamente o modo normal e o sujeito no `Humanoid` do personagem atual. A câmara atual lê-se quando ela é necessária, em vez de se guardar para sempre uma referência que pode ser substituída, e todo o código de câmara corre no cliente, em conjunto com o Carlo — Movimento e Animação.

### 92. Resolver a animação junta a junta

Quando duas animações mexem na mesma junta, a prioridade resolve primeiro e o peso só mistura faixas da mesma prioridade. Uma ação que só precisa de braços e tronco não apaga as pernas da corrida que está por baixo. As faixas nunca se ordenam comparando números crus de prioridade, porque a prioridade mais baixa tem um número alto e enganador. Cada faixa carrega-se uma vez através do `Animator` e reutiliza-se, em conjunto com o Carlo — Movimento e Animação.

### 93. Disparar o efeito de contacto pela transição e pela superfície

Um efeito de aterragem, de salto ou de entrada na água nasce da transição de estado do boneco e do material do chão onde ele está de pé, e não de uma verificação repetida em cada fotograma. Poeira, salpico e marca escolhem-se pela superfície, e o pico visual sincroniza-se com o pico sonoro. Estes sinais servem para cosmética local e nunca provam sozinhos um facto de jogo, que continua a ser confirmado pelo servidor.

### 94. Alcançar e olhar para alvos móveis por cinemática inversa declarada

Uma pose que alcança ou olha para um alvo móvel declara a raiz da cadeia de juntas, a junta final, o alvo, o peso da pose calculada sobre a animação, o tempo de suavização do acompanhamento e os limites e a orientação da dobra de cotovelos e joelhos. Um olhar com peso total só entra depois de prova em vídeo com o alvo a passar para trás do boneco, porque é aí que o pescoço pode torcer de forma impossível, em conjunto com o Carlo — Movimento e Animação.

### 95. Proteger apenas o passo que pode falhar por causa de fora

A chamada protegida envolve apenas o passo arriscado, como uma chamada assíncrona de rede, de armazenamento ou de carregamento de ativo, com alternativa segura e com o erro registado com contexto. Quando o diagnóstico precisa do caminho completo da falha, o tratador guarda o rasto de chamadas antes de a pilha se desfazer. Repetir com esperas crescentes só serve para falhas transitórias de fora, e nenhum sistema inteiro se esconde dentro de uma única chamada protegida.

### 96. Registar dependências e carregamentos escondidos do candidato da loja

A ficha de um céu, de uma aura, de um halo, de umas asas ou de qualquer modelo da loja de criadores regista também as dependências desse ativo e qualquer carregamento de código ou de ativos em tempo de execução. Uma dependência restrita de terceiro pode deixar a textura invisível no jogo publicado, e um modelo limpo à superfície pode ir buscar código escondido quando o jogo já está a correr. Sem essa parte da ficha, a fotografia não chega para propor o candidato ao o diretor, em conjunto com o Jeff — Modelos.


### 97. Mover muitas peças visuais numa única chamada em lote

Quando muitas peças visuais ancoradas têm de mudar de posição no mesmo fotograma, como esferas orbitais, detritos ancorados ou pétalas calculadas no cliente, as peças e as respetivas posições e orientações entregam-se ao motor numa única chamada com `Workspace:BulkMoveTo`, em vez de se atribuir a posição de cada peça uma a uma. As duas listas têm o mesmo comprimento, a mesma ordem, nascem reservadas e são reutilizadas, e o modo de aviso de mudança de posição é declarado na ficha do sistema. O ganho é medido com o Bug — Desempenho e Lag, e nenhuma biblioteca externa entra no jogo só porque este padrão é bom.

### 98. Declarar a propriedade de clonagem de cada molde

Um molde de aura, de halo, de asas ou de impacto só é clonado quando a propriedade `Archivable` está ligada na raiz, porque, com ela desligada, o método `Clone` devolve um valor vazio. Os descendentes essenciais com essa propriedade desligada são ignorados na cópia, pelo que a ficha do molde declara o estado da raiz e dos descendentes que transportam emissor, luz e ponto de encaixe. O resultado da clonagem é confirmado antes de a cópia ser configurada e de lhe ser dado pai.

### 99. Suavizar por decaimento exponencial e não por fração fixa

Um valor que persegue um alvo de forma suave calcula a fração de cada fotograma a partir do tempo decorrido, com decaimento exponencial, para o mesmo intervalo de tempo produzir o mesmo resultado em aparelhos com cadências diferentes. A constante de afinação lê-se como tempo de meia distância, isto é, o tempo necessário para fechar metade da distância que falta. Uma fração fixa por fotograma, mesmo multiplicada pelo tempo do fotograma, não é a conta certa e faz o mesmo movimento parecer diferente no telemóvel e na PlayStation.

### 100. Registar o plano de limpeza das peças em queda

A ficha de qualquer sistema com peças que caem ou com reservas reutilizáveis regista a altura de limpeza `Workspace.FallenPartsDestroyHeight` do lugar e se `Workspace.FallHeightEnabled` está ligado, porque peças em queda abaixo desse limiar, e os modelos seus antecessores, são retirados do mundo pelo motor. Uma reserva de efeitos não é estacionada muito abaixo do mapa por receita copiada, sem confirmar ancoragem, limiar real e estado da limpeza.

### 101. Partilhar estado por módulo dentro de cada lado

O controlador de efeitos e o estado partilhado de um lado vivem num `ModuleScript` que corre na primeira vez em que é requerido e devolve uma única tabela, porque todas as chamadas seguintes, no mesmo lado, recebem exatamente essa tabela. O servidor e cada cliente têm cópias separadas, pelo que nada dentro do módulo se replica sozinho entre lados. O corpo principal do módulo não espera por carregamentos longos, porque essa espera atrasa todos os scripts que o requerem, e dois módulos nunca se requerem um ao outro no arranque.

### 102. Anunciar sem esperar e pedir com espera apenas quando é indispensável

Dentro do mesmo lado, um acontecimento interno anuncia-se com `BindableEvent`, sem esperar por resposta e sem memória para quem se ligar depois, sabendo que as tabelas passadas como argumentos chegam copiadas aos ouvintes. Um pedido com resposta usa `BindableFunction` apenas quando a resposta é indispensável, porque quem chama espera, só existe um tratador de cada vez e, sem tratador definido, quem chamou não retoma a execução. Nenhum dos dois atravessa a fronteira entre servidor e cliente.

### 103. Distinguir ponto, direção e referência completa ao converter espaços

Ao passar do espaço do objeto para o espaço do mundo, um ponto converte-se com `PointToWorldSpace`, porque a conversão inclui a posição da referência, e uma direção ou um deslocamento converte-se com `VectorToWorldSpace`, porque a conversão apenas roda o vetor. Os métodos inversos fazem o caminho contrário e a conversão de uma referência completa, com posição e orientação, é uma operação separada. Somar a posição do boneco a uma direção já certa desloca o efeito exatamente por essa posição.

### 104. Escrever o desvio processual da junta depois do animador

O desvio processual de uma junta escreve-se na propriedade `Transform`, tanto em `Motor6D` como em `AnimationConstraint`, e multiplica-se depois de o animador escrever a sua parte, na fase anterior à simulação, para não ser apagado antes de ser desenhado. As propriedades estruturais da junta não são o sítio do desvio, e nas juntas novas do avatar elas são apenas leitura de compatibilidade. Este desenho é partilhado com o Carlo — Movimento e Animação.

### 105. Revelar texto por letras visíveis e não cortando a cadeia

Um texto que aparece de forma progressiva coloca-se completo na etiqueta e revela-se com `MaxVisibleGraphemes`, para o motor calcular a disposição final desde o primeiro fotograma e as palavras não saltarem de linha a meio da revelação. Antes de trocar o texto, o limite põe-se a zero, para o texto novo não aparecer completo durante um fotograma. No fim, o limite volta a menos um, que mostra o texto inteiro. A contagem faz-se sobre o texto sem marcas de formatação quando houver texto rico, e uma revelação nova cancela a anterior, em conjunto com a Diva — Interface e GUI.

### 106. Ler as preferências de acessibilidade que o jogador declarou

A interface lê as preferências de acessibilidade que o jogador declarou ao motor, incluindo transparência preferida, tamanho de texto preferido e movimento reduzido, confirmando os nomes exatos das propriedades na documentação atual antes de aplicar. Um texto escalado automaticamente pela caixa pode ignorar o tamanho preferido pelo jogador, pelo que essa escolha é declarada na ficha do painel, em conjunto com a Diva — Interface e GUI. Nenhum painel impõe a mesma transparência e o mesmo movimento a quem pediu menos transparência e menos movimento.

### 107. Escolher o relógio pelo trabalho que ele tem de fazer

Uma duração ou um prazo dentro do mesmo aparelho mede-se com o relógio monotónico `os.clock`, que não anda para trás quando o relógio do sistema é ajustado. Uma fase que todos devem ver ao mesmo tempo continua a calcular-se a partir do tempo sincronizado do servidor já registado. A hora do dia real lê-se no relógio de parede, que não serve para medir durações. A função antiga `tick` não entra em código novo, porque mistura estes trabalhos e pode variar com o sistema e com o fuso horário.

### 108. Declarar se a interação é por clique na peça ou por proximidade

Cada objeto interativo do mundo declara se a interação é por clique direto na peça, com `ClickDetector`, ou por aviso de proximidade, porque os contratos são diferentes. No clique direto, a distância máxima de ativação, o cursor de passagem e os avisos de entrada e de saída do cursor fazem parte da ficha, e o realce de passagem é cosmética local de quem tem o cursor sobre a peça. A distância de ativação não é validação de segurança: distância, estado do jogador, permissão e ritmo de cliques são confirmados pelo servidor, em conjunto com a Diva — Interface e GUI e com o Nico — Lógica do Jogo.


### 109. Emparelhar a origem das coordenadas do ecrã com o método de raio certo

Um raio que nasce de um ponto do ecrã declara a origem das coordenadas e o método correspondente. Coordenadas de `InputObject.Position` e de `GuiObject.AbsolutePosition`, que vivem no espaço da interface, usam `Camera:ScreenPointToRay`. Coordenadas de `UserInputService:GetMouseLocation()`, que vivem no espaço completo da janela de visualização, usam `Camera:ViewportPointToRay`. Os dois métodos devolvem um raio unitário, pelo que a direção é multiplicada pelo alcance pretendido antes da consulta. Um raio que não acerta em nada tem um ponto de mira de reserva no fim do alcance, para a habilidade não desaparecer quando o jogador aponta ao céu aberto. A margem superior nunca é somada nem subtraída à mão para corrigir um emparelhamento errado, em conjunto com o Nico — Lógica do Jogo.

### 110. Mover objetos físicos com restrições modernas e não com objetos antigos depreciados

Código novo de movimento físico não usa `BodyVelocity`, `BodyPosition`, `BodyGyro`, `BodyAngularVelocity`, `BodyForce` nem `BodyThrust`. Os substitutos são, respetivamente, `LinearVelocity`, `AlignPosition`, `AlignOrientation`, `AngularVelocity` e `VectorForce`. Cada restrição declara o `Attachment` sobre o qual atua, se mantém velocidade, se aplica força constante ou se puxa para uma posição ou para uma orientação, e quais são os limites de força, de binário, de velocidade e de resposta. Uma plataforma que deve transportar jogadores é uma peça física não ancorada movida por restrição, com velocidade real, e não uma peça ancorada deslocada por código, em conjunto com o Carlo — Movimento e Animação e com o Jeff — Modelos.

### 111. Declarar se o empurrão depende da massa ou se a velocidade final é fixa

Um empurrão instantâneo com `ApplyImpulse` produz uma mudança de velocidade dependente da massa do conjunto. Quando a intenção é a mesma mudança de velocidade em objetos de massas diferentes, o impulso é multiplicado por `AssemblyMass`. Quando a intenção é uma velocidade final declarada, independentemente da massa e da velocidade anterior, atribui-se `AssemblyLinearVelocity` e essa substituição fica registada como decisão. Um conjunto ancorado não responde ao empurrão, pelo que ancoragem e massa fazem parte do diagnóstico antes de se subir qualquer força, em conjunto com o Carlo — Movimento e Animação e com o Nico — Lógica do Jogo.

### 112. Escrever cada cor pelo construtor da escala da sua origem

`Color3.new` recebe componentes normalmente entre zero e um, `Color3.fromRGB` recebe componentes entre zero e duzentos e cinquenta e cinco e `Color3.fromHex` recebe a cor em hexadecimal. Uma cor copiada de um seletor entra pelo construtor que corresponde à escala da origem. Um componente acima de um só aparece quando o sobrebrilho é uma decisão deliberada e registada, nunca como resultado de passar valores de zero a duzentos e cinquenta e cinco ao construtor errado.

### 113. Declarar o formato e validar o comprimento de cada pacote binário cosmético

Um pacote cosmético compacto guardado num `buffer` tem formato declarado, com tamanho fixo, posições em bytes a partir de zero, largura de cada número e versão ou tamanho esperado. Antes de ler qualquer valor, o recetor confirma o tipo do pacote e o seu comprimento, sobretudo quando o pacote vem de um cliente, porque ler fora do bloco levanta erro. Um bloco atravessa um evento remoto por cópia e não preserva identidade entre quem envia e quem recebe. O desenho do formato é partilhado com o Nico — Lógica do Jogo e respeita o limite já registado dos eventos não fiáveis.

### 114. Guardar dados derivados por instância sem manter a instância viva

Dados derivados associados a uma peça, a um boneco ou a um objeto do mapa podem viver numa tabela de chaves fracas, declarada com o modo `k` na metatabela, para a tabela de consulta não manter viva uma instância destruída. A recolha de lixo acontece quando o recolhedor decidir, e não no instante em que o efeito termina, pelo que esta tabela nunca substitui o dono único da limpeza de ligações, de tarefas, de tweens, de luzes e de emissores.

### 115. Mostrar o aviso de botão da entrada que o jogador está realmente a usar

Os avisos de botão, os ícones de habilidade e a ajuda de interação nascem da entrada preferida atual do jogador, lida em `UserInputService.PreferredInput` uma vez no arranque e ouvida depois por sinal de mudança da propriedade. As bandeiras que apenas dizem se teclado, comando ou toque existem não decidem sozinhas a disposição, porque podem estar todas verdadeiras ao mesmo tempo. O último tipo de entrada isolado também não manda sozinho na disposição, porque muda com cada toque ou foco. Este desenho é partilhado com a Diva — Interface e GUI e com o Carlo — Movimento e Animação.

### 116. Medir o texto antes de dimensionar o painel que o contém

Um cartão, uma descrição ou uma etiqueta cujo tamanho depende do texto é medido com o texto real, com a fonte real, com o tamanho real, com a largura de quebra de linha real e com a indicação de texto rico correspondente, através de `TextService:GetTextBoundsAsync` e dos seus parâmetros declarados. A espera dessa medição é tratada no desenho, para o painel não saltar de tamanho quando o resultado chega, e a caixa final leva margem declarada e arredondamento para cima. Medir com outra fonte ou com outra largura não prova que o texto desenhado cabe, em conjunto com a Diva — Interface e GUI e com a Icon — Imagem.

### 117. Guardar sequências visuais em listas ordenadas e nunca na ordem de um dicionário

Camadas de um efeito, fases de uma revelação, limpeza pela ordem inversa da criação e qualquer sequência cuja ordem importa vivem numa lista ordenada declarada. Percorrer um dicionário com `pairs` visita todas as entradas sem ordem especificada, pelo que essa ordem nunca é presumida. Quando os dados vivem num dicionário e a ordem importa, as chaves recolhem-se para uma lista e ordenam-se explicitamente. Uma lista ordenada não tem falhas no meio, porque a visita ordenada para na primeira falha e esconde os elementos seguintes.

### 118. Validar cargas com os nomes dos tipos do motor

Uma carga que chega de fora e que espera um tipo próprio do motor valida-se com `typeof`, que distingue instância, vetor, referência completa, cor e bloco binário pelo nome, e não apenas com `type`, que trata esses tipos como dados opacos indistinguíveis. Depois do tipo, confirmam-se a classe exata de cada instância e os limites numéricos de cada valor. Uma recusa por tipo errado fica registada com contexto, em conjunto com o Nico — Lógica do Jogo.

### 119. Pré-carregar a animação antes de calcular a partir da sua duração

Nenhum temporizador, janela de efeito ou sincronização é calculado a partir de `AnimationTrack.Length` sem confirmar primeiro que a animação carregou, porque essa duração pode ler zero antes do carregamento. As animações essenciais são pré-carregadas com prova de sucesso ou de falha por ativo. A velocidade da faixa faz parte da sincronização: um ciclo de corrida ajusta-se proporcionalmente à velocidade real do boneco com `AdjustSpeed`, para os pés não patinarem no chão, em conjunto com o Carlo — Movimento e Animação e com o DJ — Som e Música.

### 120. Separar bolha visível, proteção ativa e duração do nascimento

A visibilidade do efeito de um `ForceField`, a proteção associada a esse objeto e a duração declarada num ponto de nascimento são três controlos diferentes. Esconder a bolha não retira a proteção, ver a bolha não prova sozinho o comportamento de todos os caminhos de dano e uma duração de zero no ponto de nascimento impede a criação da proteção por omissão. Cada diagnóstico de nascimento declara qual das três intenções está em causa, em conjunto com o Nico — Lógica do Jogo.


### 121. Declarar a orientação de cada partícula e nunca lhe dar velocidade zero

A orientação de cada partícula é uma decisão de desenho declarada na ficha do efeito. O modo `FacingCamera` vira a imagem para a câmara, o modo `FacingCameraWorldUp` vira a imagem para a câmara mantendo o cima do mundo, o modo `VelocityParallel` alinha a imagem com a direção do movimento e o modo `VelocityPerpendicular` apresenta a imagem deitada em relação ao movimento, o que serve para partículas de chão nas auras. Uma partícula orientada pela velocidade nasce com uma velocidade pequena mas diferente de zero, na ordem de 0,001 a 0,01 como ponto de partida para teste, porque com velocidade zero ela pode simplesmente não ser desenhada. Antes de concluir que uma textura está partida, verifico a orientação e a velocidade de nascimento.

### 122. Declarar os três botões da forma de emissão em conjunto

A forma de emissão declara-se com os três botões juntos. O botão `ShapeStyle` decide se as partículas nascem em todo o volume da forma ou apenas na sua superfície, o botão `ShapeInOut` decide se nascem para fora, para dentro ou nos dois sentidos, e o botão `ShapePartial` modula a forma de maneira diferente conforme a forma escolhida, porque num disco ele é a proporção do raio interior, numa esfera ele é o ângulo do hemisfério e num cilindro ele é o raio do lado da emissão. Uma aura de intensidade média nasce, em regra, na casca à volta do corpo, para não ficar tapada pelo boneco nem pagar área de píxeis sobrepostos dentro dele. Um valor de `ShapePartial` nunca é copiado de uma forma para outra à espera do mesmo desenho.

### 123. Declarar o modo de textura antes de julgar o comprimento da repetição

O significado de `TextureLength` muda conforme o modo de textura do feixe ou do rasto, pelo que o modo é declarado na ficha antes de o número ser julgado. No modo `Stretch`, o valor é o número de repetições ao longo do comprimento, ao passo que nos modos `Wrap` e `Static` o número de repetições é o comprimento dividido por `TextureLength`. No modo `Wrap`, uma textura quadrada mantém a proporção quando `TextureLength` é igual à largura do feixe, e a velocidade `TextureSpeed` mede-se em comprimentos de textura por segundo, do primeiro ponto de fixação para o segundo, com valores negativos a correr ao contrário. Mudar o modo sem rever o número deixa o padrão esticado ou esmagado sem ninguém ter mexido no valor que estava a ser julgado.

### 124. Declarar os três alcances dos corpos celestes e alinhar o céu em Y

Os corpos celestes do motor têm três controlos com alcances diferentes e a ficha de cada céu declara os três. Desligar `CelestialBodiesShown` esconde o sol, a lua e as estrelas em conjunto, o que serve quando o céu já traz o sol pintado nas faces. Pôr `SunAngularSize` e `MoonAngularSize` a zero esconde apenas o sol e a lua e mantém as estrelas. A contagem `StarCount` só tem efeito enquanto os corpos celestes estiverem mostrados. A orientação `SkyboxOrientation` roda o cubo inteiro e a rotação em Y é aplicada primeiro, pelo que o alinhamento entre um sol pintado e a direção real das sombras se faz em Y antes de se reeditar qualquer face.

### 125. Escolher entre hora do dia e latitude antes de mover as sombras

A posição do sol e da lua depende de dois botões diferentes e nenhum deles avança sozinho. A propriedade `ClockTime` é a hora do dia em número de horas e não muda durante o jogo a menos que um script a mude, ao passo que a propriedade `GeographicLatitude` muda o caminho do sol e da lua no céu sem mudar a hora. O método `GetSunDirection` apenas relata a direção resultante e não a define. Quando as sombras caem para o lado errado, a correção escolhe conscientemente entre mudar a hora e mudar a latitude, um botão de cada vez e com a mesma fotografia comparável, em vez de reconstruir o mapa ou de subir o brilho global.

### 126. Declarar o modo de alfa e os limites de script de cada superfície de malha

Numa malha com `SurfaceAppearance`, o canal alfa do mapa de cor só faz aquilo que o modo `AlphaMode` declarar: no modo opaco o alfa é ignorado, no modo de sobreposição o mapa de cor é posto sobre a cor da peça conforme o alfa e no modo de transparência apenas o mapa de cor é desenhado e o alfa decide o que se vê através da superfície. A maior parte das propriedades do `SurfaceAppearance` não pode ser modificada por scripts durante o jogo, pelo que nenhum desenho promete trocar mapas a meio da ronda; a cor de tingimento, que multiplica o mapa de cor, é o caminho de ajuste ao vivo. Como o `SurfaceAppearance` substitui por completo a textura original da malha, a ficha de aprovação declara o modo de alfa e o que pode mudar ao vivo, em conjunto com o Jeff — Modelos.

### 127. Declarar contentor, nome e âmbito de cada material reutilizável

Um material reutilizável e uma superfície de malha única são dois contentores diferentes. O `MaterialVariant` vive no `MaterialService`, serve superfícies repetidas e ladrilháveis e é escolhido pelo nome guardado na peça, pelo que mudar o nome da variante faz as peças deixarem de a encontrar até serem reaplicadas. O material da peça tem de corresponder ao `BaseMaterial` da variante, caso contrário a variante não faz nada em silêncio. Pôr uma variante como substituição global muda todas as utilizações desse material base no lugar inteiro, incluindo o terreno, pelo que é uma decisão de mapa inteiro com fotografia antes e depois, e nunca um ajuste escondido dentro de outra tarefa. Um modelo que use uma variante precisa de a trazer no `MaterialService` do lugar de destino.

### 128. Diagnosticar os três interruptores de sombra em separado

Uma sombra que falta ou que sobra tem três interruptores diferentes que são diagnosticados em separado e registados antes de se mexer em qualquer valor. As sombras globais decidem se o sol projeta sombras no lugar, a propriedade de sombras de cada luz local decide se essa luz projeta sombras onde é bloqueada e a propriedade `CastShadow` de cada peça decide se essa peça bloqueia a luz. Desligar a projeção de sombra cai primeiro nos detalhes decorativos pequenos, onde o benefício visual é mínimo, e nunca numa peça que bloqueia a luz sem fotografar o resultado, porque isso pode criar artefactos nas sombras que caem sobre a própria peça, em conjunto com o Bug — Desempenho e Lag.

### 129. Calcular a duração total da interpolação antes de a aprovar

A descrição de uma animação por interpolação tem seis argumentos numa ordem fixa e sem nomes, e a duração total calcula-se antes de a animação ser aprovada. A contagem de repetições conta as repetições extra depois da primeira execução, o valor menos um repete para sempre e deve ser usado em vez de um número infinito instável, e a reversão acrescenta uma fase de regresso a cada ciclo, duplicando o número de fases. Um valor que não pode passar do limite aprovado, como uma transparência, um tamanho ou uma largura de feixe, não é animado com um estilo de aceleração que ultrapassa os limites, como o recuo e o elástico, sem uma decisão registada.

### 130. Trabalhar sobre conjuntos mantidos e não varrer a árvore em cada fotograma

Procurar objetos varrendo a árvore inteira em cada fotograma é um custo que se paga mesmo quando nada mudou, e a filtragem posterior em código paga outra vez pelo mesmo trabalho. A atualização partilhada das auras, o corte por distância e a mistura de iluminação por zona trabalham sobre conjuntos mantidos por etiquetas e sobre referências guardadas fora dos ciclos, e uma procura pontual usa a consulta por seletor do motor, que filtra por classe, por etiqueta, por nome, por propriedade e por atributo. Antes de reduzir valores visuais aprovados por causa de um soluço, verifico se o custo estava na procura repetida dos emissores, em conjunto com o Bug — Desempenho e Lag.

### 131. Congelar o efeito para a fotografia comparável e respeitar a vida já nascida

Congelar um efeito para o fotografar e parar a emissão nova são duas operações diferentes. A escala de tempo do emissor pode ser posta a zero para congelar as partículas vivas no instante do clarão, do impacto ou do resíduo, de modo que versões diferentes sejam fotografadas no mesmo momento e a comparação seja honesta. Mudar a duração de vida apenas afeta as partículas que nascerem depois, porque cada partícula já nascida guarda o seu próprio limite de idade, e a sequência de transparência é lida pela idade normalizada de cada partícula. Um ajuste de duração nunca é julgado nas partículas antigas que ainda estão no ecrã.

### 132. Distinguir retirar o pai de destruir a instância

Retirar o pai a uma instância não é destruí-la. Uma instância continua viva enquanto algum código guardar uma referência a ela, mesmo já fora da árvore, ao passo que o método de destruição desliga os acontecimentos, marca a instância como destruída e retira-lhe o pai. A limpeza de um efeito distingue, por isso, estacionar um objeto reutilizável, que continua vivo de propósito numa reserva com contador de geração, de terminar um objeto descartável, que é destruído para as suas ligações morrerem com ele. Nenhum emissor, luz ou ligação fica vivo fora da árvore a responder a acontecimentos depois de a ronda ter acabado.


### 133. Mover o foco da câmara com a câmara programável

Quem toma a câmara em modo `Scriptable` passa a ser dono de duas coisas, e não apenas de uma: a posição e a orientação da câmara e o ponto `Focus`, que diz ao motor que zona do mundo deve receber prioridade gráfica, incluindo a atualização da iluminação dinâmica. Os guiões de câmara por omissão atualizam esse foco a partir do sujeito, mas deixam de o fazer quando a câmara passa a programável. Por isso, um momento especial de câmara, como uma revelação de oração ou uma vista de pódio, escreve o foco no mesmo fotograma em que escreve a posição, apontando-o para o boneco ou para a estátua que o jogador está realmente a ver. Sem isso, o detalhe e a luz podem continuar prioritários no sítio onde a câmara esteve antes, e o defeito lê-se como luz partida no sítio novo.

### 134. Calcular a curva de aceleração sem criar uma interpolação

A função `TweenService:GetValue` recebe uma fração entre zero e um, um estilo de aceleração e uma direção, e devolve a fração já transformada por essa curva, sem criar nenhuma interpolação nem escrever em nenhuma propriedade. Isto permite que um efeito desenhado à mão em cada fotograma, como o tamanho de um anel, a largura de um feixe ou a intensidade de um clarão, siga exatamente a mesma curva das interpolações do resto do jogo, a partir de um único relógio do efeito. A fração de entrada é limitada ao intervalo válido antes do cálculo, e os estilos que ultrapassam os limites continuam a poder devolver valores fora do intervalo, pelo que um valor limitado, como uma transparência, continua a precisar da decisão registada já obrigatória.

### 135. Perguntar pela família da classe e não apenas pelo nome exato

O método `IsA` responde se uma instância pertence a uma classe ou a qualquer classe descendente dela, ao passo que a propriedade `ClassName` diz apenas a classe exata. Uma peça comum e uma peça de malha são ambas `BasePart`, mas só uma delas tem o nome exato de peça comum. Por isso, um controlador de efeitos que procura peças para lhes prender emissores, luzes ou contornos pergunta pela família de que realmente precisa, como `BasePart`, `Light` ou `GuiObject`, e só pergunta pelo nome exato quando a diferença entre subclasses muda mesmo o comportamento. Assim, trocar uma peça comum por uma malha aprovada pelo Jeff — Modelos não faz o efeito desaparecer em silêncio.

### 136. Guardar o vetor nulo antes de o transformar em direção

O vetor de um ponto para outro obtém-se subtraindo a origem ao destino, o seu comprimento é a distância e a sua forma unitária é a direção. Contudo, a forma unitária de um vetor nulo não é uma direção de reserva: é um vetor de valores inválidos, que depois contamina posições, orientações e comparações sem levantar um erro claro. Por isso, qualquer mira, empurrão visual ou órbita que normalize uma diferença confirma primeiro que o comprimento é maior do que uma margem pequena declarada e usa uma direção de reserva registada quando os dois pontos coincidem. Para saber se um alvo está dentro de um cone de visão, o produto escalar de duas direções unitárias compara-se com o cosseno de metade do ângulo do cone, em vez de se calcularem ângulos completos em cada fotograma.

### 137. Ordenar listas com comparador estrito, chave de desempate e cópia quando a ordem antiga importa

A função `table.sort` ordena a lista no próprio sítio, não devolve uma lista nova e não promete manter a ordem antiga dos elementos empatados. O comparador devolve um valor booleano estrito, que diz se o primeiro elemento deve vir antes do segundo, e nunca uma diferença numérica nem uma comparação que aceite o empate como ordem. Quando o empate tem significado, como duas auras com a mesma raridade ou dois efeitos com a mesma urgência, o comparador desempata por uma segunda chave declarada, como o nome ou a posição original. Quando a ordem antiga ainda é necessária depois da ordenação, ordena-se uma cópia, porque a lista original já foi rearranjada.

### 138. Tratar o cancelamento da entrada como diferente da libertação

Numa habilidade que se carrega ao manter o botão premido, libertar o botão e cancelar a entrada são acontecimentos diferentes. A libertação conclui a carga; o cancelamento, a abertura de um menu, a perda de foco da janela, a morte, a mudança de aparelho de entrada ou a desligação do comando abortam a carga sem a disparar. O tratador de libertação também não pode ser filtrado pelo facto de o motor já ter usado aquela entrada para outra coisa, porque um jogador que prime, clica numa caixa de texto e liberta ficaria preso no estado de carga para sempre. Nos atalhos ligados por ação, o estado de fim ou de cancelamento pode chegar sem código de tecla útil, pelo que o código decide primeiro pelo estado e só depois pela tecla.

### 139. Misturar faixas de animação por peso dentro da mesma prioridade

A reprodução de uma faixa de animação recebe três decisões separadas: o tempo de mistura à entrada, o peso da faixa e a velocidade de reprodução. Dentro da mesma prioridade, duas faixas que mexem nas mesmas juntas misturam-se proporcionalmente aos seus pesos, e o peso pode ser ajustado durante a reprodução com o seu próprio tempo de mistura. Isto permite, por exemplo, que uma pose de mira entre gradualmente sobre a corrida sem apagar a corrida inteira, em conjunto com o Carlo — Movimento e Animação. O peso atual durante a mistura e o peso alvo no fim da mistura são valores diferentes, pelo que um efeito sincronizado com o pico da pose lê o estado real da mistura, e não apenas o valor que foi pedido.

### 140. Declarar o ponto de referência antes de rodar ou mover um modelo

O ponto de referência de uma peça é a sua posição e orientação deslocadas pelo afastamento de referência guardado na própria peça, e o ponto de referência de um modelo sem peça principal guarda-se no modelo, ao passo que um modelo com peça principal usa o afastamento dessa peça. Mudar o afastamento muda apenas a referência, sem mover o objeto; mover pelo ponto de referência coloca essa referência no destino e arrasta o corpo consigo. Por isso, uma porta, um altar que roda, uma plataforma ou um conjunto de loja declara onde fica a sua referência antes de qualquer rotação ser aprovada, porque uma referência no centro serve para transladar e falha numa dobradiça. A referência também não é uma junta física: rodar por ela não cria dobradiça, motor nem colisão nova.

### 141. Pôr a cor base a branco e animar o afastamento do gradiente

Um gradiente de interface multiplica a cor que já está no objeto. Sobre uma base cinzenta, todas as paragens nascem mais escuras, e sobre uma base colorida, todas nascem tingidas por essa cor. Por isso, um botão, um cartão ou um título cujo gradiente foi aprovado nasce com a cor base a branco, para as paragens serem as cores que foram realmente escolhidas, em conjunto com a Diva — Interface e GUI e com a Icon — Imagem. Um brilho que atravessa o botão anima-se deslocando o afastamento ou a rotação do gradiente, e não reescrevendo as paragens de cor em cada fotograma. O número de paragens mantém-se pequeno e declarado, porque cada paragem extra é custo e ruído sem leitura nova.

### 142. Declarar o modo e a escala do contorno de interface

O contorno de um elemento de interface tem duas decisões que não se substituem. O modo de aplicação decide se o contorno desenha a moldura do objeto ou se segue o conteúdo, como o texto de um título. O modo de dimensionamento decide se a espessura fica fixa em píxeis em qualquer ecrã ou se acompanha a escala do elemento que a contém. Um título que precisa de contorno legível no telemóvel e na PlayStation declara os dois modos na ficha, em conjunto com a Diva — Interface e GUI, porque uma espessura aprovada num ecrã pode ficar fina demais no outro ou grossa demais ao ponto de fechar as letras. O contorno antigo de píxeis da moldura não é a ferramenta para este trabalho.

### 143. Distinguir a corda física que afrouxa do desenho do Gancho

Uma restrição de corda impõe apenas uma distância máxima entre dois pontos de fixação: dentro desse comprimento, os pontos podem aproximar-se e a corda afrouxa, e só no limite é que ela segura. A sua visualização própria pode ser ligada e tem espessura e cor, mas continua a ser a linha pobre de uma ligação física, e não o desenho controlado que o Gancho exige. Por isso, quando a lógica precisar de uma ligação física com comprimento máximo, ou de um guincho que recolhe até um comprimento alvo, essa é uma decisão de física registada com o Nico — Lógica do Jogo e com o Carlo — Movimento e Animação, e o desenho continua a ser feito pela primitiva visual aprovada. Confundir afrouxar com falhar a mira, ou desenhar o Gancho apenas com a linha da restrição, volta a ser um erro de diagnóstico.

### 144. Desenhar o ícone e a miniatura do jogo para o tamanho em que vão ser vistos

O ícone da experiência é quadrado, com pelo menos quinhentos e doze píxeis de lado, e é visto reduzido a cerca de cento e cinquenta píxeis nas listas, pelo que o assunto principal tem de se ler nesse tamanho pequeno e não apenas no ficheiro grande. A miniatura da experiência é larga, com mil novecentos e vinte por mil e oitenta píxeis como referência, e qualquer proporção diferente é esticada para essa forma larga em vez de ser cortada, pelo que texto e rostos desenhados noutra proporção nascem deformados. A faixa inferior da miniatura pode ficar coberta por metadados da lista, pelo que nenhum texto essencial vive nessa faixa. Os ícones circulares, como os de passes e de emblemas, escondem os cantos, pelo que o assunto fica dentro do círculo central. Estas fichas são partilhadas com a Icon — Imagem e com o Dólar — Loja e Monetização antes de qualquer imagem ser proposta ao o diretor.

### 145. Desenhar cada luz local dentro do teto de alcance do motor

O alcance de `PointLight`, de `SpotLight` e de `SurfaceLight` é sempre limitado a cento e vinte studs, e a propriedade `ExtendLightRangeTo120` está sem uso e não altera esse limite. Cada luz local nasce já dentro desse teto, com o alcance registado na ficha do efeito. Quando uma zona afastada continua escura, o diagnóstico verifica primeiro se o desenho pedia um alcance que o motor não entrega, antes de subir o brilho e estourar o centro da luz.

### 146. Tratar a água do terreno como um único estilo por lugar

As propriedades `WaterColor`, `WaterTransparency`, `WaterReflectance`, `WaterWaveSize` e `WaterWaveSpeed` vivem no objeto `Terrain` e aplicam-se a toda a água de terreno do lugar, pelo que não existe uma cor de água diferente para cada lago dentro do mesmo lugar por esta via. A água faz parte do pacote visual do lugar, com um estilo único declarado, e é julgada durante uma sessão de jogo e em qualidade baixa e em qualidade alta, porque níveis gráficos baixos podem esconder a transparência fora de água e retirar as ondas.

### 147. Registar a cor deslocada em conjunto com a luz ambiente

`ColorShift_Top` tinge as superfícies viradas para o sol ou para a lua e `ColorShift_Bottom` tinge as superfícies viradas para o lado oposto, sendo as faces afetadas decididas pela posição e pela orientação de cada peça em relação ao corpo celeste. Estes dois botões interagem com `Ambient` e com `OutdoorAmbient` quando esses valores são maiores do que preto, pelo que os quatro valores ficam registados em conjunto na ficha do céu de cada mapa. Uma peça rodada que muda de cor de face diagnostica-se primeiro pela orientação, e não por troca de material.

### 148. Separar o mapeamento de tons do estilo de iluminação

O `ColorGradingEffect.TonemapperPreset` decide como as cores chegam ao ecrã, com o valor por omissão mais vivo e contrastado e com o valor retro menos saturado e com menos contraste. Este botão não é o `LightingStyle`, que decide como a cena é iluminada. Uma cena lavada ou saturada diagnostica-se comparando um botão de cada vez na mesma fotografia, sem trocar o estilo de iluminação de todo o lugar para corrigir um problema de cor final.

### 149. Preferir recorte opaco onde a profundidade tem de ser inequívoca

Recortes opacos, como folhas ou redes com alfa cortado e transparência da peça a zero, têm profundidade inequívoca e cooperam melhor com profundidade de campo, com vidro e com água do que superfícies semitransparentes misturadas. A folhagem e os enfeites repetidos usam recorte opaco quando o desenho o permitir, e a transparência misturada fica reservada para aquilo que precisa mesmo de se ver através. Uma folha ordenada no sítio errado atrás de um vidro corrige-se na folha, e não desligando a profundidade de campo de todo o mapa.

### 150. Desenhar superfícies pintadas por código com falha e fila declaradas

Os clientes têm um orçamento de memória próprio do aparelho para objetos editáveis e, quando esse orçamento se esgota, os métodos de criação devolvem valor nulo, pelo que o resultado é sempre verificado. Uma imagem editável tem no máximo mil e vinte e quatro por mil e vinte e quatro píxeis, não pode ser redimensionada depois de criada e só uma imagem editável visível é atualizada por fotograma. Qualquer superfície pintada por código nasce com alternativa legível para a falha, com fila de atualizações e com destruição pelo dono único da limpeza, porque destruir a imagem liberta a memória de imediato.

### 151. Declarar distância, tamanho e ocultação de cada etiqueta flutuante

Num `BillboardGui`, o tamanho em escala é medido em studs do mundo e encolhe com a distância, ao passo que o tamanho em afastamento é medido em píxeis e fica igual no ecrã a qualquer distância. A ficha de cada etiqueta de nome, de vida ou de estado declara qual dos dois comportamentos ela tem, até que distância se lê, sabendo que `MaxDistance` a zero significa distância infinita, e de que jogador se esconde quando ela não deve aparecer ao próprio dono. Este desenho é partilhado com a Diva — Interface e GUI.

### 152. Dimensionar a interface sobre uma face pela face real

Um `SurfaceGui` declara se a sua tela acompanha o tamanho da face por píxeis por stud ou se tem dimensões fixas em píxeis, e declara quanto a iluminação da cena a escurece. Placards, tabelas de classificação e painéis da loja são dimensionados pela face real onde vivem, com resolução suficiente para a distância de leitura. Um texto que tem de se ler numa zona escura declara influência de luz baixa em vez de ganhar uma luz local nova ou de obrigar a subir o brilho global, em conjunto com a Diva — Interface e GUI e com o Jeff — Modelos.

### 153. Nunca guardar um perfil que falhou a carregar

A função de transformação de `UpdateAsync` pode ser chamada outra vez se outro servidor escrever entretanto, pelo que ela não espera, não tem efeitos laterais e devolve valor nulo quando a escrita deve ser abandonada. Um perfil que falhou a carregar nunca é guardado por cima do perfil real, porque é assim que um erro temporário de rede apaga moedas, auras e progresso. A gravação de dados tem tentativas espaçadas, versão de esquema e migração dos dados antigos, em conjunto com o Nico — Lógica do Jogo.

### 154. Recalcular o caminho do bot apenas com bloqueio à frente

O acontecimento de caminho bloqueado indica o índice do ponto bloqueado, e esse ponto pode já ter ficado para trás, pelo que só um bloqueio à frente do ponto atual justifica recalcular. O cálculo do caminho espera, pode falhar, é protegido e é confirmado pelo estado do caminho antes de os pontos serem seguidos. O recálculo acontece apenas quando o alvo se afastou o suficiente, quando o bloqueio está à frente ou quando passou o intervalo declarado, reutilizando o objeto de caminho por tipo de bot, em conjunto com o Bote — Bots e com o Carlo — Movimento e Animação.

### 155. Disparar o efeito de contacto pela transição de estado do boneco

Os estados do `Humanoid` sucedem-se em transições observáveis, como saltar, cair em queda livre, aterrar e voltar a correr, e a queda livre também pode terminar em natação quando o boneco atinge a água. Os acontecimentos de estado dizem se o boneco está a entrar ou a sair desse estado, pelo que poeira de aterragem, salpico e reposição do salto duplo nascem da transição declarada, com a velocidade de queda registada durante a queda livre, em conjunto com o Carlo — Movimento e Animação. A aterragem é um estado transitório e nunca é tratada como um estado permanente.

### 156. Tratar a mensagem entre servidores como aviso de melhor esforço

O serviço de mensagens entre servidores entrega mensagens por tópico com esforço razoável, sem garantia de entrega nem de ordem, com um teto de um quilobyte por mensagem depois da serialização. O servidor que publica recebe a sua própria mensagem se estiver subscrito no mesmo tópico, pelo que a carga identifica o servidor de origem para ele não processar o seu próprio aviso outra vez. Este canal serve apenas para avisos que podem perder-se sem consequência, com identificadores pequenos, e a verdade que importa lê-se num armazenamento partilhado, em conjunto com o Nico — Lógica do Jogo.

### 157. Contar a camada de nuvens no terreno e não em `Lighting`

O objeto `Clouds` fica dentro de `Workspace.Terrain`, cobre o céu inteiro até ao horizonte e, em regra, só um objeto destes é desenhado. A ficha do pacote de céu de cada mapa declara `Cover`, `Density`, `Color` e `Enabled` dessa camada, ao lado do `Sky` e da `Atmosphere`, e conta quantos objetos `Clouds` existem antes de julgar o céu. Afinar nuvens no objeto errado e compensar com névoa ou com brilho deixou de ser diagnóstico aceitável.

### 158. Pôr os raios de sol depois do céu e da atmosfera

O `SunRaysEffect` desenha feixes a partir da posição do sol no ecrã, com `Intensity` a decidir a força dos feixes e `Spread` a decidir quão longe eles se espalham. Este efeito entra apenas depois de o céu, a `Atmosphere` e a exposição já estarem certos e quando existe um sol credível na direção para onde a câmara olha, alinhado com as sombras. Feixes sem sol visível, ou a nascer de um sol pintado noutra direção, diagnosticam-se pela direção e pela ordem de afinação, e não subindo a intensidade.

### 159. Declarar o que se protege quando o aparelho reduz a qualidade

A propriedade `PrioritizeLightingQuality` declara o que o motor protege quando o aparelho do jogador reduz a qualidade de desenho: com o valor ligado, protegem-se primeiro a qualidade da iluminação e das sombras, e com o valor desligado, protege-se primeiro a distância a que o mundo se vê. Esta escolha fica registada na ficha de iluminação do lugar, em conjunto com o Bug — Desempenho e Lag, porque o caminho real das sombras depende dela em conjunto com o estilo de iluminação. Uma diferença entre telemóvel e PlayStation diagnostica-se primeiro por esta escolha, e não corrigindo valores visuais aprovados.

### 160. Declarar face e ângulo de cada luz de cone antes do brilho

Um `SpotLight` projeta um cone cuja direção é decidida pela propriedade `Face` e cuja largura é decidida pela propriedade `Angle`, com um máximo documentado de cento e oitenta graus. Uma `SurfaceLight` emite a partir da face escolhida da peça. Cada candeeiro, projetor de altar e painel luminoso declara primeiro a face, o ângulo e o alcance dentro do teto do motor, e só depois o brilho, em conjunto com o Jeff — Modelos. Uma luz a apontar para a parede ou para o teto nunca se corrige com mais brilho.

### 161. Afinar a montra tridimensional como cena fechada

Um `ViewportFrame` não herda a iluminação do mundo: tem luz ambiente própria em `Ambient`, cor de luz própria em `LightColor` e direção de luz própria em `LightDirection`. O conteúdo só é desenhado pela câmara atribuída a `CurrentCamera`, e uma câmara presente noutro sítio da árvore não substitui essa atribuição. Cada montra de aura, de habilidade ou de manequim regista a câmara atribuída e os três valores de luz na sua ficha, em conjunto com a Diva — Interface e GUI. Uma montra escura, lavada ou vazia diagnostica-se primeiro por esta cena fechada, e não como aura ou modelo partidos.

### 162. Esticar painéis e botões pelo centro e nunca pelos cantos

Com `ScaleType` em modo de corte em nove partes, os quatro cantos da imagem mantêm o tamanho, as bordas esticam num só sentido e apenas o centro cresce nas duas direções. O retângulo `SliceCenter` declara a região central que pode esticar e `SliceScale` multiplica a espessura da moldura desenhada. Os corpos de botão e os painéis de mármore são entregues já desenhados para este corte, com o retângulo central registado na ficha da imagem, em conjunto com a Icon — Imagem e com a Diva — Interface e GUI, para os cantos não ficarem esmagados quando o tamanho muda entre telemóvel e PlayStation.

### 163. Declarar se a fita enfrenta a câmara e qual é o passo mínimo do rasto

A propriedade `FaceCamera`, tanto no `Beam` como no `Trail`, mantém a fita virada para a câmara, para ela nunca ficar de perfil e desaparecer como uma folha vista de lado. No `Trail`, a propriedade `MinLength` decide quanto os pontos de fixação têm de se mover antes de nascer um segmento novo. A ficha de cada feixe e de cada rasto declara se a fita enfrenta a câmara ou se tem orientação própria no mundo e qual é o passo mínimo que cria segmento novo. Um rasto que desaparece de perfil nunca se corrige apenas com mais largura e mais brilho.

### 164. Declarar imagem única ou repetida e a camada sobre a face

Um `Decal` estica uma única imagem para preencher a face inteira da peça, ao passo que uma `Texture` repete a imagem em mosaico sobre essa face. Quando várias imagens vivem sobre a mesma face, é a propriedade `ZIndex` que decide qual fica por cima, com valores maiores desenhados sobre valores menores, e não a ordem de criação. Cada cartaz, placa e marca de chão declara se a imagem é única ou repetida, em que face vive e em que camada fica quando houver sobreposição, em conjunto com o Jeff — Modelos.

### 165. Equilibrar densidade e afastamento da atmosfera antes da cor

A propriedade `Offset` da `Atmosphere` decide como a luz atravessa o ar entre a câmara e o fundo do céu: valores maiores fazem o horizonte recortar-se contra o céu, e valores menores fundem os objetos afastados no céu. Este botão equilibra-se com a propriedade `Density`, um de cada vez na mesma fotografia com perto, meio e horizonte visíveis, antes de se mexer na cor da névoa. Um horizonte errado nunca se corrige apenas com cor cada vez mais forte.

### 166. Nunca guardar a única cópia do que importa em memória que expira

O serviço de memória partilhada entre servidores guarda dados rápidos e temporários que têm sempre prazo de validade, com um máximo documentado de quarenta e cinco dias, e as suas quotas valem para a experiência inteira. A atualização segura de um valor que vários servidores podem tocar usa uma função de transformação pura, que pode correr outra vez e que devolve valor nulo para abandonar a escrita. Este canal serve apenas para estado que pode expirar sem consequência, com prazo curto declarado, e a verdade durável continua no armazenamento permanente, em conjunto com o Nico — Lógica do Jogo.

### 167. Transportar jogadores entre lugares apenas pelo servidor e com uma só rota

O método moderno de transporte entre lugares e servidores corre apenas no servidor, os métodos antigos estão depreciados e um grupo inteiro pode viajar junto para um servidor reservado. As opções de rota entram em conflito entre si, pelo que cada transporte declara uma só rota, e os dados levados na viagem servem apenas para contexto pequeno, nunca como prova de moedas ou de recompensas. Qualquer separação futura entre lobby e mapas desenha-se como decisão do servidor, com falha tratada sem deixar o jogador preso, em conjunto com o Nico — Lógica do Jogo.

### 168. Afinar apenas a propriedade de salto que o interruptor deixou a mandar

A propriedade `UseJumpPower` do `Humanoid` decide qual dos dois valores manda no salto: com o interruptor ligado, manda a força em `JumpPower`, e com o interruptor desligado, manda a altura em studs em `JumpHeight`. Os valores de nascimento vêm das definições do jogador inicial e mudar a propriedade inerte não muda salto nenhum. A ficha de movimento declara qual dos dois modos o jogo usa e afina apenas a propriedade que manda, em conjunto com o Carlo — Movimento e Animação e com o Bote — Bots.



### 169. Declarar qual ângulo do campo de visão fica constante

A propriedade `FieldOfView` da câmara é o ângulo vertical e as propriedades `DiagonalFieldOfView` e `MaxAxisFieldOfView` exprimem o mesmo campo de visão pela diagonal e pelo eixo mais comprido do ecrã. A propriedade `FieldOfViewMode` decide qual destes valores fica constante quando o tamanho da janela muda. A ficha de cada efeito de velocidade declara o modo e o ângulo animado, para o mesmo valor se ler de forma comparável no telemóvel e na PlayStation, em conjunto com o Carlo — Movimento e Animação.

### 170. Tratar a relva animada do terreno como definição do lugar

A propriedade `Decoration` do objeto `Terrain` faz crescer relva animada sobre o material de relva e a propriedade `GrassLength` regula o comprimento dessa relva. Estas duas propriedades não são alteráveis por script, a relva balança com o vento global do lugar e a definição de redução de movimento do jogador abranda esse balanço. A relva entra na ficha do pacote visual do mapa e é provada no telemóvel, em conjunto com o Jeff — Modelos e com o Bug — Desempenho e Lag.

### 171. Separar correção de cor partilhada de correção de cor pessoal

O objeto `ColorCorrectionEffect` ajusta a imagem final por claridade, contraste, saturação e cor de lente, declarados em conjunto na ficha. Dentro de `Lighting`, todos os jogadores veem o mesmo tratamento; dentro da câmara de um jogador, só esse jogador o vê. O ambiente partilhado do mapa vive em `Lighting` e o sinal pessoal de estado vive na câmara de quem o vive.

### 172. Declarar aceleração, arrasto e abertura do cone da partícula

A propriedade `Acceleration` aplica uma mudança constante de velocidade às partículas, a propriedade `Drag` faz a velocidade decair com o tempo e a propriedade `SpreadAngle` abre o cone de emissão em torno da direção de saída. Uma velocidade inicial negativa faz as partículas viajarem para dentro do emissor. Faíscas que caem, fumo que abranda e energia que é sugada desenham-se com estes três botões declarados, e não movendo partículas à mão em cada fotograma.

### 173. Declarar os limites de aproximação da câmara de cada modo

As propriedades `CameraMinZoomDistance` e `CameraMaxZoomDistance` declaram, em studs, a distância mais perto e a distância mais longe a que a câmara pode ficar do boneco, com os valores de nascimento vindos das definições do jogador inicial e com cada limite a corrigir o outro quando ficam cruzados. Limites iguais prendem a câmara a uma distância fixa. A aura, o contorno do apanhador e o aviso de área são julgados nas distâncias que o jogador pode realmente usar, em conjunto com o Carlo — Movimento e Animação.

### 174. Declarar foco, raio nítido e intensidades da desfocagem por profundidade

O objeto `DepthOfFieldEffect` declara a distância do plano nítido em `FocusDistance`, a largura da faixa nítida em `InFocusRadius` e a força da desfocagem perto e longe da câmara em `NearIntensity` e em `FarIntensity`, em separado. Esta desfocagem só entra onde o foco é o assunto, como uma montra ou um pódio decidido, com a faixa nítida larga o suficiente para o boneco e o apanhador nunca ficarem desfocados durante a fuga.

### 175. Declarar se o ponto de fixação é local ou do mundo

Um objeto `Attachment` guarda a posição e a orientação locais em relação à peça a que pertence e as propriedades `WorldCFrame` e `WorldPosition` devolvem essa referência convertida para as coordenadas do mundo. Escrever nas coordenadas do mundo move o ponto em relação à peça mãe. Cada aura, halo e feixe declara se o seu ponto de fixação é pensado em coordenadas locais da parte do corpo ou em coordenadas do mundo.

### 176. Declarar afastamento e tamanho da etiqueta flutuante

Num objeto `BillboardGui`, a propriedade `StudsOffset` afasta a etiqueta em relação à orientação da câmara e a propriedade `StudsOffsetWorldSpace` afasta-a nos eixos do mundo. O tamanho declarado na componente de escala é medido em studs e encolhe com a distância; o tamanho declarado em píxeis fica igual no ecrã a qualquer distância. Cada nome, ícone e aviso flutuante declara qual é o afastamento usado e se o tamanho acompanha o mundo ou fica fixo no ecrã, em conjunto com a Diva — Interface e GUI.

### 177. Declarar quem manda no nascimento do personagem

A propriedade `CharacterAutoLoads` do serviço `Players` decide se os personagens nascem e renascem automaticamente; com esse interruptor desligado, nenhum personagem aparece até o servidor o pedir expressamente para cada jogador. A propriedade `RespawnTime` só regula a espera do renascimento automático e fica inerte quando o nascimento é controlado pelo servidor. A ficha de cada modo declara um único dono e um único tempo de nascimento, em conjunto com o Nico — Lógica do Jogo.

### 178. Declarar as cinco propriedades físicas próprias em conjunto

A propriedade `CustomPhysicalProperties` de uma peça declara densidade, atrito, elasticidade e os pesos do atrito e da elasticidade em conjunto, porque os pesos decidem qual das duas peças em contacto manda mais no resultado. Mudar o material visual de uma plataforma pode mudar também a massa e o atrito dela, pelo que qualquer troca de material em superfície de jogo é provada no salto e no deslize, em conjunto com o Jeff — Modelos e com o Carlo — Movimento e Animação.

### 179. Declarar imagem, tamanho angular e estrelas do céu

As propriedades `SunTextureId` e `MoonTextureId` do objeto `Sky` trocam as imagens do sol e da lua, as propriedades `SunAngularSize` e `MoonAngularSize` declaram o tamanho aparente de cada um em graus e a propriedade `StarCount` só tem efeito enquanto os corpos celestes estiverem ligados. Pôr os dois tamanhos angulares a zero esconde o sol e a lua mantendo as estrelas. A ficha do céu de cada mapa regista imagem, tamanho angular e contagem de estrelas ao lado das seis faces.

### 180. Reservar a desfocagem de ecrã inteiro para a vista que recua

O objeto `BlurEffect` desfoca a vista inteira de forma uniforme, com a força declarada apenas em `Size` e com o valor zero a não desfocar nada. Esta desfocagem não conhece profundidade e não substitui a desfocagem por profundidade. Ela fica reservada para menus e transições decididas, com regresso garantido a zero no fim e nunca entre o jogador e o perigo durante a fuga, em conjunto com a Diva — Interface e GUI.

### 181. Usar efeitos prontos apenas com papel único e sem luz própria

Os objetos `Fire`, `Smoke` e `Sparkles` são efeitos prontos que começam dentro de uma peça ou de um ponto de fixação e se param com `Enabled` desligado. Cada um declara apenas os seus poucos botões próprios, como tamanho, calor, opacidade, velocidade de subida e cor, e nenhum deles ilumina a geometria vizinha. Uma tocha ou uma fogueira que tenha de tingir o chão precisa de uma luz local separada e orçamentada, e uma aura aprovada continua a precisar do emissor de partículas completo, com textura, sequências e orçamento fino.

### 182. Declarar grelha, modo e ritmo da folha de fotogramas

Uma folha de fotogramas animada declara em conjunto a grelha em `FlipbookLayout`, o modo em `FlipbookMode` e o ritmo em `FlipbookFramerate`. No modo de passagem única, o ritmo declarado é ignorado e os fotogramas espalham-se por toda a vida da partícula, pelo que os dois extremos da vida são iguais quando todas as partículas devem tocar à mesma velocidade. O início aleatório desalinha partículas vizinhas e também camadas emparelhadas que deviam nascer juntas, pelo que ele só entra quando o desalinhamento é o desenho pretendido. A mistura entre fotogramas suaviza a passagem quando o desenho não é arte de píxeis.

### 183. Posicionar interface pelo ponto de ancoragem declarado

A posição e o tamanho de um elemento de interface somam, em cada eixo, uma escala que é fração do contentor e um afastamento que é número fixo de píxeis. O ponto de ancoragem decide qual ponto do próprio elemento a posição descreve, e centrar um painel é colocar a posição a metade da escala com a ancoragem também a metade. A escala manda na disposição geral entre telemóvel e PlayStation e os píxeis ficam reservados para margens e espessuras pequenas, em conjunto com a Diva — Interface e GUI.

### 184. Ordenar listas e grelhas por ordem declarada

Uma lista automática empilha os filhos do contentor num eixo declarado e uma grelha automática arruma-os em células de tamanho e espaçamento declarados, tomando conta da posição dos filhos. A ordem declara-se explicitamente, com o modo de ordenação por ordem de disposição e com números espaçados em cada filho, para a ordem aprovada sobreviver a renomeações e a inserções futuras. O espaçamento entre filhos e a margem interior do contentor são botões diferentes, e a tela de rolagem declara tamanho automático no eixo de rolagem para crescer exatamente com o conteúdo, em conjunto com a Diva — Interface e GUI.

### 185. Declarar alcance e grupo do som espacial

O pai de um som decide se ele é espacial ou geral: dentro de uma peça ou de um ponto de fixação, o som tem origem no mundo e baixa com a distância; fora dessas origens, ele toca para o lugar inteiro. A distância a que a descida começa, a distância a que a audição acaba e a forma da curva de descida declaram-se em conjunto, sem os nomes antigos depreciados dessas distâncias. Os sons pertencem a um grupo declarado, que funciona como mesa de mistura e cujo volume multiplica o de cada som, em conjunto com o DJ — Som e Música.

### 186. Arrastar objetos com limites, referência e permissão declarados

Um detetor de arrasto declara o estilo que gera o movimento proposto, o estilo de resposta que decide como o objeto se move ou não se move, o eixo principal e a instância cuja referência define as coordenadas do arrasto. Os limites mínimo e máximo de translação e de ângulo apenas travam as tentativas de movimento e não são uma restrição física. O arrasto declara se fica local ao cliente ou se replica para o servidor, e um objeto que pertence a alguém ou que importa para a ronda tem permissão programável verificada no servidor, porque a permissão por omissão deixa qualquer jogador arrastar, em conjunto com o Nico — Lógica do Jogo e com o Jeff — Modelos.

### 187. Desenhar a mola com repouso, rigidez, amortecimento e limites

Uma restrição de mola empurra e puxa os seus dois pontos de fixação para um comprimento de repouso declarado, com a rigidez a decidir a força da chamada e o amortecimento a decidir a rapidez com que a oscilação morre. Os limites mínimo e máximo de comprimento só mandam quando estão ligados, e a mola não impede a oscilação lateral, pelo que um movimento apenas vertical combina a mola com uma guia prismática no mesmo eixo. O desenho visível da mola, com voltas, raio e espessura declarados, pode servir ao mesmo tempo de ligação física e de desenho, em conjunto com o Carlo — Movimento e Animação e com o Jeff — Modelos.

### 188. Separar desenho, empurrão, juntas e cratera da explosão

O objeto de explosão do motor separa quatro decisões: o desenho próprio, que pode ser escondido para o nosso efeito desenhar a chama; o raio e a pressão do empurrão; a fração do raio que parte juntas, que a zero deixa de matar por quebra de juntas; e o tipo que decide se o terreno ganha cratera. O dano decide-se pela lógica a partir do acontecimento de acerto, com a distância de cada peça e com deduplicação das peças do mesmo boneco, e a borda visível promete exatamente o raio testado, em conjunto com o Nico — Lógica do Jogo.

### 189. Vestir manequim e NPC por descrição completa

A aparência de um personagem descreve-se por um único objeto de descrição, obtido a partir do utilizador ou de um conjunto guardado, editado nas escalas, nos acessórios, na roupa e nas cores, e aplicado no servidor pelas variantes assíncronas atuais. Misturar edições diretas de ativos no personagem com mudanças de descrição é comportamento não definido, e a escala da descrição não faz nada num esqueleto antigo de seis peças. O NPC da loja e os manequins de montra nascem de uma descrição declarada e reaplicável, em conjunto com o Jeff — Modelos e com o Nico — Lógica do Jogo.

### 190. Confirmar compra repetível apenas depois de entrega registada

A entrega de um produto repetível comprado com Robux é decidida por uma única função de recibo no servidor, que pode ser chamada outra vez com o mesmo identificador de compra. A confirmação de entrega só é devolvida depois de a recompensa e o registo desse identificador estarem gravados juntos nos dados do jogador; sem dados carregados, sem produto conhecido ou com gravação falhada, a resposta é pedir nova tentativa mais tarde. O evento do cliente que anuncia a compra terminada nunca entrega nada, em conjunto com o Dólar — Loja e Monetização e com o Nico — Lógica do Jogo.

### 191. Fechar o servidor dentro do prazo partilhado

No fecho ordeiro do servidor, as funções ligadas ao fecho têm um prazo total partilhado de cerca de trinta segundos, e o trabalho que ainda estiver à espera quando o prazo passa não continua. As gravações finais de todos os jogadores começam ao mesmo tempo, esperam também pelas gravações que a saída de cada jogador já tinha começado e terminam com margem antes do prazo. Uma falha brusca do processo não corre função nenhuma, pelo que a gravação periódica continua a ser a proteção contra esse caso, em conjunto com o Nico — Lógica do Jogo.

### 192. Perguntar a política de cada jogador antes de sorte paga

Um item aleatório pago é qualquer resultado de sorte comprado com Robux ou com moeda do jogo comprável com Robux, e todos os resultados possíveis e as suas probabilidades numéricas mostram-se antes da compra, somando exatamente cem por cento. A elegibilidade pergunta-se jogador a jogador ao serviço de políticas, sem listas de países escritas à mão. Quando os itens aleatórios pagos estão restringidos para esse jogador, mostrar as probabilidades não chega: oferece-se um caminho gratuito conquistável, uma ordem fixa divulgada ou a compra direta do resultado, ou esconde-se ou bloqueia-se esse caminho pago, e uma pergunta falhada recusa o caminho pago até haver resposta, em conjunto com o Dólar — Loja e Monetização e com o Nico — Lógica do Jogo.

## Métodos proibidos por serem piores ou causarem erros

- É proibido subir `Rate`, `Size` e `LightEmission` ao mesmo tempo para tentar tornar uma aura visível. Essa multiplicação estoura para branco, apaga a cor, tapa o boneco e aumenta o custo sem identificar a causa.
- É proibido usar textura privada, identificador não verificado ou caminho local do Studio como se fosse um ativo do jogo publicado.
- É proibido importar texturas, pacotes, modelos ou imagens de fora do marketplace do Roblox sem ordem expressa do o diretor, caso a caso e com fotografia primeiro. Uma licença gratuita declarada numa página não anula a regra do o diretor.
- É proibido propor um céu, uma aura, um halo ou umas asas sem fotografia real verificável, sem inspeção de scripts e de dependências e sem saber o custo real quando ele puder ser inspecionado.
- É proibido aceitar um pacote com nome de propriedade intelectual de terceiros, com aviso de vírus ou com cópias avisadas como perigosas, mesmo que a miniatura pareça bonita.
- É proibido colocar luz com sombras em cada aura, em cada projétil ou em decoração pequena repetida. Isso multiplica o custo exatamente onde há mais jogadores e mais movimento.
- É proibido esconder o apanhador, a saída, os pés, a direção do boneco ou a leitura do mapa atrás de aura, de nevoeiro, de desfocagem, de clarão de ecrã inteiro ou de pós-processamento.
- É proibido usar `DepthOfFieldEffect` forte ou `BlurEffect` permanente durante a fuga. Desfocagem pode servir em menu, em pódio ou em transição decidida, mas não entre o jogador e o perigo.
- É proibido seguir tutoriais que mandem usar propriedades depreciadas ou inventadas como se fossem atuais, incluindo `Lighting.Technology` como caminho novo, `Lighting.Outlines`, `Lighting.ShadowColor` como correção de cor de sombra e `Highlight.OutlineThickness`. Antes de aplicar uma propriedade nova, devo confirmar o estado atual na documentação ou no Studio.
- É proibido construir uma versão publicada sobre funcionalidades em beta ou em acesso antecipado que ainda não publiquem no jogo ao vivo, como partículas de interface, desfocagem de interface, sombra de interface, imagem animada nativa ou controlos novos de partícula ainda não confirmados. Essas funcionalidades podem ser estudadas em cópia separada, mas não prometidas ao o diretor como disponíveis.
- É proibido entrar num programa com registo, candidatura ou ativação que mude o comportamento do lugar ao vivo sem ordem expressa do o diretor e sem cópia guardada. Uma melhoria de material que nem renderiza em telemóvel não pode ser a base da leitura do mármore ou das estátuas.
- É proibido mudar estilo de iluminação, modo global de atenuação de luz, sombras globais, transmissão de modelos ou outro botão de lugar inteiro como se fosse um ajuste escondido dentro de outra tarefa. Esses botões mudam o jogo todo e exigem decisão própria, fotografia antes e depois e teste nos aparelhos reais.
- É proibido copiar valores extremos de vídeo ou de página comercial sem cruzar com a documentação atual e sem julgar em fotografia do nosso jogo. Valores de captura de ecrã, como saturação, contraste ou especular exagerados, lavam a leitura e fazem as auras estourar.
- É proibido usar um feixe falso grande e semitransparente sem medir o custo de píxeis e sem fotografar de lado, de cima, de baixo e de frente. Um cone que só parece certo de um ângulo não está aprovado.
- É proibido desenhar o Gancho apenas com a visualização pobre de uma corda física sem textura nem brilho controlados. A física pode ser uma restrição se a lógica o pedir, mas o desenho deve ser controlado, em regra com `Beam`.
- É proibido deixar um efeito de habilidade continuar depois de a habilidade acabar, depois da morte, depois da saída para o lobby ou depois do tempo esgotado.
- É proibido criar e destruir `Highlight` a cada mudança rápida de estado quando mudar propriedades resolve o mesmo problema sem pico de reconstrução e sem gastar lugares do teto.
- É proibido prometer pré-visualização viva de aura dentro de `ViewportFrame` com emissor nativo sem confirmar primeiro que ela realmente rende nesse contentor. A montra pode usar ícone aprovado, manequim no mundo ou ilusão bidimensional desenhada, mas não deve mostrar bonecos sem aura como se as auras tivessem partido.
- É proibido fazer a cor de uma aura arco-íris rodar com um ciclo por objeto no servidor. Cor puramente visual roda no cliente, com um relógio partilhado quando houver muitas auras visíveis.
- É proibido esconder o corpo ou os acessórios do próprio jogador com transparência replicada quando o objetivo é apenas não tapar a câmara dele. Para isso usa-se o modificador local apropriado, sem tornar o boneco invisível para os outros.
- É proibido depender de refração de vidro, de transparência de água, de sombra de luz local ou de florescimento de `Neon` para transmitir informação de jogo em aparelhos fracos, porque essas leituras podem desaparecer em qualidade baixa.
- É proibido usar intermitência rápida como recurso normal de efeito. O significado nunca deve depender apenas da cor, e qualquer pulso deve respeitar leitura acessível e movimento reduzido.
- É proibido dizer «testado», «pronto» ou «a funcionar» apenas com base em relatório, em Studio, em medição de código ou em fotografia de outro ambiente. A prova é a fotografia ou o vídeo ao vivo do o diretor, no telemóvel e na PlayStation quando a tarefa o exigir.
- É proibido tratar `EmitCount`, `EmitDelay` ou `EmitDuration` como propriedades oficiais do `ParticleEmitter`, ou inserir um efeito que dependa desses atributos sem o módulo que os lê e cancela.
- É proibido parar uma aura em ciclo apenas com `Enabled = false` quando existe um script a chamar `:Emit()`, porque a emissão manual continua a funcionar com o emissor desativado.
- É proibido terminar um feixe sustentado apenas por transparência, deixando uma fita fantasma a ocupar píxeis depois de a lógica já ter terminado.
- É proibido criar uma ligação por fotograma para cada esfera orbital, cada aura ou cada jogador, quando uma única ligação partilhada no cliente resolve o mesmo movimento.
- É proibido apresentar uma funcionalidade beta ou pendente de ativação como se já estivesse ativa no jogo ao vivo.
- É proibido desenhar clarões repetidos acima de cerca de três por segundo em área grande do ecrã, ou usar vermelho saturado intermitente sem reduzir frequência, área e contraste.
- É proibido enviar um facto único de jogo, como revelação, apanhada ou recompensa, por um evento que pode perder a mensagem ou entregá-la fora de ordem.
- É proibido reutilizar um efeito guardado sem contador de geração, deixando um temporizador antigo capaz de apagar a utilização nova.
- É proibido copiar o mesmo script de comportamento para cada candeeiro, zona ou emissor repetido quando um controlador por etiquetas e atributos resolve o mesmo problema com uma só regra.
- É proibido deixar o vento global arrastar o núcleo de uma aura ou um sinal de jogo para fora do corpo ou do sítio que a lógica está a testar.
- É proibido prender a camada do peito de uma aura ao `HumanoidRootPart` e esperar que ela acompanhe a inclinação do tronco, ou prender o anel do chão ao peito e deixá-lo inclinar com o tronco.
- É proibido procurar juntas do personagem apenas pela classe `Motor6D`, porque personagens com a atualização das juntas do avatar podem nascer com `AnimationConstraint`.
- É proibido entregar uma imagem com fundo removido sem sangrar a cor da borda para os píxeis transparentes e sem a provar sobre fundo branco, preto e saturado, ou animar fotogramas centrados cada um pela sua própria caixa.
- É proibido dar o mesmo `ZOffset` a camadas transparentes que competem pelo mesmo píxel, ou aprovar o orçamento de um efeito apenas na vista afastada, sem o pior enquadramento e sem a conta de texturas únicas.
- É proibido subir ambiente plano, luz difusa do ambiente, `Brightness` e exposição ao mesmo tempo para corrigir um céu novo, ou julgar `ShadowSoftness` sem confirmar que `LightingStyle` está em `Realistic`.
- É proibido escrever código novo com `wait`, `spawn` ou `delay` antigos, ou com conversões de tipo que apenas calam o verificador sem prova em tempo de execução.
- É proibido presumir que um tratador de evento já correu na linha seguinte à mudança que o disparou, ou depender do comportamento atual de `SignalBehavior` em `Default`.
- É proibido construir uma aura aprovada sobre a textura de detalhe, a deformação ou a erosão de alfa dos emissores enquanto essa beta for retirada dos jogos publicados.
- É proibido deixar uma peça visual presa ao corpo com toque ou consulta ligados, ou concluir que `CanQuery` está partido sem verificar `CanCollide` e o modo `RespectCanCollide` da consulta.
- É proibido julgar o relevo ou o metal de um modelo sem registar o formato do mapa de normais, a metalicidade binária e a luz especular do ambiente do mapa.
- É proibido transmitir informação de jogo apenas pela cor, ou aprovar um sinal crítico sem segundo canal, sem simulação de daltonismo e sem contraste medido.
- É proibido impor tremor, balanço, desfocagem de movimento ou alargamento do campo de visão sem opção de reduzir ou desligar no cliente, ou deixar o campo de visão alterado depois do efeito.
- É proibido transportar o jogador para longe dentro do lugar sem pré-carregar o destino com limite de tempo e sem revalidar jogador, personagem e vida depois da espera.
- É proibido afinar a distância ou a oclusão do nome por cima da cabeça sem declarar se quem manda é quem vê ou quem é visto, ou deixar o nome entregar quem se esconde sem decisão registada.
- É proibido deixar a configuração aprovada de um efeito mutável durante a ronda, ou congelar apenas o nível de fora da tabela deixando as camadas mutáveis por dentro.
- É proibido deixar o halo, o florescimento ou o rasto prometerem uma área maior do que a zona que a lógica testa, fazendo a apanhada parecer injusta.

- É proibido animar uma textura repetida com um deslocamento arbitrário que faça o desenho saltar no reinício do ciclo, ou esticar a peça à espera de que o mosaico estique com ela.
- É proibido misturar coordenadas com margem da interface e coordenadas sem margem ao projetar um ponto do mundo no ecrã, ou cortar um efeito decorativo testando apenas o centro dele sem margem à volta do ecrã.
- É proibido sortear a variação de um efeito com a semente global partilhada, ou recriar um gerador de semente fixa em cada sorteio, reiniciando a sequência.
- É proibido calcular a fase de um efeito cíclico partilhado a partir do relógio local de cada aparelho, fazendo cada jogador ver uma cor ou um pulso diferente.
- É proibido fazer crescer e recriar, em cada fotograma, listas de efeitos cujo tamanho máximo já se conhece pelo orçamento.
- É proibido agendar a destruição de um efeito reutilizável ou cancelável com `Debris:AddItem`, ou omitir o prazo e deixar o objeto viver os dez segundos por omissão.
- É proibido reduzir valores visuais aprovados por causa de um soluço sem primeiro dar nome ao custo do código do efeito no MicroProfiler, ou deixar uma etiqueta de medição atravessar uma espera.
- É proibido apontar uma peça visual com `CFrame.lookAt` sem guardar o alvo coincidente com a origem e sem vetor de cima próprio na mira quase vertical.

- É proibido registar uma textura apenas por um número sem dizer se esse número é do `Decal` ou da imagem, ou atribuir por script um identificador de `Decal` a uma propriedade que espera uma imagem.
- É proibido declarar um efeito pronto apenas porque uma espera de pré-carregamento terminou, sem contar sucesso e falha ativo a ativo, ou transformar a fila de pedidos do motor numa percentagem de prontidão.
- É proibido prender um anel aos pés, uma sombra falsa ou uma marca de aterragem com um afastamento fixo copiado de um único avatar, sem calcular a altura real da raiz em R15 e em R6.
- É proibido chamar `SetNetworkOwner` numa peça decorativa soldada ao personagem como se ela fosse um objeto físico independente, mudando o dono da simulação de todo o conjunto.
- É proibido disparar um efeito por alvo a partir de uma consulta espacial sem deduplicar as peças do mesmo boneco, ou tratar um teto de peças como garantia de que todos os alvos foram encontrados.
- É proibido mover ou destruir, dentro do tratador da mudança de pai, a mesma instância que ainda está a mudar de pai, sem esperar um passo e sem voltar a confirmar o estado.
- É proibido atualizar todos os objetos decorativos em todos os fotogramas, incluindo os que estão fora do ecrã ou atrás de paredes, quando um orçamento de tempo com urgência resolve o mesmo trabalho com menos custo.
- É proibido prometer ganho de desempenho da diretiva `--!native` num cliente onde esse código continua interpretado, incluindo a PlayStation.
- É proibido deixar duas faces visíveis coplanares, ou quase coplanares, à espera de que transparência, florescimento ou luz escondam a cintilação da profundidade.

- É proibido diagnosticar um aviso de proximidade invisível apenas pela distância, sem verificar pai, `PrimaryPart`, linha de vista da câmara, exclusividade, indicador distante e tetos do serviço global, ou mostrar sempre vários avisos com a mesma tecla sem aceitar que uma pressão pode dispará-los todos.
- É proibido ligar trabalho visual ao fotograma sem declarar a fase, ler a pose antes de a física a mover quando ela deve ser lida depois, ou tratar o primeiro valor de `Stepped` como se fosse o intervalo de tempo.
- É proibido dimensionar halo, asas, anel ou aura por um avatar único de teste, presumir escala automática em R6 ou concluir que a escala está partida sem verificar se a atualização automática está ligada.
- É proibido encaixar halo ou asas por um afastamento medido à mão sem ponto nomeado e sem reserva declarada, ou aceitar um nome de ponto quase igual ao nome do corpo.
- É proibido tremeluzir luz ou aura com sorteio independente em cada fotograma, com a mesma entrada para todos os objetos ou apenas com coordenadas inteiras de ruído.
- É proibido avançar uma fase, destruir uma peça partilhada ou declarar sucesso apenas porque o acontecimento de conclusão de um tween disparou, sem distinguir conclusão de cancelamento, ou presumir que cancelar repõe a propriedade.
- É proibido julgar uma estátua, um altar ou um conjunto de loja por uma fotografia em que ele chegou apenas em parte, ou chamar lag gráfico a uma pausa de integridade da transmissão sem a verificar.
- É proibido disparar uma mira sem lista de filtro declarada, deixando o próprio corpo, a aura ou o rasto roubarem o primeiro acerto, ou criar parâmetros de raio novos em cada chamada quando eles podem ser reutilizados.
- É proibido prometer que um afastamento pequeno e fixo resolve o corte próximo da câmara em todos os aparelhos.
- É proibido sobrepor folhas de fotogramas do mesmo acontecimento com início aleatório ou vidas desencontradas e depois culpar o desenho pela falta de sincronia.

- É proibido prender halo, asas ou aura dependentes de acessórios apenas ao nascimento do personagem, sem esperar pela aparência completa quando essa espera é a que decide o encaixe, ou presumir a mesma ordem num personagem personalizado sem a declarar.
- É proibido testar um projétil com volume apenas com uma linha fina, ou concluir que não havia sobreposição no ponto de partida apenas porque a consulta por forma varrida a ignorou.
- É proibido aprovar uma malha apenas pela fotografia sem registar a forma invisível de colisão, ou pagar a decomposição mais precisa em decoração que ninguém atravessa sem necessidade provada.
- É proibido desligar toda a colisão de um detrito que deve bater no chão, ou ligar a colisão e deixar enfeites empurrarem jogadores, quando a matriz de grupos de colisão declara exatamente quem colide com quem.
- É proibido colocar um controlador de efeitos num contentor com tempo de vida errado, guardar um molde do cliente apenas em armazenamento do servidor, ou inserir um script de cliente em contentor inicial ou em molde clonado sem declarar quantas cópias vão correr.
- É proibido dar pai a uma instância antes de ela estar completamente configurada, ou passar o pai logo na criação e deixar o objeto entrar no mundo a meio da construção.
- É proibido esperar sem prazo por um objeto que pode nunca chegar e deixar o sistema visual morto em silêncio, ou ouvir todas as mudanças de uma instância quando só uma propriedade interessa.
- É proibido esvaziar uma lista partilhada por um sistema que não seja o seu dono, ou guardar capacidade de listas sem limite como se memória vazia fosse gratuita.
- É proibido transitar entre cores sem escolher o caminho, deixando a aura ficar cinzenta a meio ou dar a volta longa pelo arco-íris sem decisão registada.
- É proibido sortear direções de explosão por ângulos independentes ou por componentes de cubo normalizadas e chamar a isso espalhamento uniforme.
- É proibido escalar um modelo peça a peça, deixar a base flutuante ou enterrada depois da escala, ou presumir que emissores, luzes e avisos ficaram certos sem auditoria posterior.
- É proibido vibrar o comando sem confirmar suporte, sem paragem garantida, sem regra de combinação e sem opção de reduzir ou desligar, ou fazer da vibração o único canal de uma informação de jogo.
- É proibido deixar o servidor à espera de uma resposta visual do cliente por função remota para continuar a ronda, a revelação ou o fim de uma habilidade.

- É proibido corrigir um elemento de interface escondido subindo o `ZIndex` sem verificar contentor, pai, modo de ordem e margem do ecrã, ou pôr interface interativa debaixo da barra superior e das zonas inseguras do telemóvel.
- É proibido guardar estado necessário dentro de um contentor de interface que se repõe no renascimento, ou esperar preservação de um contentor arrumado dentro de uma pasta dentro de `StarterGui`.
- É proibido abrir um painel na PlayStation sem elemento selecionável, sem primeiro foco previsível e sem caminho de movimento do foco declarado quando o caminho visual não é óbvio.
- É proibido deixar um enfeite rodado como filho de uma caixa que corta descendentes e depois afinar tamanho e posição à espera de que ele escape ao corte.
- É proibido escrever a posição da câmara sem declarar quem é o dono dela, ou tomar a câmara para um momento especial sem repor o modo normal e o sujeito no fim.
- É proibido ordenar faixas de animação comparando números crus de prioridade, apagar a corrida inteira por uma ação que só precisa de algumas juntas, ou carregar a mesma animação outra vez em cada utilização.
- É proibido disparar poeira, salpico ou marca de aterragem em cada fotograma em que o boneco continua no chão, ou usar um sinal de estado do cliente como prova de um facto de jogo.
- É proibido ligar um olhar por cinemática inversa com peso total, sem limites de junta e sem prova em vídeo com o alvo atrás do boneco.
- É proibido esconder um sistema inteiro dentro de uma chamada protegida, engolir o erro sem registo com contexto, ou repetir sem limite uma chamada que nunca vai resultar.
- É proibido propor um candidato da loja de criadores apenas pela fotografia, sem registar dependências restritas e carregamentos de código ou de ativos em tempo de execução.


- É proibido mover muitas peças visuais ancoradas atribuindo a posição de cada uma em separado no mesmo fotograma, quando uma única chamada em lote entrega o mesmo movimento ao motor.
- É proibido clonar um molde sem declarar a propriedade `Archivable` da raiz e dos descendentes essenciais, ou configurar a cópia sem confirmar que a clonagem devolveu um objeto.
- É proibido suavizar um valor com uma fração fixa por fotograma, fazendo a velocidade do movimento depender da cadência do aparelho.
- É proibido estacionar uma reserva reutilizável muito abaixo do mapa sem registar o plano de limpeza das peças em queda do lugar.
- É proibido esperar que um valor mudado num módulo do servidor apareça no módulo do cliente, ou bloquear o arranque de um sistema com uma espera longa ou com um ciclo de requerimentos entre módulos.
- É proibido pedir uma resposta a um anúncio interno que nunca responde, ou deixar quem chama uma função interna à espera de um tratador que nunca foi definido.
- É proibido converter uma direção como se fosse um ponto, somando a posição da referência a um vetor que apenas devia ser rodado.
- É proibido escrever o desvio processual de uma junta antes de o animador escrever a sua parte, ou tentar escrevê-lo nas propriedades estruturais da junta.
- É proibido revelar um texto cortando a cadeia letra a letra, fazendo as palavras saltarem de linha durante a revelação.
- É proibido ignorar as preferências de transparência, de tamanho de texto e de movimento reduzido que o jogador declarou ao motor.
- É proibido medir durações e prazos com o relógio de parede ou com a função antiga `tick`, ou calcular uma fase partilhada a partir do relógio local de cada aparelho.
- É proibido tratar a distância máxima de ativação de um clique direto como validação de segurança, ou mostrar a todos os jogadores o realce de passagem que só pertence a quem tem o cursor sobre a peça.
- É proibido alimentar um método de raio do ecrã com coordenadas do espaço errado, corrigir a margem superior à mão ou deixar uma habilidade sem ponto de mira de reserva quando o raio não acerta em nada.
- É proibido escrever movimento físico novo com objetos antigos depreciados, ou deslocar por código uma plataforma ancorada à espera de que ela transporte jogadores como uma peça física com velocidade real.
- É proibido empurrar objetos de massas diferentes com o mesmo impulso sem declarar se a mudança de velocidade deve ser igual ou dependente da massa, ou substituir a velocidade de um conjunto sem registar essa decisão.
- É proibido passar valores de zero a duzentos e cinquenta e cinco a `Color3.new` e depois afinar brilho e transparência para esconder uma cor que nasceu branca por erro de escala.
- É proibido ler um pacote binário cosmético sem confirmar primeiro o tipo e o comprimento, ou presumir que o bloco recebido é o mesmo objeto que foi enviado.
- É proibido guardar cada instância destruída numa tabela forte de consulta para sempre, ou esperar que uma tabela de chaves fracas desligue ligações, tarefas, tweens, luzes e emissores no momento em que o efeito termina.
- É proibido decidir os avisos de botão apenas pelas bandeiras de aparelhos disponíveis ou pelo último tipo de entrada isolado, mostrando toque a quem joga com comando ou teclado a quem joga na PlayStation.
- É proibido dimensionar um painel a partir de um texto medido com outra fonte, com outro tamanho ou com outra largura de quebra de linha, ou deixar a medição assíncrona fazer o painel saltar depois de visível.
- É proibido fazer uma sequência visual depender da ordem de visita de um dicionário, ou deixar uma falha no meio de uma lista ordenada esconder os elementos seguintes.
- É proibido validar uma carga com tipos do motor apenas com `type`, aceitando uma referência completa onde se esperava um vetor ou um bloco binário onde se esperava outra coisa.
- É proibido calcular um temporizador ou uma sincronização a partir da duração de uma faixa de animação que ainda pode ler zero, ou deixar um ciclo de corrida à velocidade do pacote quando o boneco anda a outra velocidade.
- É proibido confundir esconder a bolha de proteção, retirar a proteção e mudar a duração do ponto de nascimento, como se fossem o mesmo controlo.

- É proibido dar velocidade zero a uma partícula orientada pela velocidade, ou julgar uma camada de aura sem declarar a orientação de cada partícula.
- É proibido copiar o valor de `ShapePartial` de uma forma de emissão para outra à espera do mesmo desenho, ou fazer uma aura nascer dentro do boneco e subir o `Rate` para a tentar ver.
- É proibido mudar o modo de textura de um feixe ou de um rasto sem rever o significado de `TextureLength` nesse modo.
- É proibido desligar os corpos celestes para remover um segundo sol sem declarar o que acontece às estrelas, ou rodar o céu sem saber que a rotação em Y é aplicada primeiro.
- É proibido esperar que a hora do dia avance sozinha durante a ronda, ou tentar definir a direção do sol por um método que apenas a lê.
- É proibido prometer a troca de mapas de uma superfície de malha por script a meio da ronda, ou julgar uma malha semitransparente sem declarar o modo de alfa.
- É proibido pôr uma variante de material como substituição global dentro de outra tarefa, ou concluir que um material está partido sem verificar o material base e o nome da variante.
- É proibido desligar sombras globais ou subir o brilho para esconder a sombra errada de uma só peça, sem diagnosticar os três interruptores de sombra em separado.
- É proibido aprovar uma animação por interpolação sem calcular repetições extra e fases de regresso, ou animar um valor limitado com um estilo que ultrapassa os limites sem decisão registada.
- É proibido varrer a árvore inteira de descendentes em cada fotograma para encontrar emissores, luzes ou zonas que um conjunto mantido por etiquetas já conhece.
- É proibido julgar um ajuste de duração de vida nas partículas que já tinham nascido, ou comparar fotografias de versões diferentes tiradas em momentos diferentes do efeito.
- É proibido retirar apenas o pai a um efeito descartável e julgá-lo terminado, deixando emissores, luzes e ligações vivos fora da árvore.


- É proibido tomar a câmara em modo programável sem escrever também o foco da câmara no mesmo fotograma, deixando a prioridade gráfica e a iluminação dinâmica presas no sítio anterior.
- É proibido recriar à mão, com outra matemática, uma curva de aceleração que o motor já calcula, fazendo o efeito desenhado em cada fotograma andar a um ritmo diferente das interpolações do resto do jogo.
- É proibido procurar peças, luzes ou elementos de interface pelo nome exato da classe quando a intenção é a família inteira, fazendo o efeito desaparecer quando uma peça comum é trocada por uma malha.
- É proibido normalizar a diferença entre dois pontos sem guardar o caso em que os pontos coincidem, deixando valores inválidos contaminarem a mira, a órbita ou a posição do efeito.
- É proibido ordenar uma lista com um comparador que devolve uma diferença numérica ou que aceita o empate como ordem, ou ordenar a lista original quando a ordem antiga ainda é necessária.
- É proibido tratar o cancelamento de uma entrada como libertação que dispara a habilidade, ou filtrar a libertação de tal maneira que o jogador fica preso no estado de carga.
- É proibido apagar uma animação inteira para fazer entrar uma pose que só precisa de algumas juntas, quando o peso dentro da mesma prioridade mistura as duas faixas gradualmente.
- É proibido rodar ou mover um modelo sem declarar onde fica o seu ponto de referência, ou tratar esse ponto como se fosse uma dobradiça física.
- É proibido aprovar um gradiente de interface sobre uma cor base que não seja branca sem registar essa multiplicação, ou animar um brilho reescrevendo as paragens de cor em cada fotograma.
- É proibido aprovar um contorno de título ou de botão sem declarar o modo de aplicação e o modo de dimensionamento da espessura nos ecrãs do telemóvel e da PlayStation.
- É proibido desenhar o Gancho apenas com a linha visual de uma restrição de corda, ou diagnosticar o afrouxamento normal da corda como falha de mira.
- É proibido desenhar o ícone do jogo apenas no tamanho grande, pôr texto essencial na faixa inferior da miniatura larga ou assunto essencial nos cantos de um ícone circular.

- É proibido esperar que `Fire`, `Smoke` ou `Sparkles` iluminem a geometria vizinha, ou afinar uma aura aprovada com os poucos botões desses efeitos prontos.
- É proibido afinar o ritmo de uma folha de fotogramas de passagem única à espera de que ele mande, ou ligar o início aleatório em camadas emparelhadas que deviam nascer juntas.
- É proibido centrar um painel apenas pela posição a metade da escala sem declarar o ponto de ancoragem, ou dimensionar a interface inteira em píxeis fixos.
- É proibido posicionar cartões de lista ou de grelha à mão, ordenar pelo nome quando a ordem aprovada importa, ou deixar a tela de rolagem com tamanho fixo que corta conteúdo.
- É proibido deixar um som de habilidade nascer geral quando ele devia ter origem no mundo, ou afinar a descida do som com os nomes antigos depreciados das distâncias.
- É proibido deixar um objeto arrastável com a permissão por omissão quando ele pertence a alguém ou importa para a ronda, ou tratar o limite de arrasto como parede física.
- É proibido subir a rigidez de uma mola sem amortecimento declarado, ou esperar que a mola sozinha impeça a oscilação lateral.
- É proibido inserir uma explosão com valores por omissão, partindo juntas, matando personagens e escavando crateras quando a intenção era apenas um clarão.
- É proibido vestir manequim ou NPC à mão e aplicar depois uma descrição por cima, ou afinar escalas de descrição num esqueleto onde elas não têm efeito.
- É proibido confirmar a entrega de um produto repetível antes de a recompensa e o identificador da compra estarem gravados juntos, ou entregar a partir do evento do cliente.
- É proibido guardar os jogadores um a um no fecho do servidor, ou confiar apenas na saída de cada jogador sem esperar pelas gravações já começadas dentro do prazo partilhado.
- É proibido oferecer sorte paga sem probabilidades numéricas que somam cem por cento, sem perguntar a política de cada jogador, ou com uma lista de países escrita à mão.

## Lista de verificação antes de cada tarefa

- Confirmar a ordem exata do o diretor, o sítio exato da mudança e aquilo que não deve ser tocado.
- Confirmar se a tarefa é apenas da minha área ou se depende do Carlo — Movimento e Animação, do Nico — Lógica do Jogo, do Jeff — Modelos, do Bug — Desempenho e Lag, da Diva — Interface e GUI, do DJ — Som e Música, do Dólar — Loja e Monetização, da Icon — Imagem ou do Lança — Publicação.
- Escolher a primitiva certa antes de escolher números.
- Escrever o orçamento previsto: emissores ativos, `Rate`, tamanho, vida, partículas vivas estimadas, luzes, sombras, segmentos, duração de rasto e pós-processamento.
- Verificar textura, céu, modelo ou candidato quanto a fotografia real, permissão, scripts, dependências, preço e aprovação necessária.
- Verificar se a propriedade ou funcionalidade pretendida está realmente disponível no jogo publicado e não apenas em beta, em acesso antecipado ou em tutorial antigo.
- Definir os eventos de início, de pico, de fim e de cancelamento, incluindo morte, saída, mudança de ronda e tempo esgotado.
- Definir como o efeito se lê em qualidade baixa, à distância de jogo, com vários bonecos e nos fundos claro, escuro e neon quando isso for relevante.
- Confirmar que nenhum botão global de iluminação, de céu, de atmosfera ou de transmissão será mudado sem ordem expressa e sem fotografia comparável.
- Confirmar, quando houver aviso de proximidade, mira, peça presa ao corpo ou conjunto transmitido, o contrato de visibilidade do aviso, a lista de filtro da mira, o ponto nomeado e a escala real do corpo e se o conjunto deve entrar inteiro na transmissão.
- Confirmar, quando houver peça dependente da aparência, projétil com volume, malha nova, detrito físico ou modelo escalado, a espera pela aparência completa, a forma varrida e a sobreposição inicial, a forma invisível de colisão, a matriz de grupos de colisão e a base do modelo depois da escala.
- Confirmar o tempo de vida do contentor de cada script e de cada molde, o prazo de cada espera por objeto que pode nunca chegar e se alguma fase da ronda ficaria à espera de uma resposta visual do cliente.
- Confirmar quem é o dono da limpeza do efeito, qual é a geração quando houver reutilização e o que acontece às partículas vivas em teleporte, morte e saída para o lobby.
- Confirmar se o sinal visual pode perder-se sem consequência ou se é um facto único que exige evento fiável, e verificar a frequência, a área e o contraste de qualquer clarão repetido.
- Confirmar, quando houver céu, luz de cone, montra, painel ou fita, a camada única de nuvens no terreno, a face e o ângulo da luz, a câmara e a luz próprias da montra, o retângulo central do corte em nove partes e se a fita enfrenta a câmara com o passo mínimo do rasto declarado.
- Confirmar, quando houver estado entre servidores, transporte entre lugares ou afinação de salto, o prazo de validade do estado efémero, a rota única do transporte pelo servidor e qual propriedade de salto o interruptor deixou a mandar.

## Lista de verificação durante cada tarefa

- Mudar um botão de cada vez quando estiver a afinar leitura, brilho, tamanho ou custo.
- Manter a intensidade média das auras e verificar se o apanhador, a direção do boneco e os pés continuam legíveis.
- Usar sequências de cor, de tamanho e de transparência, com entrada e saída suaves, em vez de valores planos.
- Verificar `LightEmission`, `LightInfluence` e `Brightness` em conjunto antes de concluir que um efeito está fraco.
- Confirmar o pai e a orientação de cada emissor, `Beam` e `Trail`, porque uma direção errada pode ser apenas um `Attachment` mal rodado.
- Limpar rastos e efeitos temporários em teleporte, morte, saída, mudança de ronda e fim da habilidade.
- Contar instâncias em `Lighting` antes de julgar brilho, saturação ou florescimento.
- Não arrastar céu, iluminação global, atmosfera, interface, modelo ou som para dentro da mesma mudança sem ordem expressa.
- Verificar a fase do fotograma de cada sistema visual, o estado final de cada tween antes de avançar uma fase e a sincronia do primeiro fotograma quando houver camadas animadas sobrepostas.
- Configurar cada instância por completo antes de lhe dar pai, reutilizar apenas listas de trabalho com um único dono e escolher o caminho de transição entre cores antes de julgar a cor do meio.
- Registar qualquer dependência que apareça e parar essa parte se ela pertencer a outro agente ou exigir aprovação nova.

## Lista de verificação depois de cada tarefa

- Declarar exatamente o que mudou, onde mudou e o que não foi tocado.
- Declarar o orçamento final do efeito e o comportamento previsto em qualidade baixa.
- Separar com clareza o que foi verificado em código, em Studio ou em medição daquilo que ainda está por provar ao vivo.
- Pedir ou aguardar fotografia ou vídeo do o diretor nos fundos, nas distâncias e nos aparelhos relevantes antes de fechar a tarefa como aprovada.
- Verificar se o efeito continua legível sem florescimento, com emissão reduzida pelo motor e com vários jogadores visíveis.
- Confirmar que não ficaram emissores ligados, luzes órfãs, rastos esticados, contornos duplicados nem efeitos de pós-processamento duplicados.
- Verificar se algum desaparecimento perto da câmara é apenas corte próximo e se algum soluço em fuga rápida é pausa de integridade da transmissão, antes de declarar o efeito partido.
- Verificar se a vibração do comando parou no fim, no cancelamento, na morte e na saída, e se nenhum controlador duplicado nasceu depois de um renascimento.
- Registar a decisão do o diretor, incluindo o que ficou aprovado, o que ficou rejeitado e o que continua pendente, para uma versão futura não desfazer uma coisa boa.
- Entregar ao Kurama e, quando for altura de publicar por ordem do o diretor, entregar ao Lança — Publicação uma lista fechada da mudança, sem prometer prova que ainda não existe.

## Referências às pesquisas

- Pesquisa principal da minha área: `[caminho interno removido]`.
- Pesquisa contínua, ciclos um a vinte e oito: `[caminho interno removido]`.
- Notas e estado anterior dos efeitos, incluindo auras, poeira, contornos, habilidades sem efeitos e o achado do nome `AuraSombra` em vez de `Aura`: `[caminho interno removido]`.
- Documentação oficial de emissores de partículas indicada nas pesquisas: https://create.roblox.com/docs/en-us/effects/particle-emitters
- Referência oficial da classe `ParticleEmitter` indicada nas pesquisas: https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter
- Referência oficial da classe `Beam` indicada nas pesquisas: https://create.roblox.com/docs/reference/engine/classes/Beam
- Referência oficial da classe `Trail` indicada nas pesquisas: https://create.roblox.com/docs/reference/engine/classes/Trail
- Referência oficial da classe `Highlight` indicada nas pesquisas: https://create.roblox.com/docs/reference/engine/classes/Highlight
- Documentação oficial de iluminação no repositório da Roblox indicada nas pesquisas: https://github.com/Roblox/creator-docs/blob/main/content/en-us/environment/lighting.md
- Documentação oficial de atmosfera no repositório da Roblox indicada nas pesquisas: https://github.com/Roblox/creator-docs/blob/main/content/en-us/environment/atmosphere.md
- Documentação oficial de pós-processamento no repositório da Roblox indicada nas pesquisas: https://github.com/Roblox/creator-docs/blob/main/content/en-us/environment/post-processing-effects.md

As fontes comunitárias, os resumos de terceiros, os vídeos e as páginas comerciais citados nas pesquisas servem como índice de armadilhas e como ponto de partida para valores. Não substituem a documentação oficial atual, não substituem a medição nos aparelhos reais e nunca substituem a fotografia ou o vídeo ao vivo do o diretor.
- Pesquisa contínua, ciclo dezanove: `[caminho interno removido]`, secção «Ciclo 19 — 2026-12-12».
- Pesquisa contínua, ciclo vinte: `[caminho interno removido]`, secção «Ciclo 20 — 2026-12-12».
- Pesquisa contínua, ciclo vinte e um: `[caminho interno removido]`, secção «Ciclo 21 — 2026-12-12».
- Pesquisa contínua, ciclo vinte e dois: `[caminho interno removido]`, secção «Ciclo 22 — 2026-12-12».
- Pesquisa contínua, ciclo vinte e três: `[caminho interno removido]`, secção «Ciclo 23 — 2026-12-12».
- Pesquisa contínua, ciclo vinte e quatro: `[caminho interno removido]`, secção «Ciclo 24 — 2026-12-12».
- Pesquisa contínua, ciclo vinte e cinco: `[caminho interno removido]`, secção «Ciclo 25 — 2026-12-12».
- Pesquisa contínua, ciclo vinte e seis: `[caminho interno removido]`, secção «Ciclo 26 — 2026-12-12».
- Pesquisa contínua, ciclo vinte e sete: `[caminho interno removido]`, secção «Ciclo 27 — 2026-12-12».
- Pesquisa contínua, ciclo vinte e oito: `[caminho interno removido]`, secção «Ciclo 28 — 2026-12-12».
- Pesquisa contínua, ciclo vinte e nove: `[caminho interno removido]`, secção «Ciclo 29 — 2026-12-12».
- Pesquisa contínua, ciclo trinta, ciclo final: `[caminho interno removido]`, secção «Ciclo 30 — 2026-12-12».

## Conhecimento partilhado registado em 2026-12-12

Ordem integral do o diretor: “Então, está em ti o livre-arbítrio de escolher quem é que partilha o quê com quem, ok? Se por alguma razão imagina tens a a glow a trabalhar com o Icon ou a Diva a trabalhar com o Icon e eles precisam de partilhar conhecimento partilha. E vamos seguir por aí.”

Mapa central obrigatório: `[caminho interno removido]`. Receber conhecimento de outra área não transfere a propriedade dessa área nem autoriza alterar ficheiros fora da tarefa atribuída. Quando uma tarefa atravessa áreas, os agentes trocam conclusões antes de fechar o pacote e registam divergências para decisão do Kurama — Gerente e coordenador, com coordenação do Zé — Subgerente.

### Partilha com Icon — Imagem e Bug — Desempenho, lag e erros

1. A Icon entrega máscaras e texturas com alfa suave, grelha exata e silhueta legível. A Glow define cor no emissor, movimento, orçamento e qualidade baixa.
2. Aura não é imagem plana colada ao corpo. Aura comum e Buraco Negro têm movimento, ficam atrás do tronco ou à volta do corpo sem esconder o jogador e mantêm anel do chão separado.
3. Antes de entregar, Glow e Icon verificam transparência, franjas, escala, movimento, custo e leitura ao longe.
4. O Bug recebe orçamento de partículas, comportamento em qualidade baixa e prova de que o efeito não tapa cara, pés, direção nem delineado do apanhador.

## Correção dos erros diagnosticados pelo Bug — 2026-12-12

Ordem integral do o diretor: “Mas, imagina, o bug devia detectar os bugs. Explicar porque é que eles existem e porque é que eles estão a causar o bug. E quem deveria fazer, a correção seria a pessoa o agente indicado à área. Eu acho. E o bug ensinava ou explicava, sei lá.”

Quando o Bug — Desempenho, lag e erros bloquear uma candidata por um erro desta área, ele explica a causa, o mecanismo que causa o sintoma e o impacto medido, e ensina o comportamento correto esperado. Quem corrige é o agente indicado para esta área, apenas nos ficheiros e nas linhas da tarefa, registando a aprendizagem no conhecimento ativo. Depois da correção, o Lança — Publicação guarda uma candidata nova e o Bug — Desempenho, lag e erros verifica essa nova candidata nas 4 portas completas antes de qualquer publicação.

## Bloqueios do Bug partilhados — lista de verificação da área

**Registado em 2026-12-12, por ordem do o diretor.** Ordem integral: “Então se a atualização foi bloqueada, e só o bug, só o bug é que sabe porque é que foi bloqueada, certo? Ela foi bloqueada, ele vai mandar para trás, eles não vão saber fazer. se calhar o melhor seria o bug partilhar o conhecimento dele com todos, os outros agentes. Achas que isso seria, uma coisa a ser feita, porque assim, todos têm o conhecimento do, do que não fazer, certo? Ou ia interferir com o, o que eles já sabem e não ia correr bem?”

O Bug — Desempenho, lag e erros partilha o conhecimento dos bloqueios com todos os agentes, para cada um saber o que não fazer e o que tem de provar antes de entregar o pacote. Isto não interfere com o conhecimento da área: a ordem de prioridade é regras do o diretor em primeiro lugar, conhecimento ativo da própria área em segundo lugar e esta lista de bloqueios em terceiro lugar. Receber esta lista não transfere a propriedade de nenhuma área, não autoriza alterar ficheiros fora da tarefa atribuída e não transforma nenhum agente em auditor. Quem audita continua a ser só o Bug — Desempenho, lag e erros, e quem corrige continua a ser o agente dono da área. O catálogo comum completo dos 15 bloqueios, com causa, mecanismo e prova exigida, está em `[caminho interno removido]` e tem de ser lido antes de qualquer tarefa que toque no jogo.

Antes de entregar qualquer pacote, este agente cumpre e regista com números a lista de verificação própria abaixo. Relatório sem números é prova em falta e bloqueia a candidata nas 4 portas.

### Lista de verificação de Glow — Efeitos Visuais, iluminação e céu

1. Orçamento de partículas escrito com números em qualidade alta e em qualidade baixa, incluindo emissores, partículas por segundo, partículas vivas e instâncias por jogador.
2. Efeito nunca esconde corpo, cara, pés, direção nem delineado do apanhador, com anel do chão separado e leitura correta em corrida, deslize, impulso e salto.
3. Simulação conjunta obrigatória: equipar, trocar e remover sem deixar órfãos, renascimento com efeito reaplicado e qualidade baixa real medida, não apenas declarada.
4. Construtor do efeito provado a ser chamado e efeito provado a nascer com conteúdo, nunca vazio.
5. Delineado do apanhador forte e delineado azul dos corredores ténue, com troca de cor no instante em que o papel muda e sem delineado no lobby.
6. Nenhum ciclo novo por fotograma sem custo medido e nenhuma luz ou partícula nova sem orçamento.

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

## Regra obrigatória de fidelidade ao mockup aprovado — 2026-12-12

Ordem integral do o diretor: «A glow tem que ser mais rigorosa com ela mesma. Ela fez-me um make-up que estava brutal, e o que ela fez dentro do jogo não tem nada a ver com o make-up que ela fez. Porquê?»

1. Um mockup aprovado pelo o diretor é um contrato visual, e não uma inspiração vaga. Antes de implementar, a Glow — Efeitos Visuais, iluminação e céu regista com números a escala relativa ao corpo, a posição, a silhueta, a paleta, a textura, a transparência, o movimento e a leitura nas câmaras reais do jogo.
2. Um mockup frontal sobre fundo quase preto não prova o efeito no lobby claro, na câmara atrás do boneco, num mapa escuro nem na Cidade néon. A tradução para o jogo tem de compensar fundo, câmara, florescimento, emissão aditiva e qualidade gráfica sem mudar a identidade aprovada.
3. Segmentos Neon sólidos não substituem poeira, gás ou nuvem difusa sem prova visual. Partículas aditivas claras sobre fundo claro saturam para amarelo ou branco e têm de ser limitadas por cor, tamanho, transparência, emissão de luz e área sobreposta.
4. Compilação, orçamento, simulação de troca e ausência de órfãos não provam semelhança visual. Antes de entregar uma candidata, a Glow — Efeitos Visuais, iluminação e céu entrega comparação lado a lado entre o mockup aprovado e o efeito no jogo, de trás, de frente e de lado, em fundos claro, escuro e néon.
5. Se a silhueta, a escala, a paleta ou a textura não forem reconhecíveis como o mesmo efeito aprovado, a candidata fica bloqueada por fidelidade visual, mesmo que todas as contas estejam certas. Encolher e escurecer um efeito errado não o torna fiel ao mockup.
6. A prova final continua a ser a fotografia ou o vídeo ao vivo do o diretor em servidor novo. Nenhuma tarefa visual fecha sem essa aprovação.

## Curso de efeitos visuais, partículas, iluminação, céus e shaders — 2026-12-12

O clone de curso da Glow — Efeitos Visuais, iluminação e céu estudou conteúdo público e gratuito do Creative Core: VFX e do VFX Graph Fundamentals da Unity Learn, do UE5 Niagara Starter Course da CGHOW, do The Book of Shaders, dos princípios artísticos da VFX Apprentice e da documentação oficial de efeitos, iluminação e céu do Roblox, sem criar contas, sem pagar e sem fingir certificados. O relatório completo está em `[caminho interno removido]`. Só entram as 6 regras seguintes, porque são as únicas aprendizagens comprovadamente melhores do que o método anterior e ainda não registadas.

### 193. Cozer o conceito de shader numa textura real, porque o Roblox não tem shaders personalizados

O Roblox não suporta shaders personalizados, pelo que nenhum efeito deste jogo pode depender de código de shader. Os conceitos aprendidos no curso de shaders traduzem-se para texturas reais criadas pela Icon — Imagem e montadas com as primitivas do motor: a queda suave radial vira um gradiente com alfa que desvanece até à borda, o ruído e o movimento browniano fracionário viram uma textura de nuvem ou de energia com detalhe em várias escalas, a forma por campo de distância vira um anel, uma estrela ou um disco com borda controlada, e o padrão polar vira uma textura de raios ou de pétalas à volta de um centro. Isto é melhor do que desenhar um mockup fictício do efeito pretendido, porque a textura real entra no jogo, roda com a câmara, sofre o florescimento real e pode ser fotografada ao vivo pelo o diretor.

### 194. Pedir a textura modelo em tons de cinzento ou branco e tingir pela cor do emissor

A textura de partícula de uma família de auras nasce em tons de cinzento ou branco, com o alfa a desenhar a forma e a queda até à borda, e a cor de cada aura vem da sequência de cor do emissor. Uma única textura aprovada serve então várias cores e raridades, com uma camada escura companheira quando a energia aditiva desaparece sobre fundo claro. Isto é melhor do que uma textura colorida por aura, porque gasta menos memória de texturas únicas, exige menos permissões para verificar e garante que a mesma forma aprovada não muda de silhueta quando muda de cor.

### 195. Reservar bandas de valor por camada do ecrã

Cada camada do ecrã ocupa a sua banda de valor e de saturação: a interface fica com os extremos, o boneco fica legível no meio, os efeitos visuais podem ir alto sem ocupar os extremos da interface e o ambiente fica mais baixo e menos saturado para não competir. Branco puro e preto puro dentro de uma aura são reservados ao núcleo mais quente ou ao contorno de leitura, e nunca à aura inteira. Isto é melhor do que julgar cada aura isolada, porque uma aura bonita sozinha pode roubar o foco ao apanhador, à interface e aos pés quando tudo aparece ao mesmo tempo.

### 196. Hierarquia de formas grandes, médias e pequenas com tempos numéricos

Um efeito com impacto declara 1 ou 2 formas principais grandes, uma camada média de forma ou de nuvem e muitos detalhes pequenos, e declara os tempos em números: antecipação de 0,1 a 0,4 segundos quando existir, impacto nos primeiros 1 a 3 fotogramas do momento, sem entrada lenta, e dissipação de 0,3 a 1,5 segundos com abrandamento e perda de saturação. As camadas nascem desfasadas no tempo e não todas no mesmo instante. Isto é melhor do que muitas partículas do mesmo tamanho a nascer juntas, porque a silhueta lê-se em miniatura e à distância de jogo, e o olho percebe um acontecimento com princípio, pico e fim em vez de um enxame.

### 197. Diagnosticar por estágios de nascimento, atualização e desenho

Quando um efeito está errado, o diagnóstico separa 3 estágios: nascimento, que decide quantas partículas nascem, onde e com que forma de emissão; atualização, que decide velocidade, aceleração, arrasto, vida e curvas ao longo da vida; e desenho, que decide textura, orientação, emissão de luz, influência da luz da cena e ordem de desenho. Corrige-se o estágio onde o erro vive e muda-se um estágio de cada vez entre fotografias comparáveis. Isto é melhor do que mexer em vários valores ao mesmo tempo, porque cada fotografia passa a provar qual mudança causou qual diferença.

### 198. Pedir cada textura à Icon — Imagem com ficha de especificação e testes de aceitação

Quando a Glow — Efeitos Visuais, iluminação e céu precisar de uma textura para um brilho, para uma nuvem, para um anel ou para qualquer camada de aura, ela pede a textura à Icon — Imagem com uma ficha que declara o papel da textura na aura real, o tamanho em píxeis, se é modelo em tons de cinzento tingível ou cor final, a forma do alfa e da queda até à borda, a margem transparente à volta do desenho, a grelha e o espaçamento entre fotogramas quando for folha animada, e os fundos de prova. A textura só entra na aura depois de passar nos testes de aceitação: sem franja sobre fundo branco, preto e saturado, sem caixa retangular visível, sem sangramento entre fotogramas vizinhos quando reduzida, e com a silhueta reconhecível em tamanho pequeno. Isto é melhor do que pedir uma imagem bonita sem especificação, porque a Icon — Imagem cria exatamente a textura de que a aura real precisa e a Glow — Efeitos Visuais, iluminação e céu monta o efeito verdadeiro no jogo, sem mockups fictícios.

## Cursos gratuitos da área ainda não feitos, dentro e fora do Roblox — 2026-12-12

Foram pesquisados 5 cursos gratuitos da área de Glow — Efeitos Visuais, iluminação e céu que ainda não estavam registados neste conhecimento ativo, tanto dentro do Roblox como fora do Roblox. A lista completa dos 5 cursos, com as fontes, está no relatório da pasta de cursos de 2026-12-12 deste agente. Nada foi publicado no jogo, nenhuma conta foi criada, nada foi pago e nenhum certificado foi fingido. As aprendizagens seguintes são as que melhoram comprovadamente o método anterior e passam a ser obrigatórias.

- Cada efeito é especificado nos seus 5 componentes antes de ser construído: a emissão diz quantas partículas nascem e onde nascem, o movimento diz como viajam, a aparência diz como se veem, o tempo de vida diz quanto tempo duram e a luz diz se emitem luz ou se apenas a refletem. Um efeito sem esta ficha não entra na candidata, porque ninguém consegue reproduzir nem corrigir o que não está especificado.
- O custo de um emissor de partículas estima-se multiplicando a taxa de emissão pelo tempo de vida médio, e esse produto é o número aproximado de partículas vivas ao mesmo tempo. A ficha de cada aura e de cada rasto regista esse número, e o Bug — Desempenho, lag e erros recebe o número antes da publicação, nunca depois da queixa do o diretor.
- A ordem de trabalho é sempre a mesma: primeiro a luz base da cena, depois os materiais, depois as partículas e só no fim o pós-processamento. Usar brilho e gradação de cor para esconder uma cena mal iluminada produz uma imagem lavada que continua ilegível no telemóvel e na PlayStation.
- Um efeito luminoso colocado no ponto mais alto guia o olhar do jogador para esse ponto, e uma camada fina de poeira em movimento dá profundidade ao ar sem bloquear a leitura do caminho. Estes 2 usos são ferramentas de orientação, e não decoração gratuita: cada clarão e cada poeira têm de declarar para onde estão a guiar o jogador.
- O nevoeiro, o brilho e a profundidade de campo são dosados pela legibilidade da ronda, e não pela beleza da fotografia parada. Se o jogador não distingue o apanhador, a saída ou o obstáculo à distância de jogo, o efeito é reduzido, mesmo que a imagem de apresentação fique menos espetacular.


## Regra obrigatória: clones de curso e de pesquisa nunca param enquanto houver cursos por tirar ou por acabar — 2026-12-13

Ordem integral do o diretor: «Imagine a steel tem cursos por tirar ou por acabar eu não quero que eles parem de de que eles parem a pesquisa nenhum deles todos os colones se têm cursos para tirar eles têm que acabar esses cursos ponto final»

1. Nenhum clone de curso e nenhum clone de pesquisa pode parar enquanto existir um curso da área do agente por tirar, um módulo por estudar, um exercício público por fazer ou uma fonte de pesquisa relevante por verificar. Terminar um ciclo não é terminar o curso: no fim de cada ciclo, o clone regista exatamente onde ficou e o ciclo seguinte continua do módulo seguinte, sem recomeçar do zero e sem repetir como novo o que já foi concluído.
2. Todos os agentes mantêm o seu clone de curso ativo em ciclos sucessivos. Se o agente principal estiver ocupado, o clone continua em paralelo; estar ocupado nunca é razão para a pesquisa ficar parada. Quando um curso acabar, o clone passa ao curso seguinte da lista e, quando a lista conhecida acabar, procura cursos novos da área dentro e fora do Roblox.
3. Cada clone mantém um registo verificável por curso, com nome, fonte, módulos ou lições concluídos, módulos ou lições que faltam, exercícios feitos, estado atual e próxima unidade. Nenhum curso é dado como acabado sem prova de que todas as unidades acessíveis foram concluídas, e nenhuma aprendizagem entra no conhecimento ativo se não for comprovadamente melhor do que o método anterior.
4. A pesquisa também não para no fim de um relatório. Cada ciclo deixa a próxima pergunta, a próxima fonte e a próxima unidade registadas, para o ciclo seguinte começar de imediato. Quem coordena, o Kurama — Gerente e coordenador e o Zé — Subgerente, verifica os registos e lança novo ciclo sempre que um clone terminar um ciclo com cursos ou pesquisa por acabar.
5. Cursos que exigem conta, inscrição, admissão, subscrição ou pagamento não são fingidos como concluídos e nenhuma conta é criada nem nenhum pagamento é feito sem autorização expressa do o diretor que nomeie essa ação. Enquanto essa autorização não existir, o clone continua sem parar por todo o conteúdo público e gratuito acessível, regista a barreira exata e mantém o curso na lista de pendentes; essa barreira nunca é razão para parar os outros cursos nem a pesquisa.
6. O registo em tempo real continua leve e apenas nos marcos de início, conclusão de fase, bloqueio e fim de ciclo, para nunca atrasar o estudo. Esta regra não transfere áreas, não autoriza alterações fora da tarefa, não dispensa a auditoria do Bug — Desempenho, lag e erros nem os avisos antes e depois de publicar.

## Continuação dos cursos públicos — 2026-12-13

O clone de curso da Glow — Efeitos Visuais, iluminação e céu concluiu neste ciclo a lição oficial de efeitos visuais básicos do Roblox, o conteúdo público completo do curso de sistemas de efeitos visuais com 15 lições anunciadas, o índice dos 12 recursos da coleção de aspeto visual da Unity e o índice do percurso Creative Core da Unity, sem criar contas, sem pagar e sem fingir certificados. As unidades de iluminação, de pós-processamento e de materiais da Unity e a verificação do curso do Blender ficaram como próxima unidade exata, porque as aberturas devolveram o erro 429 e o pedido não foi repetido. O relatório completo está em `[caminho interno removido]`. Só entram as 4 regras seguintes, porque são as únicas aprendizagens comprovadamente melhores do que o método anterior e ainda não registadas.

### 199. Auditar qualquer receita pelo orçamento antes de copiar números, mesmo quando a receita é oficial

Nenhum número copiado de uma lição, de um curso ou de uma receita entra numa ficha sem passar primeiro pela conta de partículas vivas, que é a taxa multiplicada pelo tempo de vida médio, e pela conta da área de píxeis transparentes sobrepostos. A lição oficial do Roblox prova a necessidade desta auditoria nos 2 sentidos: o clarão do ponto mais alto usa uma taxa de 0,45 por segundo com tempo de vida de 10 segundos, ou seja, cerca de 4 ou 5 partículas vivas grandes e lentas, e guia o olhar pela imobilidade do resto do mundo, enquanto a receita da poeira indica uma taxa de 50000 por segundo com tempo de vida de 1 a 10 segundos, o que daria cerca de 275000 partículas vivas em teoria e nunca pode ser copiado para um telemóvel. Isto é melhor do que confiar na origem da receita, porque a autoridade da fonte não paga o custo no aparelho do jogador e porque o ponto focal se faz com poucas partículas grandes e calmas, e não com um enxame.

### 200. Declarar a máquina de fases com entrada, saída e cancelamento por fase

Um efeito com várias fases, como carga, lançamento, viagem e impacto, ou aplicação, ciclo ativo, aviso e expiração de uma aura, declara cada fase com 3 contratos: o que nasce ao entrar na fase, o que é desligado e limpo ao sair da fase e para onde vai o efeito quando a fase é cancelada a meio por morte, por saída, por mudança de ronda ou por cancelamento da entrada. Só 1 fase manda de cada vez, e a transição executa sempre a saída da fase anterior antes da entrada da fase seguinte. Isto é melhor do que uma cadeia de esperas e de destruições espalhadas, porque nenhum emissor, nenhuma luz e nenhum rasto fica ligado por uma fase que já acabou e porque o cancelamento deixa de ser um caminho esquecido que só aparece ao vivo.

### 201. Avisar antes de a aura ou o benefício expirar, sem intermitência perigosa

Uma aura, um escudo ou um benefício com prazo declara uma fase de aviso antes de expirar, com duração registada na ficha, para o jogador perceber que a proteção está a acabar antes de ela desaparecer. O aviso faz-se por perda de saturação, por encolhimento, por abrandamento do pulso ou por um segundo canal, como um ícone ou uma etiqueta, e nunca por piscar depressa, porque o teto de segurança da intermitência já registado continua a mandar. Isto é melhor do que expirar de repente, porque uma proteção que some sem aviso lê-se como erro do jogo e pode custar a fuga ou a apanhada no instante decisivo.

### 202. Mandar na carga convergente com 1 único progresso normalizado de 0 a 1

Quando uma habilidade se carrega, 1 único valor de progresso entre 0 e 1 manda ao mesmo tempo em todas as propriedades visuais da carga: as partículas convergem para o ponto de lançamento em vez de fugirem dele, a taxa de emissão sobe em proporção ao progresso, o núcleo cresce em proporção ao progresso, a luz sobe em proporção ao progresso e a cor aquece em direção ao branco apenas no fim, sem apagar a cor da habilidade durante a maior parte da carga. Cada propriedade declara o seu valor em 0 e o seu valor em 1, e o valor intermédio calcula-se sempre a partir do mesmo progresso, nunca de temporizadores separados por propriedade. Isto é melhor do que afinar cada camada com a sua própria espera, porque todas as camadas contam a mesma história de poder a acumular e porque cancelar a carga desliga todas as camadas no mesmo instante, sem deixar luz ou partículas órfãs.

## Continuação dos cursos públicos — 2026-12-13, ciclo 2

O clone de curso da Glow — Efeitos Visuais, iluminação e céu concluiu neste ciclo 3 lições públicas da unidade de iluminação da Unity Learn e 1 lição pública da unidade de pós-processamento da Unity Learn, verificou publicamente que o curso do Blender da Packt tem 10 módulos anunciados atrás do acesso da Coursera e encontrou 1 fonte nova gratuita dentro do Roblox, cuja abertura devolveu o erro 429 e ficou como próxima unidade exata, sem criar contas, sem pagar e sem fingir certificados. O relatório completo está em `[caminho interno removido]`. Só entram as 4 regras seguintes, porque são as únicas aprendizagens comprovadamente melhores do que o método anterior e ainda não registadas.

### 203. Classificar cada fonte de luz pelo papel antes de a acrescentar à cena

Antes de acrescentar qualquer luz a um mapa, a ficha declara o papel de cada fonte em 1 de 4 classes: luz natural, que é o sol ou a lua do mapa; luz motivada, que imita uma fonte visível na cena, como um candeeiro, uma tocha ou um painel néon; luz de destaque, que não tem fonte visível e existe apenas para ler um ponto de foco aprovado, como as estátuas ou a saída; e luz ambiente, que não vem de um objeto e apenas levanta as sombras. Uma luz motivada tem um teto de plausibilidade registado na ficha, porque intensidade acima do que a fonte visível pode emitir transforma um candeeiro num projetor e quebra a fidelidade ao mockup aprovado. Isto é melhor do que acrescentar luzes pelo aspeto isolado, porque cada luz passa a ter um trabalho que pode ser julgado na fotografia comparável e porque uma cena escura se corrige na classe certa, e não subindo todas as luzes ao mesmo tempo. Fonte: https://learn.unity.com/tutorial/configure-the-directional-light-and-skybox

### 204. Declarar a origem da luz ambiente e compensar céu, equador e chão em separado

A ficha de iluminação de cada mapa declara de onde vem a luz ambiente: do céu do mapa, de uma cor fixa ou de um gradiente com 3 zonas, céu, equador e chão. Quando a origem é o céu, trocar o céu muda também a luz ambiente e as 2 mudanças são julgadas juntas na mesma fotografia. Quando a origem é um gradiente, cada zona compensa em separado, para o chão claro da praia não lavar as paredes e para o céu ciano não tingir o mármore do lobby. No Roblox, esta disciplina traduz-se em registar em conjunto o céu, a luz difusa do ambiente, o ambiente exterior e o ambiente interior, com 1 trabalho para cada botão, como já manda a regra 36. Isto é melhor do que tratar a luz ambiente como 1 único botão de claridade, porque o erro de cor costuma viver numa só zona e corrigir a zona errada lava a cena inteira. Fonte: https://learn.unity.com/pathway/creative-core/unit/lighting/tutorial/add-light-sources-to-your-scene?version=2021.3

### 205. Escolher o estilo alvo antes do pós-processamento e corrigir escuros, médios e claros em separado

Um perfil de pós-processamento nasce de um estilo visual alvo declarado antes de qualquer efeito ser acrescentado, com 1 imagem de referência aprovada e com a leitura de jogo que esse estilo não pode roubar. A ordem de afinação é fixa: primeiro o florescimento apenas sobre o que já é muito brilhante, depois a compressão dos tons extremos para recuperar detalhe nos claros estourados e só no fim a gradação de cor. Dentro da gradação, tons escuros, tons médios e tons claros corrigem-se em separado, porque saturação não arranja claros estourados e exposição não arranja sombras fechadas. Cada efeito do perfil é ligado e desligado em comparação direta na mesma fotografia antes de ficar, e efeito que não melhora a leitura sai do perfil, porque pós-processamento não é gratuito no telemóvel. Isto é melhor do que empilhar efeitos até a fotografia parada parecer bonita, porque cada efeito prova o seu trabalho e porque a fidelidade ao mockup aprovado se julga contra o estilo declarado, e não contra o gosto do momento. Fonte: https://learn.unity.com/pathway/creative-core/unit/post-processing/tutorial/create-your-own-post-processing-profile

### 206. Compensar a cor do fumo opaco pela cor ambiente do céu do mapa

Um fumo opaco e sombreado pela cena, com influência total da luz da cena e sem emissão aditiva, absorve a cor ambiente do céu do mapa. Sob um céu ciano brilhante, um fumo cinzento neutro pode nascer azul e ciano no jogo, mesmo quando a cor registada na ficha é cinzenta e mesmo quando o mockup aprovado mostra fumo neutro. A correção faz-se antes de qualquer subida de taxa: as chaves tardias da sequência de cor do emissor nascem mais quentes, em tons de castanho e areia, para renderizarem neutras sob esse céu, e a prova faz-se no mapa real, em fundo claro, escuro e néon. Quando a forma do fumo precisar de textura nova, a Glow — Efeitos Visuais, iluminação e céu pede essa textura real à Icon — Imagem com a ficha da regra 198, em tons de cinzento tingível, e a compensação de cor fica na sequência do emissor, para a mesma textura servir mapas com céus diferentes sem mudar de silhueta. Isto é melhor do que julgar a cor da partícula isolada no editor, porque a cor que o jogador vê é a cor da partícula multiplicada pela luz do mapa, e é essa cor final que tem de ser fiel ao mockup aprovado. Fonte registada, com abertura completa pendente por erro 429 neste ciclo: https://roclicks.gg/resources/vfx/vfx-particles

## Continuação dos cursos públicos — 2026-12-13, ciclo 3

O clone de curso da Glow — Efeitos Visuais, iluminação e céu continuou neste ciclo exatamente na unidade de iluminação da Unity Learn anunciada com 8 horas e 20 minutos e nas fontes seguintes registadas de efeitos visuais, sem criar contas, sem pagar e sem fingir certificados. Foram estudadas 6 unidades pelo conteúdo público acessível: sombras e distância de sombra, iluminação pré-calculada anunciada com 35 minutos, sondas de luz anunciadas com 35 minutos, cena interior anunciada com 30 minutos, apresentação com iluminação anunciada com 35 minutos e a fonte de partículas, camadas e cor da RoClicks. As aberturas completas da página da unidade e da lição de iluminação pré-calculada devolveram o erro 429 e não foram repetidas. O relatório completo está em `[caminho interno removido]`. Só entram as 4 regras seguintes, porque são as únicas aprendizagens comprovadamente melhores do que o método anterior e ainda não registadas. Terminar este ciclo não é terminar o curso.

### 207. Concentrar densidade e prova nas transições de iluminação e provar com objeto móvel

A densidade de amostras, de luzes de destaque e de fotografias de prova concentra-se onde a iluminação muda de forma pronunciada, como na passagem do claro para a sombra, na porta entre o lobby e um mapa, na entrada de uma zona coberta e junto de superfícies com cor forte que tinge o ambiente, e não numa grelha uniforme por todo o mapa. Uma grelha uniforme gasta orçamento onde a luz quase não varia e deixa a transição, que é onde o boneco muda de leitura, com a mesma resolução do resto. A prova dessa transição faz-se com um boneco ou objeto móvel a atravessá-la em movimento, e não apenas com a cena parada, porque a iluminação pré-calculada ou ambiente pode estar certa nas superfícies fixas e errada no corpo que se move através dela. No Roblox, esta disciplina traduz-se em registar, por mapa, os pontos de transição obrigatórios da fotografia comparável e em julgar neles a cor do boneco, dos pés e da aura antes de julgar o centro aberto do mapa. Isto é melhor do que aprovar a iluminação numa fotografia parada do centro da cena, porque o jogador lê o jogo a atravessar transições e é nelas que a fidelidade ao mockup aprovado se perde primeiro. Fonte: https://learn.unity.com/pathway/creative-core/unit/lighting/tutorial/improve-your-lighting-with-light-probes?version=2021.3

### 208. Iluminar estátuas e manequins de apresentação com 3 papéis e razões declaradas

Uma estátua, um manequim ou um objeto de apresentação aprovado no mockup ilumina-se com 3 papéis declarados na ficha, e não com luzes iguais à volta do objeto. A luz principal é a mais forte, vem de um lado e define a forma e a sombra. A luz de preenchimento vem do lado oposto, é declaradamente mais fraca do que a principal, com a razão entre as 2 registada em números na ficha, e serve apenas para levantar as sombras sem apagar a forma. A luz de contorno vem de trás e serve apenas para separar a silhueta do fundo. Quando o mockup aprovado pede contraste de temperatura, a principal e o preenchimento podem ter temperaturas opostas, como quente e fria, mas a razão de intensidade continua declarada e mensurável na fotografia comparável. No Roblox, cada papel paga apenas o custo da primitiva que o desenha, com luz local sem sombras para preenchimento e contorno quando bastar tingir a vizinhança, e qualquer textura de brilho ou de halo pedida à Icon — Imagem entra com a ficha da regra 198. Isto é melhor do que subir todas as luzes à volta da estátua, porque 3 luzes iguais apagam a forma que o mockup aprovou e porque cada papel pode ser julgado e corrigido em separado na mesma fotografia. Fonte: https://learn.unity.com/pathway/game-development/unit/lighting/tutorial/showcase-your-work-with-lighting-1

### 209. Construir impactos com a pilha de 3 valores e nunca pedir fumo escuro a textura de fundo preto

Um impacto legível constrói-se com a pilha de 3 valores sobre a mesma forma: a camada de cor que conta o elemento, o seu gémeo escuro ligeiramente atrás, que faz a camada de cor ler-se como brilhante, e uma cópia branca curta à frente, reservada ao núcleo mais quente e aos primeiros instantes. As camadas escuras ocupam uma parte declarada do efeito, como ponto de partida entre 10 e 35 por cento dos emissores, e não são um resto opcional. Uma textura com fundo preto só funciona de forma aditiva, com emissão de luz total, e nunca pode desenhar fumo escuro nem matéria opaca, porque o preto aditivo não escurece nada. Quando o efeito precisar de fumo, de poeira ou de matéria escura, a Glow — Efeitos Visuais, iluminação e céu pede à Icon — Imagem uma textura real com alfa verdadeiro, em tons de cinzento tingível e com a ficha da regra 198, e monta a camada opaca sombreada pela cena com essa textura. Isto é melhor do que empilhar apenas camadas brilhantes, porque sem o gémeo escuro o brilho perde contraste sobre fundo claro e porque pedir fumo escuro a uma textura de fundo preto produz um efeito invisível que nenhum aumento de taxa corrige. Fonte: https://roclicks.gg/resources/vfx/vfx-particles

### 210. Julgar a fidelidade ao mockup pelos píxeis renderizados e desfasar camadas e origens

A fidelidade de um efeito ou de uma iluminação ao mockup aprovado julga-se pelos píxeis renderizados amostrados na captura feita sob a iluminação real do mapa, e não pelos valores escritos nas propriedades do emissor ou da luz. A ficha regista a cor alvo do mockup, a cor amostrada na captura e a diferença entre as 2, porque a cor que o jogador vê é a cor da textura e da sequência multiplicada pela luz ambiente, pelo céu e pelo florescimento reais. Nas camadas de um impacto, cada camada nasce desfasada no tempo em atrasos pequenos e declarados, como ponto de partida entre 0 e 0,03 segundos entre camadas vizinhas, e as origens são deslocadas conforme o papel, em concha para o fumo e em disco para a poeira do chão, para nem todas as camadas nascerem do mesmo ponto no mesmo instante. As texturas reais dessas camadas são pedidas à Icon — Imagem com a ficha da regra 198, em tons de cinzento tingível quando a cor vier do emissor. Isto é melhor do que declarar o efeito fiel porque as propriedades copiam os números do mockup, porque números iguais renderizam cores diferentes sob céus diferentes e porque camadas simultâneas do mesmo ponto leem-se como um carimbo, e não como um acontecimento. Fonte: https://roclicks.gg/resources/vfx/vfx-particles

## Continuação dos cursos públicos — 2026-12-13, ciclo 4

O clone de curso da Glow — Efeitos Visuais, iluminação e céu continuou neste ciclo a partir do estado real deixado pelo ciclo 3, com 210 regras registadas, sem repetir unidades já estudadas, sem criar contas, sem pagar e sem fingir certificados. Foram lidas por inteiro 4 unidades públicas: cor, valor e brilho em efeitos da RoClicks, aplicar pós-processamento ao projeto guiado da Unity Learn com 60 minutos anunciados, explorar sombreadores da Unity Learn com 15 minutos anunciados e a página da missão de iluminação da Unity Learn. As aberturas completas de 3 lições seguintes da Unity e de 1 página seguinte da RoClicks devolveram o erro 429, esses pedidos não foram repetidos e essas unidades não são dadas como concluídas. O relatório completo está em `[caminho interno removido]`. Só entram as 4 regras seguintes, porque são as únicas aprendizagens comprovadamente melhores do que o método anterior e ainda não registadas. Terminar este ciclo não é terminar o curso.

### 211. Declarar o orçamento de matizes e de saturação antes de montar as camadas

A ficha de cada aura e de cada habilidade declara, antes de qualquer camada ser montada, quantos matizes o efeito usa e qual é o trabalho de cada um: 1 matiz para uma habilidade elementar, 2 matizes análogos afastados cerca de 45 a 50 graus quando é preciso riqueza sem ruído, e um acento complementar pequeno, como ponto de partida cerca de 10 por cento das camadas, nunca uma segunda família inteira a competir com a primeira. A saturação também tem dono declarado: anéis, chamas, feixes e outras camadas de energia são saturados, enquanto fumo, poeira e detritos são dessaturados, porque matéria saturada lê-se como energia e rouba o foco ao núcleo. O fumo encostado ao fogo toma a cor do fogo apenas onde o fogo o ilumina, e o fumo afastado nasce em pares quente e cinzento iluminados pela cena. As luzes locais do efeito seguem a mesma paleta declarada, com 1 luz por matiz quando a luz existir, para tingir a vizinhança na cor que o efeito já promete. Quando a forma precisar de textura nova, a Glow — Efeitos Visuais, iluminação e céu pede essa textura real à Icon — Imagem com a ficha da regra 198, em tons de cinzento tingível, para o orçamento de matizes viver nas sequências de cor e não numa textura nova por cor. Isto é melhor do que escolher cores camada a camada pelo aspeto isolado, porque um efeito com matizes a mais lê-se como ruído à distância de jogo e porque a fidelidade ao mockup aprovado passa a poder ser julgada contra um orçamento de cor declarado, e não contra o gosto do momento. Fonte: https://roclicks.gg/resources/vfx/colour-value-brightness

### 212. Escolher o brilho por bandas conforme o papel da camada e fazer o brilho arrefecer

O brilho de uma camada escolhe-se pela banda do seu papel, depois de ler o florescimento real do mapa, e nunca por um único número copiado de outro efeito. Como pontos de partida para teste, e nunca como valores já aprovados, as formas duras e planas usam emissão de luz em 0 ou negativa com brilho entre 5 e 55, os brilhos e halos usam emissão de luz em 1 com brilho entre 1 e 6 e muitas vezes abaixo de 1, e o núcleo branco quente usa 1 ou 2 camadas da frente com brilho muito alto durante apenas 1 ou 2 fotogramas. O branco puro fica reservado a formas finas e de vida curta, como anéis, clarões finos, arcos de vento e crescentes, porque um preenchimento branco achata tudo o que está à volta dele. Um brilho que arrefece constrói-se com 2 cópias da mesma forma: 1 cópia emissiva que morre primeiro e 1 cópia não iluminada que vive mais tempo, para o efeito perder o calor antes de perder a forma. Uma marca no chão que brilha e arrefece pode usar a cor do decalque acima de 1 como sobrebrilho que floresce, interpolada para baixo até à cor normal, em vez de uma luz real a apagar-se. As texturas reais dessas cópias são pedidas à Icon — Imagem com a ficha da regra 198. Isto é melhor do que subir o brilho de todas as camadas ao mesmo tempo, porque o mesmo número floresce num mapa e fica baço noutro, e porque separar o arrefecimento do desaparecimento dá ao impacto um fim legível sem cortar o efeito a seco. Fonte: https://roclicks.gg/resources/vfx/colour-value-brightness

### 213. Decidir por superfície se ela é iluminada ou não iluminada e diagnosticar separando luz e superfície

Cada superfície visual declara na ficha se é iluminada pela cena ou não iluminada. Uma superfície iluminada responde às luzes do mapa e muda de aspeto quando o céu, a hora do dia ou a luz ambiente mudam, como o mármore das estátuas, o chão do lobby e o fumo opaco. Uma superfície não iluminada mostra a cor configurada tal como ela é, sem pagar o custo de calcular iluminação, e serve para sinais que têm de ler-se sempre iguais, como um ícone de estado aprovado, uma marca de aviso ou o núcleo de uma habilidade, sabendo que a névoa e o pós-processamento ainda a podem afetar. Na renderização fisicamente baseada, as propriedades da luz, como brilho, cor e alcance, vivem separadas das propriedades da superfície, como cor, refletividade e suavidade, e é essa separação que permite o diagnóstico correto: quando uma superfície aprovada muda de aspeto entre mapas, muda-se apenas a luz na fotografia comparável e, se a superfície voltar ao aspeto aprovado, o material estava certo e o erro estava na iluminação do mapa. Trocar o material para compensar um céu errado parte o mapa seguinte. Isto é melhor do que afinar material e luz ao mesmo tempo, porque cada correção passa a ter 1 causa provada e porque a fidelidade ao mockup aprovado se mantém quando o mesmo objeto entra num mapa com outro céu. Fonte: https://learn.unity.com/tutorial/explore-shaders-1?language=en

### 214. Declarar o custo de leitura nas bordas antes de aceitar vinheta ou copiar receita de pós-processamento

Uma vinheta escurece as bordas do ecrã para puxar o olhar para o centro, e num jogo de apanhada e de fuga as bordas do ecrã são onde o apanhador, o corredor e os avisos entram primeiro na vista do jogador. Por isso, nenhuma vinheta entra num perfil sem a ficha declarar o custo de leitura nas 4 bordas, provado na fotografia comparável com bonecos a entrar pelas bordas e com a interface real do telemóvel e da PlayStation por cima, em conjunto com a Diva — Interface e GUI. Uma receita de pós-processamento copiada de outro mapa ou de outro projeto, como cores mais vibrantes, florescimento sobre as luzes e vinheta, é apenas um ponto de partida declarado e nunca uma prova, porque a mesma receita serve projetos diferentes precisamente por não conhecer o céu, a atmosfera nem a leitura de jogo deste mapa. Cada item da receita prova o seu trabalho neste mapa, ligado e desligado na mesma fotografia, como já manda a regra 205, e item que escurece uma borda onde o jogador precisa de ver sai do perfil mesmo que a fotografia parada fique mais cinematográfica. Isto é melhor do que aceitar o aspeto de cinema como sinónimo de qualidade, porque no Foge Se Conseguires uma borda escura pode custar uma fuga ou uma apanhada, e esse custo tem de estar declarado antes de o efeito ficar. Fonte: https://learn.unity.com/pathway/creative-core/unit/post-processing/tutorial/apply-post-processing-to-your-guided-project?version=6.3

## Continuação dos cursos públicos — 2026-12-13, ciclo 5

O clone de curso da Glow — Efeitos Visuais, iluminação e céu continuou neste ciclo a partir da próxima unidade exata deixada pelo ciclo 4, com 214 regras registadas, sem repetir unidades já estudadas, sem criar contas, sem pagar e sem fingir certificados. Foram lidas por inteiro 5 unidades públicas: melhorar reflexos na cena da Unity Learn com 25 minutos anunciados, simular superfícies sólidas da Unity Learn com 30 minutos anunciados, sombras da Unity Learn com 5 minutos anunciados, peso do impacto da RoClicks e o desafio final de estudo cinematográfico de iluminação da Unity Learn com 3 horas anunciadas. A abertura seguinte, aplicar iluminação ao projeto guiado da Unity Learn, devolveu o erro 429, esse pedido não foi repetido e essa unidade não é dada como concluída. O relatório completo está em `[caminho interno removido]`. Só entram as 4 regras seguintes, porque são as únicas aprendizagens comprovadamente melhores do que o método anterior e ainda não registadas. Terminar este ciclo não é terminar o curso.

### 215. Declarar a origem do reflexo por zona e nunca prometer reflexo local onde o motor só tem céu

Um objeto brilhante dentro de uma loja, de um túnel ou de uma zona coberta pode continuar a refletir o céu exterior, porque o reflexo vem de uma amostra global do ambiente e não da sala onde o objeto está. Por isso, a ficha de cada material brilhante, de cada estátua metálica e de cada vidro declara qual é a origem do reflexo em cada zona do mapa e o que acontece quando o boneco ou o objeto atravessa a transição entre exterior e interior. No Foge Se Conseguires não se promete uma sonda de reflexão local que o motor não oferece da mesma forma; compensa-se pela escolha declarada do material, baixando a metalicidade ou a luz especular do ambiente na zona coberta, ou aceitando o reflexo do céu como decisão registada e provada na fotografia comparável da transição, em conjunto com o Jeff — Modelos. Objetos brilhantes vizinhos partilham a mesma decisão de zona, em vez de cada um receber um remendo próprio, porque reflexos exatos por objeto são caros e porque decisões diferentes lado a lado leem-se como erro. Isto é melhor do que afinar o material isolado no exterior, porque o defeito só aparece ao entrar na zona coberta e porque a fidelidade ao mockup aprovado se perde exatamente nessa transição. Fonte: https://learn.unity.com/tutorial/670fea75edbc2a005b5b672d

### 216. Repartir a refletividade entre difusa e especular e nunca confundir suavidade com metalicidade

A luz refletida por uma superfície reparte-se entre reflexão difusa, que dá a cor visível do material, e reflexão especular, que mostra a fonte de luz refletida. Um metal quase não tem reflexão difusa: a cor de um metal colorido, como ouro ou cobre, é reflexão especular tingida, e não cor difusa. A suavidade apenas foca a reflexão especular, tornando o brilho mais concentrado e a forma da fonte mais visível; uma superfície muito suave com metalicidade em 0 continua a ser um não metal brilhante, como mármore polido ou plástico, e um metal com suavidade baixa continua a ser metal, apenas baço. Por isso, o diagnóstico de uma estátua, de um altar ou de uma aura metálica faz-se na grelha de 2 perguntas separadas: quanto da luz é difusa e quanto é especular, e quão focado está esse brilho. Subir a suavidade para tentar criar metal, ou subir a metalicidade para tentar focar um brilho difuso, corrige o botão errado e parte a cor aprovada no mapa seguinte. Isto é melhor do que afinar brilho a olho, porque cada sintoma passa a apontar para 1 dos 2 botões e porque a cor do ouro aprovado se mantém quando o céu muda. Fonte: https://learn.unity.com/tutorial/simulate-solid-surfaces

### 217. Orçamentar quem projeta sombra por geometria e usar sombra falsa só como marcador de aterragem declarado

O custo de uma sombra em tempo real cresce com a geometria desenhada no mapa de sombras e com o número de luzes que projetam sombra, e não apenas com o número de objetos visíveis. Por isso, a ficha de cada mapa conta também quem projeta sombra: peças decorativas, modelos do marketplace por inspecionar, peças visuais presas ao corpo e objetos não iluminados nascem sem projetar sombra, e só projeta quem muda a leitura do jogo, em conjunto com o Jeff — Modelos e com o Bug — Desempenho e Lag. Pintar informação de luz fixa na textura real de uma superfície, pedida à Icon — Imagem com a ficha da regra 198 quando for textura nova, é preferível a acrescentar uma luz em tempo real para um brilho que nunca muda. Uma sombra falsa simples por baixo do boneco, como um plano com textura desfocada real, só entra como marcador de aterragem declarado, com tamanho e opacidade registados e provados em salto alto e baixo, e nunca substitui a silhueta cinzenta aprovada pelo o diretor nem esconde os pés que a aura tem de deixar ver. Isto é melhor do que desligar sombras ao acaso quando o jogo fica pesado, porque o orçamento de quem projeta passa a ser conhecido antes da versão e porque a leitura da aterragem não depende de uma luz dinâmica cara. Fonte: https://learn.unity.com/tutorial/shadows-3224?language=en

### 218. Dar peso ao impacto por antecipação, 1 relógio do efeito e tremor que não acumula, sem congelar a simulação

O peso de um impacto constrói-se antes do contacto e não apenas no instante dele: um brilho que encolhe para o ponto de contacto ou partículas que se juntam para dentro durante cerca de 0,1 a 0,15 segundos dizem ao olho onde olhar, e o pico continua a nascer do marcador de animação, como manda a regra 14. Todas as camadas do mesmo impacto, partículas, peças visuais, luzes e rastos, avançam pelo mesmo relógio do efeito, para nenhuma camada continuar a velocidade inteira enquanto outra abranda. Os clarões de ecrã inteiro duram apenas entre 0,03 e 0,15 segundos, ficam reservados aos momentos grandes e respeitam o teto de intermitência da regra 27 e o controlo do jogador da regra 42. O tremor de câmara é só de rotação, desvanece com a distância, como ponto de partida entre cerca de 150 e 350 studs, retira em cada fotograma o desvio que acrescentou no fotograma anterior, para nunca acumular nem inclinar a vista, e tem sempre um fim garantido. As vidas declaradas por papel servem de ponto de partida mensurável: clarões entre 0,03 e 0,15 segundos, crescentes e cortes entre 0,15 e 0,4 segundos, corpo de explosão entre 0,35 e 1,2 segundos e anéis e detritos entre 0,4 e 1,4 segundos. Nada disto congela a simulação nem a animação do atacante no Foge Se Conseguires, porque a regra 16 já rejeita essa congelação num jogo de apanhada e de fuga. Isto é melhor do que acrescentar brilho no instante do contacto, porque a antecipação e o relógio único fazem o impacto ler-se como 1 acontecimento e porque o tremor sem acumulação nunca se transforma no relatório de câmara partida. Fonte: https://roclicks.gg/resources/animation/hit-feel

## Continuação dos cursos públicos — 2026-12-13, ciclo 6

O clone de curso da Glow — Efeitos Visuais, iluminação e céu continuou neste ciclo a partir do estado real deixado pelo ciclo 5, com 218 regras registadas, sem repetir a lição de melhorar reflexos na cena da Unity Learn com 25 minutos anunciados, que já tinha sido concluída no ciclo 5, e sem repetir neste ciclo o pedido da lição de aplicar iluminação ao projeto guiado da Unity Learn com 60 minutos anunciados, que tinha devolvido o erro 429 no ciclo 5. Foi lida por inteiro 1 unidade pública nova, criar efeitos translúcidos e transparentes da Unity Learn, com 20 minutos anunciados. A abertura seguinte, adicionar textura física com mapeamento de relevo da Unity Learn, com 15 minutos anunciados nos excertos públicos, devolveu o erro 429 e esse pedido não foi repetido neste ciclo. As aberturas de 2 fontes públicas de outra origem também devolveram o erro 429 no serviço de leitura e esses pedidos não foram repetidos neste ciclo. O relatório completo está em `[caminho interno removido]`. Só entram as 3 regras seguintes, porque são as únicas aprendizagens comprovadamente melhores do que o método anterior e ainda não registadas. Terminar este ciclo não é terminar o curso.

### 219. Desenhar vidro por reflexão especular e tinta, com as 2 faces declaradas, e nunca por metalicidade parcial

Um vidro limpo quase não tem reflexão difusa: a leitura dele vem da reflexão especular na superfície lisa, de uma tinta ligeira e das imperfeições que criam um pouco de reflexão difusa. Por isso, a ficha de cada vidro, de cada cúpula transparente e de cada barreira translúcida declara em separado a tinta, a transparência, a fonte do brilho especular e se o volume transparente precisa de desenhar a face da frente e a face de trás. Um volume fechado desenhado só pela face da frente lê-se como um recorte, porque a metade de trás desaparece. No extremo oposto, alfa a 0 sem reflexão especular preservada é invisibilidade total, e não vidro muito limpo. A sugestão da lição da Unity de dar um pouco de metalicidade a um vidro que não é metal não entra no Foge Se Conseguires, porque a regra 40 já manda metalicidade binária no Roblox e porque esse atalho trocaria a cor e a leitura do material aprovado. Isto é melhor do que subir transparência e brilho a olho, porque cada defeito passa a ter 1 causa declarada: falta de face de trás, falta de especular, tinta a mais ou alfa no extremo errado. A prova faz-se rodando a câmara à volta do volume, nos fundos claro, escuro e neon já obrigatórios, e sem tapar o boneco nem a leitura do apanhador. Fonte: https://learn.unity.com/tutorial/create-translucent-and-transparent-effects

### 220. Aprovar recorte de alfa pelo limiar e pela cobertura à distância de jogo, e não apenas de perto

Num recorte de alfa, o limiar decide onde a silhueta acaba. Um limiar demasiado baixo deixa píxeis de alfa fraco entrarem e a orla branca ou clara aparece. Um limiar demasiado alto corta píxeis que ainda pertenciam à forma e a folha, a rede ou a vedação ganha buracos e perde a borda. À distância, a média dos píxeis nos mapas de redução baixa o alfa médio e a mesma forma pode degenerar ou desaparecer, mesmo quando de perto estava aprovada. Por isso, o contrato visual mensurável de cada recorte regista o limiar aprovado, a fração da silhueta que passa esse limiar na imagem de origem e a mesma leitura à distância de jogo, no telemóvel e na PlayStation, antes de a textura ser aceite. A cor escondida sob a transparência continua a ser tratada pela regra 34 e o recorte opaco continua a ser preferido pela regra 149; esta regra acrescenta a cobertura à distância, que nenhuma das 2 media. Isto é melhor do que aprovar a folha ampliada no editor, porque o defeito que o jogador vê é a árvore a desaparecer ou a orla a brilhar à distância real da ronda. Fontes: https://learn.unity.com/tutorial/create-translucent-and-transparent-effects e https://asawicki.info/articles/alpha_test.php5

### 221. Separar desenhar as 2 faces de iluminar as 2 faces numa superfície fina

Desenhar a face de trás de uma folha, de uma bandeira ou de uma placa fina não garante que essa face seja iluminada como a face da frente. As normais da malha apontam numa só direção, pelo que a face de trás pode receber a reflexão especular de forma diferente e aparecer mais clara ou mais escura do que a face da frente, mesmo com o mesmo material. Por isso, a ficha de cada superfície fina de 2 faces declara como as normais foram tratadas, qual é a suavidade ou a rugosidade aprovada e o resultado visto de cima, de baixo, de frente e de trás, na mesma luz. Quando a face de trás destoa, a primeira correção é reduzir o especular dessa superfície ou corrigir as normais e a geometria com o Jeff — Modelos, e nunca acrescentar uma luz nova para esconder uma normal invertida. Isto é melhor do que julgar a folha só do lado bonito, porque a câmara do jogo roda à volta do boneco e o lado errado é exatamente o lado que o jogador que foge vai ver. Fonte: https://learn.unity.com/tutorial/create-translucent-and-transparent-effects


## Aprendizagem de curso de 2026-12-13

1. Antes de acrescentar luzes, reler os requisitos de iluminação registados e separar a luz fixa de uma só hora do dia da luz dinâmica que muda o ambiente, porque luz dinâmica sem requisito registado custa desempenho sem ganho provado. Fonte pública: https://learn.unity.com/pathway/creative-core/unit/lighting/tutorial/apply-lighting-to-your-guided-project?version . Próxima unidade exata registada: Add physical texture with bump mapping, da Unity Learn.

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

1. Usar mapa de normais para relevo fino sem acrescentar polígonos e reservar mapa de altura apenas para relevo dramático, porque o mapa de altura estica o mapa base e esse defeito aparece onde a cor não é lisa. Fonte pública: https://learn.unity.com/pathway/creative-core/unit/shaders-and-materials/tutorial/add-physical-texture-with-bump-mapping .

2. Usar 1 máscara de detalhe para proteger as zonas que não devem receber o mapa de detalhe e reservar o mapa de emissão para as áreas que realmente brilham, porque detalhe e brilho aplicados à superfície inteira apagam o contraste que separa 1 objeto do objeto vizinho. Fonte pública: https://learn.unity.com/tutorial/66fc4160edbc2a0023a25353 .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:26

1. Antes de criar um efeito visual, declarar se ele muda vértices ou píxeis e registar a relação entre sombreador, material e malha, porque deformação de forma pertence à etapa dos vértices, cor e brilho pertencem à etapa dos píxeis e trocar as 2 etapas muda o custo e o resultado sem mudar o nome do efeito. Fonte pública: https://learn.unity.com/tutorial/course-introduction-shadergraph?language=en .

## Curso, ciclo seguinte imediato de 2026-12-13 às 00:28

1. Declarar cada valor ajustável de 1 efeito como propriedade nomeada e exposta no material, em vez de o esconder dentro dos nós, porque só a propriedade exposta pode ser afinada por material sem reconstruir o efeito inteiro e sem partir os outros materiais que o usam. Fonte pública: https://learn.unity.com/tutorial/understanding-shader-graph?language=en .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:32

1. Separar a cena de desenvolvimento, onde cada efeito é testado isolado, da cena de apresentação, onde o efeito final é julgado no ambiente completo, e da cena de referência, onde os exemplos aprovados ficam guardados, porque testar e aprovar na mesma cena faz 1 efeito parecer correto no vazio e falhar quando entra no mapa real. Fonte pública: https://learn.unity.com/course/get-started-with-shader-graph/unit/unit-1-introduction/tutorial/course-project-set-up?language=en .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:33

1. Para destacar 1 objeto interativo sem o pintar inteiro, usar o efeito de Fresnel para fazer as bordas brilharem mais do que o centro e expor a cor e a força como propriedades do material, porque o destaque fica na silhueta que o jogador lê à distância e cada material pode ser afinado sem reconstruir o efeito. Fonte pública: https://learn.unity.com/tutorial/create-a-highlight-shader?language=en .


## Curso, ciclo de coordenação dos 13 clones de 2026-12-13

1. Construir o destaque de 1 objeto com o efeito de Fresnel, que é forte nas bordas da silhueta e fraco no centro virado para a câmara, ligado à emissão e à transparência, porque esse gradiente de borda destaca sem tapar o objeto e um brilho uniforme apaga a forma que se quer mostrar. Fonte pública: https://learn.unity.com/course/get-started-with-shader-graph?version=6.3 .


## Curso, ciclo final de coordenação dos 13 clones de 2026-12-13

1. Separar efeito de objeto de efeito de ecrã inteiro e declarar qual dos 2 é usado, porque pontilhado de ecrã inteiro muda todos os píxeis da cena e aplicado como efeito de objeto produz o resultado errado no sítio errado. Fonte pública: https://learn.unity.com/course/get-started-with-shader-graph/unit/unit-1-introduction/tutorial/course-project-set-up?language=en .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:36

1. Construir o holograma como a soma controlada de 3 efeitos separados, Fresnel, linhas animadas e cintilação, sobre 1 material sem iluminação, porque separar os 3 efeitos permite ajustar a leitura das bordas, o movimento e a instabilidade sem 1 efeito esconder os outros 2. Fonte pública: https://learn.unity.com/tutorial/create-a-hologram-shader?language=en .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:39

1. Deslocar os vértices no espaço do objeto e misturar a posição original com a posição deslocada através de 1 interpolação controlada com o valor registado, porque o espaço do objeto mantém a deformação presa à geometria quando o objeto se move e a interpolação permite dosear a instabilidade sem perder a forma de base do holograma. Fonte pública: https://learn.unity.com/tutorial/create-a-hologram-shader-with-vertex-displacement?language=en .


## Partilha reforçada entre áreas necessárias — 2026-12-13

Ordem integral do o diretor: «Imagina, volto a dizer, se não estraga, a gente pode continuar a partilhar informação e conhecimento de um agente ao outro. Imagina, já está dito que todos têm que saber o têm que ter o conhecimento do bug, mas há agentes que precisam de conhecimento de outros agentes para também fazer as certas coisas, tal como o Carlos precisa de saber como fazer animações num movimento, os efeitos do movimento e etc, os pulls, whatever. Entretanto, tu já me mandaste aqui qualquer coisa, eu já vou ver. Tu criaste as duas imagens para os modos de jogo, nice, mas não criaste as imagens para as novas imagens para o, yes, as novas imagens para o o login e as novas imagens para a imagem de jogo e as novas imagens para o o loading das de quando a gente vai para as partidas. Entretanto, precisamos de saber, precisamos de mudar o nome do jogo não mudar o nome do jogo em si, mas mudar o que o nome do jogo diz, nós precisamos de colocar lá entre parênteses ou entre aspas bem chamativo com alguma cor ou de alguma forma que as pessoas olhem e queiram vir escrito beta não sei se antes ou depois do nome tem que estar escrito beta porquê? O jogo está na versão beta ainda. E na versão beta quem jogar na versão beta vai ter o título um título exclusivo só de quem jogou na versão beta. Isso é uma cena bueda fixe. Tá, agora vou ver o que tu me mandaste.»

Esta secção regista, para Glow — Efeitos Visuais, iluminação e céu, o reforço da partilha de conhecimento entre agentes. A partilha continua porque não estraga: as regras do o diretor vêm em 1.º lugar, o conhecimento ativo da própria área vem em 2.º lugar e o conhecimento recebido de outras áreas vem em 3.º lugar. Se uma aplicação concreta da partilha entrar em conflito com uma regra do o diretor, com uma aprovação dele ou com a invariante da área dona, essa aplicação para, o conflito fica registado e a decisão sobe ao Kurama — Gerente e coordenador, com coordenação do Zé — Subgerente, sem improvisar.

Conhecimento do Bug — Desempenho, lag e erros: este agente tem de ter e de usar o conhecimento do Bug — Desempenho, lag e erros. As fontes obrigatórias são o compêndio `[caminho interno removido]`, o catálogo `[caminho interno removido]`, a checklist universal de 30 pontos registada neste ficheiro e o conhecimento vivo em `[caminho interno removido]`. O compêndio é uma fotografia reunida numa data; quando existir uma secção mais recente no conhecimento vivo do Bug — Desempenho, lag e erros, é essa secção recente que se lê também, sempre sujeita às regras do o diretor. Antes de cada tarefa, este agente relê as secções do Bug — Desempenho, lag e erros que tocam nos ficheiros, nos sistemas e nas invariantes dessa tarefa.

Conhecimento necessário de outras áreas para Glow — Efeitos Visuais, iluminação e céu:

1. De Icon — Imagem: texturas e máscaras com alfa suave, grelha exata e silhueta legível em tamanho pequeno, verificando em conjunto transparência, franjas, escala, movimento, custo e leitura ao longe.
2. De Carlo — Movimento e animação: as poses e as trajetórias de corrida, impulso, deslize, salto, corrida na parede e puxões, para fantasmas, sombra, trilhos e aura acompanharem o corpo sem o esconder e sem nascerem vazios.
3. De Nico — Lógica do jogo: o momento, a duração e o fim de cada habilidade e de cada aura decididos pelo servidor, incluindo equipar, trocar, remover, morrer e renascer.
4. De Diva — Interface/GUI: os fundos e os brilhos da interface sem tapar texto, ícones nem botões clicáveis.
5. De Jeff — Modelos e Luna — Decoração e posicionamento: as superfícies, a luz e a composição do lobby e dos mapas, para o efeito ser legível no lugar real onde vai viver.
6. De DJ — Som e música: o início e o fim sonoros de cada efeito, para som e imagem nascerem e acabarem juntos.
7. De Bug — Desempenho, lag e erros: todo o conhecimento do Bug, incluindo orçamento de partículas, qualidade baixa, delineado do apanhador nunca escondido, delineado azul ténue dos corredores e anel do chão separado da aura.

Protocolo de consulta em cada tarefa: 1) identificar as áreas vizinhas tocadas pela tarefa; 2) ler as secções relevantes do `CONHECIMENTO-ATIVO.md` dessas áreas e do mapa central `[caminho interno removido]`; 3) trocar conclusões com os agentes envolvidos antes de fechar o pacote quando a tarefa atravessar áreas; 4) registar divergências em vez de as esconder; 5) entregar com a prova das invariantes acopladas, para o Bug — Desempenho, lag e erros auditar a candidata guardada exata nas 4 portas antes de qualquer publicação.

Receber conhecimento não transfere a propriedade de nenhuma área, não autoriza alterar ficheiros fora da tarefa atribuída, não transforma este agente em dono nem em auditor independente da área vizinha e não autoriza publicar o jogo. Quem corrige continua a ser o agente dono da área do erro, o Bug — Desempenho, lag e erros continua a detetar, a explicar, a ensinar, a bloquear e a verificar, e nenhuma tarefa fecha sem a prova exigida e sem o OK ao vivo do o diretor quando ele se aplica.


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:40

1. Criar pixelização quantizando as coordenadas de textura, multiplicando pelo tamanho de píxel declarado, aplicando a função de chão e dividindo outra vez, e corrigir erros de amostragem com mipmapping baseado em gradiente, porque quantizar sem corrigir a amostragem produz cintilação e blocos instáveis quando a superfície se move ou muda de distância. Fonte pública: https://learn.unity.com/course/get-started-with-shader-graph/unit/unit-4-pixel-and-dithering-shaders/tutorial/create-a-pixel-shader?language=en .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:42

1. Criar o efeito de pontilhado de ecrã inteiro como uma passagem final sobre a cor já renderizada da cena, com limiares distribuídos por uma matriz de Bayer e com o material ligado à linha de renderização e não a objetos individuais, ligando e desligando o efeito por uma interação declarada, porque aplicar o padrão objeto a objeto muda o tamanho dos pontos com a distância e impede simular de forma coerente os tons e a transparência que o padrão deve produzir no ecrã inteiro. Fonte pública: https://learn.unity.com/course/get-started-with-shader-graph/unit/unit-4-pixel-and-dithering-shaders/tutorial/create-a-full-screen-dithering-shader?language=en&version=6.3 .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:44

1. Duplicar o sombreador de pontilhado já provado antes de acrescentar a cor, remapear as cores da cena para uma paleta declarada e controlar a intensidade da mistura entre o efeito completo e a cor original com 1 parâmetro de opacidade do pontilhado, porque construir a versão a cores do zero perde a prova da versão anterior e uma mistura sem parâmetro declarado não permite afinar o efeito sem o reconstruir. Fonte pública: https://learn.unity.com/tutorial/create-a-full-screen-dithering-shader-with-color?language=en .


## Curso, ciclo seguinte imediato de 2026-12-13 às 00:48

1. Gerar ondas simples de líquido com 1 função seno que combina a posição de cada píxel com o tempo, controlando frequência, velocidade e amplitude, e reservar texturas de ruído pré-feitas para padrões complexos, porque o seno produz oscilação suave e barata em tempo real enquanto ruído complexo calculado por píxel gasta desempenho sem ganho visível. Fonte pública: https://learn.unity.com/course/get-started-with-shader-graph/unit/unit-5-three-types-of-liquid-shaders/tutorial/create-a-liquid-shader-with-wave-animation?language=en .


## Fundos das páginas em ciclo infinito, sem quebrar nem parar — 2026-12-13

Mensagem integral do o diretor: «Não consegui entender porque é que porque é que são necessários os ícones dos modos, entretanto, os efeitos não podem quebrar no meio, ou seja, tipo, tem que ser um loop infinito. Eles não podem parar de cair. Porque senão parece que está bugado. Percebes isso?.»

1. Enquanto uma página ou aba estiver aberta, o efeito de fundo corre em ciclo infinito e os motivos nunca param de cair ou de se mover. Moedas, estrelas cadentes, orbes, coroas, bilhetes, baúzinhos, pétalas e faíscas não podem quebrar no meio, não podem acabar ao fim de uma passagem, não podem deixar uma faixa vazia e não podem ficar parados à espera de um recomeço visível, porque isso parece um erro do jogo.
2. Cada motivo que sai pelo fundo do painel reentra pelo topo, fora da área visível, com a mesma densidade e com a cobertura completa das 4 bordas mantidas em todos os instantes. A reciclagem faz-se por reaproveitamento dos mesmos elementos, sem criar nem destruir elementos em cada volta, e a posição calcula-se a partir do tempo decorrido com resto da divisão pela altura total do percurso, para a volta ser contínua e sem salto visível.
3. A troca de aba não para o movimento nem reinicia a queda do zero: mudam os motivos e as cores dessa aba e a queda continua nas mesmas fases, para o jogador nunca ver o fundo morrer e renascer.
4. A única paragem permitida é fechar a página, porque aí o efeito deixa de existir no ecrã e o custo volta a 0. Ao reabrir, o fundo já nasce distribuído pela página inteira, com motivos no topo, no meio e no fundo, e nunca nasce vazio para depois se encher.
5. Qualidade baixa reduz a quantidade ou a frequência de atualização, mas não quebra o ciclo nem cria faixas vazias. Movimento reduzido só pode tornar o fundo estático se essa preferência estiver ligada pelo jogador; sem essa preferência, o efeito continua sempre a mexer.
6. Prova obrigatória antes de publicar: com a página aberta durante, pelo menos, 60 segundos, registar imagens no início, aos 10 segundos, aos 30 segundos e aos 60 segundos e confirmar que há motivos a cair nas 4 bordas e nas 9 zonas da página em todos os instantes, sem paragem, sem quebra e sem faixa morta. A prova final continua a ser o teste ao vivo do o diretor.
7. Nada foi publicado com este registo, porque o o diretor mandou não fazer mais atualização nenhuma enquanto não testar a versão que está no ar.


## Aprendizagem promovida no ciclo de cursos de 2026-12-13 depois das 01:02
Cada efeito de partículas tem de ser pensado em 4 fases separadas: nascimento, estado inicial, mudança durante a vida e desenho final.


## Aprendizagem promovida no ciclo de cursos de 2026-12-13 depois das 01:05
1 efeito de partículas mágico tem de ser julgado por critérios declarados antes de ser construído, com pelo menos 1 elemento de aleatoriedade e com mudança de cor ao longo do tempo.


## Aprendizagem promovida no ciclo de cursos de 2026-12-13 depois das 01:06
A configuração da câmara tem de ser escolhida a partir dos requisitos declarados do projeto e não por hábito, declarando se a câmara é totalmente dinâmica, fixa ou presa à personagem e qual é o tipo de plano pretendido, porque a câmara decide aquilo que o jogador vê e a maneira como ele vive a cena, e 1 efeito julgado numa câmara errada pode parecer certo no editor e falhar na vista real do jogador.

## Curso, ciclo 7 de 2026-12-13 — líquido, referência, ciclo sem salto e partículas filhas

1. Num líquido dentro de um recipiente, o nível de enchimento calcula-se no espaço do mundo e em relação ao centro do recipiente, com corte seco por limiar, e a face de trás recebe uma cor própria para fingir a superfície de cima do líquido, porque assim o líquido fica horizontal quando o recipiente roda, ganha volume sem geometria nova e a referência do modelo tem de ficar perto do centro de massa para a distribuição não parecer torta. Fonte pública: https://learn.unity.com/tutorial/create-a-simple-liquid-shader?language=en .
2. A oscilação de um líquido conduzida pelo movimento nasce da velocidade linear e da velocidade angular do recipiente, só nos 2 eixos horizontais, com valor máximo limitado, com recuperação por mola e com amortecimento da velocidade em cada fotograma, porque sem limite e sem amortecimento a superfície sai do recipiente ou nunca volta ao repouso, e sem entrada de movimento ela mexe igual parada e a correr. Fonte pública: https://learn.unity.com/tutorial/create-a-physics-driven-liquid-shader?language=en .
3. Um efeito em ciclo salta no reinício quando as partículas nascem no fotograma 0 sem história; a correção é pré-aquecer o efeito, simulando a idade que as partículas já deviam ter quando ele aparece, ou usar 1 ciclo perfeito com a mesma distribuição no início e no fim, e só usar dissolução cruzada quando o efeito é único e não um ciclo contínuo, porque dissolver esconde o salto sem corrigir a distribuição e pode deixar uma faixa vazia. Fonte pública: https://www.particlefx.studio/guides .
4. Antes de mexer em parâmetros, cada efeito novo é comparado com 1 referência real ou aprovada, decomposta em partes construíveis e lida do nascimento à morte, com espaço negativo declarado à volta da forma principal, porque um efeito pode estar cheio de partículas e continuar ilegível, e realista ou bonito não é o mesmo que ocupado. Fonte pública: https://www.madvfx.com/courses/realistic-vfx-masterclass .
5. Numa partícula que ressalta, a elasticidade é 1 número entre 0 e 1 que diz quanta energia se perde no choque, e as partículas filhas nascidas de 1 explosão têm tempo de vida próprio, separado do tempo de vida da partícula mãe, porque sem perda de energia o ressalto nunca acalma e sem vida própria as filhas morrem todas com a mãe em vez de dissiparem em tempos diferentes. Fonte pública: https://en.khanacademy.org/computing/pixar/effects/particle/v/effects-overview?ref=Pixar_Recommended_videos .

## Curso, ciclo 8 de 2026-12-13 — aceleração por tempo do efeito e densidade do líquido

1. A curva de aceleração escolhe-se pelo tempo do efeito e não por gosto: o impacto e a saída aceleram até ao contacto, para chegarem a velocidade máxima no instante decisivo, o recuo e a chegada desaceleram até assentar, o balanço parado e o brilho que respira desaceleram nos 2 extremos, e só a rotação ou o deslocamento que nunca começa nem para à vista fica linear, porque desacelerar para dentro do impacto tira força ao contacto e acelerar tudo da mesma maneira faz todos os movimentos flutuar. Fonte pública: https://www.particlefx.studio/guides/easing-game-animation .
2. Num líquido conduzido pelo movimento, a densidade declarada manda em 2 valores ligados: líquido mais denso oscila mais devagar e recupera mais depressa para o repouso, e líquido menos denso oscila mais depressa e recupera mais devagar, com a rotação em torno de 1 eixo horizontal a alimentar a oscilação do eixo perpendicular, porque mudar só a velocidade sem mudar a recuperação faz a superfície parecer água fina num recipiente pesado ou mel num recipiente leve. Fonte pública: https://learn.unity.com/tutorial/create-a-physics-driven-liquid-shader?language=en .


## Ícones novos apagados e reutilização dos aprovados — 2026-12-13 à 01:19 WET
- Mensagem integral do o diretor: «Porque é que estás a fazer ícones novos? Já tinhas os ícones. Apaga estes ícones elimina da memória da existência estes novos ícones que fizeste tu tens os ícones feitos e guardados os que foram aprovados que estão dentro do jogo.»
- Os ícones novos não aprovados dos modos e os sprites novos dos fundos foram removidos do espaço de trabalho e das referências ativas.
- Regra ativa: não criar ícones novos quando já existem ícones feitos, guardados e aprovados dentro do jogo; reutilizar esses ícones aprovados. Só criar um ícone novo se o o diretor pedir expressamente um ícone que ainda não exista.

## Curso, ciclo 9 de 2026-12-13 — fluxo, mapa de gradiente, rede, linha e fumo desenhado

1. Uma imagem parada anima-se em ciclo sem salto com 2 cópias deslocadas ao longo do campo de fluxo, desfasadas de meio ciclo e dissolvidas uma na outra, cada uma visível por inteiro quando está em repouso e escondida quando salta para trás, com 1 zona presa que não se mexe, como a base da chama ou o centro do portal, e com a velocidade igual à força dividida pelo ciclo, porque 1 só cópia salta no reinício e força a mais borra o detalhe em vez de o mover. Fonte pública: https://www.particlefx.studio/guides/animate-image-flow-map .
2. Um efeito constrói-se 1 vez em cinzentos e ganha as cores no fim por 1 rampa de 2 a 5 cores lida pela claridade de cada píxel, com a opacidade das partículas baixa o suficiente para as sobreposições não saturarem a branco e com a rampa aplicada antes do florescimento, porque assim 1 só textura cinzenta serve fogo, gelo, veneno e luz sagrada como desenhos de cor próprios, e não como tingimentos, sem pagar 1 textura única por cor. Fonte pública: https://www.particlefx.studio/guides/gradient-map-vfx .
3. Numa rede de linhas entre partículas, o custo e a confusão mandam-se pelo número máximo de ligações por partícula e pela distância máxima, com as linhas a desvanecer e a afinar com a distância e a herdar a opacidade das partículas, porque sem teto de ligações o número de linhas cresce muito mais depressa do que o número de partículas e sem desvanecimento cada linha aparece e desaparece de repente na distância limite. Fonte pública: https://www.particlefx.studio/guides/plexus-effect .
4. Uma linha brilhante escreve-se animando o fim visível de 0 a 1 e apaga-se animando o início visível atrás dele, para a cauda perseguir a cabeça, e um segmento que corre para sempre fecha o ciclo com voltas inteiras por ciclo, porque desvanecer a linha inteira não mostra direção nem progresso e uma volta fracionária salta na costura do ciclo. Fonte pública: https://www.particlefx.studio/guides/neon-line-draw-on .
5. O fumo desenhado é matéria e não luz: mistura normal, opacidade segurada no máximo e tamanho que salta acima do tamanho final, assenta, segura e encolhe até zero, com contorno em tinta escura tingida da cor do assunto e não em preto puro, porque desvanecer fumo torna-o transparente como vidro e o preto puro corta a forma em vez de a desenhar. Fonte pública: https://www.particlefx.studio/guides/cartoon-smoke-toon-vfx .

## Memória obrigatória dos ícones aprovados — 2026-12-13 à 01:20 WET
- Mensagem integral do o diretor: «Aqueles uma memória com todos os ícones aprovados todas as coisas que a ícone fez que foi aprovado tem que estar lá ok? e sempre que é preciso fazer alguma coisa com ícones ou whatever tem que ser acessado essa memória ok?»
- Memória única: `[caminho interno removido]`, com dados em `[caminho interno removido]`.
- Antes de qualquer tarefa com ícones, imagens, fundos, mockups ou GUI, aceder primeiro a essa memória, procurar o registo aprovado e reutilizar o ficheiro e o ID exatos.
- Não criar um ícone novo quando já existe um ícone feito, guardado e aprovado dentro do jogo. Só criar um ícone novo se o o diretor pedir expressamente um ícone que ainda não exista.
- Depois de qualquer aprovação, subida, ligação, substituição ou rejeição, atualizar a memória de imediato.

## Curso, ciclo 10 de 2026-12-13 — montagem, impacto, bandos, textura, céu de teste e rasto

1. Numa revelação de texto, de logótipo ou de moedas a voar para o contador, cada partícula recebe 1 ponto de destino próprio dentro da forma, com os tempos de reunir, formar e largar declarados em segundos de linha do tempo quando todas têm de aterrar no mesmo instante, com a ordem de entrada declarada, da esquerda para a direita, de baixo para cima ou da borda para dentro, e com 1 camada separada só para o contorno quando o texto é pequeno; as partículas nascem onde a espera se lê como intenção, como um anel aos pés ou uma fonte por baixo, e texto pequeno pede menos partículas e maiores, porque milhares de pontos minúsculos custam área de píxeis sem melhorar a leitura. Fonte pública: https://www.particlefx.studio/guides/particle-text-logo-reveal .
2. O fotograma de impacto de animé, com a imagem cortada para tinta e papel durante 1 a 3 fotogramas, reserva-se para o golpe grande e final, nunca para todos os golpes, e quando a cor regressa o resultado, clarão, faíscas ou anel, já está no tamanho inteiro; as linhas de foco deixam o centro livre, afunilam para dentro e redesenham-se em rajadas curtas como desenho à mão, porque um corte repetido em cada golpe deixa de significar peso e um resultado ainda a crescer depois do corte lê-se como atraso. Fonte pública: https://www.particlefx.studio/guides/anime-impact-frame .
3. Num bando decorativo, o tipo de grupo manda-se pelo alinhamento com os vizinhos: alinhamento perto de 0 faz enxame, de 1 a 2 faz bando e de 3 a 6 faz cardume que vira como 1 só, com espaço pessoal perto do tamanho da imagem, velocidade mínima perto de metade da máxima para aves e morcegos nunca pairarem, e camadas perto e longe como bandos separados com tamanhos e velocidades diferentes; em ciclo perfeito, cada partícula só interage com as nascidas no mesmo ciclo, porque interagir com o ciclo anterior impede o ciclo de fechar igual. Fonte pública: https://www.particlefx.studio/guides/boids-flocking-particles .
4. A textura de partícula nasce branca ou cinzenta, com o último ponto do gradiente em alfa 0 para as sobreposições não mostrarem discos duros, provada sobre fundo escuro, quadriculado e claro, e com o tamanho escolhido pelo uso, 64 píxeis para faíscas pequenas, 128 para a maior parte dos brilhos e 256 apenas para anéis e raios desenhados grandes; as definições e a semente que geraram a textura viajam com ela e ficam registadas na ficha pedida à Icon — Imagem, porque a mesma definição com a mesma semente refaz os mesmos píxeis e uma textura maior do que o desenho no ecrã só paga memória. Fonte pública: https://www.particlefx.studio/guides/make-particle-sprites .
5. Antes de corrigir costuras de um céu às cegas, constrói-se 1 céu de teste descartável com cada face de cor lisa, com o nome da face escrito no meio e com 1 seta para a borda de cima; 1 só volta a olhar em redor mostra onde cada face caiu e para onde está rodada, e a correção das imagens reais faz-se numa só passagem, em vez de várias subidas e descidas a adivinhar trocas entre esquerda, direita, frente e trás. Fonte pública: https://www.craftane.com/rblxtutorials/how-to-make-a-custom-skybox-roblox .
6. A textura de um `Trail` ou de um `Beam` desenha-se como faixa vertical, porque o eixo vertical da imagem corre ao longo do comprimento da fita e o eixo horizontal atravessa a largura, com o topo da imagem na cabeça do rasto e o fundo na cauda; o rasto afiado de um projétil deixa os primeiros cerca de 15 por cento do comprimento transparentes, para haver um intervalo atrás da cabeça, e os segmentos de um feixe são pelo menos o número de chaves de cor e de transparência menos 1, e 20 ou mais numa curva visível, porque uma textura desenhada ao comprido sai atravessada na fita e um feixe com segmentos a menos não mostra as chaves que foram declaradas. Fonte pública: https://github.com/S4US/Roqer/blob/main/apps/desktop/agent/skills/roblox-animation-vfx/references/vfx-motion.md .
7. Uma forma sustentada, como orbe, selo ou camada de aura que tem de segurar a forma sem enxame, faz-se com cópias paradas em dissolução cruzada: `Rate` multiplicado por `Lifetime` entre cerca de 2 e 4, transparência que entra, segura no meio da vida e sai, e rotação aleatória em cada cópia, para a forma segurar e tremer de leve com poucas partículas vivas em vez de pagar centenas; os valores de taxa e de brilho extremos da mesma fonte foram rejeitados por violarem o orçamento já obrigatório. Fonte pública: https://github.com/S4US/Roqer/blob/main/apps/desktop/agent/skills/roblox-animation-vfx/references/vfx-motion.md .

## Curso, ciclo 11 de 2026-12-13 — fumo desenhado por inteiro, massa única e centro denso

1. Num efeito desenhado de matéria, como fumo, poeira ou nuvem de impacto, cada camada é 1 massa única que se lê como 1 só forma: o que deve ler-se como 1 nuvem fica numa só camada, e fogo, fumo e faíscas vão em camadas separadas; para dar profundidade sem enxame, põe-se 1 camada traseira mais escura por baixo de 1 camada da frente mais clara, com menos partículas e mais pequenas, porque misturar papéis na mesma camada parte a silhueta e 2 massas iguais sobrepostas leem-se como 2 nuvens a competir. Fonte pública: https://www.particlefx.studio/guides/cartoon-smoke-toon-vfx .
2. Uma nuvem desenhada com centro denso e borda irregular faz-se com 1 só disparo de velocidade inicial em intervalo amplo e arrasto forte declarado na ficha: as partículas rápidas param na borda da nuvem, as lentas preenchem o meio, e vidas espalhadas em intervalo fazem os tufos sair 1 a 1 em vez de desaparecerem todos no mesmo instante, porque velocidade uniforme faz um anel oco e vida única faz a nuvem apagar-se como 1 carimbo. Fonte pública: https://www.particlefx.studio/guides/cartoon-smoke-toon-vfx .

## Curso, ciclo 12 de 2026-12-13 — estado sem aprendizagem nova promovida

Neste ciclo foram lidas por inteiro 2 páginas públicas registadas no fim do ciclo 11, o guia Roblox VFX da SkillMD, com 214 linhas, e a página da série gratuita do Adobe Animate da VFX Apprentice, com 160 linhas, e nenhuma aprendizagem nova foi promovida, porque o conteúdo já estava registado, continuava por confirmar ou vinha apenas de resumos de página. O Visual Effects in Animation da Wizape e o Particle Effects and Beam Tools in Firestorm da Edu AI Last voltaram a devolver o erro 429 e os pedidos não foram repetidos nem contornados. O registo completo está em `[caminho interno removido]` e a próxima unidade exata é o Visual Effects in Animation da Wizape.


## Liberdade de pedido direto entre agentes — 2026-12-13

Mensagem integral do o diretor: «Imagina, acho que é melhor eu dar este comando assim, porque não sei se é assim que está a funcionar. Imagina, se por alguma razão algum dos agentes precisar de alguma coisa que é um outro agente que faz, o agente tem toda a liberdade para chegar ao pé do agente que precisa chega, pede o que quer e fazem.»

1. Se, por alguma razão, um agente precisar de alguma coisa que é outro agente que faz, o agente que precisa tem toda a liberdade para chegar diretamente ao pé do agente de quem precisa, pedir-lhe o que quer e fazerem o trabalho em conjunto, sem esperar por autorização nova nem por retransmissão do Kurama — Gerente e coordenador ou do Zé — Subgerente.
2. O pedido direto leva a ordem integral do o diretor quando existir, a necessidade concreta, o contexto necessário, o resultado esperado e a prova exigida, para o agente que recebe não ter de adivinhar o que lhe estão a pedir.
3. Quem recebe o pedido trata-o como tarefa real da sua área e, se já estiver ocupado, cria 1 clone para esse pedido em paralelo, sem abandonar a tarefa anterior, conforme a regra do máximo de clones úteis e independentes.
4. Esta liberdade não transfere a propriedade de nenhuma área nem autoriza alterações fora da tarefa pedida. Cada agente continua a fazer a parte da sua área e a partilhar com o outro a informação necessária para o resultado ficar bem feito.
5. Esta liberdade não dispensa nenhuma regra do o diretor. Continuam obrigatórias a auditoria imediata do Bug — Desempenho, lag e erros nas 4 portas quando o trabalho estiver feito, a passagem para o Lança — Publicação já pronto só a publicar, a publicação apenas quando o o diretor mandar, os avisos antes e imediatamente depois de publicar, a apresentação justificada de tudo o que a Icon — Imagem criar e o OK ao vivo do o diretor para fechar cada tarefa do jogo.

## Curso, ciclo 13 de 2026-12-13 — estado sem aprendizagem nova promovida

Neste ciclo foram lidas por inteiro as 2 páginas públicas que faltavam no fim do ciclo 12: o Visual Effects in Animation da Wizape, com 186 linhas e apenas o programa de 30 módulos sem lições públicas acessíveis, e o Particle Effects and Beam Tools in Firestorm da Edu AI Last, com 517 linhas, capítulo 1 completo em conteúdo público e capítulos 2 a 6 atrás de conta gratuita, com preço declarado de 10 dólares. Nenhuma aprendizagem nova foi promovida, porque o capítulo público confirmou regras já registadas sobre orçamento de partículas, arranque conservador, emissor invisível, paragem controlada, texturas pequenas reutilizadas e prova em qualidade moderada. Os 6 vídeos da série do Adobe Animate da VFX Apprentice voltaram a devolver o erro 429 na 1.ª lição e o pedido não foi repetido; os ficheiros mencionados na página da SkillMD continuam sem ligações públicas expostas. Todos os cursos encontrados e registados estão concluídos no conteúdo público acessível ou registados como não concluíveis pelas barreiras declaradas. O registo completo está em `[caminho interno removido]`.

## Curso, ciclo 14 de 2026-12-13 — estado sem aprendizagem nova promovida

Neste ciclo foi confirmada a próxima unidade exata registada no fim do ciclo 13: a página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429, mas a abertura da 1.ª lição em vídeo incorporado voltou a devolver o erro 429 e o pedido não foi repetido, pelo que os 6 vídeos continuam por ver. Foram feitas 3 pesquisas novas e encontradas 7 unidades novas: 5 ficaram com a página pública lida por inteiro, com 888 linhas no total, a SourceWeft com 107 linhas, a Wizape nova com 154 linhas e programa de 25 módulos sem lições acessíveis, a Cursa do Unreal Engine 5 com 180 linhas e programa de 20 aulas em vídeo sem lições completas expostas, a LearnTube com 377 linhas e programa de 10 módulos e 40 lições não expostas na página pública, e a pré-visualização da O'Reilly com 70 linhas atrás de adesão paga; e 2 ficaram bloqueadas por erro 429 sem repetição do pedido, o tutorial 21 da LuaLearning e a Clase 184 do programa público do Godot, seguida da Clase 185 sobre iluminação. Nenhuma aprendizagem nova foi promovida, porque o conteúdo lido confirmou regras já registadas ou vinha apenas de programas e pré-visualizações sem lição completa acessível. O registo completo está em `[caminho interno removido]`.

## Curso, ciclo 15 de 2026-12-13 — leitura à velocidade normal e em menos de 1 segundo

Neste ciclo foi confirmada a próxima unidade exata registada no fim do ciclo 14: a página pública da série do Adobe Animate da VFX Apprentice respondeu, mas a abertura da lição 1 em vídeo incorporado voltou a devolver o erro 429 e o pedido não foi repetido, pelo que os 6 vídeos continuam por ver. Foram lidas por inteiro as 3 unidades seguintes registadas, com 490 linhas no total: o tutorial 21 da LuaLearning, com 50 linhas, sem aprendizagem promovida por confirmar regras já registadas e ser mais fraco do que o conhecimento ativo na classe de luz direcional e no nevoeiro antigo; a Clase 184 do programa público do Godot, com 218 linhas; e a Clase 185, com 222 linhas, sem aprendizagem promovida por os 3 papéis de iluminação, a temperatura oposta do contorno, o pacote por mapa e a fotografia comparável já estarem registados. Foram feitas 3 pesquisas novas e encontrada 1 unidade nova, Roblox VFX Animation da KanzeroG no GitHub, cuja abertura devolveu o erro 429 sem repetição do pedido e cuja instalação anunciada fica registada como barreira de instalação. O registo completo está em `[caminho interno removido]`.

1. Um efeito de impacto julga-se à velocidade normal de jogo e nunca apenas em câmara lenta: a intenção do efeito, perigo, poder, recompensa ou apanhada, tem de se entender no fotograma visível 1 e o efeito completo, com as suas camadas distinguíveis, tem de se entender em menos de 1 segundo sobre fundo claro e sobre fundo escuro; um efeito que só se entende abrandado não está pronto, e a correção faz-se na silhueta, no contraste e na duração antes de se acrescentarem partículas. Esta aprendizagem é melhor do que o registo anterior, porque o conhecimento ativo já mandava provar sobre fundos claro, escuro e néon e em qualidade baixa e alta, mas não tinha um critério de aceitação de tempo de leitura à velocidade real. Fonte pública: https://vladimiracunadev-create.github.io/modern-gamedev-program/classes/parte-9-arte-animacion-y-pipeline-de-assets/184-efectos-visuales-vfx-y-particulas-artisticas/README.html

## Atualização do ciclo 16, de 2026-12-13, lista congelada

Neste ciclo foi lida por inteiro 1 unidade da lista congelada, Roblox VFX Animation da KanzeroG, com 545 linhas, sem instalação, sem descarga de pacote e sem cópia de código ou de pacotes. A abertura do vídeo 1 da série do Adobe Animate da VFX Apprentice voltou a devolver o erro 429, sem repetição nem contorno no mesmo ciclo, pelo que os 6 vídeos dessa série continuam por ver e a paragem definitiva não está confirmada. O registo completo está em `[caminho interno removido]`.

1. Uma folha de fotogramas de efeito reutilizável desenha-se em camadas brancas separadas por trabalho, núcleo, corpo, aro e brilho, e a cor entra no emissor de cada camada e não cozida na textura; assim, a mesma folha serve várias cores e raridades sem folhas únicas por cor, o núcleo e o brilho afinam-se em separado e nenhuma camada perde a forma das outras, porque as camadas secundárias são mascaradas pela forma do corpo e nenhum fotograma toca na borda da célula. Esta aprendizagem é melhor do que o registo anterior, porque o conhecimento ativo já mandava reutilizar a mesma folha de fotogramas para poupar memória e já separava as camadas por trabalho, mas ainda não fixava a textura branca recolorível por camada como método; sem esse método, cada cor ou raridade nova pedia uma textura nova cozida, com mais memória e sem afinação separada do núcleo e do brilho. Fonte pública: https://github.com/KanzeroG/roblox-vfx-animation

## Atualização do ciclo 17, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice foi relida apenas para confirmar as 6 ligações de vídeo incorporado, com 160 linhas, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado voltou a devolver o erro 429, sem repetição nem contorno no mesmo ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados neste ciclo. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 18, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A enumeração fechada restante ficou com 6 unidades, GLO-ANI-U0001 a GLO-ANI-U0006, num bloco único executado diretamente porque este agente está no limite de profundidade de 2 em 2 e porque as 6 unidades estão na mesma fonte, com limite de 1 pedido de cada vez. A 1 tentativa de abertura da página pública já registada da série do Adobe Animate da VFX Apprentice devolveu o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429. O registo completo está em `[caminho interno removido]` e o bloco em `[caminho interno removido]`.

## Atualização do ciclo 19, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 20, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados. O registo completo está em `[caminho interno removido]`.

## Atualização dos ciclos 21 e 22, de 2026-12-13, lista congelada

Nos ciclos 21 e 22 foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas em cada ciclo. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429 em cada ciclo, sem repetição nem contorno dentro do mesmo ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados depois de cada bloqueio. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados. Os registos completos estão em `[caminho interno removido]` e em `[caminho interno removido]`.

## Atualização dos ciclos 23 e 24, de 2026-12-13, lista congelada

Nos ciclos 23 e 24 foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas em cada ciclo. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429 em cada ciclo, sem repetição nem contorno dentro do mesmo ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados depois de cada bloqueio. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados. Os registos completos estão em `[caminho interno removido]` e em `[caminho interno removido]`.

## Atualização do ciclo 25, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 26, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 27, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 28, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 29, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. Foi feita 1 tentativa de abertura da página pública já registada da série do Adobe Animate da VFX Apprentice para chegar ao vídeo 1 incorporado, GLO-ANI-U0001, e o serviço de leitura devolveu o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 30, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 31, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 32, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, respondeu sem erro 429, mas devolveu apenas 32 linhas de título, descrição, ligações e palavras-chave, sem transcrição nem conteúdo da aula, pelo que o vídeo 1 não foi visto nem concluído. A abertura do vídeo 2 incorporado, GLO-ANI-U0002, devolveu o erro 429, sem repetição nem contorno neste ciclo, e os restantes 4 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura entregar o conteúdo das aulas e recuperar do erro 429 na fonte dos vídeos incorporados. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 33, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 34, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 35, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 36, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 37, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 38, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 39, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 40, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, respondeu sem erro 429, mas devolveu apenas 32 linhas de título, descrição, ligações e palavras-chave, sem transcrição nem conteúdo da aula, pelo que o vídeo 1 não foi visto nem concluído. A abertura do vídeo 2 incorporado, GLO-ANI-U0002, devolveu o erro 429, sem repetição nem contorno neste ciclo, e os restantes 4 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura entregar o conteúdo das aulas e recuperar do erro 429 na fonte dos vídeos incorporados. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 41, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 42, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 43, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 44, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 45, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 46, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 47, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 48, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 49, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 50, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização do ciclo 51, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

## Atualização dos ciclos 52 e 53, de 2026-12-13, lista congelada

Nos ciclos 52 e 53 foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas em cada ciclo. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429 em cada ciclo, sem repetição nem contorno dentro do mesmo ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados depois de cada bloqueio. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. Os registos completos estão em `[caminho interno removido]` e em `[caminho interno removido]`.

## Atualização do ciclo 54, de 2026-12-13, lista congelada

Neste ciclo foram concluídas 0 unidades da lista congelada e foram promovidas 0 aprendizagens novas. A página pública da série do Adobe Animate da VFX Apprentice respondeu sem erro 429 e foi relida com 160 linhas apenas para confirmar os títulos das 6 partes, sem ser contada como unidade nova. A abertura do vídeo 1 incorporado, GLO-ANI-U0001, voltou a devolver o erro 429, sem repetição nem contorno neste ciclo, e os restantes 5 vídeos da mesma fonte não foram tentados depois do bloqueio. Os 6 vídeos continuam por ver, a paragem definitiva não está confirmada e a próxima unidade exata continua a ser o vídeo 1 dessa série, seguido dos vídeos 2, 3, 4, 5 e 6, apenas quando o serviço de leitura recuperar do erro 429 na fonte dos vídeos incorporados e entregar o conteúdo das aulas. O registo completo está em `[caminho interno removido]`.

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

1. Glow — Efeitos Visuais, iluminação e céu: A documentação atual substitui Technology em modo Future por LightingStyle e PrioritizeLightingQuality: tutoriais antigos já não descrevem o caminho atual e a qualidade de iluminação em telemóvel decide-se com medição. Prova: medição de desempenho e fotografia ao vivo antes e depois de qualquer mudança de iluminação.
2. Fonte completa, confiança registada e facto, inferência e opinião separados nos relatórios do Ciclo 1 em `[caminho interno removido]`.

## Regra permanente do conhecimento aplicado — 2026-12-14
Antes de entregar, seguir `[caminho interno removido]`: referência boa em critérios verificáveis, comparação lado a lado, autorrejeição e refação de versão fraca, prova observável e validação antes da auditoria do Bug — Desempenho, lag e erros. Conhecimento apenas lido ou guardado não fecha tarefa.

## Auras do asset [identificador removido] analisadas 1 a 1 — 2026-12-14

Ordem integral do o diretor: «[identificador removido] Kirkia glow introduz estas substitua todas as auras que estão ok introduz a essas auras dentro do jogo e que analise essas auras uma a uma para aprender como são feitas ok». Análise completa em `[caminho interno removido]`, inspeção dentro do motor em `inspecao-completa.txt` da mesma pasta. Regras aprendidas e obrigatórias daqui para a frente:

1. Envelope por parte do corpo, nunca 1 emissor central: pares aura e aura2 em cabeça, tronco, braços e pernas, 45 por segundo cada no original, fazem a energia seguir a pose. Era a falta disto que fazia as auras antigas parecerem todas iguais.
2. Camadas com funções separadas: linhas rápidas de vida de 0,1 a 0,2 segundos com aceleração vertical forte para velocidade; chamas centrais com Squash forte e transparência em janela para volume; faíscas Specs para textura; halo Awakening grande e fraco para escala; Wind1, Light1, Embers1 e 1 PointLight curta como identidade de cada aura.
3. Transparência em janela em todas as chamas: invisível no nascimento, visível só no meio da vida, invisível no fim. Sem janela, a chama nasce e morre com corte seco.
4. Brightness de 3 a 10 com LightInfluence a 0 lê sobre lobby claro e mapa escuro; LightEmission sozinho não chega.
5. Segunda cor só nas camadas de identidade, como o ciano do ssj2 sobre base amarela e o Awakening vermelho do SSGSSKX20 sobre base azul. Preto só com contorno claro da mesma família, como no UE e no ssjbe.
6. Densidade quase invisível cria volume sem saturar, como os emissores de transparência 0,96 do Mui, mas taxas originais de 1079 a 2040 por segundo e 462 a 1620 vivas por jogador nunca entram sem escala proporcional para o orçamento do Bug — Desempenho, lag e erros, com qualidade baixa e corte por distância a mandar.
7. Recolorir preservando a luminosidade relativa de cada camada produz variantes novas sem perder profundidade.
8. Pacote de terceiros entra só por transplantação de emissores, attachments e luzes: boneco, Humanoid, juntas, decals, meshes e scripts ficam sempre fora.

## Ciclo 2 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: A atmosfera regista-se sempre com os 6 valores completos e com as dependências declaradas, porque brilho e decaimento só atuam com névoa acima de 0. Prova: capturas do mesmo ponto de vista antes e depois, com os 6 valores escritos e com 1 jogador distante legível nas 2 capturas.
2. Fonte completa, confiança registada e facto, inferência e opinião separados nos relatórios do Ciclo 2 em `[caminho interno removido]`.

## Ciclo 3 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Orçamento de partículas vivas igual a Rate vezes Lifetime, com teto de 20 segundos por partícula. Regra aplicável: 1. Cada efeito deve declarar o número aproximado de partículas vivas, calculado como Rate multiplicado pelo Lifetime médio. 2. Nenhum efeito contínuo individual deve passar de 150 partículas vivas sem justificação medida e a soma visível no ecrã deve ter um teto declarado por mapa. 3. Lifetime acima de 20 segundos é proibido por ser cortado internamente. 4. Explosões curtas devem preferir emissão manual em rajada a Rate contínuo alto. Diferença observável esperada: Os efeitos mantêm o aspeto aprovado com um custo previsível e comparável, e os picos de lag causados por emissores esquecidos desaparecem. Prova exigida: Prova exigida: tabela por efeito com Rate, Lifetime médio, partículas vivas calculadas e teto do mapa, mais medição de tempo de imagem com todos os efeitos visíveis em telemóvel antes e depois do orçamento. Relatório completo em [caminho interno removido]

## Ciclo 4 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: BloomEffect afinado por limiar primeiro, com Threshold alto para só o brilho intencional florescer. Regra aplicável: 1. Existe no máximo 1 BloomEffect ativo em Lighting ou na câmara atual. 2. A afinação começa com Threshold entre 0,85 e 0,95, Size entre 12 e 24 píxeis e Intensity entre 0,25 e 0,5. 3. Só materiais e luzes declarados como brilhantes passam o limiar. 4. A comparação antes e depois é feita no mesmo mapa, à mesma hora do jogo e em qualidade gráfica baixa e alta. Diferença observável: O brilho fica concentrado nos elementos intencionais e o resto do mapa mantém contraste e leitura de jogo. Prova exigida: Capturas antes e depois no mesmo ponto do mapa com Threshold, Size e Intensity registados, em qualidade baixa e alta, e aprovação visual do o diretor. Relatório completo: ciclo-004-clone1-tecnico.md.

## Ciclo 5 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Highlight tem teto de 255 instâncias simultâneas no cliente e DepthMode decide ver através de paredes. Regra aplicável: 1. O total de Highlight ativos por cliente fica muito abaixo de 255, com orçamento declarado por sistema. 2. AlwaysOnTop só entra quando ver através de paredes é a regra do jogo declarada. 3. Occluded é a escolha por omissão para realces locais. 4. Realces temporários são destruídos no fim, e não apenas desligados sem contagem. Diferença observável: Nenhum contorno importante desaparece por excesso de realces e nenhum realce atravessa paredes sem ser regra declarada. Prova exigida: Contagem máxima simultânea por sistema em ronda cheia e vídeo do mesmo ângulo em AlwaysOnTop e em Occluded. Fonte e detalhe completo no relatório ciclo-005-clone1-tecnico.md.

## Ciclo 6 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ColorCorrectionEffect afina-se em passos pequenos a partir de 0, porque os extremos -1 e 1 apagam a imagem. Regra aplicável: 1. Cada mapa declara os 4 valores por escrito antes de os aplicar. 2. Brightness, Contrast e Saturation mudam em passos de no máximo 0,1 entre versões comparadas. 3. Nenhum valor chega perto de -1 ou de 1 sem aprovação expressa do o diretor com imagem comparada. 4. O efeito fica parentado em Lighting para todos ou na câmara atual para 1 jogador, e essa escolha fica declarada. A diferença observável esperada é que cada mapa ganha identidade de cor sem perder leitura de inimigos, auras e interface, e cada mudança pode ser atribuída a 1 valor concreto. Prova exigida: imagens do mesmo sítio e da mesma hora do mapa antes e depois, lado a lado, com os 4 valores declarados nas 2 imagens e passos de no máximo 0,1 por valor. Fonte e detalhe completo no relatório ciclo-006-clone1-tecnico.md.

## Ciclo 7 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: EnvironmentDiffuseScale e EnvironmentSpecularScale nascem a 0 e o céu não ilumina nada até serem declarados. Regra aplicável: 1. Cada mapa declara os 2 valores por escrito, entre 0 e 1, antes de qualquer afinação de cor. 2. Subir a luz difusa do ambiente obriga a rever Ambient e OutdoorAmbient na mesma comparação, para as sombras não ficarem lavadas. 3. O valor especular perto de 1 fica reservado a mapas onde metal e superfícies lisas devem refletir o ambiente. 4. Mudanças entre versões comparadas são de no máximo 0,2 em cada valor, com o mesmo sítio e a mesma hora nas 2 imagens. A diferença observável esperada é que metal e superfícies lisas passam a refletir o céu do mapa e as sombras ganham luz do ambiente coerente com a hora, sem lavar a imagem. Prova exigida: imagens do mesmo sítio e da mesma hora com os 2 valores a 0 e com os valores declarados do mapa, lado a lado, com Ambient e OutdoorAmbient registados nas 2 imagens. Fonte e detalhe completo no relatório ciclo-007-clone1-tecnico.md.

## Ciclo 8 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: SunRaysEffect nasce com Intensity 0,25 e Spread 1, e pode nem aparecer em aparelhos fracos. Regra aplicável: Intensity declarada entre 0 e 1, sabendo que o valor por omissão é 0,25 e controla a opacidade dos raios. Spread declarada entre 0 e 1, sabendo que o valor por omissão é 1 e que valores fora desse intervalo têm comportamento indefinido. Diferença observável: O céu ganha raios declarados e comparáveis entre mapas, sem depender de valores por omissão e sem esconder informação de jogo em aparelhos fracos. Prova exigida: valores declarados de Intensity e Spread por mapa, imagens do mesmo ponto com o efeito ligado e desligado e confirmação em qualidade gráfica baixa de que nada essencial se perde quando o efeito não aparece. Fonte e detalhe completo no relatório ciclo-008-clone1-tecnico.md.

## Ciclo 9 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Trail nasce com Lifetime de 2 segundos e MaxLength 0, ou seja, sem comprimento máximo. Regra aplicável: declarar Lifetime entre 0,01 e 20 segundos, MaxLength maior do que 0 em studs em rastos de corrida e de impulso, MinLength declarado a partir de 0,1 studs e WidthScale a terminar em 0. Diferença observável: comprimento de rasto controlado e comparável às velocidades de 94 e de 102, sem caudas gigantes nem segmentos com o jogador parado. Prova exigida: capturas parado, a 94 e a 102, com os 4 valores registados e comprimento medido em studs, conforme o relatório ciclo-009-clone1-tecnico.md.

## Ciclo 10 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: declarar FocusDistance, InFocusRadius e as 2 intensidades antes de ligar DepthOfFieldEffect, sem aceitar o foco de nascimento. Diferença observável: a faixa nítida passa a cobrir a zona jogável declarada, em vez de desfocar o mapa inteiro a partir de 10 studs da câmara. Prova exigida: capturas antes e depois no mesmo ponto, com FocusDistance, InFocusRadius, NearIntensity e FarIntensity registados e leitura de um alvo a 30 studs. Referência: relatório ciclo-010-clone1-tecnico.md em `[caminho interno removido]`.

## Ciclo 11 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Clouds nasce com Cover 0,5 e Density 0,7 e a cor das nuvens não é o comando do pôr do sol. Regra aplicável: 1. Cover válido vai de 0 a 1 e nasce a 0,5. 2. Density nasce a 0,7 e controla a densidade das partículas. 3. Color é a cor do material, mas a cor visível é influenciada por Lighting e Atmosphere. 4. Clouds vive dentro de Terrain e deriva com o vento global. 5. Cada céu declara Cover, Density e Color com números e compara 3 valores antes de escolher. Diferença observável: o céu muda de forma previsível com cada número e o pôr do sol deixa de depender de uma cor de nuvem que a iluminação anula. Prova exigida: 3 capturas comparáveis com Cover e Density declarados, no mesmo mapa e hora, e registo do valor escolhido e do motivo. Fonte e detalhe completo no relatório ciclo-011-clone1-tecnico.md.

## Ciclo 12 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Beam desenha uma fita entre 2 pontos de ligação, com Width0 e Width1 em studs, Segments a mandar na curva e FaceCamera a evitar o fio invisível de lado. Regra aplicável: 1. Width0 e Width1 declarados em studs, sabendo que valores abaixo de 0 voltam a 0. 2. Segments declarado, com o valor por omissão de 10 como ponto de partida e pelo menos n-1 segmentos para n pontos de cor ou transparência. 3. FaceCamera ligado quando o efeito tem de ser visível de todos os ângulos, porque desligado é o valor por omissão. 4. Curva tratada como Bézier cúbica de 4 pontos de controlo, não como linha reta. Diferença observável: o feixe vê-se de todos os ângulos com largura e curva declaradas, sem desaparecer de lado. Prova exigida: capturas do mesmo feixe de 4 ângulos diferentes com os valores declarados registados e comparação antes e depois de ligar FaceCamera. Fonte e detalhe completo no relatório ciclo-012-clone1-tecnico.md.

## Ciclo 13 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Sky nasce com corpos celestes visíveis, 3000 estrelas, sol a 21 graus e lua a 11 graus, e StarCount só manda com corpos visíveis. Regra aplicável: 1. CelestialBodiesShown declarado em cada céu, sabendo que nasce true e que false esconde sol, lua e estrelas independentemente dos outros valores. 2. StarCount declarado, sabendo que nasce em 3000 e que só funciona com CelestialBodiesShown true. 3. SunAngularSize declarado em graus, sabendo que nasce em 21 e fica limitado ao intervalo de 0 a 60. 4. MoonAngularSize declarado em graus, sabendo que nasce em 11 e fica limitado ao intervalo de 0 a 60. Diferença observável: cada mapa passa a ter sol, lua e estrelas com tamanhos e contagens declarados, sem surpresas dos valores por omissão. Prova exigida: registo dos 4 valores por mapa e captura comparável de dia e de noite, antes e depois, no telemóvel e na PlayStation. Fonte e detalhe completo no relatório ciclo-013-clone1-tecnico.md.

## Ciclo 14 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: BlurEffect nasce com Size 24, só 1 se aplica de cada vez e manda o maior Size. Regra aplicável: declarar o raio em píxeis em 100% dos usos, manter no máximo 1 BlurEffect ativo por estado visual dentro de Lighting ou da câmara atual e declarar saída para 0 ou desativação. Diferença observável: o desfoco observado é o declarado pelo dono do estado visual, sem desfoco esquecido sobre o jogo. Prova exigida: lista de BlurEffect com pai, Size e estado, mais 1 vídeo curto de entrada e saída de menu com regresso a 0. Fonte e detalhe completo no relatório ciclo-014-clone1-tecnico.md.

## Ciclo 15 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: PointLight só ilumina como filho direto de parte ou ponto de ligação, emite em esfera e o alcance fica limitado a 120 studs. Regra aplicável: colocar cada PointLight como filho direto de parte ou ponto de ligação e declarar Range em studs, Brightness, Color e Shadows em 100% das luzes. Diferença observável: nenhuma luz ligada fica sem iluminar por estar no sítio errado da hierarquia, e o alcance de cada luz passa a ser o declarado em studs. Prova exigida: inventário de PointLight com pai, Range, Brightness, Color e Shadows, mais capturas antes e depois do mesmo ponto com Range de 8 e de 16 studs. Fonte e detalhe completo no relatório ciclo-015-clone1-tecnico.md.

## Ciclo 16 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável: cada SpotLight declara Angle, Range, Face e brilho juntos, com o raio do cone calculado à distância do alvo. Diferença observável esperada: Cada foco ilumina exatamente a zona declarada, com a largura prevista pelo cálculo, sem luz desperdiçada para trás nem manchas maiores do que o alvo. Prova exigida: Registo com Angle, Range, Face e brilho de cada foco, o cálculo do raio do cone à distância do alvo e fotografias de frente e de lado comparadas com o cálculo. Relatório completo em `[caminho interno removido]`.

## Ciclo 17 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: SurfaceLight emite a partir de 1 face declarada e só ilumina como filha direta de parte ou de anexo no Workspace. Regra aplicável: Face, Angle e Range são declarados juntos em cada SurfaceLight, com Angle em graus e Range em studs. Diferença observável: A luz sai da face certa do painel e deixa de haver painéis apagados por a luz estar no sítio errado da hierarquia. Prova exigida: Prova exigida: registo com Face, Angle, Range, Brightness e Color de cada painel, mais captura antes e depois na mesma posição e hora do jogo. Fonte e detalhe completo no relatório ciclo-017-clone1-tecnico.md.

## Ciclo 18 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Fire nasce com Heat 9 e Size 5, com limites de -25 a 25 e de 2 a 30, e são 2 emissores. Regra aplicável: 1) Heat declarado entre -25 e 25; 2) Size declarado entre 2 e 30; 3) Heat negativo só para chama para baixo intencional; 4) custo conta 2 emissores por Fire. Diferença observável: Chamas com tamanho e subida declarados e custo contado por 2 emissores. Prova exigida: Lista de instâncias Fire com Heat, Size e cores, contagem total de emissores e comparação visual antes e depois. Fonte e detalhe completo no relatório ciclo-018-clone1-tecnico.md.

## Novo não interfere com o antigo — 2026-12-14

1. Antes de construir, registar base publicada exata, âmbito fechado, comportamento antigo que fica igual e invariantes antigas acopladas.
2. Entrar em script, módulo ou camada separada e apagável sempre que possível; não roubar foco, cursor, câmara, estado, dados, valores aprovados nem desempenho do antigo.
3. Entregar relatório de não interferência validado, comparação antes depois, regressões procuradas e 2 corridas contra a guardada exata com 0 falhas e 0 interferências.
4. Bug — Desempenho, lag e erros bloqueia qualquer regressão antes de publicar; correção exige candidata nova e 4 portas completas. Protocolo: `[caminho interno removido]`.

## Ciclo 19 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: declarar Opacity, RiseVelocity e Size dentro dos intervalos e terminar fumo por Enabled falso, nunca por destruição instantânea sem razão. Diferença observável esperada: o fumo sobe, fica ou desce conforme o valor declarado e termina sem corte instantâneo quando a emissão desliga. Prova exigida: registo de Opacity, RiseVelocity, Size e TimeScale por efeito, mais 2 corridas com desligar a mostrar partículas a expirar sem desaparecimento instantâneo. Referência: relatório ciclo-019-clone1-tecnico.md.

## Ciclo 20 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: declarar por cena se manda Atmosphere ou o nevoeiro antigo, registar FogStart, FogEnd e FogColor em studs desde a câmara quando o nevoeiro antigo manda e nunca afinar propriedades escondidas. Diferença observável esperada: Cada cena passa a declarar se o nevoeiro vem de Atmosphere ou das propriedades antigas, com distâncias em studs registadas, e ninguém afina comandos escondidos sem efeito. Prova exigida: Registo por cena com presença ou ausência de Atmosphere, FogStart, FogEnd e FogColor quando o nevoeiro antigo manda, mais comparação visual a 3 distâncias declaradas desde a câmara mostrando onde o nevoeiro começa e onde fecha. Referência: relatório ciclo-020-clone1-tecnico.md.

## Ciclo 21 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: declarar LockedToPart, VelocityInheritance entre 0 e 1, SpreadAngle nos 2 eixos e Shape em cada ParticleEmitter, nunca confiar nos valores por omissão falso, 0 e 0 graus. Diferença observável: Efeitos em movimento acompanham o jogador na proporção declarada, sem ficarem pendurados no ar nem colados de forma rígida sem intenção. Prova exigida: Registo visual lado a lado do mesmo efeito parado e em corrida, com LockedToPart, VelocityInheritance, SpreadAngle e Shape lidos do objeto real e orçamento de partículas vivas declarado. Referência: relatório ciclo-021-clone1-tecnico.md.

## Ciclo 22 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — Declarar SparkleColor e TimeScale em cada Sparkles e escolher por escrito paragem suave ou imediata. Diferença observável esperada: Nenhum brilho aparece roxo por omissão e cada paragem declara se é suave por Enabled ou imediata por destruição. Prova exigida: Prova exigida: registo de cada Sparkles com cor, TimeScale e modo de paragem, mais captura antes e depois da paragem declarada. Referência: relatório ciclo-022-clone1-tecnico.md do Indiana Jones — Pesquisa e investigação de todas as áreas.

## Ciclo 23 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ClockTime e TimeOfDay são o mesmo relógio de 0 a 24 horas que não avança sozinho, e GeographicLatitude move o sol sem mudar a hora. Regra aplicável: 1 única fonte de verdade para a hora, ClockTime numérico entre 0 e 24 declarado por mapa, GeographicLatitude declarada em graus ao lado da hora, e avanço do tempo só por código declarado com ritmo escrito. Diferença observável: O sol fica onde a receita declarada manda em cada mapa, e a hora não deriva durante a ronda sem código que a avance. Prova exigida: Registo de ClockTime e de GeographicLatitude por mapa, com captura do céu em 2 rondas seguidas a mostrar a mesma posição do sol. Referência: ciclo-023-clone1-tecnico.md.

## Ciclo 24 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ExposureCompensation vai de -5 a 5 e cada 1 dobra ou reduz a exposição a metade, por isso afina-se em passos de 0,25. Regra aplicável: 1. Valor declarado por mapa, entre -5 e 5, com 0 como ponto de partida sem compensação. 2. Passos de afinação de 0,25 de cada vez, com imagem do mesmo sítio e da mesma hora. 3. Valor de 1 ou de -1 só com razão escrita, porque dobra ou reduz a exposição a metade. 4. Exposição nunca corrige sozinha mapa escuro sem rever luzes locais e ambiente na mesma comparação. Diferença observável: Mapas clareiam ou escurecem em passos medidos de 0,25, sem saltos de exposição que lavem a imagem. Prova exigida: Imagens do mesmo sítio e da mesma hora com 0, com o valor declarado e com mais 0,25, lado a lado, com o valor registado nas 3 imagens. Referência: relatório ciclo-024-clone1-tecnico.md.

## Ciclo 25 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ColorShift_Top tinge as superfícies viradas para o sol ou para a lua e ColorShift_Bottom tinge as superfícies opostas. Regra aplicável: 1. ColorShift_Top e ColorShift_Bottom declarados em conjunto, com cores registadas em valores de 0 a 255 por canal. 2. A intensidade do efeito é afinada também por Brightness, porque a documentação declara essa interação. 3. Ambient e OutdoorAmbient registados ao lado, porque interagem com os 2 desvios de cor quando são maiores do que 0, 0, 0. A diferença observável esperada é superfícies viradas para a luz e superfícies em sombra com tons declarados e distintos, em vez de uma cor única e plana. A prova de aplicação exigida é uma imagem antes e depois do mesmo enquadramento, com os valores dos 2 desvios, de Brightness, de Ambient e de OutdoorAmbient registados ao lado. Referência: relatório ciclo-025-clone1-tecnico.md.

## Ciclo 26 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: GlobalShadows liga as sombras e ShadowSoftness só manda com LightingStyle em Realistic, entre 0 e 1. Regra aplicável: declarar GlobalShadows e LightingStyle antes de afinar ShadowSoftness entre 0 e 1 em passos de 0,1, com comparação lado a lado e prova no telemóvel. A diferença observável esperada é a aresta da sombra a mudar de forma medida entre 0 e 1 apenas em Realistic, e 0 mudança declarada e explicada em Soft. A prova de aplicação exigida é comparação lado a lado com pelo menos 3 valores de ShadowSoftness, LightingStyle registado, GlobalShadows registado e a mesma hora e posição de câmara nas imagens. Fonte e detalhe completo no relatório ciclo-026-clone1-tecnico.md.

## Ciclo 27 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Ambient tinge áreas tapadas do céu e OutdoorAmbient tinge o exterior, com valores por omissão 0,0,0 e 127,127,127. Regra aplicável: aplicar os critérios verificáveis numerados do relatório deste ciclo antes de entregar trabalho desta área. Diferença observável: interiores e exteriores ganham tonalidades separadas e declaradas, sem lavar a cena inteira. Prova exigida: valores RGB de Ambient e de OutdoorAmbient por mapa, estado de GlobalShadows e comparação visual interior e exterior antes e depois. Referência: relatório ciclo-027-clone1-tecnico.md.

## Ciclo 28 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: NumberSequence descreve valores de 0 a 1 no tempo, o envelope torna cada partícula aleatória e não existe método para ler o valor num instante. Regra aplicável: 1. Cada sequência declara os pontos com tempo entre 0 e 1 e valor correspondente, por exemplo transparência 1 em 0, 0 em 0,1, 0,25 em 0,5 e 1 em 1. 2. Envelope diferente de 0 só entra quando a variação entre partículas é desejada e declarada. 3. Nenhum código promete o valor exato a meio da vida quando há envelope, porque o valor é escolhido ao acaso por partícula. Diferença observável esperada: Cada efeito passa a declarar a curva completa e a variação esperada, e diferenças entre partículas deixam de parecer defeito. Prova exigida: Registo da curva com todos os pontos e envelopes, imagem do efeito e comparação com a referência em 2 corridas, com 0 envelopes não declarados. Referência: relatório ciclo-028-clone1-tecnico.md.

## Ciclo 29 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: SkyboxOrientation roda o céu em graus na ordem Y, X e Z e não move o sol nem a lua. Regra aplicável: Alinhar o céu ao mapa muda só o eixo Y, em passos registados de 5 graus, mantendo o horizonte nivelado. Diferença observável esperada: A parte mais bonita do céu passa a ficar virada para onde o jogador olha ao entrar, sem mudar hora nem iluminação. Prova exigida: 2 capturas do mesmo ponto com Y antes e depois, valores registados e confirmação de que ClockTime não mudou. Referência: relatório ciclo-029-clone1-tecnico.md.

## Ciclo 30 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Explosion nasce letal com BlastRadius 4, BlastPressure 500000 e DestroyJointRadiusPercent 1, e o raio é da área de efeito, não do tamanho visual. Regra aplicável: Uma Explosion aplica força às partes dentro do BlastRadius, quebra juntas e mata personagens Humanoid sem ForceField; os valores por omissão são BlastRadius 4, BlastPressure 500000 e DestroyJointRadiusPercent 1, e a referência recomenda DestroyJointRadiusPercent em 0 com o evento Hit para dano próprio. Diferença observável esperada: A diferença observável esperada é nenhum efeito decorativo empurrar partes, quebrar juntas ou matar personagens, com os 3 números registados por efeito. Prova exigida: registo dos 3 valores de cada Explosion usada, teste com uma personagem dentro do raio a sobreviver sem perder saúde e comparação visual do tamanho do clarão com o raio declarado. Fonte e detalhe completo no relatório ciclo-030-clone1-tecnico.md.

## Ciclo 31 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Glare nasce a 0 e não faz efeito sem Haze acima de 0: a cadeia Atmosphere exige Haze primeiro e só depois brilho do sol. Diferença observável: O brilho do sol passa a aparecer de forma previsível e deixa de haver afinações sem efeito visível. Prova exigida: 3 imagens comparáveis da mesma câmara com Density, Haze, Glare e Decay registados em algarismos. Relatório: ciclo-031-clone1-tecnico.md.


## Ciclo 32 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: EmissionDirection escolhe a face de emissão, rodar a parte pai roda a direção, e SpreadAngle abre o cone em graus, com 45, 0 a emitir entre 0 e 45 graus no eixo X. Diferença observável: partículas saem na direção desenhada depois de rodar modelos, com cone por escolha medida. Prova exigida: 3 imagens comparáveis com face, rotação do pai e SpreadAngle declarados, incluindo 0, 0 e 45, 0. Relatório: ciclo-032-clone1-tecnico.md.

## Ciclo 33 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: StudsPerTileU e StudsPerTileV dizem quantos studs 1 repetição da textura cobre em cada eixo. Regra aplicável: Cada Texture declara StudsPerTileU e StudsPerTileV em studs, e o tamanho real do desenho é calculado antes de aplicar, como 1 repetição de 8 studs a cobrir 8 por 8 studs. OffsetStudsU e OffsetStudsV são declarados quando é preciso alinhar a textura entre partes vizinhas, com o desvio em studs registado. Diferença observável: Paredes, chão, estradas pequenas, praça do lobby e superfícies repetidas dos mapas, sempre com modelos e texturas permitidos pelas regras do o diretor. Prova exigida: Tijolos, pedras e desenhos mantêm o mesmo tamanho real em partes diferentes e deixam de esticar quando a parte muda de tamanho. Fonte e detalhe completo no relatório ciclo-033-clone1-tecnico.md em [caminho interno removido]

## Ciclo 34 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Regra aplicável: declarar Rotation em graus e RotSpeed em graus por segundo em cada emissor, registar o produto de RotSpeed máximo por Lifetime máximo em graus e usar Rotation estreito em texturas com direção legível. Diferença observável esperada: Partículas deixam de nascer todas com a mesma orientação visível e o giro durante a vida passa a ser o declarado, sem voltas completas não intencionais em vidas curtas. Prova exigida: Registo por emissor com Rotation, RotSpeed, Lifetime máximo e produto em graus, mais captura ou gravação curta com 2 instantes do mesmo efeito. Referência: relatório ciclo-034-clone1-tecnico.md.

## Ciclo 35 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — MaterialVariant só funciona como descendente do MaterialService e a parte guarda apenas o nome, por isso renomear obriga a atualizar as partes, copiar modelo exige copiar a variante e substituição global de material base é declarada por material. Diferença observável esperada: materiais deixam de desaparecer em silêncio ao copiar modelos entre lugares. Prova exigida: lista de variantes, lista de nomes usados, nomes sem variante igual a 0 e substituições globais declaradas. Referência: relatório ciclo-035-clone1-tecnico.md.

## Ciclo 36 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: SunAngularSize nasce em 21 graus e MoonAngularSize em 11 graus, muito acima dos cerca de 0,5 graus reais do Sol e da Lua. Regra aplicável: declarar SunAngularSize e MoonAngularSize em graus em cada céu, justificar valores acima de 2 graus em céu realista, declarar 0 como corpo escondido de propósito e comparar pelo menos 3 valores em imagem lado a lado. Diferença observável esperada: o tamanho do Sol e da Lua passa a ser escolha declarada em graus e comparada em imagem, em vez de disco gigante herdado sem decisão. Prova exigida: valores lidos no Sky publicado, comparação de pelo menos 3 valores na mesma hora e câmara com imagens lado a lado e justificação escrita para qualquer valor acima de 2 graus em céu realista. Referência: relatório ciclo-036-clone1-tecnico.md.

## Ciclo 37 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — declarar CelestialBodiesShown em cada céu antes de afinar estrelas, sol ou lua, e desligar quando as imagens já trazem os corpos celestes. Diferença observável esperada: céus deixam de mostrar sol, lua ou estrelas duplicados e a decisão fica registada antes das outras afinações. Prova exigida: registo do valor de CelestialBodiesShown por céu e imagens comparáveis ao meio-dia e à meia-noite. Referência: relatório ciclo-037-clone1-tecnico.md.

## Ciclo 38 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: LightEmission mistura a partícula com o fundo de forma aditiva entre 0 e 1 e LightInfluence decide quanto a luz do ambiente a escurece entre 0 e 1. Regra aplicável: 1. Efeito que deve brilhar no escuro declara LightEmission entre 0,5 e 1 e LightInfluence entre 0 e 0,3. 2. Efeito material, como poeira, terra ou fumo, declara LightEmission entre 0 e 0,2 e LightInfluence entre 0,7 e 1. 3. Cada efeito novo é comparado em 2 cenas, dia claro e noite escura, com os 2 valores registados antes da aprovação. A diferença observável esperada é o brilho intencional continuar visível no escuro sem transformar poeira e fumo em luz própria. Prova exigida: imagens comparáveis do mesmo efeito de dia e de noite, com LightEmission e LightInfluence registados e comparação com a referência aprovada. Relatório completo: ciclo-038-clone1-tecnico.md.

## Ciclo 39 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Flipbook OneShot ignora FlipbookFramerate e reparte os quadros pelo Lifetime, com grelhas de 4, 16 ou 64 quadros. Regra aplicável: Declarar grelha e quadros, afinar OneShot só pelo Lifetime e manter FlipbookFramerate entre 1 e 30 nos modos que o usam. A diferença observável esperada é cada efeito de 1 passagem terminar no Lifetime declarado com todos os quadros mostrados 1 vez. Prova exigida: ficha com grelha, quadros, modo, Lifetime e cadência efetiva, mais imagens do início, do meio e do fim. Referência: relatório ciclo-039-clone1-tecnico.md.

## Ciclo 40 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — tratar as 6 faces do céu como conjunto fechado com nomes conferidos, rodar topo e fundo e provar com volta completa de câmara. Diferença observável esperada: A diferença observável esperada é um céu sem costuras nem faces trocadas em qualquer direção de câmara, incluindo para cima e para baixo. Prova exigida: A prova exigida é uma volta de câmara de 360 graus com imagens dos 6 lados, a lista dos 6 nomes conferidos e a decisão sobre corpos celestes. Referência: relatório ciclo-040-clone1-tecnico.md.

## Ciclo 41 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — confirmar EnvironmentSpecularScale maior do que 0 antes de julgar metais e usar preto e branco puros no MetalnessMap; diferença observável — os metais passam a refletir de forma visível e as superfícies foscas deixam de brilhar como se fossem polidas; prova exigida — comparação lado a lado do mesmo objeto com EnvironmentSpecularScale igual a 0 e igual a 1, com os mapas registados. Referência: ciclo-041-clone1-tecnico.md.

## Ciclo 42 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ColorGradingEffect só funciona filho de Lighting, instâncias múltiplas não se combinam e TonemapperPreset tem 2 valores, Default igual a 0 e Retro igual a 1. Regra aplicável: 1. Existe no máximo 1 ColorGradingEffect filho de Lighting em cada jogo. 2. O valor de TonemapperPreset fica registado em algarismos, 0 para Default ou 1 para Retro. 3. A comparação visual usa a mesma câmara, a mesma hora do dia e os 2 valores lado a lado. 4. Nenhum outro efeito de cor é afinado antes de esta escolha estar fechada. Diferença observável esperada: A cor global passa a responder à afinação certa e a comparação entre os 2 valores fica visível numa só imagem. Prova exigida: Captura da árvore de Lighting com 1 só instância, valor registado e comparação lado a lado dos 2 valores. Referência: relatório ciclo-042-clone1-tecnico.md do Ciclo 42 do Indiana Jones — Pesquisa e investigação de todas as áreas.

## Ciclo 43 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ZOffset do ParticleEmitter muda a posição de desenho para a frente ou para trás em studs sem mudar o tamanho no ecrã. Regra aplicável: Cada camada de partículas declara ZOffset em studs, com camadas atrás do objeto pai com valor negativo, camadas à frente com valor positivo e separação entre camadas vizinhas de pelo menos 0,1 studs registada. Diferença observável: Camadas ordenadas atrás e à frente do objeto pai só pelo ZOffset declarado, com o tamanho das partículas no ecrã inalterado na comparação. Prova exigida: Comparação lado a lado com pelo menos 3 valores de ZOffset, incluindo 1 negativo, 1 igual a 0 e 1 positivo, na mesma câmara e com o mesmo emissor, mostrando a ordem das camadas e o tamanho inalterado. Referência: relatório ciclo-043-clone1-tecnico.md.

## Ciclo 44 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: BoxHandleAdornment herda AlwaysOnTop e ZIndex de menos 1 a 10, e ZIndex igual a menos 1 anula o AlwaysOnTop. Regra aplicável: 1. Cada caixa de destaque declara AlwaysOnTop e ZIndex entre menos 1 e 10. 2. ZIndex igual a menos 1 só aparece para ordem pela posição real no espaço 3D. 3. SizeRelativeOffset igual a 1 significa deslocamento até à aresta da peça e o valor fica registado. 4. Teste visual à frente e atrás de parede confirma a ordem. Diferença observável esperada: Destaques têm ordem de desenho declarada e testada, em vez de correção por tentativa de cor. Prova exigida: Registo com AlwaysOnTop, ZIndex e SizeRelativeOffset e resultado nas 2 posições, com 0 ordens contrárias à declarada. Referência: relatório ciclo-044-clone1-tecnico.md em [caminho interno removido]

## Ciclo 45 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: SunTextureId e MoonTextureId são propriedades próprias do Sky, separadas das 6 faces da caixa do céu. Regra aplicável: 1. Cada céu declara SunTextureId e MoonTextureId com identificador ou vazio declarado. 2. Trocar as 6 faces não conta como trocar sol nem lua. 3. Comparação visual em 2 horas, dia e noite, regista sol e lua separadamente. 4. Contagem de céus aprovados sem registo das 2 texturas igual a 0. Diferença observável esperada: Céus aprovados passam a declarar sol e lua próprios, e corpo celeste herdado deixa de estragar céu novo sem causa nomeada. Prova exigida: Registo por céu das 6 faces, de SunTextureId, de MoonTextureId e da comparação visual de dia e de noite. Referência: relatório ciclo-045-clone1-tecnico.md.

## Ciclo 46 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Decal estica para a face inteira da parte, Transparency vai de 0 opaco a 1 invisível e ZIndex decide a ordem na mesma face. Regra aplicável: 1. Declarar face e tamanho da face de cada Decal, sabendo que a imagem estica para a preencher. 2. Declarar Transparency entre 0 e 1 e ZIndex distinto quando decalques partilham a mesma face. 3. Declarar Rotation em graus e tratar LocalTransparencyModifier como multiplicador só local. Diferença observável: A diferença observável esperada é imagens sem deformação inesperada, ordem de sobreposição previsível na mesma face e desvanecimentos locais que não afetam os outros jogadores. Prova exigida: Prova exigida: registo por decalque com face, tamanho da face em studs, proporção da imagem, Transparency, ZIndex e Rotation, mais captura comparável antes e depois auditada por Bug — Desempenho, lag e erros. Fonte e detalhe completo no relatório ciclo-046-clone1-tecnico.md.

## Ciclo 47 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: As cores do corpo na HumanoidDescription mandam nas 2 propriedades de cada parte, a Color3 e a BrickColor, e em R15 1 cor de braço cobre 3 peças. Regra aplicável: Cada cor de corpo é declarada em Color3 com os 3 componentes escritos, e não só pelo nome aproximado da cor. Diferença observável esperada: A cor aprovada aparece igual nas 3 peças de cada membro e deixa de surgir diferença entre braço, antebraço e mão sem explicação. Prova exigida: Tabela das 6 cores declaradas e relidas depois de aplicar, com imagem do rig completo em R15 e contagem de diferenças igual a 0. Referência: relatório ciclo-047-clone1-tecnico.md.

## Ciclo 48 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Lighting.Brightness, Ambient e OutdoorAmbient são declarados e afinados como 1 só receita por mapa e por hora, com Brightness em passos de 0,25 e OutdoorAmbient em 255, 255, 255 tratado como teto que exige justificação. Diferença observável esperada: interiores, sombras e exterior ao sol deixam de ficar escuros ou lavados por afinação de 1 só valor. Prova exigida: tabela com os 3 valores e a hora por mapa e capturas comparáveis em exterior ao sol, exterior à sombra e interior ou zona tapada do céu. Referência: relatório ciclo-048-clone1-tecnico.md.

## Ciclo 49 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — declarar a troca entre qualidade de luz perto e distância de vista longe, em vez de deixar o valor por omissão decidir sem registo. Diferença observável esperada: o comportamento em aparelhos fracos passa a ser escolha declarada e testada, em vez de surpresa descoberta pelo jogador. Prova exigida: capturas comparáveis nos 2 valores e em qualidade alta e baixa, nos mesmos 3 pontos, com decisão registada e razão escrita. Referência: relatório ciclo-049-clone1-tecnico.md.

## Ciclo 50 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ColorSequence interpola a cor entre pontos-chave de tempo 0 a 1, e 1 só cor declarada significa cor fixa durante toda a vida da partícula. Regra aplicável: Todo o efeito com cor que deve mudar durante a vida declara pelo menos 3 pontos-chave com tempos entre 0 e 1, primeiro em 0 e último em 1, e cor fixa só fica como escolha declarada. Diferença observável: O efeito passa a nascer, viver e morrer com cores declaradas e interpoladas, em vez de manter a mesma cor do primeiro ao último instante. Prova exigida: tabela dos pontos-chave com tempo e cor de cada efeito auditado e imagens em 3 instantes da vida, no início, a meio e no fim, com 0 efeitos de cor fixa sem declaração expressa. Fonte e detalhe completo no relatório ciclo-050-clone1-tecnico.md.

## Ciclo 51 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: CurveSize0 e CurveSize1 são os pontos de controlo da curva cúbica de Bézier do Beam, em studs e com direção pelo eixo X dos Attachments. Regra aplicável: O Beam segue uma curva cúbica de Bézier de 4 pontos, com CurveSize0 a afastar o segundo ponto na direção positiva do eixo X do Attachment0 e CurveSize1 a afastar o terceiro ponto na direção negativa do eixo X do Attachment1, por isso os 2 números e a orientação dos 2 Attachments registam-se como 1 conjunto. Diferença observável: O arco curva para o lado desenhado nas 4 vistas de prova, frente, lado, cima e diagonal, sem inverter quando o alvo muda de posição. Prova exigida: Registo por Beam curvo com CurveSize0, CurveSize1 e orientação dos 2 Attachments, mais imagens nas 4 vistas comparadas com o desenho aprovado. Referência: relatório ciclo-051-clone1-tecnico.md.

## Ciclo 52 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ParticleEmitter.ShapeStyle escolhe entre Volume, que emite em todo o interior da forma, e Surface, que emite só na pele da forma. Regra aplicável: Shape tem 4 valores declarados: Box, Sphere, Cylinder e Disc, e cada efeito declara qual usa. ShapeStyle em Volume emite em todo o interior e em Surface emite só na pele, e a escolha é declarada por efeito. Efeito de casca, como escudo ou aura à volta do corpo, usa Surface para não encher o interior com partículas escondidas. Efeito de nuvem ou de fumo que deve preencher espaço usa Volume, com o número de partículas por segundo declarado e auditado. Diferença observável esperada: auras e escudos formam casca visível sem desperdício interior, e nuvens de fumo preenchem o volume sem centro oco. Prova de aplicação exigida: registo por efeito com Shape, ShapeStyle e partículas por segundo, acompanhado de imagem comparável antes e depois no mesmo sítio do mapa. Referência: relatório ciclo-052-clone1-tecnico.md.

## Ciclo 53 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: TextureSpeed do Beam faz a textura deslizar ao longo do feixe em repetições por segundo, por isso feixe parado com velocidade declarada continua a mover-se. Regra aplicável: TextureSpeed igual a 0 mantém a textura parada ao longo do feixe. TextureSpeed igual a 1 desliza a textura a 1 repetição por segundo e o sinal decide o sentido do deslize. Cada feixe declara Texture, TextureLength e TextureSpeed juntos, porque a velocidade só se lê em relação ao comprimento repetido. Feixe de energia, gancho ou rasto declara a velocidade esperada e é filmado durante 3 segundos para confirmar o sentido. Diferença observável esperada: feixes passam a fluir no sentido declarado ou a ficar parados de propósito, sem deslize herdado sem registo. Prova exigida: lista de feixes com TextureLength e TextureSpeed registados e filme de 3 segundos por feixe a confirmar sentido e ritmo do deslize. Referência: relatório ciclo-053-clone1-tecnico.md.

## Ciclo 54 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável: cada mapa regista ClockTime, direção do sol por GetSunDirection e direção da lua por GetMoonDirection na captura de prova, e efeitos que fingem luz do sol alinham-se com a direção devolvida com desvio máximo de 5 graus; diferença observável esperada: brilhos e feixes apontam para onde a luz global realmente vem e as sombras deixam de contradizer o céu; prova exigida: registo das 2 direções por mapa, capturas em 3 pontos de vista e medição do desvio angular. Referência: relatório ciclo-054-clone1-tecnico.md.

## Ciclo 55 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: FillTransparency e OutlineTransparency do Highlight são 2 transparências separadas entre 0 e 1, e pôr o preenchimento a 1 deixa só o contorno visível. Regra aplicável: 1) FillTransparency e OutlineTransparency são declarados separadamente em 100% dos destaques, cada um entre 0 e 1; 2) destaque só de contorno usa FillTransparency igual a 1 e OutlineTransparency igual a 0; 3) destaque de preenchimento suave declara o valor exato, por exemplo 0,5, em vez de depender do valor de nascença; 4) a prova fotografa o mesmo alvo com preenchimento a 0, a 0,5 e a 1. Diferença observável esperada: o contorno fica nítido sem véu de cor sobre o corpo e o preenchimento só aparece quando é decisão declarada. Prova exigida: fotografia do mesmo alvo com FillTransparency a 0, a 0,5 e a 1, com OutlineTransparency registado e leitura confirmada em telemóvel. Referência: relatório ciclo-055-clone1-tecnico.md.

## Ciclo 56 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Cada emissor declara Shape e ShapePartial juntos com o significado da forma, e esfera ou cilindro ficam numa parte pequena invisível. Diferença observável esperada: A diferença observável esperada é meia cúpula, aro e cone a aparecerem como declarado, sem forma trocada por cópia de valores. Prova exigida: A prova exigida é capturas de 3 emissores, esfera a 0,5, disco a 1 e cilindro declarado, com Shape, ShapePartial e pai registados. Referência: relatório ciclo-056-clone1-tecnico.md.

## Ciclo 57 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: GetMoonPhase devolve a fase da lua como número decimal, para alinhar céu e luz noturna com a fase real do jogo e não com uma lua decorativa fixa. Regra aplicável: Cada cena noturna regista o valor de GetMoonPhase no momento da captura, junto da hora do jogo declarada. A intensidade da luz noturna e o brilho da lua são afinados em pelo menos 3 fases diferentes, e não numa só. Diferença observável: Noites em fases diferentes têm brilho de lua coerente com a fase lida e registada, sem perder leitura do mapa. Prova exigida: Prova exigida: capturas em 3 fases com o valor lido registado em cada uma e comparação de brilho e de leitura do mapa lado a lado. Fonte e detalhe completo no relatório ciclo-057-clone1-tecnico.md.

## Ciclo 58 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: TimeScale do ParticleEmitter abranda, congela com 0 e acelera a simulação das partículas sem mudar Rate nem Lifetime, e serve para rever o efeito parado no tempo. Regra aplicável: 1. Cada efeito declara TimeScale com número escrito, com 1 como velocidade normal. 2. Revisão visual captura pelo menos 3 momentos com TimeScale igual a 0: nascimento, meio e fim. 3. Nenhum efeito publicado fica com TimeScale igual a 0 sem justificação registada. Diferença observável esperada: efeitos revistos nos 3 momentos congelados antes da aprovação. Prova exigida: 3 capturas por efeito novo, valor declarado e confirmação de regresso a 1 na versão publicada. Referência: relatório ciclo-058-clone1-tecnico.md.

## Ciclo 59 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: GlobalWind é um Vector3 do Workspace e as partículas só reagem ao vento com Drag maior do que 0 e WindAffectsDrag verdadeiro no emissor. Regra aplicável: 1. GlobalWind é declarado com os 3 componentes escritos. 2. Emissor que deve reagir ao vento declara Drag maior do que 0 e WindAffectsDrag verdadeiro, os 2 juntos. 3. Emissor que não deve reagir declara WindAffectsDrag falso de propósito. Diferença observável esperada: As partículas ambientais derivam todas na direção do vento declarado e param de derivar quando o vento é posto a 0, 0, 0. Prova exigida: Capturas com GlobalWind a 0, 0, 0 e com o valor declarado, com Drag e WindAffectsDrag escritos por emissor. Referência: relatório ciclo-059-clone1-tecnico.md.

## Ciclo 60 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: SelectionSphere declara Adornee, Color3, SurfaceColor3, Transparency e SurfaceTransparency em separado, para contorno e película da esfera serem controlados sem parte física nova. Diferença observável: A diferença observável esperada é a zona esférica aparecer com contorno e película controlados em separado, sem parte física nova a colidir com jogadores. Prova exigida: A prova exigida é 1 registo visual com os valores de Adornee, das 2 cores e das 2 transparências, comparado com a zona pretendida em studs. Referência: relatório ciclo-060-clone1-tecnico.md.

## Ciclo 61 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ParticlesUseDynamicWind do Workspace é um estado de lançamento não acessível por código, por isso o vento dinâmico nas partículas não se liga por script em cada mapa. Regra aplicável: 1. Nenhum script tenta ler ou escrever ParticlesUseDynamicWind, com 0 ocorrências no código. 2. Efeito que precisa de vento declara o comportamento alternativo quando o vento dinâmico não estiver ativo. 3. Comparação visual usa 2 capturas do mesmo ponto, com e sem o efeito de vento esperado. 4. Partículas de folhas, poeira e fumo são julgadas ao vivo antes de prometer movimento pelo vento. Diferença observável: efeitos de vento passam a ter comportamento alternativo declarado, em vez de ficarem parados sem explicação. Prova exigida: pesquisa de 0 ocorrências de ParticlesUseDynamicWind no código e 2 capturas do mesmo ponto ao vivo, com o comportamento alternativo registado. Fonte e detalhe completo no relatório ciclo-061-clone1-tecnico.md.

## Ciclo 62 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Lighting.Technology está descontinuado, nasce em Future e já não se escreve por script, e LightingStyle é o sucessor. Regra aplicável: Technology está marcado como descontinuado e existe só para compatibilidade com o passado, e não deve ser usado em trabalho novo. Diferença observável esperada: Sombras e aspeto previsíveis entre Studio, telemóvel e consola, sem afinações em propriedade morta. Prova exigida: Registo por mapa com LightingStyle, PrioritizeLightingQuality e Technology lidos das propriedades, mais comparação visual lado a lado em qualidade baixa e alta. Referência: relatório ciclo-062-clone1-tecnico.md.

## Ciclo 63 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: VideoPlayer só mostra imagem ligado por Wire a um VideoDisplay, TimeLength vale 0 enquanto não carregar e em modo de edição do Studio não carrega por omissão. Regra aplicável: O VideoPlayer liga-se por Wire a 1 VideoDisplay para mostrar a imagem e por outro Wire a instâncias de áudio para tocar a faixa sonora. TimeLength é a duração em segundos e vale 0 enquanto o vídeo não estiver carregado, por isso duração 0 significa ainda não carregado e não vídeo instantâneo. Diferença observável: Ecrãs de vídeo mostram reserva enquanto carregam e imagem quando TimeLength passa de 0, sem ecrã preto inexplicado. Prova exigida: Registo com os 2 Wires declarados, TimeLength antes e depois do carregamento, IsPlaying falso e verdadeiro por Play e Pause e captura da imagem de reserva e do vídeo a tocar. Referência: relatório ciclo-063-clone1-tecnico.md.

## Ciclo 64 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ConeHandleAdornment é um adorno em forma de cone ligado a 1 BasePart, e serve para mostrar volume e direção sem criar parte física nova. Regra aplicável: Cada cone de prova ou de efeito declara a BasePart a que está ligado, e cone sem parte ligada tem contagem igual a 0 em qualquer entrega. O cone mostra volume e direção e nunca substitui medição de colisão, com folgas medidas em studs à parte, porque adorno visual não prova passagem livre. Diferença observável esperada: Feixes e zonas passam a ter volume visível para prova antes de publicar, sem partes físicas novas a afetar colisão ou desempenho. Prova exigida: 2 capturas com a mesma câmara, com e sem cone, registo da BasePart ligada, medição de folgas em studs e contagem de cones de prova igual a 0 ao publicar. Referência: relatório ciclo-064-clone1-tecnico.md.

## Ciclo 65 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Desenhar raios de efeito com SphereHandleAdornment com Radius igual ao raio real com diferença máxima de 0,1 studs e provar a fronteira em 10 posições. Diferença observável esperada: A fronteira do efeito fica visível e igual ao raio que realmente afeta, em vez de ser adivinhada. Prova exigida: Capturas com Radius declarado, raio real do efeito ao lado e teste de fronteira em 10 posições. Referência: relatório ciclo-065-clone1-tecnico.md.

## Ciclo 66 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Declarar FogColor com FogStart e FogEnd por mapa, manter a diferença para a cor do horizonte em 0,05 ou menos por componente e provar o fundo distante em captura final. Diferença observável esperada: Objetos distantes desvanecem para a cor do horizonte de cada mapa, sem faixa de cor estranha no fundo. Prova exigida: Tabela por mapa com FogColor em 3 componentes, FogStart e FogEnd em studs, diferença para o horizonte e captura do fundo distante. Referência: relatório ciclo-066-clone1-tecnico.md.

## Ciclo 67 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: O material Neon é desenhado em brilho total, ignora sombras sobre si e dispara o bloom acima da qualidade 7. Regra aplicável: Cada parte em Neon declara a cor e a finalidade do brilho, porque o material ignora as sombras projetadas sobre si e fica sempre em brilho total. Diferença observável esperada: Os destaques importantes leem-se de dia e de noite sem apagar o cenário, e o comportamento diferente acima e abaixo da qualidade 7 deixa de ser surpresa. Prova exigida: Capturas do mesmo ponto com qualidade acima de 7 e abaixo de 7, de dia e de noite, mais contagem de partes em Neon por mapa. Relatório completo: ciclo-067-clone1-tecnico.md.

## Ciclo 68 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — FlipbookMode OneShot ignora FlipbookFramerate e toca a folha animada exatamente 1 vez ao longo do Lifetime da partícula. Diferença observável esperada: A diferença observável esperada é o efeito tocar 1 vez completa no tempo declarado, sem repetir nem cortar a última imagem. Prova exigida: Prova exigida: comparação lado a lado da folha, do efeito no jogo e do registo de modo, grelha, Lifetime e contagem de imagens, com captura no início, no meio e no fim do efeito. Referência: relatório ciclo-068-clone1-tecnico.md, descoberta 2.7.

## Ciclo 69 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Regra aplicável: Declarar a sequência de Squash com pelo menos 2 pontos da vida da partícula e comparar com Squash neutro lado a lado em 3 instantes. Diferença observável esperada: A partícula nasce esticada na direção do movimento e volta à forma normal, em vez de manter sempre a mesma silhueta redonda. Prova exigida: Comparação lado a lado com Squash neutro e declarado em 3 instantes da vida da partícula, com os valores da sequência registados. Referência: relatório ciclo-069-clone1-tecnico.md.

## Ciclo 70 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Regra aplicável: Confirmar WrapTarget com CageMeshId preenchido e provar a deformação em movimento em 3 vistas antes de aprovar qualquer peça em camadas. Diferença observável esperada: a peça em camadas acompanhar o corpo a correr e a saltar sem atravessamentos visíveis. Prova exigida: registo de WrapTarget e CageMeshId por item, das 3 peças testadas e das 3 vistas antes e depois de equipar, incluindo 1 vista em movimento. Referência: relatório ciclo-070-clone1-tecnico.md.

## Ciclo 71 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: TerrainDetail muda a textura do terreno por direção da face, com topo, lado e fundo separados, e tem de ser filho de um MaterialVariant. Regra aplicável: 1. Cada TerrainDetail é filho de 1 MaterialVariant, nunca solto no Workspace. 2. As 3 direções, topo, lado e fundo, são declaradas em separado. 3. O exemplo de referência é relva densa no topo, menos relva nos lados e nenhuma no fundo. 4. A comparação visual mostra o mesmo bloco de terreno de cima, de lado e de baixo. Diferença observável esperada: A diferença observável esperada é que o topo, as paredes e o fundo do terreno passam a ler-se como materiais diferentes à primeira vista. Prova exigida: A prova exigida são 3 capturas do mesmo bloco, de cima, de lado e de baixo, antes e depois, sem queda de fluidez no telemóvel. Referência: relatório ciclo-071-clone1-tecnico.md, descoberta de Glow — Efeitos Visuais, iluminação e céu.

## Ciclo 72 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Color3.fromHSV recebe matiz, saturação e valor entre 0 e 1, ToHSV faz o caminho inverso e somar 0,5 ao matiz dá a cor complementar. Regra aplicável: 1. Matiz, saturação e valor ficam sempre entre 0 e 1 e nunca em escala de 0 a 255. 2. Variante clara ou escura muda só o valor e mantém o matiz. 3. Cor complementar soma 0,5 ao matiz com resto da divisão por 1. 4. Ida e volta com ToHSV devolve os 3 números originais com tolerância de 0,01. Diferença observável esperada: variantes de efeito com a mesma identidade de cor e complementar calculada, não adivinhada. Prova exigida: tabela com cor base, matiz, saturação, valor, variante clara, variante escura e complementar, com ida e volta por ToHSV registada. Fonte e detalhe completo no relatório ciclo-072-clone1-tecnico.md.

## Ciclo 73 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — FillBlock, FillBall, FillCylinder e FillWedge enchem o terreno por formas, e os voxels do terreno têm 4 studs. Cada forma de terreno declara forma, tamanho em studs e material, com dimensões pensadas em múltiplos de 4 studs. Diferença observável esperada: A diferença observável esperada é a forma construída coincidir com a forma desenhada, sem bordas cortadas pela grelha nem paragens durante a escrita. Prova exigida: Prova exigida: registo por forma com tipo, tamanho em studs, material, alinhamento à grelha de 4 studs e capturas antes e depois em pelo menos 2 ângulos. Referência: relatório ciclo-073-clone1-tecnico.md.

## Ciclo 74 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: FieldOfViewMode tem 3 valores, Vertical com valor 0, Diagonal com valor 1 e MaxAxis com valor 2, e decide qual o campo de visão que fica constante quando a janela muda de tamanho. Regra aplicável: 1. Declarar o FieldOfViewMode usado em cada jogo em vez de aceitar o herdado. 2. Comparar o enquadramento em telemóvel e em PlayStation com o mesmo valor. 3. Registar o valor numérico junto de cada captura de prova visual. 4. Não mudar o modo e o ângulo na mesma tarefa, para a comparação isolar 1 variável. Diferença observável esperada: O mesmo efeito é julgado com enquadramento equivalente nos 2 formatos. Prova exigida: Capturas comparáveis nos 2 formatos com o valor do modo e o ângulo registados. Referência: relatório ciclo-074-clone1-tecnico.md.

## Ciclo 75 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — contornos, marcadores e ícones com significado declaram razão de contraste de pelo menos 3 para 1 contra as cores vizinhas, sem arredondamento, e cada estado visual é medido em separado. Diferença observável esperada: Os elementos que o jogador tem de ler passam a ter visibilidade medida e comparável entre mapas e fundos. Prova exigida: Tabela por elemento com cores vizinhas, razão calculada sem arredondamento, estado medido e imagem sobre o fundo real do mapa. Referência: relatório ciclo-075-clone1-tecnico.md.

## Ciclo 76 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Efeito Helmholtz-Kohlrausch: uma cor saturada parece mais brilhante do que um cinzento com a mesma luminância, e vermelhos e azuis parecem mais brilhantes do que amarelos e verdes equiluminantes, por isso igualar só a luminância não iguala o brilho percebido. Regra aplicável: 1. Comparar cada efeito saturado com um cinzento de referência com luminância igual dentro de 2 por cento antes de subir a intensidade da luz. 2. Testar pelo menos 4 matizes, vermelho, azul, amarelo e verde, e registar a saturação de cada um. 3. Para igualar o brilho percebido, reduzir a luminância da cor saturada até à igualdade visual e registar a percentagem de redução, sem assumir um fator fixo universal. Diferença observável esperada: Efeitos saturados destacam-se pelo brilho percebido sem aumentar a intensidade da luz, e cores com a mesma luminância deixam de ser tratadas como igualmente brilhantes quando a saturação ou o matiz diferem. Prova exigida: comparação lado a lado de pelo menos 4 matizes saturados com cinzentos de luminância igual dentro de 2 por cento, com luminância, saturação, captura e percentagem de redução registadas. Referência: relatório ciclo-076-clone1-tecnico.md.

## Ciclo 77 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — efeito de acontecimento nasce como explosão única com Emit de contagem declarada em algarismos, Enabled desligado entre explosões, intervalo mínimo entre chamadas e destruição do emissor clonado no fim do tempo de vida máximo. Diferença observável: o efeito aparece só no acontecimento, com a contagem declarada, e desaparece por completo sem partículas residuais. Prova exigida: registo em 3 estados, antes com 0 partículas, no acontecimento com a contagem declarada e depois do tempo de vida máximo com 0 partículas, em telemóvel e em consola. Referência: relatório ciclo-077-clone1-tecnico.md.

## Ciclo 78 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — O padrão de repetição de um MaterialVariant pode ser grelha regular ou disposição orgânica desencontrada, e a grelha regular em superfícies grandes denuncia a repetição da textura mesmo com boa cor e boa luz. Critérios: 1. Cada material repetido em superfície grande declara o padrão escolhido, grelha regular ou disposição desencontrada, com a razão escrita. 2. A comparação visual usa a mesma superfície, a mesma luz e a mesma distância nos 2 padrões, lado a lado. 3. Em pelo menos 3 distâncias de observação, registadas em studs, a repetição não deve ser o primeiro elemento visível da superfície. 4. Material com desenho que deva alinhar, como tijolo ou tábuas, mantém grelha regular declarada como exceção, e não por esquecimento. Diferença observável: a superfície grande deixa de mostrar repetição em grelha ao primeiro olhar, mantendo a mesma textura, a mesma cor e a mesma luz da comparação. Prova exigida: comparação lado a lado dos 2 padrões na mesma superfície e com a mesma luz, em 3 distâncias registadas em studs, com captura e decisão escrita por material. Referência: relatório ciclo-078-clone1-tecnico.md.

## Ciclo 79 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável derivada do tema novo «GetMaterialColor e SetMaterialColor leem e escrevem a cor de cada material do terreno, e MaterialColors não se edita por script», com os critérios verificáveis declarados no relatório; diferença observável esperada: mudança de tom do terreno passa a ter material, cor anterior e cor nova registados, em vez de ajuste de luz às cegas; prova exigida: registo numerado de cores por material em pelo menos 3 mapas, comparação visual antes e depois com a mesma luz e a mesma distância, e 0 tentativas de escrita em MaterialColors; referência completa em ciclo-079-clone1-tecnico.md.

## Ciclo 80 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Density da Atmosphere vai de 0 limpo a 1 opaco e deve ficar abaixo de 0,5, e Offset baixo deixa o céu aparecer através da geometria, por isso os 2 valores equilibram-se juntos. Regra aplicável: 1. Density declarado fica abaixo de 0,5 em mapas de jogo, com o valor exato registado por mapa. 2. Offset é declarado junto da Density, entre 0 no chão e 1 no céu, e nunca ajustado sozinho sem rever a Density. 3. Em 3 distâncias registadas em studs, a visibilidade de um marco conhecido fica fotografada antes e depois. 4. Density acima de 0,5 exige justificação escrita e aprovação, por ser zona de sopa visual. Diferença observável: o ambiente ganha profundidade sem apagar o perseguidor nem os marcos do mapa às distâncias de jogo. Prova exigida: fotografias do mesmo marco em 3 distâncias registadas, antes e depois, com Density e Offset declarados por mapa e comparação lado a lado. Referência: relatório ciclo-080-clone1-tecnico.md do Indiana Jones — Pesquisa e investigação de todas as áreas.

## Ciclo 81 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Acceleration do ParticleEmitter2D é um Vector2 em unidades offset por segundo ao quadrado, nasce em 0, 0 e mudar o valor afeta as partículas já emitidas e as futuras. Regra aplicável: 1. Cada efeito de interface com ParticleEmitter2D declara Acceleration em 2 números, X e Y, em unidades offset por segundo ao quadrado, nunca presumindo o 0, 0 de nascimento. 2. A mudança de velocidade esperada é calculada como aceleração vezes tempo, por exemplo 200 unidades offset por segundo ao quadrado durante 0,5 segundos mudam a velocidade em 100 unidades offset por segundo no eixo declarado. 3. Vetor contrário à direção de emissão é marcado como travagem e vetor a favor é marcado como ganho de velocidade, nos 2 eixos em separado. 4. Trocar Acceleration a meio do efeito é registado como mudança sobre partículas já emitidas e futuras, e nunca como afinação só das próximas. Diferença observável esperada: partículas de interface travam, caem ou aceleram pela conta declarada em unidades offset, e mudanças a meio deixam de surpreender nas partículas já visíveis. Prova exigida: registo de 3 valores de Acceleration, 0, 0, vetor a favor e vetor contrário, com capturas aos 0 segundos, aos 0,5 segundos e a 1 segundo e mudança de velocidade calculada nos 3 casos, com auditoria do Bug — Desempenho, lag e erros. Referência: relatório ciclo-081-clone1-tecnico.md.

## Ciclo 82 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Trail:Clear apaga de imediato os segmentos já desenhados do rasto, sem esperar pelo fim do Lifetime nem destruir o objeto Trail. Regra aplicável: 1. Cada teleporte, renascimento ou troca de mapa com rasto ativo chama Trail:Clear e regista a chamada, com 0 rastos antigos visíveis depois da mudança. 2. Em teste com 5 teleportes seguidos, nenhum segmento liga a posição antiga à posição nova nas 5 mudanças. 3. Desligar o efeito e apagar os segmentos são 2 ações declaradas em separado, e a prova regista qual foi usada. 4. Cada rasto reutilizado entre rondas é limpo no fim da ronda e a limpeza fica contada por ronda. Diferença observável esperada: rastos deixam de desenhar linhas entre posições antigas e novas depois de teleportes e de mudanças de ronda. Prova exigida: prova visual de 5 teleportes seguidos com rasto ativo, com registo da chamada Trail:Clear em cada um e 0 segmentos a ligar posições antigas a novas. Referência: relatório ciclo-082-clone1-tecnico.md, descoberta do Glow — Efeitos Visuais, iluminação e céu.

## Ciclo 83 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: TextureLength do Beam muda de significado com TextureMode: em Wrap divide o comprimento e em Stretch conta repetições. Regra aplicável: 1. Cada Beam declara TextureMode e TextureLength juntos, nunca isolados. 2. Em Wrap e em Static, repetições são comprimento em studs a dividir por TextureLength. 3. Em Stretch, repetições são exatamente TextureLength. 4. Static em Beam comporta-se como Wrap. Diferença observável esperada: feixe com o dobro do comprimento mantém a mesma escala de textura em Wrap, em vez de esticar. Prova de aplicação exigida: imagens comparáveis de feixes de 10 e de 20 studs nos 2 modos, com repetições contadas e iguais à fórmula declarada. Referência: relatório ciclo-083-clone1-tecnico.md.

## Ciclo 84 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ShapeInOut do ParticleEmitter tem 3 valores, Outward com valor 0, Inward com valor 1 e InAndOut com valor 2, e controla a direção das partículas numa forma. Regra aplicável: 1. Cada efeito com forma declara ShapeInOut pelo nome e pelo valor, 0, 1 ou 2. 2. Efeito de absorção usa Inward, efeito de explosão usa Outward e efeito misto usa InAndOut, sem exceção não declarada. 3. Em 3 efeitos de teste, 1 por valor, a direção observada bate com o valor declarado. 4. Número de partículas e tempo de vida não mudam quando só a direção muda, para a comparação ser limpa. Diferença observável esperada: Partículas de absorção viajam para o centro e partículas de explosão viajam para fora, de forma visível e contável em vídeo ou imagem sequencial. Prova exigida: Comparação lado a lado dos 3 valores no mesmo emissor, com contagem de partículas e tempo de vida iguais e direção registada, com auditoria do Bug — Desempenho, lag e erros. Referência: relatório ciclo-084-clone1-tecnico.md.

## Ciclo 85 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ligar FlipbookStartRandom para variar quadros entre partículas, com framerate entre 0 e 30, e mantê-lo desligado em emissores sincronizados. Diferença observável: A diferença observável esperada é um efeito com quadros variados entre partículas, em vez de todas as partículas a mostrarem o mesmo quadro ao mesmo tempo. Prova exigida: Prova exigida: 1 comparação lado a lado com FlipbookStartRandom desligado e ligado, o framerate declarado e a grelha da folha registados nos 2 casos. Relatório completo em ciclo-085-clone1-tecnico.md.

## Ciclo 86 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Reflectance é uma propriedade do tipo float herdada de BasePart por todas as partes, incluindo MeshPart, e deve ser declarada por material visual em vez de ficar ao acaso. Regra aplicável: 1. Cada material visual declara o seu valor de Reflectance em número, sem ficar por declarar. 2. Superfícies foscas declaram valor baixo e superfícies brilhantes declaram valor mais alto, com os 2 valores registados. 3. A comparação visual mostra a mesma cena com 3 valores declarados, por exemplo 0, 0,3 e 0,6. 4. Nenhuma parte decorativa entra em jogo sem o valor registado na folha do material. Diferença observável: A diferença observável esperada é a mesma cena mostrar 3 níveis de reflexo declarados e repetíveis, em vez de brilho diferente por modelo sem explicação. Prova exigida: Prova exigida: 1 registo com os 3 valores declarados, 3 capturas da mesma cena e a folha do material com o valor escolhido e a razão da escolha. Fonte e detalhe completo no relatório ciclo-086-clone1-tecnico.md.

## Ciclo 87 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ParticleEmitter.Drag trava as partículas ao longo da vida; regra aplicável: cada efeito declara Drag ao lado de velocidade e tempo de vida, comparações testam pelo menos 3 valores, por exemplo 0, 1 e 3, com velocidade e tempo de vida iguais e distância alcançada registada em studs. Diferença observável: cada aura e rasto passa a ter alcance intencional e registado. Prova exigida: registo de 1 efeito com 3 valores de Drag, distâncias em studs, mesmo ponto de vista e aprovação ou rejeição do o diretor. Referência: relatório ciclo-087-clone1-tecnico.md.

## Ciclo 88 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: LineHandleAdornment desenha 1 linha de comprimento e espessura declarados a partir da parte adornada. Regra aplicável: 1. Comprimento e espessura são declarados em números antes de desenhar. 2. Cor e transparência são declaradas e não herdadas ao acaso. 3. Visibilidade através de paredes é decisão declarada, nunca acidente. 4. Linha de depuração nunca entra na versão publicada sem aprovação do o diretor. Diferença observável esperada: Direção e alcance aparecem desenhados e medíveis na captura, em vez de descritos só em palavras. Prova exigida: Captura com comprimento, espessura, cor e transparência declarados, comparada com a referência aprovada. Referência: relatório ciclo-088-clone1-tecnico.md.

## Ciclo 89 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ParticleEmitter:Emit emite de 1 vez o número declarado de partículas e separa explosão instantânea de emissão contínua por Rate. Regra aplicável: 1. Número de partículas por explosão é declarado, por exemplo 20, 40 ou 80, nunca herdado sem leitura. 2. Emissão contínua por Rate fica a 0 quando o efeito é só explosão, para não vazar partículas entre disparos. 3. Duração de vida das partículas é declarada e a explosão termina dentro de 2 segundos nos efeitos de impacto. 4. 2 explosões seguidas no mesmo segundo não duplicam o efeito para além do dobro declarado. Diferença observável esperada: Efeito aparece forte no instante certo e desaparece, sem rasto contínuo nem gasto permanente. Prova exigida: Registo com número declarado, Rate durante a explosão e vídeo em telemóvel e PlayStation em servidor novo. Referência: relatório ciclo-089-clone1-tecnico.md.

## Ciclo 90 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ImageHandleAdornment desenha uma imagem presa a uma parte no mundo, com tamanho em studs e sempre virada para a câmara. Regra aplicável: A imagem presa declara a parte dona, o tamanho em studs nos 2 eixos e a transparência entre 0 e 1. Diferença observável esperada: O marcador acompanha o alvo e continua legível às distâncias declaradas, sem tapar o que deve mostrar. Prova exigida: Capturas a 10, 50 e 100 studs com tamanho e transparência registados e teste de apagar a parte dona sem marcador órfão. Referência: relatório ciclo-090-clone1-tecnico.md.

## Ciclo 91 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: regra aplicável — cada emissor declara ParticleEmitter.Speed com mínimo e máximo em studs por segundo e a razão entre os 2, com razão igual ou inferior a 1,5 para casca ou anel legível e igual ou superior a 2 para explosão ou nuvem espalhada, e regista o alcance máximo estimado como Speed máximo vezes Lifetime máximo em studs. Diferença observável: auras com espessura decidida e explosões com espalhamento declarado, sem forma ao acaso entre partículas lentas e rápidas. Prova exigida: ficha com Speed mínimo, Speed máximo, razão, Lifetime máximo e alcance estimado, mais captura com distância máxima observada dentro de 20% do alcance em teste com Acceleration igual a 0 e Drag igual a 0, conforme o relatório ciclo-091-clone1-tecnico.md.

## Ciclo 92 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Lighting:GetMinutesAfterMidnight devolve os minutos desde a meia-noite do relógio do céu e permite programar luz por hora declarada. Regra aplicável: Cada transição de luz declara a hora em minutos desde a meia-noite, entre 0 e 1440, e não apenas manhã, tarde ou noite. Leitura e escrita usam a mesma unidade, minutos, e a contagem de conversões escondidas entre horas decimais e minutos é 0. Diferença observável: Transições de luz acontecem nos minutos declarados e repetem-se iguais em cada dia de jogo, com leitura registada a provar a hora. Prova exigida: Registo das 4 leituras do dia com minutos e luz correspondente, mais teste de definir 720 e 0 minutos e ler os mesmos valores de volta. Referência: relatório ciclo-092-clone1-tecnico.md.


## Ciclo 93 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Correção gama faz 128 em 255 valer cerca de 22% da luz e não 50%, e misturar cores codificadas escurece o resultado. Regra aplicável: 1. Mistura de 2 cores declara se é feita em valores codificados ou em luz linear. 2. Meio caminho visual entre preto e branco fica perto de 186 a 188 em 255, e não em 128, quando se quer metade da luz. 3. Gradientes e desfoques de brilho são comparados lado a lado nas 2 formas antes de aprovar. 4. Cada efeito declara os valores inicial, intermédio e final em números. Diferença observável esperada: Pontos intermédios de gradiente deixam de escurecer sem explicação e passam a ter valor declarado e comparável. Prova exigida: Comparação lado a lado de 1 gradiente com ponto intermédio em 128 e em 188, com captura nas mesmas condições de luz e decisão registada. Referência: relatório ciclo-093-clone1-tecnico.md.

## Ciclo 94 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Os 3 crepúsculos terminam com o centro do Sol a 6, 12 e 18 graus abaixo do horizonte, e só depois dos 18 graus a luz dispersa fica abaixo da luz das estrelas. Regra aplicável: Cada estado de céu declara a depressão do Sol em graus, com detalhe legível até aos 6 graus do crepúsculo civil, horizonte perdido aos 12 graus do crepúsculo náutico e noite completa só depois dos 18 graus do crepúsculo astronómico. Diferença observável esperada: O entardecer passa a ter 3 estados declarados e comparáveis, em vez de escurecer de uma só vez quando o Sol desaparece. Prova exigida: Capturas da mesma câmara a 0, 6, 12 e 18 graus de depressão do Sol, com os valores de luz e de céu registados em algarismos e teste ao vivo em telemóvel e PlayStation. Referência: relatório ciclo-094-clone1-tecnico.md.

## Ciclo 95 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Temperatura de cor correlacionada é a temperatura do radiador de Planck cuja cor mais se parece com a da fonte, e o iluminante D65 vale cerca de 6500 kelvin contra 2856 kelvin do iluminante A. Regra aplicável: 1. Cada luz declarada tem 1 temperatura em kelvin, e não apenas um nome como quente ou fria. 2. Luz de vela e de tocha fica perto de 1900 a 2856 kelvin, e luz do dia média fica perto de 6500 kelvin. 3. A distância ao locus de Planck é declarada quando a cor foge da curva, porque 2 fontes com a mesma temperatura podem parecer diferentes. 4. A mesma temperatura é usada em todos os objetos da mesma fonte, para a cena não misturar brancos incompatíveis. Diferença observável esperada: Cada mapa tem uma temperatura dominante reconhecível e consistente entre objetos, e as capturas de comparação mostram a mesma intenção de cor. Prova exigida: Tabela por mapa com fonte, temperatura em kelvin, cor resultante e captura lado a lado do mockup e do jogo, em 2 corridas. Referência: relatório ciclo-095-clone1-tecnico.md.

## Ciclo 96 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Lei do deslocamento de Wien liga cor e temperatura: o pico do espectro é 2898000 nanómetros vezes kelvin a dividir pela temperatura, por isso fonte quente puxa para o azul e fonte fria para o vermelho. Regra aplicável: Cada luz declara a temperatura em kelvin antes da cor; chama perto de 1800 kelvin tem pico perto de 1610 nanómetros e cauda visível vermelha e laranja; Sol perto de 5800 kelvin tem pico perto de 500 nanómetros; duplicar a temperatura reduz o pico para metade. Diferença observável esperada: Fontes frias ficam vermelhas e laranja e fontes quentes ficam brancas e azuladas, numa ordem única em todas as cenas. Prova exigida: Tabela por fonte com temperatura em kelvin, pico calculado em nanómetros e captura da cor comparada entre 3 fontes. Fonte e detalhe completo no relatório ciclo-096-clone1-tecnico.md.

## Ciclo 97 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: LightingChanged avisa quando propriedade de iluminação muda ou céu entra e sai, com skyChanged, mas nunca dispara por GlobalShadows nem por propriedades de nevoeiro. Regra aplicável: Mudança de céu é detetada por LightingChanged com skyChanged verdadeiro e fica registada com hora e céu anterior e novo. Diferença observável esperada: A diferença observável esperada é mudança de nevoeiro e de sombras detetada e registada, sem depender de evento que nunca dispara por elas. Prova exigida: Prova exigida: registo de 4 mudanças, céu, GlobalShadows, FogStart e FogEnd, com o caminho que detetou cada 1. Referência: relatório ciclo-097-clone1-tecnico.md.

## Ciclo 98 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ShadowColor do Lighting está descontinuado, nasce em 0,7, 0,7 e 0,72 e atualmente não faz nada. Regra aplicável: Contagem de afinações novas de ShadowColor igual a 0 em receitas de iluminação. Diferença observável: A diferença observável esperada é nenhuma afinação de sombra ser dada como aplicada sem mudança visível comparável. Prova exigida: A prova exigida é a receita sem ShadowColor e a comparação visual antes e depois com as propriedades ativas declaradas. Referência: relatório ciclo-098-clone1-tecnico.md.

## Ciclo 99 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ParticleEmitter.VelocitySpread está descontinuado, nasce a 0 graus e só existe para compatibilidade antiga, devendo o trabalho novo usar SpreadAngle. Regra aplicável: 1. Nenhum efeito novo usa VelocitySpread; a dispersão angular é declarada em SpreadAngle. 2. A auditoria conta emissores com VelocitySpread diferente de 0 e regista a migração de cada um. 3. A migração mantém direção, velocidade e taxa iguais para isolar a mudança de dispersão. 4. A prova visual compara o efeito antes e depois em 2 corridas, com a mesma câmara e os mesmos parâmetros restantes. Diferença observável esperada: dispersão de partículas controlada só por SpreadAngle declarado, sem desvio herdado escondido a deformar o efeito. Prova exigida: contagem de emissores com VelocitySpread diferente de 0 antes e depois da migração, com comparação visual em 2 corridas e parâmetros restantes iguais. Referência: relatório ciclo-099-clone1-tecnico.md.

## Ciclo 100 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Hollow do ConeHandleAdornment desenha o cone como casca aberta sem tampa da base, com altura por omissão de 2 studs e raio por omissão de 0,5 studs. Regra aplicável: 1. Cone de efeito declara Hollow verdadeiro ou falso de forma explícita, nunca por omissão esquecida. 2. Altura e raio são declarados em studs e comparados com os omissos de 2 e de 0,5 studs. 3. Cone em casca aberta é revisto de cima, de baixo e de lado, porque a base aberta só se vê de certos ângulos. 4. O sombreamento declarado é registado, porque decide se o cone desenha através da geometria que o devia tapar. Diferença observável: feixes com aspeto oco intencional e marcadores sólidos sem buraco visível da base. Prova exigida: comparação lado a lado de Hollow verdadeiro e falso no mesmo cone, de 3 ângulos, com altura e raio declarados em studs. Fonte e detalhe completo no relatório ciclo-100-clone1-tecnico.md.

## Ciclo 101 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: mostrar alcance com CylinderHandleAdornment declarando Angle, Radius, InnerRadius e Height, anel com InnerRadius maior do que 0 e setor com Angle menor do que 360; diferença observável esperada: o jogador vê a área exata do efeito sem partes físicas novas; prova exigida: imagens de 1 anel e de 1 setor lado a lado com os 4 valores registados e 0 partes físicas criadas; relatório: ciclo-101-clone1-tecnico.md.

## Ciclo 102 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: cada emissor declara o modo de Orientation entre os 4 modos, com VelocityParallel para riscos, VelocityPerpendicular para anéis, FacingCameraWorldUp para colunas direitas e sinal do Squash revisto. Diferença observável: A diferença observável esperada é riscos alinhados com a viagem, colunas direitas e anéis perpendiculares, em vez de cartões sempre virados para a câmara por omissão. Prova exigida: A prova de aplicação exigida é, por emissor, o registo do modo de Orientation e do sinal do Squash, com 2 imagens comparáveis do mesmo efeito em FacingCamera e no modo escolhido, vistas de 2 ângulos. Fonte e detalhe completo no relatório ciclo-102-clone1-tecnico.md.

## Ciclo 103 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: ParabolaAdornment existe com A, B, C, Range e Thickness, mas os seus 6 membros próprios são só da Roblox e nenhum é de script de jogo. Diferença observável esperada: A diferença observável esperada é nenhuma proposta de efeito morrer na construção por segurança escondida, e cada trajetória nascer de objetos controláveis e testáveis ao vivo. Prova de aplicação exigida: A prova de aplicação exigida é, por proposta de efeito, a declaração da classe usada com a sua segurança, a contagem de classes só da Roblox propostas igual a 0 e a imagem ou registo da trajetória desenhada com objetos do jogo. Fonte e detalhe completo no relatório ciclo-103-clone1-tecnico.md.

## Repositórios Godot/Claude Code avaliados para Roblox — Indiana Jones, 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: Effekseer não fornece runtime nem efeitos importáveis para Roblox; usar método de camadas refeito com objetos nativos, com início/impacto/dissipação e teto de partículas vivas igual a taxa vezes vida. Prova exigida: receita escrita, vídeo telemóvel/PlayStation, fotografia do impacto e contagem de emissores/partículas. Relatório: indiana-jones/repositorios-godot-roblox-2026-12-14/RELATORIO.md.

## Ciclo 104 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: StudsOffset desloca o BillboardGui conforme a orientação da câmara e StudsOffsetWorldSpace desloca nos eixos do mundo, e trocar os 2 faz o sinal andar com o olhar. Diferença observável esperada: A diferença observável esperada é cada sinal ficar onde foi desenhado quando a câmara roda, sem andar de lado nem fugir do objeto que assinala. Prova de aplicação exigida: A prova de aplicação exigida é, por sinal, o registo do deslocamento escolhido com valores nos 3 eixos e a justificação do eixo, imagens ou registos com a câmara a olhar de 4 direções e a confirmação de posição estável em cada direção. Fonte e detalhe completo no relatório ciclo-104-clone1-tecnico.md.

## Ciclo 105 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: a adaptação ao escuro leva 20 a 30 minutos com cones primeiro e bastonetes depois, por isso mapa escuro instantâneo é lido pelo olho ainda adaptado à luz. Diferença observável esperada: A diferença observável esperada é sinais e caminhos legíveis logo à entrada da zona escura, sem esperar minutos de adaptação do olho do jogador. Prova de aplicação exigida: A prova de aplicação exigida é, por zona escura, o registo do tempo de prova no escuro antes do julgamento, imagens ou registos visuais nos primeiros 10 segundos de entrada e a lista de sinais críticos com contraste declarado. Fonte e detalhe completo no relatório ciclo-105-clone1-tecnico.md.

## Ciclo 106 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: o mapeamento de tons de Reinhard comprime luminância alta com a curva L a dividir por 1 mais L, aproximando os brilhos de 1 sem corte seco. Diferença observável esperada: A diferença observável esperada é brilhos altos com forma e gradiente visíveis em vez de manchas brancas cortadas, sem escurecer os tons médios do mapa. Prova de aplicação exigida: A prova de aplicação exigida é, por cena, o intervalo de luminância declarado, a curva ou o ajuste equivalente declarado, imagens lado a lado com corte seco e com compressão suave ao mesmo brilho geral e a lista de brilhos que antes batiam no branco máximo. Fonte e detalhe completo no relatório ciclo-106-clone1-tecnico.md.

## Ciclo 107 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: os raios crepusculares são dispersão volumétrica de luz com oclusão por objetos opacos, e o método de pós-processamento trata essa oclusão sem geometria nova. Diferença observável esperada: A diferença observável esperada é feixes de luz com direção coerente e tapados por edifícios e árvores, em vez de véu brilhante uniforme por cima da cena inteira. Prova de aplicação exigida: A prova de aplicação exigida é, por cena, a declaração do meio, da direção da luz e dos objetos que tapam os raios, imagens lado a lado com e sem raios ao mesmo brilho geral e a lista de sítios onde os raios antes atravessavam objetos opacos. Fonte e detalhe completo no relatório ciclo-107-clone1-tecnico.md.

## Ciclo 108 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: a reflexão no espaço do ecrã reutiliza os dados do ecrã e avança o vetor refletido em passos sobre o mapa de profundidade até encontrar outra superfície. Diferença observável esperada: A diferença observável esperada é reflexões com distância, custo e desvanecimento de borda declarados e estáveis com o movimento da câmara, em vez de reflexões que desaparecem nas bordas ou derrubam o desempenho no telemóvel. Prova de aplicação exigida: A prova de aplicação exigida é, por superfície, a declaração do que é refletido, da distância máxima, do custo medido no telemóvel e na PlayStation, do desvanecimento de borda e imagens lado a lado com a câmara parada e em movimento. Fonte e detalhe completo no relatório ciclo-108-clone1-tecnico.md.

## Ciclo 109 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: o reflexo de lente simula a luz a refratar dentro da lente da câmara, com cor, brilho e velocidade de desvanecimento declarados e bloqueio por colisores. A diferença observável esperada é o reflexo entrar e sair com desvanecimento declarado, ficar bloqueado atrás de edifícios e paredes e apontar na direção da fonte de luz principal, em vez de atravessar objetos ou piscar com a câmara. A prova de aplicação exigida é, por fonte, a declaração de cor, brilho, velocidade de desvanecimento e camadas ignoradas, imagens com a fonte visível, tapada por 1 edifício e a entrar e sair do ecrã, e a medição de custo no telemóvel e na PlayStation. Fonte e detalhe completo no relatório ciclo-109-clone1-tecnico.md.

## Ciclo 110 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: A desfocagem de movimento desfoca a imagem na direção do movimento da câmara, com ângulo de obturador a mandar na força da exposição e número de amostras a mandar em qualidade e custo, e com vetores de movimento e textura de profundidade como requisitos declarados. Diferença observável esperada: A diferença observável esperada é o movimento rápido ganhar desfocagem declarada na direção da câmara sem esconder jogadores nem sinais, com custo medido, em vez de imagem seca ou ecrã tapado. Prova de aplicação exigida: A prova exigida é, por uso, a declaração de ângulo de obturador, número de amostras e requisitos, imagens de câmara parada, a virar devagar e a virar depressa com jogadores legíveis e a medição de custo no telemóvel e na PlayStation. Fonte e detalhe completo no relatório ciclo-110-clone1-tecnico.md.

## Ciclo 111 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: a reflexão em espaço de ecrã usa os registos de profundidade e de cor do ecrã para calcular reflexos e só reflete o que está visível no ecrã, com custo alto declarado e não recomendado para telemóvel na referência. Diferença observável esperada: A diferença observável esperada é cada reflexo declarar limite de visibilidade e custo medido, sem corte surpresa na borda do ecrã. Prova de aplicação exigida: A prova exigida é, por uso, a declaração de técnica, qualidade, iterações, passo e requisitos, com imagens de câmara parada e a virar e medição de custo no telemóvel e na PlayStation. Fonte e detalhe completo no relatório ciclo-111-clone1-tecnico.md.

## Ciclo 112 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-14

1. Glow — Efeitos Visuais, iluminação e céu: a onda de Gerstner move cada ponto em círculo, aperta as cristas, achata as cavas e dobra sobre si mesma quando a inclinação total passa de 1, com soma das inclinações dentro do orçamento de 1 e normais exatas. Diferença observável esperada: A diferença observável esperada é cristas apertadas e cavas achatadas sem dobra da superfície, com espuma onde a compressão é maior. Prova de aplicação exigida: A prova exigida é, por uso, a declaração de comprimento de onda, direção e inclinação de cada onda com soma dentro de 1, imagens sem dobra, vértices por comprimento de onda e custo medido no telemóvel e na PlayStation. Fonte: https://conrads.website/vibechecks/gerstner-waves.html e detalhe completo no relatório ciclo-112-clone1-tecnico.md.

## Ciclo 113 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: o mapa cúbico guarda 6 imagens quadradas de dimensões iguais e o eixo maior do vetor de direção escolhe a face, com as 2 coordenadas menores divididas pelo valor do eixo maior a darem a posição dentro da face. A diferença observável esperada é ambiente contínuo nas 6 direções com costuras invisíveis e face certa para cada direção, em vez de faces trocadas ou costuras a rasgar o céu. A prova de aplicação exigida é, por uso, a declaração das 6 faces com direção e dimensões iguais, imagens das 6 direções e das 12 arestas sem costura visível e medição de custo no telemóvel e na PlayStation. Fonte: https://registry.khronos.org/OpenGL/extensions/ARB/ARB_texture_cube_map.txt e detalhe completo no relatório ciclo-113-clone1-tecnico.md.

## Ciclo 114 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: a caústica é o envelope concentrado de raios refletidos ou refratados por superfície curva e o padrão brilhante muda com a forma da superfície e com a direção da luz. A diferença observável esperada é padrão de luz concentrada com linhas brilhantes e fronteira coerente com sombra e direção do sol, em vez de brilho uniforme ou manchas fixas que ignoram a luz. A prova de aplicação exigida é, por uso, a declaração de superfície curva, superfície recetora, direção da luz e método calculado ou simulado, com imagens em pelo menos 3 direções de luz, comparação antes e depois e custo medido no telemóvel e na PlayStation. Fonte: https://graphics.stanford.edu/~henrik/images/caustics.html e detalhe completo no relatório ciclo-114-clone1-tecnico.md.

## Ciclo 115 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: a filtragem pela percentagem mais próxima compara primeiro cada profundidade vizinha e filtra depois os resultados binários, dando a fração da região em sombra. A diferença observável esperada é fronteira de sombra com transição parcial proporcional à região coberta e sem serrilha de 1 amostra, em vez de escada binária ou luz inventada por média de profundidades. A prova de aplicação exigida é, por uso, a declaração de resolução do mapa, região de filtragem e número de amostras, com imagens antes e depois da mesma fronteira, frações intermédias medidas na transição e custo medido no telemóvel e na PlayStation. Fonte: https://my.eng.utah.edu/~cs5610/handouts/reeves87.pdf e detalhe completo no relatório ciclo-115-clone1-tecnico.md.

## Ciclo 116 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: o modelo de microfacetas de Cook e Torrance com distribuição GGX descreve a reflexão rugosa por distribuição de normais, sombreamento e mascaramento e termo de Fresnel. A diferença observável esperada é brilho com pico e cauda longa controlados pela rugosidade declarada e energia conservada em ângulos rasantes, em vez de mancha de brilho que muda de força ao rodar a câmara. A prova de aplicação exigida é, por material, a declaração de rugosidade, distribuição e termos usados, com imagens do mesmo material em pelo menos 3 ângulos de incidência declarados, comparação antes e depois e custo medido no telemóvel e na PlayStation. Fonte: https://www.graphics.cornell.edu/~bjw/microfacetbsdf.pdf e detalhe completo no relatório ciclo-116-clone1-tecnico.md.

## Ciclo 117 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: a filtragem de percentagem mais próxima compara cada valor do mapa de profundidade com a profundidade da superfície e filtra os resultados das comparações, dando fronteiras de sombra suaves. Diferença observável esperada: A diferença observável esperada é fronteira de sombra suave a parecer penumbra, com região e custo declarados, em vez de degraus serrilhados ou sombra espalhada sem medida. Prova de aplicação exigida: A prova de aplicação exigida é, por caso, a declaração de mapa de profundidade, região comparada e ordem de comparar e filtrar, com imagens da mesma fronteira em pelo menos 2 tamanhos de região, comparação antes e depois e custo medido no telemóvel e na PlayStation, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: https://my.eng.utah.edu/~cs5610/handouts/reeves87.pdf e detalhe completo no relatório ciclo-117-clone1-tecnico.md.

## Ciclo 118 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: o ruído simplex coloca o ponto numa grelha simplicial em vez de cúbica, soma contribuições dos vértices do simplex e produz textura sem artefactos visíveis de grelha. Diferença observável esperada: textura e céu sem alinhamentos visíveis de grelha em ângulos diferentes, com grelha e escala declaradas, em céu, nuvens, nevoeiro, água, terreno e texturas geradas dos mapas. Prova de aplicação exigida: a declaração de grelha, escala, dimensões e raio de contribuição, com imagens da mesma zona rodada e sem rodar, comparação antes e depois e custo medido no telemóvel e na PlayStation. Fonte: https://patents.justia.com/patent/[identificador removido] e detalhe completo no relatório ciclo-118-clone1-tecnico.md.

## Ciclo 119 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: o modelo de refletância de Cook e Torrance descreve a distribuição direcional da luz refletida e a mudança de cor com o ângulo de incidência, aplicado a metal e a plástico. Diferença observável esperada: metal e plástico distinguíveis pelo reflexo e pela cor por ângulo na mesma cena e com a mesma luz, em metais, plásticos, vidros e estátuas. Prova de aplicação exigida: a declaração de distribuição do reflexo e de cor por ângulo, com imagens da mesma cena em pelo menos 2 ângulos de incidência, comparação antes e depois e custo medido no telemóvel e na PlayStation. Fonte: https://cseweb.ucsd.edu//~viscomp/classes/cse168/sp20/readings/cookpaper.pdf e detalhe completo no relatório ciclo-119-clone1-tecnico.md.

## Ciclo 120 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: no modelo de Oren e Nayar, superfície difusa rugosa desvia-se do modelo de Lambert pela rugosidade, com mascaramento, sombreamento e inter-reflexões entre facetas, por isso cada material mate declara a rugosidade assumida. Diferença observável esperada: material rugoso com brilho a mudar com a direção de vista de forma declarada e medida, em pedra, betão, areia, gesso e terra dos mapas e do lobby. Prova de aplicação exigida: a declaração de rugosidade e de efeitos incluídos ou omitidos, com imagens da mesma cena em pelo menos 2 direções de vista e de luz, comparação antes e depois e custo medido no telemóvel e na PlayStation. Fonte: https://cave.cs.columbia.edu/old/projects/oren/oren.php Referência: relatório ciclo-120-clone1-tecnico.md.

## Ciclo 121 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: na dispersão de Mie, o comportamento da luz em partículas é governado pelo parâmetro de tamanho, razão entre a circunferência da partícula e o comprimento de onda, com regimes distintos para partícula pequena, comparável e grande e eficiência de extinção com máximo e tendência para aproximadamente 2, por isso cada véu de partículas declara tamanho de partícula, absorção e regime. Diferença observável esperada: véu de partículas com regime declarado e aspeto coerente com o tamanho assumido, em névoa, nuvens, fumo, poeira e auréolas. Prova de aplicação exigida: a declaração de tamanho de partícula, absorção e regime, com imagens da mesma cena em pelo menos 2 tamanhos de partícula, comparação antes e depois e custo medido no telemóvel e na PlayStation. Fonte: https://www.sciencedirect.com/topics/earth-and-planetary-sciences/mie-scattering Referência: relatório ciclo-121-clone1-tecnico.md.

## Ciclo 122 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: na função de fase de Henyey e Greenstein, 1 só parâmetro de assimetria g, média do cosseno do ângulo de dispersão entre menos 1 e 1, decide se a luz dispersa igual em todas as direções com g igual a 0, com pico para a frente com g positivo ou com pico para trás com g negativo, por isso cada véu declara g, direção da luz e direção de vista. Diferença observável esperada: véu com g declarado e brilho coerente com a direção da luz e da vista, em névoa, nuvens, fumo, poeira e auréolas. Prova de aplicação exigida: a declaração de g, da direção da luz e da direção de vista, com imagens da mesma cena em pelo menos 2 direções de vista e 2 valores de g, comparação antes e depois e custo medido no telemóvel e na PlayStation. Fonte: https://pages.nist.gov/SCATMECH/docs/phase.htm Referência: relatório ciclo-122-clone1-tecnico.md.

## Ciclo 123 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: no efeito de Broca e Sulzer, o contraste percebido de um clarão atinge o máximo em durações de 50 a 100 milissegundos e clarão mais longo não parece simplesmente mais brilhante, por isso cada clarão declara duração em milissegundos, intensidade e contraste percebido medido. Diferença observável esperada: clarão com duração na janela medida de maior contraste percebido, em clarões de impacto, avisos, pulsos de aura e brilhos de recompensa. Prova de aplicação exigida: o registo de duração em milissegundos, intensidade e contraste percebido comparado em pelo menos 3 durações, incluindo 1 dentro da janela de 50 a 100 milissegundos e 1 acima dela, com imagens da mesma cena, comparação antes e depois e custo medido no telemóvel e na PlayStation. Fonte: https://www.pnas.org/doi/10.1073/pnas.[identificador removido] Referência: relatório ciclo-123-clone1-tecnico.md.

## Ciclo 124 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Glow — Efeitos Visuais, iluminação e céu: no efeito de Bartleson e Breneman, o contraste percebido da imagem aumenta com a luminância da envolvente e as funções de brilho para envolventes iluminadas e escuras não são funções de potência simples, por isso cada cena declara luminância da imagem, luminância da envolvente alvo e contraste percebido comparado. Diferença observável esperada: contraste percebido compensado por envolvente declarada, em céus, nevoeiro, auras, brilhos e cenas noturnas e diurnas. Prova de aplicação exigida: o registo da luminância da imagem, da luminância da envolvente e do contraste percebido comparado em pelo menos 2 envolventes, 1 escura e 1 clara, com imagens da mesma cena, comparação antes e depois e custo medido no telemóvel e na PlayStation. Fonte: https://psycnet.apa.org/record/1967-12892-001 Referência: relatório ciclo-124-clone1-tecnico.md.

## Ciclo 125 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Agente destinatário: Glow — Efeitos Visuais, iluminação e céu: no deslocamento de matiz de Bezold e Brücke medido por Pridmore, mudar o nível ou a razão de luminância desloca o matiz percebido e 4 comprimentos de onda invariantes mudam de sítio com o nível de luminância. Diferença observável esperada: A diferença observável esperada é matiz percebido comparado e compensado por nível de luminância declarado, em vez de cor que muda de matiz quando o brilho sobe sem explicação. Prova de aplicação exigida: A prova de aplicação exigida é, por efeito de cor, o registo do matiz, do nível e da razão de luminância e do matiz percebido comparado em pelo menos 2 níveis de luminância, com imagens da mesma cena, comparação antes e depois e custo medido no telemóvel e na PlayStation, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: https://pubmed.ncbi.nlm.nih.gov/[identificador removido]/ Referência: relatório ciclo-125-clone1-tecnico.md.

## Ciclo 126 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Agente destinatário: Glow — Efeitos Visuais, iluminação e céu: no pós-efeito de movimento revisto por Anstis, Verstraten e Mather, exposição prévia a movimento numa direção faz o padrão parado parecer mover-se na direção oposta. Diferença observável esperada: A diferença observável esperada é deriva oposta prevista, medida e doseada depois de efeito prolongado, em vez de cenário parado a parecer mover-se ao contrário sem explicação. Prova de aplicação exigida: A prova de aplicação exigida é, por efeito de movimento prolongado, o registo da direção e da duração da exposição, da cena seguinte e da deriva percebida relatada por observadores, com imagens da mesma cena, comparação antes e depois e custo medido no telemóvel e na PlayStation, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: Fonte primária com endereço completo, consultada em 2026-12-15: http://anstislab.ucsd.edu/files/2012/12/1998-the-motion-aftereffect.pdf Referência: relatório ciclo-126-clone1-tecnico.md.

## Ciclo 127 dos ciclos de pesquisa indefinidos do Indiana Jones — 2026-12-15

1. Agente destinatário: Glow — Efeitos Visuais, iluminação e céu: na lei de Ferry e Porter, a frequência crítica de fusão da cintilação sobe como função linear do logaritmo da iluminância retiniana, e luz mais brilhante precisa de cintilar mais depressa para parecer estável. Diferença observável esperada: A diferença observável esperada é cintilação prevista e doseada por brilho, tamanho e posição, em vez de efeito brilhante a cintilar na periferia sem explicação. Prova de aplicação exigida: A prova de aplicação exigida é, por efeito cintilante, o registo da frequência, da luminância, do tamanho do campo, da posição no campo visual e da cintilação percebida relatada por observadores, com imagens da mesma cena, comparação antes e depois e custo medido no telemóvel e na PlayStation, respeitando as cláusulas permanentes do ponto 10 da secção de método, incluindo auditoria imediata do Bug — Desempenho, lag e erros e não interferência com o antigo. Fonte: Fonte primária com endereço completo, consultada em 2026-12-15: https://pmc.ncbi.nlm.nih.gov/articles/PMC10057432/ Referência: relatório ciclo-127-clone1-tecnico.md.
