# creator-store-security-audit (adaptada)

Origem: `AshExplained/roblox-skills` — `roblox-creator-store-security-audit`
(MIT, https://github.com/AshExplained/roblox-skills) +
`PROROBLOX43/roblox-devkit-ai` — Luau safety hook (MIT).
Adaptação própria para o Muse Game Studio. É a regra do o diretor,
formalizada como gate obrigatório pré-publicação.

## Gate obrigatório antes de usar um modelo da Creator Store / Toolbox

1. **Ler o Source de TODOS os scripts do modelo primeiro.**
2. Classificar cada script: `vírus` / `útil` / `inerte`.
3. Padrões maus (vírus/backdoor): `require(` com número, `loadstring`,
   `getfenv`/`setfenv`, `HttpService`, `PromptPurchase`,
   `TeleportService`, `MarketplaceService`, `DataStoreService`,
   `UserId ==`, `gethui`, `string.char`.
4. Se for mau, apaga-se. Se for funcionamento útil (ex.: condução
   A-Chassis dos carros, dia/noite do McDonald's), lê-se e regista-se —
   e só se apaga depois de lido.
5. **Nunca apagar scripts às cegas**: um script apagado pode ser o
   funcionamento de alguma coisa (ex.: a leaderboard).
6. Inventário modelo a modelo no relatório de cada versão.
7. Mostrar sempre uma imagem/descrição de cada modelo novo ao o diretor
   para ele aprovar antes de o pôr no jogo.
8. Vereditos por modelo: `Safe to keep visual content only` / `Safe with
   reviewed scripts` / `Quarantine` / `Reject/remove`. Registo: nome, ID,
   criador, caminho e resultado. Red flags extra: código ofuscado;
   fetch/execução de módulos externos por asset ID; remotes desconhecidos,
   painéis admin, backdoors, GUIs escondidas; nomes tipo `AntiLag`,
   `MainModule`, `Loader`, `Handler`, `HDAdmin`, `Free`, `Fix`; DataStore/
   compras/teleport num asset decorativo; código que se reparenta/clona
   ou destrói objetos de auditoria.
9. **Idade do repo:** AshExplained parado desde 2026-07-01 (6 commits, sem
   updates; README anuncia "40 skills", o clone tem 39 pastas) — validar
   as regras contra a EL4CTEO (mais recente) quando divergirem.

## Regra "só modelos"

"Tenta não usar nada que não seja um modelo; se a gente precisa de alguma
coisa, vai-se buscar um modelo grátis e põe-se no jogo" (o diretor,
2026-12-10). Aplica-se a todos os mapas existentes e futuros. Remover
construções a fingir — quadrados, cilindros/bolas-pedras, coisas aleatórias.
