# Atividade Avaliativa - Calcular Média da Turma

## Problema do algoritmo original

O algoritmo original realizava a leitura das notas individualmente, utilizando uma variável para cada aluno. Essa abordagem funciona para uma quantidade fixa de alunos, mas apresenta problemas de escalabilidade.

Por exemplo, se a turma tivesse 100 alunos em vez de 5, seria necessário criar 100 variáveis e repetir os comandos de leitura para cada nota. Isso deixaria o código muito extenso, repetitivo e difícil de manter.

## Solução implementada

Para resolver esse problema, foi utilizada uma estrutura de repetição `PARA...FAÇA`, que permite executar a leitura das notas de maneira automática, de acordo com a quantidade de alunos informada pelo usuário.

O algoritmo funciona da seguinte maneira:

```visualg
algoritmo "CalculaMediaTurma"

var numeroDeAlunos, i: inteiro
    notaAluno, somaNotas, mediaDaTurma: real

inicio
  somaNotas <- 0

  repita
    escreval("Quantos alunos tem a turma?" )
    leia(numeroDeAlunos)
    se numeroDeAlunos <= 0 entao
      escreval("A quantidade de alunos deve ser maior que zero.")
    fimse
    ate numeroDeAlunos > 0

    para i de 1 ate numeroDeAlunos faca
      escreval("Digite a nota do aluno:", i, ": ")
      escreval(notaAluno)
      somaNotas <- somaNotas + notaAluno
    fimpara

    mediaDaTurma <- somaNotas / numeroDeAlunos

    escreval("A média da turma é: ", mediaDaTurma)
fimalgoritmo


```
## Resultado

Com essa implementação, o algoritmo não fica limitado a uma quantidade fixa de alunos. É possível calcular a média de turmas com 5, 100 ou até mesmo mais alunos, sem precisar modificar a estrutura do código.

Dessa forma, o uso de estruturas de repetição torna o algoritmo mais organizado, flexível e fácil de manter.
