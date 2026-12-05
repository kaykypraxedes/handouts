# 4. Memória

## O que é Memória:

Quando você abre um editor de texto, o arquivo pode continuar salvo no SSD enquanto o parágrafo que está sendo alterado fica na **memória principal (RAM)**. A RAM é a área de trabalho do computador. Ela guarda tanto as instruções que o processador executa quanto os dados usados por essas instruções. Ao salvar o documento, o programa pede ao sistema operacional (SO) que registre as alterações no armazenamento, onde podem permanecer depois que a máquina é desligada.

Podemos imaginar a memória como uma sequência de posições numeradas. Em uma máquina que endereça um **byte** por vez, o número de cada posição é seu **endereço**. Ler é consultar o conteúdo daquela posição. Escrever é alterar o conteúdo. Se no endereço `100` estiver o valor `7`, escrever `9` ali muda o valor para `9`. O endereço continua sendo `100`.

| Camada | O que guarda | Exemplo durante uma edição |
| --- | --- | --- |
| Registradores | Os poucos valores com os quais a CPU trabalha diretamente. | A posição do caractere que está sendo examinado. |
| *Cache* do processador | Pequenos blocos de instruções ou dados que podem ser usados novamente em breve. | O trecho de texto ao redor daquele caractere. |
| RAM | Programas e dados em uso. | Os parágrafos abertos no editor. |
| Armazenamento, como SSD ou disco rígido | Dados que devem persistir entre execuções. | A versão salva do documento. |

Na hierarquia, as camadas próximas da CPU tendem a ser menores e mais rápidas. Duas medidas ajudam a entender essa diferença. **Latência** é quanto se espera até começar a obter uma resposta. **Taxa de transferência** é quantos bytes podem ser movimentados por unidade de tempo. Ao buscar várias posições que dependem umas das outras, cada espera pesa. Ao copiar um arquivo grande em sequência, pesa também a quantidade de dados transferida por segundo.

