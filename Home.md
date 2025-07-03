# 📘 Introdução à Programação em C

A linguagem C tem suas raízes no final da década de 1960 e início da década de 1970, um período de intensa experimentação no desenvolvimento de linguagens de programação e sistemas operacionais. Sua criação está profundamente ligada à evolução do sistema operacional **Unix** e aos esforços de pesquisa nos **Bell Labs**, nos Estados Unidos.

Tudo começou com a linguagem **BCPL (Basic Combined Programming Language)**, desenvolvida em 1966 por **Martin Richards** para facilitar a escrita de compiladores. A partir dela, **Ken Thompson** criou, em 1969, uma linguagem simplificada chamada **B**, usada para programar as primeiras versões do Unix em um computador DEC PDP-7. No entanto, B apresentava limitações, especialmente no que se refere ao suporte para tipos de dados e operações de baixo nível.

Para superar essas restrições, **Dennis Ritchie** desenvolveu a linguagem **C** em 1972, evoluindo diretamente a partir da linguagem B. C introduziu conceitos fundamentais como **tipos de dados explícitos**, **estruturas de controle mais robustas** e **manipulação direta de memória**, mantendo ao mesmo tempo a simplicidade e a eficiência das linguagens anteriores.

Com a linguagem C, os desenvolvedores puderam reescrever o Unix de maneira mais portátil e flexível. Isso marcou um divisor de águas na história da computação, pois o Unix, agora escrito em C, pôde ser adaptado a diferentes arquiteturas de hardware com relativa facilidade — uma inovação notável para a época.

Em 1978, a publicação do livro *The C Programming Language*, de **Brian Kernighan** e **Dennis Ritchie**, ajudou a consolidar a linguagem e popularizá-la fora dos Bell Labs. Este livro introduziu o estilo conhecido como **C K&R**, que se tornou uma espécie de padrão informal.

Na década de 1980, com o crescimento do uso de C em universidades, indústrias e no desenvolvimento de novos sistemas operacionais, surgiu a necessidade de padronização. Isso levou ao estabelecimento do **padrão ANSI C** em 1989 (também conhecido como **C89**), seguido pelo padrão internacional **ISO C** em 1990 (**C90**).

Desde então, a linguagem passou por várias revisões:
- **C99**: adicionou variáveis `bool`, tipos inteiros de largura fixa, declaração de variáveis em qualquer lugar do bloco e outras melhorias;
- **C11**: trouxe suporte para programação concorrente e melhor controle de memória;
- **C18** e **C23**: fizeram pequenas atualizações e correções no padrão.

Apesar de sua idade, C continua sendo uma das linguagens mais influentes e amplamente utilizadas, servindo de base para muitas outras linguagens modernas, como **C++**, **Objective-C**, **C#**, e influenciando até linguagens como **Java** e **Python**.

## Características da linguagem C

Atualmente, existe uma grande variedade de linguagens de programação de alto nível, como BASIC, Pascal, C, C++, Java, entre outras. Todas elas podem ser utilizadas para resolver a maioria dos problemas de programação. No entanto, há várias razões pelas quais a linguagem **C** continua sendo a preferida de muitos programadores:

- **Potência e flexibilidade**: C tem sido empregada em uma ampla gama de aplicações, incluindo o desenvolvimento de sistemas operacionais, editores de texto, gráficos, bancos de dados, compiladores de outras linguagens, entre outros.
- **Popularidade**: há uma enorme disponibilidade de compiladores, bibliotecas, ferramentas de apoio ao desenvolvimento, além de uma comunidade ativa. C é especialmente popular em ambientes UNIX.
- **Portabilidade**: programas escritos em C podem ser compilados e executados em diferentes sistemas com poucas ou nenhuma modificação, graças à padronização promovida pelo **ANSI C**.
- **Simplicidade**: a linguagem possui um conjunto reduzido de palavras-chave, o que facilita seu aprendizado.
- **Estrutura e modularidade**: os programas em C podem ser organizados em funções e módulos, permitindo maior clareza, reaproveitamento de código e facilidade de manutenção.

Essas características fazem da linguagem C uma excelente escolha para quem deseja aprender programação ou desenvolver aplicações robustas e eficientes.

Embora C seja uma linguagem de alto nível, ela preserva diversas características de linguagens de baixo nível, o que permite acesso direto à memória e controle fino do hardware. Por isso, C é frequentemente classificada como uma linguagem de **nível médio**.

