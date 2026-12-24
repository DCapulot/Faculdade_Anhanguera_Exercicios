# Aula 2: Operadores e estruturas de decisão

Resolução dos exercícios da aula de Algoritmos e Programação.

Para compilar: `gcc arquivo.c -o programa`

## Exercício 1: Soma maior que 10

**Enunciado**

Faça um programa em C para ler dois números, efetuar adição e escrever o resultado caso o valor somado seja maior que 10.

**Resposta**

```c
#include <stdio.h>

int main()
{
    float a, b, soma;

    printf("Digite dois numeros: ");
    scanf("%f %f", &a, &b);
    soma = a + b;

    if (soma > 10)
        printf("Soma = %.2f\n", soma);
    return 0;
}
```

**Teste:** `7 8` → Soma = 15.00 (se a soma for 10 ou menos, não mostra nada)

## Exercício 2: Soma dos maiores que 15

**Enunciado**

Faça um programa em C para ler 3 números inteiros, e que mostre como resultado a soma dos que forem maiores do que 15.

**Resposta**

```c
#include <stdio.h>

int main()
{
    int a, b, c, soma = 0;

    printf("Digite tres inteiros: ");
    scanf("%d %d %d", &a, &b, &c);

    if (a > 15) soma = soma + a;
    if (b > 15) soma = soma + b;
    if (c > 15) soma = soma + c;

    printf("Soma = %d\n", soma);
    return 0;
}
```

**Teste:** `20 10 30` → Soma = 50

## Exercício 3: Contar positivos

**Enunciado**

Faça um programa em C para ler 4 números inteiros e informar quantos são positivos.

**Resposta**

Zero não conta como positivo.

```c
#include <stdio.h>

int main()
{
    int a, b, c, d, positivos = 0;

    printf("Digite quatro inteiros: ");
    scanf("%d %d %d %d", &a, &b, &c, &d);

    if (a > 0) positivos++;
    if (b > 0) positivos++;
    if (c > 0) positivos++;
    if (d > 0) positivos++;

    printf("Positivos: %d\n", positivos);
    return 0;
}
```

**Teste:** `5 -2 0 9` → Positivos: 2

## Exercício 4: Maior de dois

**Enunciado**

Faça um programa em C que lê 2 números inteiros (N1, N2) e retorna o maior deles. Use a estrutura IF-ELSE.

**Resposta**

Se forem iguais, mostra o próprio valor.

```c
#include <stdio.h>

int main()
{
    int n1, n2;

    printf("Digite N1 e N2: ");
    scanf("%d %d", &n1, &n2);

    if (n1 > n2)
        printf("Maior: %d\n", n1);
    else
        printf("Maior: %d\n", n2);
    return 0;
}
```

**Teste:** `4 9` → Maior: 9

## Exercício 5: Gabarito

**Enunciado**

Faça um programa em C que leia a resposta de três questões de múltipla escolha (pode ser a,b,c ou d), compare com o gabarito (dado abaixo) e indique quantas estão certas.

Gabarito: questão 1 – letra d; questão 2 – letra c; questão 3 – letra a.

**Resposta**

O espaço antes do `%c` faz o `scanf` ignorar o Enter. O `tolower` aceita maiúscula também.

```c
#include <stdio.h>
#include <ctype.h>

int main()
{
    char r1, r2, r3;
    int certas = 0;

    printf("Respostas das questoes 1, 2 e 3: ");
    scanf(" %c %c %c", &r1, &r2, &r3);

    if (tolower(r1) == 'd') certas++;
    if (tolower(r2) == 'c') certas++;
    if (tolower(r3) == 'a') certas++;

    printf("Certas: %d\n", certas);
    return 0;
}
```

**Teste:** `d b A` → Certas: 2

## Exercício 6: Par ou ímpar e ano bissexto

**Enunciado**

Faça um programa em C que leia um número inteiro, pergunte ao usuário qual das opções ele deseja realizar e informe o resultado de acordo com a opção escolhida:

1. Saber se o número é par ou ímpar
2. Saber se o número corresponde a um ano bissexto

OBS.: Ano Bissexto divisível por 400. Caso contrário, precisa ser divisível por 4 e não ser divisível por 100. Faça uma condição que englobe todas as regras para definição de bissexto.

**Resposta**

A condição do bissexto junta tudo com `||` e `&&`.

```c
#include <stdio.h>

int main()
{
    int n, opcao;

    printf("Digite um inteiro: ");
    scanf("%d", &n);
    printf("1-Par ou impar  2-Bissexto: ");
    scanf("%d", &opcao);

    if (opcao == 1) {
        if (n % 2 == 0)
            printf("Par\n");
        else
            printf("Impar\n");
    } else if (opcao == 2) {
        if (n % 400 == 0 || (n % 4 == 0 && n % 100 != 0))
            printf("Bissexto\n");
        else
            printf("Nao e bissexto\n");
    } else {
        printf("Opcao invalida\n");
    }
    return 0;
}
```

**Teste:** `1900`, opção `2` → Nao e bissexto
