# Algoritmos e Técnicas de Programação: resolução das atividades

Minhas respostas para as atividades do livro *Algoritmos e Técnicas de Programação* (Vanessa Cadan Scheffer e Marcio Aparecido Artero). Os enunciados são do livro; as respostas e os códigos são a minha resolução.

Cada seção tem a situação-problema (**Sem medo de errar**), o **Avançando na prática** e as três questões do **Faça valer a pena**.

Para rodar os códigos: `gcc arquivo.c -o programa -lm`

## Sumário

- [Unidade 1](#unidade-1)
- [Unidade 2](#unidade-2)
- [Unidade 3](#unidade-3)
- [Unidade 4](#unidade-4)

---

## Unidade 1

**Fundamentos de algoritmos e linguagens de programação**

### Seção 1.1: Introdução a algoritmos

#### Sem medo de errar

> Lembrando que você foi incumbido de treinar os estagiários contratados pela empresa de desenvolvimento de softwares educacionais. Cabe, ainda, lembrar que os estagiários não possuem nenhuma experiência em algoritmos. Para tal, como primeira proposta, você deverá apresentar aos estagiários um algoritmo utilizando a linguagem natural, os diagramas de blocos (fluxogramas) e os pseudocódigos para cadastrar os dados pessoais do aluno (nome, endereço, cidade e estado) e mostrar na tela do computador o resultado do cadastro.

**Resposta:**

**Linguagem natural**

Pedir o nome, o endereço, a cidade e o estado do aluno, guardar essas informações e depois mostrar o cadastro na tela.

**Fluxograma**

```mermaid
flowchart TD
    A([Início]) --> B[/Ler nome, endereço, cidade, estado/]
    B --> C[Guardar os dados]
    C --> D[/Mostrar nome, endereço, cidade, estado/]
    D --> E([Fim])
```

**Pseudocódigo**

```text
algoritmo CadastroAluno
var
    caracter: nome, endereco, cidade, estado
inicio
    escreva("Nome: ")
    leia(nome)
    escreva("Endereço: ")
    leia(endereco)
    escreva("Cidade: ")
    leia(cidade)
    escreva("Estado: ")
    leia(estado)
    escreva("Cadastro: ", nome, " - ", endereco, " - ", cidade, "/", estado)
fim
```

#### Avançando na prática

> Um programador foi incumbido de realizar um algoritmo para coletar a quantidade de mulheres e de homens em um determinado evento, porém, algo deu errado. A variável que era para receber o número de mulheres acabou recebendo o número de homens e vice-versa. Agora, você precisa ajustar rapidamente esses valores. Qual a forma mais adequada para realizar essa troca utilizando um algoritmo em pseudocódigo?

**Resposta:**

Para trocar os valores eu uso uma variável auxiliar. Sem ela, um dos valores seria perdido.

```text
algoritmo Troca
var
    inteiro: mulheres, homens, aux
inicio
    // os dados entraram invertidos
    escreva("Quantidade de mulheres: ")
    leia(homens)
    escreva("Quantidade de homens: ")
    leia(mulheres)

    aux <- mulheres
    mulheres <- homens
    homens <- aux

    escreva("Mulheres: ", mulheres)
    escreva("Homens: ", homens)
fim
```

Usei `inteiro` porque não existe "meia pessoa".

#### Faça valer a pena

**Questão 1**

Existe um tipo de linguagem na qual a comunicação entre as pessoas de diversas línguas, pode ser falada, escrita ou gesticulada, possui uma grande contribuição quando vamos desenvolver uma aplicação computacional, pois pode direcionar de forma simples e eficiente as descrições dos problemas e suas soluções.

A alternativa correta para definição do texto acima é:

a) Linguagem natural.

b) Fluxograma.

c) Pseudocódigo.

d) Diagrama de blocos.

e) Linguagem textual.

**Resposta: letra a)** É a linguagem natural, a que a gente usa no dia a dia (falada, escrita ou por gestos). Ela ajuda a descrever o problema antes de partir pro código.

**Questão 2**

Segundo Aguilar (2011), o pseudocódigo é considerado uma ferramenta que pode auxiliar na programação, ela pode ser escrita em palavras similares ao inglês ou português para facilitar a interpretação e desenvolvimento de um programa.

Analise o algoritmo abaixo onde calcula o bônus de 30% para os funcionários cadastrados, complete a linha de programação que está faltando:

```text
1. inicio
2. caracter: nome;
3.
4. escreva (“Entre com o nome do funcionário”);
5. leia (nome);
6. escreva (“Entre com o salario Bruto do Funcionario”);
7. leia (sal);
8.
9. totsal sal+bonus;
10. escreva (“Seu salario com bonus será de:”; totsal);
11. fim.
```

Assinale a alternativa correta:

a) real: sal, bonus;  
bonus ← sal*(30/100);

b) real: sal, bonus, totsal;  
sal ← bonus*(30/100);

c) real: sal, bonus, totsal;  
bonus ← sal*(30/100);

d) real: sal, bonus, totsal;

e) bonus ← sal*(30/100);)

**Resposta: letra c)** O bônus é 30% do salário, então `bonus ← sal*(30/100)`. Como o algoritmo usa `sal`, `bonus` e `totsal`, as três precisam ser declaradas.

**Questão 3**

Segundo Manzano (2015), podemos caracterizar diagrama de blocos como sendo um conjunto de símbolos gráficos, no qual cada um desses símbolos representa ações específicas a serem executadas pelo computador. Vale lembrar que o diagrama de blocos determina a linha de raciocínio utilizada pelo programador para resolver problemas.

Para que os diagramas de blocos tenham certa coerência, os seus símbolos foram padronizados pela ANSI (Instituto Norte Americano de Padronização). Analise os símbolos abaixo:

I – *(desenho: retângulo com as pontas arredondadas)* O símbolo significa um terminal, onde: representa o início ou o fim de um fluxo lógico. Em alguns casos definem as sub-rotinas.

II – *(desenho: quadrilátero com o lado de cima inclinado)* O símbolo significa exibição, onde: Monstra o resultado de uma ação, geralmente através da tela de um computador.

III – *(desenho: formato de tela, com a ponta à esquerda e a direita arredondada)* O símbolo significa entrada manual, em que: determina a entrada manual dos dados, geralmente através de um teclado.

Assinale a alternativa correta:

a) Somente a afirmação I está correta.

b) As afirmações I, II e III estão corretas.

c) As afirmações I, II estão corretas.

d) As afirmações II e III estão corretas.

e) As afirmações I, III estão corretas.

**Resposta: letra a)** Só a I está certa. Na II e na III os símbolos estão trocados: o desenho da II é o de entrada manual e o da III é o de exibição.

### Seção 1.2: Linguagens de programação

#### Sem medo de errar

> Chegou o momento de apresentar para os seus estagiários as melhores linguagens de programação para o desenvolvimento dos softwares educacionais. Lembre-se de que os seus estagiários não possuem conhecimento suficiente no assunto, ao final, você deverá relatar como o mercado de trabalho vem se comportando diante dessa demanda de profissionais. Para solucionar essa situação-problema coloque para os seus estagiários as seguintes questões: O software funcionará via web ou somente dentro da empresa, em uma rede local?

**Resposta:**

Primeiro eu perguntaria se o software vai rodar na web ou só na rede local, porque isso muda a escolha.

| Linguagem | Ponto forte | Onde usaria no software educacional |
|---|---|---|
| JavaScript | roda no navegador | telas e interatividade |
| Python | sintaxe simples | back-end e análise de dados dos alunos |
| Java | portável e muito usada | sistemas maiores e apps Android |
| PHP | fácil de hospedar | sites e portais |
| C / C++ | desempenho | jogos e aplicações locais pesadas |

Para web eu iria de JavaScript no front e Python no back. Para rede local, Java seria uma boa opção.

Sobre o mercado: há bastante demanda por programadores, principalmente para web e mobile, e quem sabe mais de uma linguagem, banco de dados e redes tende a ter mais oportunidades. Como isso muda rápido, vale conferir sites de vagas antes de apresentar para os estagiários.

#### Avançando na prática

> Uma pequena empresa no segmento de joias percebeu que o mercado está reaquecido para este negócio, então o proprietário resolveu investir em tecnologia. Em um bate papo com um amigo ficou sabendo que poderia aumentar as suas vendas pela internet, e você foi apontado como o profissional ideal para indicar as melhores linguagens de programação. Pois bem, você já conhece muitas linguagens de programação, e também sabe que algumas delas são especificas em certos equipamentos. Após sua análise, quais as melhores linguagens de programação para o desenvolvimento web?

**Resposta:**

Para vender joias pela internet eu indicaria:

- **HTML e CSS** para montar as páginas (são de marcação e estilo, não de programação);
- **JavaScript** para a interação (carrinho, filtros);
- **PHP** ou **Python** no servidor, com um banco como MySQL para produtos e pedidos.

Como loja virtual mexe com pagamento, também usaria HTTPS e um serviço de pagamento pronto.

#### Faça valer a pena

**Questão 1**

Segundo Marçula (2013, p. 170), A linguagem de programação pode ser entendida como um conjunto de palavras (vocabulário) e um conjunto de regras gramaticais (para relacionar essas palavras) usados para instruir o sistema de computação a realizar tarefas específicas e com isso, criar os programas. Cada linguagem tem o seu conjunto de palavras-chave e sintaxes.

Assinale a alternativa que corresponde às linguagens de baixo nível:

a) Linguagem Java, Linguagem Assembly.

b) Linguagem Pascal, Linguagem de Máquina.