É comum ouvir falar de linguagens como **C++** e **Java**, além do paradigma da **programação orientada a objetos**. Nesse contexto, vale destacar que **C++ é uma extensão de C**, ou seja, quase todo código escrito em C é válido em C++ (embora o contrário nem sempre seja verdade). Já o Java, apesar de ter uma estrutura mais restrita e totalmente orientada a objetos, também se inspira fortemente na sintaxe de C.

Assim, a linguagem C combina o poder das linguagens de baixo nível com a estrutura e legibilidade das linguagens de alto nível, mantendo-se relevante até os dias de hoje.

## Criação de um programa em C

A criação de um programa de computador geralmente envolve uma série de etapas bem definidas. A seguir, descrevemos as fases principais do desenvolvimento de um programa em linguagem C.

### 1. Edição

O primeiro passo consiste em escrever o código-fonte do programa, utilizando um editor de texto. Esse código contém instruções precisas que serão interpretadas e executadas posteriormente pelo computador.

Por exemplo, a seguinte linha de código em C exibe uma mensagem na tela:

```c
printf("Isto é uma mensagem");
```

O código-fonte é armazenado em arquivos de texto simples, normalmente utilizando o padrão ASCII (American Standard Code for Information Interchange). Por isso, editores de texto comuns que utilizam formatação especial (como negrito, sublinhado, etc.) não são adequados.

Hoje em dia, a maioria dos ambientes de desenvolvimento (IDEs) já inclui um editor apropriado. No entanto, também é possível utilizar editores de texto simples fornecidos pelo sistema operacional. Alguns exemplos:

  - **UNIX/Linux**: `ed`, `vi`, `vim`, `emacs`, `nano`, `nedit`
  - **Windows**: `Bloco de Notas` (Notepad)
  - **MS-DOS**: `edit`
  - **OS/2**: `E`, `EPM`

Os arquivos-fonte em C costumam ter a extensão `.c`, o que facilita sua identificação. É uma boa prática nomear o arquivo de forma que o nome reflita o propósito do programa.

### 2. Compilação

O computador não compreende diretamente linguagens de alto nível como C. Por isso, o código-fonte precisa ser traduzido para linguagem de máquina antes de ser executado. Essa tradução é realizada por um compilador.

O compilador lê o arquivo `.c` e gera um arquivo objeto contendo as instruções equivalentes em linguagem de máquina. Esse novo arquivo geralmente tem a mesma base de nome, mas com extensão `.o` (em sistemas UNIX) ou `.obj` (em sistemas Windows).

### 3. Montagem (Linkagem)

Na última etapa, chamada montagem ou ligação (linkagem), todas as partes do programa (arquivos objeto e bibliotecas) são reunidas para formar o executável final.

A linguagem C conta com uma biblioteca padrão que inclui funções já compiladas para tarefas comuns, como entrada e saída de dados. A função `printf` mencionada anteriormente, por exemplo, pertence a essa biblioteca.

Assim, o arquivo objeto gerado durante a compilação é combinado com o código objeto das bibliotecas necessárias para gerar o arquivo executável.

> 💡 **Observação**: Em muitos compiladores modernos, especialmente em sistemas como MS-DOS e Windows, os passos de compilação e linkagem são executados automaticamente como uma única ação.

## Primeiros passos com C

A seguir, apresentamos o programa mais simples possível em linguagem C:

```c
void main() {

}
```
Todo programa em C deve conter uma e apenas uma função `main()`. Essa função é o ponto de entrada do programa e deve conter uma sequência de comandos delimitada por `{` e `}`. Esses comandos definem as ações que o programa deve executar.

### Comentários em C

Em C, é possível inserir comentários em qualquer parte do código usando os símbolos `/*` e `*/`. O compilador ignora todo o texto contido entre esses delimitadores.

Adicionar comentários não afeta o tamanho dos arquivos objeto ou executáveis, nem reduz a performance do programa. Veja o exemplo abaixo:

```c
/* Meu primeiro programa em C */
void main() {

}
/* Outro comentário */
/* ...
   e mais um comentário */
```

> ⚠️ **Atenção**: Não é permitido aninhar comentários. O exemplo a seguir é **inválido**:

```c
/* Meu primeiro programa em C */
void main() {

}
/* Outro comentário /* Comentário ilegal */ */
/* ...
   e outro comentário */
```

### Um exemplo com saída na tela

Agora, vejamos um programa um pouco mais útil. O exemplo abaixo usa a função `printf`, definida na biblioteca padrão `stdio.h`, para exibir uma mensagem na tela:
```c
/* Meu primeiro programa em C */
#include <stdio.h>

void main() {
    printf("Minha primeira mensagem na tela\n\n");
}

```
Neste exemplo, `#include <stdio.h>` informa ao compilador que será utilizada a biblioteca padrão de entrada e saída, onde está definida a função `printf`.

