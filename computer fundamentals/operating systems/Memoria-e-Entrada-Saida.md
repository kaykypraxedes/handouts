# 4. Memória

## O que é Memória:

Quando você abre um editor de texto, o arquivo pode continuar salvo no SSD enquanto o parágrafo que está sendo alterado fica na **memória principal (RAM)**. A RAM é a área de trabalho do computador. Ela guarda tanto as instruções que o processador executa quanto os dados usados por essas instruções. Ao salvar o documento, o programa pede ao sistema operacional (SO) que registre as alterações no armazenamento, onde podem permanecer depois que a máquina é desligada.

Podemos imaginar a memória como uma sequência de posições numeradas. Em uma máquina que endereça um ***byte*** por vez, o número de cada posição é seu **endereço**. Ler é consultar o conteúdo daquela posição. Escrever é alterar o conteúdo. Se no endereço `100` estiver o valor `7`, escrever `9` ali muda o valor para `9`. O endereço continua sendo `100`.

| Camada | O que guarda | Exemplo durante uma edição |
| --- | --- | --- |
| Registradores | Os poucos valores com os quais a CPU trabalha diretamente. | A posição do caractere que está sendo examinado. |
| *Cache* do processador | Pequenos blocos de instruções ou dados que podem ser usados novamente em breve. | O trecho de texto ao redor daquele caractere. |
| RAM | Programas e dados em uso. | Os parágrafos abertos no editor. |
| Armazenamento, como SSD ou disco rígido | Dados que devem persistir entre execuções. | A versão salva do documento. |

Na hierarquia, as camadas próximas da CPU tendem a ser menores e mais rápidas. Duas medidas ajudam a entender essa diferença. **Latência** é quanto se espera até começar a obter uma resposta. **Taxa de transferência** é a quantidade de *bytes* que podem ser movimentados por unidade de tempo. Ao buscar várias posições que dependem umas das outras, cada espera pesa. Ao copiar um arquivo grande em sequência, pesa também a quantidade de dados transferida por segundo.

