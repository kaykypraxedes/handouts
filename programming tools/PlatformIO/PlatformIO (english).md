```
______  _____  _____ 
| ___ \|_   _||  _  |
| |_/ /  | |  | | | |
|  __/   | |  | | | |
| |     _| |_ \ \_/ /
\_|     \___/  \___/ 
```

**Author: Kayky Moreira Praxedes**

---

# Contents

- [0. Basic Concepts](#0-basic-concepts)
- [1. Project Structure and Usage](#1-project-structure-and-usage)
- [2. Configuration and Dependencies](#2-configuration-and-dependencies)
- [3. Performance and Common Problems](#3-performance-and-common-problems)
- [Sources](#sources)

---

# 0. Basic Concepts

## PlatformIO Core:

When you receive a project for a microcontroller, you need to know which board the program was written for, which tools to use to compile it, and which libraries it depends on. In a **PlatformIO** project, most of this information is kept in the `platformio.ini` file.

**PlatformIO Core** is the command-line tool that reads this configuration. The `pio` command allows you to install dependencies, build the project, upload the program to the board, and view the messages it sends to the computer.

The result of the build intended for the board is the **firmware**. **Building** produces the files on the computer. **Uploading** transfers the program to the board. You can therefore create and build a project even without having the board at hand.

> PlatformIO can also be used through graphical interfaces, such as the PlatformIO IDE extension for VS Code. The extension already includes the Core. The commands in this guide can be run in the PlatformIO terminal within the editor or in any terminal where `pio` is available.

## Board, Platform, and Framework:

Consider a program written using the Arduino framework for a classic Arduino Uno. The name Arduino appears twice because it identifies both the board family and the set of functions used by the program.

| Option | What It Identifies | Example |
| --- | --- | --- |
| `board` | The board and its characteristics, such as the microcontroller, frequency, and memory limits. | `uno` |
| `platform` | The development platform that brings together the information and tools needed to work with that family of devices. | `atmelavr` |
| `framework` | The set of libraries and conventions used by the application. | `arduino` |

Among other things, the platform determines which toolchain must be installed. The board provides default configuration values for that toolchain. The framework determines which functions will be available to the program.

### Compatibility:

A platform can support several boards, and a single board can support more than one framework. Consult the *Frameworks* section of the model's page in the [board catalog](https://docs.piolabs.com/hardware/boards).

| Board | `board` | `platform` | `framework` Options |
| --- | --- | --- | --- |
| [Classic Arduino Uno](https://docs.piolabs.com/hardware/boards/atmelavr/uno) | `uno` | `atmelavr` | `arduino` |
| [Espressif ESP32 Dev Module](https://docs.piolabs.com/hardware/boards/espressif32/esp32dev) | `esp32dev` | `espressif32` | `arduino` or `espidf` |

> If an ESP32 project uses Arduino functions, simply changing `framework = arduino` to `framework = espidf` may prevent it from building. The configuration selects the framework used to build the project. Adapting the function calls and program structure is **the developer's responsibility**.

## Installation and Help:

For a standalone installation, PlatformIO recommends its [official installer](https://docs.piolabs.com/get-started/install/installer-script), which creates an isolated Python environment. On Linux, with Python 3.9 or later and `curl` available, run the following commands as a regular user in a directory where you can save the installer.

```bash
curl -fsSL -o get-platformio.py https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py
python3 get-platformio.py
```

In the default installation, the executables are located in `~/.platformio/penv/bin/`. The following commands add this directory to the current Bash session's search path and verify the installation.

```bash
export PATH="$HOME/.platformio/penv/bin:$PATH"
pio --version
```

To keep this setting for future interactive Bash sessions, add the `export` line to `~/.bashrc`. On Windows, the corresponding directory is `%USERPROFILE%\.platformio\penv\Scripts\`. Consult the [shell command setup instructions](https://docs.piolabs.com/get-started/install/shell-commands) if you already use the extension's Core or use another operating system.

> If `pio` works only in the extension's terminal, use `pio system info` in that terminal to check the executable's path. Adding the existing installation to `PATH` avoids maintaining two versions of the Core.

### Command Structure:

The general form is `pio {command} {options} {arguments}`. Some commands group operations. In `pio device list`, for example, `device` groups device-related operations and `list` requests the list.

> In syntax templates, replace the elements enclosed in braces and remove the braces. For example, `pio boards {name}` can be used as `pio boards uno`. Code blocks containing complete commands already show the form to use in the terminal.

- `pio --version` - Displays the Core version.
- `pio system info` - Displays the installation paths, the Core and Python versions, and system information.
- `pio --help` - Lists the available commands.
- `pio {command} --help` - Displays the syntax and options for an operation, such as `pio run --help` or `pio device monitor --help`.

---

# 1. Project Structure and Usage

## Creating a Project:

> The `project` will send a message through the serial port every second. The example uses an Arduino Uno with the ATmega328P. To work with another board, consult the model's page and check whether the Arduino framework is available.

- `pio boards {term}` - Searches boards by name, identifier, microcontroller, manufacturer, platform, or framework. Without a search term, lists all known boards.
- `pio project init --board {board}` - Initializes the project in the current directory for the specified board.

You can search for the Uno by name.

```bash
pio boards uno
```

> The search may return several boards with Uno in their names. Find the Arduino Uno with the ATmega328P and use the value in the `ID` column, which is `uno` in this case. An Uno R4, for example, requires a different configuration.

Create the `project` directory and initialize the project inside it.

```bash
mkdir project
cd project
pio project init --board uno
```

PlatformIO creates the `platformio.ini` configuration file, prepares the directories, and installs the required dependencies. The first run may take some time while the platform, compiler, and framework are downloaded.

> **Existing project.** If you receive a project that already contains `platformio.ini`, enter the directory containing that file. Use `pio project config` to inspect the configuration and `pio run` to build it. You only need to run `pio project init` again if you want to modify the project through that command, for example, to add another board.

## Directory and File Structure:

The directory containing `platformio.ini` is the **project root**. The tree below shows the items created during initialization, the file that will be added to the example, and the directories used during builds and library installation.

```text
project/
├── platformio.ini    # project configuration
├── src/              # application source files
│   └── main.cpp      # program to be created in the example
├── include/          # headers shared by the application
├── lib/              # libraries maintained within the project
├── test/             # project tests
├── data/             # data for the board's file system, if supported
├── .gitignore        # rules for ignoring files in Git
└── .pio/             # files generated or installed by PlatformIO
    ├── build/        # build results
    │   └── uno/      # results for the uno environment
    └── libdeps/      # external libraries installed for the project
        └── uno/      # dependencies for the uno environment
```

> Immediately after `pio project init`, it is normal for `src/` to be empty. The `README` files that may appear in `include/`, `lib/`, and `test/` explain the purpose of those directories. The `data/` directory is optional. In Core version 6.2.0, initializing a new project also creates `.gitignore` with the `.pio` entry. The subdirectories of `.pio/` appear as the corresponding operations are performed.

- **`src/` and `include/`** - A file such as `src/reading.cpp` is part of the application. Its header can be placed in `include/reading.h` and included as `#include <reading.h>`.
- **`lib/` and `.pio/libdeps/`** - A library you maintain alongside the project belongs in a subdirectory of `lib/`. A library that PlatformIO installs from a declared dependency is stored in `.pio/libdeps/` by default. Changes made to that copy may be lost during reinstallation.
- **`test/`** - Contains the tests run with `pio test`, allowing you to keep test programs separate from the main program.
- **`data/`** - On platforms that support a file system on the board, this directory contains the data used to create its image. Uploading that image may have its own target, such as `uploadfs`. The Uno example does not require this directory.

### PlatformIO Directory:

The `.pio/` directory belongs to a project. The Core directory, which defaults to `~/.platformio/` on Linux, stores resources that can be used by multiple projects belonging to the same user.

```text
~/.platformio/
├── penv/                   # Python environment created by the installer
├── platforms/              # installed development platforms
└── packages/               # compilers, frameworks, and upload tools
```

The tree shows only the most frequently used directories. Check `PlatformIO Core Directory` in the output of `pio system info` to locate the installation in use. When switching projects, PlatformIO may reuse an installed compiler and still need to compile the framework for the new configuration.

## First Build:

Open `platformio.ini` and locate the Uno configuration. The initial comments have been omitted from the snippet below.

```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
```

An **environment** is a named project configuration. In `[env:uno]`, the environment name is `uno`. In `board = uno`, the value is the board identifier. The initialization command used the same name for both, but you can have several environments for a single board.

Create the `src/main.cpp` file with the following content. The interval can be modified through the configuration file in Chapter 2.

```cpp
#include <Arduino.h>

#ifndef INTERVAL_MS
#define INTERVAL_MS 1000
#endif

void setup() {
    Serial.begin(115200);
}

void loop() {
    Serial.println("Version A");
    delay(INTERVAL_MS);
}
```

> When adapting an `.ino` program to a `.cpp` file, include `Arduino.h` and declare functions that require prototypes before they are used. If you keep both versions in `src/`, both may be compiled, duplicating definitions such as `setup()` and `loop()`.

With the file saved, build the project from the root of `project/`.

```bash
pio run
```

PlatformIO reads the configuration, checks the dependencies, and performs the steps needed to produce the firmware. The output varies depending on the platform and which files have already been compiled.

| Output Fragment | What to Check |
| --- | --- |
| `Processing uno` | The selected environment. |
| `PLATFORM` and `HARDWARE` | The detected platform, board, and microcontroller. |
| `Dependency Graph` | The libraries identified for the build, if any. |
| `Compiling` | Which files are being compiled during this run. |
| `Linking` | The combination of compiled files into the executable. |
| `RAM` and `Flash` | Estimated memory usage relative to the board's limits. |
| `SUCCESS` or `FAILED` | The result of the requested operation. |

> When building the original Portuguese example with Core 6.2.0 and the Atmel AVR 5.3.0 platform, the output indicated 196 out of 2,048 bytes of RAM and 1,630 out of 32,256 bytes of flash memory. With the translated message, the English example uses 198 bytes of RAM and 1,632 bytes of flash memory under the same configuration. These values may vary with the tool versions and the program's contents.

The RAM estimate includes data whose size is known at compile time. Memory usage during execution also depends on factors such as function calls and dynamic allocations.

### Generated Files:

In the `uno` environment, the `.pio/build/uno/` directory contains the following files, among others.

- `src/main.cpp.o` - Object file produced from `src/main.cpp`.
- `firmware.elf` - Executable produced by linking the object files and libraries.
- `firmware.hex` - Image used to upload the program to the Uno.

On other platforms, you may find files such as `firmware.bin`. PlatformIO itself selects the files and upload tool according to the environment.

> To build without changing directories, specify the project root with `-d`. For example, from the directory containing `project/`, run `pio run -d project`.

## Uploading to the Board:

A **target** is an operation that can be requested from `pio run` with `-t`. The `upload` target checks what needs to be built and uploads the result to the board. If you already intend to upload, running this command once is sufficient.

- `pio run --list-targets` - Lists the available project targets.
- `pio device list` - Lists the serial ports detected by the computer by default.
- `pio run -t upload` - Prepares and uploads the firmware, attempting to detect the port automatically.

Uploading replaces the program previously stored on the board. When several devices are connected, identify the destination before uploading.

1. Run `pio device list` with the board disconnected.
2. Connect the board with a USB data cable and repeat the command.
3. Identify the port that appeared, such as `/dev/ttyACM0` on Linux or `COM5` on Windows. Check the device description as well.
4. If only one board is detected, run `pio run -t upload`. To select the port explicitly, use `--upload-port` with the value found in the previous step, as in the Linux example below.

```bash
pio run -t upload --upload-port /dev/ttyACM0
```

Check that the output identifies the expected port and ends with `SUCCESS`. Then verify the program's execution using the serial monitor.

> On Linux, if the port appears in the list but access is denied, consult the [`udev` rules](https://docs.piolabs.com/get-started/install/udev-rules) and check the device permissions. This avoids running PlatformIO as an administrator.

## Serial Monitor:

The **serial monitor** allows you to view the data the board sends to the computer. In the example program, `Serial.begin(115200)` configures the Uno's communication. Use `-b` to open the monitor at the same rate.

```bash
pio device monitor -b 115200
```

You should see a new line containing `Version A` approximately every second. To close the monitor, press `Ctrl+C`.

- `pio device monitor -p COM5 -b 115200` - Selects a port and communication rate.
- `pio device monitor -b 115200 -f time` - Adds the reception time to each line.
- `pio device monitor -b 115200 -f log2file` - Also saves the output to a file in the project's `logs/` directory.

To avoid specifying `-b 115200` on future runs, add the following line to the `[env:uno]` section of `platformio.ini`.

```ini
monitor_speed = 115200
```

### Modifying and Uploading Again:

1. Close the monitor, replace `"Version A"` with `"Version B"` in `src/main.cpp`, and save the file.
2. Run `pio run`. Even if the result is `SUCCESS`, opening `pio device monitor` will still show `Version A`. The new file is on the computer.
3. Close the monitor and run the following command to upload the change and open the monitor immediately afterward.

```bash
pio run -t upload -t monitor
```

The output should now show `Version B`. If uploading and monitoring use the same port and several devices are connected, you can select the port for both operations with `pio run -t upload -t monitor -p /dev/ttyACM0`.

---

# 2. Configuration and Dependencies

## Sections of `platformio.ini`:

Suppose that, during testing, you want to receive four messages per second. For normal use, one per second is sufficient. You can keep both configurations in the project without having to edit the interval in the program every time you switch between them.

The `platformio.ini` file is divided into **sections**, identified by names in square brackets. Each option follows the form `name = value` and belongs to the section in which it appears. A line beginning with `;` is a comment.

| Section | Application |
| --- | --- |
| `[platformio]` | Project options, such as the environments selected by default and directory paths. |
| `[env]` | Options shared by all environments. |
| `[env:{name}]` | Options for a specific environment. |

Replace the contents of `platformio.ini` with the complete example below. Keep the `src/main.cpp` file from Chapter 1.

```ini
[platformio]
default_envs = uno

[env]
platform = atmelavr
board = uno
framework = arduino
monitor_speed = 115200

[env:uno]

[env:fast]
build_flags = -DINTERVAL_MS=250
```

The `[env:uno]` section is empty because that environment uses only the shared values. The `[env:fast]` section receives the same values and adds a build option. Both environments use the same code and the same board.

- `pio project config` - Displays the configuration computed by PlatformIO, including shared values and references to other options.
- `pio project config --lint` - Checks the configuration file and reports errors and warnings. This option is available starting with Core 6.1.8.

Run `pio project config` and compare the `env:uno` and `env:fast` sections. The `board` option should appear as `uno` in both sections, and `build_flags` should appear only in `env:fast`.

### Build Options:

The `build_flags` option allows you to pass options to the build tools. In the example, `-DINTERVAL_MS=250` defines the `INTERVAL_MS` macro before `main.cpp` is processed.

The part of the program beginning with `#ifndef INTERVAL_MS` defines the value `1000` only if the macro does not already exist. The value used therefore depends on the selected environment.

| Environment | Value Provided by `build_flags` | Interval Used by the Program |
| --- | --- | --- |
| `uno` | None | 1,000 ms |
| `fast` | `250` | 250 ms |

> If the code contained only `delay(1000)`, defining `INTERVAL_MS` would have no effect. The build option changes the behavior of the program only when the code uses the defined value.

## Selecting Environments:

- `pio run -e {environment}` - Processes the specified environment. The `-e` option can be repeated to select more than one.
- `pio run -e {environment} -t {target}` - Runs the target in the specified environment.
- `pio device monitor -e {environment}` - Opens the monitor using that environment's settings.

Without `-e`, `pio run` processes the environments specified in `default_envs`. If that option is also absent, it processes all environments defined in the project.

| Command with the Example Configuration | Result |
| --- | --- |
| `pio run` | Builds only `uno`. |
| `pio run -e fast` | Builds only `fast`. |
| `pio run -e uno -e fast` | Builds both environments. |
| `pio run -e fast -t upload` | Prepares and uploads the 250 ms variant. |
| `pio run -t upload` | Prepares and uploads the 1,000 ms variant. |

After building both environments, compare `.pio/build/uno/firmware.hex` and `.pio/build/fast/firmware.hex`. The filenames are the same, but each directory contains the result of a different configuration.

Upload the fast variant and enable timestamps in the monitor to check the interval between messages.

```bash
pio run -e fast -t upload
pio device monitor -e fast -f time
```

The messages should appear approximately 250 ms apart. Close the monitor with `Ctrl+C`, upload the `uno` environment, and repeat the observation. The interval should return to approximately 1 s.

> Changing the environment in `pio device monitor` changes only the settings used by the monitor. The board continues to run the last program uploaded to it.

### Multiple Boards:

To prepare a project for another board, you can create an `[env:{name}]` section with the new board's settings or use `pio project init --board {board}` in the project root. Check the framework selected by the command, especially when more than one is available.

If the project starts using boards from different platforms, move `platform` and `board` into the corresponding environments. Keep only the truly shared values in `[env]`. Before uploading, select the environment with `-e` and confirm the device's port.

## Ports and Speeds:

During uploading, the computer communicates with the mechanism that receives the firmware. Once the program starts running, the monitor communicates with the program itself. These operations have independent settings, even when they use the same USB cable.

| Option | What It Configures | When to Specify It |
| --- | --- | --- |
| `upload_port` | Port used for uploading. | Automatic detection selects the wrong device or fails to find the port. |
| `monitor_port` | Port opened by the monitor. | There are multiple ports or the program's output uses a different interface. |
| `upload_speed` | Transmission rate used by the upload tool, when applicable. | The board and protocol allow this rate to be adjusted. |
| `monitor_speed` | Communication rate of the serial monitor. | The rate used by the program differs from the monitor's default of 9,600 baud. |
| `upload_protocol` | Upload method used by the environment. | The intended method differs from the default and is supported by the board. |

If the board remains connected to the same port, you can set the path in `[env]`. The following snippet assumes a board connected to `/dev/ttyACM0`.

```ini
upload_port = /dev/ttyACM0
monitor_port = /dev/ttyACM0
```

> In a shared project, the port may differ from one computer to another. In this case, prefer automatic detection or specify the port in the command without saving a local path in `platformio.ini`.

## Libraries and Versions:

A library may accompany the project code or be installed by PlatformIO. The origin of its files determines where to look for them.

- **Local library** - The code is part of the project. A library named `Reading`, for example, can contain `Reading.h` and `Reading.cpp` in `lib/Reading/src/`.
- **External dependency** - The project specifies which package to use in `lib_deps`. PlatformIO installs a copy for the environment, by default in `.pio/libdeps/{environment}/`.

PlatformIO examines the `#include` directives to identify the libraries used in the build. This mechanism is called the Library Dependency Finder (LDF). The directive `#include <ArduinoJson.h>` identifies the required header. The `lib_deps` option allows you to specify which package and version that header should come from.

### Searching and Installing:

Suppose you receive a project containing `#include <ArduinoJson.h>`, but the library is missing from the configuration. The [PlatformIO Registry](https://registry.platformio.org/) is the package catalog that can be queried directly from the terminal.

```bash
pio pkg search "type:library ArduinoJson"
pio pkg show bblanchon/ArduinoJson
```

The search restricts the results to libraries. The second command retrieves information about a specific package. Check the package owner, description, compatible platforms and frameworks, and published versions.

To use version `7.4.3` in both environments of the example, add the following option to `[env]`, before `[env:uno]`.

```ini
lib_deps =
    bblanchon/ArduinoJson@7.4.3
```

To declare other libraries, place one on each line, maintaining the indentation. The next build installs the required dependencies.

> The following two commands allow you to install the packages in advance and check which versions were selected.

```bash
pio pkg install -e uno
pio pkg list -e uno
```

> To add a library directly from the terminal to a single environment, use, for example, `pio pkg install -e uno --library "bblanchon/ArduinoJson@7.4.3"`. By default, this form also records the dependency in the configuration file. In the project used in this guide, the declaration in `[env]` already applies to both environments.

The list should include `ArduinoJson` version `7.4.3`. To check which version was included in the program, add `#include <ArduinoJson.h>` immediately after `#include <Arduino.h>`. In `loop()`, add the following line immediately after `Serial.println("Version B");`.

```cpp
Serial.println(ARDUINOJSON_VERSION);
```

Run `pio run -e uno -t upload -t monitor`. The expected output is a pair of lines every second.

```text
Version B
7.4.3
```

If the displayed value differs from the one shown by `pio pkg list`, check the uploaded environment and look for a second copy of the library in `lib/`.

> When searching for headers, local project libraries take priority over those installed in `.pio/libdeps/`.

### Choosing a Version:

The text after `@` determines which versions can satisfy the dependency. The table compares three ways to select stable versions in the 7.x series.

| Declaration | Allowed Versions |
| --- | --- |
| `bblanchon/ArduinoJson@7.4.3` | Exactly `7.4.3`. |
| `bblanchon/ArduinoJson@~7.4.3` | Starting at `7.4.3`, within the `7.4` series. |
| `bblanchon/ArduinoJson@^7.4.3` | Starting at `7.4.3`, within the `7` series. |

With an exact version, two installations of the library use the same version. With a version range, a later installation may select a newer version. To control the platform version as well, check its version using `pio pkg list` and use the same specification format, such as `platform = atmelavr@5.3.0`.

- `pio pkg outdated -e uno` - Checks which packages have updates available.
- `pio pkg update -e uno` - Updates the environment's dependencies according to the project's constraints. This command may cover the platform and tools as well as libraries.

After an update, check the installed versions, the changes to `platformio.ini`, and whether the affected environments still build.

### Shared Options:

When an environment defines an option that already appears in `[env]`, the specific value overrides the shared one. This also applies to lists. To add a library while preserving the existing ones, use `${env.lib_deps}` to include the shared list.

In another project, for example, the `network` environment may require an MQTT library in addition to the shared dependencies.

```ini
[env:network]
lib_deps =
    ${env.lib_deps}
    knolleary/PubSubClient@2.8
```

> The expression `${env.lib_deps}` is a literal reference in the INI file. The braces are part of the syntax and must be retained. Check the resolved list using `pio project config`.

## Reproducing the Project:

To share the project, include `platformio.ini`, the files in `src/`, `include/`, and `lib/`, as well as tests, data, and any other local files required by the configuration. Also record the Core version used, especially if the project depends on recently introduced options.

Check whether `.gitignore` already contains `.pio` or `.pio/`. If neither entry is present, add the following line to ignore the directory.

```gitignore
.pio/
```

> This keeps build results and copies of dependencies that PlatformIO can reinstall out of the repository. If the project uses the `log2file` filter, consider whether `logs/` should also be ignored.

In a newly obtained copy, enter the directory containing `platformio.ini`. The following commands prepare the `uno` environment and verify whether the shared files are sufficient to build the program.

```bash
pio project config
pio pkg install -e uno
pio pkg list -e uno
pio run -e uno
```

Compare the versions with those of the original installation and confirm that `.pio/build/uno/firmware.hex` is generated. If the copy builds only after you manually transfer a library into `.pio/libdeps/`, review the dependency declarations or include the missing local code in the project.

---

# 3. Performance and Common Problems

## Incremental Builds:

A run of `pio run -t upload` may involve package installation, compilation, linking, connecting to the board, and uploading. To find out where most of the time is spent, observe the point at which the output takes longer to progress.

| Output Fragment | What Is Happening | What to Investigate |
| --- | --- | --- |
| `Installing` or `Downloading` | Package preparation. | Whether installation repeats and whether the requested versions have changed. |
| `Processing` | Beginning of an environment's processing. | How many environments were selected. |
| `Compiling` | Generation of object files. | Which files are compiled again after a small edit. |
| `Linking` | Generation of the executable. | Whether the object files or linker options have changed. |
| `Uploading` | Communication with the board and uploading. | Time spent connecting, transferring, and verifying the program. |

In an **incremental build**, the build system reuses previous results that are still valid. When changing only a message in `main.cpp`, for example, the compiler may regenerate `main.cpp.o` and reuse the framework's object files. The executable and the image used for uploading must incorporate the new message.

> If a header changes, all files that depend on it may be recompiled. A change to the build options may also affect many files at once.

### Cleaning and Measuring Build Times:

- `pio run -e uno -t clean` - Removes build results for the `uno` environment. The source code and the program already uploaded to the board remain intact.
- `pio run -e uno -v` - Displays more details about the run, including the commands used by the build tools.

To compare build times, use the same environment with the dependencies already installed and without a shared build cache configured. Keep `platformio.ini` unchanged during the experiment.

1. Run `pio run -e uno -t clean`, followed by `pio run -e uno`. Record the duration indicated at the end of the build and observe the lines beginning with `Compiling`.
2. Repeat `pio run -e uno` without editing any files. Compare the number of `Compiling` lines and the duration.
3. Replace `"Version B"` with `"Version C"` in `src/main.cpp`, save the file, and run `pio run -e uno` again. Check whether the framework's files were compiled again.

The table shows the measurements for the original Portuguese version of the project at the end of Chapter 2, with ArduinoJson 7.4.3. Three trials of the sequence were performed on the same computer, using PlatformIO Core 6.2.0, Atmel AVR 5.3.0, and the default parallelism setting. The duration is the time reported by PlatformIO for the `uno` environment, excluding cleaning and uploading.

| Run | `Compiling` Lines per Run | Trial 1 | Trial 2 | Trial 3 |
| --- | ---: | ---: | ---: | ---: |
| After cleaning | 26 | 0.79 s | 0.75 s | 0.82 s |
| Without changes | 0 | 0.48 s | 0.49 s | 0.66 s |
| After changing the message | 1 | 0.80 s | 0.79 s | 1.13 s |

In the third step, only `src/main.cpp` was recompiled. The output still showed `Linking` and the generation of `firmware.hex`. In this small project, going from 26 files to one reduced the compiler's workload, but the total time was close to or even exceeded the clean build time. To assess the improvement in your project, repeat the experiment and observe both the duration and the steps performed.

> To measure the elapsed time from the start to the end of the entire command, use `time pio run -e uno` in Bash and compare the value of `real` across the three runs. Always use the same measurement when comparing results.

Cleaning is useful when you want to test a complete rebuild or investigate an inconsistent result. Performing it before every upload removes the files that could have been reused. PlatformIO itself may already clean the build directory when it detects changes to the configuration or project structure.

## Environment Selection, Parallelism, and Caching:

If the build is still slow, first check whether the work being performed is necessary.

### Selecting Environments:

With `uno` and `fast` defined and no `default_envs`, a change to `main.cpp` may require recompiling the file for both environments. While developing the fast variant, use `pio run -e fast` or `pio run -e fast -t upload`. To check both variants before sharing a change, use `pio run -e uno -e fast`.

> Also avoid changing shared options on every run. For example, `build_flags = -DTIME=$UNIX_TIME` supplies a different value every second. This may invalidate object files even when the code remains unchanged.

### Parallelism:

By default, `pio run` already executes build jobs in parallel, using the number of logical processors detected on the system as its reference. The `-j {number}` option allows you to choose how many jobs can run simultaneously.

To compare the default with a limit of two jobs, clean the build before each measurement.

```bash
pio run -e uno -t clean
pio run -e uno

pio run -e uno -t clean
pio run -e uno -j 2
```

Without the second clean, the last run would reuse the work from the first. If little RAM is available on the computer, reducing parallelism may prevent slowdowns.

> When only one file needs to be recompiled, increasing the number of jobs provides little benefit.

### Build Cache:

The `build_cache_dir` option allows compatible build results to be shared across environments and even across projects. This is useful, for example, when working on several projects that use the same platform, the same framework, and similar build options.

In each project, specify the same directory in the `[platformio]` section. In the example below, adjust the path to a directory your user can write to and keep the other section options unchanged.

```ini
[platformio]
default_envs = uno
build_cache_dir = /home/ana/.cache/platformio
```

Another possibility is to define the directory only on the development computer. In Bash, the variable below applies to commands launched from the current session and takes priority over the option in the configuration file.

```bash
export PLATFORMIO_BUILD_CACHE_DIR="$HOME/.cache/platformio"
```

If you set the variable solely for a test, remove it from the session with `unset PLATFORMIO_BUILD_CACHE_DIR` when finished.

> The cache consumes disk space and allows only compatible results to be reused. The `uno` and `fast` environments, for example, use different `build_flags` values. Having the same filename in both environments is insufficient to guarantee reuse.

## Upload Time:

If `pio run -e uno` finishes quickly but `pio run -e uno -t upload` takes a long time, observe the output starting at `Uploading`. Use `pio run -e uno -t upload -v` to identify the upload tool and the options passed to it.

If the delay occurs before the transfer, check the port, the cable, and whether the board enters upload mode. If it occurs during writing, check the image size and the rate supported by both the tool and the board. Changing `monitor_speed` affects only the monitor's communication.

### Adjusting the Transmission Rate:

For the classic Uno, the `uno` profile in Atmel AVR 5.3.0 already specifies a rate of 115,200 baud. Keep this value. The program responsible for receiving the firmware at startup (the bootloader) must support the rate used by the computer.

On an ESP32 using `esptool` for serial uploading, it is possible to test other rates. During the initial connection, the rate is limited to 115,200 baud.

> A higher rate may reduce transfer time, but the initial connection and other steps still take time.

1. In an existing, working ESP32 project, check the rate used with `pio run -e esp32dev -t upload -v`. Replace `esp32dev` with the environment name if it differs.
2. Upload the same program several times without changing it and record the duration. Exclude the initial build from the comparison.
3. If the current configuration uses a lower rate and the hardware supports it, add `upload_speed = 460800` to that environment's section. Build once to complete any rebuilding caused by the change.
4. Repeat the uploads. Compare the times and verify that uploading and verification complete successfully. If intermittent failures occur, reduce the rate or remove the option to restore the board's default.

> The value `460800` is an example rate to test on the ESP32. If the original configuration already uses an equal or higher rate, this adjustment will not increase the speed.

## Common Problems:

When the output ends with `FAILED`, look for the first message that identifies a file, option, dependency, or device. The last line usually only indicates which operation failed. If necessary, repeat the command with `-v`.

| Symptom | First Check | How to Proceed |
| --- | --- | --- |
| `pio: command not found` | Does the command work in the editor's terminal? | Run `pio system info` where it works and adjust the other terminal's `PATH`. |
| Project not found | Does the current directory contain `platformio.ini`? | Enter the project root or use `pio run -d {directory}`. |
| Unknown environment | Does the name after `-e` appear in `[env:{name}]`? | Check `pio project config` and use the environment's name. |
| Unknown board | Does the identifier match the model and platform? | Check `pio boards {term}` and the board's page. |
| `No such file or directory` in an `#include` | Is the header local or part of a library? | Check the name, including capitalization, and inspect `include/`, `lib/`, or `lib_deps`. |
| `undefined reference` | Was the implementation compiled? | Check whether the corresponding source file or library is part of the environment. |
| `multiple definition` | Are there two implementations of the same function? | Look for copies in `src/`, especially `.ino` and `.cpp` versions of the same program. |
| Missing port | Does the list change when the board is connected? | Try another data cable and check whether the operating system detects the device. |
| Port busy | Is another monitor or program using the port? | Close the program holding the connection and try uploading again. |
| `Permission denied` on the port, on Linux | Does your user account have access to the device? | Check the `udev` rules and the group that owns the port. Reconnect the board after applying the rules. |
| Upload fails while connecting | Are the board, port, and protocol correct? | Restore the default options and check the procedure for entering upload mode on that model. |
| Unreadable characters | Does the monitor's rate match the program's rate? | Adjust `monitor_speed` or open the monitor with `-b {rate}`. |
| No monitor output | Does the uploaded program send messages through this port? | Check the port and the uploaded environment. If the message appears only at startup, reset the board with the monitor open. |
| Old program still running | Did the last command build only, or did it also upload? | Select the correct board and run `pio run -e {environment} -t upload`. |

---

# Sources

- PLATFORMIO LABS. *PlatformIO Docs: Get Started*. \[N. p.\], 2026. Available at: [https://docs.piolabs.com/get-started](https://docs.piolabs.com/get-started). Accessed: Dec. 18, 2026.
- PLATFORMIO LABS. *PlatformIO Docs: CLI Reference*. \[N. p.\], 2026. Available at: [https://docs.piolabs.com/reference/cli](https://docs.piolabs.com/reference/cli). Accessed: Dec. 18, 2026.
- PLATFORMIO LABS. *PlatformIO Docs: Project Configuration*. \[N. p.\], 2026. Available at: [https://docs.piolabs.com/reference/platformio-ini](https://docs.piolabs.com/reference/platformio-ini). Accessed: Dec. 18, 2026.
- PLATFORMIO LABS. *PlatformIO Docs: Boards*. \[N. p.\], 2026. Available at: [https://docs.piolabs.com/hardware/boards](https://docs.piolabs.com/hardware/boards). Accessed: Dec. 18, 2026.
- PLATFORMIO LABS. *PlatformIO Docs: Library Management*. \[N. p.\], 2026. Available at: [https://docs.piolabs.com/guides/libraries](https://docs.piolabs.com/guides/libraries). Accessed: Dec. 18, 2026.
- BLANCHON, Benoît. *ArduinoJson 7: Documentation*. \[N. p.\], 2026. Available at: [https://arduinojson.org/v7/](https://arduinojson.org/v7/). Accessed: Dec. 18, 2026.
- ESPRESSIF SYSTEMS. *Esptool Documentation: ESP32*. \[N. p.\], \[n. d.\]. Available at: [https://docs.espressif.com/projects/esptool/en/latest/esp32/](https://docs.espressif.com/projects/esptool/en/latest/esp32/). Accessed: Dec. 18, 2026.
