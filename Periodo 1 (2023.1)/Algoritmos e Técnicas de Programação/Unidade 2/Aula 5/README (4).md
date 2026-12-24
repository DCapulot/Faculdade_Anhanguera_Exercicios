# Aula 5: While, do/while e vetores

Resolução dos exercícios da aula de Algoritmos e Programação.

Para compilar: `gcc arquivo.c -o programa`

## Exercício 1: Três notas com parada em -1

**Enunciado**

Ler os valores de 3 notas por aluno, imprimir média de cada aluno e número de alunos. Depois do último aluno, nota 1 = -1 (condição de parada).

```text
x x x
x x x
x x x
-1 x x
```

3 alunos devem ser considerados.

**Resposta**

Leio a nota 1 sozinha, para não pedir as outras quando for -1.

```c
#include <stdio.h>

int main()
{
    float n1, n2, n3;
    int alunos = 0;

    printf("Nota 1 (-1 encerra): ");
    while (scanf("%f", &n1) == 1 && n1 != -1) {
        printf("Notas 2 e 3: ");
        scanf("%f %f", &n2, &n3);
        printf("Media: %.2f\n", (n1 + n2 + n3) / 3);
        alunos++;
        printf("Nota 1 (-1 encerra): ");
    }

    printf("\nNumero de alunos: %d\n", alunos);
    return 0;
}
```

**Teste:** três alunos e depois `-1` → Numero de alunos: 3

## Exercício 2: Parada pelo código 234

**Enunciado**

Refaça o programa anterior para que ele leia, além das notas, o código do aluno. O programa pára quando o código do último aluno for 234. Veja que este aluno deve ser incluído na contagem.

**Resposta**

```c
#include <stdio.h>

int main()
{
    int codigo, alunos = 0;
    float n1, n2, n3;

    do {
        printf("Codigo do aluno: ");
        if (scanf("%d", &codigo) != 1)
            break;
        printf("Tres notas: ");
        scanf("%f %f %f", &n1, &n2, &n3);
        printf("Media: %.2f\n", (n1 + n2 + n3) / 3);
        alunos++;
    } while (codigo != 234);

    printf("\nNumero de alunos: %d\n", alunos);
    return 0;
}
```

**Teste:** códigos `1` e `234` → Numero de alunos: 2

## Exercício 3: Quantos são iguais a 5

**Enunciado**

Faça um programa que leia um vetor V de 10 elementos inteiros. Como saída, o programa deve informar quantos elementos no vetor são iguais ao número 5.

**Resposta**

```c
#include <stdio.h>

int main()
{
    int v[10], i, total = 0;

    for (i = 0; i < 10; i++) {
        printf("V[%d]: ", i);
        scanf("%d", &v[i]);
        if (v[i] == 5)
            total++;
    }

    printf("\nElementos iguais a 5: %d\n", total);
    return 0;
}
```

**Teste:** `5 1 5 2 3 5 4 6 7 8` → 3

## Exercício 4: Trocar índices pares por 5

**Enunciado**

Faça um programa que leia um vetor de 15 elementos inteiros. Após a leitura, o programa deve substituir todos os elementos de índice par pelo número 5 e imprimir o vetor modificado.

**Resposta**

Índices pares são 0, 2, 4, ..., 14.

```c
#include <stdio.h>

int main()
{
    int v[15], i;

    for (i = 0; i < 15; i++) {
        printf("V[%d]: ", i);
        scanf("%d", &v[i]);
    }

    for (i = 0; i < 15; i += 2)
        v[i] = 5;

    printf("\nVetor: ");
    for (i = 0; i < 15; i++)
        printf("%d ", v[i]);
    printf("\n");
    return 0;
}
```

**Teste:** `1` até `15` → 5 2 5 4 5 6 5 8 5 10 5 12 5 14 5

## Exercício 5: Soma invertida

**Enunciado**

Faça um programa que leia dois vetores (A e B) de 6 elementos inteiros e calcule a soma de cada elemento, armazenando em um terceiro vetor C. O primeiro elemento do vetor A deve ser somado com o último elemento do vetor B. O segundo elemento do vetor A com o penúltimo do vetor B, e assim sucessivamente.

**Resposta**

O par do índice `i` é o índice `5 - i`.

```c
#include <stdio.h>

int main()
{
    int a[6], b[6], c[6], i;

    printf("6 elementos de A: ");
    for (i = 0; i < 6; i++)
        scanf("%d", &a[i]);
    printf("6 elementos de B: ");
    for (i = 0; i < 6; i++)
        scanf("%d", &b[i]);

    printf("C: ");
    for (i = 0; i < 6; i++) {
        c[i] = a[i] + b[5 - i];
        printf("%d ", c[i]);
    }
    printf("\n");
    return 0;
}
```

**Teste:** A = `1..6`, B = `10..60` → 61 52 43 34 25 16

## Exercício 6: Procurar o valor k

**Enunciado**

Faça um programa que leia um valor inteiro k e um vetor A de N elementos inteiros, onde N é fornecido pelo usuário (O vetor pode ter no máximo 50 elementos). Verificar se o elemento k está presente no vetor. Se estiver, imprimir a posição (ou posições) onde ele foi encontrado.

**Resposta**

As posições começam em 0, como os índices em C.

```c
#include <stdio.h>

int main()
{
    int a[50], n, k, i, achou = 0;

    printf("Valor de k: ");
    scanf("%d", &k);
    printf("Tamanho N (1 a 50): ");
    scanf("%d", &n);

    if (n < 1 || n > 50) {
        printf("Tamanho invalido\n");
        return 1;
    }

    for (i = 0; i < n; i++) {
        printf("A[%d]: ", i);
        scanf("%d", &a[i]);
    }

    for (i = 0; i < n; i++) {
        if (a[i] == k) {
            printf("Encontrado na posicao %d\n", i);
            achou = 1;
        }
    }

    if (!achou)
        printf("Nao encontrado\n");
    return 0;
}
```

**Teste:** k = `7`, vetor `7 1 7 2` → posições 0 e 2

## Exercício 7: Soma dos pares e dos ímpares

**Enunciado**

Faça um programa que leia um vetor V de elementos inteiros e de tamanho M (fornecido pelo usuário – tamanho máximo 50) e, verifique e informe se a soma dos elementos pares do vetor é igual a soma dos elementos ímpares do vetor.

**Resposta**

Entendi "pares" e "ímpares" como o **valor** dos elementos, não a posição.

```c
#include <stdio.h>

int main()
{
    int v[50], m, i, pares = 0, impares = 0;

    printf("Tamanho M (1 a 50): ");
    scanf("%d", &m);

    if (m < 1 || m > 50) {
        printf("Tamanho invalido\n");
        return 1;
    }

    for (i = 0; i < m; i++) {
        printf("V[%d]: ", i);
        scanf("%d", &v[i]);
        if (v[i] % 2 == 0)
            pares += v[i];
        else
            impares += v[i];
    }

    printf("\nPares: %d  Impares: %d\n", pares, impares);
    printf(pares == impares ? "Sao iguais\n" : "Sao diferentes\n");
    return 0;
}
```

**Teste:** vetor `1 3 2 2` → Sao iguais (4 e 4)
