# roblox-performance (adaptada)

Origem: `EL4CTEO/roblox-skills` — `roblox-performance` (MIT) +
`nonlooped/roblox-suite` — `roblox-testing` (MIT, MicroProfiler/Script
Profiler) + `gamedev-skills/awesome-gamedev-agent-skills` —
`performance-optimization` (Apache-2.0) + `MatrixFounder/Agentic-development`
— crítico de performance VDD (Apache-2.0). Adaptação própria.

## Regras

- Cada versão tem uma baseline: `perf-baseline-vNN.json` (FPS médio/p99,
  arranque, nº de instâncias, memória, tempo de um percurso fixo).
- **Regressão >10% vs. baseline bloqueia a publicação.** O
  critico-performance corre em paralelo com o verificador.
- Medir **p99 de frame-time**, não médias (60 fps = 16,67 ms/frame;
  30 fps = 33,33 ms). Médias escondem picos.
- Orçamento no telemóvel: declarar sempre o nº de parts e o trabalho por
  frame; preferir pool reutilizável a criar/destruir parts.
- Ferramentas: MicroProfiler, Script Profiler, Scene Analysis — correm na
  VM / via Open Cloud; o FPS real no telefone só o o diretor mede a jogar.

## O que a v19 ensinou

O jogo ficou mais lento entre versões sem ninguém medir — porque não havia
baseline. A baseline da v19 (`perf-baseline-v19.json`) é o ponto de partida:
os valores ao vivo estão marcados "por_medir" até o o diretor os medir.
