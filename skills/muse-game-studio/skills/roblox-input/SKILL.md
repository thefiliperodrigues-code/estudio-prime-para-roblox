# roblox-input (adaptada)

Origem: `EL4CTEO/roblox-skills` — `roblox-input` (MIT,
https://github.com/EL4CTEO/roblox-skills). Adaptação própria para o
Muse Game Studio. Verificado no clone a 2026-12-10.

## Regras

- **Input Action System** é o recomendado para controlos novos
  (`InputContext → InputAction → InputBinding`, contextos com prioridade,
  botões on-screen). `UserInputService` para input raw;
  `ContextActionService` é legacy.
- Todo o input é client-side; enviar a *intenção* ao servidor via remote
  e o servidor valida. Sempre respeitar `gameProcessedEvent` (senão
  disparam habilidades ao escrever no chat).
- `PreferredInput` reflete o que o jogador usa (telemóvel + gamepad
  Bluetooth → `Gamepad`); não usar só `TouchEnabled`.
- Gamepad: dead zone ~0,15; haptics via `HapticService`.
- Teclas reservadas que não se podem sobrepor: Esc, F9, F11, F12, `/`
  (chat), Tab.
- Câmaras custom em `BindToRenderStep` (não Heartbeat), suavizar com
  `Lerp` exponencial.

## Checklist cross-platform (Tag)

Cada ação com bindings de teclado, gamepad **e** touch; prompts atualizam
com `PreferredInput`; nada de hover-only. O Device Simulator e o
Controller Emulator exigem Studio de computador — **NÃO VIÁVEIS**; sem
eles, testa o o diretor na PlayStation. Controlos PlayStation do Tag: X saltar/double jump,
□ IMPULSO, ○ DESLIZAR, △ CORRER, L1 Escudo, R1 Congelar, START SAIR.
