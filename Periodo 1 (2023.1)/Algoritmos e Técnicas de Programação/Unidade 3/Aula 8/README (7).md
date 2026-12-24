# Aula 8: Funções, matrizes e strings

Resolução dos exercícios da aula de Algoritmos e Programação.

Para compilar: `gcc arquivo.c -o programa`

## Exercício 1: Segunda letra

**Enunciado**

Escreva um programa que leia duas strings e as imprima na tela. Imprima também a segunda letra de cada string.

**Resposta**

A segunda letra é o índice 1. Usei `fgets` no lugar de `gets`, que não é seguro.

```c
#include <stdio.h>
#include <string.h>

void ler(char *s, int tam)
{
    if (fgets(s, tam, stdin) == NULL)
        s[0] = '\0';
    s[strcspn(s, "\n")] = '\0';
}

int main()
{
    char s1[50], s2[50];

    printf("Primeira string: ");
    ler(s1, sizeof(s1));
    printf("Segunda string: ");
    ler(s2, sizeof(s2));

    printf("%s - segunda letra: %c\n", s1, strlen(s1) > 1 ? s1[1] : ' ');
    printf("%s - segunda letra: %c\n", s2, strlen(s2) > 1 ? s2[1] : ' ');
    return 0;
}
```

**Teste:** `casa` e `livro` → letras a e i

## Exercício 2: Trocar 'a' por 'b'

**Enunciado**

Escreva um programa que leia uma string, conte quantos caracteres desta string são iguais a 'a' e substitua os que forem iguais a 'a' por 'b'. O programa deve imprimir o número de caracteres modificados e a string modificada.

**Resposta**

Só o `a` minúsculo é trocado.

```c
#include <stdio.h>
#include <string.h>

void ler(char *s, int tam)
{
    if (fgets(s, tam, stdin) == NULL)
        s[0] = '\0';
    s[strcspn(s, "\n")] = '\0';
}

int main()
{
    char s[100];
    int i, total = 0;

    printf("Digite uma string: ");
    ler(s, sizeof(s));

    for (i = 0; s[i] != '\0'; i++) {
        if (s[i] == 'a') {
            s[i] = 'b';
            total++;
        }
    }

    printf("Modificados: %d\n", total);
    printf("String: %s\n", s);
    return 0;
}
```

**Teste:** `banana` → 3 modificados, `bbnbnb`

## Exercício 3: Nomes de 5 pessoas

**Enunciado**

Faça um programa que leia o nome de 5 pessoas e mostre os nomes armazenados. Utilize vetores de strings.

**Resposta**

Usei uma matriz de `char`: 5 nomes com até 49 letras.

```c
#include <stdio.h>
#include <string.h>

void ler(char *s, int tam)
{
    if (fgets(s, tam, stdin) == NULL)
        s[0] = '\0';
    s[strcspn(s, "\n")] = '\0';
}

int main()
{
    char nomes[5][50];
    int i;

    for (i = 0; i < 5; i++) {
        printf("Nome %d: ", i + 1);
        ler(nomes[i], sizeof(nomes[i]));
    }

    printf("\n");
    for (i = 0; i < 5; i++)
        printf("Posicao %d: %s\n", i, nomes[i]);
    return 0;
}
```

**Teste:** cinco nomes, inclusive com espaço, são listados nas posições 0 a 4

## Exercício 4: Aumento de salário

**Enunciado**

Uma empresa concederá um aumento de salário aos seus funcionários, variável de acordo com o cargo, conforme a tabela abaixo. Faça um programa que:

- Leia o salário de um funcionário
- Leia o cargo de um funcionário
- Calcule o novo salário

Se o cargo do funcionário não estiver na tabela, ele deverá então receber 40% de aumento. Mostre o salário antigo, o novo salário e a diferença.

| Cargo | Percentual |
|---|---|
| Gerente | 10% |
| Engenheiro | 20% |
| Técnico | 30% |

**Resposta**

Converto o cargo para minúsculas. Digite `tecnico` sem acento.

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main()
{
    char cargo[30];
    float salario, novo;
    int i;

    printf("Salario: ");
    scanf("%f", &salario);
    printf("Cargo: ");
    scanf("%29s", cargo);

    for (i = 0; cargo[i] != '\0'; i++)
        cargo[i] = tolower(cargo[i]);

    if (strcmp(cargo, "gerente") == 0)
        novo = salario * 1.10;
    else if (strcmp(cargo, "engenheiro") == 0)
        novo = salario * 1.20;
    else if (strcmp(cargo, "tecnico") == 0)
        novo = salario * 1.30;
    else
        novo = salario * 1.40;

    printf("Antigo: R$ %.2f\nNovo: R$ %.2f\nDiferenca: R$ %.2f\n",
           salario, novo, novo - salario);
    return 0;
}
```

**Teste:** `1000` e `Gerente` → novo R$ 1100.00, diferença R$ 100.00
