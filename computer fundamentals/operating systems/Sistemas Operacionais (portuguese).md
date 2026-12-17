```
 _____  _       _                                 
/  ___|(_)     | |                                
\ `--.  _  ___ | |_   ___  _ __ ___    __ _  ___  
 `--. \| |/ __|| __| / _ \| '_ ` _ \  / _` |/ __| 
/\__/ /| |\__ \| |_ |  __/| | | | | || (_| |\__ \ 
\____/ |_||___/ \__| \___||_| |_| |_| \__,_||___/  
 _____                                  _                       _      
|  _  |                                (_)                     (_)
| | | | _ __    ___  _ __   __ _   ___  _   ___   _ __    __ _  _  ___ 
| | | || '_ \  / _ \| '__| / _` | / __|| | / _ \ | '_ \  / _` || |/ __|
\ \_/ /| |_) ||  __/| |   | (_| || (__ | || (_) || | | || (_| || |\__ \
 \___/ | .__/  \___||_|    \__,_| \___||_| \___/ |_| |_| \__,_||_||___/
       | |                                                             
       |_|                                                             
```

**Autor: Kayky Moreira Praxedes**

---

# Sumário

- [0. Conceitos Básicos](#0-conceitos-basicos)
- [1. Arquitetura](#1-arquitetura)
- [2. Tarefas](#2-tarefas)
- [3. Comunicação](#3-comunicacao)
- [4. Memória](#4-memoria)
- [5. Entrada e Saída](#5-entrada-e-saida)
- [6. Arquivos](#6-arquivos)
- [7. Segurança](#7-seguranca)
- [Fontes](#fontes)

---
<a name="0-conceitos-basicos"></a>
# 0. Conceitos Básicos

## O que é um Sistema Operacional:

Pode ser definido como uma camada de *software* que opera entre o *hardware* e os programas. Entre suas funções estão:

- **Abstração:** Fornece interfaces comuns para acessar recursos complexos. Uma aplicação pode ler um arquivo, por exemplo, sem conhecer os detalhes do dispositivo que o armazena.
- **Gerência:** Gerencia o uso do processador pelos programas (tempo de uso e prioridade), a alocação de memória, os dispositivos e a proteção dos recursos.

## Tipos de Sistemas Operacionais:

- **Em lote (*batch*):** Processa conjuntos de tarefas com pouca ou nenhuma interação do usuário durante a execução, como um lote de transações.
- **De rede:** Permite acessar recursos de outros computadores, como arquivos e impressoras, mantendo a identificação das máquinas envolvidas.
- **Distribuído:** Coordena recursos de diferentes computadores e procura apresentá-los de forma transparente, como se pertencessem a um único sistema.
- **Multiusuário:** Atende diferentes usuários, controlando o acesso e o compartilhamento dos recursos entre eles.
- **Servidor:** Prioriza o atendimento de solicitações, a disponibilidade e a gerência de grandes volumes de recursos.
- ***Desktop*:** Prioriza a interatividade e o uso de aplicações pessoais, normalmente com interface gráfica.
- **Móvel:** Gerencia energia, conectividade e sensores.
- **Embarcado:** Atende a uma finalidade específica dentro de um equipamento, frequentemente com restrições de memória, processamento e energia.
- **Tempo real:** Busca garantir o cumprimento de prazos. Em sistemas *hard real-time*, perder um prazo pode comprometer o funcionamento; em sistemas *soft real-time*, atrasos ocasionais podem ser tolerados, com perda de qualidade.

> SOs modernos não se limitam apenas a uma dessas configurações, pois combinam várias delas. Tempo real também não significa simplesmente “mais rápido”: o importante é responder dentro do prazo necessário.

## Estrutura de um Sistema Operacional:

- **Núcleo (*kernel*):** Responsável pela gerência dos recursos do *hardware*, além de fornecer abstrações e serviços às aplicações.
- **Inicialização (*boot*):** Prepara a máquina e carrega o núcleo na memória, com a participação do *firmware*, do carregador de inicialização e do próprio núcleo.
- ***Drivers*:** Módulos de código que permitem acessar e controlar dispositivos físicos, como placas de vídeo, interfaces de rede e unidades de armazenamento.
- **Utilitários:** Ferramentas complementares, como formatação de disco, *shell* (interpretador de comandos) e interface com o usuário.

![Estrutura de um SO](images/screenshot001.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 14.*

### Políticas e Mecanismos:

A **política** define o que deve ser feito; o **mecanismo**, como realizar a decisão. No escalonamento, por exemplo, a política escolhe quem recebe a CPU, enquanto o mecanismo salva o estado da tarefa atual e restaura o da próxima. A separação permite mudar a política sem reconstruir todo o mecanismo.

### Endereços de Dispositivos:

Os dispositivos possuem registradores de controle e dados, utilizados pelo processador para consultar informações e enviar comandos. O *driver* conhece sua organização e os acessa por **I/O mapeada em memória** (MMIO - *Memory-Mapped I/O*) ou por instruções e endereços específicos de entrada e saída (I/O), conforme a arquitetura.

## Desvios:

O processador pode desviar a execução para tratar eventos, classificados neste resumo como:

- **Interrupção:** Sinaliza um evento externo à instrução em execução, como a chegada de um pacote de rede ou o disparo de um temporizador.
- **Exceção:** Sinaliza um evento ocorrido durante a execução de uma instrução, como divisão por zero, instrução inválida (*opcode* inexistente) ou tentativa de acessar uma página de memória ainda não disponível.
- ***Trap*:** Solicita um desvio de forma intencional pelo *software*, como na entrada controlada em um serviço do núcleo.

> A nomenclatura depende da arquitetura e da fonte consultada. Em algumas, *trap* é um termo mais geral ou uma categoria de exceção.

![Exemplo de Interrupção](images/screenshot002.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 18.*

1. Durante a execução de um processo, a placa *Ethernet* recebe um pacote e envia uma requisição de interrupção (IRQ) ao processador.
2. A execução é desviada para a rotina que providencia o tratamento dos dados recebidos.
3. Ao final, o processo pode ser retomado ou outra tarefa pode receber a CPU, se houver reescalonamento.

## Níveis de Privilégio:

A organização depende da arquitetura, mas os SOs modernos normalmente utilizam dois níveis conceituais:

- **Menor privilégio:** Reservado às aplicações (*user mode*), que possuem acesso limitado às operações e aos recursos protegidos.
- **Maior privilégio:** Reservado ao núcleo (*kernel mode*), que pode executar operações restritas e gerenciar os recursos do sistema.

## Chamadas de Sistema (*Syscalls*):

As **chamadas de sistema** permitem às aplicações solicitar serviços como ler arquivos, trocar dados pela rede e criar processos. O controle passa por uma entrada definida para executar código privilegiado do núcleo, que verifica a solicitação, realiza o serviço e devolve o resultado. Isso permite utilizar recursos protegidos sem dar à aplicação acesso irrestrito a eles.

![Exemplo de *Syscall*](images/screenshot003.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 23.*

> Entrar no núcleo não significa necessariamente trocar de tarefa. Da mesma forma, uma interrupção pode ser atendida e retornar à tarefa original, sem que outra receba o processador.

---

# 1. Arquitetura

## Divisão do Núcleo:

### Sistemas Monolíticos:

Os principais serviços executam dentro do núcleo, em modo privilegiado (gerência de processos, memória, arquivos, rede e *drivers*). A comunicação direta favorece o **desempenho**, mas as dependências aumentam a **complexidade**, e uma falha pode comprometer todo o sistema. 

> Monolítico não significa necessariamente um único bloco indivisível: o núcleo pode ser organizado em módulos, inclusive carregados conforme a necessidade.

### Sistemas Micronúcleo:

Mantêm no núcleo mecanismos essenciais de proteção, execução e comunicação, enquanto serviços como sistemas de arquivos e alguns *drivers* podem executar em processos separados. Isso favorece a **modularidade e o isolamento de falhas**, mas exige comunicação entre componentes, cujo custo depende da implementação.

### Sistemas em Camadas:

Subdividem responsabilidades em camadas: as inferiores lidam com o *hardware*, as intermediárias fornecem gerência e abstrações, e as superiores oferecem serviços às aplicações. A organização facilita a manutenção, mas a passagem por muitas camadas pode acrescentar custo à execução.

### Sistemas Híbridos:

Misturam características dos modelos anteriores. Podem agrupar rotinas muito interligadas para preservar a eficiência e manter interfaces e módulos que facilitem a organização e a manutenção.

## Virtualização:

### Máquinas Virtuais:

Fornecem um ambiente de execução construído por *software*, frequentemente com apoio do *hardware*. A **máquina virtual de aplicação**, como a JVM do Java, executa código em um ambiente próprio; a **de sistema** permite executar um SO inteiro. Neste segundo caso, participam:

- **Hospedeiro (*host*):** A máquina que fornece os recursos reais de *hardware*.
- **Hipervisor:** A camada que cria e gerencia as máquinas virtuais, controlando o acesso aos recursos do hospedeiro.
- **Convidado (*guest*):** O sistema operacional executado dentro da máquina virtual.

O **hipervisor nativo (tipo 1)** executa diretamente sobre o *hardware*, como Xen e VMware ESXi. O **hipervisor hospedado (tipo 2)** executa sobre um sistema operacional hospedeiro, como VirtualBox e VMware Workstation.

![Hipervisor Nativo e Hospedado](images/screenshot004.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 33.*

### *Containers*:

Consistem em uma forma de isolar ambientes de execução em nível de sistema operacional. Cada *container* reúne aplicações e suas dependências, mas **compartilha o núcleo** com os demais ambientes do mesmo hospedeiro.

- **Isolamento e recursos:** O sistema restringe a visão e o acesso aos recursos de cada ambiente. A comunicação e os limites de memória e CPU são configuráveis; esses limites não são necessariamente aplicados por padrão.
- **Vantagem em relação às máquinas virtuais:** Não é necessário carregar um núcleo separado para cada instância, reduzindo o consumo de recursos e o tempo de inicialização.
- **Limitação:** Depende do núcleo compartilhado: incluir arquivos de outra distribuição não permite, por si só, executar um núcleo diferente.

## Tipos Avançados de Sistemas Operacionais:

### Exonúcleo:

Dá às aplicações maior controle dos recursos, mantendo no núcleo a **proteção e o compartilhamento seguro**. Bibliotecas das aplicações podem implementar políticas de memória, armazenamento e comunicação, permitindo maior especialização, mas assumindo mais responsabilidade pela gerência.

### *Unikernel*:

Reúne a aplicação e os componentes de sistema necessários em uma imagem especializada. Normalmente utiliza um único espaço de endereçamento, sem processos isolados como em um SO tradicional, e pode executar sobre um hipervisor ou diretamente no *hardware*.

- **Vantagens:** Pode apresentar baixo consumo de memória, inicialização rápida e menor superfície de ataque, por dispensar serviços e utilitários desnecessários.
- **Limitações:** A especialização reduz a flexibilidade e pode dificultar a depuração. Ter menos componentes não elimina falhas, e a ausência de isolamento interno pode ampliar o impacto de um erro.

![Sistema *Unikernel*](images/screenshot005.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 36.*

---

# 2. Tarefas

## Programa e Tarefa:

Um **programa** é uma sequência de instruções armazenada, sem uma execução em andamento. Uma **tarefa** é uma atividade em execução, com estado próprio: ela pode ser interrompida e depois continuar do ponto em que parou.

## Formas de Execução das Tarefas:

### Sistema Monotarefa:

Executa uma tarefa de cada vez, até sua conclusão. Enquanto ela espera uma operação de I/O, o processador pode permanecer ocioso.

### Sistema Multitarefa:

Mantém várias tarefas em andamento, alternando o uso da CPU. Se uma fica bloqueada esperando I/O, outra pode executar. Na **multitarefa cooperativa**, a tarefa atual precisa ceder, bloquear ou terminar; um laço infinito pode impedir a alternância. Na **preemptiva**, o sistema pode retirar a CPU da tarefa mesmo sem sua cooperação.

> A espera comum por acesso à RAM não implica troca de tarefa; o exemplo considera uma espera bloqueante, como I/O.

### Tempo Compartilhado (*Time Sharing*):

Distribui tempo de CPU para manter o sistema responsivo. Cada tarefa recebe uma **fatia de tempo** (*quantum*), após a qual pode sofrer preempção. Fatias pequenas favorecem a alternância, mas aumentam o custo das trocas de contexto; fatias grandes reduzem esse custo, mas prolongam a espera das outras tarefas. Prioridades também podem influenciar a distribuição.

### Concorrência e Paralelismo:

**Concorrência** significa que várias tarefas progridem ao longo do mesmo intervalo, mesmo que executem de forma intercalada em uma única CPU. **Paralelismo** significa que elas executam efetivamente ao mesmo tempo, utilizando mais de uma unidade de processamento.

> Um cozinheiro alternando entre dois pratos trabalha de forma concorrente; dois cozinheiros preparando os pratos ao mesmo tempo trabalham em paralelo. A intercalação já permite conflitos de acesso compartilhado, mesmo com uma única CPU.

## Estados de uma Tarefa:

- **Pronta:** Possui tudo o que precisa para executar e está apenas esperando receber tempo de processador.
- **Executando:** Está utilizando efetivamente o processador naquele momento.
- **Bloqueada:** Não pode continuar enquanto espera algum evento ou recurso, como a chegada de dados da rede, leitura do disco ou entrada do usuário.
- **Finalizada:** Terminou sua execução e não precisa mais utilizar o processador.

Uma tarefa passa de pronta para executando ao receber a CPU. Se precisar esperar I/O, fica bloqueada e volta a pronta quando a operação termina.

![Diagrama de Estados de uma Tarefa](images/screenshot006.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 45.*

## Gestão de Tarefas:

### Contexto de Execução:

Reúne as informações necessárias para interromper e retomar uma tarefa do ponto em que parou, incluindo o contador de programa (*Program Counter*, PC), o ponteiro da pilha (*Stack Pointer*, SP) e os demais registradores da CPU.

> Memória, arquivos abertos e conexões também pertencem ao estado geral do processo, mas permanecem armazenados: **não são copiados a cada troca de contexto**.

### TCB (*Task Control Block*):

É a estrutura que registra o identificador, estado, prioridade, contexto salvo e referências aos recursos da tarefa, permitindo acompanhá-la e retomá-la. Normalmente, é implementada com estruturas de dados, como uma `struct` em C.

### Troca de Contexto:

Alterna a CPU entre tarefas, seguindo estas etapas:

1. Salva o contexto da tarefa atualmente em execução (no seu respectivo TCB).
2. Escolhe a próxima tarefa a ser executada.
3. Restaura o contexto da próxima tarefa quando ela assumir o processador.

- **Despachante (*Dispatcher*):** Realiza efetivamente a troca de contexto em baixo nível.
- **Escalonador (*Scheduler*):** Avalia as tarefas prontas e define a ordem de execução.

## Processos:

Um processo é um conjunto organizado de recursos utilizado para executar um programa, contendo um ou mais fluxos de execução (*threads*).

- **Componentes:** Contém áreas de memória (código, dados, pilha etc.), descritores de recursos (arquivos, *sockets* etc.) e uma ou mais tarefas em execução.
- **Isolamento:** Processos normalmente possuem **espaços de endereçamento separados**, protegidos pela unidade de gerência de memória (MMU) e pelo SO. Já os níveis de privilégio separam principalmente aplicações comuns e núcleo.

A criação depende do SO. Na família Unix, novos processos podem ser criados a partir de outros, formando uma hierarquia:

- **Duplicação (`fork()`):** Cria um processo filho (*child*) semelhante ao pai (*parent*). Ambos possuem identificadores distintos e seguem executando independentemente.
- **Substituição da imagem (família `exec`):** Troca o programa executado dentro do processo, mantendo seu identificador. É comum usar `fork()` e, no filho, uma função `exec` para carregar outro programa.
- **Acompanhamento:** O pai pode aguardar e recolher informações sobre a finalização dos filhos com `wait()` e `waitpid()`.

![Implementação de fork()](images/screenshot007.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 56.*

## *Threads*:

Uma *thread* é um fluxo de execução dentro de um processo; também existem *threads* do núcleo. Um editor pode utilizar uma para responder ao usuário enquanto outra realiza processamento. A organização dos recursos é:

| Elemento | Organização no Processo |
| --- | --- |
| Código, dados globais e memória dinâmica | Compartilhados pelas *threads*. |
| Arquivos e outros recursos do processo | Compartilhados pelas *threads*. |
| Registradores, ponto de execução e pilha | Próprios de cada *thread*. |

> A pilha própria não é protegida das demais *threads*: elas compartilham o espaço de endereçamento e precisam coordenar acessos para evitar corrupção de dados.

### Modelos de Implementação de *Threads*:

Descrevem o mapeamento das *threads* de usuário nas reconhecidas pelo núcleo, cuja quantidade não corresponde diretamente à de núcleos físicos:

- **N:1:** Várias *threads* de usuário compartilham uma *thread* do núcleo. A criação e a alternância podem ter baixo custo, mas não há paralelismo entre elas em várias CPUs. No modelo clássico, bloquear a única *thread* do núcleo impede o progresso das demais.

- **1:1:** Cada *thread* de usuário corresponde a uma do núcleo, permitindo escalonamento independente e paralelismo com CPUs disponíveis. Em contrapartida, cada uma exige recursos do SO, encarecendo sua criação em grande quantidade.

- **N:M:** Distribui várias *threads* de usuário entre várias do núcleo. Combina flexibilidade e paralelismo, mas exige coordenação entre os níveis, aumentando a complexidade.

## Escalonamento de Tarefas:

Define a ordem de execução das tarefas prontas conforme os objetivos do sistema. A política pode favorecer diferentes perfis: tarefas **limitadas por CPU (*CPU-bound*)** passam mais tempo processando; tarefas **limitadas por I/O (*I/O-bound*)** alternam processamento e esperas por dispositivos ou dados.

### Critérios de Escalonamento:

- **Tempo de vida (ou *Turnaround*):** Tempo entre a criação de uma tarefa e o seu encerramento.
- **Tempo de espera:** Tempo acumulado na fila de tarefas prontas; não inclui o período bloqueado aguardando I/O.
- **Tempo de resposta:** Tempo entre uma solicitação e o início de sua resposta. Em exercícios de escalonamento, costuma ser medido entre a chegada da tarefa e sua primeira execução.
- **Justiça:** Distribuição adequada do uso do processador entre as tarefas, conforme a política do sistema; não significa necessariamente conceder tempos iguais.

### Algoritmos de Escalonamento:

Os exemplos a seguir utilizam a mesma tabela de tarefas e hipóteses simplificadas para permitir a comparação:

| Tarefa | `t1` | `t2` | `t3` | `t4` | `t5` |
| --- | --- | --- | --- | --- | --- |
| Ingresso | 0 | 0 | 1 | 3 | 5 |
| Duração | 5 | 2 | 4 | 1 | 2 |
| Prioridade | 2 | 3 | 1 | 4 | 5 |

> O **critério de desempate** entre tarefas de mesma prioridade e com início no mesmo ciclo é o número da tarefa em ordem crescente.

- **FCFS (*First-Come, First-Served*):** Atende as tarefas pela ordem de chegada à fila de prontas, sem preempção. Uma tarefa longa pode fazer várias tarefas curtas esperarem atrás dela.

![Escalonamento FCFS](images/screenshot008.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 73.*

- **Revezamento (*Round Robin*):** Utiliza preempção por tempo. Quando esgota seu *quantum*, a tarefa que ainda pode continuar volta ao final da fila de prontas. Se bloquear ou terminar antes disso, libera a CPU antecipadamente.

![Escalonamento *Round Robin*](images/screenshot009.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 74.*

- **SJF (*Shortest Job First*):** Escolhe a tarefa pronta com o menor próximo trecho de processamento na CPU, sem preempção. Em exercícios em que cada tarefa possui apenas um trecho, esse valor corresponde ao seu tempo total de execução.

![Escalonamento SJF](images/screenshot010.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 76.*

- **SRTF (*Shortest Remaining Time First*):** É a versão preemptiva do SJF. Executa a tarefa com o menor tempo restante no trecho de CPU considerado e pode interromper a tarefa atual se outra com tempo restante menor entrar na fila de prontas.

![Escalonamento SRTF](images/screenshot011.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 77.*

> Na prática, a duração dos próximos trechos de CPU geralmente não é conhecida. Políticas baseadas nessa duração precisam trabalhar com **estimativas**, como as obtidas pelo histórico de execução. SJF e SRTF também podem provocar inanição de tarefas longas se tarefas curtas continuarem chegando.

- **PRIOc (Prioridade Cooperativa):** Escolhe a tarefa pronta de maior prioridade. A tarefa atual não sofre preempção por essa política: continua até terminar, bloquear ou ceder a CPU. Isso não impede que o processador atenda interrupções de dispositivos.

![Escalonamento PRIOc](images/screenshot012.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 78.*

- **PRIOp (Prioridade Preemptiva):** É parecido com o modelo cooperativo, mas utiliza preempção. Se uma tarefa de maior prioridade entrar na fila de prontas, **a execução atual será pausada** para que a nova tarefa seja executada.

![Escalonamento PRIOp](images/screenshot013.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 78.*

- **PRIOd (Prioridade Dinâmica):** Altera prioridades ao longo do tempo. O **envelhecimento (*aging*)** aumenta a prioridade de quem espera, reduzindo o risco de inanição (*starvation*). As regras de aumento e retorno à prioridade base dependem da política, que deve permitir o progresso das tarefas preteridas.

![Escalonamento PRIOd](images/screenshot014.png)<br>
*Fonte: **Adaptado** de MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 80.*

**Comparação entre os algoritmos:**

| Algoritmo de Escalonamento | **FCFS** | **RR** | **SJF** | **SRTF** | **PRIOc** | **PRIOp** | **PRIOd** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tempo médio de execução ($T_t$) | 8.0 | 8.4 | 5.8 | 5.4 | 6.6 | 5.6 | 5.8 |
| Tempo médio de espera ($T_w$) | 5.2 | 5.6 | 3.0 | 2.6 | 3.8 | 2.8 | 3.0 |
| Número de trocas de contexto | 4 | 7 | 4 | 5 | 4 | 6 | 6 |
| Tempo total de processamento | 14 | 14 | 14 | 14 | 14 | 14 | 14 |

### Inversão de Prioridade:

Ocorre quando uma tarefa de alta prioridade precisa esperar por um recurso utilizado por uma tarefa de baixa prioridade. Se tarefas de prioridade intermediária atrasarem a tarefa de baixa prioridade, elas também atrasarão indiretamente a tarefa mais prioritária, mesmo sem compartilhar o recurso com ela.

![Inversão de prioridade](images/screenshot015.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 88.*

### Protocolo de Herança de Prioridade:

A tarefa que possui o recurso pode **herdar temporariamente a prioridade** da tarefa bloqueada. Assim, tarefas intermediárias deixam de interrompê-la até que libere o recurso e perca a prioridade herdada:

![Protocolo de Herança de Prioridade](images/screenshot016.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 88.*

1. **Tarefa Baixa** inicia a execução e adquire o recurso exclusivo (R).
2. **Tarefa Alta** solicita (R), fica bloqueada e faz com que a **Tarefa Baixa** herde temporariamente sua prioridade.
3. **Tarefa Média** não consegue interromper a **Tarefa Baixa**, permitindo que ela termine o uso do recurso.
4. **Tarefa Baixa** libera (R) e perde a prioridade herdada. Neste exemplo, a **Tarefa Alta** assume a CPU e prossegue.

> A herança reduz o atraso causado por tarefas intermediárias, mas não elimina o tempo necessário para liberar o recurso nem resolve impasses por si só.

---
<a name="3-comunicacao"></a>
# 3. Comunicação

**Comunicação** permite trocar informações; **sincronização** coordena a ordem das operações e o acesso aos recursos. *Threads* de um processo podem usar a memória que já compartilham, enquanto processos separados recorrem a mecanismos como canais de mensagens ou memória compartilhada autorizada pelo SO.

## Tipos de Comunicação:

### Comunicação Direta e Indireta:

Na **direta**, o emissor identifica o receptor; na **indireta**, as tarefas utilizam um canal ou uma caixa de mensagens, sem identificar diretamente quem produzirá ou consumirá cada mensagem. Essa classificação não determina o bloqueio das operações nem dispensa a intermediação do núcleo.

### Características dos Canais:

- **Capacidade:** Nula (sem armazenamento, exigindo encontro entre envio e recepção), limitada (com *buffer* finito) ou ilimitada (simplificação teórica, pois os recursos reais são finitos).
- **Confiabilidade:** Pode garantir entrega, integridade e ordenação. As garantias e falhas possíveis dependem do mecanismo e do protocolo.
- **Número de participantes:** Um emissor e um receptor (1:1) ou múltiplos participantes (M:N). Em filas de trabalho, cada mensagem é consumida por um receptor; em canais de eventos, pode ser distribuída a vários assinantes.

### Sincronismo e Bloqueio:

Na comunicação **síncrona**, as tarefas se coordenam para concluir a troca: sem armazenamento, o envio aguarda uma recepção correspondente. Na **assíncrona**, a mensagem pode ficar armazenada até o receptor consumi-la.

O bloqueio depende da operação: receber pode exigir dados disponíveis; enviar, espaço no *buffer*. Uma operação **não bloqueante** retorna sem aguardar, permitindo tratar a indisponibilidade. Na comunicação **semissíncrona**, a espera tem um prazo (*timeout*), após o qual o programa deve tratar a falha, tentando novamente ou cancelando a solicitação.

## Mecanismos de Comunicação:

### *Pipes*:

Canais unidirecionais de comunicação entre processos, no modelo usual do Unix, com uma extremidade de escrita e outra de leitura. Transportam um **fluxo de *bytes***, sem separar mensagens, e podem ser usados pelo *shell* ou diretamente por programas.

Possuem *buffer* limitado, de tamanho dependente do sistema e da configuração. Em modo bloqueante, ler sem dados aguarda se houver alguma extremidade de escrita aberta; escrever sem espaço pode esperar pelo consumo. Fechadas todas as extremidades de escrita e esgotados os dados, a leitura indica fim de arquivo.

O ***pipe* anônimo** não possui nome no sistema de arquivos. Normalmente é compartilhado entre processos relacionados e desaparece quando suas referências são fechadas. Em `ls | grep "txt"`, o *shell* utiliza um *pipe* para ligar a saída do `ls` à entrada do `grep`.

O ***pipe* nomeado (FIFO)** é criado por `mkfifo` e acessado pelo caminho, conforme as permissões. O nome persiste até ser removido, mas **os dados transmitidos não ficam gravados no disco**.

Após `mkfifo canal`, executar `echo "Olá" > canal` normalmente espera na abertura para escrita. Em outro terminal, `cat < canal` abre a leitura e recebe a mensagem, permitindo concluir a comunicação. O nome `canal` permanece disponível.

> Múltiplos leitores ou escritores exigem coordenação. Cada dado é consumido por um leitor, sem distribuição automática de cópias aos demais.

### Filas de Mensagens (*Message Queues*):

Preservam os limites entre **mensagens**, retiradas uma por recebimento, e permitem múltiplos produtores e consumidores. Nas filas POSIX, a maior prioridade vem primeiro; entre prioridades iguais, vale a ordem de chegada. As operações podem bloquear, retornar imediatamente ou aguardar até um prazo:

- **`mq_open`:** Cria uma fila ou abre uma já existente. Na criação, podem ser definidos atributos como capacidade e tamanho máximo de mensagem.
- **`mq_getattr` / `mq_setattr`:** Consultam os atributos da fila ou ajustam o modo bloqueante/não bloqueante. `mq_setattr` não altera a capacidade nem o tamanho máximo de mensagem.
- **`mq_send` / `mq_receive`:** Enviam e recebem mensagens. Podem esperar se a fila estiver cheia ou vazia, respectivamente, salvo quando configuradas para não bloquear.
- **`mq_timedsend` / `mq_timedreceive`:** Enviam e recebem com prazo máximo de espera. O programa precisa tratar o término do prazo; ele não garante ausência de inanição.
- **`mq_close`:** Fecha o descritor utilizado pelo processo para acessar a fila.
- **`mq_unlink`:** Remove o nome da fila. O objeto é destruído após o fechamento das referências que ainda permanecem abertas.

> Em uma fila de pedidos, vários atendentes registram solicitações e vários trabalhadores retiram uma por vez.

### Memória Compartilhada (*Shared Memory*):

Permite acessar diretamente uma mesma área, reduzindo cópias e chamadas de sistema em trocas frequentes de dados. Um processo cria a área e define as permissões; os autorizados solicitam o mapeamento e passam a ler e escrever nela. Cada processo pode receber um endereço diferente para os mesmos dados.

![Memória Compartilhada](images/screenshot017.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 110.*

> É como dois trabalhadores usando o mesmo quadro de anotações: ambos consultam e alteram o conteúdo, mas precisam combinar quem pode escrever e quando. **Compartilhar a memória não sincroniza seu uso**.

### *Sockets*:

Pontos de comunicação entre processos na mesma máquina ou pela rede. Podem transportar fluxos de *bytes* ou mensagens, com garantias de entrega e ordenação dependentes do tipo. Um cliente pode usar um *socket* para enviar uma solicitação ao servidor e receber sua resposta.

## Coordenação entre Tarefas:

Uma **seção crítica** é um trecho que acessa recursos compartilhados e precisa de proteção contra acessos conflitantes.

Em uma conta com saldo `0`, duas tarefas depositam `50` e `1000`. Se ambas lerem o saldo antes de qualquer atualização, calcularão `50` e `1000`. Uma gravação substituirá a outra, embora o saldo esperado seja `1050`:

**Condição Ideal (Operações Separadas):**

![Depósitos Separados](images/screenshot018.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 110.*

**Concorrência de Operações:**

![Depósitos Simultâneos](images/screenshot019.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 110.*

Quando o resultado depende da ordem ou do momento das operações concorrentes, há uma **condição de corrida** (*race condition*). Ela também ocorre por intercalação em uma única CPU: basta interromper uma tarefa entre ler o saldo e gravar sua atualização.

> O conflito envolve pelo menos uma escrita; leituras de dados inalterados não causam esse problema. A proteção deve cobrir toda a atualização (ler, calcular e gravar).

## Requisitos para a Solução da Seção Crítica:

- **Exclusão mútua:** Somente uma tarefa por vez executa a seção crítica protegida pelo mesmo mecanismo. Seções que utilizam recursos independentes podem executar simultaneamente.
- **Progresso:** Se a seção está livre e há tarefas interessadas, a escolha da próxima não pode ser adiada indefinidamente nem depender de uma tarefa que não queira entrar.
- **Espera limitada:** Deve existir um limite para quantas vezes outras tarefas entram antes de uma tarefa que já solicitou acesso. Isso evita inanição, sem significar necessariamente um prazo fixo em segundos.
- **Independência de velocidades relativas:** A correção não pode depender de uma tarefa ser “rápida o suficiente” em relação à outra. As hipóteses necessárias de execução e acesso à memória devem ser conhecidas.

## Soluções Básicas:

Uma operação **atômica** é indivisível em relação aos acessos concorrentes. Testar uma variável e depois alterá-la são duas ações separadas, salvo quando um mecanismo garante a atomicidade do conjunto.

### Variável de Trava:

Uma variável como `busy` indica se a seção está ocupada. Como o teste e a atribuição são separados, duas tarefas podem observar a área livre antes que qualquer uma registre sua entrada, violando a exclusão mútua:

```c
int busy = 0;         // a seção está inicialmente livre

void enter() {
    while (busy) {}   // espera enquanto a seção estiver ocupada
    busy = 1;         // marca a seção como ocupada
}

void leave() {
    busy = 0;         // libera a seção
}
```

### Alternância de Uso:

Define uma ordem cíclica de entrada (tarefa 0, tarefa 1 etc.), mas prejudica o **progresso**: a tarefa pode esperar por outra que não pretende entrar, mesmo com a seção livre.

```c
int num_tasks = 2;
int turn = 0;                      // inicia pela tarefa 0

void enter(int task) {
    while (turn != task) {}        // espera seu turno
}

void leave(int task) {
    turn = (turn + 1) % num_tasks; // passa para a próxima tarefa
}
```

### Algoritmos de Dekker e Peterson:

São soluções lógicas que combinam a indicação de interesse com uma variável de turno para desempate. A seguir, está a versão de **Peterson para duas tarefas**:

```c
int turn = 0;
int wants[2] = {0, 0};

void enter(int task) {             // task pode valer 0 ou 1
    int other = 1 - task;
    wants[task] = 1;               // registra o interesse em entrar
    turn = other;                  // dá preferência à outra tarefa
    while (wants[other] && turn == other) {}
}

void leave(int task) {
    wants[task] = 0;               // deixa de disputar a seção
}
```

Se apenas uma tarefa quiser entrar, ela não fica esperando a vez da outra. Se ambas quiserem, o turno resolve a disputa. Sob as hipóteses do modelo clássico (leituras e escritas atômicas, respeitando a ordem considerada), o algoritmo garante exclusão mútua, progresso e espera limitada.

> Em programas reais, compiladores e processadores podem reorganizar acessos à memória. Variáveis comuns em C não fornecem as garantias necessárias; é preciso utilizar mecanismos adequados de sincronização. Acrescentar `volatile` não resolve essa necessidade.

### Espera Ocupada e Bloqueio:

A **espera ocupada** (*busy waiting*) verifica continuamente uma condição, consumindo CPU. Bloquear permite executar outra tarefa, mas bloquear e acordar também têm custo; por isso, esperas curtas podem justificar travas como *spinlocks*.

Operações atômicas de *hardware* ajudam a construir travas corretas, mas não eliminam, por si só, a espera ocupada nem garantem justiça.

## Mecanismos de Coordenação:

### *Mutex*:

É uma trava de exclusão mútua (*mutual exclusion*), como uma sala com uma única chave: quem a recebe entra e precisa devolvê-la ao sair. No exemplo bancário, deve proteger toda a sequência de leitura, cálculo e gravação do saldo:

- **Aquisição (`lock`):** Obtém a posse da trava; se ela estiver ocupada, a operação pode bloquear a tarefa.
- **Liberação (`unlock`):** Devolve a trava, permitindo que outra tarefa a adquira. Em regra, a liberação cabe à tarefa que possui o *mutex*.

### Semáforos:

Utilizam um **contador** para representar vagas ou eventos. O semáforo contador controla várias unidades; o binário representa uma unidade disponível e pode fornecer exclusão mútua. No modelo didático a seguir, o semáforo mantém também uma fila de espera e duas operações atômicas:

- ***Down* (Aquisição):** Decrementa o contador em 1. Se o resultado for `contador >= 0`, a tarefa obtém a permissão e continua; se for `contador < 0`, ela é bloqueada e inserida na fila.
- ***Up* (Liberação ou Sinalização):** Incrementa o contador em 1. Se o resultado for `contador <= 0`, uma tarefa da fila é desbloqueada, com a permissão já reservada. Se for `contador > 0`, a permissão fica disponível para uma aquisição futura.

> Nesse modelo, o módulo do contador negativo indica quantas tarefas esperam. Outras implementações mantêm o contador em zero e registram os bloqueados separadamente.

Um estacionamento com duas vagas inicia o contador em `2`. Duas aquisições o levam a `0`; a terceira, a `-1`, bloqueando a tarefa. Liberar uma vaga retorna o contador a `0` e reserva essa vaga para quem esperava.

> Desbloquear não significa executar imediatamente: a tarefa ainda depende do escalonador. A ordem de escolha da fila depende da implementação, não sendo necessariamente a ordem de chegada.

### Variáveis de Condição:

Organizam a espera por uma condição, como a chegada de um item. **A condição é representada pelos dados do programa**, protegidos por um *mutex*. A tarefa adquire a trava, verifica a condição e espera se ainda não puder continuar:

- **`wait` (Espera):** Libera o *mutex* e bloqueia a tarefa de forma atômica; antes de retornar, readquire a trava.
- **`signal` (Sinalização):** Desbloqueia ao menos uma tarefa em espera (POSIX), sem garantir qual será escolhida nem sua execução imediata.
- **`broadcast` (Sinalização a Todas):** Notifica todas as tarefas em espera; elas ainda precisam obter o *mutex* para prosseguir.

```text
lock(mutex)

while buffer_vazio:
    wait(condicao_itens, mutex)
retirar_item()

unlock(mutex)
```

O `while` reavalia a condição: outro consumidor pode retirar o item antes que a tarefa acordada obtenha o *mutex*. Interfaces como POSIX também permitem despertares sem notificação; **acordar não garante poder continuar**.

> A notificação não fica guardada para quem começar a esperar depois. O estado compartilhado, verificado sob o *mutex*, indica se ainda é necessário esperar.

### Monitores:

Reúnem dados e operações protegidas por **exclusão mútua**, podendo oferecer variáveis de condição. Em Java, métodos de instância `synchronized` utilizam o monitor do objeto: tarefas distintas não executam seus métodos sincronizados ao mesmo tempo, mesmo que sejam métodos diferentes.

A organização reduz o controle manual das travas, mas o programador ainda precisa definir o que proteger e como esperar; o monitor não elimina automaticamente corridas ou impasses em todo o programa.

## Casos Práticos de Implementação:

### Produtor/Consumidor (Gestão de *Buffer*):

Coordena tarefas que produzem e consomem dados em velocidades diferentes, utilizando uma área compartilhada de capacidade fixa (*buffer*).

- **Produtor:** Cria e insere itens no *buffer*. Se ele estiver cheio, o produtor precisa esperar que um espaço seja liberado.
- **Consumidor:** Retira e processa itens. Se o *buffer* estiver vazio, o consumidor precisa esperar que um novo item seja produzido.

> Esse modelo aparece em *pipes*, filas de impressão (os programas produzem documentos e a impressora os consome) e *streaming* de mídia (a rede enche o *buffer* e o aplicativo consome os dados para exibição).

### Jantar dos Selvagens (Produção em Lote):

Variação do modelo **produtor/consumidor** com produção em lote (*batch processing*). Um cozinheiro (produtor) abastece uma panela de capacidade fixa (*buffer*), da qual vários selvagens (consumidores) retiram porções.

- **Produtor (cozinheiro):** Prepara um lote até preencher a panela. Depois, espera até que seja necessário reabastecê-la.
- **Consumidores (selvagens):** Retiram porções enquanto houver disponibilidade. Ao encontrar a panela vazia, um consumidor solicita o reabastecimento e espera a chegada das novas porções.

O controle deve impedir retiradas conflitantes e solicitações duplicadas de reabastecimento. 

> Produzir em lote pode reduzir o custo por item, mas o ganho depende da implementação; um consumidor que encontra a panela vazia precisa aguardar o preparo do lote inteiro.

### Leitores/Escritores:

Situações em que uma estrutura de dados compartilhada recebe acessos tanto para consulta (leitura) quanto para modificação (escrita).

- **Leitores:** Apenas consultam a informação. Várias leituras podem ocorrer simultaneamente, desde que não haja uma escrita conflitante em andamento.
- **Escritores:** Modificam a informação. Neste modelo, a escrita exige exclusividade: nenhum outro leitor ou escritor acessa a estrutura enquanto ela estiver sendo alterada.

Favorecer continuamente leitores pode provocar **inanição** (*starvation*) dos escritores; favorecer escritores pode causar o inverso. A política precisa considerar também quem está esperando.

> Em uma implementação bancária baseada nesse modelo, vários terminais poderiam consultar um saldo ao mesmo tempo. Para atualizá-lo, a tarefa escritora precisaria de acesso exclusivo à estrutura protegida, impedindo consultas e alterações conflitantes até terminar.

## Impasses (*Deadlocks*):

Um impasse ocorre quando tarefas ficam presas em dependências: cada uma espera um recurso ou uma ação de outra também bloqueada. Pode envolver travas, dispositivos e comunicação, não apenas dados em memória.

### Jantar dos Filósofos:

Imagine cinco filósofos em uma mesa redonda, com um *hashi* entre cada par de pratos. Eles alternam entre **meditar** e **comer**, mas precisam dos dois *hashis* vizinhos para comer. Se todos pegarem o da direita (azul) antes que alguém consiga os dois:

1. Cada filósofo segura um *hashi* e tenta obter o da esquerda (vermelho).
2. O *hashi* desejado está com o vizinho, que também espera outro *hashi*.
3. Como ninguém devolve o que já possui antes de comer, o ciclo de espera permanece.

![Jantar dos Filósofos](images/screenshot020.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 144.*

Ninguém come ou devolve os *hashis*. Não é necessário sentir fome simultaneamente: basta que as aquisições levem a esse ciclo.

### Condições para Impasses:

No modelo de alocação de recursos, quatro condições precisam estar presentes para que um impasse ocorra:

- **Exclusão mútua:** Pelo menos um dos recursos envolvidos só pode ser utilizado por uma tarefa de cada vez.
- **Posse e espera:** Uma tarefa mantém recursos que já possui enquanto aguarda outros.
- **Não preempção:** Os recursos envolvidos não podem ser retirados à força; sua liberação depende de quem os possui.
- **Espera circular:** Existe um ciclo de dependências, como a tarefa 1 esperando um recurso da tarefa 2, que espera um recurso da tarefa 3, que espera um recurso da tarefa 1.

Em um grafo de alocação com **uma única instância de cada recurso**, um ciclo de espera caracteriza impasse. Com **múltiplas instâncias**, o ciclo não é suficiente para concluir isso: outras instâncias podem permitir que uma tarefa avance e libere recursos.

> A não preempção dos recursos não é a mesma coisa que a preempção da CPU. Retirar uma tarefa do processador não faz com que ela devolva automaticamente as travas que possui.

### Prevenção de Impasses:

Organiza o uso dos recursos para **eliminar pelo menos uma condição necessária**. Apenas dificultar sua ocorrência reduz o risco, mas não garante prevenção.

- **Exclusão mútua:** Substituir a posse exclusiva por compartilhamento ou atendimento centralizado, quando possível. Uma fila de impressão recebe documentos sem que as aplicações mantenham a impressora sob sua posse, embora ela continue fisicamente exclusiva e o serviço ainda precise evitar outros impasses.
- **Posse e espera:** Adquirir todos os recursos em conjunto ou esperar sem possuir nenhum, evitando retenção parcial. Isso pode reservar recursos ociosos. Dividir tarefas reduz a demanda simultânea, mas não elimina a condição por si só.
- **Não preempção:** Retirar ou exigir a liberação de recursos de quem não consegue continuar, permitindo nova tentativa depois. Só é aplicável quando a retirada preserva ou permite recuperar a consistência.
- **Espera circular:** Impor uma **ordem global de aquisição**. Para `R1 < R2 < R3 < R4`, quem possui `R2` pode solicitar `R3` ou `R4`, mas não `R1`. Como as dependências avançam na mesma direção, não formam ciclos.

> Um *timeout* exige tratar a desistência e liberar recursos quando apropriado. Repetir tentativas sem coordenação pode gerar *livelock*, com atividade contínua, mas sem progresso útil.

### Impedimento de Impasses:

Permite a existência das condições necessárias, mas controla a alocação para evitar estados inseguros. Pode ser visto como uma **máquina de estados**: cada estado representa a distribuição dos recursos, e as transições representam aquisições ou liberações.

- **Estado seguro:** Existe uma sequência em que todas as tarefas podem obter os recursos de que ainda poderão precisar, concluir e liberar suas alocações.
- **Estado inseguro:** Não há sequência de conclusão garantida para as demandas máximas consideradas. **Não significa impasse já ocorrido**, mas possibilidade de ele acontecer.

Antes de conceder, o sistema simula a alocação e verifica a segurança do novo estado. Se não houver sequência segura, adia a solicitação; outras requisições seguras podem continuar sendo atendidas.

![Exemplo de Impedimento de Impasses](images/screenshot021.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 156.*

O **Algoritmo do Banqueiro** só “empresta” recursos se puder garantir os compromissos assumidos. Conhecendo as disponibilidades, alocações e demandas máximas, procura uma tarefa cuja necessidade restante possa ser atendida e simula sua conclusão, liberando seus recursos. Repete até concluir todas ou não encontrar mais nenhuma que possa terminar.

Considere **3 unidades** de um recurso: A possui `1` e pode precisar de até `3`; B possui `1` e pode precisar de até `2`. Entregar a unidade livre a B permite que ela termine e libere `2`, com as quais A também termina. Entregá-la a A deixa ambas potencialmente precisando de mais `1`, sem nenhuma livre: o estado é inseguro, mesmo antes dessas solicitações.

> Sua principal limitação é precisar conhecer as demandas máximas antecipadamente, o que nem sempre é viável em sistemas reais.

### Detecção e Resolução de Impasses:

Permite que o impasse ocorra e age após identificá-lo. Analisa alocações e esperas, procurando ciclos ou verificando também as quantidades que permitem concluir tarefas, conforme o modelo. A recuperação pode utilizar:

- **Preempção de recursos:** Quando a natureza do recurso permitir, ele pode ser retirado ou liberado de uma das tarefas envolvidas para quebrar a dependência.
- ***Rollback*:** Retorna a tarefa a um estado anterior válido, liberando recursos adquiridos depois dele. Exige estados recuperáveis, como *checkpoints*.
- **Cancelamento de tarefas:** Encerra uma ou mais tarefas para quebrar o ciclo. Recursos e dados que não sejam recuperados automaticamente precisam de tratamento.

Recuperar pode exigir restaurar estados ou descartar trabalho, com custo elevado. A escolha depende dos recursos envolvidos e da possibilidade de reiniciar as tarefas com segurança.

> No **impasse**, as dependências impedem o progresso das tarefas envolvidas. Na **inanição**, uma tarefa é continuamente preterida enquanto outras avançam. No ***livelock***, as tarefas continuam ativas, mas suas tentativas de reação não produzem progresso útil.

---
<a name="4-memoria"></a>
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

![Hierarquia de memória](images/screenshot022.png)<br>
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

![Organização da memória física por partições](images/screenshot023.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 166.*

### Espaço de Endereçamento:

O **espaço de endereçamento virtual** é o conjunto de endereços que um processo pode representar. Em uma máquina com endereços virtuais de 32 *bits*, por exemplo, há $2^{32}$ posições de um *byte*, ou 4 GiB. O processo pode usar apenas algumas faixas desse espaço, e a quantidade de RAM ocupada depende de quais páginas estão presentes na memória física.

![Divisão do espaço de endereçamento virtual entre usuário e núcleo](images/screenshot024.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 185.*

- ***User space*:** Nesse espaço ficam o código e os dados que o programa pode acessar diretamente. O código fica na região `TEXT`, as variáveis de duração estática costumam ficar em `DATA` ou `BSS`, e o alocador pode usar o *heap* para atender a pedidos como `malloc()`. Há também uma pilha para cada *thread* e regiões em que o processo pode mapear bibliotecas e arquivos.

> O SO define permissões por região: o código, por exemplo, costuma permitir leitura e execução, enquanto a pilha precisa permitir leitura e escrita.

![Organização do espaço virtual de um processo](images/screenshot025.png)<br>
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

![Tabela linear com uma entrada para cada página virtual](images/screenshot032.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 174.*

Na **tabela multinível**, as páginas são agrupadas por faixas. Na figura abaixo, cada entrada da primeira tabela, chamada **raiz**, representa uma faixa inteira. Quando o processo usa uma página dessa faixa, a entrada aponta para uma **tabela secundária**. Para uma faixa vazia, basta deixar a entrada da raiz sem apontar para uma secundária. É daí que vem a economia de memória.

![Raiz e tabelas secundárias na paginação multinível](images/screenshot033.png)<br>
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

![MMU percorrendo a raiz e a tabela secundária](images/screenshot034.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 176.*

**Para conferir a conta:** na tabela linear, o número da página seria $6 \times 1024 + 3 = 6147$, ou `0x1803`. Consultar diretamente essa entrada levaria ao mesmo quadro `0x2F`. Os dois níveis mudam o caminho para encontrar a entrada.

Como percorrer tabelas custa tempo, a MMU usa uma pequena *cache* de traduções recentes, a **TLB** (*Translation Lookaside Buffer*). Uma leitura no endereço seguinte, `0x01803E9B`, ainda usa a página `0x1803`. Se a tradução estiver na TLB, a MMU recupera o quadro `0x2F`, verifica a permissão e chega a `0x2FE9B`. Se a tradução faltar na TLB, é preciso consultar a tabela. Uma página presente na RAM pode, portanto, produzir uma **falha na TLB** e ser acessada normalmente após a consulta.

![MMU com TLB](images/screenshot035.png)<br>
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

![Momentos de atribuição de endereços](images/screenshot036.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 193.*

### Alocação e Liberação de Blocos:

Um **alocador** registra quais trechos da memória estão livres e quais estão ocupados. Quando chega um pedido, ele procura um bloco livre que comporte o tamanho solicitado. Se o bloco for maior que o necessário, pode dividi-lo e deixar a sobra disponível. Quando o bloco é liberado, aquele trecho volta a poder atender a novos pedidos.

Na prática, depois de várias alocações e liberações, a memória pode ficar “esburacada”, com lacunas de tamanhos diferentes, o que dificulta o aproveitamento do espaço livre.

![Evolução da memória durante uma sequência de alocações e liberações](images/screenshot037.png)<br>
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

![Alternativas de compactação para reunir o espaço livre](images/screenshot038.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 199.*

> Mover dados consome tempo de CPU e exige cuidado com os acessos em andamento. Se uma referência continuar apontando para o endereço antigo e ele for reutilizado, uma escrita pode alterar o bloco errado. Também é possível planejar a ocupação desde o início. No modelo clássico em que o *heap* e a pilha crescem a partir de extremidades opostas de uma faixa virtual, ambos podem aproveitar o intervalo livre entre eles. Essa organização dispensa mover os blocos já ocupados, mas ainda podem surgir lacunas dentro do *heap*.

### Alocadores do Núcleo:

O núcleo precisa atender a pedidos de tamanhos muito diferentes. Pode precisar de várias páginas contíguas para uma operação e, logo depois, de pouco espaço para guardar um descritor de processo. Dois alocadores podem trabalhar juntos para atender a essas necessidades:

- **Alocador *buddy*.** Administra blocos em tamanhos que são potências de dois. Para atender a um pedido de 6 KiB a partir de 32 KiB livres, divide o bloco em duas metades de 16 KiB e uma delas em duas de 8 KiB. Entrega um bloco de 8 KiB. Quando ele é liberado, pode voltar a formar um bloco de 16 KiB se a outra metade da mesma divisão também estiver livre.

![Divisão e reunião de blocos no alocador *buddy*](images/screenshot039.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 201.*

- **Alocador *slab*.** Aproveita o fato de que o núcleo cria e libera muitos objetos do mesmo tipo. Ele organiza uma ou mais páginas em posições de tamanho adequado para esses objetos. Quando um descritor de processo é liberado, sua posição pode receber outro descritor. Assim, o *buddy* pode fornecer as páginas, e o *slab* pode atender a vários pedidos pequenos dentro delas.

![Organização de páginas em posições reutilizáveis no alocador *slab*](images/screenshot040.png)<br>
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

![Algoritmo do relógio](images/screenshot042.png)<br>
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

![Páginas inicialmente compartilhadas entre processos e separação do quadro após uma escrita](images/screenshot043.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 230.*

**Arquivos mapeados** associam posições de um arquivo a endereços virtuais. Depois de mapear um arquivo, o programa pode acessar seus *bytes* como acessaria um vetor. O SO pode trazer as páginas conforme o uso. Com um mapeamento **compartilhado**, alterações podem ser vistas por outros processos que mapeiam o mesmo trecho e chegar ao arquivo. Com um mapeamento **privado**, o processo pode modificar sua própria cópia sem alterar o arquivo original. Ver a alteração na RAM e tê-la gravada no armazenamento são momentos distintos.

## Localidade e Desempenho:

Dois programas podem ler os mesmos *bytes* e gastar tempos diferentes por causa da ordem das leituras. Em C, uma matriz é armazenada **por linhas**. Imagine uma matriz de 4096 linhas, com 4096 elementos de um *byte* em cada linha, começando no início de uma página de 4 KiB. Assim, cada linha ocupa exatamente uma página.

| Percurso | Primeiros acessos | O que acontece |
| --- | --- | --- |
| Por linhas | `m[0][0]`, `m[0][1]`, `m[0][2]` | Avança um *byte* por vez. Uma tradução serve para toda a linha. Os dados vizinhos trazidos para a *cache* tendem a ser usados logo. |
| Por colunas | `m[0][0]`, `m[1][0]`, `m[2][0]` | Salta 4096 *bytes* por vez. Acessa 4096 páginas distintas antes de voltar à primeira linha para ler `m[0][1]`. |

Usar posições próximas é aproveitar a **localidade espacial**. Reutilizar em pouco tempo o mesmo dado é aproveitar a **localidade temporal**, como ao consultar a mesma tabela pequena a cada iteração. Para essa matriz, colocar o índice da coluna no laço mais interno favorece o percurso por linhas. Mesmo quando a matriz inteira cabe na RAM, a ordem importa para a *cache* e a TLB.

![Organização do espaço virtual de um processo](images/screenshot044.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 181.*

O **conjunto de trabalho** é o conjunto de páginas distintas que o processo usou em uma janela recente. Na sequência `1, 2, 1, 3, 4`, considere janelas de três acessos. Na janela `1, 2, 1`, o conjunto é `{1, 2}`. Na seguinte, `2, 1, 3`, passa a `{1, 2, 3}`. A partir daqui, manter só dois quadros já exige uma escolha se as três páginas voltarem a ser usadas.

Se os processos ativos precisarem repetidamente de mais páginas do que cabem na RAM, o sistema pode gastar boa parte do tempo retirando e trazendo de volta páginas ainda necessárias. Esse fenômeno é o ***thrashing***. Do lado do programa, processar uma parte dos dados por vez pode reduzir o conjunto de trabalho. Do lado do SO, reduzir a quantidade de tarefas que disputam memória ao mesmo tempo pode permitir que as restantes voltem a progredir.

---
<a name="5-entrada-e-saida"></a>
# 5. Entrada e Saída

## Dispositivos e Controladores:

Quando você pressiona uma tecla, o editor precisa saber qual tecla foi pressionada. A **entrada e saída (I/O)** reúne as operações pelas quais o computador troca dados com dispositivos. O teclado fornece entrada, a tela produz saída e uma unidade de armazenamento faz as duas coisas.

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

A CPU pode alcançar esses registradores por **portas de I/O**, com instruções e endereços próprios, ou por **I/O mapeada em memória** (MMIO). Com MMIO, uma faixa do mapa físico corresponde ao dispositivo. Escrever nesse endereço pode iniciar a medição. Escrever em uma posição de RAM usada como *buffer* apenas armazena o valor. O mapa físico determina qual componente responde ao acesso.

## *Polling* e Interrupções:

Depois de iniciar a medição, como o *driver* descobre que o resultado ficou pronto?

| Método | Como descobre | Consequência |
| --- | --- | --- |
| **Consulta** (*polling*) | A CPU lê o registrador de estado por iniciativa do *driver*. | Consultar em um laço pode valer a pena para uma espera curta. Consultas contínuas ocupam a CPU. Espaçá-las pode atrasar a descoberta. |
| **Interrupção** | O controlador sinaliza um evento por uma requisição de interrupção (IRQ). A CPU desvia para uma rotina do núcleo que verifica a causa. | Enquanto o dispositivo trabalha, a CPU pode executar outra tarefa. Cada interrupção exige atendimento. |

Na chegada de dados de rede, por exemplo, o tratamento imediato identifica a origem, reconhece o evento junto ao controlador e registra o que precisa ser atendido. O trabalho que puder esperar, como processar dados recebidos ou avisar uma tarefa, pode ser adiado. Isso reduz o tempo gasto na parte mais urgente do atendimento.

Uma **leitura bloqueante** descreve o que acontece com a tarefa que pediu os dados: ela pode ficar esperando. A forma de avisar o núcleo é outra decisão. Uma tarefa pode ficar bloqueada enquanto a CPU executa outra e o dispositivo prepara a interrupção. Quando os dados chegam, a tarefa pode passar a **pronta**. Ela volta a executar quando o escalonador lhe concede a CPU.

## Transferência de Dados e DMA:

Descobrir que há dados disponíveis resolve a questão do aviso. Ainda é preciso mover os *bytes*. Na **I/O programada**, a CPU executa as instruções que fazem a transferência. Em um dispositivo simples, ela lê um valor do registrador de dados e o grava no *buffer* de destino. Para muitos *bytes*, precisa intermediar o percurso várias vezes.

Com **acesso direto à memória** (DMA, *Direct Memory Access*), o controlador do dispositivo ou um controlador de DMA pode transferir os dados entre o dispositivo e a RAM. Em uma leitura do armazenamento, o percurso é o seguinte.

1. O *driver* prepara um *buffer* e informa ao controlador onde gravar, quantos *bytes* transferir e em qual direção. O endereço fornecido precisa ser utilizável pelo dispositivo. O ponteiro virtual da aplicação, sozinho, não identifica esse destino para o controlador.
2. O controlador escreve os dados na região de RAM preparada para a operação. Essa região precisa permanecer disponível até o fim da transferência. A CPU fica livre para executar outras instruções.
3. O controlador registra a conclusão. O *driver* descobre o resultado por interrupção ou consulta de estado e verifica se a transferência terminou com sucesso.

![Funcionamento do acesso direto à memória.](images/screenshot046.png)<br>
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

# 6. Arquivos

## Arquivos e Sistemas de Arquivos:

Um **arquivo** é uma sequência de *bytes* à qual se pode dar um nome. Em `notas.txt`, as notas escritas pelo professor são o **conteúdo**. O tamanho do arquivo, seu proprietário, suas permissões e a data da última alteração são **metadados**, informações que o sistema mantém sobre o arquivo.

O **sistema de arquivos** organiza os arquivos e diretórios em um volume de armazenamento. Ele mantém os registros que permitem encontrar um arquivo pelo nome, consultar seus metadados e localizar os blocos que guardam seu conteúdo. Assim, o programa pode ler um arquivo como uma sequência de *bytes* mesmo quando seus blocos ocupam posições distantes no dispositivo.

Por exemplo, ao abrir `aulas/notas.txt`, o SO consulta o diretório `aulas` e encontra a entrada de `notas.txt`. Depois, quando o programa pede a leitura de um trecho, o sistema de arquivos usa os registros do arquivo para identificar quais blocos contêm os *bytes* solicitados.

> **FAT32**, **NTFS** e **ext4** são sistemas de arquivos que organizam esses registros de maneiras diferentes. Já o **formato de arquivo**, como PDF, define como interpretar o conteúdo. Um mesmo documento PDF pode ser armazenado em qualquer um desses três sistemas.

## Diretórios, Caminhos e *Links*:

Um **diretório** (ou pasta) associa nomes a arquivos e a outros diretórios. Para localizar `/aulas/so/notas.txt`, o SO parte da raiz `/`, procura `aulas`, encontra `so` dentro dela e, por fim, procura `notas.txt`. Esse é um **caminho absoluto**. Se o diretório atual já for `/aulas`, o **caminho relativo** `so/notas.txt` leva ao mesmo arquivo. O símbolo `.` representa o diretório atual, e `..`, o diretório pai.

![Árvore de diretórios e resolução de um caminho a partir da raiz](images/screenshot047.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. ___.*

Um arquivo também pode ser alcançado por mais de um nome:

- **Link físico** (*hard link*): é outra entrada de diretório para o mesmo arquivo. Se `turma.txt` for um link físico para `notas.txt`, apagar o nome `notas.txt` ainda permite acessar o conteúdo por `turma.txt`.
- **Link simbólico** (*soft link*): guarda um caminho a seguir. Se esse caminho for `notas.txt` e o nome for removido, o link continua existindo, mas fica sem destino válido.

## Abertura e Acesso a Arquivos:

Ao executar `open()`, o processo informa o caminho e o modo de acesso desejado. O SO localiza o arquivo, verifica as permissões e, se a abertura for bem-sucedida, devolve um **descritor**. O processo usa esse descritor para ler ou escrever sem precisar percorrer o caminho a cada operação. Ao terminar, libera o descritor com `close()`.

No **acesso sequencial**, cada leitura avança a posição no arquivo. Se a primeira chamada a `read()` ler 100 *bytes* a partir da posição 0, a próxima começará na posição 100. No **acesso direto**, o processo pode saltar para uma posição específica, por exemplo com `lseek()`, e começar a leitura dali.

As **permissões** definem quem pode ler, escrever ou executar o arquivo. Em sistemas do tipo UNIX, elas podem ser diferentes para o proprietário, o grupo e os demais usuários. Se dois processos tiverem permissão de escrita e precisarem atualizar o mesmo trecho, podem usar uma **trava** para coordenar as alterações.

## Volumes e Blocos:

Um dispositivo de armazenamento, como um SSD, pode ser dividido em **partições**. Uma partição pode abrigar um **volume**, área de armazenamento que o SO trata como uma unidade. **Montar** um volume torna seu sistema de arquivos acessível por um caminho. No Linux, por exemplo, se um pen drive for montado em `/mnt/dados`, seus arquivos poderão ser acessados a partir desse diretório.

O programa enxerga o arquivo como uma sequência de *bytes*, mas o sistema de arquivos organiza seu conteúdo em **blocos**. Com blocos de 4 KiB (4096 *bytes*) e numeração a partir de zero, as posições 0 a 4095 pertencem ao bloco 0 do arquivo. A posição 4096 já é o primeiro *byte* do bloco 1. Para atender à leitura, o sistema precisa descobrir onde esse bloco está no volume.

## Alocação de Arquivos:

Imagine um arquivo com três blocos. A estratégia de **alocação** determina como localizar cada um deles e o que acontece quando o arquivo precisa crescer.

- **Contígua.** Os blocos ficam em sequência. Se o primeiro está na posição 20 do volume, o terceiro está na 22. Para crescer sem mover o arquivo, é preciso haver espaço livre logo depois.

![Blocos de um arquivo em alocação contígua](images/screenshot048.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 319.*

- **Encadeada.** Cada bloco da cadeia indica o próximo, e o último marca o fim. Se a cadeia for `20 → 8 → 35`, basta seguir duas indicações para chegar ao bloco 35. Na família FAT, que inclui o FAT32, essas indicações ficam reunidas em uma tabela.

![Percurso entre os blocos de um arquivo em alocação encadeada](images/screenshot049.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 321.*

- **Indexada.** Um índice do arquivo registra onde estão seus blocos. Se as entradas forem `20, 8, 35`, a terceira indica diretamente o bloco 35.

![Índice que indica a localização dos blocos de um arquivo](images/screenshot050.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 323.*

- **Por extensões.** Cada **extensão** descreve uma sequência de blocos contíguos pelo início e pela quantidade de blocos. Se a primeira extensão começa em 20 e tem dois blocos, e a próxima começa em 35, o terceiro bloco do arquivo está em 35.

![Arquivo distribuído em extensões de blocos contíguos](images/screenshot051.png)<br>
*Fonte: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1. ed., 2019, p. 328.*

No **ext4**, uma estrutura chamada *inode* guarda metadados do arquivo e pode indicar suas extensões. Para descobrir onde ainda há espaço, o sistema mantém um **mapa de bits** (*bitmap*), em que cada *bit* indica se um bloco está livre ou ocupado. Ao aumentar o arquivo, o sistema consulta esse mapa e marca os blocos que reservou.

## Escrita e Recuperação:

Gravar um arquivo pode exigir várias alterações: escrever seu conteúdo, atualizar seu tamanho e marcar os blocos usados. Com a **escrita adiada** (*write-back*), uma chamada de escrita pode retornar enquanto os dados ainda estão na *cache* do SO. Se faltar energia antes que todas as alterações cheguem ao armazenamento, um bloco pode, por exemplo, aparecer como ocupado sem que nenhum arquivo aponte para ele.

A **verificação do sistema de arquivos** procura essas inconsistências comparando diretórios, metadados e registros de espaço livre. Sistemas como o ext4 também usam um **diário** (*journal*) para registrar alterações de metadados antes de aplicá-las em seus locais definitivos. Após uma falha, o sistema consulta o diário para recuperar um estado consistente. O conteúdo mais recente que ainda estava apenas na RAM pode se perder.

> Alguns sistemas usam **cópia na escrita** (*copy-on-write*). Os blocos alterados são gravados em outro local antes que as referências passem a apontar para a nova versão.

---
<a name="7-seguranca"></a>
# 7. Segurança

## O que o SO Protege:

Considere o arquivo de notas de uma turma. Para o professor, importa quem pode ler as notas, quem pode alterá-las e se o arquivo estará acessível no fechamento do semestre. Essas três preocupações correspondem a propriedades de segurança:

- **Confidencialidade:** somente pessoas autorizadas podem consultar as notas.
- **Integridade:** as notas devem permanecer corretas, protegidas contra alterações indevidas ou acidentais.
- **Disponibilidade:** quem tem autorização precisa conseguir acessar o arquivo quando necessário.

## Ameaças, Vulnerabilidades e Ataques:

A possibilidade de alguém alterar uma nota sem autorização é uma **ameaça** à integridade do arquivo. Se, por engano, o arquivo permitir a escrita por qualquer usuário, essa configuração será uma **vulnerabilidade**. Ela já existe mesmo que ninguém tenha alterado o conteúdo.

Um **ataque** ocorre quando alguém tenta explorar essa falha. Por exemplo, um aluno percebe que consegue editar o arquivo e tenta aumentar a própria nota. Se a escrita for concluída, a integridade do arquivo terá sido comprometida.

## Permissões e Privilégios:

Quando um programa tenta abrir o arquivo, o SO considera a identidade associada ao processo, a operação solicitada e as permissões do arquivo. Se o monitor tem permissão apenas de leitura, seu editor pode abrir o arquivo para consulta. Uma tentativa de abri-lo para escrita será negada. Já o professor, com permissão de escrita, pode registrar uma correção.

Conceder ao monitor apenas o acesso necessário para consultar as notas é aplicar o **princípio do menor privilégio**. A mesma ideia vale para programas: se um processo só precisa ler um arquivo para gerar um relatório, dar a ele permissão de leitura já permite concluir a tarefa e evita que um erro no programa altere as notas.

---

# Fontes

- MAZIERO, Carlos A. *Sistemas Operacionais: Conceitos e Mecanismos*. 1. ed. Curitiba: Editora UFPR, 2019.
- MACHADO, Francis Berenger; MAIA, Luiz Paulo. *Arquitetura de Sistemas Operacionais*. 5. ed. Rio de Janeiro: LTC, 2013.
- ANDRADE, Michelle Hanne Soares de. *Disciplina: Sistemas Operacionais*. Curso de graduação em Engenharia de Computação - Centro Federal de Educação Tecnológica de Minas Gerais (CEFET-MG), 2026.
- ARPACI-DUSSEAU, Remzi H.; ARPACI-DUSSEAU, Andrea C. *Operating Systems: Three Easy Pieces*. Versão 1.10. Madison: Arpaci-Dusseau Books, 2023. Disponível em: [https://pages.cs.wisc.edu/~remzi/OSTEP/](https://pages.cs.wisc.edu/~remzi/OSTEP/). Acesso em: 8 out. 2026.
- LINUX MAN-PAGES PROJECT. *Linux manual pages*. Versão 6.19. \[S. l.\]: Michael Kerrisk, 2026. Disponível em: [https://man7.org/linux/man-pages/](https://man7.org/linux/man-pages/). Acesso em: 8 out. 2026.
- THE OPEN GROUP; INSTITUTE OF ELECTRICAL AND ELECTRONICS ENGINEERS (IEEE). *POSIX Programmer’s Manual*. Piscataway: IEEE; The Open Group, 2018. Disponível em: [https://man7.org/linux/man-pages/man3/pthread_cond_wait.3p.html](https://man7.org/linux/man-pages/man3/pthread_cond_wait.3p.html). Acesso em: 8 out. 2026.
- DOCKER. *Resource constraints*. Palo Alto: Docker Inc., 2026. Disponível em: [https://docs.docker.com/engine/containers/resource_constraints/](https://docs.docker.com/engine/containers/resource_constraints/). Acesso em: 8 out. 2026.
- ORACLE. *Synchronized Methods*. In: *The Java Tutorials*. Austin: Oracle, 2024. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/concurrency/syncmeth.html](https://docs.oracle.com/javase/tutorial/essential/concurrency/syncmeth.html). Acesso em: 8 out. 2026.
- MIRAGEOS. *MirageOS*. San Francisco: The Linux Foundation, 2026. Disponível em: [https://mirage.io/](https://mirage.io/). Acesso em: 8 out. 2026.
