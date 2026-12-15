# platformer-game-feel (adaptada)

Origem: `gamedev-skills/awesome-gamedev-agent-skills` — `platformer`,
`game-feel`, `input-systems` (Apache-2.0). Adaptação própria para o
Muse Game Studio (Roblox/Luau, telefone + PlayStation).

## Regras de feel (alvos da v19, a confirmar ao vivo)

- Aceleração suave 0,2–0,35 s — mas o arranque tem de parecer RÁPIDO
  (a v19 foi reportada como "câmara lenta": se o arranque parecer lento,
  o feel falhou, mesmo com a velocidade certa).
- Jump buffer 0,1–0,15 s + coyote time 0,08–0,12 s.
- FOV kick +6–10° por estado (não por temporizadores soltos); aterragem
  com mergulho de FOV conforme o impacto.
- Passos por distância, não por tempo; vento/poeira por estado.
- Wall jump: JumpRequest só em Freefall, raycast ~3 studs à frente,
  longeDaParede*35 + (0,50,0), cooldown 0,35 s, perdão 0,15 s.
  Referência platformer (Celeste, MIT): coyote time 0,1 s, jump buffer
  0,1–0,15 s, altura total 3,5 tiles, tempo até ao apex 0,35 s, airtime
  0,6–0,7 s, tap hop 30% do salto, gravidade de queda 1,8× a de subida,
  velocidade terminal 18–25 tiles/s, aceleração no chão 0,05–0,1 s,
  controlo no ar 0,65×, wall-jump steering lock 0,15 s. Contar janelas de
  graça em **ticks inteiros** (um countdown float perde um tick a certas
  taxas); consumir coyote + buffer ao saltar; corte de altura ao largar
  o botão (0,4–0,6); gravidade por estado.
- Tiers de juice (game-feel): small (trauma 0,10–0,20, sem hit-stop, 0–4
  partículas — footstep, moeda), medium (trauma 0,30–0,50, hit-stop
  0,04–0,06 s, 6–12 partículas, flash — hit normal, aterragem, pickup),
  large (trauma 0,70–1,00, hit-stop 0,10–0,15 s, 20–40 partículas, flash,
  zoom — crit, morte). Shake por trauma a decair (`shake = trauma²`);
  hit-stop sobrevive a hits sobrepostos (só a chamada mais recente
  restaura o tempo); squash & stretch com overshoot e volta exata ao
  repouso. Flashes >3/segundo violam WCAG 2.3.1 — opção reduce-flashing.
  No Roblox não há time scale — aproximar hit-stop com congelamento curto
  de input / tween de câmara.
- Deslize + landing roll num só sistema (boost +9 a +22 ao rolar antes
  de aterrar; aterragem dura sem rolar).
- Input: ações nomeadas, deadzones, buffer de pressões; controlos
  PlayStation (X saltar, □ IMPULSO, ○ DESLIZAR, △ CORRER, L1 Escudo,
  R1 Congelar, START SAIR) + safe areas na TV.

## Beleza

Game-feel inclui squash & stretch, screen shake por trauma e hit-stop —
usar com moderação no telemóvel (custo de performance). A beleza do jogo
vem também da iluminação/materiais/cores por mapa — ver a pesquisa de
beleza em `aplicacao.md` (secção das pesquisas paralelas).
