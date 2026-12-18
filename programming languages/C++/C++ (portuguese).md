```
 .´‾‾‾‾‾‾‾`.
/     _____|    _       _ 
▏   /         _| |_   _| |_ 
▏   ▏        |_   _| |_   _|
▏   \          |_|     |_|  
\     ‾‾‾‾‾|
 `.______.´
```

**Autor: Kayky Moreira Praxedes**

---

# Sumário

- [0. Características Básicas da Linguagem](#0-caracteristicas-basicas-da-linguagem)
- [1. Fundamentos da Linguagem](#1-fundamentos-da-linguagem)
- [2. Programação Orientada a Objetos](#2-programacao-orientada-a-objetos)
- [3. Memória, Tempo de Vida e Recursos](#3-memoria-tempo-de-vida-e-recursos)
- [4. Pré-processamento, Compilação e Ligação](#4-pre-processamento-compilacao-e-ligacao)
- [Apêndice A. Introdução aos *Templates*](#apendice-a-introducao-aos-templates)
- [Fontes](#fontes)

---
<a name="0-caracteristicas-basicas-da-linguagem"></a>
# 0. Características Básicas da Linguagem

> Esta apostila utiliza o **C++20** como referência.

C++ é uma linguagem de propósito geral, utilizada em aplicações e em componentes próximos ao *hardware*. Combina funções, classes e estruturas de controle com operações sobre endereços de memória e representações binárias.

## Paradigmas:

C++ é **multiparadigma**: permite combinar diferentes formas de organizar um programa. Na programação **imperativa**, as instruções modificam o estado do programa, representado pelos valores mantidos na memória.

```cpp
int saldo{100};
saldo = saldo + 50;  // 150.
saldo = saldo - 30;  // 120.
```

Na programação **procedural**, operações são agrupadas em funções reutilizáveis, como um cálculo de média aplicado a diferentes valores. A **programação estruturada** organiza o fluxo por sequência, decisão e repetição, como ao verificar uma compra ou percorrer um estoque.

A **programação orientada a objetos** permite reunir dados e operações em tipos próprios, como uma conta com saldo e operações de depósito e retirada. A **programação genérica** permite escrever ferramentas adaptáveis a diferentes tipos, como uma mesma estrutura para armazenar inteiros ou produtos.

Essas formas podem coexistir. Uma função simples não precisa pertencer a uma classe, e criar uma classe não exige montar uma hierarquia de herança.

## Relação com C:

C++ preserva grande parte da sintaxe e das ferramentas de C, mas as linguagens possuem regras próprias. Um programa válido em C pode exigir adaptações para compilar ou manter o mesmo comportamento em C++.

Os fundamentos compartilhados continuam úteis: condicionais, repetições, operações sobre bits e funções livres fazem parte da linguagem. Ao mesmo tempo, referências, classes e gerenciamento automático de recursos oferecem outras formas de resolver problemas.

> Recursos herdados de C não são automaticamente mais rápidos nem proibidos em C++. A escolha depende do problema, das interfaces utilizadas e de medições quando o desempenho for relevante. Os exemplos priorizam as ferramentas usuais de C++.

## Tipagem:

C++ possui **tipagem estática**: os tipos são conhecidos durante a compilação e orientam a interpretação dos dados e a verificação das operações. A linguagem admite conversões **implícitas**, automáticas, e **explícitas**, indicadas no código.

```cpp
int quantidade{3};
double preco{12.50};
double total = quantidade * preco;  // 37.50.
```

Na multiplicação, o valor de `quantidade` é convertido para `double` (a variável continua sendo `int`). Conversões podem perder informações ou produzir resultados inesperados.

> Deduzir um tipo com `auto` não torna a tipagem dinâmica: o compilador determina o tipo, que permanece o mesmo durante a execução.

## Nível de Abstração:

Funções, classes e bibliotecas permitem programar sem descrever cada instrução da CPU. Ao mesmo tempo, C++ oferece acesso a endereços, bits e organização da memória. O nome de uma variável identifica um objeto; ponteiros permitem trabalhar também com seu endereço.

Uma ferramenta pode esconder detalhes sem retirar o controle do programa. Por exemplo, um objeto pode administrar uma área de memória sem exigir que cada trecho que o utiliza repita os cuidados de liberação.

> Proximidade com o *hardware* não significa acesso irrestrito à memória: em sistemas operacionais, o programa continua sujeito às permissões e aos limites de seu processo.

## Compilação e Execução:

No uso habitual, arquivos `.cpp` são traduzidos pelo **compilador**, e o **ligador** combina as partes necessárias ao executável. Essa tradução antecipada precisa ser refeita após mudanças no código-fonte para que apareçam no programa executado.

> O **GCC**, utilizado por meio de `g++`, é uma das ferramentas disponíveis. Pré-processamento, compilação e ligação serão aprofundados no capítulo correspondente.

### Desempenho:

O controle dos dados e da memória, combinado às otimizações do compilador, permite construir programas eficientes. O desempenho depende também do algoritmo, da implementação e do *hardware* (a linguagem, isoladamente, não garante velocidade).

Uma abstração não acrescenta necessariamente trabalho durante a execução: o compilador pode simplificar ou eliminar parte de sua implementação. Outras escolhas possuem custos, como alocações dinâmicas e determinadas formas de polimorfismo.

### Portabilidade:

Código padronizado pode ser recompilado para diferentes plataformas, mas o executável normalmente depende da arquitetura e do sistema de destino. Tamanhos de tipos, representações e recursos específicos do sistema também limitam a portabilidade.

## Gerenciamento de Memória:

C++ combina armazenamento **automático**, como o de variáveis locais comuns, e **dinâmico**, cujo tempo de utilização pode ultrapassar o bloco que o solicitou. A responsabilidade por liberar uma alocação dinâmica pode ser administrada por um objeto.

Esse vínculo entre recurso e tempo de vida do objeto é a base de **RAII**: ao encerrar sua existência, o objeto realiza a limpeza pela qual é responsável. *Smart pointers* aplicam essa ideia ao gerenciamento de objetos acessados por ponteiros.

> RAII não é um coletor de lixo e não se limita à memória: também pode cuidar de arquivos e outros recursos. Seu funcionamento será desenvolvido depois de classes, construção e destruição.

## Principais Aplicações:

- **Sistemas e ferramentas:** componentes de sistemas, compiladores, bancos de dados e bibliotecas.
- **Sistemas embarcados:** dispositivos com recursos limitados ou interação com periféricos.
- **Aplicações e jogos:** programas de uso geral, interfaces e motores gráficos.
- **Alto desempenho:** simulações e processamento que exigem controle do custo das operações e da memória.

## Características Marcantes:

- **Classes e objetos:** construção de tipos com dados, operações e regras próprias.
- **Referências e ponteiros:** acesso a objetos existentes sem necessariamente copiá-los.
- **Gerenciamento de recursos:** construção, destruição e liberação vinculada ao tempo de vida dos objetos.
- **Operações sobre bits:** manipulação da representação binária de inteiros.
- **Biblioteca padrão:** entrada e saída, texto, estruturas de dados, algoritmos e outras ferramentas.
- **Programação genérica:** criação de ferramentas parametrizadas por tipos e outros argumentos.
- **Pré-processamento e compilação:** inclusão de arquivos, seleção de trechos e verificações antes da execução.

---

# 1. Fundamentos da Linguagem

> Este capítulo reúne os fundamentos de programação e suas particularidades em C++.

Programas completos incluem `main` e os cabeçalhos. Nos fragmentos, instruções ficam dentro de uma função e definições de funções e espaços de nomes ficam fora dela. Exemplos com entrada e saída pressupõem `<iostream>` e os que utilizam `std::string`, também `<string>`. Fragmentos separados são independentes, salvo indicação de continuidade.

## Estrutura de um Programa:

Em programas convencionais sobre um sistema operacional, **`main`** é o ponto de entrada definido pela linguagem. A diretiva `#include` incorpora um cabeçalho durante o pré-processamento. O cabeçalho `<iostream>` disponibiliza recursos de entrada e saída.

```cpp
#include <iostream>

int main() {                                // Retorno int, sem parâmetros.
    int quantidade{5};                      // Valor inicial.
    quantidade += 2;                        // Acrescenta duas unidades.
    std::cout << "Quantidade: " << quantidade << '\n';  // Quantidade: 7.
    /* Comentário de bloco,
       que pode ocupar várias linhas. */
    return 0;                               // Encerramento bem-sucedido.
}
```

Em `std::cout`, `std` é o **espaço de nomes** (*namespace*) da biblioteca padrão e `::` indica onde procurar `cout`. O operador `<<` envia os valores para a saída, incluindo a quebra de linha `'\n'`.

As chaves de `main` delimitam um **bloco** de instruções. Já as chaves de `quantidade{5}` indicam o valor inicial da variável. O ponto e vírgula encerra declarações e instruções como atribuições, chamadas e retornos.

Comentários `//` terminam na quebra de linha. Os delimitadores `/*` e `*/` permitem comentários de várias linhas, sem aninhamento. A indentação evidencia a organização, enquanto a sintaxe determina os blocos.

> Ambientes embarcados sem sistema operacional podem adotar outra inicialização, definida pela implementação. Nos programas deste capítulo, atingir o fim de `main` equivale a retornar zero.

### Compilação Básica:

Com o código salvo em `programa.cpp`, os comandos abaixo compilam e executam o programa em um terminal Linux com o GCC instalado.

```sh
g++ -std=c++20 -Wall -Wextra -Wpedantic programa.cpp -o programa
./programa
```

`-std=c++20` seleciona o padrão da linguagem, `-Wall`, `-Wextra` e `-Wpedantic` habilitam avisos e diagnósticos adicionais e `-o` define o nome da saída. O comando `g++` também providencia a ligação usual com a biblioteca padrão de C++.

> A ausência de avisos não garante que o programa funcione corretamente.

## Tipos de Dados e Variáveis:

O **tipo** determina os valores representáveis e as operações permitidas. Em `int quantidade{5};`, `quantidade` é o nome da **variável** e `5` é o valor inicial do objeto do tipo `int`.

### Tipos Básicos:

| Tipo | Utilização | Exemplo |
| --- | --- | --- |
| `char` | Tipo inteiro utilizado para caracteres. | `char letra{'A'};` |
| `int` | Números inteiros. | `int pessoas{4};` |
| `float` | Ponto flutuante de precisão simples. | `float temperatura{26.5f};` |
| `double` | Ponto flutuante, geralmente com maior precisão. | `double preco{12.50};` |
| `bool` | Valores booleanos (`true` e `false`). | `bool ativo{true};` |
| `void` | Ausência de valor de retorno. | `void mostrar();` |

Na conversão para `bool`, zero se torna `false` e qualquer outro número se torna `true`. Por padrão, `std::cout` exibe esses valores como `0` e `1`.

O sufixo `f` indica um literal `float`. Sem sufixo, `26.5` é `double`. Ambos possuem precisão limitada e podem representar valores por aproximação.

Um `char` ocupa um *byte*, normalmente de oito *bits*. Tamanhos como quatro *bytes* para `int` e `float` e oito para `double` são comuns, mas dependem da implementação.

> Um caractere acentuado, por exemplo, pode ocupar vários *bytes* em codificações como UTF-8.

### Inteiros com e sem Sinal:

`int` equivale a `signed int`, enquanto `unsigned int` representa valores não negativos. `short`, `long` e `long long` selecionam outras categorias de inteiros, e a palavra `int` pode ser omitida nessas combinações.

```cpp
int saldo{-20};
unsigned int quantidade{20};
short pequeno{100};
long populacao{1000000L};
long long contador{10000000000LL};
unsigned long capacidade{500000UL};
```

Tipos distintos podem ter o mesmo tamanho. Em algumas plataformas, `long` e `int` ocupam a mesma quantidade de memória. `char`, `signed char` e `unsigned char` são tipos diferentes (o comportamento de `char` quanto ao sinal depende da implementação).

### Literais e Caracteres Especiais:

Um **literal** é a representação de um valor diretamente no código, como `10`, `3.5`, `'A'` ou `"Texto"`. Aspas simples delimitam um literal de caractere e aspas duplas delimitam um literal de *string*.

```cpp
int decimal{25}, hexadecimal{0x19}, octal{031}, binario{0b11001};  // Todos valem 25.
int milhao{1'000'000};  // Apóstrofos separam grupos de dígitos.
std::cout << "Nome:\tAna\nCaminho: pasta\\arquivo\nMensagem: \"Ola\"\n";
```

| Sequência de escape | Significado |
| --- | --- |
| `\n` | Nova linha. |
| `\t` | Tabulação horizontal. |
| `\\` | Barra invertida. |
| `\"` | Aspas duplas. |
| `\'` | Aspas simples. |
| `\0` | Caractere nulo, de valor zero. |

> `'0'` representa o algarismo zero e `'\0'` representa o caractere nulo. Em C++, o literal simples `'A'` possui tipo `char`. Em C17, possui tipo `int`.

### Declaração, Inicialização e Atribuição:

A **declaração** informa o tipo e o nome da variável, a **inicialização** fornece seu valor inicial e uma **atribuição** posterior altera o objeto existente.

```cpp
int a;                   // Declaração sem valor inicial definido.
a = 10;                  // Atribuição antes da primeira leitura.
int b = 20, c = b;       // Inicialização com =.
b = 30;                  // c continua valendo 20.
int largura(10);         // Inicialização com parênteses.
int altura{5};           // Inicialização com chaves.
int total{};             // Para int, inicializa com zero.
int area{largura * altura};  // 50.
```

Uma variável local comum como `int a;` possui **valor indeterminado** até receber um valor. Utilizá-lo em um cálculo antes da atribuição causa **comportamento indefinido**, situação em que a linguagem não estabelece o resultado da execução.

Nesta apostila, as chaves serão preferidas por rejeitarem conversões de **estreitamento** (*narrowing*), nas quais o tipo de destino pode perder parte da informação.

```cpp
int truncado = 3.8;       // Permitido: armazena 3.
// int rejeitado{3.8};    // Inválido: conversão de double para int.
// bool rejeitado{5};     // Inválido: 5 não é 0 nem 1.
double exato{3};          // A constante 3 é representável em double.
int numero{3};
// double valor{numero};  // Inválido: numero não é expressão constante.
```

> Variáveis inteiras de duração estática, como as definidas fora das funções, começam com zero quando não possuem inicializador. Classes podem definir suas próprias regras de inicialização.

### Dedução de Tipo com `auto`:

Com `auto`, o compilador deduz o tipo da variável a partir do inicializador. O tipo permanece o mesmo durante a execução.

```cpp
auto quantidade = 3;    // int.
auto preco = 12.5;      // double.
auto texto = "Ola";     // const char*, ponteiro para caracteres constantes.
quantidade = 4.9;       // Continua int e recebe 4.
// auto indefinido;     // Inválido: falta o inicializador.
```

### Constantes com `const` e `constexpr`:

Uma variável `const` pode receber um valor calculado durante a execução e não admite atribuições posteriores. Em uma variável, `constexpr` também exige um inicializador que seja uma **expressão constante**, avaliável durante a compilação.

```cpp
int quantidade{5};
const int copia{quantidade};
quantidade = 8;                   // copia continua valendo 5.
// copia = 8;                     // Inválido: copia é constante.
// constexpr int n{quantidade};   // Inválido: quantidade é variável.

constexpr int linhas{3}, colunas{4};
constexpr int capacidade{linhas * colunas};  // 12.
```

> Um `const int` inicializado adequadamente também pode participar de expressões constantes. O `const`, sozinho, não exige essa possibilidade. Funções `constexpr` serão retomadas no capítulo de compilação.

### Tamanho com `sizeof`:

`sizeof` informa o tamanho de um tipo ou objeto em *bytes*. Seu resultado possui tipo `std::size_t`, um tipo inteiro sem sinal disponibilizado por `<cstddef>`.

A expressão `sizeof(char)` sempre resulta em `1`. Se `int` ocupar quatro *bytes*, tanto `sizeof(int)` quanto `sizeof numero`, para uma variável `int numero{};`, resultarão em `4`.

## Operadores e Expressões:

Uma **expressão** combina valores e operações para produzir um resultado. Em `7 + 2`, o **operador** `+` atua sobre os **operandos** `7` e `2`. Atribuições e incrementos também modificam o estado do programa.

### Aritmética e Conversões:

| Operador | Operação | Expressão | Resultado |
| --- | --- | --- | --- |
| `+` | Adição | `7 + 2` | `9` |
| `-` | Subtração | `7 - 2` | `5` |
| `*` | Multiplicação | `7 * 2` | `14` |
| `/` | Divisão | `7 / 2` | `3` |
| `%` | Resto inteiro | `7 % 2` | `1` |

> Se os dois operandos são inteiros, a divisão descarta a parte fracionária em direção a zero. Por exemplo, `-7 / 2` produz `-3`. O tipo do destino não altera retroativamente a operação.

Conversões **implícitas** seguem as regras da linguagem. O operador `static_cast<tipo>(expressao)` permite indicar explicitamente conversões como as numéricas abaixo.

```cpp
int soma{15}, elementos{2};
double a = soma / elementos;                      // 7.0.
double b{static_cast<double>(soma / elementos)};  // 7.0.
double c{static_cast<double>(soma) / elementos};  // 7.5.
double d{15 / 2.0};                               // 7.5.
int parte_inteira{static_cast<int>(8.9)};         // 8.
```

> Em `a`, o resultado inteiro é convertido implicitamente para `double`. Em `b`, `static_cast` explicita a mesma conversão. Para obter $7{,}5$, a conversão deve ocorrer antes da divisão, como em `c`.

Misturar inteiros com e sem sinal também pode alterar o resultado de uma comparação.

```cpp
int saldo{-1};
unsigned int limite{10};
bool resultado{saldo < limite};  // false: -1 vira o maior unsigned int.
```

> Divisão inteira por zero, resto por zero e estouro aritmético de inteiros com sinal causam comportamento indefinido. Inteiros sem sinal seguem redução modular. Ao acrescentar uma unidade ao maior `unsigned int`, obtém-se zero.

> A conversão no formato `(tipo) expressao`, herdada de C, também existe. Os *casts* nomeados de C++ tornam a intenção mais visível. Uma conversão explícita não garante que o destino comporte o valor.

### Atribuição e Atualização:

`=` atribui um valor. Operadores compostos combinam cálculo e atualização. `++` e `--` acrescentam ou retiram uma unidade. A forma **pós-fixada** produz o valor anterior à alteração e a **pré-fixada** produz o atualizado.

```cpp
int saldo{100};
saldo += 20;  // Equivale, aqui, a saldo = saldo + 20.
saldo -= 10;  // 110.
saldo *= 2;   // 220.
saldo /= 5;   // 44.
saldo %= 7;   // 2.

int contador{5};
int anterior{contador++};  // anterior = 5, contador = 6.
int atual{++contador};     // atual = 7, contador = 7.
```

> `i++ + i++` modifica o mesmo objeto sem o sequenciamento necessário e causa comportamento indefinido. Atualizações separadas deixam a ordem explícita.

### Comparações, Operações Lógicas e Operador Condicional:

Comparações entre tipos básicos produzem `bool`. O operador `==` verifica a igualdade, enquanto `=` realiza uma atribuição.

| Operadores | Relação ou operação |
| --- | --- |
| `==`, `!=` | Igualdade e diferença. |
| `<`, `<=`, `>`, `>=` | Menor, menor ou igual, maior, maior ou igual. |
| `&&` | Verdadeiro quando ambas as condições são verdadeiras. |
| <code>\|\|</code> | Verdadeiro quando pelo menos uma condição é verdadeira. |
| `!` | Inverte o resultado lógico. |

```cpp
int idade{20};
bool possui_documento{true};
bool entrada_permitida{idade >= 18 && possui_documento};  // true.
bool entrada_bloqueada{!entrada_permitida};               // false.
bool alternativa{idade < 18 || !possui_documento};        // false.
int divisor{0};
bool resultado{divisor != 0 && 20 / divisor > 2};  // Não executa a divisão.
```

`&&` e `||` utilizam **curto-circuito** nessas expressões. A segunda condição só é avaliada quando ainda é necessária para determinar o resultado. Por isso, a última linha evita a divisão por zero.

O **operador condicional** `condicao ? valor_se_verdadeiro : valor_se_falso` avalia apenas a alternativa selecionada. Em `int maior{a > b ? a : b};`, `maior` recebe o maior dos dois valores.

> Para testar $0 \leq \text{valor} \leq 10$, escreve-se `valor >= 0 && valor <= 10`. Em `0 <= valor <= 10`, a primeira comparação produz um booleano, convertido para `0` ou `1` na segunda comparação.

### Operações sobre *Bits*:

Cada *bit* pode ser visualizado como um interruptor. Os operadores atuam sobre as posições da representação de valores inteiros.

| Operador | Operação |
| --- | --- |
| `&` | AND. *Bits* presentes em ambos. |
| <code>\|</code> | OR. *Bits* presentes em pelo menos um. |
| `^` | XOR. *Bits* diferentes. |
| `~` | Inversão de todos os *bits* do tipo utilizado. |
| `<<`, `>>` | Deslocamento para a esquerda e para a direita. |

```cpp
unsigned int a{0b0110}, b{0b0011};   // 6 e 3.
unsigned int intersecao{a & b};      // 0010 -> 2.
unsigned int uniao{a | b};           // 0111 -> 7.
unsigned int diferentes{a ^ b};      // 0101 -> 5.
unsigned int dobro{a << 1};          // 1100 -> 12.
unsigned int metade{a >> 1};         // 0011 -> 3.
a |= 0b0001;                         // Liga o bit final: a = 7.
a &= ~0b0010u;                       // Desliga o segundo bit: a = 5.
```

A **máscara** `~0b0010u` contém zero na segunda posição a partir da direita e um nas demais, preservando os outros *bits* de `a`. O sufixo `u` indica um inteiro sem sinal.

> `&` e `|` não oferecem curto-circuito. Deslocamentos exigem quantidade não negativa e menor que a largura do operando promovido. `~` inverte também os *bits* omitidos na representação abreviada.

### Precedência e Agrupamento:

A **precedência** determina o agrupamento dos operadores. A expressão `2 + 3 * 4` resulta em `14`, enquanto `(2 + 3) * 4` resulta em `20`. A tabela resume os principais operadores da maior para a menor precedência.

| Grupo | Operadores |
| --- | --- |
| Resolução de escopo | `::` |
| Pós-fixados | Chamada `()`, índice `[]`, membros `.` e `->`, `x++`, `x--` |
| Unários | `++x`, `--x`, `+`, `-`, `!`, `~`, `&`, `*`, `sizeof` |
| Multiplicativos | `*`, `/`, `%` |
| Aditivos | `+`, `-` |
| Deslocamentos | `<<`, `>>` |
| Relacionais | `<`, `<=`, `>`, `>=` |
| Igualdade | `==`, `!=` |
| AND *bit* a *bit* | `&` |
| XOR *bit* a *bit* | `^` |
| OR *bit* a *bit* | <code>\|</code> |
| AND lógico | `&&` |
| OR lógico | <code>\|\|</code> |
| Condicional e atribuição | `?:`, `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `^=`, <code>\|=</code>, `<<=`, `>>=` |
| Vírgula | `,` |

A **associatividade** determina o agrupamento de operadores de mesma precedência. `a - b - c` corresponde a `(a - b) - c`, enquanto `a = b = 0` corresponde a `a = (b = 0)`.

> Agrupamento não determina, em geral, a ordem de avaliação. Em `f() + g()`, não há garantia de qual função é chamada primeiro. Para exibir uma comparação, utilizam-se parênteses em `std::cout << (a < b);`, pois `<<` tem precedência maior que `<`.

## Entrada e Saída Básica:

Um **fluxo** é uma sequência de dados lidos ou escritos pelo programa. O cabeçalho `<iostream>` disponibiliza `std::cin` para a entrada padrão e `std::cout` para a saída padrão. Em uma execução interativa, ambos costumam estar associados ao terminal.

### Saída com `std::cout`:

`std::cout << valor` envia um valor para a saída. A operação pode ser encadeada, e a apresentação considera o tipo de cada argumento, sem exigir marcadores como `%d` e `%f`.

```cpp
// std::setprecision exige <iomanip>.
int quantidade{3};
double preco{12.5};

std::cout << quantidade << " unidades a " << preco << '\n';  // 3 unidades a 12.5.
std::cout << std::fixed << std::setprecision(2) << preco << '\n';  // 12.50.
```

Com `std::fixed`, a precisão indica a quantidade de casas decimais. Na formatação padrão, indica o máximo de dígitos significativos. A configuração permanece no fluxo até ser alterada.

> Entre inteiros, `<<` desloca *bits*. Com `std::cout`, insere dados no fluxo. A sobrecarga de operadores será apresentada no capítulo de POO.

> `std::endl` acrescenta uma quebra de linha e solicita a descarga do fluxo (*flush*). Para apenas separar linhas, `\n` costuma ser suficiente.

### Entrada com `std::cin`:

`std::cin >> variavel` tenta ler e converter um valor para o destino. Essa operação é chamada de **extração** e já recebe acesso à variável, dispensando o `&` utilizado em chamadas usuais de `scanf` em C.

```cpp
#include <iostream>

int main() {
    int idade{};
    double altura{};
    char opcao{};
    std::cout << "Idade, altura e opcao:\n";

    if (!(std::cin >> idade >> altura >> opcao)) {
        std::cout << "Entrada invalida.\n";
        return 1;
    }

    std::cout << "Idade: " << idade << "; altura: " << altura
              << "; opcao: " << opcao << '\n';
    return 0;
}
```

Com `20 1.75 A`, as três leituras têm sucesso. Com `20 alta A`, a leitura de `altura` falha e o `if` encerra o programa. Para tentar novamente, seria necessário recuperar o estado do fluxo e descartar a entrada inválida.

> Por padrão, essas extrações ignoram espaços em branco iniciais, inclusive ao ler um `char`. Uma leitura numérica também pode consumir apenas um prefixo, como obter `12` de `12abc` e deixar `abc` pendente.

## Estruturas Condicionais:

### `if`, `else if` e `else`:

`if` executa um bloco quando sua condição é verdadeira. `else` atende ao caso contrário. Em uma cadeia, o primeiro teste satisfeito seleciona seu bloco e os demais são ignorados.

```cpp
int nota{5};
if (nota >= 6) {
    std::cout << "Aprovado.\n";
} else if (nota >= 4) {
    std::cout << "Recuperacao.\n";  // Ramo executado para nota 5.
} else {
    std::cout << "Reprovado.\n";
}
```

> Sem chaves, apenas a instrução seguinte pertence ao ramo. C++ também permite uma inicialização antes da condição, como em `if (int dobro = nota * 2; dobro >= 10) { ... }`. O nome permanece disponível nos ramos desse `if`.

### `switch case`:

`switch` seleciona um ponto de entrada conforme um valor inteiro ou de enumeração. Os rótulos `case` utilizam expressões constantes. O rótulo opcional `default` atende a valores sem correspondência. `break` encerra o `switch`.

```cpp
int opcao{2};
switch (opcao) {
    case 1:
        std::cout << "Cadastrar.\n";
        break;
    case 2:
        std::cout << "Consultar.\n";
        break;
    case 3:
    case 4:  // Duas opções compartilham a ação.
        std::cout << "Operacao administrativa.\n";
        break;
    default:
        std::cout << "Opcao desconhecida.\n";
        break;
}
// Consultar.
```

Sem interrupção, a execução continua nas instruções seguintes (*fall-through*). Um rótulo `case` não cria um bloco próprio. Para declarar e inicializar variáveis locais em uma alternativa, pode-se envolver seu conteúdo em chaves.

> `switch` não compara diretamente *strings* nem valores de ponto flutuante. Quando a continuação de uma alternativa para outra é intencional, `[[fallthrough]];` pode documentá-la antes do próximo rótulo.

## Estruturas de Repetição:

### `while` e `do while`:

Uma **iteração** corresponde a uma execução do corpo de uma repetição. `while` testa a condição antes do corpo e pode não executá-lo. `do while` testa depois, garantindo uma execução inicial.

```cpp
int contador{5};
while (contador < 3) {
    std::cout << contador++ << '\n';  // Não executado.
}
std::cout << "Apos while: " << contador << '\n';  // 5.

contador = 5;
do {
    std::cout << contador++ << '\n';  // 5.
} while (contador < 3);
std::cout << "Apos do while: " << contador << '\n';  // 6.
```

> O `;` após a condição faz parte da sintaxe de `do while`.

### `for`:

`for (inicializacao; condicao; atualizacao)` executa a inicialização uma vez, testa antes do corpo e atualiza após cada repetição. Uma variável declarada no cabeçalho tem escopo restrito à estrutura.

```cpp
for (int i{0}; i < 4; i++) {
    std::cout << i << ' ';
}
std::cout << '\n';  // 0 1 2 3.

int i{};  // Também pode ser declarada antes da repetição.
for (i = 10; i >= 0; i -= 5) {
    std::cout << i << ' ';
}
std::cout << '\n';  // 10 5 0.
```

Cada uma das três partes pode ser omitida. Sem condição, o teste é considerado verdadeiro. Em `for (;;) { break; }`, a repetição termina pelo `break`.

### `break` e `continue`:

`break` encerra o *loop* ou `switch` mais interno que o contém. `continue` ignora o restante da iteração atual. No `for`, segue para a atualização e o teste. No `while` e no `do while`, segue para o teste.

```cpp
for (int i{1}; i <= 10; i++) {
    if (i == 3) {
        continue;
    }
    if (i == 6) {
        break;
    }
    std::cout << i << ' ';
}
std::cout << '\n';  // 1 2 4 5.
```

> `goto` também permite saltar para um rótulo da mesma função, com restrições para não atravessar inicializações indevidamente. Para decisões e repetições comuns, as estruturas anteriores tornam o caminho da execução mais claro.

## Grupos de Dados:

### *Arrays*:

Um ***array*** reúne elementos do mesmo tipo em posições consecutivas, como compartimentos iguais numerados a partir de zero. Um *array* de quatro elementos possui índices de `0` a `3`.

```cpp
int notas[4]{8, 7, 9, 6};
int inferido[]{10, 20, 30};  // Tamanho deduzido: 3.
int parcial[5]{1, 2};        // {1, 2, 0, 0, 0}.
int zerado[5]{};             // Todos recebem zero.
int indefinido[5];           // Local comum: valores indeterminados.
notas[1] = 10;
std::cout << notas[0] << ' ' << notas[1] << '\n';  // 8 10.
// notas = {1, 2, 3, 4};  // Inválido: não admite atribuição integral.
```

Um inicializador parcial inicializa também as posições restantes (para inteiros, elas recebem zero). Depois da criação, os elementos podem ser modificados individualmente. Acessos fora dos limites causam comportamento indefinido.

O tamanho de um *array* local nessa forma precisa ser uma expressão constante positiva. `constexpr int tamanho{4};` permite declarar `int valores[tamanho]{};`. Quando a quantidade só é conhecida durante a execução, uma alternativa é `std::vector`, apresentado no capítulo de memória.

A função `std::size`, disponível em `<iterator>`, informa a quantidade de elementos do *array*. O exemplo utiliza `std::size_t`, declarado em `<cstddef>`, para os índices.

```cpp
int notas[]{8, 7, 9, 6};
const std::size_t quantidade{std::size(notas)};
int soma{0};

for (std::size_t i{0}; i < quantidade; i++) {
    soma += notas[i];
}

double media{static_cast<double>(soma) / quantidade};
std::cout << media << '\n';  // 7.5.
```

> Para o próprio *array*, `sizeof notas / sizeof notas[0]` também fornece a quantidade. Se cada inteiro ocupar quatro *bytes*, a conta será $\frac{16\,\text{bytes}}{4\,\text{bytes}} = 4$. Esse cálculo não se aplica a um ponteiro nem a um parâmetro ajustado para ponteiro.

### *Range-Based* `for`:

O `for` percorre os elementos de um grupo compatível sem controlar o índice manualmente. Cada iteração abaixo recebe uma cópia da nota.

```cpp
int notas[]{8, 7, 9, 6};
for (int nota : notas) {
    std::cout << nota << ' ';  // 8 7 9 6.
}
```

### Matrizes:

Uma matriz pode ser representada como um *array* de *arrays*. Em `matriz[linha][coluna]`, o primeiro índice seleciona uma linha e o segundo um elemento dela. As linhas se sucedem de forma contígua na memória.

```cpp
int matriz[][3]{
    {1, 2, 3},
    {4, 5, 6}
};

std::cout << matriz[1][2] << '\n';  // 6.
for (int linha{0}; linha < 2; linha++) {
    for (int coluna{0}; coluna < 3; coluna++) {
        std::cout << matriz[linha][coluna] << ' ';
    }
    std::cout << '\n';
}
```

A primeira dimensão pode ser deduzida do inicializador. As seguintes definem a organização de cada elemento composto. No exemplo, a matriz possui duas linhas de três elementos.

### *Strings*:

Uma **`std::string`** é um objeto que armazena uma sequência de caracteres e administra o espaço necessário. O cabeçalho `<string>` disponibiliza esse tipo, que permite atribuir, comparar e juntar textos diretamente.

```cpp
std::string nome{"Ana"};
std::string copia{nome};
copia[0] = 'I';                        // copia = "Ina", nome = "Ana".
std::string mensagem{"Ola, " + nome};  // "Ola, Ana".
nome += " Silva";                      // "Ana Silva".
bool igual{nome == "Ana Silva"};       // true.
std::cout << nome << ' ' << nome.size() << '\n';  // Ana Silva 9.
```

O ponto permite acessar operações do objeto. `size()` conta elementos `char`, que podem diferir da quantidade de letras visíveis. `empty()` verifica se o texto está vazio. `sizeof nome` mede o armazenamento do próprio objeto em *bytes*.

> A presença de uma `std::string` permite a concatenação com `+` no exemplo. A expressão `"Ola" + "Ana"` é inválida.

Para a entrada `Ana Silva`, `std::cin >> nome` lê apenas `Ana`. A função `std::getline` lê a linha inteira e descarta a quebra de linha.

```cpp
std::string nome{};
if (std::getline(std::cin, nome)) {
    std::cout << "Ola, " << nome << "!\n";  // Ola, Ana Silva!
}
```

> Após uma leitura com `>>`, a quebra de linha pode continuar pendente e fazer o próximo `getline` obter uma linha vazia. `std::getline(std::cin >> std::ws, nome)` descarta os espaços em branco iniciais antes de ler, incluindo linhas vazias.

### *Strings* como *Arrays* de Caracteres:

Também é possível representar texto como em C, utilizando um *array* de `char` terminado por `'\0'`. O terminador ocupa uma posição adicional e informa onde o texto termina para as operações que adotam essa convenção.

```cpp
char nome[]{"Ana"};  // {'A', 'n', 'a', '\0'}: quatro elementos.
nome[0] = 'I';
std::cout << nome << '\n';  // Ina.
// nome = "Bia";           // Inválido: atribuição integral.
```

Nessa representação, `=` não copia integralmente o *array* e `==` entre dois *arrays* não compara seu conteúdo. `std::string` será a escolha usual dos exemplos que precisam manipular texto.

> O literal `"Ana"` não pode ser modificado. No exemplo, seus caracteres inicializam um *array* próprio e modificável. A ausência do terminador em um *array* passado como texto a `std::cout` pode provocar leituras além de seus limites.

### `struct`:

Uma `struct` reúne membros de tipos possivelmente diferentes, cada um com armazenamento próprio, como uma ficha com código, nome e preço. A definição descreve o tipo, e o operador `.` seleciona um membro do objeto.

```cpp
struct Produto {
    int codigo{};
    std::string nome{};
    double preco{};
};

Produto produto{10, "Caderno", 15.50};
Produto vazio{};  // codigo = 0, nome vazio, preco = 0.0.
Produto outro{.codigo = 11, .nome = "Lapis", .preco = 2.0};
Produto copia{produto};
copia.preco = 20.0;
std::cout << produto.nome << ' ' << produto.preco << '\n';  // Caderno 15.5.

Produto estoque[]{produto, outro};
estoque[1].preco = 2.50;
std::cout << estoque[1].nome << ' ' << estoque[1].preco << '\n';  // Lapis 2.5.
```

Em C++, o nome `Produto` já identifica o tipo sem repetir `struct` nem criar um `typedef`. Membros podem possuir inicializadores padrão. Nessas estruturas simples, a cópia e a atribuição copiam os membros, incluindo o conteúdo de `std::string`.

> A inicialização com nomes de membros está disponível a partir de C++20 para agregados como este. Os nomes precisam seguir a ordem de declaração, embora seja possível omitir membros. Uma `struct` também pode possuir funções-membro, apresentadas no próximo capítulo.

### `enum class`:

Enumerações definem um tipo com valores nomeados, como estados de um equipamento. `enum class` mantém os nomes dentro do escopo da enumeração e não os converte implicitamente para inteiros.

```cpp
enum class Estado { Desligado, Ligado, EmEspera };
Estado estado{Estado::Ligado};
bool ligado{estado == Estado::Ligado};  // true.
int codigo{static_cast<int>(estado)};   // 1.
// estado = 1;                         // Inválido: int não é Estado.
```

Sem valor explícito, o primeiro enumerador recebe zero e os seguintes recebem o anterior mais um. Em `enum class Codigo { Sucesso = 0, ErroLeitura = 10, ErroEscrita };`, o valor de `ErroEscrita` é `11`.

> O `enum` sem `class`, semelhante ao de C, também existe e possui regras de escopo e conversão menos restritivas. Converter um inteiro para uma enumeração não garante que o resultado corresponda a um dos nomes declarados.

### `union`:

Os membros de uma `union` compartilham armazenamento, como um compartimento que admite formatos diferentes de conteúdo, usados um de cada vez.

```cpp
union Valor {
    int inteiro;
    double decimal;
};

Valor valor{};
valor.inteiro = 10;
std::cout << valor.inteiro << '\n';  // 10.
valor.decimal = 3.5;
std::cout << valor.decimal << '\n';  // 3.5.
```

Seu tamanho comporta o maior membro e os requisitos de alinhamento. A última escrita torna `decimal` o **membro ativo**. Ler `inteiro` nesse momento para tentar converter `3.5` em `3` causa comportamento indefinido.

> Membros como `std::string` exigem cuidados adicionais de construção e destruição em uma `union`.

## Referências e Ponteiros:

### Referências:

Uma **referência** funciona como outro nome para um objeto. Precisa ser inicializada e mantém o vínculo com o mesmo objeto. `const int&` permite apenas consultá-lo por esse acesso.

```cpp
int numero{10};
int copia{numero};
int& referencia{numero};
const int& leitura{numero};

referencia = 20;
std::cout << leitura << ' ' << copia << '\n';  // 20 10.
// leitura = 30;  // Inválido: acesso constante.

int outro{30};
referencia = outro;  // Copia 30 para numero.
outro = 40;
std::cout << numero << ' ' << referencia << '\n';  // 30 30.
```

> Uma referência a um objeto existente perde a validade quando esse objeto deixa de existir. Na declaração local `const int& valor{42};`, o tempo de vida do temporário é estendido até o fim da vida da referência. `int& valor{42};` seria inválido.

No `for` baseado em intervalo, `auto nota` copia cada elemento, `auto& nota` permite modificá-lo e `const auto& nota` permite consultá-lo sem cópia.

```cpp
int notas[]{8, 7, 9, 6};
for (auto& nota : notas) {
    nota++;
}
for (const auto& nota : notas) {
    std::cout << nota << ' ';  // 9 8 10 7.
}
```

### Ponteiros:

Um **ponteiro** pode armazenar o endereço de um objeto. A expressão `&numero` obtém seu endereço e `*ponteiro` acessa o objeto apontado, operação chamada de **desreferenciação**.

```cpp
int numero{10};
int* ponteiro{&numero};
*ponteiro = 20;  // Altera numero.

int outro{30};
ponteiro = &outro;  // Agora aponta para outro.
*ponteiro = 40;
std::cout << numero << ' ' << outro << '\n';  // 20 40.

ponteiro = nullptr;  // Ausência de destino.
if (ponteiro != nullptr) {
    std::cout << *ponteiro << '\n';  // Não executado.
}
```

| Característica | Referência | Ponteiro |
| --- | --- | --- |
| Inicialização | `int& r{numero};` | `int* p{&numero};` |
| Alteração do inteiro | `r = 20;` | `*p = 20;` |
| Mudança de destino | Vínculo fixo. | `p = &outro;` |
| Ausência de destino | Não há referência nula válida. | `p = nullptr;` |
| Consulta constante | `const int& r{numero};` | `const int* p{&numero};` |
| Acesso a um membro de estrutura | `r.membro` | `p->membro`, equivalente a `(*p).membro` |

Copiar um ponteiro copia o endereço. Desreferenciar um ponteiro nulo ou acessar um objeto que já deixou de existir causa comportamento indefinido. Testar `nullptr` não comprova que o objeto ainda existe.

## Funções:

Uma **função** reúne operações sob um nome e informa entradas e retorno, como uma ferramenta com interface definida. **Parâmetros** são as variáveis da definição e **argumentos** são as expressões fornecidas na chamada.

### Retorno, Protótipos e Passagem por Valor:

O **protótipo** declara o nome, o tipo de retorno e os tipos dos parâmetros antes do uso. A definição pode vir depois. Na **passagem por valor**, o parâmetro recebe uma cópia do valor fornecido.

```cpp
#include <iostream>

int incrementar(int valor);  // Também poderia ser int incrementar(int);

int main() {
    int numero{10};
    int resultado{incrementar(numero)};
    std::cout << numero << ' ' << resultado << '\n';  // 10 11.
    return 0;
}

int incrementar(int valor) {
    valor++;
    return valor;
}
```

A instrução `return expressao;` encerra a função e fornece seu resultado. Uma função `void` não retorna valor e pode terminar pelo final do corpo ou antecipadamente com `return;`.

> Em C++, `void funcao();` declara uma função sem parâmetros, assim como `void funcao(void);`. Em C17, a primeira declaração deixa os parâmetros sem especificação. Uma função comum com retorno diferente de `void` precisa fornecer um resultado nos caminhos que terminam normalmente, com a exceção já apresentada de `main`.

### Passagem por Referência e por Ponteiro:

Um parâmetro `T&` permite operar sobre o próprio objeto do chamador. `const T&` permite consultá-lo sem copiar seus dados nem alterá-los por essa referência. Na notação, `T` representa um tipo, como `int` ou `Aluno`.

```cpp
#include <iostream>
#include <string>

struct Aluno {
    std::string nome{};
    double nota{};
};

void aplicar_bonus(Aluno& aluno, double bonus = 0.5) {
    aluno.nota += bonus;
    if (aluno.nota > 10.0) {
        aluno.nota = 10.0;
    }
}

void mostrar(const Aluno& aluno) {
    std::cout << aluno.nome << ": " << aluno.nota << '\n';
}

int main() {
    Aluno turma[]{{"Ana", 8.0}, {"Bruno", 6.5}, {"Carla", 9.0}};

    for (auto& aluno : turma) {
        aplicar_bonus(aluno);
    }
    for (const auto& aluno : turma) {
        mostrar(aluno);
    }
    return 0;
}
```

A turma termina com as notas `8.5`, `7` e `9.5`. Se a primeira repetição utilizar `auto aluno` ou se a função receber `Aluno aluno`, o bônus altera uma cópia e as notas originais permanecem `8`, `6.5` e `9`.

O **argumento padrão** `bonus = 0.5` permite omitir o último argumento. A chamada `aplicar_bonus(aluno, 1.0)` utiliza `1.0` naquela execução. Os argumentos padrão ficam à direita dos obrigatórios e, quando há um protótipo separado, costumam ser especificados apenas nele.

> O exemplo pressupõe notas inicialmente entre zero e dez e bônus não negativos. Outra parte do programa ainda poderia executar `turma[0].nota = 25.0;`. No próximo capítulo, o encapsulamento permitirá controlar essas alterações.

Um parâmetro ponteiro também permite alcançar o objeto do chamador. O ponteiro é recebido por valor, de modo que a função recebe uma cópia do endereço.

```cpp
void incrementar_se_existir(int* valor) {
    if (valor != nullptr) {
        (*valor)++;
    }
}
```

Com `int numero{10};`, a chamada `incrementar_se_existir(&numero);` eleva `numero` para `11`. A chamada `incrementar_se_existir(nullptr);` termina sem acessar um inteiro.

| Parâmetro | Uso comum |
| --- | --- |
| `T valor` | Receber um valor próprio, especialmente para tipos pequenos. |
| `T& valor` | Acessar e possivelmente alterar um objeto existente. |
| `const T& valor` | Consultar um objeto existente sem copiá-lo. |
| `T* valor` | Acessar um objeto por endereço, com possível ausência de destino. |
| `const T* valor` | Consultar por endereço sem modificar o objeto por esse acesso. |

> Não se deve retornar um ponteiro ou uma referência para uma variável local comum, pois ela deixa de existir ao sair da função. Retornar seu valor é permitido.

### *Arrays* como Parâmetros:

Em um parâmetro de função, `const int notas[]` equivale a `const int* notas`. A função recebe um ponteiro para o primeiro elemento do *array* e precisa obter a quantidade separadamente.

```cpp
// Requer <cstddef>.
int somar_notas(const int notas[], std::size_t quantidade) {
    int soma{0};
    for (std::size_t i{0}; i < quantidade; i++) {
        soma += notas[i];
    }
    return soma;
}
```

Para `int notas[]{8, 7, 9, 6};`, a chamada `somar_notas(notas, std::size(notas))` resulta em `30`. Dentro da função, `std::size(notas)` seria inválido e `sizeof notas` mediria o tamanho do ponteiro.

### Sobrecarga de Funções:

A **sobrecarga** (*overloading*) permite utilizar o mesmo nome para funções com diferentes listas de parâmetros. O compilador seleciona a alternativa aplicável conforme os argumentos da chamada.

```cpp
int somar(int a, int b) {
    return a + b;
}

double somar(double a, double b) {
    return a + b;
}
```

| Chamada | Função selecionada | Resultado |
| --- | --- | --- |
| `somar(2, 3)` | `somar(int, int)` | `5` |
| `somar(2.5, 3.5)` | `somar(double, double)` | `6.0` |
| `somar(2, 3.5)` | Nenhuma alternativa é unicamente melhor. | Erro de ambiguidade. |

É possível diferenciar funções pela quantidade ou pelos tipos dos parâmetros. Alterar apenas o retorno ou o nome dos parâmetros não cria uma sobrecarga.

### Recursão:

Uma função **recursiva** chama a si mesma, diretamente ou por outras funções, reduzindo o problema até uma condição de encerramento chamada de **caso base**.

```cpp
unsigned int fatorial(unsigned int n) {
    if (n <= 1) {
        return 1;
    }
    return n * fatorial(n - 1);
}
```

A chamada `fatorial(5)` depende de `fatorial(4)` e assim sucessivamente até `fatorial(1)`. No retorno, os resultados são combinados, produzindo $5 \times 4 \times 3 \times 2 \times 1 = 120$.

> Cada chamada possui seus próprios parâmetros e variáveis locais comuns. Profundidade excessiva pode esgotar recursos, e resultados grandes podem ultrapassar a faixa do tipo. O exemplo atende a valores pequenos.

## Expressões Lambda:

Uma **expressão lambda** define uma operação no próprio ponto de uso. O objeto criado, chamado de **fechamento** (*closure*), possui um tipo próprio, pode armazenar dados e admite chamadas como uma função.

> As *lambdas* são muito usadas como **funções anônimas**. Imagine que dentro de uma função exista uma operação que se repete várias vezes, mas que não tenha utilidade em nenhuma outra parte do programa. Nesse caso, pode-se criar uma *lambda* dentro da própria função, evitando tanto a repetição de código quanto a poluição do escopo global com funções de uso exclusivamente local.

```cpp
auto media = [](int a, int b) -> double { return (a + b) / 2.0; };
auto somar = [](auto a, auto b) { return a + b; };

std::cout << media(7, 8) << '\n';    // 7.5.
std::cout << somar(2, 3.5) << '\n';  // 5.5.
```

Em `[capturas](parametros) -> tipo { corpo }`, pode-se omitir `-> tipo` para que o compilador deduza o tipo de retorno. O `auto` antes do nome da variável deduz o tipo do fechamento.

> O uso de `auto` nos parâmetros torna a *lambda* **genérica**. Em `somar(2, 3.5)`, o compilador deduz `int` para `a` e `double` para `b`, por um mecanismo relacionado aos *templates* do Apêndice A.

### Capturas por Valor e por Referência:

Uma **captura** permite utilizar variáveis locais externas à *lambda*. As capturas são estabelecidas na criação do objeto e os argumentos são fornecidos a cada chamada.

```cpp
int minima{6};
auto por_valor = [minima](int nota) { return nota >= minima; };
auto por_referencia = [&minima](int nota) { return nota >= minima; };

minima = 7;
std::cout << por_valor(6) << '\n';       // 1: conserva a cópia de valor 6.
std::cout << por_referencia(6) << '\n';  // 0: consulta o valor atual, 7.
```

| Captura | Comportamento |
| --- | --- |
| `[]` | Sem capturas. |
| `[x]` | Captura `x` por valor. |
| `[&x]` | Captura `x` por referência. |
| `[=]` | Captura por valor as variáveis locais necessárias. |
| `[&]` | Captura por referência as variáveis locais necessárias. |
| `[x, &y]` | Captura `x` por valor e `y` por referência. |
| `[=, &x]` | Captura `x` por referência e as demais necessárias por valor. |
| `[&, x]` | Captura `x` por valor e as demais necessárias por referência. |

> A captura por referência não prolonga o tempo de vida do objeto. Se uma função retornar uma *lambda* que captura uma variável local comum por referência, acessar essa variável após o retorno causa comportamento indefinido.

### *Lambdas* como Argumentos:

A função `std::ranges::count_if`, disponível em `<algorithm>` desde C++20, conta os elementos que satisfazem uma condição. Utilizando as *lambdas* anteriores, basta trocar o argumento para alterar o critério de aprovação.

```cpp
int notas[]{8, 5, 9, 6, 4};
std::cout << std::ranges::count_if(notas, por_valor) << '\n';       // 3: 8, 9 e 6.
std::cout << std::ranges::count_if(notas, por_referencia) << '\n';  // 2: 8 e 9.
```

### Captura de `this`:

> O ponteiro `this` e os métodos de instância serão apresentados no capítulo de Programação Orientada a Objetos.

Em um método de instância, `[this]` captura o ponteiro para o objeto original. Desde C++17, `[*this]` permite capturar uma cópia do objeto.

```cpp
struct Avaliacao {
    int minima{6};

    auto criterio() const {
        return [this](int nota) { return nota >= minima; };
    }
};

Avaliacao avaliacao{};
auto aprovado = avaliacao.criterio();
avaliacao.minima = 7;
std::cout << aprovado(6) << '\n';  // 0.
```

Com `[this]`, a *lambda* consulta `this->minima`, que passou a valer `7`. Com `[*this]`, a cópia manteria `6` e a saída seria `1`.

> Capturar `this` não prolonga a vida do objeto original. Acessar seus membros por esse ponteiro após a destruição do objeto causa comportamento indefinido.

### Alteração de Cópias com `mutable`:

Por padrão, a *lambda* trata as cópias capturadas como constantes. `mutable` permite alterá-las e conservar as alterações entre chamadas do mesmo objeto.

```cpp
int contador{0};
auto proximo = [contador]() mutable { return ++contador; };

std::cout << proximo() << '\n';  // 1.
std::cout << proximo() << '\n';  // 2.
std::cout << contador << '\n';   // 0.
```

Com `[&contador]`, o incremento alteraria a variável original e dispensaria `mutable`.

## Escopos e Organização de Nomes:

### Escopo e Sombreamento:

O **escopo** determina onde um nome pode ser utilizado. Uma variável local fica disponível a partir de sua declaração até o final do bloco, inclusive nos blocos internos, respeitando eventuais declarações que ocultem seu nome. O escopo mais externo é chamado de **global**.

```cpp
#include <iostream>

int total{100};

int main() {
    int quantidade{5};
    {
        int quantidade{2};  // Sombreamento do nome externo.
        std::cout << quantidade << '\n';  // 2.
    }
    std::cout << quantidade << ' ' << total << '\n';  // 5 100.
    return 0;
}
```

O **sombreamento** (*shadowing*) faz o nome identificar a declaração mais interna, sem eliminar o objeto externo. Escopo indica onde o nome é utilizável, enquanto tempo de vida indica por quanto tempo o objeto existe.

### `namespace`:

Um ***namespace*** agrupa declarações sob um nome, como pastas que permitem organizar arquivos com nomes iguais. O operador `::` seleciona um nome dentro desse grupo.

```cpp
namespace medidas {
    constexpr double pi{3.141592653589793};

    double area_circulo(double raio) {
        return pi * raio * raio;
    }
}

using medidas::area_circulo;  // Disponibiliza o nome individualmente.
namespace med = medidas;      // Apelido para o espaço de nomes.
```

As chamadas `medidas::area_circulo(2.0)`, `area_circulo(2.0)` e `med::area_circulo(2.0)` produzem o mesmo resultado, aproximadamente $12{,}5664$.

> `using namespace std;` permite procurar nomes de todo esse espaço sem escrever `std::`, mas pode gerar conflitos e tornar sua origem menos clara. Os exemplos mantêm o prefixo explícito. `::nome`, sem outro nome à esquerda, procura no escopo global.

### Apelidos com `using` e `typedef`:

`using Nome = Tipo;` cria um nome alternativo para um tipo existente, sem criar um tipo diferente nem modificar seu armazenamento. Por exemplo, `using Contador = unsigned long;` permite declarar `Contador acessos{0};`. 

A declaração equivalente com `typedef` é `typedef unsigned long Contador;`.

---
<a name="2-programacao-orientada-a-objetos"></a>
# 2. Programação Orientada a Objetos

A **Programação Orientada a Objetos** (POO) permite organizar um programa em torno de objetos que possuem características e comportamentos próprios. Uma conta bancária, por exemplo, possui um saldo e admite operações como depósitos e retiradas.

Em C++, a criação desses objetos envolve a definição de tipos próprios, que podem ser utilizados em conjunto com funções livres e outros recursos apresentados no capítulo anterior.

## Classes e Objetos:

Uma **classe** define um tipo de dado por meio de seus membros. Os membros que armazenam dados são chamados de **atributos** (ou dados-membro), enquanto as funções pertencentes à classe são chamadas de **métodos** (ou funções-membro).

Um **objeto** de determinada classe é uma **instância** dessa classe. A classe pode ser comparada ao modelo de uma ficha de cadastro, enquanto cada ficha preenchida corresponde a um objeto com seus próprios dados.

No capítulo anterior, a estrutura `Aluno` armazenava o nome e a nota de um aluno, enquanto uma função externa aplicava o bônus. Essa operação também pode pertencer à própria estrutura:

```cpp
#include <iostream>
#include <string>

struct Aluno {
    std::string nome{};
    double nota{};

    void aplicar_bonus(double bonus) {
        nota += bonus;
        if (nota > 10.0) {
            nota = 10.0;
        }
    }
};

int main() {
    Aluno ana{"Ana", 8.0};
    Aluno bruno{"Bruno", 6.5};

    ana.aplicar_bonus(0.5);

    std::cout << ana.nota << '\n';    // 8.5.
    std::cout << bruno.nota << '\n';  // 6.5.
    return 0;
}
```

A chamada `ana.aplicar_bonus(0.5)` utiliza os atributos de `ana`. Embora os dois objetos possuam o mesmo método, cada um mantém sua própria nota.

Dentro de uma função-membro comum, **`this`** é um ponteiro para o objeto sobre o qual a função foi chamada. Assim, no exemplo, `nota += bonus;` equivale a `this->nota += bonus;`.

O uso explícito de `this` também permite distinguir um atributo de um parâmetro com o mesmo nome:

```cpp
// Dentro de Aluno.
void alterar_nome(const std::string& nome) {
    this->nome = nome;
}
```

Em C++, tanto `struct` quanto `class` definem classes e admitem atributos, métodos, construtores e herança. A diferença está no **acesso padrão** dos membros e da herança.

| Declaração | Acesso padrão aos membros | Herança padrão |
| --- | --- | --- |
| `struct` | Público | Pública |
| `class` | Privado | Privada |

Por convenção, `struct` costuma ser utilizada para agrupar dados de acesso público, enquanto `class` é frequente em tipos que controlam o acesso aos seus membros.

### Construtores e Destrutores:

O **construtor** é uma função-membro especial utilizada na inicialização de um objeto. Possui o mesmo nome da classe e não declara tipo de retorno. Uma classe pode possuir vários construtores, diferenciados pelos parâmetros.

```cpp
#include <iostream>
#include <string>

class Aluno {
public:
    std::string nome{};
    double nota{};

    Aluno() = default;

    Aluno(const std::string& nome, double nota)
        : nome{nome}, nota{nota} {}

    ~Aluno() = default;
};

int main() {
    Aluno a{};
    Aluno b{"Ana", 8.0};

    std::cout << a.nota << '\n';                   // 0.
    std::cout << b.nome << ' ' << b.nota << '\n';  // Ana 8.
    return 0;
}
```

O **construtor padrão** admite uma chamada sem argumentos. No exemplo, `Aluno() = default;` solicita ao compilador a implementação usual desse construtor, que utiliza os inicializadores dos atributos.

O segundo construtor recebe os valores iniciais. A parte após `:` é a **lista de inicialização dos membros**. Em `nome{nome}`, o primeiro `nome` identifica o atributo e o segundo identifica o parâmetro.

> Os membros são inicializados antes da execução do corpo do construtor, seguindo a ordem em que foram declarados na classe. A lista de inicialização também permite inicializar atributos constantes e referências.

```cpp
class Produto {
public:
    const int codigo;
    double preco;

    Produto(int codigo, double preco)
        : codigo{codigo}, preco{preco} {}
};
```

O atributo `codigo` precisa receber seu valor durante a inicialização, pois uma atribuição posterior a um objeto `const` seria inválida.

O **destrutor** é uma função-membro especial executada durante a destruição do objeto. Seu nome corresponde ao da classe precedido de `~`, como `~Aluno()`. Não recebe argumentos nem declara tipo de retorno.

```cpp
#include <iostream>

class Exemplo {
public:
    Exemplo() {
        std::cout << "Objeto criado.\n";
    }

    ~Exemplo() {
        std::cout << "Objeto destruido.\n";
    }
};

int main() {
    std::cout << "Inicio.\n";
    {
        Exemplo objeto{};
        std::cout << "Dentro do bloco.\n";
    }
    std::cout << "Fim.\n";
    return 0;
}
```

A saída acompanha o tempo de vida do objeto local:

```text
Inicio.
Objeto criado.
Dentro do bloco.
Objeto destruido.
Fim.
```

> O compilador pode gerar automaticamente construtores e destrutores quando as condições da classe permitem. Os exemplos com `= default` tornam essa possibilidade explícita. A utilização de destrutores no gerenciamento de memória e de outros recursos será aprofundada no próximo capítulo.

## Abstração e Encapsulamento:

A **abstração** consiste em representar as características e operações relevantes de uma entidade, permitindo utilizá-la sem conhecer todos os detalhes de sua implementação.

O **encapsulamento** reúne os dados e as operações relacionadas em uma unidade e permite controlar o acesso ao seu estado interno.

Em uma conta bancária, por exemplo, o usuário pode solicitar uma retirada informando o valor desejado. A verificação do saldo e sua atualização ficam sob responsabilidade da conta. O usuário precisa conhecer as operações disponíveis e suas condições de utilização, enquanto os detalhes internos podem permanecer ocultos.

C++ oferece três modificadores de acesso:

| Modificador | Acesso permitido |
| --- | --- |
| `public` | Por qualquer parte do programa que tenha acesso ao objeto ou à classe. |
| `private` | Pelos membros da própria classe e pelas entidades declaradas como amigas. |
| `protected` | Pelos membros da classe, pelas entidades amigas e pelas classes derivadas, respeitando as regras de acesso da herança. |

Cada modificador permanece em efeito até a próxima especificação de acesso ou até o fim da classe.

No exemplo de `Aluno`, o método `aplicar_bonus` limita a nota a dez, mas uma atribuição direta como `ana.nota = 25.0;` ainda permite violar essa regra. É possível definir um tipo `Nota` que controle as alterações admitidas.

```cpp
#include <iostream>

class Nota {
private:
    double valor_{};

public:
    bool definir(double valor) {
        if (valor >= 0.0 && valor <= 10.0) {
            valor_ = valor;
            return true;
        }
        return false;
    }

    bool aplicar_bonus(double bonus) {
        if (!(bonus >= 0.0)) {
            return false;
        }

        valor_ += bonus;
        if (valor_ > 10.0) {
            valor_ = 10.0;
        }
        return true;
    }

    double valor() const {
        return valor_;
    }
};

int main() {
    Nota nota{};

    nota.definir(9.5);
    nota.aplicar_bonus(1.0);
    std::cout << nota.valor() << '\n';  // 10.

    bool aceita{nota.definir(25.0)};
    std::cout << aceita << '\n';        // 0.
    std::cout << nota.valor() << '\n';  // 10.

    // nota.valor_ = 25.0;  // Inválido: membro privado.
    return 0;
}
```

A nota começa em zero. O método `definir` aceita apenas valores entre zero e dez, enquanto `aplicar_bonus` rejeita bônus negativos e limita o resultado ao máximo permitido.

| Operação | Retorno | Nota após a operação |
| --- | --- | --- |
| Criação do objeto | — | `0.0` |
| `definir(9.5)` | `true` | `9.5` |
| `aplicar_bonus(1.0)` | `true` | `10.0` |
| `definir(25.0)` | `false` | `10.0` |
| `aplicar_bonus(-2.0)` | `false` | `10.0` |

O conjunto de operações públicas constitui a **interface** da classe. A condição que deve permanecer verdadeira para o objeto, nesse caso $0 \leq \text{nota} \leq 10$, é chamada de **invariante** da classe.

> Métodos utilizados para consultar e alterar atributos são frequentemente chamados de *getters* e *setters*, respectivamente. A classe também pode oferecer operações mais específicas, como `aplicar_bonus`, ou disponibilizar determinados atributos apenas para consulta.

> O sufixo `_` em `valor_` é uma convenção utilizada para distinguir atributos de outras variáveis. Não possui significado especial nessa declaração.

### Métodos Constantes:

O `const` após a lista de parâmetros indica que o método não pode modificar os atributos comuns do objeto por meio de `this`. Essa qualificação permite chamar o método também sobre objetos constantes.

```cpp
// Considerando a classe Nota definida anteriormente.
void mostrar(const Nota& nota) {
    std::cout << nota.valor() << '\n';  // Permitido.
    // nota.definir(5.0);               // Inválido.
}
```

Em `double valor() const`, o `const` qualifica o acesso ao objeto. O tipo de retorno continua sendo `double`.

> Atributos declarados com `mutable` constituem uma exceção ao controle de alteração dos métodos constantes. Esse recurso pode ser utilizado para informações internas auxiliares, como resultados armazenados para consultas posteriores.

## Composição e Herança:

Classes podem se relacionar por meio da utilização de outros objetos como componentes ou pela criação de tipos especializados a partir de tipos existentes.

### Composição:

Na **composição**, um objeto possui outros objetos como membros. Cada componente pode ter seus próprios atributos, métodos e regras de funcionamento.

Uma ficha de aluno, por exemplo, pode reunir um nome e uma nota. O gerenciamento dos valores permitidos fica concentrado na classe `Nota`.

```cpp
// Considerando a classe Nota definida anteriormente.
struct Aluno {
    std::string nome{};
    Nota nota{};
};

Aluno aluno{"Ana"};

aluno.nota.definir(8.0);
aluno.nota.aplicar_bonus(0.5);

std::cout << aluno.nome << ' '
          << aluno.nota.valor() << '\n';  // Ana 8.5.
```

A expressão `aluno.nota.valor()` seleciona o membro `nota` de `aluno` e chama o método `valor()` desse componente.

Os objetos armazenados diretamente como membros são construídos durante a construção do objeto que os contém e destruídos durante sua destruição.

### Herança:

A **herança** permite definir uma classe a partir de outra. A classe original é chamada de **classe base** (ou superclasse), enquanto a especializada é chamada de **classe derivada** (ou subclasse).

Uma classe derivada pode acrescentar atributos e métodos, além de utilizar os membros herdados conforme as regras de acesso.

```cpp
#include <iostream>
#include <string>

class Pessoa {
private:
    std::string nome_;

public:
    Pessoa(const std::string& nome)
        : nome_{nome} {}

    const std::string& nome() const {
        return nome_;
    }
};

class Aluno : public Pessoa {
private:
    int matricula_;

public:
    Aluno(const std::string& nome, int matricula)
        : Pessoa{nome}, matricula_{matricula} {}

    int matricula() const {
        return matricula_;
    }
};

int main() {
    Aluno aluno{"Ana", 123};

    std::cout << aluno.nome() << '\n';       // Ana.
    std::cout << aluno.matricula() << '\n';  // 123.
    return 0;
}
```

Em `class Aluno : public Pessoa`, `Aluno` herda publicamente de `Pessoa`. O método `nome()` está disponível em `Aluno`, e o método `matricula()` acrescenta uma operação específica desse tipo.

Na lista de inicialização, `Pessoa{nome}` chama o construtor da classe base. A parte correspondente à base é construída antes dos atributos próprios da classe derivada. Durante a destruição, a ordem é inversa.

O atributo `nome_` continua pertencendo à parte `Pessoa` do objeto, mas seu acesso direto permanece privado. Os métodos de `Aluno` podem consultá-lo por meio de `nome()`.

### Modificadores de Herança:

O modificador utilizado na herança determina como os membros públicos e protegidos da base ficam acessíveis na classe derivada.

| Acesso original na base | Herança `public` | Herança `protected` | Herança `private` |
| --- | --- | --- | --- |
| `public` | Público | Protegido | Privado |
| `protected` | Protegido | Protegido | Privado |
| `private` | Sem acesso direto | Sem acesso direto | Sem acesso direto |

A herança pública permite tratar um objeto da classe derivada como um objeto da classe base por meio de referências e ponteiros.

```cpp
// Considerando as classes Pessoa e Aluno anteriores.
Aluno aluno{"Ana", 123};

const Pessoa& pessoa{aluno};
const Pessoa* ponteiro{&aluno};

std::cout << pessoa.nome() << '\n';      // Ana.
std::cout << ponteiro->nome() << '\n';   // Ana.
// pessoa.matricula();  // Inválido: Pessoa não declara matricula().
```

A referência `pessoa` continua associada ao mesmo objeto `Aluno`, mas disponibiliza as operações declaradas na interface de `Pessoa`.

> C++ também permite **herança múltipla**, na qual uma classe possui mais de uma classe base, como em `class C : public A, public B`. Essa possibilidade exige cuidados adicionais com ambiguidades e com a existência de bases comuns.

## Polimorfismo:

O **polimorfismo** permite utilizar uma mesma operação com diferentes tipos, obtendo comportamentos adequados a cada um deles.

Em C++, duas formas frequentes são:

- **Polimorfismo estático:** a operação é determinada durante a compilação, como na sobrecarga de funções e na utilização de *templates*.
- **Polimorfismo dinâmico:** a implementação de uma função virtual pode ser selecionada durante a execução conforme o tipo do objeto acessado.

Considere um programa que precisa calcular a área de diferentes figuras geométricas. Um retângulo utiliza o produto da base pela altura, enquanto um círculo utiliza o produto de $\pi$ pelo quadrado do raio. Ambos admitem a operação `area()`, mas realizam cálculos diferentes.

### Funções Virtuais e Sobrescrita:

A palavra-chave **`virtual`** permite que uma função-membro tenha sua implementação substituída em classes derivadas. Essa redefinição é chamada de **sobrescrita** (*overriding*).

O especificador **`override`** solicita ao compilador que verifique se o método realmente sobrescreve uma função virtual da classe base.

```cpp
#include <iostream>
#include <numbers>

class Forma {
public:
    virtual double area() const = 0;
    virtual ~Forma() = default;
};

class Retangulo : public Forma {
private:
    double base_;
    double altura_;

public:
    Retangulo(double base, double altura)
        : base_{base}, altura_{altura} {}

    double area() const override {
        return base_ * altura_;
    }
};

class Circulo : public Forma {
private:
    double raio_;

public:
    Circulo(double raio)
        : raio_{raio} {}

    double area() const override {
        return std::numbers::pi * raio_ * raio_;
    }
};

void mostrar_area(const Forma& forma) {
    std::cout << forma.area() << '\n';
}

int main() {
    Retangulo retangulo{4.0, 3.0};
    Circulo circulo{2.0};

    mostrar_area(retangulo);  // 12.
    mostrar_area(circulo);    // Aproximadamente 12.5664.
    return 0;
}
```

A função `mostrar_area` recebe uma referência para `Forma`. A chamada `forma.area()` seleciona a implementação correspondente ao objeto recebido.

| Objeto recebido | Implementação utilizada | Cálculo |
| --- | --- | --- |
| `retangulo` | `Retangulo::area()` | $4 \times 3 = 12$ |
| `circulo` | `Circulo::area()` | $\pi \times 2^2 \approx 12{,}5664$ |

Outras figuras podem ser acrescentadas por meio de novas classes derivadas que implementem `area()`. A função `mostrar_area` permanece aplicável a todas elas.

> O cabeçalho `<numbers>`, disponível a partir de C++20, fornece constantes matemáticas como `std::numbers::pi`. O exemplo pressupõe dimensões válidas.

### Classes Abstratas:

Uma **função virtual pura** é declarada utilizando `= 0`, como em `virtual double area() const = 0;`. Uma classe que possui pelo menos uma função virtual pura sem uma sobrescrita concreta correspondente é chamada de **classe abstrata**.

Uma classe abstrata não pode ser instanciada diretamente, mas pode possuir atributos, construtores, métodos implementados e servir como tipo de referência ou ponteiro.

```cpp
// Considerando as classes geométricas anteriores.
// Forma figura;  // Inválido: classe abstrata.

Retangulo retangulo{4.0, 3.0};
Circulo circulo{2.0};

const Forma* figuras[]{&retangulo, &circulo};

for (const Forma* figura : figuras) {
    std::cout << figura->area() << '\n';
}
// 12.
// 12.5664.
```

O *array* armazena ponteiros do mesmo tipo, `const Forma*`, que apontam para objetos de tipos diferentes. Cada chamada utiliza a implementação correspondente ao seu destino.

Uma classe derivada que ainda possui funções virtuais puras sem implementação concreta também permanece abstrata.

> O destrutor de `Forma` foi declarado como `virtual` para permitir a destruição adequada de objetos derivados quando a liberação é realizada por meio de um ponteiro para a base. Esse caso será retomado no capítulo de memória.

### Sobrecarga e Sobrescrita:

Apesar da semelhança entre os termos, os mecanismos possuem finalidades diferentes.

| Característica | Sobrecarga (*overloading*) | Sobrescrita (*overriding*) |
| --- | --- | --- |
| Finalidade | Oferecer diferentes operações sob o mesmo nome. | Especializar uma operação virtual herdada. |
| Parâmetros | Listas de parâmetros diferentes. | Parâmetros correspondentes aos da função virtual. |
| Herança | Dispensável. | Necessária. |
| Seleção | Durante a compilação. | Pode ocorrer durante a execução. |
| Exemplo | `somar(int, int)` e `somar(double, double)`. | `Forma::area()` e `Circulo::area()`. |

O `const` de uma função-membro também participa da correspondência necessária à sobrescrita. Se `Circulo` declarasse `double area() override`, a ausência de `const` produziria um erro de compilação.

> Uma função virtual pode ser marcada com `final` para impedir novas sobrescritas. Uma classe também pode receber essa especificação, como em `class Circulo final : public Forma`, impedindo que outras classes derivem dela.

## Membros Estáticos e de Instância:

Os membros de dados comuns pertencem individualmente a cada objeto. Um membro de dados declarado com **`static`** pertence à classe e possui armazenamento compartilhado entre suas instâncias.

Por exemplo, cada nota possui um valor individual, mas todas podem utilizar o mesmo limite máximo e a mesma operação de validação.

```cpp
#include <iostream>

class Nota {
private:
    double valor_{};

public:
    static constexpr double maxima{10.0};

    static bool valida(double valor) {
        return valor >= 0.0 && valor <= maxima;
    }

    bool definir(double valor) {
        if (!valida(valor)) {
            return false;
        }
        valor_ = valor;
        return true;
    }

    double valor() const {
        return valor_;
    }
};

int main() {
    Nota a{}, b{};
    a.definir(8.0);
    b.definir(6.5);

    std::cout << a.valor() << '\n';          // 8.
    std::cout << b.valor() << '\n';          // 6.5.
    std::cout << Nota::maxima << '\n';       // 10.
    std::cout << Nota::valida(12) << '\n';   // 0.
    return 0;
}
```

Cada objeto possui seu próprio `valor_`. O atributo `maxima` é comum à classe, e o método `valida` consegue verificar qualquer valor recebido sem precisar consultar uma nota específica.

O operador `::` permite acessar os membros estáticos diretamente pelo nome da classe, inclusive quando nenhum objeto foi criado.

| Característica | Membro de instância | Membro estático |
| --- | --- | --- |
| Associação | Objeto individual. | Classe. |
| Armazenamento de um atributo | Uma ocorrência por objeto. | Uma ocorrência compartilhada. |
| Acesso usual | `a.valor()` | `Nota::valida(8.0)` |
| Ponteiro `this` em métodos | Disponível. | Indisponível. |
| Acesso direto a atributos de instância | Permitido. | Exige um objeto explícito. |

Um método estático pode receber um objeto como argumento e acessar seus membros normalmente, respeitando as regras de acesso. Como pertence à classe, também possui acesso aos membros privados dela.

```cpp
// Dentro da seção pública de Nota.
static bool iguais(const Nota& a, const Nota& b) {
    return a.valor_ == b.valor_;
}
```

O `static` também pode ser utilizado com atributos modificáveis. A partir de C++17, `inline static` permite defini-los e inicializá-los diretamente na classe.

```cpp
class Configuracao {
public:
    inline static int volume{50};
};

Configuracao a{}, b{};
a.volume = 80;

std::cout << b.volume << '\n';               // 80.
std::cout << Configuracao::volume << '\n';   // 80.
```

> `static` e `const` possuem finalidades independentes. O primeiro indica a associação do membro à classe, enquanto o segundo restringe sua alteração. Um membro `static constexpr`, como `Nota::maxima`, também é implicitamente `inline` em C++20.

## Sobrecarga de Operadores:

A **sobrecarga de operadores** permite definir o comportamento de operadores existentes quando aplicados a tipos próprios.

O operador `+`, por exemplo, realiza uma soma entre números e uma concatenação entre objetos `std::string`. Uma classe que representa vetores matemáticos pode definir esse mesmo operador para realizar a soma de suas componentes.

```cpp
#include <iostream>

class Vetor {
private:
    int x_;
    int y_;

public:
    Vetor(int x, int y)
        : x_{x}, y_{y} {}

    Vetor operator+(const Vetor& outro) const {
        return Vetor{x_ + outro.x_, y_ + outro.y_};
    }

    bool operator==(const Vetor& outro) const {
        return x_ == outro.x_ && y_ == outro.y_;
    }

    void mostrar() const {
        std::cout << '(' << x_ << ", " << y_ << ')';
    }
};

int main() {
    Vetor a{2, 3};
    Vetor b{4, 1};

    Vetor soma{a + b};
    soma.mostrar();                       // (6, 4).
    std::cout << '\n';

    std::cout << (a == b) << '\n';        // 0.
    std::cout << (soma == Vetor{6, 4}) << '\n';  // 1.
    return 0;
}
```

A palavra-chave `operator`, seguida do símbolo desejado, identifica a operação implementada. No exemplo, as duas expressões abaixo são equivalentes:

```cpp
Vetor soma{a + b};
Vetor outra_soma{a.operator+(b)};
```

O primeiro operando corresponde ao objeto que realiza a chamada, e o segundo é recebido pelo parâmetro `outro`. O método pode acessar os atributos privados de `outro` porque ambos os objetos pertencem à mesma classe.

A sobrecarga possui algumas restrições:

- Pelo menos um dos operandos deve possuir tipo de classe ou enumeração nas sobrecargas usuais de operadores.
- Não é possível criar novos símbolos de operadores.
- A precedência, a associatividade e a quantidade de operandos dos operadores existentes são preservadas.
- Alguns operadores, como `::`, `.`, `.*` e `?:`, não podem ser sobrecarregados.
- Em C++20, operadores como `=`, `[]`, `()` e `->` precisam ser implementados como funções-membro.

> Uma boa sobrecarga preserva o significado esperado para a operação. No exemplo, `a + b` produz um novo vetor e mantém os operandos originais. Uma eventual implementação de `a += b` normalmente modificaria o próprio `a`.

## Funções `friend`:

Uma **função `friend`** é uma função que recebe permissão explícita para acessar os membros privados e protegidos de uma classe. A permissão é concedida pela própria classe.

> Esse recurso é útil, por exemplo, na sobrecarga de `<<` para permitir a impressão de um objeto com `std::cout`.

Na expressão `std::cout << vetor`, o primeiro operando é o fluxo de saída. Como o objeto `Vetor` aparece à direita, a operação pode ser implementada por uma função livre que recebe os dois operandos.

```cpp
#include <iostream>

class Vetor {
private:
    int x_;
    int y_;

public:
    Vetor(int x, int y)
        : x_{x}, y_{y} {}

    friend std::ostream& operator<<(std::ostream& saida,
                                    const Vetor& vetor);
};

std::ostream& operator<<(std::ostream& saida, const Vetor& vetor) {
    saida << '(' << vetor.x_ << ", " << vetor.y_ << ')';
    return saida;
}

int main() {
    Vetor a{2, 3};
    Vetor b{4, 1};

    std::cout << a << " e " << b << '\n';  // (2, 3) e (4, 1).
    return 0;
}
```

A declaração `friend` permite que a função externa consulte `x_` e `y_` diretamente. A função continua sendo uma função livre, sem um ponteiro `this` associado à classe `Vetor`.

O parâmetro `std::ostream&` recebe uma referência para o fluxo de saída. O retorno dessa mesma referência permite encadear operações, como em `std::cout << a << b;`.

Funções `friend` também podem ser utilizadas independentemente da sobrecarga de operadores. Da mesma forma, uma função externa pode implementar um operador sem receber a permissão `friend` quando a interface pública da classe já oferece os dados necessários.

> Esse acesso pode ser concedido a uma classe inteira com `friend class Nome;`. Ela não é automaticamente recíproca, transitiva ou herdada.

---
<a name="3-memoria-tempo-de-vida-e-recursos"></a>
# 3. Memória, Tempo de Vida e Recursos

Uma função pode criar uma turma, preencher seus dados e devolvê-la ao chamador. Ao terminar a função, suas variáveis locais comuns deixam de existir. Para entender quais dados continuam disponíveis, é preciso distinguir o espaço reservado, os objetos que o utilizam e a responsabilidade pela liberação.

> Os fragmentos com `Aluno` utilizam a estrutura definida em **Alocação de Memória**. Os exemplos com ponteiros inteligentes pressupõem `<memory>` e os que utilizam `std::move`, também `<utility>`.

## Armazenamento e Tempo de Vida:

- **Escopo:** região do código em que um nome pode ser utilizado.
- **Duração do armazenamento:** período durante o qual o espaço de memória permanece reservado.
- **Tempo de vida:** período durante o qual um objeto existe naquele espaço.

C++ possui quatro categorias de duração de armazenamento.

| Duração | Exemplo | Período de armazenamento |
| --- | --- | --- |
| Automática | Variável local comum. | Normalmente, até a saída do bloco. |
| Estática | Variável global ou local com `static`. | Toda a execução do programa. |
| Por linha de execução | Variável com `thread_local`. | Duração da respectiva linha de execução (*thread*). |
| Dinâmica | Espaço obtido por `new`. | Da alocação até a liberação correspondente. |

Uma variável local com `static` conserva seu valor entre chamadas, embora seu nome continue restrito ao bloco.

```cpp
#include <iostream>

void registrar() {
    int local{};
    static int persistente{};

    std::cout << ++local << ' ' << ++persistente << '\n';
}

int main() {
    registrar();  // 1 1.
    registrar();  // 1 2.
    registrar();  // 1 3.
    return 0;
}
```

Cada chamada cria um novo `local`. As três chamadas utilizam o mesmo `persistente`, inicializado uma única vez.

> Em C++20, `auto` solicita dedução de tipo. Uma declaração como `static auto contador = 0;` combina duração estática com a dedução do tipo `int`.

### Validade de Referências e Ponteiros:

O tempo de vida de um ponteiro pode ultrapassar o do objeto apontado. Nesse caso, o ponteiro fica **pendente** (*dangling pointer*).

```cpp
int* ponteiro{nullptr};
{
    int numero{10};
    ponteiro = &numero;
    std::cout << *ponteiro << '\n';  // 10.
}
// std::cout << *ponteiro;  // Comportamento indefinido.
ponteiro = nullptr;
```

O mesmo problema ocorre ao retornar uma referência ou um ponteiro para uma variável local comum. Retornar o objeto por valor permite ao chamador receber um resultado com tempo de vida próprio.

> Em implementações usuais, a pilha de chamadas (*stack*) acomoda dados de chamadas e variáveis automáticas, enquanto a área de alocação dinâmica (*heap*) atende a reservas de duração variável. A linguagem não exige essa organização física. Recursão profunda e grandes objetos locais podem esgotar a pilha disponível.

## Alocação de Memória:

**Alocar memória** significa reservar espaço para armazenar dados. Um *array* como `Aluno turma[30];` possui tamanho fixo. Para uma quantidade de alunos informada durante a execução, pode-se utilizar `std::vector`, disponível em `<vector>`.

Em `std::vector<Aluno>`, o tipo entre `<` e `>` indica o tipo dos elementos. O próprio vetor administra a memória necessária para armazená-los.

```cpp
#include <iostream>
#include <string>
#include <vector>

struct Aluno {
    std::string nome{};
    double nota{};
};

int main() {
    int quantidade{};
    if (!(std::cin >> quantidade) || quantidade < 1 || quantidade > 60) {
        return 1;
    }

    std::vector<Aluno> turma(quantidade);
    turma[0] = {"Ana", 8.0};

    std::cout << turma.size() << ' ' << turma[0].nome << '\n';
    return 0;
}
```

Com a entrada `3`, a saída é `3 Ana`. A variável `turma` possui duração automática, enquanto os três alunos ocupam armazenamento dinâmico administrado pelo vetor. Ao sair de `main`, a destruição do vetor também libera esse armazenamento.

> Em vetores de números, a escolha dos delimitadores pode mudar o significado da inicialização. `std::vector<int> a(3);` cria três inteiros com valor zero. `std::vector<int> b{3};` cria um único inteiro com valor três.

A distinção entre armazenamento e tempo de vida também aparece quando o vetor é esvaziado. O trecho abaixo continua o exemplo anterior, antes do retorno de `main`.

```cpp
Aluno& primeira{turma[0]};
std::cout << primeira.nome << '\n';  // Ana.

turma.clear();

std::cout << turma.size() << '\n';  // 0.
// std::cout << primeira.nome;      // A aluna já foi destruída.
```

`clear()` destrói os elementos, mas preserva a capacidade do vetor para futuras inserções. O espaço pode continuar reservado mesmo depois que os objetos deixaram de existir.

> Uma operação de crescimento que realoque os elementos também invalida referências e ponteiros para os endereços anteriores.

### Alocação Manual com `new` e `delete`:

Uma expressão `new` reserva armazenamento, inicializa o objeto e fornece um ponteiro para ele. A expressão `delete` destrói o objeto e libera o armazenamento correspondente.

```cpp
Aluno* aluno{new Aluno{"Ana", 8.0}};
Aluno* outro{aluno};  // Copia o endereço.

outro->nota = 9.0;
std::cout << aluno->nota << '\n';  // 9.

delete aluno;
aluno = nullptr;
// outro->nota = 7.0;  // Erro: Uso após a liberação.
// delete outro;       // Erro: Liberação duplicada.
```

Os dois ponteiros davam acesso ao mesmo aluno. Atribuir `nullptr` a um deles não altera o outro. Se o programa perdesse ambos os endereços antes do `delete`, a reserva ficaria inacessível, provocando um **vazamento de memória** (*memory leak*).

| Reserva | Liberação correspondente |
| --- | --- |
| `new Aluno{}` | `delete aluno;` |
| `new Aluno[quantidade]` | `delete[] turma;` |
| `std::malloc` ou `std::calloc` de `<cstdlib>` | `std::free` |

Na forma usual, se `new` não conseguir reservar a memória, será lançada uma exceção `std::bad_alloc`, definida em `<new>`. Aplicar `delete` a um ponteiro nulo é permitido.

> As funções herdadas de C administram blocos de memória sem chamar construtores e destrutores. As formas de liberação da tabela não são intercambiáveis. Para grupos de tamanho variável, `std::vector` já administra a reserva e a liberação.

## Destrutores e Gerenciamento de Recursos com RAII:

Objetos locais comuns são destruídos na ordem inversa à conclusão de sua construção. Em uma classe, executa-se primeiro o corpo do destrutor, depois são destruídos os membros na ordem inversa de declaração e, por fim, as classes base na ordem inversa de construção.

```cpp
#include <iostream>
#include <string>

struct Registro {
    std::string nome;

    ~Registro() {
        std::cout << nome << '\n';
    }
};

struct Relatorio {
    Registro cabecalho{"Cabecalho"};
    Registro dados{"Dados"};

    ~Relatorio() {
        std::cout << "Relatorio\n";
    }
};

int main() {
    Registro inicio{"Inicio"};
    Relatorio relatorio{};
    return 0;
}
```

A saída acompanha a ordem de destruição dos objetos.

```text
Relatorio
Dados
Cabecalho
Inicio
```

> O objeto `relatorio` foi construído por último. Após a execução do corpo de `~Relatorio()`, seus membros são destruídos automaticamente, começando por `dados`.

### Gerenciamento de Recursos:

Um **recurso** é algo que o programa adquire para utilizar e precisa liberar posteriormente, como uma região de memória, um arquivo aberto ou uma conexão de rede.

**RAII** (*Resource Acquisition Is Initialization*) é uma técnica que associa a responsabilidade por um recurso ao tempo de vida de um objeto. A inicialização estabelece essa responsabilidade e o destrutor realiza a liberação.

A classe `std::ifstream`, disponível em `<fstream>`, permite abrir um arquivo para leitura. Seu destrutor fecha o arquivo se ele estiver aberto.

```cpp
#include <fstream>

bool ler_nota(double& nota) {
    std::ifstream arquivo{"nota.txt"};
    double valor{};

    if (!(arquivo >> valor)) {
        return false;
    }

    nota = valor;
    return true;
}
```

Se `nota.txt` contiver `8.5`, a função atribui esse valor a `nota` e retorna `true`. Se contiver `abc`, a leitura falha e a função retorna `false`, preservando o valor anterior de `nota`. Nos dois caminhos, o objeto `arquivo` é destruído e o arquivo é fechado.

O mesmo princípio permite que `std::string` e `std::vector` liberem a memória que administram. Uma classe que os utiliza como membros já se beneficia de seus destrutores.

> RAII também se aplica à saída de um bloco durante o tratamento de uma exceção. O recurso pode ser liberado assim que termina a responsabilidade do objeto, sem depender de um coletor de lixo.

## Tratamento de Exceções:

Uma **exceção** permite interromper o fluxo normal de execução e comunicar uma falha a um trecho capaz de tratá-la. O tratamento pode ocorrer na própria função ou em uma das funções que a chamaram.

| Palavra-chave | Função |
| --- | --- |
| `throw` | Lança uma exceção. |
| `try` | Delimita o trecho para o qual são definidos os tratamentos. |
| `catch` | Recebe e trata uma exceção de tipo compatível. |

A função anterior pode retornar diretamente a nota e lançar uma exceção quando não conseguir obtê-la.

```cpp
#include <fstream>
#include <iostream>
#include <stdexcept>

double ler_nota() {
    std::ifstream arquivo{"nota.txt"};
    if (!arquivo) {
        throw std::runtime_error{"Falha ao abrir o arquivo."};
    }

    double nota{};
    if (!(arquivo >> nota)) {
        throw std::runtime_error{"Falha ao ler a nota."};
    }

    return nota;
}

int main() {
    try {
        double nota{ler_nota()};
        std::cout << "Nota: " << nota << '\n';
    } catch (const std::runtime_error& erro) {
        std::cerr << erro.what() << '\n';
        return 1;
    }
    return 0;
}
```

`std::runtime_error` representa um erro detectado durante a execução. O método `what()` fornece a mensagem armazenada na exceção, e `std::cerr` é o fluxo padrão de saída de erros.

Se `nota.txt` contiver `abc`, a execução segue a seguinte ordem:

1. A abertura tem sucesso, mas a extração para `double` falha.
2. `throw` lança a exceção com a mensagem `Falha ao ler a nota.`
3. Ao sair de `ler_nota`, o objeto `arquivo` é destruído e fecha o arquivo.
4. O `catch` de `main` recebe a exceção e exibe a mensagem. A impressão da nota é ignorada.

A saída dos blocos com a destruição dos objetos locais já construídos durante a propagação da exceção é chamada de **desempilhamento** (*stack unwinding*). Um ponteiro simples local também deixa de existir nessa saída, mas isso não libera uma alocação feita manualmente com `new`.

> Um `try` pode possuir vários tratamentos. O primeiro `catch` compatível é selecionado, por isso os tipos mais específicos devem aparecer antes dos mais gerais. `catch (...)` aceita qualquer exceção e deve ser o último. Sem tratamento compatível, o programa chama `std::terminate`.

## Propriedade e Ponteiros Inteligentes:

A **propriedade** (*ownership*) de um recurso indica quem responde por sua liberação. Uma função que recebe `const Aluno&` para exibir uma nota precisa apenas acessar o aluno. Já uma função que cria um aluno dinamicamente precisa definir quem ficará responsável por ele.

Os **ponteiros inteligentes** (*smart pointers*), disponíveis em `<memory>`, aplicam RAII ao gerenciamento de objetos acessados por ponteiros.

| Tipo | Relação com o objeto | Quando o objeto é destruído |
| --- | --- | --- |
| `T&` ou `T*` como acesso simples | Sem propriedade. | Depende de quem administra o objeto. |
| `std::unique_ptr<T>` | Propriedade exclusiva. | Quando o proprietário libera o objeto. |
| `std::shared_ptr<T>` | Propriedade compartilhada. | Quando o último proprietário libera o objeto. |
| `std::weak_ptr<T>` | Observação de um objeto compartilhado. | A existência do observador não adia a destruição. |

### Propriedade Exclusiva com `std::unique_ptr`:

`std::make_unique<T>` cria um objeto e devolve um `std::unique_ptr<T>` responsável por ele. Os argumentos fornecidos são encaminhados à inicialização do objeto.

```cpp
auto aluno = std::make_unique<Aluno>();
aluno->nome = "Ana";
aluno->nota = 8.0;

Aluno* acesso{aluno.get()};
std::cout << acesso->nome << '\n';  // Ana.

// auto copia = aluno;  // Inválido: propriedade exclusiva.
aluno.reset();          // Destrói o aluno e esvazia o ponteiro.
// acesso->nota = 9.0;  // Inválido: o destino deixou de existir.
```

`get()` fornece o ponteiro simples para acesso ao objeto. Se `reset()` fosse omitido, o aluno seria destruído automaticamente ao final do bloco.

> Não se deve aplicar `delete` ao resultado de `get()` nem criar outro proprietário independente a partir desse endereço. Isso pode provocar uma liberação duplicada.

### Destrutores Virtuais:

No capítulo anterior, `Forma` possuía um destrutor virtual. A importância dessa declaração aparece quando o proprietário utiliza o tipo da base para administrar um objeto derivado.

```cpp
// Considerando Forma e Circulo do capítulo de POO.
std::unique_ptr<Forma> figura{std::make_unique<Circulo>(2.0)};
std::cout << figura->area() << '\n';  // Aproximadamente 12.5664.
```

Ao sair do bloco, o ponteiro inteligente libera o círculo por meio de um `Forma*`. A declaração `virtual ~Forma() = default;` permite executar a destruição de `Circulo` e, em seguida, a de `Forma`. Sem o destrutor virtual, essa forma de liberação teria comportamento indefinido.

### Propriedade Compartilhada e Observação:

O `std::shared_ptr` permite que vários ponteiros compartilhem a propriedade de um mesmo objeto. Para isso, é mantida uma **contagem de referências fortes**, correspondente à quantidade de proprietários do objeto.

Ao copiar um `shared_ptr`, essa contagem aumenta. Quando um dos proprietários é destruído ou libera sua participação por meio de `reset()`, a contagem diminui. Ao atingir zero, o objeto é destruído automaticamente.

Em algumas situações, entretanto, uma parte do programa precisa acessar um objeto enquanto ele existir, mas não deve impedir sua destruição. Para isso, utiliza-se o **`std::weak_ptr`**.

O `weak_ptr` é um ponteiro inteligente que mantém uma **referência fraca** a um objeto administrado por `shared_ptr`. Sua criação não aumenta a contagem de referências fortes. Quando o último proprietário é liberado, o objeto é destruído normalmente e os `weak_ptr` associados passam a indicar que ele expirou.

```cpp
auto a = std::make_shared<Aluno>();
a->nome = "Ana";
a->nota = 8.0;

auto b = a;                        // Dois proprietários.
std::weak_ptr<Aluno> consulta{a};  // Observador, sem propriedade.

b->nota = 9.0;
std::cout << a->nota << '\n';      // 9.
a.reset();                         // Resta um proprietário.

if (auto aluno = consulta.lock()) {
    std::cout << aluno->nome << '\n';  // Ana.
}

b.reset();  // Último proprietário liberado. O aluno é destruído.

std::cout << consulta.expired() << '\n';  // 1.

if (auto aluno = consulta.lock()) {
    std::cout << aluno->nome << '\n';     // Não executado.
}
```

Como o objeto observado pode deixar de existir, o `weak_ptr` não permite acessá-lo diretamente por `*` ou `->`. Para consultar o objeto, utiliza-se um dos seguintes métodos:

- **`expired()`** verifica se o objeto já não possui proprietários.
- **`lock()`** tenta obter um `shared_ptr` para o objeto observado. Se ele ainda existir, a operação cria temporariamente um novo proprietário, garantindo sua existência durante o acesso. Caso contrário, retorna um `shared_ptr` vazio.

| Momento | Proprietários do aluno | Referências fortes |
| --- | --- | --- |
| Após `make_shared` | `a` | 1 |
| Após `auto b = a` | `a` e `b` | 2 |
| Após a criação de `consulta` | `a` e `b` | 2 |
| Após `a.reset()` | `b` | 1 |
| Dentro do primeiro `if` | `b` e `aluno` | 2 |
| Após o primeiro `if` | `b` | 1 |
| Após `b.reset()` | Nenhum. O aluno é destruído. | 0 |
| Após a segunda chamada de `lock()` | Nenhum. A chamada retorna um ponteiro vazio. | 0 |

O próprio `weak_ptr` continua existindo após a destruição do aluno. As informações de controle necessárias para identificar que o objeto expirou permanecem disponíveis enquanto houver observadores associados.

Uma aplicação desse recurso seria um sistema em que uma escola mantém a propriedade dos cadastros de alunos, enquanto outras partes do programa apenas consultam esses cadastros. A utilização de `weak_ptr` permite que a remoção de um cadastro pela escola resulte na destruição do objeto quando não houver mais proprietários, mesmo que ainda existam referências de consulta.

> Outra aplicação é evitar **ciclos de propriedade**. Se dois objetos mantiverem um `shared_ptr` um para o outro, mesmo depois que o restante do programa abandonar ambos, cada um manterá o outro vivo. Substituir uma das relações de propriedade por um `weak_ptr` permite interromper o ciclo.

## Cópia e Movimentação:

Na **cópia**, um objeto recebe o valor de outro. O que passa a ser independente ou compartilhado depende de como o tipo implementa essa operação.

A **movimentação** permite que o destino aproveite recursos da origem. A função `std::move`, disponível em `<utility>`, indica que a origem pode ser utilizada dessa forma. A transferência é realizada pela operação de construção ou atribuição selecionada.

```cpp
auto origem = std::make_unique<Aluno>();
origem->nome = "Ana";

auto destino = std::move(origem);

std::cout << (origem == nullptr) << '\n';  // 1.
std::cout << destino->nome << '\n';        // Ana.
```

O aluno permanece no mesmo endereço. Apenas a responsabilidade pela sua destruição passa de `origem` para `destino`.

| Operação | Origem após a operação | Destino |
| --- | --- | --- |
| Copiar um `Aluno` com nome e nota | Mantém seus dados. | Outro aluno com os mesmos valores iniciais. |
| Copiar um `shared_ptr<Aluno>` | Continua proprietária. | Compartilha o mesmo aluno. |
| Mover um `unique_ptr<Aluno>` | Fica vazia. | Assume a propriedade exclusiva. |

> O estado vazio após a movimentação é garantido para `std::unique_ptr`. Para outros tipos, como `std::string`, o objeto de origem permanece válido, mas seu conteúdo pode ficar em um estado não especificado. Pode-se atribuir um novo valor antes de reutilizá-lo.

## Regra do Zero:

Ao definir uma classe, o compilador pode gerar automaticamente as operações necessárias para copiar, movimentar e destruir seus objetos. Essas operações utilizam os mecanismos correspondentes de cada membro da classe.

Entretanto, quando uma classe administra diretamente um recurso, as operações geradas pelo compilador podem produzir resultados indesejados.

Considere uma turma que armazena seus alunos em um *array* alocado dinamicamente.

```cpp
struct Turma {
    Aluno* alunos{new Aluno[30]};

    ~Turma() {
        delete[] alunos;
    }
};
```

O destrutor garante a liberação do *array* ao final da vida do objeto. Porém, surge um problema ao copiar a turma.

```cpp
Turma original{};
Turma copia{original};  // Copia o endereço do array.

copia.alunos[0].nota = 10.0;

std::cout << original.alunos[0].nota << '\n';  // 10.
std::cout << copia.alunos[0].nota << '\n';     // 10.

// Ao final do bloco, ambos os destrutores tentarão
// liberar o mesmo array, causando comportamento indefinido.
```

A cópia automática de um ponteiro simples copia apenas o endereço armazenado. Consequentemente, as duas turmas acessam os mesmos alunos e ambas se consideram responsáveis pela liberação da mesma memória.

Para que cada turma possua seus próprios alunos, seria necessário implementar uma cópia que reservasse outro *array* e copiasse seus elementos. Também seria preciso tratar corretamente a substituição de recursos em atribuições e sua transferência em movimentações.

A **Regra do Zero** (*Rule of Zero*) recomenda delegar essas responsabilidades a membros que já implementam o gerenciamento adequado dos recursos. Dessa forma, a classe pode dispensar a implementação manual de cinco funções-membro especiais:

- Destrutor.
- Construtor de cópia.
- Operador de atribuição por cópia.
- Construtor de movimentação.
- Operador de atribuição por movimentação.

No exemplo da turma, o `std::vector` pode assumir a responsabilidade pelo armazenamento dos alunos.

```cpp
struct Turma {
    std::string nome;
    std::vector<Aluno> alunos;
};

Turma original{"Turma A", {{"Ana", 8.0}, {"Bruno", 6.5}}};
Turma copia{original};       // Construção por cópia.
copia.alunos[0].nota = 10.0;

std::cout << original.alunos[0].nota << '\n';  // 8.
std::cout << copia.alunos[0].nota << '\n';     // 10.

Turma outra{};
outra = std::move(copia);    // Atribuição por movimentação.
std::cout << outra.alunos.size() << '\n';      // 2.
```

A implementação gerada pelo compilador utiliza as operações já definidas por `std::string` e `std::vector`. A cópia do vetor cria elementos independentes, a movimentação permite transferir seu armazenamento e o destrutor libera automaticamente os recursos administrados.

O nome **Regra do Zero** faz referência à quantidade de funções especiais que o programador precisou implementar manualmente nessa classe.

> A escolha dos membros também determina as operações disponíveis para a classe. Se um dos membros fosse um `std::unique_ptr`, a cópia automática da classe ficaria indisponível, preservando a propriedade exclusiva do recurso.

---
<a name="4-pre-processamento-compilacao-e-ligacao"></a>
# 4. Pré-processamento, Compilação e Ligação

Nos exemplos anteriores, um único arquivo `.cpp` reunia a função `main` e as definições utilizadas pelo programa. Em um projeto com vários arquivos, a definição de uma classe pode ser compartilhada entre eles, enquanto seus métodos podem ser implementados e compilados separadamente.

## Etapas de Construção do Programa:

A construção de um executável costuma envolver quatro etapas. O GCC permite interromper o processo ao final de cada uma das três primeiras para examinar o resultado.

| Etapa | Operação | Resultado usual | Opção do `g++` |
| --- | --- | --- | --- |
| Pré-processamento | Processa diretivas, inclui cabeçalhos e expande *macros*. | Código pré-processado (`.ii`). | `-E` |
| Compilação propriamente dita | Analisa o código, verifica os tipos e traduz as operações. | Código de montagem (`.s`). | `-S` |
| Montagem | Converte as instruções de montagem em código de máquina. | Arquivo objeto (`.o`). | `-c` |
| Ligação | Combina arquivos objeto e bibliotecas, resolvendo referências entre eles. | Executável. | Comportamento padrão. |

Cada arquivo `.cpp`, após o processamento de suas inclusões e diretivas, forma uma **unidade de tradução**. O compilador pode analisar uma chamada conhecendo apenas a declaração da função. O **ligador** procura a definição correspondente quando ela é necessária em outro arquivo objeto ou biblioteca.

> As ferramentas podem integrar etapas internamente. As extensões e os comandos deste capítulo seguem o uso habitual de `g++` em Linux com C++20.

## Diretivas e *Macros*:

As **diretivas de pré-processamento** começam com `#` e normalmente terminam na quebra de linha, sem `;`. Uma barra invertida `\` imediatamente antes da quebra permite continuar a diretiva na linha seguinte.

### Inclusão com `#include`:

`#include` disponibiliza o conteúdo de um cabeçalho no ponto da inclusão.

```cpp
#include <iostream>   // Cabeçalho da biblioteca padrão.
#include "Aluno.hpp"  // Cabeçalho do projeto.
```

No GCC, as aspas fazem a procura começar pelo diretório do arquivo que realiza a inclusão, enquanto `<...>` utiliza os caminhos configurados para cabeçalhos. A opção `-Iinclude` acrescenta o diretório `include` à procura.

### *Macros* com `#define` e `#undef`:

Uma ***macro*** associa um nome a uma sequência de elementos que o pré-processador substitui nos pontos de uso. Ela pode representar um valor ou receber argumentos.

```cpp
#define LIMITE 10
#define QUADRADO(x) ((x) * (x))

int maximo{LIMITE};              // int maximo{10};
int resultado{QUADRADO(2 + 1)}; // ((2 + 1) * (2 + 1)) -> 9.

#undef LIMITE
#undef QUADRADO
```

Os parênteses preservam o agrupamento dos argumentos e da expressão resultante, mas a expansão pode repetir a avaliação do argumento. Por exemplo, `QUADRADO(i++)` produziria `((i++) * (i++))`, causando comportamento indefinido.

Em C++, constantes e funções tipadas atendem a muitos desses usos.

```cpp
constexpr int limite{10};

int quadrado(int valor) {
    return valor * valor;
}
```

Com `int i{2};`, a chamada `quadrado(i++)` retorna `4` e deixa `i` igual a `3`. O argumento é avaliado uma única vez, e a função utiliza o valor recebido nas duas ocorrências da multiplicação.

> Uma *macro* permanece definida até `#undef` ou o fim da unidade em processamento. As chaves de funções, classes e espaços de nomes não delimitam seu alcance.

### Compilação Condicional:

As diretivas condicionais selecionam os trechos encaminhados à compilação. Uma aplicação é incluir mensagens de diagnóstico apenas em determinadas versões do programa.

| Diretiva | Função |
| --- | --- |
| `#if expressao` | Testa uma expressão inteira do pré-processador. |
| `#ifdef NOME` | Testa se a *macro* está definida. |
| `#ifndef NOME` | Testa se a *macro* não está definida. |
| `#elif expressao` | Testa outra condição. |
| `#else` | Seleciona a alternativa restante. |
| `#endif` | Encerra o grupo condicional. |
| `#error mensagem` | Emite um diagnóstico de erro. |

```cpp
// diretivas.cpp
#include <iostream>

#ifndef NIVEL
#define NIVEL 0
#endif

int main() {
#if NIVEL == 0
    std::cout << "Modo simples\n";
#elif NIVEL == 1
    std::cout << "Modo detalhado\n";
#else
#error "NIVEL deve ser 0 ou 1"
#endif
    return 0;
}
```

A opção `-D` permite definir uma *macro* no comando de compilação.

```sh
g++ -std=c++20 -DNIVEL=1 diretivas.cpp -o programa
./programa
```

O programa exibe `Modo detalhado`. Sem `-DNIVEL=1`, o `#ifndef` permite definir `NIVEL` como zero e a saída passa a ser `Modo simples`. Com `-DNIVEL=2`, a construção falha em `#error`.

> `#ifdef NIVEL` equivale a `#if defined(NIVEL)`. Uma *macro* definida como zero satisfaz `#ifdef NIVEL`, mas não satisfaz `#if NIVEL`.

### *Macros* Predefinidas:

| *Macro* | Informação |
| --- | --- |
| `__FILE__` | Nome do arquivo-fonte atual, como *string*. |
| `__LINE__` | Número da linha atual, como constante inteira. |
| `__DATE__` e `__TIME__` | Data e horário do processamento do arquivo. |
| `__cplusplus` | Versão do padrão de C++. Em C++20, `202002L`. |

```cpp
std::cout << __FILE__ << ':' << __LINE__ << '\n';
std::cout << "Construcao: " << __DATE__ << ' ' << __TIME__ << '\n';
```

## Cabeçalhos, Declarações e Definições:

Uma **declaração** apresenta um nome e as informações necessárias para utilizá-lo. Uma **definição** fornece, conforme o caso, o corpo de uma função, a descrição completa de uma classe ou o objeto associado a uma variável.

O **cabeçalho** (*header*), geralmente com extensão `.hpp` ou `.h`, reúne informações compartilhadas entre arquivos. O exemplo distribui o cadastro de um aluno entre três arquivos no mesmo diretório.

```cpp
// Aluno.hpp
#ifndef APOSTILA_ALUNO_HPP
#define APOSTILA_ALUNO_HPP

#include <string>

constexpr bool nota_valida(double nota) {
    return nota >= 0.0 && nota <= 10.0;
}

class Aluno {
private:
    std::string nome_;
    double nota_{};

public:
    Aluno(const std::string& nome);
    bool definir_nota(double nota);

    const std::string& nome() const {
        return nome_;
    }

    double nota() const {
        return nota_;
    }
};

#endif
```

O cabeçalho contém a definição da classe `Aluno`. O construtor e `definir_nota` estão apenas declarados, enquanto os métodos `nome` e `nota` já possuem seus corpos. A função `nota_valida` também está definida no cabeçalho e será utilizada para verificar o intervalo das notas.

```cpp
// Aluno.cpp
#include "Aluno.hpp"

Aluno::Aluno(const std::string& nome)
    : nome_{nome} {}

bool Aluno::definir_nota(double nota) {
    if (!nota_valida(nota)) {
        return false;
    }
    nota_ = nota;
    return true;
}
```

O operador `::` identifica a classe à qual pertence cada definição. A inclusão de `Aluno.hpp` permite ao compilador conferir se as definições correspondem às declarações da classe.

```cpp
// main.cpp
#include <iostream>
#include "Aluno.hpp"

int main() {
    Aluno aluno{"Ana"};
    double nota{};

    if (!(std::cin >> nota) || !aluno.definir_nota(nota)) {
        std::cout << "Nota invalida.\n";
        return 1;
    }

    std::cout << aluno.nome() << ": " << aluno.nota() << '\n';
    return 0;
}
```

Com a entrada `8.5`, a saída será `Ana: 8.5`. Tanto uma entrada como `abc` quanto uma nota como `12` produzem `Nota invalida.` No primeiro caso, o curto-circuito de `||` evita a chamada de `definir_nota`.

> Cada cabeçalho deve incluir as dependências necessárias às suas declarações. Por isso, `Aluno.hpp` inclui `<string>`. Os arquivos `.cpp` são compilados separadamente, sem precisar incluir uns aos outros.

### Proteção contra Inclusões Repetidas:

A combinação de `#ifndef`, `#define` e `#endif` em `Aluno.hpp` forma uma **proteção de inclusão** (*include guard*).

Suponha que `main.cpp` inclua `Aluno.hpp` e `Turma.hpp`, e que `Turma.hpp` também inclua `Aluno.hpp`.

1. A primeira inclusão de `Aluno.hpp` define `APOSTILA_ALUNO_HPP` e apresenta a classe ao compilador.
2. Durante a inclusão de `Turma.hpp`, o pré-processador encontra novamente `Aluno.hpp`.
3. Como a *macro* já está definida, o conteúdo protegido é ignorado.

A proteção evita repetir a definição da classe dentro da mesma unidade de tradução. Ao processar `Aluno.cpp`, o pré-processador começa outra unidade, na qual o cabeçalho precisa ser disponibilizado novamente.

> Cada cabeçalho deve utilizar um nome de proteção distinto. A diretiva `#pragma once` é uma alternativa aceita pelo GCC e por outros compiladores.

## ODR e `inline`:

A **ODR** (*One Definition Rule*) estabelece limites para as definições de uma mesma entidade. Dentro de uma unidade de tradução, uma classe, função ou variável só pode ser definida uma vez.

Entre unidades diferentes, as regras dependem da entidade. No projeto anterior, tanto `main.cpp` quanto `Aluno.cpp` recebem a definição da classe `Aluno`. Já o corpo de `Aluno::definir_nota` aparece apenas em `Aluno.cpp`.

Considere a remoção temporária de `constexpr` da definição de `nota_valida` em `Aluno.hpp`.

Cada arquivo `.cpp` passaria a receber uma definição da mesma função livre comum com ligação externa. Os arquivos poderiam ser compilados individualmente, mas o ligador normalmente acusaria uma **definição múltipla** (*multiple definition*).

Há duas formas usuais de organizar essa função:

- Manter apenas `bool nota_valida(double nota);` no cabeçalho e colocar a definição em um único `.cpp`.
- Definir a função no cabeçalho com `inline`, permitindo que a mesma definição apareça em diferentes unidades de tradução.

```cpp
inline bool nota_valida(double nota) {
    return nota >= 0.0 && nota <= 10.0;
}
```

No projeto original, `nota_valida` já é implicitamente `inline` por ter sido declarada `constexpr`. Os métodos definidos dentro da classe, como `nome()` e `nota()`, também são implicitamente `inline` nesse uso de cabeçalhos.

As definições repetidas permitidas pela ODR devem seguir a mesma sequência de elementos do código e, em geral, referir-se às mesmas entidades. Uma *macro* que altere a definição de `Aluno` em apenas um dos arquivos pode violar essa regra mesmo que a ligação termine sem erros.

> A expansão de uma chamada pelo compilador (*inlining*) é uma otimização independente. O compilador pode preservar uma chamada a uma função `inline` ou eliminar a chamada a uma função que não recebeu esse especificador.

### Variáveis Compartilhadas:

Para compartilhar uma variável global, pode-se declará-la no cabeçalho com `extern int total;` e fornecer sua definição, `int total{0};`, em um único arquivo de implementação.

A partir de C++17, a definição `inline int total{0};` no cabeçalho também permite compartilhar um único objeto entre as unidades. Já `static int total{0};`, fora de funções e classes, estabelece **ligação interna** e cria um objeto independente em cada unidade que inclui o cabeçalho.

## Funções `constexpr` e Verificações com `static_assert`:

Uma função `constexpr` pode participar de expressões constantes quando os argumentos e as operações executadas permitem essa avaliação. A mesma função pode receber valores obtidos durante a execução.

A declaração `static_assert` exige uma condição constante verdadeira. Se a condição for falsa, a compilação falha e o compilador pode apresentar a mensagem fornecida.

```cpp
// Em main.cpp, após a inclusão do Aluno.hpp original.
static_assert(nota_valida(0.0));
static_assert(nota_valida(10.0));
static_assert(!nota_valida(10.5), "Nota acima do limite aceita");

// static_assert(nota_valida(12.0), "Nota invalida");  // Falha.
```

As verificações testam os dois limites aceitos e um valor acima do máximo. Se o limite superior de `nota_valida` fosse alterado de `<= 10.0` para `< 10.0`, a segunda verificação impediria a compilação.

Em `Aluno::definir_nota`, a chamada `nota_valida(nota)` também aceita a nota lida por `std::cin`. Nesse caso, a validação ocorre durante a execução.

| Recurso | O que determina | Exemplo |
| --- | --- | --- |
| `#if` | Qual trecho segue para a compilação. | `#if NIVEL == 1` |
| `static_assert` | Se uma condição constante obrigatória é satisfeita. | `static_assert(nota_valida(10.0));` |
| `if` | Qual ramo executar conforme a condição. | `if (!nota_valida(nota))` |

> O pré-processador não consulta variáveis ou funções de C++, mesmo quando declaradas com `constexpr`. Para utilizar `nota_valida` em `static_assert`, o compilador precisa ter acesso à sua definição no ponto da avaliação.

## Compilação e Ligação de Múltiplos Arquivos:

Com os arquivos originais `main.cpp`, `Aluno.cpp` e `Aluno.hpp` no mesmo diretório, a construção pode ser realizada em um único comando.

```sh
g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp Aluno.cpp -o programa
./programa
```

O cabeçalho já participa da construção pelas inclusões nos dois arquivos-fonte. Para examinar o resultado do pré-processamento e o código de montagem de `main.cpp`, podem-se utilizar os comandos abaixo.

```sh
g++ -std=c++20 -E main.cpp -o main.ii
g++ -std=c++20 -S main.cpp -o main.s
```

A opção `-c` permite gerar os arquivos objeto separadamente e realizar a ligação em outro comando.

```sh
g++ -std=c++20 -Wall -Wextra -Wpedantic -c main.cpp -o main.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -c Aluno.cpp -o Aluno.o
g++ main.o Aluno.o -o programa
./programa
```

Se apenas `main.o` participar da ligação, o ligador encontrará chamadas para o construtor e para `definir_nota` sem suas respectivas definições.

```sh
g++ main.o -o incompleto  # Erro de ligação: undefined reference.
```

### Recompilação:

A compilação separada permite reaproveitar arquivos objeto cujas dependências permaneceram iguais.

| Arquivo alterado | Arquivos objeto a gerar novamente | Ligação |
| --- | --- | --- |
| `main.cpp` | `main.o` | Refazer. |
| `Aluno.cpp` | `Aluno.o` | Refazer. |
| `Aluno.hpp` | `main.o` e `Aluno.o` | Refazer. |

Uma alteração em um cabeçalho pode exigir a recompilação de vários arquivos, inclusive daqueles que o incluem indiretamente por meio de outros cabeçalhos.

### Identificação de Erros:

| Momento | Exemplo no projeto | Verificação |
| --- | --- | --- |
| Pré-processamento | `Aluno.hpp` não encontrado. | Nome, caminho e diretórios de inclusão. |
| Compilação | Chamada de `aluno.definir_nota()` sem argumento. | Declaração, quantidade e tipos dos argumentos. |
| Ligação | `undefined reference` | Definição ausente ou arquivo objeto omitido. |
| Ligação | `multiple definition` | Definições repetidas com ligação externa. |
| Execução | Uma nota igual a dez é recusada. | Condição de validação e valores de entrada. |

> No GCC, `-O2` habilita um conjunto de otimizações e `-g` acrescenta informações para depuração. As otimizações podem eliminar operações ou reorganizar instruções, dificultando o acompanhamento passo a passo. A construção bem-sucedida não garante a correção do programa.

---
<a name="apendice-a-introducao-aos-templates"></a>
# Apêndice A. Introdução aos *Templates*

A **programação genérica** permite escrever funções e classes cujo funcionamento pode ser aplicado a diferentes tipos de dados. Em C++, um dos principais recursos utilizados para essa finalidade são os ***templates*** (modelos).

> Um *template* permite parametrizar uma definição, deixando determinadas informações, como os tipos utilizados, para serem especificadas ou deduzidas **durante a compilação**.

## *Templates* de Função e Dedução de Tipos:

No capítulo de fundamentos, a sobrecarga permitiu implementar uma função de soma para diferentes tipos de números.

```cpp
int somar(int a, int b) {
    return a + b;
}

double somar(double a, double b) {
    return a + b;
}
```

As duas funções realizam exatamente a mesma operação. Para admitir outros tipos, seria necessário acrescentar novas implementações semelhantes. Um *template* permite reunir essas definições.

```cpp
#include <iostream>
#include <string>

template<typename T>
T somar(T a, T b) {
    return a + b;
}

int main() {
    std::cout << somar(2, 3) << '\n';            // 5.
    std::cout << somar(2.5, 3.5) << '\n';        // 6.
    std::cout << somar<double>(2, 3.5) << '\n';  // 5.5.

    std::string nome{"Ana "}, sobrenome{"Silva"};
    std::cout << somar(nome, sobrenome) << '\n';  // Ana Silva.
    return 0;
}
```

Em `template<typename T>`, `T` é um **parâmetro de tipo**. Ele pode ser utilizado na declaração dos parâmetros da função, no tipo de retorno e nas declarações internas de seu corpo.

O compilador pode determinar `T` a partir dos argumentos da chamada, processo chamado de **dedução de tipos**. A **instanciação** produz uma especialização do modelo para os argumentos fornecidos quando sua definição é necessária.

| Chamada | Tipo `T` | Operação |
| --- | --- | --- |
| `somar(2, 3)` | `int` | Soma de inteiros. |
| `somar(2.5, 3.5)` | `double` | Soma em ponto flutuante. |
| `somar<double>(2, 3.5)` | `double` explícito | Soma após a conversão de `2` para `double`. |
| `somar(nome, sobrenome)` | `std::string` | Concatenação dos textos. |

O comportamento de `+` depende do tipo utilizado. Para que a instanciação da função seja válida, o tipo precisa admitir essa operação e permitir a conversão de seu resultado para `T`.

> `template<class T>` também pode ser utilizado no lugar de `template<typename T>`. Nesse contexto, `class` admite inclusive tipos básicos. O nome `T` é convencional e pode ser substituído por outro identificador.

### Argumentos de Tipos Diferentes:

Na definição anterior, os dois parâmetros utilizam o mesmo tipo `T`. A chamada `somar(2, 3.5)` leva o compilador a deduzir `int` para o primeiro argumento e `double` para o segundo, causando uma falha de dedução.

Esse caso permite observar uma diferença em relação à sobrecarga apresentada anteriormente.

| Implementação | Resultado de `somar(2, 3.5)` |
| --- | --- |
| Sobrecargas para `int` e `double` | Ambiguidade, pois cada função é mais adequada para um dos argumentos. |
| *Template* com um único tipo `T` | Falha na dedução de um tipo comum aos dois parâmetros. |

Uma alternativa é informar explicitamente o tipo, como em `somar<double>(2, 3.5)`. Outra possibilidade é utilizar parâmetros de tipo independentes, substituindo a definição anterior pela seguinte.

```cpp
template<typename T, typename U>
auto somar(T a, U b) {
    return a + b;
}
```

O `auto` no retorno permite ao compilador deduzir o tipo a partir da expressão retornada.

```cpp
auto a = somar(2, 3);       // T = int, U = int. Resultado int: 5.
auto b = somar(2, 3.5);     // T = int, U = double. Resultado double: 5.5.
auto c = somar(2.5f, 3.5);  // T = float, U = double. Resultado double: 6.0.
```

> A dedução depende dos tipos dos argumentos. Em `somar("Ana ", "Silva")`, os dois literais fornecem ponteiros para caracteres constantes aos parâmetros por valor, e `+` não admite a soma de dois ponteiros. A utilização de objetos `std::string` permite a concatenação.

## *Templates* de Classe:

Um *template* de classe permite definir uma estrutura de dados e suas operações utilizando tipos parametrizados. Por exemplo, uma classe que armazena dois valores e identifica o maior deles pode ser utilizada para quantidades inteiras ou notas em ponto flutuante.

```cpp
// Par.hpp
#ifndef APOSTILA_PAR_HPP
#define APOSTILA_PAR_HPP

template<typename T>
class Par {
private:
    T primeiro_;
    T segundo_;

public:
    Par(T primeiro, T segundo)
        : primeiro_{primeiro}, segundo_{segundo} {}

    T maior() const {
        return primeiro_ > segundo_ ? primeiro_ : segundo_;
    }
};

#endif
```

Ao especificar o argumento de tipo entre `<` e `>`, obtém-se um tipo concreto que pode ser utilizado na criação de objetos.

```cpp
// main.cpp
#include <iostream>
#include "Par.hpp"

int main() {
    Par<int> quantidades{12, 20};
    Par<double> notas{8.5, 7.0};

    std::cout << quantidades.maior() << '\n';  // 20.
    std::cout << notas.maior() << '\n';        // 8.5.
    return 0;
}
```

`Par<int>` e `Par<double>` são tipos distintos, produzidos a partir do mesmo modelo. No primeiro, os atributos e o retorno de `maior()` possuem tipo `int`. No segundo, possuem tipo `double`.

> A partir de C++17, o compilador também pode deduzir os argumentos de um *template* de classe a partir da inicialização em determinadas situações. No exemplo, `Par notas{8.5, 7.0};` permite deduzir `Par<double>`.

### Requisitos dos Tipos:

As operações utilizadas pelo modelo determinam quais características o tipo fornecido precisa possuir.

O método `maior()` exige que os dois valores possam ser comparados com `>`. Considerando a estrutura `Aluno` dos capítulos anteriores, sem uma definição desse operador:

```cpp
Par<Aluno> alunos{Aluno{"Ana", 8.0}, Aluno{"Bruno", 6.5}};

// Aluno melhor{alunos.maior()};  // Erro: Aluno não admite a comparação com >.
```

Na instanciação implícita de uma classe genérica, os corpos de seus métodos comuns são normalmente instanciados conforme a necessidade. Por isso, é possível criar o objeto `alunos` e encontrar o erro apenas ao utilizar `maior()`.

> A sobrecarga de `operator>` para `Aluno`, estabelecendo um critério de comparação entre alunos, permitiria utilizar esse método.

### Utilização na Biblioteca Padrão:

Diversos recursos apresentados anteriormente são implementados por meio de *templates*. O argumento informado determina o tipo de dado que será manipulado.

| Tipo | Aplicação |
| --- | --- |
| `std::vector<int>` | Vetor dinâmico de inteiros. |
| `std::vector<Aluno>` | Vetor dinâmico de alunos. |
| `std::unique_ptr<Forma>` | Ponteiro de propriedade exclusiva para uma forma. |
| `std::shared_ptr<Aluno>` | Ponteiro de propriedade compartilhada para um aluno. |
| `std::weak_ptr<Aluno>` | Observação de um aluno administrado por propriedade compartilhada. |

Também é possível utilizar um tipo parametrizado como argumento de outro *template*.

```cpp
#include <vector>

std::vector<Par<int>> pares{{2, 5}, {8, 3}, {4, 7}};

for (const auto& par : pares) {
    std::cout << par.maior() << ' ';
}
// 5 8 7.
```

Nesse exemplo, cada elemento do vetor é um objeto `Par<int>`, e o `auto` permite deduzir esse tipo durante a repetição.

### Definições em Cabeçalhos:

Para realizar a instanciação implícita de um *template*, o compilador normalmente precisa ter acesso à sua definição no ponto de utilização. Por esse motivo, é comum colocar as implementações de funções e classes genéricas diretamente nos cabeçalhos, como em `Par.hpp`.

Se o cabeçalho contivesse apenas as declarações e as implementações estivessem em um arquivo `Par.cpp` separado, a compilação de `main.cpp` poderia não produzir as especializações necessárias para `Par<int>` e `Par<double>`, resultando em erros de ligação.

No exemplo apresentado, basta compilar o arquivo que utiliza o cabeçalho.

```sh
g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp -o programa
./programa
```

> A instanciação explícita permite outras formas de organizar as implementações. Especializações personalizadas, restrições de tipos e metaprogramação também fazem parte dos recursos mais avançados de *templates* em C++.

---

# Fontes:

- STANDARD C++ FOUNDATION. *Learning C++ if you already know C*. \[S. l.\], 2026. Disponível em: [https://isocpp.org/wiki/faq/c](https://isocpp.org/wiki/faq/c). Acesso em: 5 out. 2026.
- STROUSTRUP, Bjarne; SUTTER, Herb (ed.). *C++ Core Guidelines*. \[S. l.\], 2026. Disponível em: [https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines). Acesso em: 5 out. 2026.
- FREE SOFTWARE FOUNDATION. *Compiling C++ Programs*. In: *Using the GNU Compiler Collection (GCC)*. Boston: Free Software Foundation, 2026. Disponível em: [https://gcc.gnu.org/onlinedocs/gcc/Invoking-G_002b_002b.html](https://gcc.gnu.org/onlinedocs/gcc/Invoking-G_002b_002b.html). Acesso em: 5 out. 2026.
- LEARNCPP. *Lvalue references*. \[S. l.\], 2024. Disponível em: [https://www.learncpp.com/cpp-tutorial/lvalue-references/](https://www.learncpp.com/cpp-tutorial/lvalue-references/). Acesso em: 5 out. 2026.
- LEARNCPP. *Constexpr variables*. \[S. l.\], 5 fev. 2025. Disponível em: [https://www.learncpp.com/cpp-tutorial/constexpr-variables/](https://www.learncpp.com/cpp-tutorial/constexpr-variables/). Acesso em: 5 out. 2026.
- LEARNCPP. *Struct aggregate initialization*. \[S. l.\], 6 jan. 2025. Disponível em: [https://www.learncpp.com/cpp-tutorial/struct-aggregate-initialization/](https://www.learncpp.com/cpp-tutorial/struct-aggregate-initialization/). Acesso em: 5 out. 2026.
- LEARNCPP. *Default arguments*. \[S. l.\], 2024. Disponível em: [https://www.learncpp.com/cpp-tutorial/default-arguments/](https://www.learncpp.com/cpp-tutorial/default-arguments/). Acesso em: 5 out. 2026.