c) Linguagem Máquina, Linguagem Assembly.

d) Linguagem Máquina, Linguagem Fortran.

e) Linguagem Java, Linguagem Fortran.

**Resposta: letra c)** Linguagem de máquina e Assembly são as que ficam mais perto do hardware.

**Questão 2**

Segundo Manzano (2015), os algoritmos criados por você deverão ser convertidos em linguagens de alto nível. Você deverá escrever os códigos fontes na linguagem escolhida para que os mesmos se tornem executáveis, porém cada linguagem adota um método particular para gerar o código executável.

Manzano (2015) aponta existem três métodos para gerar um código executável, relacione-os de forma correta:

1- Compiladores

2- Interpretadores

3- Tradutores

A- É gerado um código executável sem a necessidade de interpretar comando por comando.

B- São gerados códigos intermediários em que não se exige tanto espaço de memórias, quanto realizado pelo código fonte.

C- Lê uma instrução do código fonte, transforma em código binário e executa, repete esse processo até que todas as instruções do código fonte sejam executadas.

Assinale a alternativa que corresponde corretamente os métodos para gerar um código executável:

a) 1-A, 2-B, 3-C.

b) 1-A, 2-C, 3-B.

c) 1-B, 2-A, 3-C.

d) 1-C, 2-B, 3-A.

e) 1-B, 2-C, 3-A.

**Resposta: letra b)** Compilador gera o executável (1-A), interpretador lê e executa instrução por instrução (2-C) e o tradutor gera código intermediário (3-B).

**Questão 3**

De acordo com Houaiss (2001, p. 329), “paradigma significa modelo, padrão. No contexto da programação de computadores, um paradigma é um jeito, uma maneira, um estilo de se programar”. Para Tucker (2010), um paradigma de programação está relacionado a um padrão de soluções de problemas, onde por sua vez estão relacionados a uma determinada linguagem de programação.

Analise as afirmações abaixo:

I- Programação imperativa: considerada o paradigma mais antigo, a programação imperativa pode armazenar o programa e suas variáveis juntamente, assim como a abstração procedural, as atribuições, as sequências, os laços, os comandos condicionais e a manipulação de exceções são seus componentes de programação.

II- Programação orientada a objeto: também conhecida na computação como (POO), como o próprio nome sugere, é considerado uma programação somente por objetos, não podendo ter manipulações por código.

III- Programação funcional: são caraterizadas por possuírem atuação matemática, cada uma com um espaço de entrada (domínio) e resultado (faixa).

IV- Programação lógica: considerada uma programação declarativa, na qual um programa pode modelar uma situação problema declarando qual resultado o programa deve obter, em vez de como ele deve ser obtido.

Assinale a alternativa correta:

a) Apenas as afirmações I, II e III estão corretas.

b) Apenas a afirmação IV está correta.

c) Apenas as afirmações II, III e IV estão corretas.

d) Apenas as afirmações I, II, III e IV estão corretas.

e) As afirmações I, III e IV estão corretas.

**Resposta: letra e)** I, III e IV estão certas. A II erra ao dizer que na orientação a objetos não existe manipulação por código.

### Seção 1.3: Componentes de um programa

#### Sem medo de errar

> Lembre-se de que você tem a missão de apresentar aos seus estagiários os componentes de um programa de computador, as variáveis e constantes utilizadas em uma linguagem de programação, as operações e atribuições, assim como as estruturas dos algoritmos e programas. Com muita tranquilidade, resolva a situação proposta para os seus estagiários, mostrando a eles como resolver um programa na linguagem de programação C, em que será preciso apresentar as notas bimestrais e, no final, apresentar a média aritmética. Recorde a importância da utilização dos componentes para a composição do código do programa, das aplicações e ferramentas para essa tarefa.

**Resposta:**

```c
#include <stdio.h>

int main(void)
{
    float nota1, nota2, media;

    printf("Digite a primeira nota: ");
    scanf("%f", &nota1);
    printf("Digite a segunda nota: ");
    scanf("%f", &nota2);

    media = (nota1 + nota2) / 2;

    printf("Media do aluno: %.2f\n", media);
    return 0;
}
```

Componentes: `stdio.h` (entrada e saída), `main` (onde o programa começa), três variáveis `float` (as notas podem ter casas decimais), `scanf` para ler e `printf` para mostrar.

#### Avançando na prática

> O brasileiro é um grande apaixonado por futebol. Sua universidade decidiu, junto ao grêmio estudantil, construir um campo de futebol dentro do campus. Você, fazendo parte interino do grêmio, ficou responsável por calcular a área total do círculo central do campo para que fosse instalada uma grama sintética com a cor da universidade. Para essa tarefa você deverá usar a fórmula da área do círculo e criar um programa de computador em linguagem C. Ao final do programa, existem outros meios de chegar a mesma solução deste problema?

**Resposta:**

Área do círculo: `A = π * r²`. Num campo oficial o raio do círculo central é 9,15 m, que dá para usar como teste.

```c
#include <stdio.h>

#define PI 3.141592

int main(void)
{
    float raio, area;

    printf("Digite o raio do circulo (m): ");
    scanf("%f", &raio);

    area = PI * raio * raio;

    printf("Area do circulo: %.2f m2\n", area);
    return 0;
}
```

Existem outros jeitos: usar `pow(raio, 2)` da `math.h` ou declarar o pi como `const float`.

#### Faça valer a pena

**Questão 1**

Segundo Joyanes (2011), define-se um programa de computador como sendo um conjunto de instruções, seria mais o menos assim:

você direciona uma ordem para o computador e o mesmo executa uma determinada tarefa.

Analise se as afirmativas abaixo fazem parte das regras de criação de um programa de computador

I- Definir e analisar o problema a ser solucionado.

II- Criar um algoritmo ou um diagrama de fluxo.

III- Realizar o pseudocódigo.

De acordo com a sua análise responda a alternativa correta:

a) Somente a afirmação I está correta.

b) As afirmações I, II e III estão corretas.

c) Somente as afirmações I, II estão corretas.

d) Somente as afirmações II e III estão corretas.

e) Somente as afirmações I, III estão corretas.

**Resposta: letra b)** Analisar o problema, montar o algoritmo/fluxograma e escrever o pseudocódigo são etapas da criação de um programa.

**Questão 2**

As variáveis são locais reservados na memória para armazenamento dos dados, cada uma possui um nome próprio para sua identificação. Existe um tipo variável para cada representação da informação, não podendo assim, um determinado tipo de variável, ser usada em situações controversas.

De acordo com o texto acima, responda a alternativa correta:

a) Variável do tipo inteiro armazena os números inteiros somente positivos e as variáveis do tipo real permite armazenar valores de pontos flutuantes e com frações.

b) Variável do tipo inteiro armazena os números inteiros (negativos ou positivos) e as variáveis do tipo real permite armazenar somente valores de pontos flutuantes.

c) Variável do tipo inteiro armazena os números inteiros (negativos ou positivos) e as variáveis do tipo real permite armazenar valores de pontos flutuantes e com frações.

d) Variável do tipo inteiro armazena os números flutuante e as variáveis do tipo real permite armazenar valores inteiros.

e) Variável do tipo inteiro armazena os números inteiros (negativos ou positivos) e as variáveis do tipo real permite armazenar valores de pontos flutuantes com frações e caracteres.

**Resposta: letra c)** Inteiro aceita positivos e negativos (sem casas decimais) e o real aceita números com casas decimais.

**Questão 3**

Analise a aplicação abaixo da formatação da função printf():

printf (“O resultado final das aplicações foram %f”, result); Perceba que o valor da variável “result” será posicionado no local do “%f” Porque “%f” é uma formatação para um dado do tipo flutuante.

Analise a asserção acima e responda a alternativa correta:

a) A primeira afirmação está correta e a segunda não justifica com a primeira.

b) A primeira afirmação está correta e complementa a segunda.

c) A primeira afirmação está incorreta e a segunda está correta.

d) A primeira e a segunda afirmação estão corretas, porém não se justificam.

e) A primeira e a segunda afirmação estão incorretas.

**Resposta: letra b)** O `%f` marca onde o valor de `result` vai aparecer justamente porque é o formato de ponto flutuante, então a segunda frase complementa a primeira.

---

## Unidade 2

**Constantes, variáveis e operações**

### Seção 2.1: Constantes, variáveis e tipos primitivos

#### Sem medo de errar

> A empresa em que você atua contratou, recentemente, jovens programadores e ficou sob sua responsabilidade treiná-los. Para que a equipe se aproprie adequadamente do conhecimento, o primeiro passo é apresentar-lhes os conceitos de variáveis e constantes, bem como o que é um dado primitivo e quais tipos existem na linguagem C. Esses tipos são os mesmos de outra linguagem, por exemplo, Java? Como é possível saber quanto espaço uma variável ocupa na memória? Todos as variáveis de tipo primitivo ocupam o mesmo espaço na memória? Você deverá criar um documento digital, em forma de slides, contendo esses conceitos, bem como uma lista com os tipos de dados primitivos que podem ser utilizados. Não se esqueça de apresentar exemplos de uso para cada tipo de dado.

**Resposta:**

Organizei o documento como um roteiro de slides.

**Slide 1: Variável e constante.** Variável é um espaço na memória com nome e tipo, cujo valor pode mudar. Constante é um valor que não muda durante a execução (`#define` ou `const`).

**Slide 2: Tipos primitivos em C e Java**

