# Atividade Prática 1: Algoritmos e Técnicas de Programação

**Tema:** compreensão sobre o processo de recursão e dos fundamentos das estruturas de decisão e repetição.

**Software:** Dev C++ (linguagem C/C++)

## Etapa 1: Máximo Divisor Comum

### Enunciado

> O máximo divisor comum (MDC) corresponde ao maior número divisível entre dois ou mais números inteiros. Os números divisores são aqueles que ocorrem quando o resto da divisão é igual a zero. Sabendo disso, desenvolva um algoritmo utilizando uma função recursiva, que calcule o MDC de 2 números a e b recebidos como parâmetros.

### Resposta

Usei o algoritmo de Euclides: o MDC de `a` e `b` é o mesmo que o MDC de `b` e do resto de `a / b`. A função chama ela mesma até o resto chegar a zero (caso base).

```c
#include <stdio.h>

int mdc(int a, int b)
{
    if (b == 0)
        return a;            /* caso base */
    return mdc(b, a % b);    /* chamada recursiva */
}

int main()
{
    int a = 0, b = 0;

    printf("Digite o valor de a: ");
    scanf("%d", &a);
    printf("Digite o valor de b: ");
    scanf("%d", &b);

    if (a <= 0 || b <= 0) {
        printf("Digite apenas numeros inteiros positivos.\n");
        return 1;
    }

    printf("MDC(%d, %d) = %d\n", a, b, mdc(a, b));
    return 0;
}
```

**Teste com 48 e 18**

| Chamada | Resto |
|---|---|
| `mdc(48, 18)` | 12 |
| `mdc(18, 12)` | 6 |
| `mdc(12, 6)` | 0 |
| `mdc(6, 0)` | retorna **6** |

## Etapa 2: Conjectura de Collatz

### Enunciado

> Faça um programa problema utilizando conjectura de Collatz. Esta conjuntura toma um número natural “n”, se n for par, será dividido por 2; se n for ímpar, será multiplicado por 3 e ao resultado será somado 1. Repete-se o processo indefinidamente. A Conjectura de Collatz estabelece que, com essas duas regras simples, todos os números naturais chegam até 1 (e a partir daí o laço 1,4,2,1,4,2,1,4,2,1... se repete indefinidamente). Matematicamente, as regras são:
>
> (n) = n/2 se n é par
>
> (n) = 3n + 1n se n é ímpar
>
> Vamos, então, fazer um programa que calcula todos os números da sequência de Collatz para uma entrada qualquer. A sequência de comandos é:
>
> - Entrar com um número inteiro positivo superior a 1.
> - Se o número for par, dividir por dois,
> - Se o número for ímpar, multiplicar por três e somar 1
> - Pela conjectura de Collatz, a sequência sempre termina em 1, como já foi explanado.
>
> Solicitar o número cuja a sequência de Collatz será calculada.
>
> Para conferir a sequência gerado, o seguinte site gera a sequência gerada de acordo com uma entrada: http://cehum.ilch.uminho.pt/collatz

### Resposta

Usei `while` para repetir até chegar em 1 e `if/else` para aplicar a regra de par ou ímpar. Se o usuário digitar um número menor ou igual a 1, o programa pede de novo. Considerei a regra do ímpar como `3n + 1`, como diz o texto (o "1n" da fórmula parece ser erro de digitação).

```c
#include <stdio.h>

int main()
{
    long long n = 0;
    int passos = 0;

    printf("Digite um numero inteiro maior que 1: ");
    while (scanf("%lld", &n) == 1 && n <= 1) {
        printf("Valor invalido. Digite um numero maior que 1: ");
    }

    if (n <= 1)
        return 1;

    printf("Sequencia: %lld", n);

    while (n != 1) {
        if (n % 2 == 0)
            n = n / 2;
        else
            n = 3 * n + 1;

        printf(" -> %lld", n);
        passos++;
    }

    printf("\nTotal de passos: %d\n", passos);
    return 0;
}
```

**Teste com 6**

```text
6 -> 3 -> 10 -> 5 -> 16 -> 8 -> 4 -> 2 -> 1
Total de passos: 8
```

## Conclusão

Na primeira etapa pratiquei recursão, vendo a importância do caso base para a função parar. Na segunda, usei estruturas de repetição e decisão juntas para gerar a sequência.