A sequência `\n` dentro da string representa uma **quebra de linha**.

## Identificadores

Um **identificador** em uma linguagem de programação é o nome usado para se referir a um valor constante, uma variável, uma estrutura de dados ou uma função dentro de um programa.

Em C, um identificador é composto por uma sequência de letras (`a-z`, `A-Z`), dígitos (`0-9`) e o caractere sublinhado (`_`), com as seguintes regras:

- Deve **sempre começar** com uma letra ou um sublinhado (`_`).
- **Não pode conter espaços em branco**.
- É sensível a maiúsculas e minúsculas, ou seja, os identificadores `contador`, `Contador` e `CONTADOR` são considerados diferentes.

Além disso, os compiladores geralmente impõem um **limite de comprimento** para os identificadores — normalmente até **32 caracteres**.

> ❌ **Importante**: Não é permitido utilizar **palavras reservadas** da linguagem C como identificadores.

De acordo com o padrão **ANSI C**, a linguagem define exatamente **32 palavras reservadas**, listadas a seguir:

| Palavra-chave | Palavra-chave | Palavra-chave | Palavra-chave |
|---------------|---------------|---------------|---------------|
| `auto`        | `break`       | `case`        | `char`        |
| `const`       | `continue`    | `default`     | `do`          |
| `double`      | `else`        | `enum`        | `extern`      |
| `float`       | `for`         | `goto`        | `if`          |
| `int`         | `long`        | `register`    | `return`      |
| `short`       | `signed`      | `sizeof`      | `static`      |
| `struct`      | `switch`      | `typedef`     | `union`       |
| `unsigned`    | `void`        | `volatile`    | `while`       |


## Estrutura de um programa em C

Todo programa escrito em C é constituído, basicamente, pelos seguintes elementos:

- **Diretivas do pré-processador**  
  Instruções iniciadas com `#`, como `#include`, usadas para incluir bibliotecas ou definir macros.

- **Definições de tipos de dados**  
  Uso de `typedef`, `struct`, `enum`, entre outros, para declarar novos tipos.

- **Declarações e definições de funções**  
  Todo programa precisa definir ao menos a função `main()`, e pode incluir diversas outras funções auxiliares.

A seguir, temos um programa em C que avalia a expressão `3 * 5 ; 32 / 4`:

```c
/* Avaliando uma expressão */
#include <stdio.h>

int main() {
    int a, b, c = 5;

    a = 3 * c;     // a = 3 * 5 = 15
    b = 32 / 4;    // b = 8
    c = a - b;     // c = 15 - 8 = 7

    printf("O valor da expressão é: %d\n", c);

    return 0;
}
```
## Variáveis e Constantes

Os programas utilizam diferentes tipos de dados, e por isso precisam de mecanismos para armazenar os valores que manipulam. Em C, isso é feito por meio de **variáveis** e **constantes**.

- **Variável**: É um espaço na memória que armazena um valor que pode ser lido e modificado durante a execução do programa.
- **Constante**: É um valor fixo, que não pode ser alterado depois de definido.

### 3.3.1 Variáveis

Toda variável deve ser **declarada antes de ser usada** no programa. Ao declarar uma variável, informamos ao compilador que ele deve reservar um espaço na memória para armazenar um dado de certo tipo.

#### Exemplo:

```c
int a, b, c;
```

Nesse exemplo, são declaradas três variáveis do tipo inteiro: `a`, `b` e `c`.
A declaração de uma variável consiste em atribuir um **nome significativo** à variável e especificar o **tipo de dado** dos valores que ela irá armazenar.

### Sintaxe básica para declarar uma única variável:

```c
tipo_dado nome_da_variavel;
```

Além disso, é possível declarar **várias variáveis do mesmo tipo** em uma única instrução, separando os nomes das variáveis por vírgulas:

```c
tipo_dado variavel1, variavel2, variavel3;
```

Opcionalmente, é possível **atribuir um valor inicial** à variável no momento da sua declaração.

### Sintaxe:

```c
tipo_dado nome_da_variavel = valor_inicial;
```

## Constantes

A linguagem C aceita dois tipos principais de constantes: **literais** e **simbólicas**.

### Constantes literais

Uma **constante literal** é todo valor que aparece diretamente no código-fonte, sempre que necessário em uma operação. Essas constantes são escritas literalmente, ou seja, como estão.

#### Exemplo:

```c
int cont = 20;
cont = cont + 3;
```