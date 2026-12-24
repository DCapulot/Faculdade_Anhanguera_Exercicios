# Aula 3: Seleção múltipla (switch) e repetição

Resolução dos exercícios da aula de Algoritmos e Programação.

Para compilar: `gcc arquivo.c -o programa`

## Exercício 1: Calculadora com switch

**Enunciado**

(Usar switch) Fazer um programa que simule uma calculadora com as quatro operações. O usuário deve fornecer dois números reais.

**Resposta**

Na divisão testo se o segundo número é zero.

```c
#include <stdio.h>

int main()
{
    float a, b;
    char op;

    printf("Digite a conta (ex: 8 / 2): ");
    scanf("%f %c %f", &a, &op, &b);

    switch (op) {
        case '+': printf("Resultado: %.2f\n", a + b); break;
        case '-': printf("Resultado: %.2f\n", a - b); break;
        case '*': printf("Resultado: %.2f\n", a * b); break;
        case '/':
            if (b != 0)
                printf("Resultado: %.2f\n", a / b);
            else
                printf("Nao existe divisao por zero\n");
            break;
        default: printf("Operacao invalida\n");
    }
    return 0;
}
```

**Teste:** `8 / 2` → Resultado: 4.00

## Exercício 2: Categoria do nadador

**Enunciado**

Elabore um algoritmo que, dada a idade de um nadador, classifique-o em uma das seguintes categorias:

- Infantil A: 5 a 7 anos;
- Infantil B: 8 a 10 anos;
- Juvenil A: 11 a 13 anos;
- Juvenil B: 14 a 17 anos;
- Sênior: maiores de 18 anos.

**Resposta**

O enunciado deixa os 18 anos sem categoria ("maiores de 18"). Considerei Sênior **a partir de 18**.

```c
#include <stdio.h>

int main()
{
    int idade;

    printf("Idade: ");
    scanf("%d", &idade);

    if (idade < 5)
        printf("Sem categoria\n");
    else if (idade <= 7)
        printf("Infantil A\n");
    else if (idade <= 10)
        printf("Infantil B\n");
    else if (idade <= 13)
        printf("Juvenil A\n");
    else if (idade <= 17)
        printf("Juvenil B\n");
    else
        printf("Senior\n");
    return 0;
}
```

**Teste:** `12` → Juvenil A

## Exercício 3: Média e frequência

**Enunciado**

Faça um algoritmo que leia duas notas obtidas por um aluno na disciplina de Cálculo, o número de aulas ministradas e o número de aulas assistidas por este aluno nesta disciplina. Calcule e mostre a média final deste aluno e diga se ele foi aprovado ou reprovado. Considere que para um aluno ser aprovado ele deve obter média final igual ou maior a 6 e ter no mínimo 75% de freqüência.

**Resposta**

```c
#include <stdio.h>

int main()
{
    float n1, n2, media, frequencia;
    int dadas, assistidas;

    printf("Duas notas: ");
    scanf("%f %f", &n1, &n2);
    printf("Aulas ministradas e assistidas: ");
    scanf("%d %d", &dadas, &assistidas);

    if (dadas <= 0) {
        printf("Numero de aulas invalido\n");
        return 1;
    }

    media = (n1 + n2) / 2;
    frequencia = 100.0 * assistidas / dadas;

    printf("Media: %.2f  Frequencia: %.1f%%\n", media, frequencia);

    if (media >= 6 && frequencia >= 75)
        printf("Aprovado\n");
    else
        printf("Reprovado\n");
    return 0;
}
```

**Teste:** notas `7 6`, aulas `40 28` → média 6.50, frequência 70.0%, Reprovado