| Tipo em C | Tipo em Java | Exemplo em C |
|---|---|---|
| `char` | `char` / `byte` | `char letra = 'M';` |
| `int` | `int` | `int idade = 18;` |
| `float` | `float` | `float salario = 2500.0;` |
| `double` | `double` | `double pi = 3.14159265;` |
| `_Bool` (`stdbool.h`) | `boolean` | `bool ativo = true;` |

**Slide 3: São iguais nas duas?** Não totalmente. Em Java o tamanho é fixo (`int` sempre 4 bytes, `char` 2 bytes). Em C depende do compilador e da máquina (`char` é 1 byte).

**Slide 4: Espaço na memória.** Cada tipo ocupa um espaço diferente, e o `sizeof` mostra quanto:

```c
#include <stdio.h>

int main(void)
{
    int x = 10;
    float peso = 75.5;
    double altura = 1.75;
    char genero = 'M';

    printf("int    x = %d -> %zu bytes\n", x, sizeof(x));
    printf("float  peso = %.1f -> %zu bytes\n", peso, sizeof(peso));
    printf("double altura = %.2f -> %zu bytes\n", altura, sizeof(altura));
    printf("char   genero = %c -> %zu byte\n", genero, sizeof(genero));
    return 0;
}
```

#### Avançando na prática

> Uma empresa desenvolvedora de games lhe contratou para implementar um novo jogo de tabuleiro com dados (tudo de forma digital). Esse jogo será executado em um ambiente online com dois jogadores. O avanço de cada participante depende do valor tirado pelo outro, por exemplo, após lançar o dado, o jogador A tira 2 no dado, então será o jogador B quem andará duas casas no tabuleiro. Crie um programa em C que armazene o valor tirado por cada jogador e faça a troca dos valores, imprimindo na tela quantas casas cada um terá que avançar. Existem duas regras para a implementação:
> 
> - O valor tirado pelo jogador A, deverá ser guardado na variável jogadorA e a quantidade de casas que ele andará deverá ser impressa usando a mesma variável.
> 
> - O valor tirado pelo jogador B, deverá ser guardado na variável jogadorB e a quantidade de casas que ele andará deverá ser impressa usando a mesma variável.

**Resposta:**

```c
#include <stdio.h>

int main(void)
{
    int jogadorA, jogadorB, aux;

    printf("Valor tirado pelo jogador A: ");
    scanf("%d", &jogadorA);
    printf("Valor tirado pelo jogador B: ");
    scanf("%d", &jogadorB);

    aux = jogadorA;
    jogadorA = jogadorB;
    jogadorB = aux;

    printf("Jogador A anda %d casas\n", jogadorA);
    printf("Jogador B anda %d casas\n", jogadorB);
    return 0;
}
```

#### Faça valer a pena

**Questão 1**

Variáveis são usadas para guardar valores temporariamente na memória de trabalho. A linguagem C oferece recursos para que seja possível conhecer o endereço de memória que foi alocado. Durante a execução de um programa, uma variável pode assumir qualquer valor desde que esteja de acordo com o tipo que foi especificado na sua criação.

A respeito dos tipos primitivos de variáveis, escolha a opção correta.

a) Todas as linguagens de programação possuem os mesmos tipos primitivos de dados.

b) Para todos os tipos primitivos na linguagem C são alocados os mesmos espaços na memória.

c) Os valores numéricos podem ser armazenados em tipos primitivos inteiros ou de ponto flutuante.

d) O número 10 é inteiro e por isso não pode ser guardado em uma variável primitiva do tipo float.

e) O número 12.50 é decimal e por isso não pode ser guardado em uma variável primitiva do tipo int, pois gera um erro de compilação.

**Resposta: letra c)** Valores numéricos podem ir em tipos inteiros ou de ponto flutuante. A letra **e** está errada porque em C o 12.50 seria só truncado para 12, sem erro.

**Questão 2**

Constantes são usadas para guardar temporariamente valores fixos na memória de trabalho. O valor armazenado em uma constante não pode ser alterado em tempo de execução e essa é a principal diferença com relação às variáveis. Na linguagem C, existem algumas constantes já definidas na biblioteca math.h.

A respeito das constantes na linguagem C, escolha a opção correta.

a) Valores constantes podem ser declarados usando o comando #define <nome> <valor>.

b) O comando const int a = 10, alocará um espaço de 1 byte para a constante a.

c) O comando const int a = 13.4, resultará em um erro de compilação.

d) A constante MPI é usada para referenciar o valor do pi.

e) A constante definida pelo comando #define g 9.8 ocupará 4 bytes na memória.

**Resposta: letra a)** `#define NOME valor` é uma das formas de declarar constante em C. O nome certo do pi na `math.h` costuma ser `M_PI`, e não `MPI`.

**Questão 3**

A linguagem C de programação utiliza especificadores de formato para identificar o tipo de valor guardado nas variáveis e constantes. Eles devem ser usados tanto para leitura de um valor, como para a impressão. Quando um programa é executado, o compilador usa esses elementos para fazer as devidas referências e conexões, por isso o uso correto é fundamental para os resultados.

Considerando o código apresentado, analise as asserções e escolha a opção correta.

```c
#include<stdio.h>
void main(){
    int idade = 0;
    float salario = 0;
    char a_letra = 'a';
    char A_letra = 'A';
}
```

I- O comando `scanf("%f",&idade);` guardará o valor digitado na variável idade.

II- O comando `printf("%d",a_letra);` imprimirá a letra a na tela.

III- O comando `printf("%c",A_letra);` imprimirá a letra A na tela.

a) Somente a alternativa I está correta.

b) Somente a alternativa II está correta.

c) Somente as alternativas I e II estão corretas.

d) Somente a alternativa III está correta.

e) Somente as alternativas II e III estão corretas.

**Resposta: letra d)** Só a III. Na I o formato `%f` não serve para `int`, e na II o `%d` imprime o código ASCII da letra (97).

### Seção 2.2: Tipos compostos e ponteiros

#### Sem medo de errar

> Continuando o trabalho com o treinamento dos jovens programadores, agora que você apresentou para a equipe quais tipos de dados primitivos podem ser utilizados em um sistema computacional, você deve apresentar os dados compostos na linguagem C. Nessa fase, você deve começar a tornar o conteúdo mais prático, a fim de possibilitar que a equipe comece a se familiarizar com uma das linguagens de programação mais utilizadas no mercado. Para que os jovens programadores se apropriem desse conhecimento, crie uma variável composta heterogênea que armazene dados de um cliente. Os dados a serem armazenados são: nome, idade, email, cpf e renda mensal. Com a estrutura criada, como os dados podem ser acessados para leitura e escrita? É possível armazenar dados de quantos clientes? Qual recurso poderia ser utilizado para armazenar os dados de 100 clientes?

**Resposta:**

Usei uma `struct`, que junta dados de tipos diferentes. Os campos são acessados com o ponto (`cliente.nome`). Uma variável guarda um cliente; para 100 clientes basta um vetor `struct Cliente clientes[100];`.

```c
#include <stdio.h>
#include <string.h>

struct Cliente {
    char nome[60];
    int idade;
    char email[60];
    char cpf[15];
    float renda;
};

void lerTexto(char *destino, int tamanho)
{
    fgets(destino, tamanho, stdin);
    destino[strcspn(destino, "\n")] = '\0';
}

int main(void)
{
    struct Cliente c;

    printf("Nome: ");
    lerTexto(c.nome, sizeof(c.nome));
    printf("Idade: ");
    scanf("%d", &c.idade);
    getchar();
    printf("E-mail: ");
    lerTexto(c.email, sizeof(c.email));
    printf("CPF: ");
    lerTexto(c.cpf, sizeof(c.cpf));
    printf("Renda mensal: ");
    scanf("%f", &c.renda);

    printf("\nNome: %s\nIdade: %d\nE-mail: %s\nCPF: %s\nRenda: R$ %.2f\n",
           c.nome, c.idade, c.email, c.cpf, c.renda);
    return 0;
}
```

#### Avançando na prática

> Você foi designado para implementar um programa para o setor de produção de uma empresa. O setor precisa de um programa em linguagem C que armazene a temperatura de 3 máquinas. O operador das máquinas fará a leitura da temperatura, duas vezes ao dia e digitará no programa o código da máquina e as temperaturas. Como você implementará a solução?

**Resposta:**

Combinei `struct` com vetor e usei `for` para não repetir o mesmo código três vezes.

```c
#include <stdio.h>

struct Maquina {
    int codigo;
    float temperatura[2];
};

int main(void)
{
    struct Maquina m[3];
    int i;

    for (i = 0; i < 3; i++) {
        printf("Codigo da maquina %d: ", i + 1);
        scanf("%d", &m[i].codigo);
        printf("Duas temperaturas: ");
        scanf("%f %f", &m[i].temperatura[0], &m[i].temperatura[1]);
    }

    for (i = 0; i < 3; i++) {
        printf("Maquina %d: %.1f e %.1f\n", m[i].codigo,
               m[i].temperatura[0], m[i].temperatura[1]);
    }
    return 0;
}
```

#### Faça valer a pena

**Questão 1**

“Variáveis indexadas, ao contrário das variáveis tradicionais, armazenam mais de um valor de mesmo tipo, e são úteis para a manipulação de séries de valores semelhantes, sejam elas uni ou multidimensionais” (SOFFNER, 2013, p. 87).

A respeito das variáveis indexadas, analise as asserções abaixo e escolha a opção correta.

I – Para armazenar a idade de 15 pessoas em uma variável indexada, precisamos alocar 16 posições, pois o compilador reserva o último espaço para o caractere “\0”.

