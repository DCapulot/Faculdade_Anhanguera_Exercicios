# Aula 1: Algoritmos, pseudocódigo e variáveis

Resolução dos exercícios da aula de Algoritmos e Programação.

## Exercício 1: Entrada, processamento e saída

**Enunciado**

Identifique os dados de entrada, o processamento e os dados de saída no algoritmo abaixo:

```text
Início
    Ler código da peça
    Ler valor da peça
    Ler quantidade de peças
    valor total = (quantidade de peças * valor da peça)
    Escrever código da peça e valor total
Fim
```

**Resposta**

Separei o algoritmo nas três fases.

```text
Entrada:        código da peça, valor da peça e quantidade de peças
Processamento:  valor total = quantidade de peças * valor da peça
Saída:          código da peça e valor total
```

## Exercício 2: Estoque médio

**Enunciado**

Faça um algoritmo para calcular o estoque médio de uma peça, sendo que: estoque médio = (quantidade mínima + quantidade máxima) / 2

**Resposta**

```text
Início
    Ler quantidade_minima
    Ler quantidade_maxima
    estoque_medio = (quantidade_minima + quantidade_maxima) / 2
    Escrever estoque_medio
Fim
```

## Exercício 3: Peso ideal

**Enunciado**

Tendo como dados de entrada a altura de uma pessoa, construa um algoritmo que calcule seu peso ideal, utilizando a seguinte fórmula: peso ideal = (72.7*h) – 58

**Resposta**

A altura `h` é em metros. Exemplo: com 1,70 m o peso ideal é 65,59 kg.

```text
Início
    Ler h
    peso_ideal = (72.7 * h) - 58
    Escrever peso_ideal
Fim
```

## Exercício 4: Celsius para Fahrenheit

**Enunciado**

Faça um algoritmo que receba como entrada uma determinada temperatura em graus Celsius e mostre a temperatura em fahrenheit. OBS: Fahrenheit = (9/5)*(Celsius) + 32

**Resposta**

Exemplo: 25 °C = 77 °F. Na hora de passar para C tem que usar `9.0/5.0`, porque `9/5` entre inteiros dá 1.

```text
Início
    Ler celsius
    fahrenheit = (9 / 5) * celsius + 32
    Escrever fahrenheit
Fim
```

## Exercício 5: Comissão e salário bruto

**Enunciado**

Tendo como entrada o total vendido por um funcionário no mês de abril, faça um algoritmo que mostre a sua comissão e salário bruto neste mês, sabendo que o seu salário base é R$1.200,00 e sua comissão é de 10% sobre o total vendido.

**Resposta**

Exemplo: vendendo R$ 5.000,00, a comissão é R$ 500,00 e o salário bruto é R$ 1.700,00.

```text
Início
    Ler total_vendido
    comissao = total_vendido * 0.10
    salario_bruto = 1200 + comissao
    Escrever comissao, salario_bruto
Fim
```
