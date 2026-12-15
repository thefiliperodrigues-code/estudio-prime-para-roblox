# roblox-animation (adaptada)

Origem: `EL4CTEO/roblox-skills` — `roblox-characters-animation` (MIT,
https://github.com/EL4CTEO/roblox-skills) + `nonlooped/roblox-suite` —
`roblox-animation` (MIT) + `gamedev-skills/awesome-gamedev-agent-skills` —
`platformer` (Apache-2.0). Adaptação própria para o Muse Game Studio.

## Regras que o Tag já provou (não voltar a errar)

- O Roblox só deixa tocar animações **do próprio criador do jogo ou do
  próprio Roblox**. Verificar SEMPRE o dono de cada Animation ID por API
  antes de usar. A [identificador removido] NÃO toca (outro criador, userId 1958434).
- O **Animator reescreve os Motor6D a cada frame**: parar as tracks
  (`GetPlayingAnimationTracks()` + `track:Stop(0)`) ao começar a pose e
  **reaplicar a pose a cada Heartbeat**. Sem isto, a pose é apagada.
- R15 **não tem "Torso"** (UpperTorso/LowerTorso). Juntas do deslize/mortal:
  Waist, LeftHip, RightHip no **LowerTorso**; joelhos nas UpperLegs.
- Mortal para a frente: yaw é `select(1, CFrame:ToEulerAnglesYXZ())`;
  ângulo **negativo** = para a frente; a rotação manual faz-se sempre.
- **NUNCA `Humanoid.Sit = true`** no deslize. Com rig R15 novo, as juntas
  podem ser `AnimationConstraint` (C0/C1 read-only) — procurar pelo nome e
  aceitar os dois tipos.
- Carregar tracks via `Animator:LoadAnimation` (`Humanoid:LoadAnimation`
  está deprecated); prioridades `Core < Idle < Movement < Action <
  Action2-4`; markers via `GetMarkerReachedSignal` (não `KeyframeReached`);
  carregar cada Animation uma vez por Animator e reutilizar o track;
  pré-carregar e reutilizar tracks; parar tracks e desligar sinais quando
  o rig é removido. Decidir onde toca: cliente para o próprio personagem
  (replica), servidor para NPCs; validar efeitos de gameplay no servidor
  (markers do cliente não provam um hit). Combinar: marker de animação →
  som + partícula no pé; marker de ataque → hitbox + flash.
- Quando não há animação que toque, faz-se o movimento com Motor6D/CFrame
  (procedural) — não se continua à procura de uma animação que não existe.
- Carregar tracks via `Animator:LoadAnimation` (`Humanoid:LoadAnimation`
  está deprecated); prioridades `Core < Idle < Movement < Action <
  Action2-4`; markers via `GetMarkerReachedSignal` (não `KeyframeReached`);
  carregar cada Animation uma vez por Animator e reutilizar o track;
  pré-carregar e reutilizar tracks; parar tracks e desligar sinais quando
  o rig é removido. Decidir onde toca: cliente para o próprio personagem
  (replica), servidor para NPCs; validar efeitos de gameplay no servidor
  (markers do cliente não provam um hit). Combinar: marker de animação →
  som + partícula no pé; marker de ataque → hitbox + flash.
- TweenService só para partes anchored ou UI (no servidor replica e
  engasga — tween visual no cliente). IKControl para procedural (mão a
  alcançar, cabeça a seguir, pés no terreno).

## Antes de codificar uma mecânica de movimento

Ler esta skill + `platformer-game-feel` (coyote time, jump buffer, wall
jump) e escrever o contrato observável primeiro: o que se vê no ecrã,
em que tempo, com que prova (foto/vídeo do o diretor).