II – Para armazenar um valor na última posição de uma variável indexada unidimensional com tamanho 10, devemos atribuir o valor ao índice 9 da variável.

III - Para armazenar um valor na primeira posição de uma variável indexada unidimensional com tamanho 8, devemos atribuir o valor ao índice 1 da variável.

a) Somente a afirmação I está correta.

b) Somente a afirmação II está correta.

c) Somente a afirmação III está correta.

d) Somente as afirmações I e II estão corretas.

e) Somente as afirmações II e III estão corretas.

**Resposta: letra b)** Vetor de tamanho 10 vai do índice 0 ao 9. O `\0` só é necessário em strings, e a primeira posição é o índice 0.

**Questão 2**

A formação de uma palavra ou frase é feita a partir de uma cadeia de caracteres. No mundo da programação, essa estrutura é conhecida por string e pode ser usada em todas as linguagens. Na linguagem C, uma string é criada a partir de um vetor de caracteres, por meio do comando char <variavel>[tamanho];

A respeito dos vetores de caracteres em C, escolha a opção correta.

a) A atribuição do valor pode ser feita no momento da criação usando a sintaxe char nome[20]= {“Joao”, “da Silva”};

b) A atribuição do valor pode ser feita no momento da criação usando a sintaxe char nome[20]= ‘J’, ‘o’, ‘a’, ‘o’;

c) Ao criar uma string, não pode ser atribuído um valor.

d) A função scanf(“%s”,variavel”) pode ser usada somente para palavras simples.

e) A função fgets(variavel,tamanho,fluxo) pode ser usada somente para palavras compostas ou frases.

**Resposta: letra d)** O `scanf` com `%s` para no primeiro espaço, então só pega uma palavra.

**Questão 3**

Ponteiro é um tipo especial de variável usado para armazenar endereços de memória. Esse recurso deu origem ao que se chama de “passagem por valor” e “passagem por referência” em linguagens como Java e C#. Em C, os ponteiros são usados para dar suporte a funções de alocação de memória, proporcionando a criação de programas complexos.

Considere o seguinte código em C:

```c
1. #include<stdio.h>
 2. main(){
 3.   int x = 10;
 4.   int *pX= &x;
 5.   printf("%x",&x);
 6.   printf("%d",x);
 7.   printf("%p",pX);
 8.   printf("%d",*pX);
 9.   printf("%p",&pX);
10. }
```

Considerando o código apresentado, escolha a opção correta.

a) A linha 5 imprimirá o endereço do ponteiro.

b) A linha 9 imprimirá o endereço a que o ponteiro aponta.

c) A linha 8 imprimirá o conteúdo armazenado na variável x.

d) A linha 6 imprimirá o conteúdo do ponteiro.

e) A linha 7 imprimirá o endereço do ponteiro.

**Resposta: letra c)** `pX` guarda o endereço de `x`, então `*pX` mostra o conteúdo de `x` (10).

### Seção 2.3: Operações e expressões

#### Sem medo de errar

> Parabéns pelo trabalho! Sua equipe já está dominando os tipos de dados que podem ser utilizados em um sistema computacional, bem como já sabem como declará-los e guardá-los temporariamente em variáveis. Entretanto, a essência de um computador consiste em receber os dados, processá-los e exibir os resultados. Logo, chegou o momento de ensinar sua equipe a processar os dados por meio de operações e expressões matemáticas, e a combiná-las usando operadores lógicos. Para que o treinamento continue contribuindo com o aperfeiçoamento teórico e prático, crie um programa em C que calcule a quantidade média de veículos registrados no estado de São Paulo em cada ano, usando os dados da Tabela 2.4. Qual a média de veículos registrados em 2014? E em 2015 e 2016? Conseguimos saber qual ano obteve a maior média? Existe outra forma de comparar os dados? O programa criado deve ser mostrado a toda equipe.
> 
> | Tipo de veículo | 2014 | 2015 | 2016 |
> |---|---|---|---|
> | Carro | 16.319.979 | 16.834.629 | 17.247.123 |
> | Moto | 4.133.366 | 4.268.872 | 4.378.772 |
> | Caminhão | 658.713 | 664.617 | 669.056 |
> 
> *Fonte: IBGE (2018).*

**Resposta:**

```c
#include <stdio.h>

int main(void)
{
    int a2014[3] = {16319979, 4133366, 658713};
    int a2015[3] = {16834629, 4268872, 664617};
    int a2016[3] = {17247123, 4378772, 669056};

    double m2014 = (a2014[0] + a2014[1] + a2014[2]) / 3.0;
    double m2015 = (a2015[0] + a2015[1] + a2015[2]) / 3.0;
    double m2016 = (a2016[0] + a2016[1] + a2016[2]) / 3.0;

    printf("Media 2014: %.2f\n", m2014);
    printf("Media 2015: %.2f\n", m2015);
    printf("Media 2016: %.2f\n", m2016);

    printf("2014 foi a maior? %d\n", m2014 > m2015 && m2014 > m2016);
    printf("2015 foi a maior? %d\n", m2015 > m2014 && m2015 > m2016);
    printf("2016 foi a maior? %d\n", m2016 > m2014 && m2016 > m2015);
    return 0;
}
```

| Ano | Média por tipo de veículo |
|---|---|
| 2014 | 7.037.352,67 |
| 2015 | 7.256.039,33 |
| 2016 | 7.431.650,33 |

**2016** teve a maior média. Outra forma de comparar seria pelo total de cada ano ou pelo crescimento percentual de um ano para o outro.

#### Avançando na prática

> Uma pizzaria lhe procurou, pois gostaria de automatizar seu caixa. A princípio, foi lhe solicitado apenas implementar um cálculo simples, em que dado o valor total da conta de uma mesa, o programa divide esse valor pela quantidade de integrantes na mesa e calcula o desconto concedido. O programa deve receber como dados o valor da conta, a quantidade de pessoas e o percentual de desconto (%). Com os dados no programa, como deverá ser feito o cálculo do valor total da conta com o desconto e valor que cada pessoa deverá pagar?

**Resposta:**

```c
#include <stdio.h>

int main(void)
{
    float conta, desconto, total;
    int pessoas;

    printf("Valor da conta: ");
    scanf("%f", &conta);
    printf("Quantidade de pessoas: ");
    scanf("%d", &pessoas);
    printf("Desconto (%%): ");
    scanf("%f", &desconto);

    total = conta - (conta * desconto / 100);

    printf("Total com desconto: R$ %.2f\n", total);
    printf("Valor por pessoa: R$ %.2f\n", total / pessoas);
    return 0;
}
```

#### Faça valer a pena

**Questão 1**

Todo sistema computacional é construído para se obter alguma solução automatizada. Uma das áreas promissoras da computação é a mineração de dados, que, como o nome sugere, se refere a um determinado montante de dados e o modo como eles podem ser minerados para gerar informações de valor. Dentro do processamento de informações, os operadores matemáticos, relacionais e lógicos são essenciais, pois são a base do processo.

Considerando o comando resultado = a + b * (c – b) / a, e os valores a = 2, b = 3 e c = 5 . Escolha a opção correta.

a) O valor em resultado será 5.

b) O valor em resultado será 10.

c) O valor em resultado será 6.

d) O valor em resultado será 7.

e) O valor em resultado será 8.

**Resposta: letra a)** Primeiro o parêntese (5 - 3 = 2), depois 3 * 2 = 6, 6 / 2 = 3 e por fim 2 + 3 = **5**.

**Questão 2**

Considerando o comando printf("%d",((a > b) || (b < c) && (c < b)));, é correto afirmar que:

I – O resultado será um para a = 30, b = 20, c = 10

PORQUE

II – Para a expressão lógica proposta, basta que uma das condições seja verdadeira.

Assinale a alternativa correta

a) As afirmações I e II são verdadeiras, e a segunda é uma justifica válida da primeira.

b) As afirmações I e II são verdadeiras, mas a segunda não é uma justifica válida da primeira.

c) Somente a afirmação I é verdadeira.

d) Somente a afirmação II é verdadeira.

e) As afirmações I e II não são verdadeiras.

**Resposta: letra c)** O resultado é mesmo 1, porque `a > b` é verdadeiro. Mas a II é falsa: o `&&` é avaliado antes do `||`, então `c < b` sozinho ser verdadeiro não bastaria.

**Questão 3**

Algumas soluções em software necessitam de alocação dinâmica de memória. Nesses casos, é comum utilizar estruturas de dados chamadas de listas, filas, pilhas, árvores e grafos (EDELWEISS; GALANTE, 2009). Para a alocação dinâmica, usam-se funções da biblioteca <stdlib.h>, tais como a função malloc(tamanho).

```c
1. #include<stdlib.h>
2. struct automovel{
3.   char modelo[20];
4.   int ano;
5. };
6. main(){
7.   struct automovel auto1;
8.   malloc(sizeof(auto1));
9. }
```

Considerando o código apresentado, escolha a alternativa correta:

a) Esse código não pode ser executado.

b) A função malloc() alocará 4 bytes na memória.

c) A função malloc() alocará 20 bytes na memória.

d) A função malloc() alocará 24 bytes na memória.

e) A função malloc() alocará 0 bytes na memória.

**Resposta: letra d)** A struct tem `char[20]` (20 bytes) + `int` (normalmente 4 bytes) = 24 bytes.

---

## Unidade 3

**Estruturas de decisão e repetição**

### Seção 3.1: Estruturas de decisão

#### Sem medo de errar

