# 4. Memória

Um processo usa endereços para buscar instruções, consultar dados e gravar resultados. O SO organiza esses endereços, controla quais acessos são permitidos e administra a memória física que sustenta cada processo. Essa separação permite que vários programas executem simultaneamente, cada um com sua própria visão da memória.

## Hierarquia e Organização da Memória:

Quanto mais próximo das unidades de execução da CPU, menor tende a ser a capacidade disponível, menor a latência e maior o custo por *byte*. Os valores abaixo são ordens de grandeza para um computador de uso geral.

| Camada | Função | Referência de capacidade | Referência de tempo de resposta |
| --- | --- | --- | --- |
| Registradores | Guardam operandos, endereços e resultados usados diretamente pelas instruções. | Alguns *bytes* por registrador. Um registrador de 64 *bits* comporta 8 *bytes*. | A referência é a latência da instrução: uma soma simples entre registradores pode produzir um resultado utilizável em um ciclo da CPU. |
| *Caches* | Mantêm cópias de instruções e dados para reduzir os acessos à RAM. | Dezenas de KiB na L1 a vários MiB nos níveis superiores. | Cerca de 1 a 30 ns em um acerto, conforme o nível. |
| Memória principal (RAM) | Mantém código e dados em uso pelos processos e pelo núcleo. | Dezenas de GiB em um computador pessoal, como 16 ou 32 GiB. | Cerca de 50 a 100 ns para um acesso à DRAM. |
| Armazenamento | Preserva programas e dados entre execuções. Inclui SSDs, discos rígidos, cartões de memória, mídias ópticas e fitas. | Centenas de GB a vários TB por unidade SSD ou disco rígido. | Uma leitura aleatória pequena pode levar dezenas a centenas de µs em um SSD e alguns ms em um disco rígido. |

