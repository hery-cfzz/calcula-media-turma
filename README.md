# Atividade Avaliativa - Calcular Média da Turma

## Problema do algoritmo original

O algoritmo original realizava a leitura das notas individualmente, utilizando uma variável para cada aluno. Essa abordagem funciona para uma quantidade fixa de alunos, mas apresenta problemas de escalabilidade.

Por exemplo, se a turma tivesse 100 alunos em vez de 5, seria necessário criar 100 variáveis e repetir os comandos de leitura para cada nota. Isso deixaria o código muito extenso, repetitivo e difícil de manter.

## Solução implementada

Para resolver esse problema, foi utilizada uma estrutura de repetição `PARA...FAÇA`, que permite executar a leitura das notas de maneira automática, de acordo com a quantidade de alunos informada pelo usuário.

O algoritmo funciona da seguinte maneira:

1. Inicializa a variável `somaNotas` com zero.
2. Solicita a quantidade de alunos da turma.
3. Utiliza a estrutura `REPITA...ATÉ` para garantir que a quantidade informada seja maior que zero.
4. Utiliza a estrutura `PARA...FAÇA` para percorrer a quantidade de alunos, solicitando e armazenando temporariamente cada nota.
5. Adiciona cada nota à variável `somaNotas`.
6. Ao terminar a repetição, calcula a média dividindo a soma das notas pela quantidade de alunos.
7. Exibe o resultado na tela.

## Resultado

Com essa implementação, o algoritmo não fica limitado a uma quantidade fixa de alunos. É possível calcular a média de turmas com 5, 100 ou até mesmo mais alunos, sem precisar modificar a estrutura do código.

Dessa forma, o uso de estruturas de repetição torna o algoritmo mais organizado, flexível e fácil de manter.