> Diante de tal situação, voltaremos as nossas atenções à instituição de ensino em que você e seu funcionário (ex-estagiário) prestarão serviço por meio da empresa de software onde vocês trabalham. A instituição de ensino está passando por um processo de otimização nas suas atividades e colocou o seguinte desafio para vocês: realizarem um programa em linguagem C que calculasse o valor do salário bruto, levando em consideração os descontos de INSS e Imposto de Renda (Tabelas 3.1 e 3.2). Para efeito de documentação, ao final da compilação do programa, devem realizar um relatório com o código fonte.

**Resposta:**

Usei as tabelas 3.1 e 3.2 do livro, aplicando a alíquota sobre o salário inteiro, como o exercício pede. Na vida real o cálculo é progressivo e as tabelas mudam.

| Salário (INSS) | Alíquota |
|---|---|
| até 1.693,72 | 8% |
| 1.693,73 a 2.822,90 | 9% |
| 2.822,91 a 5.646,80 | 11% |
| acima de 5.646,80 | R$ 621,04 fixo |

| Salário (IR) | Alíquota |
|---|---|
| até 1.903,98 | isento |
| 1.903,99 a 2.826,65 | 7,5% |
| 2.826,66 a 3.751,05 | 15% |
| 3.751,06 a 4.664,68 | 22,5% |
| acima de 4.664,68 | 27,5% |

```c
#include <stdio.h>

int main(void)
{
    double salario, inss, ir, liquido;

    printf("Salario bruto: ");
    scanf("%lf", &salario);

    if (salario <= 1693.72)
        inss = salario * 0.08;
    else if (salario <= 2822.90)
        inss = salario * 0.09;
    else if (salario <= 5646.80)
        inss = salario * 0.11;
    else
        inss = 621.04;

    if (salario <= 1903.98)
        ir = 0;
    else if (salario <= 2826.65)
        ir = salario * 0.075;
    else if (salario <= 3751.05)
        ir = salario * 0.15;
    else if (salario <= 4664.68)
        ir = salario * 0.225;
    else
        ir = salario * 0.275;

    liquido = salario - inss - ir;

    printf("INSS: R$ %.2f\nIR: R$ %.2f\nSalario liquido: R$ %.2f\n",
           inss, ir, liquido);
    return 0;
}
```

#### Avançando na prática

> Na dinâmica do dia a dia de uma pizzaria, você resolveu realizar um programa em linguagem C para que em cada dia da semana fosse ofertado um desconto aos seus clientes. Seria mais o menos assim: na segunda-feira, o desconto seria de 30% no valor da pizza; na terça, 40%; na quarta, a pizza é em dobro; na quinta, 20% de desconto; na sexta, 10%; no sábado não haverá desconto; e no domingo, ganha-se o refrigerante. Existem várias formas de criar esse programa em linguagem C, certo? Qual maneira você escolheria par criar esse programa?

**Resposta:**

Escolhi o `switch-case`, porque são opções fixas (os dias da semana).

```c
#include <stdio.h>

int main(void)
{
    int dia;

    printf("Dia (1=Domingo ... 7=Sabado): ");
    scanf("%d", &dia);

    switch (dia) {
        case 1: printf("Ganha o refrigerante\n"); break;
        case 2: printf("30%% de desconto\n"); break;
        case 3: printf("40%% de desconto\n"); break;
        case 4: printf("Pizza em dobro\n"); break;
        case 5: printf("20%% de desconto\n"); break;
        case 6: printf("10%% de desconto\n"); break;
        case 7: printf("Sem desconto\n"); break;
        default: printf("Dia invalido\n");
    }
    return 0;
}
```

#### Faça valer a pena

**Questão 1**

Podemos dizer que o comando “else” é uma forma de negar o que foi colocado em uma situação do comando “if”. Sendo assim, “else” é o caso contrário do comando “if”.

Funciona da seguinte forma:

```c
if <(condição)>
{
    <conjunto de comandos>;
}
else
{
    <conjunto de comandos>;
}
```

Assinale a alternativa que melhor se compõe à contextualização acima:

a) Para cada “else” é necessário um “if” anterior, no entanto, nem todos os “ifs” precisam de um “else”.

b) Para cada “else” é necessário um “if” anterior, sendo assim, todos os “ifs” precisam de um “else”.

c) Vários “ifs” precisam de um único “else” dentro de uma condição.

d) Para cada “if” é necessário um “else” para completar uma condição.

e) Podemos dizer que o comando “else” é a afirmação de um comando “if”.

**Resposta: letra a)** Todo `else` precisa de um `if` antes, mas o `if` pode existir sozinho.

**Questão 2**

A estrutura condicional encadeada, também é conhecida como ifs aninhados, segundo Schildt (1997), é um comando if que é o objeto de outros if e else. Em resumo, um comando else sempre estará ligado ao comando if de seu nível de aninhamento.

Assinale a alternativa que corresponde à sintaxe da estrutura condicional encadeada:

a)

```c
if (condição) comando;
if (condição) comando;
else(condição) comando;
else comando;
```

b)

```c
if (condição) comando;
else
    if (condição) comando;
    else(condição) comando;
    else comando;
```

c)

```c
if (condição) comando;
else
    if (condição) comando;
```

d)

```c
else (condição) comando;
if (condição) comando;
else(condição) comando;
```

e)

```c
if (condição) comando;
else
    else (condição) comando;
    else(condição) comando;
    else comando;
```

**Resposta: letra c)** É a única alternativa com sintaxe válida: um `if` dentro do `else`. As outras colocam condição no `else`, o que não existe em C.

**Questão 3**

A Estrutura Condicional de Seleção de Casos, “switch-case”, segundo Schildt (1997, p. 35) “testa sucessivamente o valor de uma expressão contra uma lista de constantes inteiras ou de caractere”, ou seja, quando os valores são avaliados o comando é executado.

Levando em consideração a estrutura condicional de seleção utilizando casos, qual a principal função dos comandos default e break? Assinale a alternativa correta:

a) O comando default é executado quando nenhum dos valores é executado, porém, não é necessariamente obrigatório, já o comando break determina o fim de uma das opções de comando.

b) O comando default é executado quando nenhum dos valores é executado, já o comando break determina o início de uma das opções de comando.

c) O comando default é executado para iniciar um conjunto de comandos, já o comando break determina o fim de uma das opções de comando.

d) O comando default é executado no início das condições de valores, já o comando break determina o início de uma das opções de comando.

e) O comando default é executado quando nenhum dos valores é executado, já o comando break determina o fim de uma das opções de comando.

**Resposta: letra a)** O `default` roda quando nenhum `case` bate (e é opcional). O `break` encerra o `case`.

### Seção 3.2: Repetição condicional (while / do-while)

#### Sem medo de errar

> Pois bem, agora você deverá auxiliar o seu atual funcionário (ex-estagiário) a criar um programa em linguagem C para ajudar a instituição de ensino para a qual vocês prestam serviço. Foi solicitada a elaboração de um programa que receba as notas de um semestre, de uma determinada disciplina. O professor poderá realizar quantas avaliações achar necessário para a composição da nota do aluno e, por fim, deverá apresentar a média final deste aluno. Pense nas soluções e execute o código em um compilador de linguagem C. Apresente o código livre de erros em um documento de texto. Nesse caso específico, qual a melhor solução: usar um teste de repetição no início ou no final? Faça o teste e otimize ao máximo as possíveis soluções para o problema.

**Resposta:**

Aqui o teste no final (`do/while`) é melhor, porque o aluno tem pelo menos uma nota.

```c
#include <stdio.h>

int main(void)
{
    float nota, soma = 0;
    int quantidade = 0;
    char continuar;

    do {
        printf("Digite a nota: ");
        scanf("%f", &nota);
        soma += nota;
        quantidade++;

        printf("Outra nota? (s/n): ");
        scanf(" %c", &continuar);
    } while (continuar == 's' || continuar == 'S');

    printf("Avaliacoes: %d\nMedia final: %.2f\n", quantidade, soma / quantidade);
    return 0;
}
```

#### Avançando na prática

> Muitos gostam de sorvete! Acreditamos que a maioria das pessoas apreciam um bom sorvete, porém, não tem o conhecimento do seu valor nutricional. Para resolver tal situação, você foi contratado por uma sorveteria para elaborar um programa em que os clientes consigam ver os valores nutricionais de cada sorvete que gostariam de consumir. Para solucionar esse problema, existe somente uma forma de programação ou há diversas formas permitidas?

**Resposta:**

Existem várias formas. Usei um `do/while` para repetir o menu até a pessoa escolher sair. Os valores são **exemplos aproximados** (por bola), a sorveteria precisa colocar os dados reais dos produtos.

```c
#include <stdio.h>

int main(void)
{
    int opcao;

    do {
        printf("\n1-Flocos 2-Morango 3-Leite condensado 0-Sair: ");
        if (scanf("%d", &opcao) != 1)
            break;

        switch (opcao) {
            case 1: printf("Flocos: cerca de 130 kcal\n"); break;
            case 2: printf("Morango: cerca de 110 kcal\n"); break;
            case 3: printf("Leite condensado: cerca de 150 kcal\n"); break;
            case 0: printf("Ate mais!\n"); break;
            default: printf("Opcao invalida\n");
        }
    } while (opcao != 0);

    return 0;
}
```

#### Faça valer a pena

**Questão 1**

O comando while executa a rotina de um programa enquanto uma sintaxe do programa for correta. Neste caso, podemos afirmar que:

I - O programa não executará nenhuma repetição (e as ações que ali dentro estiverem programadas) sem antes testar uma condição.

II - Em alguns casos, quando utilizamos teste no início, pode ocorrer o famoso loop infinito.

