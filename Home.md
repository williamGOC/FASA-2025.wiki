# 📘 Introdução à Programação em C

## 1. Introdução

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

### 1.3 Um Primeiro Programa
```c
#include <stdio.h>

int main() {
    printf("Olá, mundo!\n");
    return 0;
}

