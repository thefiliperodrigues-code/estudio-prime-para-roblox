# Guia prático: criar, publicar, audiência, maturidade e servidor

## 1. Criar a experiência certa

1. Entra no Creator Hub com a conta dona do jogo.
2. Cria uma experiência nova nessa conta; uma chave API não cria experiência nem dá acesso aos jogos de outra conta.
3. Regista internamente, fora de repositórios públicos, o Universe ID e o Place ID do lugar inicial.
4. Confirma que o lugar inicial é o lugar que o botão Jogar abre.

## 2. Guardar não é publicar

1. **Saved** guarda uma versão.
2. **Published** coloca uma versão como a versão jogável publicada.
3. Depois de publicar, confirma o número da versão publicada e testa em servidor novo; servidores antigos não recebem a versão nova.
4. Nunca construas uma correção sobre uma cópia antiga que apague correções já publicadas.

## 3. Audiência e maturidade

1. No Creator Hub, abre a experiência e confirma a audiência: privada/teste só deixa entrar pessoas autorizadas; pública abre a quem cumprir idade e região.
2. Completa o questionário de maturidade com respostas verdadeiras; a classificação decide que idades podem entrar.
3. Se a classificação ficar acima da idade do jogador, ele pode ficar bloqueado mesmo sendo o criador noutra conta ou noutro dispositivo.
4. Não mudes respostas de maturidade só para desbloquear; corrige o conteúdo ou a audiência conforme o jogo real.

## 4. «Aguardando servidor disponível / tentando novamente»

Verifica por esta ordem:

1. Outros jogos entram na mesma conta e rede? Se não, trata rede, aplicação e estado da Roblox antes do jogo.
2. A experiência está pública ou a conta que tenta entrar tem acesso de teste?
3. A maturidade permite a idade dessa conta?
4. O lugar inicial tem versão **Published**, não apenas **Saved**?
5. O tamanho máximo do servidor é maior que 0 e adequado ao jogo?
6. A plataforma/dispositivo está permitido nas definições da experiência?
7. Há moderação, revisão ou indisponibilidade registada no Creator Hub?
8. Fecha servidores antigos, publica a versão final e entra num servidor novo.
9. Se continuar, regista hora, conta sem expor dados, dispositivo, mensagem exata, versão publicada, audiência e maturidade; sem isto, não adivinhes controlo parental.

## 5. Método antes de publicar

1. Declara base publicada, âmbito fechado e invariantes que não podem regredir.
2. Compila todas as fontes Luau alteradas e procura limites de locais e erros de arranque.
3. Audita diff, segredos, imagens/modelos sem aprovação e regressões.
4. Guarda, verifica a versão guardada exata 2 vezes e só depois publica.
5. Reporta o que foi provado por código e o que continua por provar ao vivo.