III - Geralmente usamos o comando while quando não sabemos quantas vezes o laço da condição deve ser repetido.

Assinale a alternativa correta de acordo com as afirmações acima:

a) Somente a afirmação I está correta.

b) As afirmações I e II estão corretas.

c) Somente a afirmação II está correta.

d) As afirmações I, II e III estão corretas.

e) Somente a afirmação III está correta.

**Resposta: letra d)** As três estão certas: o `while` testa antes de executar, pode virar loop infinito se a condição nunca mudar e é usado quando não se sabe o número de repetições.

**Questão 2**

Levando em consideração que precisamos estar atentos para que não ocorra um loop infinito, analise as afirmações abaixo:

I. Contador – é utilizado para controlar as repetições, quando são determinadas.

II. Incremento e decremento – trabalham o número do contador, seja aumentando ou diminuindo.

III. Acumulador – segundo Soffner (2013), irá somar as entradas de dados de cada iteração da repetição, gerando um somatório a ser utilizado quando da saída da repetição.

IV. Condição de parada – utilizada para determinar o momento de parar quando não se tem um valor exato desta repetição.

De acordo com as afirmações apresentadas, assinale a alternativa correta:

a) Somente a afirmação I está correta;

b) As afirmações I, III e IV estão corretas;

c) As afirmações II e III estão corretas;

d) Somente a afirmação IV está correta;

e) As afirmações I, II, III e IV estão corretas.

**Resposta: letra e)** Contador, incremento/decremento, acumulador e condição de parada estão todos descritos corretamente.

**Questão 3**

Segundo Soffner (2013), quando aplicado o comando do/while as ações poderão ser executadas pelo menos uma vez antes do teste condicional. Nesse caso, é possível ter uma sequência de repetição de processos, sendo assim, é possível ter várias opções para a solução de um problema em um programa.

Analise o programa abaixo, que realiza a soma dos números positivos usando repetição com teste no final, e complete as partes que estão faltando no programa.

```c
#include<stdio.h>
int main()
{
    int n;
    int soma = 0;
    _____
    {
        printf("Digite um número positivo para ser somado ou negativo para sair: ");
        scanf("%d", &n);
        ___( n >= 0 )
            soma = soma + n;
    }while( _____ );
    printf("A soma eh %d\n", soma);
    return 0;
}
```

Assinale a alternativa que completa o programa acima:

a) “do”, “if”, “n >= 0”

b) “if”, “n=”, “n=0”

c) “if”, “else”, “n >= 0”

d) “if”, “else”, “n <= 0”

e) “do”, “if”, “n = 0”

**Resposta: letra a)** A estrutura é `do { ... if (n >= 0) ... } while (n >= 0);`.

### Seção 3.3: Repetição determinística (for)

#### Sem medo de errar

> Você e o seu funcionário (ex-estagiário) receberam uma nova missão da instituição de ensino à qual prestam serviços. Eles solicitaram um programa em linguagem C para transformar o sobrenome digitado dos alunos em letras maiúsculas, assim, caso uma pessoa digite o sobrenome do aluno em letras minúsculas, o programa transformará automaticamente em maiúsculas. Após a criação do programa, entregue o código no formato TXT para documentação. E agora? Qual função em linguagem C devemos usar para converter maiúsculas em minúsculas e vice-versa?

**Resposta:**

A função é a `toupper`, da biblioteca `ctype.h` (o contrário é a `tolower`).

```c
#include <stdio.h>
#include <ctype.h>

int main(void)
{
    char sobrenome[50];
    int i;

    printf("Sobrenome do aluno: ");
    fgets(sobrenome, sizeof(sobrenome), stdin);

    for (i = 0; sobrenome[i] != '\0'; i++)
        sobrenome[i] = toupper((unsigned char) sobrenome[i]);

    printf("Convertido: %s", sobrenome);
    return 0;
}
```

Obs.: letras acentuadas podem não ser convertidas dessa forma.

#### Avançando na prática

> Você foi contratado por uma empresa de comunicação para resolver um problema na digitação dos CPFs dos clientes. A questão é que, quando o usuário digita o CPF do cliente com pontos e traço, a indexação e busca são dificultadas, ou seja, pode acontecer um erro de autenticidade. Para resolver esse impasse, você deverá desenvolver um programa para padronizar o formato do CPF, eliminando os pontos e traços digitados pelos usuários. E agora, como resolver essa situação?

**Resposta:**

Percorro o CPF e copio só os dígitos. O vetor de destino tem 12 posições (11 números + `\0`).

```c
#include <stdio.h>
#include <ctype.h>

int main(void)
{
    char entrada[20], cpf[12];
    int i, n = 0;

    printf("CPF (NNN.NNN.NNN-NN): ");
    scanf("%19s", entrada);

    for (i = 0; entrada[i] != '\0' && n < 11; i++) {
        if (!isdigit((unsigned char) entrada[i]))
            continue;
        cpf[n++] = entrada[i];
    }
    cpf[n] = '\0';

    printf("CPF formatado: %s\n", cpf);
    return 0;
}
```

#### Faça valer a pena

**Questão 1**

Segundo Manzano (2013), podemos dizer que o programa abaixo executa as seguintes instruções:

I- Inicia o contador de índice, variável I, como 0 (zero), em um contador até 5.

II- Lê os cinco valores, um a um.

III- Verificar se o elemento é par; se sim, efetuar a soma dos elementos. Apresentar o total de todos os elementos pares da matriz.

```c
#include <stdio.h>
int main(void) {
    int A[5];
    int I, SOMA = 0;
    printf("\nSomatorio de elementos\n\n");
    for (I = 0; I <= 4; I ++)
    {
        printf("Informe um valor para o elemento nr. %2d: ", I);
        scanf("%d", &A[I]);
    }
    for (I = 0; I <= 4; I ++)
        if (A[I] % 2 != 0)
            SOMA += A[I];
    printf("\nA soma dos elementos equivale a: %4d\n\n", SOMA);
    return 0;
}
```

Após a análise do código, selecione a alternativa correta:

a) Somente a afirmação I está correta.

b) As afirmações I e II estão corretas.

c) As afirmações I, II e III estão corretas.

d) Somente a afirmação II está correta.

e) Somente a afirmação III está correta.

**Resposta: letra b)** I e II estão certas. A III não, porque o teste `A[I] % 2 != 0` soma os números **ímpares**.

**Questão 2**

Quando trabalhamos com o comando “for”, podemos encontrar três expressões separadas por ponto e vírgula. A primeira expressão é a Inicialização, que é executada uma única vez, antes de começar o laço. A segunda é a condição final, em que é realizado um teste que determina se a condição é verdadeira ou falsa e, caso seja verdadeira, permanece no laço, caso falsa, encerra o laço e passa para a próxima instrução. A última expressão é executada depois dos comandos. Qual é o nome dado para esta última expressão?

Assinale a alternativa correta:

a) Somatório.

b) Finalização.

c) Processamento.

d) Incremento.

e) Substituição.

**Resposta: letra d)** A terceira expressão do `for` é o incremento (ou decremento).

**Questão 3**

Analise o código do programa abaixo, em que foi utilizada a estrutura de repetição com variável de controle:

```c
1. #include <stdio.h>
 2. main()
 3. {
 4.   int contador; //variável de controle do loop
 5.   for(contador = 1; contador <= 10; contador++)
 6.   {
 7.     printf("%d ", contador);
 8.   }
 9.   return(0);
10. }
```

Analisando o programa acima, qual é a leitura que podemos fazer da linha 5:

a) Na primeira expressão, “contador” tem o seu valor iniciado em “1”. Na segunda expressão, “contador” está condicionado a ser igual a “10”. Na terceira expressão, “contador” será realizado o incrementado de 1 para ao seu valor.

b) Na primeira expressão, “contador” tem o seu valor iniciado em “1”. Na segunda expressão, “contador” está condicionado a ser menor a “10”. Na terceira expressão, “contador” será realizado o incrementado de 1 para ao seu valor.

c) Na primeira expressão, “contador” tem o seu valor iniciado em “1”. Na segunda expressão, “contador” está condicionado a ser maior ou igual a “10”. Na terceira expressão, “contador” será realizado o decremento de 1 para ao seu valor.

d) Na primeira expressão, “contador” tem o seu valor iniciado em “0”. Na segunda expressão, “contador” está condicionado a ser menor ou igual a “10”. Na terceira expressão, “contador” será realizado o incrementado de 2 para ao seu valor.

e) Na primeira expressão, “contador” tem o seu valor iniciado em “1”. Na segunda expressão, “contador” está condicionado a ser menor ou igual a “10”. Na terceira expressão, “contador” será realizado o incrementado de 1 para ao seu valor.

**Resposta: letra e)** Começa em 1, repete enquanto for menor ou igual a 10 e soma 1 a cada volta.

---

## Unidade 4

**Funções e recursividade**

### Seção 4.1: Procedimentos e funções

#### Sem medo de errar

> Você foi contratado por um laboratório de pesquisa, que presta serviço terceirizado, para atuar juntamente com diversos profissionais. Seu primeiro trabalho será com o núcleo de engenheiros civis. Eles receberam uma demanda da construtora local para calcular e escolher qual guindaste deve ser usado em uma determinada construção para levantar as colunas de concreto armado. Eles possuem três tipos de guindastes: G1, G2 e G3. A escolha de qual utilizar depende do peso da peça que será alçado pelo equipamento, que é calculado pela fórmula P = VR , onde P é o peso da coluna, V é o volume e R é a constante utilizada que vale 25kN / m 3 . A regra para escolher o guindaste a ser usado está especificada na Quadro 4.1.
> 
> | Regra | Guindaste |
> |---|---|
> | Peso <= 500 kg | G1 |
> | 500 < Peso <= 1500 kg | G2 |
> | Peso > 1500 kg | G3 |

