# Relatório de não interferência e regressão

Base publicada: <número>
Ficheiros alterados: <número>
Invariantes verificadas: <número>
Corridas: 2
Falhas: 0
Interferências: 0

## Âmbito fechado

1. Ordem integral e comportamento exato que muda.
2. Comportamento antigo que fica exatamente igual.
3. Áreas, ficheiros e valores proibidos de tocar.

## Ficheiros alterados

1. Caminho exato do ficheiro e razão da alteração.

## Invariantes antigas

1. Entrada, nascimento e lobby continuam a funcionar com prova acoplada.
2. Movimento, corpo, velocidade e salto continuam nos valores aprovados.
3. Interface, foco, cursor e controlos continuam selecionáveis e sem janelas a tapar.
4. Ronda, fim de ronda, pódio, saída e regresso ao lobby concluem sem eventos tardios.
5. Dados guardados, perfil, compras, som e desempenho ficam dentro do orçamento escrito.

## Comparação antes depois

1. Antes: comportamento medido na base publicada exata.
2. Depois: comportamento medido na guardada exata.
3. Diferença permitida: apenas a alteração ordenada pelo o diretor.

## Regressões procuradas

1. Entrada e lobby: resultado medido.
2. Movimento e corpo: resultado medido.
3. Interface e foco: resultado medido.
4. Ronda, saída e fim: resultado medido.
5. Dados, perfil e desempenho: resultado medido.

## Isolamento

1. Script, módulo ou camada separada e apagável, ou justificação linha a linha do toque em ficheiro antigo.
2. Dono único de cada estado, geração para eventos tardios e limpeza ao fechar, sair ou terminar.
3. Falha do novo não derruba entrada, jogo, saída, fim de ronda nem progresso antigo.

## Prova

1. Verificação cumulativa corrida 1 contra a guardada exata, com contagens.
2. Verificação cumulativa corrida 2 contra a guardada exata, com contagens.
3. Provas antigas preservadas, adaptações declaradas e orçamento de desempenho medido.

## Decisão

1. Autor rejeitou ou refez qualquer versão com interferência e declara APROVADO apenas com falhas 0 e interferências 0.