![Hierarquia de memória](images/screenshot024.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 163.*

## A Memória de um Processo:

Um processo enxerga sua memória como um conjunto de endereços que pode usar para executar seu código e acessar seus dados. Essa visão é seu **espaço de endereçamento virtual**. Um programa pode usar só algumas faixas desse espaço. Em uma máquina com endereços virtuais de 32 bits e um endereço por byte, existem $2^{32}$ posições possíveis, ou 4 GiB. Isso indica quantas posições podem ser identificadas. A quantidade de RAM ocupada depende das regiões em uso e de quais partes estão presentes na memória física.

Considere uma função em C que reserva espaço para notas de uma turma:

```c
#include <stdlib.h>

static int turmas = 0;

void registrar_turma(void) {
    int quantidade = 30;
    int *notas = malloc(quantidade * sizeof *notas);
    if (notas == NULL) {
        return;
    }
    notas[0] = 8;
    turmas++;
    free(notas);
}
```

| Elemento | Onde costuma ficar | Por quanto tempo existe |
| --- | --- | --- |
| Instruções de `registrar_turma` | Região de código (`TEXT`), normalmente protegida contra escrita. | Enquanto o código estiver carregado. |
| `turmas` | Região de dados estáticos. `BSS` costuma reunir os que começam zerados, e `DATA`, os que precisam de outros valores iniciais. | Durante toda a execução. O contador conserva seu valor entre chamadas. |
| `quantidade` e o ponteiro `notas` | Podem ocupar a pilha de execução (*stack*) ou registradores. | Durante a execução dessa chamada. Outra chamada tem suas próprias variáveis locais. |
| Bloco para as 30 notas | Região obtida pelo alocador, que pode usar o *heap*. | Desde o sucesso de `malloc` até a liberação com `free`. |

Esses são os três tipos de **duração** que aparecem no exemplo: estática para o contador, automática para os objetos locais e dinâmica para o bloco de notas. O ponteiro `notas` guarda o endereço do bloco. Se a função retornasse sem chamar `free` e sem guardar esse endereço em outro lugar, o bloco continuaria alocado, mas o programa perderia o meio de liberá-lo. É um **vazamento de memória**.

O processo também pode ter bibliotecas, arquivos mapeados e uma pilha para cada *thread*. O SO controla quais regiões podem ser lidas, escritas ou executadas. Regiões reservadas ao núcleo ficam protegidas do acesso direto em modo usuário. Resta entender como a máquina encontra os bytes de cada processo quando dois programas usam, por exemplo, o mesmo endereço `100`.

![Organização do espaço virtual de um processo](images/screenshot040.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 187.*

## Memória Virtual e Tradução de Endereços:

Um endereço virtual tem significado dentro do espaço do processo. É como o número de um apartamento: “203” localiza uma unidade quando se sabe de qual prédio se trata. Dois processos podem usar o endereço virtual `100` e chegar a posições físicas diferentes. O núcleo configura os mapeamentos e as permissões. A **MMU** (unidade de gerenciamento de memória) é o componente do processador que aplica essas informações a cada acesso.

### Partições, Segmentos e Páginas:

Nos três modelos, procure primeiro **onde começa a área física** e depois **quantos bytes avançar dentro dela**. Essa distância até o byte desejado é o **deslocamento**. O que muda é a unidade que pode ser posicionada separadamente na RAM.

| Modelo | O que ocupa uma faixa física contínua | Como traduzir um acesso permitido |
| --- | --- | --- |
| **Partições** | O processo residente inteiro. | Verificar se o deslocamento cabe na partição e somá-lo à base física do processo. |
| **Segmentos** | Cada região, como código, dados ou pilha. | Usar o número do segmento para consultar sua base, seu tamanho e suas permissões. Validar o acesso e somar o deslocamento à base. |
| **Páginas** | Cada página ocupa uma unidade física de mesmo tamanho, chamada **quadro**. | Separar página e deslocamento, consultar o quadro correspondente e somar o deslocamento à base do quadro. |

**Partição.** Um processo ocupa 500 bytes a partir do endereço físico `4000`. Para ler o endereço virtual `120`, a MMU verifica que `120 < 500` e calcula `4000 + 120 = 4120`. O último deslocamento válido é `499`. Uma leitura na posição `500` para na verificação de limite.

![Tradução por partições](images/screenshot027.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 168.*

**Segmento.** Agora o endereço é um par, `(segmento, deslocamento)`. Para ler `(2, 120)`, a MMU consulta a entrada `2`. Se ela permite leitura, indica base `7000` e tamanho de 300 bytes, o acesso cabe e chega a `7000 + 120 = 7120`. O mesmo deslocamento em outro segmento usaria outra entrada.

![Tradução por segmentos](images/screenshot029.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 170.*

**Página.** Com páginas de 4096 bytes (4 KiB), onde fica o endereço virtual `8202`?

1. Divida o endereço pelo tamanho da página. Como `8202 = 2 × 4096 + 10`, a página é `2` e o deslocamento é `10`.
2. Consulte a entrada `2` da tabela de páginas do processo. Suponha que ela permita leitura e indique o quadro `5` na RAM.
3. Calcule a base do quadro e avance os dez bytes: `5 × 4096 + 10 = 20490`. A página virtual seguinte pode estar em um quadro distante.

![Tradução por paginação](images/screenshot031.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 173.*

A entrada ajuda a decidir se a página está presente e se a operação é permitida. O sistema pode registrar também se a página foi **referenciada** (houve acesso) ou **modificada** (houve escrita). Esses dois sinais serão úteis quando o SO precisar escolher uma página para retirar da RAM.

> Segmentação e paginação também podem funcionar em sequência. Nesse caso, a segmentação produz um endereço linear, que serve de entrada para a paginação.

### Tabelas Multiníveis e TLB:

Com endereços virtuais de 32 bits e páginas de 4 KiB, cabem `2²⁰` páginas no espaço virtual. Se cada entrada ocupar 4 bytes, uma tabela plana completa ocupa **4 MiB**, mesmo que o processo use poucas regiões. Uma **tabela multinível** funciona como um índice dividido por faixas. A raiz indica onde está a tabela de cada faixa usada. As tabelas das faixas vazias podem ficar sem alocação.

Suponha dois níveis com 1024 entradas cada. São necessários **10 bits para escolher uma das 1024 entradas** em cada nível e **12 bits para localizar um dos 4096 bytes** da página. Vamos traduzir `0x01803E9A`. O prefixo `0x` indica hexadecimal, uma escrita em que cada algarismo representa quatro bits.

| Campo do endereço, da esquerda para a direita | Valor em binário | Como usar |
| --- | --- | --- |
| Primeiros 10 bits | `0000000110` = 6 | Escolher a entrada `6` da raiz. |
| Próximos 10 bits | `0000000011` = 3 | Escolher a entrada `3` da tabela indicada pela raiz. |
| Últimos 12 bits | `111010011010` = `0xE9A` | Avançar esse deslocamento dentro do quadro encontrado. |

1. Comece na **raiz** escolhida pelo núcleo para esse processo. Leia a entrada `6`. Suponha que ela aponte para a tabela secundária A.
2. Siga para a **tabela A** e leia sua entrada `3`. Suponha que a página esteja presente, a leitura seja permitida e a entrada indique o quadro `0x2F`.
3. A base desse quadro é `0x2F × 0x1000 = 0x2F000`. Some o deslocamento: `0x2F000 + 0xE9A = 0x2FE9A`. Esse é o endereço físico do byte.

![MMU percorrendo a raiz e a tabela secundária](images/screenshot048.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 176.*

**Para conferir a conta:** em uma tabela plana, o número da página seria `6 × 1024 + 3 = 6147`, ou `0x1803`. A entrada dessa página indicaria o mesmo quadro `0x2F`. Os dois níveis mudam a maneira de encontrar a entrada.

Como percorrer tabelas custa tempo, a MMU usa uma pequena *cache* de traduções recentes, a **TLB** (*Translation Lookaside Buffer*). Uma leitura no endereço seguinte, `0x01803E9B`, ainda usa a página `0x1803`. Se a tradução estiver na TLB, a MMU recupera o quadro `0x2F`, verifica a permissão e chega a `0x2FE9B`. Se a tradução faltar na TLB, é preciso consultar a tabela. Uma página presente na RAM pode, portanto, produzir uma **falha na TLB** e ser acessada normalmente após a consulta.

![MMU com TLB](images/screenshot032.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 177.*

Para estimar o custo, suponha que um acesso completo leve 10 ns com acerto na TLB e 30 ns quando é preciso percorrer a tabela. Com 90 acertos e 10 falhas a cada 100 acessos, todos a páginas presentes, a média é `(90 × 10 + 10 × 30) / 100 = 12 ns`.

## Alocação de Memória:

Traduzir um endereço permite chegar a um espaço já mapeado. **Alocar** significa encontrar espaço disponível e reservá-lo para um pedido. Quando o programa chama `malloc(100)`, a biblioteca pode entregar 100 bytes de uma área que já administra. Quando essa área é insuficiente, ela pode obter mais espaço virtual do núcleo. O núcleo administra os quadros físicos que sustentam as páginas conforme elas são usadas. Já `free` torna o bloco reutilizável pela biblioteca. A página que o contém pode continuar em uso por outros blocos do processo.

### Escolha e Reutilização de Blocos:

Imagine três lacunas livres de **8, 5 e 10 KiB**, nessa ordem, separadas por blocos ocupados. Um pedido de 4 KiB cabe nas três. A estratégia do alocador determina qual será dividida.

| Estratégia | Onde procura | Resultado para 4 KiB |
| --- | --- | --- |
| *First fit* | Desde o início, até a primeira lacuna suficiente. | Usa a de 8 e sobram 4 KiB. |
| *Next fit* | A partir do ponto em que a busca anterior parou. | Se começar na lacuna de 5, usa essa e sobra 1 KiB. |
| *Best fit* | Na menor lacuna que comporta o pedido. | Usa a de 5 e sobra 1 KiB. |
| *Worst fit* | Na maior lacuna disponível. | Usa a de 10 e sobram 6 KiB. |

Se o próximo pedido for de **9 KiB contíguos**, a escolha anterior passa a importar. Com *first fit* e *best fit*, a lacuna de 10 continua disponível. Com *worst fit*, as lacunas passam a ter 8, 5 e 6 KiB. Há 19 KiB livres, mas nenhuma lacuna comporta o pedido. Esse espaço livre disperso caracteriza a **fragmentação externa**.

Ao liberar blocos vizinhos, o alocador pode fundi-los. **Compactar** exige um trabalho adicional: mover blocos ocupados para reunir lacunas que estavam separadas e manter válidas as referências aos dados movidos. A **fragmentação interna**, por sua vez, ocorre dentro de uma unidade reservada. Se um pedido de 6 KiB recebe um bloco inteiro de 8 KiB, 2 KiB ficam indisponíveis para outros pedidos enquanto o bloco estiver ocupado.

### Alocadores do Núcleo:

O alocador ***buddy*** organiza blocos em potências de dois. Para atender a um pedido de 6 KiB a partir de um bloco livre de 32 KiB, divide 32 em dois blocos de 16 e divide um deles em dois de 8. Entrega um bloco de 8 KiB. Quando ele é liberado, pode se reunir à outra metade da mesma divisão, caso ela também esteja livre.

![Alocador *buddy* binário](images/screenshot038.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 201.*

O ***slab*** resolve outro problema: o núcleo cria e destrói muitos objetos pequenos do mesmo tipo, como descritores de processos. Ele pode reservar páginas e organizá-las em posições próprias para esses objetos. Quando um descritor é liberado, o próximo pode reutilizar a posição. Assim, o *buddy* pode fornecer páginas, e o *slab* pode distribuir objetos dentro delas.

## Paginação sob Demanda:

Reservar uma região virtual permite ao processo usá-la, mas suas páginas podem ganhar quadros físicos só quando forem acessadas. É a **paginação sob demanda**. Imagine que o editor associou um arquivo grande a uma região de memória. Ao consultar o primeiro parágrafo, ele pode provocar a leitura apenas das páginas necessárias para aquele trecho.

### Falta de Página:

1. O processo tenta ler um endereço. A tradução indica que a página está ausente da RAM. A CPU interrompe essa tentativa e entrega o controle ao núcleo. Ocorreu uma **falta de página** (*page fault*).
2. O núcleo consulta o mapa do processo. Se a região for válida e a leitura permitida, determina como obter seu conteúdo. Pode preparar uma página zerada, buscar um trecho de arquivo ou recuperar dados da **área de troca** (*swap*), usada para guardar temporariamente páginas retiradas da RAM. Um acesso inválido pode resultar em erro para o processo.
3. O núcleo obtém um quadro. Se precisar retirar outra página, considera o que acontecerá com seus dados. Uma página limpa que tem cópia em arquivo pode ser descartada. Alterações que precisam sobreviver à retirada devem ser preservadas.
4. Com o conteúdo pronto, o núcleo atualiza o mapeamento e a instrução pode ser repetida. Se a tarefa teve de esperar pelo armazenamento, a CPU pôde executar outra nesse intervalo.

![Fluxo da paginação em disco](images/screenshot041.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 209.*

**Quanto custa uma falta?** Suponha um acesso normal de 60 ns e uma leitura do armazenamento que acrescente 6 ms. Se um em cada 100 mil acessos exigir essa leitura, o custo extra médio será `6.000.000 ns / 100.000 = 60 ns` por acesso. A média sobe de **60 para 120 ns**. A conta considera apenas a leitura extra. Se for preciso gravar uma vítima modificada, esse custo também entra na média.

### Substituição de Páginas:

Quando é preciso liberar um quadro, a página escolhida para sair é a **vítima**. Para comparar escolhas, usamos uma **cadeia de referências**, isto é, a sequência das páginas acessadas. No exemplo abaixo há três quadros inicialmente vazios. Cada célula mostra o conteúdo deles após o acesso, sempre na mesma ordem física. A letra **F** indica uma falta, inclusive durante o preenchimento inicial.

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

A primeira escolha ocorre na chegada de `4`. O **FIFO** retira `1`, a primeira página que entrou. O acesso recente a `1` preservou sua posição na fila de entrada. O **LRU** (*Least Recently Used*) retira `2`: olhando para trás, ela é a página há mais tempo sem acesso. O **ótimo** retira `3`: olhando para a frente, ela é a última das três a ser usada novamente. Conhecer os acessos futuros só é possível nessa simulação, por isso o ótimo serve de referência. Outra política simples é sortear a vítima entre as páginas elegíveis.

Manter a ordem exata do LRU custa trabalho a cada acesso. Algumas **aproximações** usam os bits registrados nas entradas das páginas:

- **Segunda chance ou relógio.** Um ponteiro percorre as candidatas em círculo. Ao encontrar o bit de referência em `1`, limpa o bit e avança. A primeira candidata encontrada com `0` pode sair. A busca seguinte recomeça após a vítima.
- **NRU** (*Not Recently Used*). Usa o par `(referenciada, modificada)`. Procura uma vítima na primeira classe disponível nesta ordem: `(0,0)`, `(0,1)`, `(1,0)`, `(1,1)`. O bit de referência é limpo periodicamente para voltar a indicar uso recente.
- **Envelhecimento.** A cada intervalo, desloca o histórico de bits uma posição para a direita e insere à esquerda o bit de referência daquele intervalo. Em quatro bits, `1000` registra acesso mais recente que `0001`. O menor valor é candidato a sair.

> Com FIFO, algumas cadeias apresentam mais faltas quando se aumenta o número de quadros. Esse resultado é conhecido como **anomalia de Belady**.

## Compartilhamento e Cópia:

Duas páginas virtuais, até com números diferentes em processos diferentes, podem apontar para o **mesmo quadro físico**. Assim, várias instâncias do editor podem executar as instruções de uma biblioteca mantendo uma única cópia desse código na RAM. Com uma região compartilhada que permite escrita, os processos também podem trocar dados. Se ambos alteram o mesmo conteúdo, precisam coordenar os acessos, como em qualquer comunicação por memória compartilhada.

**Cópia na escrita** (*copy-on-write*, COW) permite iniciar com dados iguais e fazer uma cópia privada só quando alguém precisar alterá-los. Em um sistema que usa essa técnica ao criar um filho com `fork()`, acompanhe uma página que guarda o valor `8`:

1. Pai e filho têm espaços virtuais próprios. As duas entradas apontam para o quadro A, que contém `8`, e o núcleo protege a página contra escrita direta.
2. O filho tenta gravar `9`. A proteção provoca uma exceção. O núcleo reconhece que a região admite escrita privada e que o quadro ainda é compartilhado.
3. O núcleo copia A para um quadro B, ajusta a entrada do filho e permite repetir a escrita. O filho passa a ler `9` em B. O pai continua lendo `8` em A.

![Páginas inicialmente compartilhadas entre processos e separação do quadro após uma escrita](images/screenshot042.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 230.*

**Arquivos mapeados** associam posições de um arquivo a endereços virtuais. Depois de mapear um arquivo, o programa pode acessar seus bytes como acessaria um vetor. O SO pode trazer as páginas conforme o uso. Com um mapeamento **compartilhado**, alterações podem ser vistas por outros processos que mapeiam o mesmo trecho e chegar ao arquivo. Com um mapeamento **privado**, o processo pode modificar sua própria cópia sem alterar o arquivo original. Ver a alteração na RAM e tê-la gravada no armazenamento são momentos distintos.

## Localidade e Desempenho:

Dois programas podem ler os mesmos bytes e gastar tempos diferentes por causa da ordem das leituras. Em C, uma matriz é armazenada **por linhas**. Imagine uma matriz de 4096 linhas, com 4096 elementos de um byte por linha, começando no início de uma página de 4 KiB. Assim, cada linha ocupa exatamente uma página.

| Percurso | Primeiros acessos | O que acontece |
| --- | --- | --- |
| Por linhas | `m[0][0]`, `m[0][1]`, `m[0][2]` | Avança um byte por vez. Uma tradução serve para toda a linha. Os dados vizinhos trazidos para a *cache* tendem a ser usados logo. |
| Por colunas | `m[0][0]`, `m[1][0]`, `m[2][0]` | Salta 4096 bytes por vez. Acessa 4096 páginas distintas antes de voltar à primeira linha para ler `m[0][1]`. |

Usar posições próximas é aproveitar a **localidade espacial**. Reutilizar em pouco tempo o mesmo dado é aproveitar a **localidade temporal**, como ao consultar a mesma tabela pequena a cada iteração. Para essa matriz, colocar o índice da coluna no laço mais interno favorece o percurso por linhas. Mesmo quando a matriz inteira cabe na RAM, a ordem importa para a *cache* e a TLB.

O **conjunto de trabalho** é o conjunto de páginas distintas que o processo usou em uma janela recente. Na sequência `1, 2, 1, 3, 4`, considere janelas de três acessos. Na janela `1, 2, 1`, o conjunto é `{1, 2}`. Na seguinte, `2, 1, 3`, passa a `{1, 2, 3}`. A partir daqui, manter só dois quadros já exige uma escolha se as três páginas voltarem a ser usadas.

Se os processos ativos precisarem repetidamente de mais páginas do que cabem na RAM, o sistema pode gastar boa parte do tempo retirando e trazendo de volta páginas ainda necessárias. Esse fenômeno é o ***thrashing***. Do lado do programa, processar uma parte dos dados por vez pode reduzir o conjunto de trabalho. Do lado do SO, reduzir a quantidade de tarefas que disputam memória ao mesmo tempo pode permitir que as restantes voltem a progredir.

# 5. Entrada e Saída

## Dispositivos e Controladores:

Quando você pressiona uma tecla, o editor precisa receber a informação de qual tecla foi pressionada. A **entrada e saída (E/S ou I/O)** reúne as operações pelas quais o computador troca dados com dispositivos. O teclado fornece entrada, a tela produz saída e uma unidade de armazenamento faz as duas coisas.

No caminho da tecla até o editor, o **dispositivo** detecta a ação física. O **controlador** disponibiliza a informação para o restante do computador e pode guardá-la temporariamente em um ***buffer***, uma área de espera para dados. O **barramento**, como o USB, faz parte da ligação por onde passam comandos e dados. Do lado do sistema operacional, um programa chamado ***driver*** conhece a interface do controlador e sabe como obter o evento. A tecla pode, assim, chegar ao editor mesmo que ele não conheça o modelo do teclado.

## Interfaces e *Drivers*:

Uma aplicação pode pedir a leitura de um arquivo com `read()`, informando de qual arquivo quer ler, onde receber os dados e quantos bytes deseja. O **sistema de arquivos** descobre a que parte do arquivo o pedido corresponde. Se for preciso consultar o dispositivo, o núcleo encaminha o pedido ao *driver*, que prepara os comandos que o controlador entende. Ao final, a aplicação recebe a quantidade de bytes lidos ou uma indicação de erro. A mesma chamada pode retornar menos bytes que o solicitado.

![Camadas de I/O](images/screenshot045.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 249.*

A interface oferecida à aplicação depende das operações que fazem sentido para cada **classe de dispositivo**:

| Classe | Forma de acesso | Exemplo |
| --- | --- | --- |
| Caracteres | Consumir ou produzir um fluxo de bytes. | Ler a próxima entrada de um terminal. |
| Blocos | Ler ou escrever unidades em posições identificáveis. | Voltar ao mesmo bloco de um SSD e relê-lo. |
| Rede | Enviar e receber unidades de dados pela interface de rede. | Receber um quadro Ethernet. |
| Gráficos | Enviar comandos de desenho e manipular áreas que contêm imagens. | Pedir à GPU que renderize uma imagem. |

Do lado do hardware, uma interface simples oferece **registradores de controle, estado e dados**. Imagine uma leitura de um sensor. O *driver* escreve o comando “iniciar medição” no registrador de controle, consulta no de estado se a medição terminou e lê o resultado no de dados. São três operações distintas sobre o mesmo controlador.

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

Descobrir que há dados disponíveis resolve a questão do aviso. Ainda é preciso mover os bytes. Na **E/S programada**, a CPU executa as instruções que fazem a transferência. Em um dispositivo simples, ela lê um valor do registrador de dados e o grava no *buffer* de destino. Para muitos bytes, precisa intermediar o percurso várias vezes.

Com **acesso direto à memória** (DMA, *Direct Memory Access*), o controlador do dispositivo ou um controlador de DMA pode transferir os dados entre o dispositivo e a RAM. Em uma leitura do armazenamento, o percurso é o seguinte.

1. O *driver* prepara um *buffer* e informa ao controlador onde gravar, quantos bytes transferir e em qual direção. O endereço fornecido precisa ser utilizável pelo dispositivo. O ponteiro virtual da aplicação, sozinho, não identifica esse destino para o controlador.
2. O controlador escreve os dados na região de RAM preparada para a operação. Essa região precisa permanecer disponível até o fim da transferência. A CPU fica livre para executar outras instruções.
3. O controlador registra a conclusão. O *driver* descobre o resultado por interrupção ou consulta de estado e verifica se a transferência terminou com sucesso.

![Funcionamento do acesso direto à memória.](images/screenshot047.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 257.*

Assim, “**DMA com interrupção**” descreve duas partes do mesmo pedido: o DMA movimenta os bytes, e a interrupção avisa que há um evento a verificar.

## Desempenho de Entrada e Saída:

Considere uma leitura bloqueante de 4 KiB de um arquivo regular. Antes de pedir dados ao SSD, o núcleo pode consultar sua ***cache* de arquivos**, uma área de RAM que conserva conteúdo de arquivos em uso. É diferente da pequena *cache* interna do processador vista em 4.1. Quando o trecho já está nessa área de RAM, o núcleo pode copiar os bytes para o *buffer* da aplicação e concluir a chamada.

Se o trecho precisar vir do SSD, acompanhe o mesmo pedido em um sistema que usa DMA e interrupções:

1. **Pedido.** O núcleo identifica o trecho do arquivo, e o *driver* prepara espaço na RAM e envia um comando ao controlador.
2. **Espera e transferência.** A tarefa que chamou `read()` pode ficar bloqueada. O controlador transfere os dados para a RAM por DMA enquanto a CPU pode executar outra tarefa.
3. **Conclusão.** Uma interrupção avisa o núcleo. O *driver* verifica o resultado e a tarefa que aguardava pode voltar à fila de prontas.
4. **Retorno.** Quando a tarefa retoma a execução, o núcleo pode concluir a cópia para o *buffer* da aplicação e retornar a quantidade lida.

O tamanho e a ordem dos pedidos mudam o custo. Ler **4 KiB de uma vez** ou fazer **4096 chamadas de um byte** entrega o mesmo volume, mas o segundo caso repete milhares de vezes o custo de entrar e sair do núcleo. Se os dados já estiverem na cache de arquivos, essas chamadas podem ser atendidas sem novas leituras físicas. Por isso, ao investigar uma leitura lenta, vale distinguir três medidas: **quantas chamadas o programa fez, quantos bytes movimentou e quantas vezes precisou esperar pelo dispositivo**.

---