**Resposta:**

O peso é `P = V × R`, com R = 25 kN/m³. Como a tabela está em kg, considerei 25 kN/m³ como aproximadamente 2500 kg/m³.

```c
#include <stdio.h>

#define DENSIDADE 2500.0  /* kg/m3, equivale a cerca de 25 kN/m3 */

double calcularPeso(void)
{
    double largura, altura, comprimento;

    printf("Largura, altura e comprimento (m): ");
    scanf("%lf %lf %lf", &largura, &altura, &comprimento);

    return largura * altura * comprimento * DENSIDADE;
}

int main(void)
{
    double peso = calcularPeso();

    printf("Peso: %.2f kg\n", peso);

    if (peso <= 500)
        printf("Usar o guindaste G1\n");
    else if (peso > 1500)
        printf("Usar o guindaste G3\n");
    else
        printf("Usar o guindaste G2\n");

    return 0;
}
```

#### Avançando na prática

> Uma empresa está ingressando no mercado de segurança de dados e você foi contratado para implementar um algoritmo que cria senhas automaticamente para os clientes. A ideia é pedir para o usuário digitar uma frase e, a partir da quantidade de letras “a” e “e” encontradas na frase, o algoritmo irá gerar uma senha aleatória.

**Resposta:**

Conto as letras "a" e "e" da frase e uso essa quantidade junto com o horário como semente do `rand()`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <ctype.h>

int gerarSenha(const char *frase)
{
    int i, cont = 0;

    for (i = 0; frase[i] != '\0'; i++) {
        char letra = tolower((unsigned char) frase[i]);
        if (letra == 'a' || letra == 'e')
            cont++;
    }

    srand((unsigned) time(NULL) + cont);
    return 100000 + rand() % 900000;
}

int main(void)
{
    char frase[100];

    printf("Digite uma frase: ");
    fgets(frase, sizeof(frase), stdin);

    printf("Sua senha: %d\n", gerarSenha(frase));
    return 0;
}
```

Obs.: serve para estudo. `rand()` não é seguro para senhas de verdade.

#### Faça valer a pena

**Questão 1**

Dado um certo problema para ser resolvido por meio de um programa, a solução pode ser implementada em blocos de funcionalidades, técnica essa conhecida como dividir para conquistar. A aplicação dessa técnica em uma linguagem de programação pode ser feita por meio de funções ou procedimentos.

A respeito de funções e procedimentos, análise as afirmações a seguir:

I. Funções e procedimentos possuem o mesmo objetivo, ou seja, resolver parte de um problema maior. Ambas técnicas farão o processamento de uma funcionalidade e retornarão um valor para “quem” chamou a subrotina.

II. Em uma função criada para retornar um valor inteiro, o comando return não pode retornar outro tipo de valor.

III. Uma função pode ser invocada quantas vezes for necessário em um programa.

Escolha a alternativa que representa a resposta correta.

a) Somente a afirmação I está correta.

b) Somente a afirmação II está correta.

c) Somente a afirmação III está correta.

d) Somente a afirmação I e II estão corretas.

e) Somente a afirmação II e III estão corretas.

**Resposta: letra e)** II e III. A I está errada porque procedimento não retorna valor. Na II, mesmo que se escreva outro tipo no `return`, o C converte para `int` antes de devolver.

**Questão 2**

Funções são usadas para organizar o código, evitando a repetição de linhas de comandos. Uma boa prática de programação é avaliar se um determinado trecho precisa ser escrito mais de uma vez. Se a resposta for sim, então esse trecho deve ser transformado em uma funcionalidade. Avalie o código a seguir e escolha a opção correta.

```c
#include<stdio.h>
int somar(){
    return 2 + 3.23;
}
int main(){
    int resultado = 0;
    resultado = somar();
    printf("O resultado da funcao e = %d",resultado);
    return 0;
}
```

a) Será impresso na tela “O resultado da funcao e = 5.23”.

b) Será impresso na tela “O resultado da funcao e = 2”.

c) Será impresso na tela “O resultado da funcao e = 3”

d) Será impresso na tela “O resultado da funcao e = 5”

e) Será dado um erro de execução, pois a função espera retornar um int, e está sendo retornado um número real.

**Resposta: letra d)** 2 + 3.23 = 5.23, mas a função é `int`, então a parte decimal é cortada e sai 5.

**Questão 3**

Vetores são estruturas de dados estáticas, ou seja, não são redimensionadas em tempo de execução. Uma vez criadas com tamanho N, esse tamanho se mantém fixo. Para criar uma função que retorna um vetor é preciso recorrer ao uso de ponteiros. Avalie o código a seguir e escolha a opção correta.

```c
#include<stdio.h>
int* retornarVetor(){
    static int v[10];
    int a;
    for(a = 0; a < 10; ++a) {
        v[a] = 2 * a;
    }
    return v;
}
int main(){
    int *p;
    p = retornarVetor();
    printf("Valor = %d",*(p + 2));
    return 0;
}
```

a) Será impresso na tela “Valor = 0”.

b) Será impresso na tela “Valor = 2”.

c) Será impresso na tela “Valor = 4”.

d) Será impresso na tela “Valor = 6”.

e) Será impresso na tela “Valor = 8”.

**Resposta: letra c)** `v[a] = 2 * a`, e `*(p + 2)` é o mesmo que `v[2]`, que vale 4.

### Seção 4.2: Escopo e passagem de parâmetros

#### Sem medo de errar

> Dando continuidade ao seu trabalho no laboratório de pesquisa multidisciplinar, após construir com êxito o programa para a equipe de engenharia civil, agora você trabalhará com o núcleo de química. Em uma reação química, a proporção entre os reagentes define o resultado. Nesse contexto, dados dois componentes químicos, A e B, a sua mistura resultará em um terceiro ( A + B → C ) . O núcleo foi procurado para otimizar as condições em uma reação chamada de proteção. Para obter a otimização, é preciso variar as condições do experimento, ou seja, usar diferentes massas dos compostos. Um mol do composto A possui massa 321,43 g e um mol de B possui massa 150,72 g. Você precisa criar uma função que facilite o cálculo dos químicos, ou seja, a partir de diferentes combinações de massa, o programa calculará a massa final do composto. Além do cálculo, seu programa deverá exibir os resultados das combinações da Quadro 4.8, pois estes valores são usados como referência pelos químicos.
> 
> | mol de A | mol de B | mol de C |
> |---|---|---|
> | 1,2 | 1,0 | ? |
> | 1,4 | 1,0 | ? |
> | 1,0 | 1,6 | ? |

**Resposta:**

A função recebe os mols de A e B e devolve a massa: `mA × 321,43 + mB × 150,72`. Considerei que os reagentes são totalmente incorporados ao produto, como o enunciado sugere.

```c
#include <stdio.h>

float calcularMassa(float a, float b)
{
    return a * 321.43f + b * 150.72f;
}

int main(void)
{
    float a, b, resultado;

    printf("Referencias:\n");
    printf("1.2 : 1.0 -> %.2f g\n", calcularMassa(1.2f, 1.0f));
    printf("1.4 : 1.0 -> %.2f g\n", calcularMassa(1.4f, 1.0f));
    printf("1.0 : 1.6 -> %.2f g\n", calcularMassa(1.0f, 1.6f));

    printf("\nMols de A e de B: ");
    scanf("%f %f", &a, &b);

    resultado = calcularMassa(a, b);
    printf("Massa: %.2f g\n", resultado);
    return 0;
}
```

| mol de A | mol de B | massa de C (g) |
|---|---|---|
| 1,2 | 1,0 | 536,44 |
| 1,4 | 1,0 | 600,72 |
| 1,0 | 1,6 | 562,58 |

#### Avançando na prática

> Você foi contratado por uma agência de créditos pessoais para implementar um programa que calcula o total de rendimentos (usando juros simples) que um cliente terá em determinado investimento. O cliente informará o valor que pretende investir, qual o plano e quanto tempo pretende deixar o dinheiro investido. No “plano A”, o rendimento é de 2%, porém, o cliente não pode solicitar o resgate antes de 24 meses. Já no “plano B”, o rendimento é de 0,8% e o tempo mínimo para resgate é de 12 meses. Faça um programa que peça as informações para o usuário e, a partir de uma função, calcule o rendimento que o cliente terá.

**Resposta:**

Juros simples: `j = C × i × t`, considerando as taxas como mensais.

```c
#include <stdio.h>
#include <ctype.h>

float calcularRendimento(float valor, char plano, int meses)
{
    if (plano == 'A' && meses >= 24)
        return valor * 0.02f * meses;
    if (plano == 'B' && meses >= 12)
        return valor * 0.008f * meses;
    return -1;
}

