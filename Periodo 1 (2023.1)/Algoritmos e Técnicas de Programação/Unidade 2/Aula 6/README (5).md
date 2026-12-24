# Aula 6: Matrizes e funções

Resolução dos exercícios da aula de Algoritmos e Programação.

Para compilar: `gcc arquivo.c -o programa`

## Exercício 1: Soma de matrizes

**Enunciado**

Faça um programa que leia duas matrizes de números inteiros (4x6) e calcule uma terceira matriz C, de mesma dimensão, sendo formada pela soma dos elementos da matriz A com os elementos da matriz B. Apresentar os elementos da matriz C.

**Resposta**

Dois `for`: um para as linhas e outro para as colunas.

```c
#include <stdio.h>

int main()
{
    int a[4][6], b[4][6], c[4][6], i, j;

    printf("24 elementos de A: ");
    for (i = 0; i < 4; i++)
        for (j = 0; j < 6; j++)
            scanf("%d", &a[i][j]);

    printf("24 elementos de B: ");
    for (i = 0; i < 4; i++)
        for (j = 0; j < 6; j++)
            scanf("%d", &b[i][j]);

    printf("\nMatriz C:\n");
    for (i = 0; i < 4; i++) {
        for (j = 0; j < 6; j++) {
            c[i][j] = a[i][j] + b[i][j];
            printf("%5d", c[i][j]);
        }
        printf("\n");
    }
    return 0;
}
```

**Teste:** A só com `1` e B só com `2` → C só com 3

## Exercício 2: Dois vetores viram matriz

**Enunciado**

Faça um programa que leia dois vetores VET1 e VET2 com sete elementos cada e gere e imprima uma matriz MAT1. A primeira coluna de MAT1 deve ser gerada com os elementos do vetor VET1 e a segunda coluna com os elementos de VET2.

**Resposta**

A matriz é 7x2.

```c
#include <stdio.h>

int main()
{
    int vet1[7], vet2[7], mat1[7][2], i;

    printf("7 elementos de VET1: ");
    for (i = 0; i < 7; i++)
        scanf("%d", &vet1[i]);
    printf("7 elementos de VET2: ");
    for (i = 0; i < 7; i++)
        scanf("%d", &vet2[i]);

    printf("\nMAT1:\n");
    for (i = 0; i < 7; i++) {
        mat1[i][0] = vet1[i];
        mat1[i][1] = vet2[i];
        printf("%5d%5d\n", mat1[i][0], mat1[i][1]);
    }
    return 0;
}
```

**Teste:** VET1 = `1..7`, VET2 = `10..70` → linhas de `1 10` até `7 70`

## Exercício 3: Diagonal principal

**Enunciado**

Escrever um programa em C que leia uma matriz quadrada 5x5 e imprima a sua diagonal principal.

**Resposta**

Na diagonal principal a linha é igual à coluna.

```c
#include <stdio.h>

int main()
{
    int m[5][5], i, j;

    printf("25 elementos: ");
    for (i = 0; i < 5; i++)
        for (j = 0; j < 5; j++)
            scanf("%d", &m[i][j]);

    printf("Diagonal: ");
    for (i = 0; i < 5; i++)
        printf("%d ", m[i][i]);
    printf("\n");
    return 0;
}
```

**Teste:** valores `1` a `25` → 1 7 13 19 25

## Exercício 4: Transposta

**Enunciado**

Escrever um programa em C que leia uma matriz quadrada 4x4, calcule e imprima a sua transposta.

**Resposta**

Na transposta, o que era linha vira coluna.

```c
#include <stdio.h>

int main()
{
    int m[4][4], t[4][4], i, j;

    printf("16 elementos: ");
    for (i = 0; i < 4; i++)
        for (j = 0; j < 4; j++)
            scanf("%d", &m[i][j]);

    printf("\nTransposta:\n");
    for (i = 0; i < 4; i++) {
        for (j = 0; j < 4; j++) {
            t[i][j] = m[j][i];
            printf("%5d", t[i][j]);
        }
        printf("\n");
    }
    return 0;
}
```

**Teste:** valores `1` a `16` → primeira linha 1 5 9 13

## Exercício 5: Função calculadora

**Enunciado**

Construa uma função que receba dois valores float e um operador (‘+’, ‘-‘, ‘/’, ‘*’). A função deve devolver o resultado da operação realizada com o operador fornecido. Caso o operador fornecido não seja um dos acima, o resultado fornecido pela função deve ser zero.

**Resposta**

Também devolvo zero na divisão por zero.

```c
#include <stdio.h>

float calcular(float a, float b, char op)
{
    switch (op) {
        case '+': return a + b;
        case '-': return a - b;
        case '*': return a * b;
        case '/': return b != 0 ? a / b : 0;
        default:  return 0;
    }
}

int main()
{
    float x, y;
    char op;

    printf("Dois valores: ");
    scanf("%f %f", &x, &y);
    printf("Operador (+ - * /): ");
    scanf(" %c", &op);

    printf("Resultado: %.2f\n", calcular(x, y, op));
    return 0;
}
```

**Teste:** `6 3` e `*` → Resultado: 18.00

## Exercício 6: Função conceito

**Enunciado**

Faça uma função que calcule a média e retorne o conceito de uma disciplina, sendo fornecidas as notas das duas provas (P1 e P2) e do trabalho final (T). Escreva um pequeno programa para testar esta função.

Média: (P1 + P2 + T)/3

| Conceito | Média |
|---|---|
| A | média ≥ 9,0 |
| B | 7,5 ≤ média < 9,0 |
| C | 6,0 ≤ média < 7,5 |
| D | média < 6,0 |

**Resposta**

A função retorna um `char`.

```c
#include <stdio.h>

char conceito(float p1, float p2, float t)
{
    float media = (p1 + p2 + t) / 3;

    if (media >= 9)   return 'A';
    if (media >= 7.5) return 'B';
    if (media >= 6)   return 'C';
    return 'D';
}

int main()
{
    float p1, p2, t;

    printf("P1, P2 e T: ");
    scanf("%f %f %f", &p1, &p2, &t);

    printf("Conceito: %c\n", conceito(p1, p2, t));
    return 0;
}
```

**Teste:** `8 7 9` → Conceito: B
