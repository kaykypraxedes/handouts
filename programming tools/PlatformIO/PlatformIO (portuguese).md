```
______  _____  _____ 
| ___ \|_   _||  _  |
| |_/ /  | |  | | | |
|  __/   | |  | | | |
| |     _| |_ \ \_/ /
\_|     \___/  \___/ 
```

**Autor: Kayky Moreira Praxedes**

---

# Sumário

- [0. Conceitos Básicos](#0-conceitos-basicos)
- [1. Estrutura e Uso de um Projeto](#1-estrutura-e-uso-de-um-projeto)
- [2. Configuração e Dependências](#2-configuracao-e-dependencias)
- [3. Desempenho e Problemas Comuns](#3-desempenho-e-problemas-comuns)
- [Fontes](#fontes)

---
<a name="0-conceitos-basicos"></a>
# 0. Conceitos Básicos

## PlatformIO Core:

Ao receber um projeto para um microcontrolador, você precisa saber para qual placa o programa foi escrito, quais ferramentas usar para compilá-lo e de quais bibliotecas ele depende. Em um projeto do **PlatformIO**, essas informações ficam reunidas, em grande parte, no arquivo `platformio.ini`.

O **PlatformIO Core** é a ferramenta de linha de comando que lê essa configuração. O comando `pio` permite instalar as dependências, compilar o projeto, gravar o programa na placa e acompanhar as mensagens que ela envia ao computador.

O resultado da compilação destinado à placa é o ***firmware***. **Compilar** produz os arquivos no computador. **Gravar** (*upload*) transfere o programa para a placa. Por isso, é possível criar e compilar um projeto mesmo sem ter a placa em mãos.

> O PlatformIO também pode ser usado por interfaces gráficas, como a extensão PlatformIO IDE para o VS Code. A extensão já inclui o Core. Os comandos desta apostila podem ser executados no terminal do PlatformIO dentro do editor ou em qualquer terminal em que `pio` esteja disponível.

## Placa, Plataforma e *Framework*:

Considere um programa escrito com o *framework* Arduino para um Arduino Uno clássico. O nome Arduino aparece duas vezes porque identifica tanto a família da placa quanto o conjunto de funções utilizado pelo programa.

| Opção | O que identifica | Exemplo |
| --- | --- | --- |
| `board` | A placa e suas características, como microcontrolador, frequência e limites de memória. | `uno` |
| `platform` | A plataforma de desenvolvimento que reúne as informações e ferramentas necessárias para trabalhar com aquela família de dispositivos. | `atmelavr` |
| `framework` | O conjunto de bibliotecas e convenções usado pela aplicação. | `arduino` |

A plataforma determina, entre outras coisas, qual conjunto de ferramentas de compilação (*toolchain*) deve ser instalado. A placa fornece valores padrão para a configuração desse conjunto. O *framework* determina quais funções estarão disponíveis ao programa.

### Compatibilidade:

Uma plataforma pode atender a várias placas, e uma mesma placa pode aceitar mais de um *framework*. Consulte a seção *Frameworks* da ficha do modelo no [catálogo de placas](https://docs.piolabs.com/hardware/boards).

| Placa | `board` | `platform` | Opções de `framework` |
| --- | --- | --- | --- |
| [Arduino Uno clássico](https://docs.piolabs.com/hardware/boards/atmelavr/uno) | `uno` | `atmelavr` | `arduino` |
| [Espressif ESP32 Dev Module](https://docs.piolabs.com/hardware/boards/espressif32/esp32dev) | `esp32dev` | `espressif32` | `arduino` ou `espidf` |

> Se um projeto para o ESP32 usa funções do Arduino, trocar apenas `framework = arduino` por `framework = espidf` pode impedir a compilação. A configuração seleciona o *framework* com o qual o projeto será compilado. A adaptação das chamadas e da estrutura do programa **cabe ao desenvolvedor**.

## Instalação e Ajuda:

Para uma instalação independente, o PlatformIO recomenda seu [instalador oficial](https://docs.piolabs.com/get-started/install/installer-script), que cria um ambiente Python isolado. No Linux, com Python 3.9 ou posterior e `curl` disponíveis, execute como usuário comum, em uma pasta onde possa salvar o instalador.

```bash
curl -fsSL -o get-platformio.py https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py
python3 get-platformio.py
```

Na instalação padrão, os executáveis ficam em `~/.platformio/penv/bin/`. Os comandos abaixo acrescentam essa pasta ao caminho de busca da sessão atual do Bash e verificam a instalação.

```bash
export PATH="$HOME/.platformio/penv/bin:$PATH"
pio --version
```

Para manter esse ajuste nas próximas sessões interativas do Bash, acrescente a linha do `export` ao arquivo `~/.bashrc`. No Windows, o diretório correspondente é `%USERPROFILE%\.platformio\penv\Scripts\`. Consulte as [instruções para configurar o terminal](https://docs.piolabs.com/get-started/install/shell-commands) se já utiliza o Core da extensão ou usa outro sistema.

> Se `pio` funciona apenas no terminal da extensão, confira o caminho do executável com `pio system info` nesse terminal. Disponibilizar a instalação existente no `PATH` evita manter duas versões do Core.

### Estrutura dos Comandos:

A forma geral é `pio {comando} {opções} {argumentos}`. Alguns comandos agrupam operações. Em `pio device list`, por exemplo, `device` reúne as operações relacionadas aos dispositivos e `list` solicita a listagem.

> Nos modelos de sintaxe, substitua os elementos entre chaves, retirando as chaves. Por exemplo, `pio boards {nome}` pode ser usado como `pio boards uno`. Os blocos que contêm comandos completos já mostram a forma usada no terminal.

- `pio --version` - Mostra a versão do Core.
- `pio system info` - Mostra os caminhos da instalação, as versões do Core e do Python e informações do sistema.
- `pio --help` - Lista os comandos disponíveis.
- `pio {comando} --help` - Mostra a sintaxe e as opções de uma operação, como `pio run --help` ou `pio device monitor --help`.

---
<a name="1-estrutura-e-uso-de-um-projeto"></a>
# 1. Estrutura e Uso de um Projeto

## Criação de um Projeto:

> `project` enviará uma mensagem pela porta serial a cada segundo. O exemplo usa o Arduino Uno com o ATmega328P. Para trabalhar com outra placa, consulte a ficha do modelo e confira se o *framework* Arduino está disponível.

- `pio boards {termo}` - Pesquisa placas pelo nome, identificador, microcontrolador, fabricante, plataforma ou *framework*. Sem o termo, lista todas as placas conhecidas.
- `pio project init --board {placa}` - Prepara o projeto na pasta atual para a placa indicada.

A pesquisa pelo Uno pode ser feita pelo nome.

```bash
pio boards uno
```

> A pesquisa pode retornar várias placas com Uno no nome. Localize a linha do Arduino Uno com o ATmega328P e use o valor da coluna `ID`, neste caso `uno`. Um Uno R4, por exemplo, exige outra configuração.

Crie a pasta `project` e inicialize o projeto dentro dela.

```bash
mkdir project
cd project
pio project init --board uno
```

O PlatformIO cria o arquivo de configuração `platformio.ini`, prepara as pastas e instala as dependências indicadas. A primeira execução pode demorar enquanto são baixados a plataforma, o compilador e o *framework*.

> **Projeto existente.** Se você recebeu um projeto que já contém `platformio.ini`, entre na pasta desse arquivo. Use `pio project config` para consultar a configuração e `pio run` para compilar. Só é preciso executar `pio project init` novamente se quiser modificar o projeto, por exemplo, para acrescentar outra placa.

## Estrutura de Pastas e Arquivos:

A pasta que contém `platformio.ini` é a **raiz do projeto**. A árvore abaixo reúne o que aparece na criação, o arquivo que será acrescentado ao exemplo e os diretórios usados durante a compilação e a instalação de bibliotecas.

```text
project/
├── platformio.ini    # configuração do projeto
├── src/              # arquivos-fonte da aplicação
│   └── main.cpp      # programa que será criado no exemplo
├── include/          # cabeçalhos compartilhados pela aplicação
├── lib/              # bibliotecas mantidas no próprio projeto
├── test/             # testes do projeto
├── data/             # dados para o sistema de arquivos da placa, se houver
├── .gitignore        # regras para ignorar arquivos no Git
└── .pio/             # arquivos gerados ou instalados pelo PlatformIO
    ├── build/        # resultados da compilação
    │   └── uno/      # resultados do ambiente uno
    └── libdeps/      # bibliotecas externas instaladas para o projeto
        └── uno/      # dependências do ambiente uno
```

> Logo após `pio project init`, é normal encontrar `src/` vazia. Os arquivos `README` que podem aparecer em `include/`, `lib/` e `test/` explicam o uso dessas pastas. A pasta `data/` é opcional. Na versão 6.2.0 do Core, a inicialização de um projeto novo também cria `.gitignore` com a entrada `.pio`. Os ramos de `.pio/` aparecem conforme as operações realizadas.

- **`src/` e `include/`** - Um arquivo como `src/leitura.cpp` faz parte da aplicação. Seu cabeçalho pode ficar em `include/leitura.h` e ser incluído como `#include <leitura.h>`.
- **`lib/` e `.pio/libdeps/`** - Uma biblioteca que você mantém junto ao projeto fica em uma subpasta de `lib/`. Uma biblioteca que o PlatformIO instala a partir de uma dependência declarada fica, por padrão, em `.pio/libdeps/`. Alterações feitas nessa cópia podem se perder na reinstalação.
- **`test/`** - Reúne os testes executados com `pio test`. Permite manter os programas de teste separados do programa principal.
- **`data/`** - Em plataformas com suporte a um sistema de arquivos na placa, reúne os dados usados para montar a imagem desse sistema. A gravação dessa imagem pode ter um alvo próprio, como `uploadfs`. O exemplo do Uno dispensa essa pasta.

### Diretório do PlatformIO:

A pasta `.pio/` pertence a um projeto. Já o diretório do Core, por padrão `~/.platformio/` no Linux, guarda recursos que podem ser usados por vários projetos do mesmo usuário.

```text
~/.platformio/
├── penv/                   # ambiente Python criado pelo instalador
├── platforms/              # plataformas de desenvolvimento instaladas
└── packages/               # compiladores, frameworks e ferramentas de gravação
```

A árvore mostra apenas os diretórios de uso mais frequente. Consulte `PlatformIO Core Directory` em `pio system info` para localizar a instalação em uso. Ao trocar de projeto, o PlatformIO pode reutilizar um compilador já instalado e ainda assim precisar compilar o *framework* para a nova configuração.

## Primeira Compilação:

Abra `platformio.ini` e localize a configuração do Uno. Os comentários iniciais foram omitidos no trecho abaixo.

```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
```

Um **ambiente** é uma configuração nomeada do projeto. Em `[env:uno]`, o nome do ambiente é `uno`. Em `board = uno`, o valor é o identificador da placa. O comando de inicialização usou o mesmo nome para os dois, mas você pode ter vários ambientes para uma única placa.

Crie o arquivo `src/main.cpp` com o conteúdo abaixo. O intervalo poderá ser modificado pelo arquivo de configuração no capítulo 2.

```cpp
#include <Arduino.h>

#ifndef INTERVALO_MS
#define INTERVALO_MS 1000
#endif

void setup() {
    Serial.begin(115200);
}

void loop() {
    Serial.println("Versao A");
    delay(INTERVALO_MS);
}
```

> Ao aproveitar um programa `.ino` em um arquivo `.cpp`, inclua `Arduino.h` e declare antes do uso as funções que precisarem de protótipos. Se mantiver as duas versões em `src/`, ambas poderão ser compiladas, duplicando definições como `setup()` e `loop()`.

Com o arquivo salvo, compile o projeto a partir da raiz de `project/`.

```bash
pio run
```

O PlatformIO lê a configuração, verifica as dependências e executa as etapas necessárias para produzir o *firmware*. A saída varia conforme a plataforma e os arquivos que já foram compilados.

| Trecho da saída | O que conferir |
| --- | --- |
| `Processing uno` | O ambiente selecionado. |
| `PLATFORM` e `HARDWARE` | A plataforma, a placa e o microcontrolador reconhecidos. |
| `Dependency Graph` | As bibliotecas identificadas para a compilação, quando houver. |
| `Compiling` | Quais arquivos estão sendo compilados nesta execução. |
| `Linking` | A reunião dos arquivos compilados no executável. |
| `RAM` e `Flash` | O uso estimado de memória em relação aos limites da placa. |
| `SUCCESS` ou `FAILED` | O resultado da operação solicitada. |

> Na compilação do exemplo com o Core 6.2.0 e a plataforma Atmel AVR 5.3.0, a saída indicou 196 de 2.048 *bytes* de RAM e 1.630 de 32.256 *bytes* de memória *flash*. Os valores podem variar com a versão das ferramentas e o conteúdo do programa.

A estimativa de RAM inclui os dados cujo tamanho é conhecido na compilação. O consumo durante a execução também depende de fatores como chamadas de funções e alocações dinâmicas.

### Arquivos Gerados:

No ambiente `uno`, a pasta `.pio/build/uno/` contém os arquivos abaixo, entre outros.

- `src/main.cpp.o` - Arquivo objeto produzido a partir de `src/main.cpp`.
- `firmware.elf` - Executável produzido pela ligação dos arquivos objeto e das bibliotecas.
- `firmware.hex` - Imagem usada para gravar o programa no Uno.

Em outras plataformas, você pode encontrar arquivos como `firmware.bin`. O próprio PlatformIO escolhe os arquivos e a ferramenta de gravação de acordo com o ambiente.

> Para compilar sem mudar de diretório, indique a raiz com `-d`. Por exemplo, a partir da pasta que contém `project/`, execute `pio run -d project`.

## Gravação na Placa (*Upload*):

Um **alvo** (*target*) é uma operação que pode ser solicitada a `pio run` com `-t`. O alvo `upload` verifica o que precisa ser compilado e grava o resultado na placa. Se a intenção já é gravar, basta executar esse comando uma vez.

- `pio run --list-targets` - Lista os alvos disponíveis para o projeto.
- `pio device list` - Lista, por padrão, as portas seriais detectadas pelo computador.
- `pio run -t upload` - Prepara e grava o *firmware*, tentando detectar a porta automaticamente.

A gravação substitui o programa que estava na placa. Quando houver vários dispositivos conectados, identifique o destino antes de gravar.

1. Execute `pio device list` com a placa desconectada.
2. Conecte a placa com um cabo USB de dados e repita o comando.
3. Identifique a porta que apareceu, como `/dev/ttyACM0` no Linux ou `COM5` no Windows. Confira também a descrição do dispositivo.
4. Se houver uma única placa reconhecida, execute `pio run -t upload`. Para escolher a porta, use `--upload-port` com o valor encontrado na etapa anterior, como no exemplo para Linux.

```bash
pio run -t upload --upload-port /dev/ttyACM0
```

Confira se a saída identifica a porta esperada e termina em `SUCCESS`. Em seguida, verifique a execução do programa pelo monitor serial.

> No Linux, se a porta aparece na listagem, mas o acesso é negado, consulte as [regras do `udev`](https://docs.piolabs.com/get-started/install/udev-rules) e as permissões do dispositivo. Isso evita executar o PlatformIO como administrador.

## Monitor Serial:

O **monitor serial** permite acompanhar os dados que a placa envia ao computador. No programa do exemplo, `Serial.begin(115200)` configura a comunicação do Uno. Use `-b` para abrir o monitor com a mesma taxa.

```bash
pio device monitor -b 115200
```

Você deve ver uma nova linha com `Versao A` aproximadamente a cada segundo. Para encerrar o monitor, pressione `Ctrl+C`.

- `pio device monitor -p COM5 -b 115200` - Seleciona uma porta e uma taxa de comunicação.
- `pio device monitor -b 115200 -f time` - Acrescenta o horário de recepção a cada linha.
- `pio device monitor -b 115200 -f log2file` - Salva também a saída em um arquivo na pasta `logs/` do projeto.

Para dispensar `-b 115200` nas próximas execuções, acrescente a linha abaixo à seção `[env:uno]` de `platformio.ini`.

```ini
monitor_speed = 115200
```

### Alteração e Nova Gravação:

1. Encerre o monitor, troque `"Versao A"` por `"Versao B"` em `src/main.cpp` e salve o arquivo.
2. Execute `pio run`. Mesmo com o resultado `SUCCESS`, ao abrir `pio device monitor` você ainda verá `Versao A`. O novo arquivo está no computador.
3. Encerre o monitor e execute o comando abaixo para gravar a alteração e abrir o monitor logo em seguida.

```bash
pio run -t upload -t monitor
```

Agora a saída deve mostrar `Versao B`. Se a gravação e o monitor usam a mesma porta e há vários dispositivos conectados, você pode selecionar a porta para ambos com `pio run -t upload -t monitor -p /dev/ttyACM0`.

---
<a name="2-configuracao-e-dependencias"></a>
# 2. Configuração e Dependências

## Seções de `platformio.ini`:

Suponha que, durante os testes, você queira receber quatro mensagens por segundo. Para o uso normal, uma por segundo é suficiente. Em vez de editar o intervalo no programa a cada troca, é possível manter as duas configurações no projeto.

O arquivo `platformio.ini` é dividido em **seções**, identificadas por nomes entre colchetes. Cada opção segue a forma `nome = valor` e pertence à seção em que aparece. Uma linha iniciada por `;` é um comentário.

| Seção | Aplicação |
| --- | --- |
| `[platformio]` | Opções do projeto, como os ambientes selecionados por padrão e os caminhos de diretórios. |
| `[env]` | Opções comuns a todos os ambientes. |
| `[env:{nome}]` | Opções de um ambiente específico. |

Substitua o conteúdo de `platformio.ini` pelo exemplo completo abaixo. Mantenha o arquivo `src/main.cpp` do capítulo 1.

```ini
[platformio]
default_envs = uno

[env]
platform = atmelavr
board = uno
framework = arduino
monitor_speed = 115200

[env:uno]

[env:rapido]
build_flags = -DINTERVALO_MS=250
```

A seção `[env:uno]` está vazia porque esse ambiente usa apenas os valores comuns. A seção `[env:rapido]` recebe os mesmos valores e acrescenta uma opção de compilação. Ambos os ambientes usam o mesmo código e a mesma placa.

- `pio project config` - Mostra a configuração calculada pelo PlatformIO, incluindo valores compartilhados e referências a outras opções.
- `pio project config --lint` - Verifica o arquivo de configuração e informa erros e avisos. A opção está disponível a partir do Core 6.1.8.

Execute `pio project config` e compare os blocos `env:uno` e `env:rapido`. A opção `board` deve aparecer como `uno` nos dois, e `build_flags` deve aparecer somente em `env:rapido`.

### Opções de Compilação:

A opção `build_flags` permite passar opções às ferramentas de compilação. No exemplo, `-DINTERVALO_MS=250` define a macro `INTERVALO_MS` antes do processamento de `main.cpp`.

O trecho iniciado por `#ifndef INTERVALO_MS` no programa só define o valor `1000` se a macro ainda não existir. O valor utilizado depende, portanto, do ambiente selecionado.

| Ambiente | Valor fornecido por `build_flags` | Intervalo usado pelo programa |
| --- | --- | --- |
| `uno` | Nenhum | 1.000 ms |
| `rapido` | `250` | 250 ms |

> Se o código contivesse apenas `delay(1000)`, a definição de `INTERVALO_MS` não teria efeito. A opção de compilação só altera o comportamento do programa quando o código utiliza o valor definido.

## Seleção de Ambientes:

- `pio run -e {ambiente}` - Processa o ambiente indicado. A opção `-e` pode ser repetida para selecionar mais de um.
- `pio run -e {ambiente} -t {alvo}` - Executa o alvo no ambiente indicado.
- `pio device monitor -e {ambiente}` - Abre o monitor usando as configurações daquele ambiente.

Sem `-e`, `pio run` processa os ambientes indicados em `default_envs`. Se essa opção também estiver ausente, processa todos os ambientes definidos no projeto.

| Comando com a configuração do exemplo | Resultado |
| --- | --- |
| `pio run` | Compila somente `uno`. |
| `pio run -e rapido` | Compila somente `rapido`. |
| `pio run -e uno -e rapido` | Compila os dois ambientes. |
| `pio run -e rapido -t upload` | Prepara e grava a variante de 250 ms. |
| `pio run -t upload` | Prepara e grava a variante de 1.000 ms. |

Depois de compilar os dois ambientes, compare `.pio/build/uno/firmware.hex` e `.pio/build/rapido/firmware.hex`. Os nomes dos arquivos são iguais, mas cada pasta contém o resultado de uma configuração.

Grave a variante rápida e habilite a indicação de horário no monitor para conferir o intervalo entre as mensagens.

```bash
pio run -e rapido -t upload
pio device monitor -e rapido -f time
```

As mensagens devem aparecer com aproximadamente 250 ms de intervalo. Encerre o monitor com `Ctrl+C`, grave o ambiente `uno` e repita a observação. O intervalo deve voltar a aproximadamente 1 s.

> Mudar o ambiente de `pio device monitor` só muda as opções usadas pelo monitor. O programa executado pela placa continua sendo o último que foi gravado.

### Mais de uma Placa:

Para preparar um projeto para outra placa, você pode criar uma seção `[env:{nome}]` com os valores da nova placa ou usar `pio project init --board {placa}` na raiz do projeto. Confira o *framework* escolhido pelo comando, especialmente quando houver mais de um disponível.

Se o projeto passar a usar placas de plataformas diferentes, mova `platform` e `board` para os ambientes correspondentes. Mantenha em `[env]` apenas os valores realmente compartilhados. Antes de gravar, selecione o ambiente com `-e` e confirme a porta do dispositivo.

## Portas e Velocidades:

Na gravação, o computador se comunica com o mecanismo que recebe o *firmware*. Depois que o programa começa a executar, o monitor se comunica com o próprio programa. Essas operações têm configurações independentes, mesmo quando utilizam o mesmo cabo USB.

| Opção | O que configura | Quando indicar |
| --- | --- | --- |
| `upload_port` | Porta usada para gravar. | A detecção automática escolhe o dispositivo errado ou não encontra a porta. |
| `monitor_port` | Porta aberta pelo monitor. | Há várias portas ou a saída do programa usa outra interface. |
| `upload_speed` | Taxa de transmissão usada pela ferramenta de gravação, quando aplicável. | A placa e o protocolo admitem ajustar essa taxa. |
| `monitor_speed` | Taxa de comunicação do monitor serial. | A taxa usada pelo programa difere do padrão do monitor, de 9.600 *bauds*. |
| `upload_protocol` | Método de gravação usado pelo ambiente. | O método pretendido difere do padrão e consta entre os aceitos pela placa. |

Se a placa permanece conectada à mesma porta, você pode registrar o caminho em `[env]`. O trecho a seguir considera uma placa em `/dev/ttyACM0`.

```ini
upload_port = /dev/ttyACM0
monitor_port = /dev/ttyACM0
```

> Em um projeto compartilhado, a porta pode mudar de um computador para outro. Nesse caso, prefira a detecção automática ou informe a porta no comando, sem gravar um caminho local em `platformio.ini`.

## Bibliotecas e Versões:

Uma biblioteca pode acompanhar o código do projeto ou ser instalada pelo PlatformIO. A origem dos arquivos indica onde procurá-los.

- **Biblioteca local** - O código faz parte do projeto. Uma biblioteca chamada `Leitura`, por exemplo, pode reunir `Leitura.h` e `Leitura.cpp` em `lib/Leitura/src/`.
- **Dependência externa** - O projeto informa qual pacote utilizar em `lib_deps`. O PlatformIO instala uma cópia para o ambiente, por padrão em `.pio/libdeps/{ambiente}/`.

O PlatformIO examina as diretivas `#include` para identificar as bibliotecas usadas na compilação. Esse mecanismo é chamado de *Library Dependency Finder* (LDF). A diretiva `#include <ArduinoJson.h>` identifica o cabeçalho necessário. A opção `lib_deps` permite indicar de qual pacote e de qual versão esse cabeçalho deve vir.

### Pesquisa e Instalação:

Suponha que você tenha recebido um projeto com `#include <ArduinoJson.h>`, mas sem a biblioteca indicada na configuração. O [PlatformIO Registry](https://registry.platformio.org/) é o catálogo de pacotes que pode ser consultado diretamente pelo terminal.

```bash
pio pkg search "type:library ArduinoJson"
pio pkg show bblanchon/ArduinoJson
```

A pesquisa restringe os resultados a bibliotecas. O segundo comando consulta um pacote específico. Confira o responsável pelo pacote, a descrição, as plataformas e os *frameworks* compatíveis e as versões publicadas.

Para usar a versão `7.4.3` em ambos os ambientes do exemplo, acrescente a opção abaixo a `[env]`, antes de `[env:uno]`.

```ini
lib_deps =
    bblanchon/ArduinoJson@7.4.3
```

Para declarar outras bibliotecas, coloque uma por linha, mantendo o recuo. A próxima compilação instala as dependências necessárias. 

> Os dois comandos a seguir permitem instalar os pacotes antecipadamente e conferir quais versões foram selecionadas.

```bash
pio pkg install -e uno
pio pkg list -e uno
```

> Para adicionar uma biblioteca diretamente pelo terminal a um único ambiente, use, por exemplo, `pio pkg install -e uno --library "bblanchon/ArduinoJson@7.4.3"`. Por padrão, essa forma também registra a dependência no arquivo de configuração. No projeto desta apostila, a declaração em `[env]` já atende aos dois ambientes.

A listagem deve incluir `ArduinoJson` na versão `7.4.3`. Para conferir a versão que entrou no programa, inclua `#include <ArduinoJson.h>` logo após `#include <Arduino.h>`. Em `loop()`, acrescente a linha abaixo logo depois de `Serial.println("Versao B");`.

```cpp
Serial.println(ARDUINOJSON_VERSION);
```

Execute `pio run -e uno -t upload -t monitor`. A saída esperada é um par de linhas a cada segundo.

```text
Versao B
7.4.3
```

Se o valor exibido divergir do que aparece em `pio pkg list`, confira o ambiente gravado e procure uma segunda cópia da biblioteca em `lib/`. 

> Na procura por cabeçalhos, as bibliotecas locais do projeto têm prioridade sobre as instaladas em `.pio/libdeps/`.

### Escolha da Versão:

O texto depois de `@` determina quais versões podem satisfazer a dependência. A tabela compara três formas de selecionar versões estáveis da série 7.

| Declaração | Versões admitidas |
| --- | --- |
| `bblanchon/ArduinoJson@7.4.3` | Exatamente `7.4.3`. |
| `bblanchon/ArduinoJson@~7.4.3` | A partir de `7.4.3`, dentro da série `7.4`. |
| `bblanchon/ArduinoJson@^7.4.3` | A partir de `7.4.3`, dentro da série `7`. |

Com uma versão exata, duas instalações da biblioteca usam a mesma versão. Com uma faixa, uma instalação posterior pode selecionar uma versão mais recente. Para controlar também a plataforma, consulte sua versão em `pio pkg list` e use a mesma forma de especificação, como `platform = atmelavr@5.3.0`.

- `pio pkg outdated -e uno` - Consulta os pacotes para os quais há atualizações.
- `pio pkg update -e uno` - Atualiza as dependências do ambiente conforme as restrições do projeto. O comando pode abranger a plataforma e as ferramentas, além das bibliotecas.

Após uma atualização, confira as versões instaladas, as mudanças em `platformio.ini` e a compilação dos ambientes afetados.

### Opções Compartilhadas:

Quando um ambiente define uma opção que já consta em `[env]`, o valor específico substitui o compartilhado. Isso também acontece com listas. Para acrescentar uma biblioteca sem perder as anteriores, use `${env.lib_deps}` para incluir a lista comum.

Em outro projeto, por exemplo, o ambiente `rede` pode precisar de uma biblioteca para MQTT além das dependências comuns.

```ini
[env:rede]
lib_deps =
    ${env.lib_deps}
    knolleary/PubSubClient@2.8
```

> A expressão `${env.lib_deps}` é uma referência literal do arquivo INI. As chaves fazem parte da sintaxe e devem ser mantidas. Confira a lista resolvida com `pio project config`.

## Reprodução do Projeto:

Para compartilhar o projeto, inclua `platformio.ini`, os arquivos de `src/`, `include/` e `lib/`, além de testes, dados e outros arquivos locais necessários à configuração. Registre também a versão do Core usada, principalmente se o projeto depender de opções recentes.

Confira se `.gitignore` já contém `.pio` ou `.pio/`. Se nenhuma das duas entradas estiver presente, acrescente a linha abaixo para ignorar a pasta.

```gitignore
.pio/
```

> Isso deixa fora do repositório os resultados da compilação e as cópias das dependências que o PlatformIO pode instalar novamente. Se o projeto usar o filtro `log2file`, avalie também se deve ignorar `logs/`.

Em uma cópia recém-obtida, entre na pasta que contém `platformio.ini`. Os comandos abaixo preparam o ambiente `uno` e verificam se os arquivos compartilhados bastam para gerar o programa.

```bash
pio project config
pio pkg install -e uno
pio pkg list -e uno
pio run -e uno
```

Compare as versões com as da instalação de origem e confirme a geração de `.pio/build/uno/firmware.hex`. Se a cópia só compilar depois que você transferir manualmente uma biblioteca para `.pio/libdeps/`, reveja a declaração das dependências ou inclua no projeto o código local que faltou.

---
<a name="3-desempenho-e-problemas-comuns"></a>
# 3. Desempenho e Problemas Comuns

## Compilação Incremental:

Uma execução de `pio run -t upload` pode incluir a instalação de pacotes, a compilação, a ligação, a conexão com a placa e a gravação. Para descobrir onde se gasta mais tempo, observe em que ponto a saída demora a avançar.

| Trecho da saída | O que está acontecendo | O que investigar |
| --- | --- | --- |
| `Installing` ou `Downloading` | Preparação dos pacotes. | Se a instalação se repete e se as versões solicitadas mudaram. |
| `Processing` | Início do processamento de um ambiente. | Quantos ambientes foram selecionados. |
| `Compiling` | Geração de arquivos objeto. | Quais arquivos voltam a ser compilados após uma pequena edição. |
| `Linking` | Geração do executável. | Se houve alteração nos objetos ou nas opções de ligação. |
| `Uploading` | Comunicação com a placa e gravação. | Tempo para conectar, transferir e verificar o programa. |

Na **compilação incremental**, o sistema de compilação reaproveita resultados anteriores que continuam válidos. Ao alterar apenas uma mensagem em `main.cpp`, por exemplo, o compilador pode gerar novamente `main.cpp.o` e reutilizar os objetos do *framework*. O executável e a imagem de gravação precisam incorporar a nova mensagem.

> Se um cabeçalho mudar, todos os arquivos que dependem dele poderão ser recompilados. Uma mudança nas opções de compilação também pode afetar muitos arquivos de uma só vez.

### Limpeza e Medição:

- `pio run -e uno -t clean` - Remove os resultados de compilação do ambiente `uno`. O código-fonte e o programa já gravado na placa permanecem intactos.
- `pio run -e uno -v` - Exibe mais detalhes da execução, incluindo os comandos utilizados pelas ferramentas de compilação.

Para comparar os tempos, use o mesmo ambiente, com as dependências já instaladas e sem um *cache* compartilhado configurado. Mantenha `platformio.ini` inalterado durante o ensaio.

1. Execute `pio run -e uno -t clean` e, em seguida, `pio run -e uno`. Anote a duração indicada ao final da compilação e observe as linhas iniciadas por `Compiling`.
2. Repita `pio run -e uno` sem editar nenhum arquivo. Compare a quantidade de linhas `Compiling` e a duração.
3. Troque `"Versao B"` por `"Versao C"` em `src/main.cpp`, salve e execute `pio run -e uno` novamente. Confira se os arquivos do *framework* voltaram a ser compilados.

A tabela mostra as medições do projeto ao final do capítulo 2, com ArduinoJson 7.4.3. A sequência foi executada em três séries no mesmo computador, com PlatformIO Core 6.2.0, Atmel AVR 5.3.0 e o paralelismo padrão. A duração é a indicada pelo PlatformIO para o ambiente `uno`, sem incluir a limpeza nem a gravação.

| Execução | Linhas `Compiling` por execução | 1ª série | 2ª série | 3ª série |
| --- | ---: | ---: | ---: | ---: |
| Após a limpeza | 26 | 0,79 s | 0,75 s | 0,82 s |
| Sem alterações | 0 | 0,48 s | 0,49 s | 0,66 s |
| Após mudar a mensagem | 1 | 0,80 s | 0,79 s | 1,13 s |

Na terceira etapa, só `src/main.cpp` foi recompilado. A saída ainda mostrou `Linking` e a geração de `firmware.hex`. Neste projeto pequeno, passar de 26 arquivos para um reduziu o trabalho do compilador, mas o tempo total ficou próximo ou até acima do tempo da compilação limpa. Para avaliar o ganho no seu projeto, repita o ensaio e observe tanto a duração quanto as etapas executadas.

> Para medir também o tempo gasto até o comando iniciar e terminar, use `time pio run -e uno` no Bash e compare o valor de `real` nas três execuções. Faça a comparação sempre com a mesma medida.

A limpeza é útil quando você quer testar uma reconstrução completa ou investigar um resultado inconsistente. Executá-la antes de cada gravação elimina justamente os arquivos que poderiam ser reaproveitados. O próprio PlatformIO já pode limpar o diretório de compilação quando detecta mudanças na configuração ou na estrutura do projeto.

## Seleção de Ambientes, Paralelismo e *Cache*:

Se a compilação continua demorada, verifique primeiro se o trabalho executado é necessário.

### Seleção de Ambientes:

Com `uno` e `rapido` definidos e sem `default_envs`, uma alteração em `main.cpp` pode exigir a recompilação do arquivo para os dois ambientes. Durante o desenvolvimento da variante rápida, use `pio run -e rapido` ou `pio run -e rapido -t upload`. Para conferir as duas variantes antes de compartilhar a alteração, use `pio run -e uno -e rapido`.

> Evite também mudar opções comuns a cada execução. Por exemplo, `build_flags = -DHORA=$UNIX_TIME` fornece um valor diferente a cada segundo. Isso pode invalidar os arquivos objeto mesmo quando o código permanece igual.

### Paralelismo:

Por padrão, `pio run` já executa tarefas de compilação em paralelo, usando como referência a quantidade de processadores lógicos identificada no sistema. A opção `-j {quantidade}` permite escolher quantas tarefas podem ser executadas simultaneamente.

Para comparar o padrão com um limite de duas tarefas, faça uma limpeza antes de cada medição.

```bash
pio run -e uno -t clean
pio run -e uno

pio run -e uno -t clean
pio run -e uno -j 2
```

Sem a segunda limpeza, a última execução aproveitaria o trabalho da primeira. Se houver pouco espaço disponível na RAM do computador, reduzir o paralelismo pode evitar lentidão. 

> Quando apenas um arquivo precisa ser recompilado, aumentar o número de tarefas pouco ajuda.

### *Cache* de Compilação:

A opção `build_cache_dir` permite compartilhar resultados de compilação compatíveis entre ambientes e até entre projetos. É útil, por exemplo, quando você trabalha em vários projetos que usam a mesma plataforma, o mesmo *framework* e opções de compilação semelhantes.

Em cada projeto, indique o mesmo diretório na seção `[platformio]`. No exemplo abaixo, ajuste o caminho para uma pasta gravável pelo seu usuário e mantenha as outras opções da seção.

```ini
[platformio]
default_envs = uno
build_cache_dir = /home/ana/.cache/platformio
```

Outra possibilidade é definir o diretório apenas no computador de desenvolvimento. No Bash, a variável abaixo vale para os comandos iniciados a partir da sessão atual e tem prioridade sobre a opção do arquivo.

```bash
export PLATFORMIO_BUILD_CACHE_DIR="$HOME/.cache/platformio"
```

Se você definir a variável apenas para um teste, remova-a da sessão com `unset PLATFORMIO_BUILD_CACHE_DIR` ao terminar.

> O *cache* consome espaço em disco e só permite reutilizar resultados compatíveis. Os ambientes `uno` e `rapido`, por exemplo, usam valores diferentes de `build_flags`. A presença do mesmo nome de arquivo nos dois ambientes é insuficiente para garantir o reaproveitamento.

## Tempo de Gravação:

Se `pio run -e uno` termina rapidamente, mas `pio run -e uno -t upload` demora, observe a saída a partir de `Uploading`. Use `pio run -e uno -t upload -v` para identificar a ferramenta de gravação e as opções recebidas.

Se a demora ocorre antes da transferência, confira a porta, o cabo e a entrada da placa em modo de gravação. Se ocorre durante a escrita, verifique o tamanho da imagem e a taxa suportada pela ferramenta e pela placa. Mudar `monitor_speed` só altera a comunicação do monitor.

### Ajuste da Taxa de Transmissão:

Para o Uno clássico, o perfil `uno` do Atmel AVR 5.3.0 já define a taxa de 115.200 *bauds*. Mantenha esse valor. O programa responsável por receber o *firmware* na inicialização (*bootloader*) precisa aceitar a taxa usada pelo computador.

Em um ESP32 com gravação serial pelo `esptool`, é possível testar outras taxas. Na conexão inicial, a taxa fica limitada a 115.200 *bauds*. 

> Uma taxa superior pode reduzir o tempo de transferência, mas a conexão inicial e outras etapas ainda consomem tempo.

1. Em um projeto já funcional para o ESP32, confira a taxa usada com `pio run -e esp32dev -t upload -v`. Substitua `esp32dev` pelo nome do ambiente se for diferente.
2. Grave o mesmo programa algumas vezes, sem alterações, e anote a duração. Exclua da comparação a primeira compilação.
3. Se a configuração atual utilizar uma taxa inferior e o equipamento permitir, acrescente `upload_speed = 460800` à seção desse ambiente. Compile uma vez para concluir qualquer reconstrução provocada pela mudança.
4. Repita as gravações. Compare os tempos e confirme se a gravação e a verificação terminam com sucesso. Se houver falhas intermitentes, reduza a taxa ou remova a opção para recuperar o padrão da placa.

> O valor `460800` é um exemplo de teste para o ESP32. Se a configuração original já usa uma taxa igual ou superior, esse ajuste não aumentará a velocidade.

## Problemas Comuns:

Quando a saída termina em `FAILED`, procure a primeira mensagem que identifica um arquivo, uma opção, uma dependência ou um dispositivo. A última linha costuma apenas informar qual operação falhou. Se necessário, repita o comando com `-v`.

| Sintoma | Primeira verificação | Como proceder |
| --- | --- | --- |
| `pio: command not found` | O comando funciona no terminal do editor? | Consulte `pio system info` onde ele funciona e ajuste o `PATH` do outro terminal. |
| Projeto não encontrado | A pasta atual contém `platformio.ini`? | Entre na raiz do projeto ou use `pio run -d {pasta}`. |
| Ambiente desconhecido | O nome após `-e` aparece em `[env:{nome}]`? | Consulte `pio project config` e use o nome do ambiente. |
| Placa desconhecida | O identificador corresponde ao modelo e à plataforma? | Confira `pio boards {termo}` e a ficha da placa. |
| `No such file or directory` em um `#include` | O cabeçalho é local ou pertence a uma biblioteca? | Confira o nome, inclusive maiúsculas e minúsculas, e verifique `include/`, `lib/` ou `lib_deps`. |
| `undefined reference` | A implementação foi compilada? | Confira se o arquivo-fonte ou a biblioteca correspondente faz parte do ambiente. |
| `multiple definition` | Há duas implementações da mesma função? | Procure cópias em `src/`, especialmente versões `.ino` e `.cpp` do mesmo programa. |
| Porta ausente | A listagem muda ao conectar a placa? | Teste outro cabo de dados e confira o reconhecimento do dispositivo pelo sistema. |
| Porta ocupada | Outro monitor ou programa está usando a porta? | Encerre o programa que mantém a conexão e tente gravar novamente. |
| `Permission denied` na porta, no Linux | Seu usuário tem acesso ao dispositivo? | Confira as regras do `udev` e o grupo proprietário da porta. Reconecte a placa após aplicar as regras. |
| Gravação falha ao conectar | Placa, porta e protocolo estão corretos? | Restaure as opções padrão e confira o procedimento de entrada em modo de gravação do modelo. |
| Caracteres ilegíveis | A taxa do monitor coincide com a do programa? | Ajuste `monitor_speed` ou abra o monitor com `-b {taxa}`. |
| Monitor sem saída | O programa gravado envia mensagens nessa porta? | Confira a porta e o ambiente gravado. Se a mensagem só aparece na inicialização, reinicie a placa com o monitor aberto. |
| Programa antigo em execução | O último comando compilou ou também gravou? | Selecione a placa correta e execute `pio run -e {ambiente} -t upload`. |

---

# Fontes

- PLATFORMIO LABS. *PlatformIO Docs: Get Started*. \[S. l.\], 2026. Disponível em: [https://docs.piolabs.com/get-started](https://docs.piolabs.com/get-started). Acesso em: Dec. 18, 2026.
- PLATFORMIO LABS. *PlatformIO Docs: CLI Reference*. \[S. l.\], 2026. Disponível em: [https://docs.piolabs.com/reference/cli](https://docs.piolabs.com/reference/cli). Acesso em: Dec. 18, 2026.
- PLATFORMIO LABS. *PlatformIO Docs: Project Configuration*. \[S. l.\], 2026. Disponível em: [https://docs.piolabs.com/reference/platformio-ini](https://docs.piolabs.com/reference/platformio-ini). Acesso em: Dec. 18, 2026.
- PLATFORMIO LABS. *PlatformIO Docs: Boards*. \[S. l.\], 2026. Disponível em: [https://docs.piolabs.com/hardware/boards](https://docs.piolabs.com/hardware/boards). Acesso em: Dec. 18, 2026.
- PLATFORMIO LABS. *PlatformIO Docs: Library Management*. \[S. l.\], 2026. Disponível em: [https://docs.piolabs.com/guides/libraries](https://docs.piolabs.com/guides/libraries). Acesso em: Dec. 18, 2026.
- BLANCHON, Benoît. *ArduinoJson 7: Documentation*. \[S. l.\], 2026. Disponível em: [https://arduinojson.org/v7/](https://arduinojson.org/v7/). Acesso em: Dec. 18, 2026.
- ESPRESSIF SYSTEMS. *Esptool Documentation: ESP32*. \[S. l.\], \[s. d.\]. Disponível em: [https://docs.espressif.com/projects/esptool/en/latest/esp32/](https://docs.espressif.com/projects/esptool/en/latest/esp32/). Acesso em: Dec. 18, 2026.