int main(void)
{
    char plano;
    float valor, rendimento;
    int meses;

    printf("Plano (A/B): ");
    scanf(" %c", &plano);
    printf("Valor investido: ");
    scanf("%f", &valor);
    printf("Meses: ");
    scanf("%d", &meses);

    rendimento = calcularRendimento(valor, toupper((unsigned char) plano), meses);

    if (rendimento < 0)
        printf("Plano invalido ou prazo menor que o minimo\n");
    else
        printf("Rendimento: R$ %.2f\n", rendimento);
    return 0;
}
```

#### Faça valer a pena

**Questão 1**

O uso de funções permite criar programas mais organizados, sem repetição de códigos e ainda com possibilidade de reutilização, pois, caso você implemente uma função de uso comum, poderá compartilhá-la com outros desenvolvedores. Em linguagens do paradigma orientado a objetos, as funções são chamadas de métodos, mas o princípio de construção e funcionamento é o mesmo.

A respeito das funções, analise cada uma das afirmativas e determine se é verdadeira ou falsa.

I - ( ) Funções que retornar um valor do tipo float, só podem receber como parâmetros valores do mesmo tipo, ou seja, float.

II - ( ) Funções que trabalham com passagem de parâmetros por referência, não criam cópias das variáveis recebidas na memória.

III - ( ) Funções que trabalham com passagem de parâmetros por valor criam cópias das variáveis recebidas na memória.

a) I – V; II – V; III – V.

b) I – V; II – F; III – V.

c) I – F; II – V; III – V.

d) I – F; II – F; III – V.

e) I – F; II – V; III – F.

**Resposta: letra c)** I é falsa (os parâmetros podem ser de outros tipos), II e III são verdadeiras.

**Questão 2**

Além de retornar valores, as funções também podem receber parâmetros de “quem” a chamou. Essa técnica é muito utilizada e pode economizar na criação de variáveis ao longo da função principal. Os tipos de parâmetros que uma função/procedimento pode receber são classificados em passagem por valor e passagem por referência.

Análise o código a seguir e escolha a opção que contém o que será impresso na linha 11.

```c
1. #include<stdio.h>
 2. int pensar(int a, int b){
 3.   a = 11;
 4.   b = 12;
 5.   return 0;
 6. }
 7. int main(){
 8.   int a = -11;
 9.   int b = -12;
10.   pensar(a,b);
11.   printf("\n a = %d e b = %d",a,b);
12.   return 0;
13. }
```

a) a = -11 e b = -12.

b) a = 11 e b = 12.

c) a = -11 e b = 12.

d) a = 11 e b = -12.

e) Será dado um erro de compilação.

**Resposta: letra a)** A passagem é por valor: a função só muda as cópias, e no `main` continua -11 e -12.

**Questão 3**

Uma função pode receber parâmetros por valor ou por referência. No primeiro caso, são criadas cópias das variáveis na memória e, nesse caso, o valor original não é alterado. Para trabalhar com passagem por referência é preciso recorrer ao uso de ponteiros, pois são variáveis especiais que armazenam endereços de memória.

Análise o código a seguir e escolha a opção que contém o que será impresso na linha 11.

```c
1. #include<stdio.h>
 2. int pensar(int* a, int* b){
 3.   a = 10;
 4.   b = 20;
 5.   return 0;
 6. }
 7. int main(){
 8.   int a = -30;
 9.   int b = -40;
10.   pensar(&a,&b);
11.   printf("\n a = %d e b = %d",a,b);
12.   return 0;
13. }
```

a) a = -30 e b = -40.

b) a = 10 e b = 20.

c) a = -30 e b = 20.

d) a = 10 e b = -40.

e) Será dado um erro de compilação.

**Resposta: letra a)** Dentro da função o que muda são os ponteiros locais (`a = 10`), e não o conteúdo (`*a = 10`). Então os valores originais continuam. Obs.: compiladores novos (GCC 14 em diante) nem compilam esse código por padrão, por atribuir `int` a ponteiro; a resposta a) é o comportamento dos compiladores mais antigos, que só avisam.

### Seção 4.3: Recursividade

#### Sem medo de errar

> Após trabalhar com a equipe de engenheiros civis e químicos, agora é hora de enfrentar um novo desafio com a equipe de matemáticos do laboratório em que atua. Foi solicitado a você implementar um programa que calcula a raiz quadrada de um número usando o método de aproximações sucessivas de Newton, portanto você deverá entregar o arquivo compilado para que eles possam utilizar. Os matemáticos o ajudaram, fornecendo a fórmula `xₙ = (xₙ₋₁² + n) / (2 · xₙ₋₁)`, onde xₙ é o valor procurado, ou seja, a raiz quadrada. O parâmetro xₙ₋₁ é a raiz anterior calculada pelo método e n é o número que se deseja calcular a raiz. Seu gerente pediu para que utilizasse a técnica de recursividade, portanto o usuário precisa informar o número que deseja calcular. Quais valores precisam ser informados para que o programa execute de maneira correta? O que determinará o término do cálculo? Esse método exige algum tipo de valor específico?

**Resposta:**

O usuário informa um número positivo. O chute inicial é a metade dele e a recursão para quando a diferença entre duas aproximações for menor que 0,001. O valor inicial não pode ser zero, senão há divisão por zero.

```c
#include <stdio.h>
#include <math.h>

double calcularRaiz(double n, double anterior)
{
    double raiz = (anterior * anterior + n) / (2 * anterior);

    if (fabs(raiz - anterior) < 0.001)
        return raiz;

    return calcularRaiz(n, raiz);
}

int main(void)
{
    double numero;

    printf("Numero: ");
    scanf("%lf", &numero);

    if (numero < 0)
        printf("Nao existe raiz real\n");
    else if (numero == 0)
        printf("Raiz: 0\n");
    else
        printf("Raiz: %.4f\n", calcularRaiz(numero, numero / 2));

    return 0;
}
```

Compilar com: `gcc raiz.c -o raiz -lm`

#### Avançando na prática

> Você foi contratado como professor de programação e em conversa com o professor de matemática instrumental, este relatou que os alunos têm dúvidas quanto ao mecanismo para calcular o máximo divisor comum (MDC) e sugeriu que você implementasse essa solução com os alunos, para que eles possam de fato compreender o algoritmo. Como os alunos já têm conhecimento em programação, como você irá implementar a solução?

**Resposta:**

Usei divisões sucessivas (algoritmo de Euclides) com recursão. O caso base é quando o resto é zero.

```c
#include <stdio.h>

int calcularMDC(int a, int b)
{
    if (b == 0)
        return a;
    return calcularMDC(b, a % b);
}

int main(void)
{
    int a, b;

    printf("Dois numeros inteiros positivos: ");
    scanf("%d %d", &a, &b);

    printf("MDC = %d\n", calcularMDC(a, b));
    return 0;
}
```

Exemplo: MDC(16, 24) = 8.

#### Faça valer a pena

**Questão 1**

A recursividade é uma técnica de programação usada para tornar o código mais elegante, organizado, o que pode facilitar a manutenção. Essa técnica, em muitos casos, pode ser usada para substituir uma estrutura de repetição iterativa, por exemplo, uma que use o for.

Analise as asserções a seguir e a relação proposta entre elas.

I. As estruturas de repetição sempre podem ser substituídas por funções recursivas.

PORQUE

II. Uma função recursiva funciona como um laço de repetição, o qual será interrompido somente quando o caso base for satisfeito.

a) As asserções I e II são proposições verdadeiras, e a II é uma justificativa correta da I.

b) As asserções I e II são proposições verdadeiras, mas a II não é uma justificativa correta da I.

c) A asserção I é uma proposição verdadeira, e a II é uma proposição falsa.

d) A asserção I é uma proposição falsa, e a II é uma proposição verdadeira.

e) As asserções I e II são proposições falsas.

**Resposta: letra a)** Todo laço pode ser reescrito como recursão, justamente porque a recursão repete até chegar no caso base.

**Questão 2**

Para criar uma função recursiva, a sintaxe nada difere das funções gerais, portanto, é necessário informar o tipo de retorno, o nome, e se recebe ou não parâmetros. O grande diferencial das funções recursivas e tradicionais é um comando no corpo da função, que invoca a si própria.

Analise o código a seguir e escolha a opção que representa o que será impresso na linha 11.

```c
1. #include<stdio.h>
 2. int somar(int valor){
 3.   if(valor != 0){
 4.     return valor + somar(valor - 1);
 5.   }
 6.   else{
 7.     return valor;
 8.   }
 9. }
10. int main(){
11.   printf("\n Resultado = %d",somar(6));
12.   return 0;
13. }
```

a) Resultado = 21

b) Resultado = 0

c) Resultado = 12

d) Resultado = 6

e) Resultado = 5

**Resposta: letra a)** 6 + 5 + 4 + 3 + 2 + 1 + 0 = 21.

**Questão 3**

A recursividade é uma técnica de programação que deve ser usada com cautela, pois a cada chamada à função novos recursos são alocados na memória, em um processo chamado de empilhamento, que cresce rapidamente com as chamadas, podendo acarretar em um estouro de memória.

A respeito de funções recursivas analise as afirmações e escolha a opção correta.

I. Existe uma classe específica de funções recursivas chamada de recursividade em cauda, que embora possua a mesma sintaxe no corpo da função, o comportamento é diferente das demais funções.

II. Uma função é caracterizada como recursiva em cauda quando a chamada a si mesma é a última operação a ser feita no corpo da função.

III. Em uma função que implementa a recursividade em cauda, a instância que fez a chamada recursiva, depende do resultado da próxima.

IV. O uso da recursividade em cauda torna opcional o uso do caso base, pois a última instância retornará o valor final esperado.

a) I – V; II – V; III – V; IV – F.

b) I – V; II – F; III – F; IV – F.

c) I – F; II – V; III – V; IV – F.

d) I – F; II – F; III – F; IV – V.

e) I – F; II – V; III – F; IV – F.

**Resposta: letra e)** Só a II é verdadeira. Na recursão em cauda nada fica pendente esperando o retorno, e o caso base continua obrigatório.
