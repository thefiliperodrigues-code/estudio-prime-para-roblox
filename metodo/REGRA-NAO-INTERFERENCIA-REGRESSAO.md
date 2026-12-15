# Regra permanente: o novo não interfere com o antigo

Data: 2026-12-14. Ordem expressa do o diretor, transmitida integralmente:

> «Imagine tudo que vocês estão a fazer cada mudança está a criar erros novos isso gera uma regra que não havia metes o novo não tocas no velho ou seja tudo o que entra novo não pode interferir com o antigo o jogo está a passar pelo pelo bug antes pela vistoria do bug auditoria, desculpa antes de ser publicado..»

## Âmbito

1. Aplica-se ao Kurama — Gerente e coordenador, aos 17 agentes principais e a todos os clones, nos 3 jogos e em qualquer alteração destinada a um jogo.
2. Vale para funcionalidade nova, correção, melhoria visual, interface, movimento, lógica, bots, som, modelos, decoração, loja, imagens, efeitos e publicação.
3. Só o o diretor altera ou remove esta regra. Urgência, rapidez, tamanho pequeno da alteração ou confiança do autor nunca dispensam a prova.

## Princípio obrigatório

1. **Mete-se o novo sem tocar no velho.** O comportamento antigo aprovado continua igual, salvo a alteração exata ordenada pelo o diretor e declarada no âmbito fechado.
2. Uma correção só pode mudar o ponto partido e as ligações estritamente necessárias a esse ponto. Não pode aproveitar a oportunidade para refazer sistemas vizinhos, mudar valores aprovados, trocar donos de estado, esconder efeitos aprovados ou alterar superfícies não pedidas.
3. Funcionalidade nova entra, sempre que tecnicamente possível, em script, módulo ou camada nova, separada e apagável. Se tiver de tocar num ficheiro antigo, cada linha tocada é enumerada, justificada e protegida por invariantes do comportamento anterior.
4. O novo não pode roubar foco, cursor, entrada do comando, câmara, nascimento, velocidade, salto, estado da ronda, visibilidade da interface, som, música, dados guardados, preços, produtos, imagens aprovadas ou desempenho do antigo.
5. O novo não pode criar segundo dono do mesmo estado, segundo ciclo a lutar pelo mesmo valor, evento tardio sem geração, janela que tape controlos, camada duplicada, sistema escondido que volte, nem dependência circular entre áreas.
6. Se o novo falhar, tem de falhar isolado: o jogo antigo continua a entrar, a jogar, a sair, a terminar rondas e a guardar progresso. Falha do novo que derrube o antigo é regressão bloqueante.

## Antes de construir

1. Registar a **base publicada exata** sobre a qual a candidata nasce. Candidata sobre base antiga, ou base que avançou sem reaplicação e nova auditoria, fica BLOQUEADO.
2. Fechar o **âmbito**: ordem integral, ficheiros e linhas permitidos, comportamento que muda, comportamento que fica exatamente igual e áreas proibidas.
3. Enumerar as **invariantes antigas acopladas** que a alteração pode tocar direta ou indiretamente. No mínimo, verificar entrada e lobby, movimento e corpo, interface e foco, ronda e fim de ronda, saída e regresso, dados e perfil, compras quando existirem, som quando existir e desempenho.
4. Declarar o **isolamento**: script ou camada separada quando possível, dono único de cada estado, geração ou token para eventos tardios, limites de ciclos e consultas, limpeza ao fechar ou sair e caminho de remoção sem perder progresso.
5. Preparar a comparação antes/depois e a lista de regressões procuradas antes de guardar a candidata. Descobrir o âmbito depois de construir não cumpre a regra.

## Prova obrigatória antes da auditoria

1. Cada frente entrega relatório no modelo `MODELO-NAO-INTERFERENCIA.md`, validado por `verificacao-regras/validar_nao_interferencia.py`.
2. O relatório declara base publicada, ficheiros alterados, invariantes antigas, comparação antes/depois, regressões procuradas, isolamento, prova e decisão do autor.
3. A verificação cumulativa corre **2 vezes** contra a guardada exata, com **0 falhas** e **0 interferências**. Provas antigas não podem ser apagadas para fazer a candidata passar; adaptação de prova antiga tem de ser declarada e justificada pela ordem do o diretor.
4. Existência de código não é prova. Cada invariante acoplada prova-se junta: botão visível, selecionável, clicável e com efeito; saída pedida, recebida, teleportada e confirmada no lobby; ronda terminada, pódio mostrado e regresso concluído; compra mostrada, janela oficial aberta e recibo aplicado 1 só vez.
5. Em trabalho visual, a prova inclui referência, antes e depois comparáveis e coordenadas do código ou de runtime quando aplicável, conforme a regra do conhecimento aplicado.
6. O desempenho tem orçamento escrito: ciclos novos, emissores, consultas espaciais, luzes, peças e escritas em dados guardados têm limite numérico. Sem orçamento ou acima do orçamento, fica BLOQUEADO.

## Auditoria do Bug — Desempenho, lag e erros

1. Nenhuma candidata é guardada para publicar nem publicada sem vistoria e auditoria prévia do Bug — Desempenho, lag e erros sobre a guardada exata.
2. A não interferência é uma porta obrigatória dentro das 4 portas existentes: diferença e âmbito na porta 1, invariantes antigas executadas 2 vezes na porta 2, corpo e nascimentos na porta 3 e dados, etiqueta e desempenho na porta 4.
3. O Bug — Desempenho, lag e erros bloqueia quando faltar base exata, âmbito fechado, invariante antiga, comparação antes/depois, regressão procurada, isolamento, orçamento, corrida repetida ou prova acoplada.
4. O Bug — Desempenho, lag e erros bloqueia quando o novo tocar no antigo fora da ordem, quando uma aprovação anterior for apagada, escondida ou enfraquecida, quando uma prova antiga for removida sem declaração ou quando a correção criar erro novo em área vizinha.
5. A auditoria final contém o marcador exato `REGRESSAO_VERIFICACAO base=<número> invariantes=<número> corridas=2 falhas=0 interferencias=0`. Sem marcador conforme, o portão de regras bloqueia a publicação.
6. Depois de qualquer correção, guarda-se candidata nova e repetem-se as 4 portas completas. Não existe auditoria parcial só da parte corrigida, porque a correção pode partir outra coisa.
7. O Bug — Desempenho, lag e erros deteta, explica causa, mecanismo e impacto e ensina; o agente dono da área corrige; o Bug — Desempenho, lag e erros verifica a candidata nova. Quem audita não corrige o código auditado.

## Limite honesto

1. O validador prova presença, contagens e coerência mínima do relatório; não prova sozinho jogabilidade nem substitui a auditoria independente.
2. A auditoria reduz regressões antes de publicar, mas comportamentos de cliente real, comando, telemóvel e PlayStation só ficam provados no teste ao vivo do o diretor.
3. Se uma regressão escapar e o o diretor não conseguir entrar ou usar o jogo de todo, aplica-se a regra de reposição da versão anterior funcional. Se conseguir entrar e usar várias coisas, emendam-se apenas os pontos partidos, sem tocar no resto.