![Hierarquia de memória](images/screenshot024.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 163.*

### Latência e Taxa de Transmissão:

A **latência** é o tempo entre solicitar um acesso e começar a receber a resposta. A **taxa de transmissão**, também chamada de **taxa de transferência**, indica a quantidade de dados transferida por unidade de tempo, normalmente expressa em MB/s ou GB/s.

Ao percorrer uma lista encadeada, cada leitura revela o endereço da próxima. A CPU precisa aguardar a resposta antes de prosseguir, o que torna a latência importante. Ao ler um arquivo grande em sequência, o custo inicial se distribui por muitos *bytes*, e a taxa de transferência sustentada ganha maior peso.

> Nos processadores de uso geral que possuem L1, L2 e L3, as três *caches* costumam estar integradas ao processador. A L1 geralmente é privada a cada núcleo e dividida entre instruções e dados. A L2 pode ser privada ou compartilhada por um grupo de núcleos, enquanto a L3 costuma atender vários núcleos. Essa organização varia entre fabricantes e modelos. Em alguns computadores antigos, como PCs baseados no Pentium original, a L2 ficava na placa-mãe.

### Mapa de Endereços Físicos:

O **mapa de endereços físicos** indica qual componente responde a uma leitura ou escrita em cada faixa de endereços da máquina.

- **RAM utilizável:** Pode ser distribuída pelo SO entre processos, estruturas do núcleo e áreas temporárias de dados (*buffers*).
- **Regiões reservadas:** Algumas faixas permitem acessar o código do *firmware* ou contêm RAM reservada para seus dados de trabalho.
- **I/O mapeada em memória (MMIO):** Leituras e escritas em determinados endereços chegam aos registradores ou à memória de um dispositivo.

Os módulos de RAM fornecem a capacidade instalada. Durante a inicialização, o *firmware* (BIOS ou UEFI) configura o controlador de memória e informa ao SO as faixas de RAM utilizáveis e reservadas. O núcleo administra a RAM disponível e também pode configurar faixas de MMIO para dispositivos.

![Mapa físico da memória de um PC](images/screenshot025.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 164.*

> Na recepção de rede, o *buffer* que recebe os dados pode ocupar RAM. Já o endereço em que o *driver* escreve para avisar à placa que o *buffer* está disponível pode corresponder a um registrador de MMIO. A primeira região guarda os dados; a segunda permite comandar o dispositivo.

## Endereços Físicos e Virtuais:

O **espaço de endereçamento** é o conjunto de endereços que podem ser representados em determinado contexto. Em um sistema endereçado por *byte*, $n$ *bits* de endereço permitem distinguir $2^{n}$ posições, numeradas de $0$ a $2^{n}-1$. Com 32 *bits*, por exemplo, há $2^{32}$ posições, totalizando 4 GiB. A largura dos endereços virtuais, a largura dos endereços físicos e a capacidade de RAM instalada podem ser diferentes.

O processo executa em um **espaço de endereçamento virtual**. Ao acessar o dado apontado por um ponteiro, a CPU gera um endereço virtual. O núcleo configura as regras de tradução e as permissões do espaço ativo. A **MMU** (*Memory Management Unit*) aplica essas regras durante o acesso e, quando a operação é permitida, produz o endereço físico correspondente.

> Dois processos podem usar o endereço virtual `0x4000` para dados distintos, pois cada um possui seus próprios mapeamentos. O núcleo também pode configurar os dois endereços para alcançar a mesma área física quando houver compartilhamento. As *threads* de um processo normalmente utilizam o mesmo espaço de endereçamento.

**Exemplo:** Em uma máquina com 64 GiB de RAM, um processo pode ler um *byte* situado na posição virtual de 65 GiB. A página dessa posição poderia estar associada a um quadro físico situado em 2 GiB. Se a página estiver residente e a leitura for permitida, o acesso prossegue. O valor do ponteiro indica **onde o dado aparece para o processo**. Os 65 GiB anteriores podem conter grandes intervalos desocupados.

> A memória virtual já permite tradução, proteção e compartilhamento em uma máquina sem área de troca. O uso de disco para retirar e recuperar páginas é uma possibilidade adicional.

### Espaços de Usuário e do Núcleo:

O SO separa os endereços virtuais em **espaço de usuário** (*user space*), onde cada processo mantém seus próprios mapeamentos, e **espaço do núcleo** (*kernel space*), reservado ao código e às estruturas internas do SO. As permissões impedem o acesso direto às regiões protegidas durante a execução em modo usuário.

Esses tamanhos indicam **faixas de endereços virtuais**. A ocupação da RAM depende de quais páginas estão residentes.

![Divisão do espaço de endereçamento virtual](images/screenshot039.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 185.*

> Em sistemas operacionais de 64 *bits* com paginação de quatro níveis, os ponteiros têm 64 *bits*, mas apenas 48 identificam posições distintas. Os 16 *bits* superiores repetem o *bit* 47 (contando a partir de zero): se ele for `0`, todos são `0`; se for `1`, todos são `1`. Essa regra forma duas faixas de **128 TiB** de endereços virtuais. Com paginação de cinco níveis, pode-se usar 57 *bits* de endereço virtual.

> Tradicionalmente, as tabelas de cada processo incluíam os mapeamentos do núcleo, protegidos por permissões. O *Meltdown* demonstrou que essa proteção podia ser contornada em processadores afetados. No Linux com KPTI, a tabela usada em modo usuário contém apenas os mapeamentos do núcleo necessários à transição. Ao entrar no núcleo por uma chamada de sistema, interrupção ou exceção, passa-se à tabela completa.

## Tipos de Alocação de Memória:

A **alocação** reserva espaço para um objeto. Em C, a duração desse objeto depende de como ele foi alocado:

| Tipo | Duração do objeto | Exemplo |
| --- | --- | --- |
| Estática | O espaço permanece reservado durante toda a execução do programa. O objeto conserva seu valor entre chamadas de função. | Uma variável global ou uma variável local declarada com `static`. |
| Automática | Cada execução do bloco cria sua própria instância. Ao sair do bloco, encerra-se a duração daquela instância. | Parâmetros e variáveis locais comuns de uma função. Chamadas recursivas têm instâncias distintas. |
| Dinâmica | O espaço é solicitado durante a execução e pode continuar em uso depois que a função que o solicitou retornar. Em C, sua liberação é explícita. | Um vetor cujo tamanho é conhecido em tempo de execução, obtido com `malloc()` e liberado com `free()`. |

```c
#include <stdlib.h>

int total = 10;                    // Duração estática.

void exemplo(void) {
    int quantidade = 4;            // Duração automática.
    int *itens = malloc(quantidade * sizeof *itens);

    if (itens != NULL) {
        itens[0] = total;
        free(itens);
    }
}
```

O ponteiro `itens` tem **duração automática**. O bloco apontado por ele tem **duração dinâmica**. Ao retornar da função, o ponteiro local deixa de existir. Se o bloco ainda estivesse alocado, outra referência permitiria continuar usando-o. Perder a última referência antes da liberação causa um **vazamento de memória**.

> **Duração e escopo:** A duração indica por quanto tempo o objeto existe. O escopo indica onde seu nome pode ser usado no código. Uma variável local declarada com `static` tem nome local ao bloco e conserva seu valor entre chamadas.

## Organização da Memória de um Processo:

O espaço virtual de um processo contém **regiões** com finalidades e permissões próprias.

| Área | Conteúdo e uso |
| --- | --- |
| `TEXT` (Código) | Instruções do programa. Normalmente permite leitura e execução, com restrição de escrita. |
| `DATA` (Dados inicializados) | Objetos de duração estática cujos valores iniciais são representados no executável, como `total` no exemplo anterior. |
| `BSS` (Dados inicialmente zerados) | Objetos de duração estática que começam com valor zero. O executável informa o espaço necessário sem armazenar um *byte* zero para cada posição. |
| `HEAP` (Memória de alocação dinâmica) | Área usada pelo alocador para atender pedidos feitos durante a execução. O alocador também pode obter regiões adicionais por mapeamentos separados. |
| `STACK` (Pilha de execução) | Guarda informações das chamadas de função, como endereços de retorno e variáveis locais que precisam de espaço em memória. Cada *thread* possui sua própria pilha. Variáveis locais também podem permanecer em registradores. |
| Regiões mapeadas | Incluem bibliotecas, arquivos mapeados e áreas compartilhadas entre processos. Seus nomes e posições variam conforme o mapeamento. |

![Organização do espaço virtual de um processo](images/screenshot040.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 187.*

### Atribuição de Endereços:

No código-fonte, `total` é um nome. Na compilação, seu uso pode se tornar uma referência simbólica a resolver. Na ligação, o ligador (*linker*) combina módulos e resolve referências entre símbolos. Na carga, o carregador mapeia o executável e as bibliotecas no processo e aplica os ajustes necessários. Durante a execução, cada instrução que acessa a variável utiliza um endereço virtual, traduzido pela MMU.

Essa sequência separa duas operações: localizar `total` dentro do programa e localizar, na memória física, os *bytes* que sustentam seu endereço virtual. A primeira envolve compilador, ligador e carregador. A segunda ocorre durante a execução.

## Tradução de Endereços Virtuais:

Os modelos de tradução diferem na **unidade que a MMU consegue mapear separadamente**: um processo inteiro, um segmento ou uma página.

- **Partições.** O processo residente ocupa uma faixa física contínua. Seus endereços lógicos começam em zero. A **base** $B$ indica o início físico da faixa e o **limite** $L$ informa seu tamanho em *bytes*.

![Memória física por partições](images/screenshot026.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 167.*

  **Tradução.** Para acessar um *byte* de deslocamento $d$, a MMU verifica $0 \leq d < L$ e calcula o endereço físico $B+d$. Com base `41.000` e tamanho de 15.000 *bytes*, o endereço lógico `14.257` chega ao físico `55.257`. O último deslocamento permitido é `14.999`. A tentativa de acessar `15.000` gera uma exceção.

![Tradução por partições](images/screenshot027.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 168.*

  Em uma partição fixa de 10 KiB, um processo de 7 KiB deixa 3 KiB que outros processos não podem aproveitar. Essa sobra **dentro da unidade alocada** caracteriza a **fragmentação interna**.

- **Segmentação.** Cada região do processo, como código, dados ou pilha, pode ter sua própria base, tamanho e permissões. Na segmentação pura, cada **segmento** residente ocupa uma faixa física contínua, mas segmentos distintos podem ficar distantes entre si.

![Memória física por segmentos](images/screenshot028.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 169.*

  **Tradução.** No endereço `(segmento, deslocamento)`, o segmento seleciona um **descritor** na tabela. A MMU consulta a base, o limite e as permissões, verifica o acesso e soma a base ao deslocamento. Se o segmento `3` começa em `32.000` e tem 7.500 *bytes*, o endereço `(3, 6.914)` chega a `38.914`. Ao acessar `(3, 20)`, o descritor continua o mesmo e o resultado passa a `32.020`.

![Tradução por segmentos](images/screenshot029.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 170.*

  Duas lacunas de 4 KiB separadas por uma região ocupada somam 8 KiB livres, mas nenhuma comporta um segmento de 6 KiB. Esse espaço livre **disperso entre as unidades alocadas** caracteriza a **fragmentação externa**, que também pode ocorrer com partições de tamanho variável.

- **Paginação.** O espaço virtual é dividido em **páginas**, e a memória física, em **quadros** (*frames*) de mesmo tamanho. Qualquer quadro livre desse tamanho pode receber uma página. Assim, páginas virtuais consecutivas podem ocupar quadros distantes. Ainda pode sobrar espaço dentro da última página de uma região.

![Memória física por paginação](images/screenshot030.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 172.*

  **Tradução.** A MMU decompõe o endereço linear em **número da página** e **deslocamento**. Com páginas de 4 KiB ($2^{12}$ *bytes*), os 12 *bits* inferiores identificam o deslocamento. No endereço `0x01803E9A`, a página é `0x1803` e o deslocamento é `0xE9A`. Se a tabela indicar o quadro `0x2F`, sua base física será `0x2F000`. O deslocamento é preservado, de modo que o endereço físico será `0x0002FE9A`.

![Tradução por paginação](images/screenshot031.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 173.*

  **Tabela ativa e controle de acesso.** O **PTBR** (*Page Table Base Register*) indica a base da tabela ou de sua raiz. O núcleo seleciona a raiz correspondente quando muda o espaço de endereçamento ativo. As *threads* de um mesmo processo normalmente usam a mesma raiz. O SO e a MMU também utilizam informações de controle cuja representação varia conforme a arquitetura.

| Informação | Função |
| --- | --- |
| Validade e presença | Distinguem se o endereço pertence a uma região válida do processo e se a página está residente. Uma região válida pode conter páginas ausentes. |
| Permissões | Determinam quais operações são permitidas, considerando leitura, escrita, execução e nível de privilégio. |
| Referência (*accessed*) | Indica se a página foi acessada desde a última limpeza do indicador. Ajuda o SO a estimar o uso recente. |
| Modificação (*dirty*) | Indica se houve escrita desde a última limpeza do indicador. Ajuda o SO a decidir se precisa preservar o conteúdo antes de reutilizar o quadro. |

- **Paginação com tabelas multinível.** Em um espaço de 32 *bits* com páginas de 4 KiB, sobram 20 *bits* para identificar a página. Uma tabela linear completa precisa de $2^{20}$ entradas. Com 4 *bytes* por entrada, são **4 MiB de tabela** por espaço de endereçamento, mesmo com poucas páginas em uso.

![Tabela de paginação linear](images/screenshot036.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 174.*

  No modelo de dois níveis, a **raiz** indica quais tabelas secundárias existem. Cada secundária tem 1.024 entradas de 4 *bytes*: **ocupa 4 KiB** e cada entrada pode mapear uma página de 4 KiB. Portanto, uma única secundária **cobre 4 MiB de endereços virtuais**. Se o processo usar páginas em apenas duas dessas faixas, bastam a raiz e duas secundárias. Juntas, as três tabelas ocupam **12 KiB**.

![Tabela de paginação multinível](images/screenshot037.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 175.*

  **Tradução.** Retomando `0x01803E9A`, os 32 *bits* se distribuem em três campos: `0000000110 | 0000000011 | 111010011010`. Os dois primeiros escolhem as entradas das tabelas. O último conserva a posição do *byte* dentro da página.

| Campo | Valor | Uso na tradução |
| --- | --- | --- |
| *Bits* `31` a `22` (`p2`) | `0000000110` = `6` | A entrada `6` da raiz indica qual tabela secundária consultar. |
| *Bits* `21` a `12` (`p1`) | `0000000011` = `3` | A entrada `3` da secundária informa o quadro `0x2F`. |
| *Bits* `11` a `0` | `111010011010` = `0xE9A` | O deslocamento é preservado para compor `0x0002FE9A`. |

![MMU percorrendo a raiz e a tabela secundária](images/screenshot048.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 176.*

> **Segmentação com paginação:** No x86 protegido clássico, segmento e deslocamento produzem um endereço linear. A paginação traduz esse endereço para um quadro físico, permitindo que as páginas de um mesmo segmento ocupem quadros separados.

### *Translation Lookaside Buffer* (TLB):

As tabelas multinível economizam memória, mas percorrer seus níveis exige consultas sucessivas. Como muitas instruções acessam repetidamente as mesmas páginas, a MMU mantém uma *cache* de traduções recentes e suas permissões, chamada **TLB**.

- **Acerto (*TLB hit*):** A MMU encontra a tradução na TLB. Se a operação for permitida, combina o quadro com o deslocamento e prossegue sem percorrer a tabela de páginas.
- **Falha de consulta (*TLB miss*):** É preciso buscar a tradução na tabela de páginas. Se a entrada estiver presente e permitir o acesso, a tradução pode ser inserida na TLB e a instrução prossegue. Se a página estiver ausente, ocorre uma falta de página, que exige tratamento pelo núcleo.

![MMU com TLB](images/screenshot032.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 177.*

No exemplo anterior, a TLB pode guardar a associação entre a página `0x1803` e o quadro `0x2F`. Uma leitura de `0x01803E9B`, apenas um *byte* adiante, reutiliza a mesma tradução e chega a `0x0002FE9B`. A TLB fornece a localização física. A busca pelo conteúdo na *cache* de dados ou na RAM é uma etapa distinta.

## Alocação e Liberação de Memória:

Se o SO administra páginas de 4 KiB, como um programa consegue pedir apenas 100 *bytes*? O **núcleo** administra a memória física e os mapeamentos. O **alocador da aplicação**, normalmente parte de uma biblioteca, administra blocos dentro das regiões virtuais que obteve do SO.

Ao receber `malloc(100)`, a biblioteca pode atender o pedido com espaço que já possui. Só precisa solicitar outra região ao SO quando seu espaço disponível for insuficiente. Da mesma forma, `free()` permite reutilizar o bloco dentro da aplicação. A devolução das páginas ao SO depende da organização do alocador e dos demais blocos ainda ocupados.

### Escolha e Reutilização de Blocos:

Um alocador pode manter uma lista de blocos livres, escolher um suficientemente grande e dividi-lo. Na liberação, blocos livres adjacentes podem ser reunidos. Considere lacunas de **8, 5 e 10 KiB**, nessa ordem, e um pedido de **4 KiB**:

| Estratégia | Critério e consequência no exemplo |
| --- | --- |
| *First fit* | Percorre a lista desde o início. A primeira lacuna suficiente tem 8 KiB, dos quais sobram 4 KiB. |
| *Next fit* | Retoma a busca na posição guardada. Se ela aponta para a terceira lacuna, usa a de 10 KiB e deixa 6 KiB. |
| *Best fit* | Escolhe a menor lacuna suficiente: usa a de 5 KiB e deixa 1 KiB. |
| *Worst fit* | Escolhe a maior lacuna: usa a de 10 KiB e deixa 6 KiB. |

A escolha afeta o custo da busca e o formato das lacunas futuras. **Fundir** blocos livres exige que já sejam vizinhos. **Compactar** significa mover blocos ocupados para reunir o espaço livre, o que exige tempo e alguma forma de corrigir ou preservar as referências aos blocos deslocados.

### Alocadores *Buddy* e *Slab*:

O ***buddy* binário** administra blocos em potências de dois. Diante de um pedido, divide um bloco maior em metades até chegar ao menor tamanho que comporte a solicitação. Um pedido de 6 KiB pode ocupar um bloco de 8 KiB, com 2 KiB de fragmentação interna. Na liberação, se a outra metade proveniente da mesma divisão também estiver livre, as duas podem voltar a formar um bloco maior.

O ***slab*** atende objetos de tipos ou tamanhos recorrentes. Uma *cache* de objetos organiza um ou mais *slabs*, cada qual com posições para várias instâncias. Quando o núcleo libera um descritor de processo, por exemplo, o próximo descritor do mesmo tipo pode ocupar aquela posição sem exigir outra página. Os dois mecanismos podem trabalhar juntos: o *buddy* fornece páginas e o *slab* distribui objetos dentro delas.

![Alocador *buddy* binário](images/screenshot038.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 201.*

## Paginação sob Demanda e Faltas de Página:

Na **paginação sob demanda**, uma região virtual pode existir antes de suas páginas receberem quadros residentes. Quando uma instrução acessa uma página ausente, ocorre uma **falta de página** (*page fault*).

1. A MMU detecta que o acesso não pode prosseguir e provoca uma exceção. O núcleo identifica o endereço e a operação solicitada.
2. O núcleo verifica se o endereço pertence a uma região válida e se a operação é permitida. Se o acesso for inválido, sinaliza o erro ao processo.
3. Para uma página válida ausente, o núcleo obtém um quadro. Conforme a origem dos dados, pode fornecer memória zerada, ler o conteúdo de um arquivo ou recuperar uma página da área de troca (*swap*).
4. O núcleo atualiza a tradução e permite a retomada da instrução. Se foi necessário aguardar I/O, a tarefa pode ter permanecido bloqueada durante a espera.

![Fluxo da paginação em disco](images/screenshot041.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 209.*

Uma escrita também pode provocar uma exceção em uma página **já presente**. É essa verificação de permissão que permite implementar a cópia na escrita.

> **Unidade carregada:** Nos *overlays*, o programa ou seu carregador organiza módulos que se alternam em uma mesma região. No *swapping* clássico, o processo é retirado e trazido de volta como unidade. Na paginação, o SO pode retirar ou recuperar páginas individuais, mantendo o restante do processo residente.

## Compartilhamento, Cópia na Escrita e Arquivos Mapeados:

### Compartilhamento de Quadros:

Duas entradas de tabelas diferentes podem apontar para o **mesmo quadro físico**, inclusive com endereços virtuais distintos. Assim, vários processos podem executar o mesmo código de uma biblioteca mantendo uma única cópia física das páginas de instruções. Com permissão de escrita compartilhada, o mesmo mecanismo sustenta a comunicação por memória compartilhada vista no capítulo 3.

### Cópia na Escrita (*Copy-on-Write*):

Quando dois processos precisam ter cópias privadas de dados inicialmente idênticos, o núcleo pode **adiar a cópia até a primeira escrita**. Um exemplo é a criação de um processo filho com `fork()`:

1. Pai e filho passam a ter espaços virtuais próprios, mas suas páginas privadas inicialmente apontam para os mesmos quadros. O núcleo restringe a escrita nessas traduções.
2. As leituras usam os quadros compartilhados. Se o filho tentar alterar uma página, a proteção provoca uma exceção.
3. O núcleo reconhece que a região permite escrita privada sob *copy-on-write*. Se o quadro continuar compartilhado, copia seu conteúdo para outro quadro e ajusta a entrada do filho para permitir a escrita.
4. A instrução é retomada. O filho passa a ver sua alteração, enquanto o pai conserva o conteúdo anterior.

Se o filho substituir seu programa sem alterar essas páginas, a cópia dos dados terá sido evitada.

![Páginas inicialmente compartilhadas entre processos e separação do quadro após uma escrita](images/screenshot042.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 230.*

### Arquivos Mapeados:

Mapear um arquivo associa uma faixa de endereços virtuais a uma faixa de posições do arquivo. A aplicação passa a acessar os *bytes* por leituras e escritas em memória. As páginas podem ser carregadas conforme o uso, permitindo acessar apenas uma parte de um arquivo grande.

Suponha que dois processos, A e B, mapeiem a mesma região de um arquivo. O primeiro *byte* contém `0`, e A escreve `1` nessa posição.

- **Mapeamento compartilhado:** Se ambos usam mapeamentos compartilhados, B pode observar o `1` na mesma posição. A alteração também pode ser gravada no arquivo. B pode vê-la em memória antes da gravação no armazenamento.
- **Mapeamento privado:** Se A usa um mapeamento privado, a escrita altera sua própria cópia. A lê `1`, enquanto B continua lendo `0` e o arquivo conserva o valor original.

## Substituição de Páginas e Desempenho:

Quando o núcleo precisa de um quadro e não há um livre, pode escolher uma **página vítima** para liberar seu quadro. Uma página limpa recuperável de um arquivo pode ser descartada e relida depois. Uma página modificada cujo conteúdo deve sobreviver à remoção precisa ser preservada, por exemplo no arquivo correspondente ou no *swap*, conforme o tipo de mapeamento.

A escolha afeta tanto o custo de retirar a vítima quanto a probabilidade de ter de recuperá-la logo depois.

### Políticas de Substituição:

| Política | Escolha da vítima | Consequência |
| --- | --- | --- |
| FIFO | Página que entrou há mais tempo. | Simples, mas pode retirar uma página antiga ainda muito usada. |
| Ótimo | Página cujo próximo uso está mais distante no futuro. | Fornece o menor número de faltas para a sequência conhecida. Serve como referência de comparação. |
| LRU (*Least Recently Used*) | Página que está há mais tempo sem ser acessada. | Aproveita o histórico recente. Manter a ordem exata de todos os acessos tem custo. |
| Aleatória | Página elegível escolhida ao acaso. | Dispensa histórico de acesso, mas pode retirar uma página intensamente utilizada. |

Considere **três quadros inicialmente vazios** e a sequência `1, 2, 3, 1, 4, 1, 2, 3, 4`. A primeira diferença aparece na entrada de `4`. FIFO remove `1`, a mais antiga, embora ela tenha acabado de ser usada. LRU remove `2`, a menos recente. O ótimo remove `3`, pois, entre as residentes, ela será requisitada mais tarde. Na sequência completa, são **8 faltas com FIFO, 7 com LRU e 5 com o ótimo**.

> **Anomalia de Belady:** Para certas sequências, aumentar o número de quadros pode elevar o número de faltas com FIFO. Com mais espaço, muda também a ordem das substituições futuras. LRU exato e ótimo não apresentam essa anomalia.

### Aproximações de LRU:

- **Segunda chance ou relógio:** Percorre as páginas em ordem circular. Se o indicador de referência estiver ativo, limpa o *bit* e avança. Uma página encontrada com o *bit* limpo pode ser escolhida. Assim, uma página acessada recentemente ganha outra oportunidade de permanecer.
- **NRU (*Not Recently Used*):** O *bit* de referência indica uso recente e ajuda a estimar a chance de a página voltar a ser necessária. O *bit* de modificação indica se há alterações a preservar. O algoritmo procura primeiro páginas sem referência recente e limpas, pois combinam os dois critérios favoráveis à retirada.
- **Envelhecimento (*aging*):** A cada intervalo, o histórico de cada página é deslocado para a direita, e o *bit* de referência do intervalo entra pela esquerda. Em um histórico de quatro *bits*, `1000` indica acesso no intervalo mais recente, enquanto `0001` registra acesso apenas no mais antigo dos quatro. Entre essas duas páginas, a de valor `0001` é a primeira candidata à retirada.

![Algoritmo do relógio](images/screenshot043.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 217.*

### Localidade e Conjunto de Trabalho:

A **localidade temporal** ocorre quando um recurso usado recentemente tende a ser usado outra vez em breve. A **localidade espacial** ocorre quando o programa acessa posições próximas. O percurso em sequência é um caso particular de localidade espacial.

Considere uma matriz em C de $4096 \times 4096$ elementos de um *byte*, armazenada por linhas, com início alinhado a uma página de 4 KiB. Cada linha ocupa exatamente uma página. Ao percorrer `matriz[0][0]`, `matriz[0][1]` e assim por diante, o endereço avança um *byte*. A mesma tradução atende à linha inteira, e cada linha de *cache* traz vários elementos que serão usados em seguida.

Ao percorrer `matriz[0][0]`, `matriz[1][0]` e assim por diante, o salto passa a ser de 4 KiB. São visitadas 4.096 páginas antes de retornar à primeira para acessar a coluna seguinte. Isso pode aumentar as falhas de consulta à TLB e à *cache* mesmo com a matriz inteira na RAM.

O **conjunto de trabalho** (*working set*) de um processo é o conjunto de páginas distintas acessadas em uma janela recente de execução. Ele muda conforme a fase do programa. Se os conjuntos de trabalho dos processos ativos excedem os quadros disponíveis, páginas ainda necessárias podem ser removidas e trazidas de volta repetidamente. No ***thrashing***, o sistema passa grande parte do tempo paginando e as tarefas fazem pouco progresso. Reduzir o número de processos ativos simultaneamente pode aliviar a pressão e até aumentar o trabalho concluído por unidade de tempo.

---

# 5. I/O (*Input/Output*)

Uma operação de I/O liga uma solicitação de *software* a um dispositivo. Para ler dados do armazenamento, por exemplo, a aplicação informa o que deseja ler e onde quer receber os *bytes*. O núcleo e o *driver* transformam o pedido em comandos, providenciam a transferência e comunicam o resultado.

## Dispositivos, Controladores e Barramentos:

| Componente | Função | Exemplo em uma leitura |
| --- | --- | --- |
| Dispositivo | Realiza a operação física de entrada, saída ou armazenamento. | Uma unidade SSD fornece os dados solicitados. |
| Controlador | Expõe uma interface de comandos, estado e transferência de dados. Pode estar integrado ao dispositivo. | Recebe um pedido de leitura, coordena sua execução e registra sucesso ou erro. |
| Barramento ou interconexão | Transporta comandos, endereços e dados entre componentes. | PCI Express pode ligar um controlador de armazenamento ao restante do computador. |

O **controlador** é o componente de *hardware* com o qual o sistema interage. O ***driver*** é o componente de *software* que conhece a interface desse controlador. Modelos diferentes de uma mesma classe podem oferecer funções semelhantes às aplicações e exigir comandos distintos no *hardware*.

![Organização de um PC e conexões](images/screenshot044.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 239.*

## Interfaces de I/O e *Drivers*:

### Interface do Controlador:

O controlador disponibiliza pontos de acesso chamados **portas** ou **registradores de interface**. Um registrador pode aceitar comandos de controle, indicar o estado do dispositivo ou permitir a troca de dados. Em uma interface simples, o *driver* escreve `READ` no registrador de controle, consulta se a operação terminou e então lê o registrador de dados. Controladores mais complexos também podem usar filas de comandos e áreas de memória.

A arquitetura determina como a CPU chega a esses registradores:

- **I/O por portas:** Usa um espaço próprio de endereços de I/O e instruções específicas para acessá-lo.
- **I/O mapeada em memória (MMIO):** Atribui endereços físicos à interface do dispositivo. O acesso a uma dessas posições produz uma operação sobre o controlador. Uma escrita pode, por exemplo, iniciar uma transmissão.

### Interface Oferecida ao Sistema:

O *driver* inicializa e configura o dispositivo, envia pedidos, acompanha operações e trata resultados ou erros. Acima dele, subsistemas do núcleo oferecem interfaces comuns. Uma aplicação pode ler um arquivo por `read()` sem precisar conhecer os registradores do controlador em que os dados estão armazenados.

![Camadas de I/O](images/screenshot045.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 249.*

| Classe | Forma de acesso | Exemplos |
| --- | --- | --- |
| Caracteres | Fluxo de *bytes*, geralmente consumido ou produzido em sequência. Uma operação pode transferir vários *bytes* de uma vez. | Terminal e porta serial. |
| Blocos | Leitura e escrita de blocos em posições endereçáveis. | SSD e disco rígido. |
| Rede | Envio e recepção de unidades de dados que o subsistema de rede processa. | Interfaces Ethernet e Wi-Fi. |
| Gráficos | Comandos de configuração e renderização, além de áreas de memória que podem conter imagens ou dados de trabalho. | Controlador de vídeo e GPU. |

A classe indica quais operações fazem sentido. É possível reler um bloco de um SSD indicando sua posição. Para uma entrada de terminal já consumida, não há operação equivalente, a menos que algum componente tenha guardado uma cópia.

## Consulta de Estado e Interrupções:

### Consulta de Estado (*Polling*):

No ***polling***, a CPU consulta o registrador de estado para detectar se o dispositivo está pronto, concluiu a operação ou encontrou um erro. Uma consulta imediata pode ser vantajosa quando a resposta é rápida. Se o *driver* repetir a consulta continuamente, a CPU permanece em espera ocupada. Espaçar as consultas reduz esse custo, mas aumenta o tempo que um evento pode levar para ser percebido.

### Notificação por Interrupção:

O dispositivo pode sinalizar um evento por uma **requisição de interrupção** (IRQ). Enquanto o pedido de I/O está em andamento, a CPU pode executar outras tarefas. Quando o evento chega, o mecanismo de interrupções encaminha a ocorrência ao tratador apropriado. O *driver* verifica a causa, como dados disponíveis, conclusão de uma operação ou erro.

O tratamento pode ser dividido em duas etapas:

- **Tratamento imediato:** Reconhece a origem, confirma ou limpa a condição conforme a interface e preserva as informações que poderiam ser perdidas se o atendimento fosse adiado.
- **Trabalho adiado:** Processa os dados ou a conclusão, atualiza filas e, quando cabível, acorda tarefas. Transferir trabalho para essa etapa reduz o tempo gasto na parte mais urgente do atendimento.

![Estrutura entre os tratadores de interrupção](images/screenshot046.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 259.*

> *Polling* e interrupções descrevem como o núcleo descobre o evento. O modo bloqueante ou não bloqueante descreve o que acontece com a tarefa que fez a solicitação. Uma leitura bloqueante pode usar interrupções enquanto a CPU executa outra tarefa.

## Transferência de Dados e DMA:

Na **I/O programada**, a CPU executa as instruções que movimentam os dados. Em uma recepção simples, lê um valor do registrador do controlador e o grava no *buffer* de destino. A disponibilidade desse valor pode ter sido descoberta por *polling* ou sinalizada por interrupção. Para um grande volume, o processador teria de intermediar sucessivas transferências.

O **acesso direto à memória** (DMA - *Direct Memory Access*) permite que o controlador do dispositivo ou um controlador de DMA transfira dados entre o dispositivo e a RAM.

1. O *driver* prepara o *buffer* e informa ao controlador a direção, o tamanho e os endereços utilizáveis pelo dispositivo.
2. O controlador movimenta os dados pela interconexão. A região precisa permanecer disponível para o dispositivo durante a transferência.
3. Ao concluir, o controlador atualiza o estado. O *driver* detecta a conclusão por interrupção ou consulta, verifica o resultado e libera o *buffer* para a etapa seguinte.

![Funcionamento do acesso direto à memória.](images/screenshot047.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 257.*

O endereço passado pela aplicação a `read()` pertence ao seu espaço virtual. Para o DMA, o *driver* precisa fornecer um endereço acessível ao dispositivo. Uma possibilidade é receber os dados em um *buffer* do núcleo e depois copiá-los para a aplicação.

## Percurso de uma Operação de I/O:

Considere uma aplicação que faz uma **leitura bloqueante de um arquivo regular**. O trecho pedido ainda não está na *cache* de arquivos do SO. Neste exemplo, o controlador usa DMA, avisa a conclusão por interrupção e os dados passam por um *buffer* do núcleo.

1. **Pedido da aplicação:** A aplicação chama `read()` com um descritor de arquivo, um *buffer* de destino e a quantidade desejada. O núcleo verifica o pedido e identifica os dados correspondentes à posição de leitura.
2. **Preparação da operação:** Como os dados precisam vir do dispositivo, o subsistema de arquivos solicita a leitura dos blocos necessários. O *driver* prepara a região de RAM para DMA e envia o comando ao controlador.
3. **Espera da tarefa:** A tarefa solicitante fica bloqueada enquanto aguarda os dados. O escalonador pode escolher outra tarefa pronta para ocupar a CPU.
4. **Transferência e conclusão:** O controlador transfere os *bytes* para a RAM e gera uma interrupção. O núcleo identifica a operação concluída, e o *driver* verifica se houve sucesso ou erro.
5. **Retorno à aplicação:** A tarefa que aguardava passa a **pronta**. Quando volta a executar, o núcleo pode concluir a leitura, copiar os *bytes* para o *buffer* da aplicação e retornar a quantidade efetivamente lida ou indicar erro.

Se o trecho já estivesse na *cache* de arquivos, a mesma chamada poderia ser atendida com dados residentes na RAM, dispensando o comando ao dispositivo. Isso explica por que contar chamadas a `read()` e contar operações físicas de leitura produz resultados diferentes.

---