![Hierarquia de memória](images/screenshot024.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 163.*

## A Memória de um Processo:

Um processo usa memória para guardar as instruções que executa e os dados que manipula. Em C, há três formas de alocação importantes para entender o que acontece com esses dados: **estática**, **automática** e **dinâmica**. A diferença principal é **por quanto tempo o espaço fica reservado**.

- **Alocação estática:** O espaço fica reservado durante toda a execução do programa. É o caso das variáveis globais e das variáveis locais declaradas com `static`. Um contador desse tipo conserva seu valor entre chamadas de uma função.
- **Alocação automática:** Cada execução de um bloco tem sua própria instância das variáveis locais comuns. Quando a execução sai do bloco, a duração dessas variáveis termina. É o caso de uma variável usada apenas para contar quantas notas serão registradas em uma chamada.
- **Alocação dinâmica:** O programa solicita um bloco de memória durante a execução, por exemplo, com `malloc()`, e decide quando liberá-lo com `free()`. O bloco pode continuar em uso mesmo após o retorno da função que o solicitou.

Considere uma função que reserva espaço para as notas de uma turma:

```c
#include <stdlib.h>

int turmas = 0;  // Estática

void registrar_turma(void) {
    int quantidade = 30;  // Automática

    // O ponteiro notas é automático. O bloco que malloc reserva é dinâmico.
    int *notas = malloc(quantidade * sizeof *notas);
    if (notas == NULL) {
        return;
    }

    notas[0] = 8;
    turmas++;
    free(notas);  // Libera o bloco que guardava as notas.
}
```

Se `registrar_turma()` for chamada duas vezes e as duas alocações tiverem sucesso, `turmas` passará de `0` para `1` e depois para `2`. Já `quantidade` começará em `30` a cada chamada, e cada `malloc()` reservará um bloco para as notas daquela turma.

| Tipo de alocação | Elemento do exemplo | Onde costuma ficar |
| --- | --- | --- |
| Estática | O contador `turmas`. | Na região `BSS`, por começar em zero. Dados estáticos com outros valores iniciais costumam ficar em `DATA`. |
| Automática | A variável `quantidade` e o ponteiro `notas`. | Na pilha de execução (*stack*) ou em registradores. |
| Dinâmica | O bloco que guarda as 30 notas. | Em uma região administrada pelo alocador, como o *heap*. |

O nome `notas` aparece em dois usos que ajudam a entender a diferença. Em `notas[0] = 8`, a função segue o endereço guardado no ponteiro e escreve no **bloco dinâmico**. Em `free(notas)`, usa esse endereço para liberar o bloco. Se a função retornasse sem liberá-lo nem guardar seu endereço em outro lugar, o **ponteiro automático** deixaria de existir, mas o bloco continuaria reservado. Isso é um **vazamento de memória**.

## Memória Virtual e Tradução de Endereços:

Um endereço virtual tem significado dentro do espaço do processo. É como o número de um apartamento: “203” localiza uma unidade quando se sabe de qual prédio se trata. Dois processos podem usar o endereço virtual `100` e chegar a posições físicas diferentes. O núcleo configura os mapeamentos e as permissões. A **MMU** (unidade de gerenciamento de memória) é o componente do processador que aplica essas informações a cada acesso.

![Organização da memória física por partições](images/screenshot050.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 166.*

### Espaço de Endereçamento:

O **espaço de endereçamento virtual** é o conjunto de endereços que um processo pode representar. Em uma máquina com endereços virtuais de 32 *bits*, por exemplo, há $2^{32}$ posições de um *byte*, ou 4 GiB. O processo pode usar apenas algumas faixas desse espaço, e a quantidade de RAM ocupada depende de quais páginas estão presentes na memória física.

![Divisão do espaço de endereçamento virtual entre usuário e núcleo](images/screenshot039.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 185.*

- ***User space*:** Nesse espaço ficam o código e os dados que o programa pode acessar diretamente. O código fica na região `TEXT`, as variáveis de duração estática costumam ficar em `DATA` ou `BSS`, e o alocador pode usar o *heap* para atender a pedidos como `malloc()`. Há também uma pilha para cada *thread* e regiões em que o processo pode mapear bibliotecas e arquivos.

> O SO define permissões por região: o código, por exemplo, costuma permitir leitura e execução, enquanto a pilha precisa permitir leitura e escrita.

![Organização do espaço virtual de um processo](images/screenshot040.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 187.*

- ***Kernel space*:** É reservado ao sistema operacional e protegido contra acessos diretos em modo usuário. A posição e o tamanho dessas faixas variam conforme a arquitetura e o SO.

### Partições, Segmentos e Páginas:

Nos três modelos, procure primeiro **onde começa a área física** e depois **quantos *bytes* avançar dentro dela**. Essa distância até o *byte* desejado é o **deslocamento**. O que muda é a unidade que pode ser posicionada separadamente na RAM.

- **Partições:** Cada processo residente ocupa uma faixa contínua da memória física. A **base** indica onde essa faixa começa, e o **tamanho** determina até onde o processo pode avançar.

![Organização da memória física por partições](images/screenshot026.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 167.*

  **Tradução:** Um processo ocupa 500 *bytes* a partir do endereço físico `4000`. Para ler o endereço virtual `120`, a MMU verifica que $120 < 500$ e calcula $4000 + 120 = 4120$. O último deslocamento válido é `499`. Uma tentativa de ler a posição `500` é barrada na verificação de limite.

![Tradução por partições](images/screenshot027.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 168.*

- **Segmentos:** Cada região do processo, como código, dados ou pilha, pode ocupar sua própria faixa contínua na memória física. A tabela de segmentos registra a base, o tamanho e as permissões de cada região.

![Organização da memória física por segmentos](images/screenshot028.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 169.*

  **Tradução:** O endereço é um par, `(segmento, deslocamento)`. Para ler `(2, 120)`, a MMU consulta a entrada `2` da tabela. Suponha que ela permita leitura e indique base `7000` e tamanho de 300 *bytes*. Como $120 < 300$, o endereço físico é $7000 + 120 = 7120$. O mesmo deslocamento em outro segmento usaria a base indicada por outra entrada.

![Tradução por segmentos](images/screenshot029.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 170.*

- **Páginas:** O espaço virtual é dividido em **páginas**, e a memória física, em **quadros** de mesmo tamanho. A tabela de páginas indica em qual quadro está cada página presente na RAM. Duas páginas vizinhas do processo podem ocupar quadros distantes.

![Organização da memória física por páginas e quadros](images/screenshot030.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 172.*

  **Tradução:** Com páginas de 4096 *bytes* (4 KiB), onde fica o endereço virtual `8202`?

  1. Divida o endereço pelo tamanho da página. Como $8202 = 2 \times 4096 + 10$, a página é `2` e o deslocamento é `10`.
  2. Consulte a entrada `2` da tabela de páginas do processo. Suponha que ela permita leitura e indique o quadro `5` na RAM.
  3. Calcule a base do quadro e avance os dez *bytes*: $5 \times 4096 + 10 = 20490$.

![Tradução por paginação](images/screenshot031.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 173.*

A entrada da tabela de páginas ajuda a decidir se a página está presente e se a operação é permitida. O sistema pode registrar também se a página foi **referenciada** (houve acesso) ou **modificada** (houve escrita). Esses dois sinais serão úteis quando o SO precisar escolher uma página para retirar da RAM.

> Segmentação e paginação também podem funcionar em sequência. Nesse caso, a segmentação produz um endereço linear, que serve de entrada para a paginação.

### Tabelas Multiníveis e TLB:

Na **tabela linear**, o número da página indica diretamente qual entrada consultar. Com endereços virtuais de 32 *bits* e páginas de 4 KiB, há $2^{20}$ páginas possíveis. Observe na figura que a tabela reserva uma entrada para cada uma delas, inclusive nas faixas que o processo deixa vazias. Com 4 *bytes* por entrada, a tabela completa ocupa **4 MiB**.

![Tabela linear com uma entrada para cada página virtual](images/screenshot036.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 174.*

Na **tabela multinível**, as páginas são agrupadas por faixas. Na figura abaixo, cada entrada da primeira tabela, chamada **raiz**, representa uma faixa inteira. Quando o processo usa uma página dessa faixa, a entrada aponta para uma **tabela secundária**. Para uma faixa vazia, basta deixar a entrada da raiz sem apontar para uma secundária. É daí que vem a economia de memória.

![Raiz e tabelas secundárias na paginação multinível](images/screenshot037.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 175.*

Para comparar as duas figuras, suponha que cada tabela do modelo de dois níveis tenha 1024 entradas de 4 *bytes*. Uma secundária **ocupa 4 KiB de memória** e consegue mapear 1024 páginas de 4 KiB, ou seja, **cobre 4 MiB de endereços virtuais**. Se o processo usar páginas em apenas duas faixas, bastam a raiz e duas secundárias: $3 \times 4\,\text{KiB} = 12\,\text{KiB}$ de tabelas. Na organização linear, a tabela completa ocuparia os mesmos 4 MiB independentemente das faixas usadas.

**Tradução em dois níveis.** Vamos traduzir `0x01803E9A`. O prefixo `0x` indica hexadecimal, uma escrita em que cada algarismo representa quatro *bits*. Como $1024 = 2^{10}$, usamos **10 *bits* para escolher a entrada** em cada nível. Como $4096 = 2^{12}$, os **12 *bits* finais indicam o deslocamento** dentro da página.

| Campo do endereço, da esquerda para a direita | Valor em binário | Como usar |
| --- | --- | --- |
| Primeiros 10 *bits* | `0000000110` = `6` | Escolher a entrada `6` da raiz. |
| Próximos 10 *bits* | `0000000011` = `3` | Escolher a entrada `3` da tabela indicada pela raiz. |
| Últimos 12 *bits* | `111010011010` = `0xE9A` | Avançar esse deslocamento dentro do quadro encontrado. |

1. Comece na **raiz** escolhida pelo núcleo para esse processo. Leia a entrada `6`. Suponha que ela aponte para a tabela secundária A.
2. Siga para a **tabela A** e leia sua entrada `3`. Suponha que a página esteja presente, a leitura seja permitida e a entrada indique o quadro `0x2F`.
3. A base desse quadro é $\mathtt{0x2F} \times \mathtt{0x1000} = \mathtt{0x2F000}$. Some o deslocamento: $\mathtt{0x2F000} + \mathtt{0xE9A} = \mathtt{0x2FE9A}$. Esse é o endereço físico do *byte*.

![MMU percorrendo a raiz e a tabela secundária](images/screenshot048.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 176.*

**Para conferir a conta:** na tabela linear, o número da página seria $6 \times 1024 + 3 = 6147$, ou `0x1803`. Consultar diretamente essa entrada levaria ao mesmo quadro `0x2F`. Os dois níveis mudam o caminho para encontrar a entrada.

Como percorrer tabelas custa tempo, a MMU usa uma pequena *cache* de traduções recentes, a **TLB** (*Translation Lookaside Buffer*). Uma leitura no endereço seguinte, `0x01803E9B`, ainda usa a página `0x1803`. Se a tradução estiver na TLB, a MMU recupera o quadro `0x2F`, verifica a permissão e chega a `0x2FE9B`. Se a tradução faltar na TLB, é preciso consultar a tabela. Uma página presente na RAM pode, portanto, produzir uma **falha na TLB** e ser acessada normalmente após a consulta.

![MMU com TLB](images/screenshot032.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 177.*

Para estimar o custo, suponha que um acesso completo leve 10 ns com acerto na TLB e 30 ns quando é preciso percorrer a tabela. Com 90 acertos e 10 falhas a cada 100 acessos, todos eles a páginas presentes, a média é $\frac{90 \times 10\,\text{ns} + 10 \times 30\,\text{ns}}{100} = 12\,\text{ns}$.

## Alocação de Memória:

Traduzir um endereço permite chegar a um espaço já mapeado. **Alocar** significa encontrar espaço disponível e reservá-lo para um pedido. Quando o programa chama `malloc(100)`, a biblioteca pode entregar 100 *bytes* de uma área que já administra. Quando essa área é insuficiente, ela pode obter mais espaço virtual do núcleo. O núcleo administra os quadros físicos que sustentam as páginas conforme elas são usadas. Já `free` torna o bloco reutilizável pela biblioteca. A página que o contém pode continuar em uso por outros blocos do processo.

### Atribuição de Endereços:

- **No código:** O programador normalmente se refere à variável pelo nome, mas também pode indicar um endereço conhecido.
- **Na compilação:** O compilador pode definir posições relativas, como a de uma variável na pilha.
- **Na ligação:** O *linker* reúne os módulos e associa os nomes às suas definições.
- **Na carga:** O sistema posiciona o programa na memória virtual do processo.
- **Na execução:** Para um dado alocado dinamicamente, o endereço do bloco é escolhido durante a execução. Ao chamar `malloc()`, o programa informa o tamanho desejado, e o alocador procura um bloco livre que comporte o pedido. Se encontrar espaço, devolve o endereço do bloco.

![Momentos de atribuição de endereços](images/screenshot049.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 193.*

### Alocação e Liberação de Blocos:

Um **alocador** registra quais trechos da memória estão livres e quais estão ocupados. Quando chega um pedido, ele procura um bloco livre que comporte o tamanho solicitado. Se o bloco for maior que o necessário, pode dividi-lo e deixar a sobra disponível. Quando o bloco é liberado, aquele trecho volta a poder atender a novos pedidos.

Na prática, depois de várias alocações e liberações, a memória pode ficar “esburacada”, com lacunas de tamanhos diferentes, o que dificulta o aproveitamento do espaço livre.

![Evolução da memória durante uma sequência de alocações e liberações](images/screenshot051.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 197.*

### Escolha e Reutilização de Blocos:

Imagine três lacunas livres de **8, 5 e 10 KiB**, nessa ordem, separadas por blocos ocupados. Um pedido de 4 KiB cabe nas três. Qual delas usar?

| Estratégia | Como escolhe a lacuna | Resultado para 4 KiB |
| --- | --- | --- |
| *First fit* | Percorre as lacunas desde o início e usa a primeira que comporta o pedido. | Usa a de 8 KiB e sobram 4 KiB. |
| *Next fit* | Retoma a busca de onde parou e usa a primeira lacuna suficiente. | Se começar na lacuna de 5 KiB, usa essa e sobra 1 KiB. |
| *Best fit* | Escolhe a menor lacuna que comporta o pedido. | Usa a de 5 KiB e sobra 1 KiB. |
| *Worst fit* | Escolhe a maior lacuna disponível. | Usa a de 10 KiB e sobram 6 KiB. |

Se o próximo pedido for de **9 KiB contíguos**, a escolha anterior passa a importar. Com *first fit* ou *best fit*, a lacuna de 10 KiB continua disponível. Com *worst fit*, restam lacunas de 8, 5 e 6 KiB. Há 19 KiB livres no total, mas o maior trecho contínuo tem apenas 8 KiB. Essa dispersão do espaço livre caracteriza a **fragmentação externa**. Já a **fragmentação interna** é a sobra *dentro* de um bloco reservado. Se um pedido de 6 KiB recebe um bloco inteiro de 8 KiB, esses 2 KiB ficam indisponíveis enquanto o bloco estiver ocupado.

A **desfragmentação** busca reunir o espaço livre. Quando duas lacunas são vizinhas, basta registrá-las como um único bloco. Quando há blocos ocupados entre elas, é possível **compactar** a memória. Há várias opções, como deslocar os blocos ocupados, na ordem em que aparecem, para uma extremidade ou mover apenas um bloco que caiba exatamente em uma lacuna.

![Alternativas de compactação para reunir o espaço livre](images/screenshot053.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 199.*

> Mover dados consome tempo de CPU e exige cuidado com os acessos em andamento. Se uma referência continuar apontando para o endereço antigo e ele for reutilizado, uma escrita pode alterar o bloco errado. Também é possível planejar a ocupação desde o início. No modelo clássico em que o *heap* e a pilha crescem a partir de extremidades opostas de uma faixa virtual, ambos podem aproveitar o intervalo livre entre eles. Essa organização dispensa mover os blocos já ocupados, mas ainda podem surgir lacunas dentro do *heap*.

### Alocadores do Núcleo:

O núcleo precisa atender a pedidos de tamanhos muito diferentes. Pode precisar de várias páginas contíguas para uma operação e, logo depois, de pouco espaço para guardar um descritor de processo. Dois alocadores podem trabalhar juntos para atender a essas necessidades:

- **Alocador *buddy*.** Administra blocos em tamanhos que são potências de dois. Para atender a um pedido de 6 KiB a partir de 32 KiB livres, divide o bloco em duas metades de 16 KiB e uma delas em duas de 8 KiB. Entrega um bloco de 8 KiB. Quando ele é liberado, pode voltar a formar um bloco de 16 KiB se a outra metade da mesma divisão também estiver livre.

![Divisão e reunião de blocos no alocador *buddy*](images/screenshot038.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 201.*

- **Alocador *slab*.** Aproveita o fato de que o núcleo cria e libera muitos objetos do mesmo tipo. Ele organiza uma ou mais páginas em posições de tamanho adequado para esses objetos. Quando um descritor de processo é liberado, sua posição pode receber outro descritor. Assim, o *buddy* pode fornecer as páginas, e o *slab* pode atender a vários pedidos pequenos dentro delas.

![Organização de páginas em posições reutilizáveis no alocador *slab*](images/screenshot052.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 202.*

## Paginação sob Demanda:

Reservar uma região virtual permite ao processo usá-la, mas suas páginas podem ganhar quadros físicos só quando forem acessadas. É a **paginação sob demanda**. Imagine que o editor associou um arquivo grande a uma região de memória. Ao consultar o primeiro parágrafo, ele pode provocar a leitura apenas das páginas necessárias para aquele trecho.

### Falta de Página:

1. O processo tenta ler um endereço. A tradução indica que a página está ausente da RAM. A CPU interrompe essa tentativa e entrega o controle ao núcleo. Ocorreu uma **falta de página** (*page fault*).
2. O núcleo consulta o mapa do processo. Se a região for válida e permitir a leitura, determina como obter seu conteúdo. Pode preparar uma página zerada, buscar um trecho de arquivo ou recuperar dados da **área de troca** (*swap*), usada para guardar temporariamente páginas retiradas da RAM. Um acesso inválido pode resultar em erro para o processo.
3. O núcleo obtém um quadro. Se precisar retirar outra página, considera o que acontecerá com seus dados. Uma página limpa que tem cópia em arquivo pode ser descartada. Alterações que precisam sobreviver à retirada devem ser preservadas.
4. Com o conteúdo pronto, o núcleo atualiza o mapeamento e a instrução pode ser repetida. Se a tarefa teve de esperar pelo armazenamento, a CPU pôde executar outra nesse intervalo.

![Fluxo da paginação em disco](images/screenshot041.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 209.*

**Quanto custa uma falta?** Suponha um acesso normal de 60 ns e uma leitura do armazenamento que acrescente 6 ms. Se um em cada 100 mil acessos exigir essa leitura, o custo extra médio será $\frac{6\,000\,000\,\text{ns}}{100\,000} = 60\,\text{ns}$ por acesso. A média sobe de **60 para 120 ns**. A conta considera apenas a leitura extra. Se for preciso gravar uma vítima modificada, esse custo também entra na média.

### Substituição de Páginas:

Quando é preciso liberar um quadro, a página escolhida para sair é a **vítima**. Para comparar escolhas, usamos uma **cadeia de referências**, isto é, a sequência das páginas acessadas. No exemplo abaixo, há três quadros inicialmente vazios. Cada célula mostra o conteúdo deles após o acesso, sempre na mesma ordem física. A letra **F** indica uma falta, inclusive durante o preenchimento inicial.

| Página acessada | FIFO | LRU | Ótimo |
| --- | --- | --- | --- |
| `1` | `1 – –` F | `1 – –` F | `1 – –` F |
| `2` | `1 2 –` F | `1 2 –` F | `1 2 –` F |
| `3` | `1 2 3` F | `1 2 3` F | `1 2 3` F |
| `1` | `1 2 3` | `1 2 3` | `1 2 3` |
| `4` | `4 2 3` F | `1 4 3` F | `1 2 4` F |
| `1` | `4 1 3` F | `1 4 3` | `1 2 4` |
| `2` | `4 1 2` F | `1 4 2` F | `1 2 4` |
| `3` | `3 1 2` F | `1 3 2` F | `3 2 4` F |
| `4` | `3 4 2` F | `4 3 2` F | `3 2 4` |
| **Faltas** | **8** | **7** | **5** |

A primeira escolha ocorre na chegada de `4`. O **FIFO** retira `1`, a primeira página que entrou. O acesso recente a `1` preservou sua posição na fila de entrada. O **LRU** (*Least Recently Used*) retira `2`: olhando para trás, ela é a página há mais tempo sem acesso. O **ótimo** retira `3`: olhando para a frente, ela é a última das três a ser usada novamente. Na simulação, os acessos futuros são conhecidos. Por isso, o ótimo serve de referência. Outra política simples é sortear a vítima entre as páginas elegíveis.

Manter a ordem exata do LRU custa trabalho a cada acesso. Algumas **aproximações** usam os *bits* registrados nas entradas das páginas:

- **Segunda chance ou relógio.** Um ponteiro percorre as candidatas em círculo. Ao encontrar o *bit* de referência em `1`, limpa o *bit* e avança. A primeira candidata encontrada com `0` pode sair. A busca seguinte recomeça após a vítima.

![Algoritmo do relógio](images/screenshot043.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 217.*

- **NRU** (*Not Recently Used*). Usa o par `(referenciada, modificada)`. Procura uma vítima na primeira classe disponível nesta ordem: `(0,0)`, `(0,1)`, `(1,0)`, `(1,1)`. O *bit* de referência é limpo periodicamente para voltar a indicar uso recente.
- **Envelhecimento.** A cada intervalo, desloca o histórico de *bits* uma posição para a direita e insere à esquerda o *bit* de referência daquele intervalo. Em quatro *bits*, `1000` registra acesso mais recente que `0001`. O menor valor é candidato a sair.

> Com FIFO, algumas cadeias apresentam mais faltas quando se aumenta o número de quadros. Esse resultado é conhecido como **anomalia de Belady**.

## Compartilhamento e Cópia:

Duas páginas virtuais, até com números diferentes em processos diferentes, podem apontar para o **mesmo quadro físico**. Assim, várias instâncias do editor podem executar as instruções de uma biblioteca mantendo uma única cópia desse código na RAM. Com uma região compartilhada que permite escrita, os processos também podem trocar dados. Se ambos alteram o mesmo conteúdo, precisam coordenar os acessos, como em qualquer comunicação por memória compartilhada.

**Cópia na escrita** (*copy-on-write*, COW) permite iniciar com dados iguais e fazer uma cópia privada só quando alguém precisar alterá-los. Em um sistema que usa essa técnica ao criar um filho com `fork()`, acompanhe uma página que guarda o valor `8`:

1. Pai e filho têm espaços virtuais próprios. As duas entradas apontam para o quadro A, que contém `8`, e o núcleo protege a página contra escrita direta.
2. O filho tenta gravar `9`. A proteção provoca uma exceção. O núcleo reconhece que a região admite escrita privada e que o quadro ainda é compartilhado.
3. O núcleo copia A para um quadro B, ajusta a entrada do filho e permite que o filho repita a escrita. O filho passa a ler `9` em B. O pai continua lendo `8` em A.

![Páginas inicialmente compartilhadas entre processos e separação do quadro após uma escrita](images/screenshot042.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 230.*

**Arquivos mapeados** associam posições de um arquivo a endereços virtuais. Depois de mapear um arquivo, o programa pode acessar seus *bytes* como acessaria um vetor. O SO pode trazer as páginas conforme o uso. Com um mapeamento **compartilhado**, alterações podem ser vistas por outros processos que mapeiam o mesmo trecho e chegar ao arquivo. Com um mapeamento **privado**, o processo pode modificar sua própria cópia sem alterar o arquivo original. Ver a alteração na RAM e tê-la gravada no armazenamento são momentos distintos.

## Localidade e Desempenho:

Dois programas podem ler os mesmos *bytes* e gastar tempos diferentes por causa da ordem das leituras. Em C, uma matriz é armazenada **por linhas**. Imagine uma matriz de 4096 linhas, com 4096 elementos de um *byte* em cada linha, começando no início de uma página de 4 KiB. Assim, cada linha ocupa exatamente uma página.

| Percurso | Primeiros acessos | O que acontece |
| --- | --- | --- |
| Por linhas | `m[0][0]`, `m[0][1]`, `m[0][2]` | Avança um *byte* por vez. Uma tradução serve para toda a linha. Os dados vizinhos trazidos para a *cache* tendem a ser usados logo. |
| Por colunas | `m[0][0]`, `m[1][0]`, `m[2][0]` | Salta 4096 *bytes* por vez. Acessa 4096 páginas distintas antes de voltar à primeira linha para ler `m[0][1]`. |

Usar posições próximas é aproveitar a **localidade espacial**. Reutilizar em pouco tempo o mesmo dado é aproveitar a **localidade temporal**, como ao consultar a mesma tabela pequena a cada iteração. Para essa matriz, colocar o índice da coluna no laço mais interno favorece o percurso por linhas. Mesmo quando a matriz inteira cabe na RAM, a ordem importa para a *cache* e a TLB.

![Organização do espaço virtual de um processo](images/screenshot035.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 181.*

O **conjunto de trabalho** é o conjunto de páginas distintas que o processo usou em uma janela recente. Na sequência `1, 2, 1, 3, 4`, considere janelas de três acessos. Na janela `1, 2, 1`, o conjunto é `{1, 2}`. Na seguinte, `2, 1, 3`, passa a `{1, 2, 3}`. A partir daqui, manter só dois quadros já exige uma escolha se as três páginas voltarem a ser usadas.

Se os processos ativos precisarem repetidamente de mais páginas do que cabem na RAM, o sistema pode gastar boa parte do tempo retirando e trazendo de volta páginas ainda necessárias. Esse fenômeno é o ***thrashing***. Do lado do programa, processar uma parte dos dados por vez pode reduzir o conjunto de trabalho. Do lado do SO, reduzir a quantidade de tarefas que disputam memória ao mesmo tempo pode permitir que as restantes voltem a progredir.

# 5. Entrada e Saída

## Dispositivos e Controladores:

Quando você pressiona uma tecla, o editor precisa saber qual tecla foi pressionada. A **entrada e saída (E/S ou I/O)** reúne as operações pelas quais o computador troca dados com dispositivos. O teclado fornece entrada, a tela produz saída e uma unidade de armazenamento faz as duas coisas.

No caminho da tecla até o editor, o **dispositivo** detecta a ação física. O **controlador** disponibiliza a informação para o restante do computador e pode guardá-la temporariamente em um ***buffer***, uma área de espera para dados. O **barramento**, como o USB, faz parte da ligação por onde passam comandos e dados. Do lado do sistema operacional, um programa chamado ***driver*** conhece a interface do controlador e sabe como obter o evento. A tecla pode, assim, chegar ao editor mesmo que ele não conheça o modelo do teclado.

## Interfaces e *Drivers*:

Uma aplicação pode pedir a leitura de um arquivo com `read()`, indicando qual arquivo deseja ler, onde quer receber os dados e quantos *bytes* solicita. O **sistema de arquivos** descobre a que parte do arquivo o pedido corresponde. Se for preciso consultar o dispositivo, o núcleo encaminha o pedido ao *driver*, que prepara os comandos que o controlador entende. Ao final, a aplicação recebe a quantidade de *bytes* lidos ou uma indicação de erro. A mesma chamada pode retornar menos *bytes* do que a aplicação solicitou.

![Camadas de I/O](images/screenshot045.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 249.*

A interface oferecida à aplicação depende das operações que fazem sentido para cada **classe de dispositivo**:

| Classe | Forma de acesso | Exemplo |
| --- | --- | --- |
| Caracteres | Consumir ou produzir um fluxo de *bytes*. | Ler a próxima entrada de um terminal. |
| Blocos | Ler ou escrever unidades em posições identificáveis. | Voltar ao mesmo bloco de um SSD e relê-lo. |
| Rede | Enviar e receber unidades de dados pela interface de rede. | Receber um quadro Ethernet. |
| Gráficos | Enviar comandos de desenho e manipular áreas que contêm imagens. | Pedir à GPU que renderize uma imagem. |

Do lado do *hardware*, uma interface simples oferece **registradores de controle, estado e dados**. Imagine uma leitura de um sensor. O *driver* escreve o comando “iniciar medição” no registrador de controle, consulta no de estado se a medição terminou e lê o resultado no de dados. São três operações distintas sobre o mesmo controlador.

A CPU pode alcançar esses registradores por **portas de E/S**, com instruções e endereços próprios, ou por **E/S mapeada em memória** (MMIO). Com MMIO, uma faixa do mapa físico corresponde ao dispositivo. Escrever nesse endereço pode iniciar a medição. Escrever em uma posição de RAM usada como *buffer* apenas armazena o valor. O mapa físico determina qual componente responde ao acesso.

## *Polling* e Interrupções:

Depois de iniciar a medição, como o *driver* descobre que o resultado ficou pronto?

| Método | Como descobre | Consequência |
| --- | --- | --- |
| **Consulta** (*polling*) | A CPU lê o registrador de estado por iniciativa do *driver*. | Consultar em um laço pode valer a pena para uma espera curta. Consultas contínuas ocupam a CPU. Espaçá-las pode atrasar a descoberta. |
| **Interrupção** | O controlador sinaliza um evento por uma requisição de interrupção (IRQ). A CPU desvia para uma rotina do núcleo que verifica a causa. | Enquanto o dispositivo trabalha, a CPU pode executar outra tarefa. Cada interrupção exige atendimento. |

Na chegada de dados de rede, por exemplo, o tratamento imediato identifica a origem, reconhece o evento junto ao controlador e registra o que precisa ser atendido. O trabalho que puder esperar, como processar dados recebidos ou avisar uma tarefa, pode ser adiado. Isso reduz o tempo gasto na parte mais urgente do atendimento.

Uma **leitura bloqueante** descreve o que acontece com a tarefa que pediu os dados: ela pode ficar esperando. A forma de avisar o núcleo é outra decisão. Uma tarefa pode ficar bloqueada enquanto a CPU executa outra e o dispositivo prepara a interrupção. Quando os dados chegam, a tarefa pode passar a **pronta**. Ela volta a executar quando o escalonador lhe concede a CPU.

## Transferência de Dados e DMA:

Descobrir que há dados disponíveis resolve a questão do aviso. Ainda é preciso mover os *bytes*. Na **E/S programada**, a CPU executa as instruções que fazem a transferência. Em um dispositivo simples, ela lê um valor do registrador de dados e o grava no *buffer* de destino. Para muitos *bytes*, precisa intermediar o percurso várias vezes.

Com **acesso direto à memória** (DMA, *Direct Memory Access*), o controlador do dispositivo ou um controlador de DMA pode transferir os dados entre o dispositivo e a RAM. Em uma leitura do armazenamento, o percurso é o seguinte.

1. O *driver* prepara um *buffer* e informa ao controlador onde gravar, quantos *bytes* transferir e em qual direção. O endereço fornecido precisa ser utilizável pelo dispositivo. O ponteiro virtual da aplicação, sozinho, não identifica esse destino para o controlador.
2. O controlador escreve os dados na região de RAM preparada para a operação. Essa região precisa permanecer disponível até o fim da transferência. A CPU fica livre para executar outras instruções.
3. O controlador registra a conclusão. O *driver* descobre o resultado por interrupção ou consulta de estado e verifica se a transferência terminou com sucesso.

![Funcionamento do acesso direto à memória.](images/screenshot047.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 257.*

Assim, “**DMA com interrupção**” descreve duas partes do mesmo pedido: o DMA movimenta os *bytes*, e a interrupção avisa que há um evento a verificar.

## Desempenho de Entrada e Saída:

Considere uma leitura bloqueante de 4 KiB de um arquivo regular. Antes de pedir dados ao SSD, o núcleo pode consultar sua ***cache* de arquivos**, uma área de RAM que conserva conteúdo de arquivos em uso. É diferente da pequena *cache* interna do processador vista no início do capítulo 4. Quando o trecho já está nessa área de RAM, o núcleo pode copiar os *bytes* para o *buffer* da aplicação e concluir a chamada.

Se o trecho precisar vir do SSD, acompanhe o mesmo pedido em um sistema que usa DMA e interrupções:

1. **Pedido.** O núcleo identifica o trecho do arquivo, e o *driver* prepara espaço na RAM e envia um comando ao controlador.
2. **Espera e transferência.** A tarefa que chamou `read()` pode ficar bloqueada. O controlador transfere os dados para a RAM por DMA enquanto a CPU pode executar outra tarefa.
3. **Conclusão.** Uma interrupção avisa o núcleo. O *driver* verifica o resultado e a tarefa que aguardava pode voltar à fila de prontas.
4. **Retorno.** Quando a tarefa retoma a execução, o núcleo pode concluir a cópia para o *buffer* da aplicação e retornar a quantidade lida.

O tamanho e a ordem dos pedidos mudam o custo. Ler **4 KiB de uma vez** ou fazer **4096 chamadas de um *byte*** permite obter o mesmo volume de dados, mas, no segundo caso, o programa entra e sai do núcleo milhares de vezes. Se os dados já estiverem na *cache* de arquivos, essas chamadas podem ser atendidas sem novas leituras físicas. Por isso, ao investigar uma leitura lenta, vale distinguir três medidas: **quantas chamadas o programa fez, quantos *bytes* movimentou e quantas vezes precisou esperar pelo dispositivo**.

---
