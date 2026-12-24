# Aula 4: Repetição com for e while

Resolução dos exercícios da aula de Algoritmos e Programação.

Para compilar: `gcc arquivo.c -o programa`

## Exercício 1: Divisíveis por 4

**Enunciado**

Faça um programa em C que apresente todos os números inteiros positivos divisíveis por quatro que sejam menores que 200.

**Resposta**

Começo no 4 e ando de 4 em 4.

```c
#include <stdio.h>

int main()
{
    int i;

    for (i = 4; i < 200; i += 4)
        printf("%d ", i);
    printf("\n");
    return 0;
}
```

**Teste:** mostra 4, 8, 12, ... até 196

## Exercício 2: Soma e produto

**Enunciado**

Faça um programa em C que leia 15 números inteiros, calcule a soma dos 12 primeiros e o produto dos 8 últimos.

**Resposta**

Os 8 últimos são do 8º ao 15º número. Usei `double` no produto para não estourar o `int`.

```c
#include <stdio.h>

int main()
{
    int i, n, soma = 0;
    double produto = 1;

    for (i = 1; i <= 15; i++) {
        printf("Numero %d: ", i);
        scanf("%d", &n);

        if (i <= 12)
            soma += n;
        if (i >= 8)
            produto *= n;
    }

    printf("\nSoma dos 12 primeiros: %d\n", soma);
    printf("Produto dos 8 ultimos: %.0f\n", produto);
    return 0;
}
```

**Teste:** `1` sete vezes e `2` oito vezes → soma 17, produto 256

## Exercício 3: Fatorial

**Enunciado**

Faça um programa em C para calcular o fatorial de um número inteiro N fornecido pelo usuário. O fatorial de N, representado por N! é dado por: N!=N*(N-1)*(N-2)*...*1, para N > 0, e N!=1 para N=0.

Exemplo: Se N=5, 5! = 5*4*3*2*1 = 120

**Resposta**

Limitei a 20, porque acima disso o resultado não cabe nem em `unsigned long long`.

```c
#include <stdio.h>

int main()
{
    int n, i;
    unsigned long long fat = 1;

    printf("Digite N: ");
    scanf("%d", &n);

    if (n < 0 || n > 20) {
        printf("Digite um valor de 0 a 20\n");
        return 1;
    }

    for (i = 2; i <= n; i++)
        fat *= i;

    printf("%d! = %llu\n", n, fat);
    return 0;
}
```

**Teste:** `5` → 5! = 120

## Exercício 4: Média de vários alunos

**Enunciado**

Calcular a média entre duas notas lidas para uma quantidade indeterminada de alunos, enquanto o usuário desejar continuar.

**Resposta**

Usei `do/while`, pois há pelo menos um aluno.

```c
#include <stdio.h>

int main()
{
    float n1, n2;
    char continuar;

    do {
        printf("Duas notas: ");
        scanf("%f %f", &n1, &n2);
        printf("Media: %.2f\n", (n1 + n2) / 2);

        printf("Continuar? (s/n): ");
        scanf(" %c", &continuar);
    } while (continuar == 's' || continuar == 'S');
    return 0;
}
```

**Teste:** `7 9`, `s`, `5 6`, `n` → médias 8.00 e 5.50

## Exercício 5: Média com código do aluno

**Enunciado**

Refaça o programa anterior para que ele leia, além das notas, o código do aluno. O programa pára quando o código do último aluno for 234.

**Resposta**

O aluno 234 também tem a média calculada, por isso o teste fica no final.

```c
#include <stdio.h>

int main()
{
    int codigo;
    float n1, n2;

    do {
        printf("Codigo do aluno: ");
        if (scanf("%d", &codigo) != 1)
            break;
        printf("Duas notas: ");
        scanf("%f %f", &n1, &n2);
        printf("Aluno %d - media: %.2f\n", codigo, (n1 + n2) / 2);
    } while (codigo != 234);
    return 0;
}
```

**Teste:** código `10` notas `8 8`, código `234` notas `6 7` → médias 8.00 e 6.50, e encerra

## Exercício 6: Versão com for

**Enunciado**

Se quiséssemos usar FOR, teríamos que saber a princípio para quantos alunos a média deverá ser calculada. Refaçam o programa para que ele se comporte desta forma.

**Resposta**

Primeiro pergunto a quantidade de alunos.

```c
#include <stdio.h>

int main()
{
    int quantidade, i, codigo;
    float n1, n2;

    printf("Quantos alunos? ");
    scanf("%d", &quantidade);

    for (i = 1; i <= quantidade; i++) {
        printf("Codigo do aluno: ");
        scanf("%d", &codigo);
        printf("Duas notas: ");
        scanf("%f %f", &n1, &n2);
        printf("Aluno %d - media: %.2f\n", codigo, (n1 + n2) / 2);
    }
    return 0;
}
```

**Teste:** `1` aluno, código `55`, notas `9 10` → média 9.50
