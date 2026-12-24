# Aula 7: Funções e passagem de parâmetros

Resolução dos exercícios da aula de Algoritmos e Programação.

Para compilar: `gcc arquivo.c -o programa`

## Exercício 1: Calculadora lendo e imprimindo

**Enunciado**

Faça um programa que leia dois valores float e construa uma função que receba os dois valores lidos e um operador (‘+’, ‘-‘, ‘/’, ‘*’). A função deve devolver o resultado da operação realizada com o operador fornecido. Caso o operador fornecido não seja um dos acima, o resultado fornecido pela função deve ser zero. Imprimir o valor retornado pela função.

**Resposta**

A leitura e a impressão ficam no `main`, e o cálculo na função.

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

## Exercício 2: Retornar a média e imprimir o conceito

**Enunciado**

Faça uma função que retorne a média e imprima conceito de uma disciplina, sendo fornecidas as notas das duas provas (P1 e P2) e do trabalho final (T). Escreva um pequeno programa para testar esta função.

Média: (P1 + P2 + T)/3

| Conceito | Média |
|---|---|
| A | média ≥ 9,0 |
| B | 7,5 ≤ média < 9,0 |
| C | 6,0 ≤ média < 7,5 |
| D | média < 6,0 |

**Resposta**

Diferente da aula 6: agora a função **retorna a média** e **imprime o conceito**.

```c
#include <stdio.h>

float avaliar(float p1, float p2, float t)
{
    float media = (p1 + p2 + t) / 3;
    char c;

    if (media >= 9)        c = 'A';
    else if (media >= 7.5) c = 'B';
    else if (media >= 6)   c = 'C';
    else                   c = 'D';

    printf("Conceito: %c\n", c);
    return media;
}

int main()
{
    float p1, p2, t, media;

    printf("P1, P2 e T: ");
    scanf("%f %f %f", &p1, &p2, &t);

    media = avaliar(p1, p2, t);
    printf("Media: %.2f\n", media);
    return 0;
}
```

**Teste:** `9 9 9` → Conceito: A, Media: 9.00
