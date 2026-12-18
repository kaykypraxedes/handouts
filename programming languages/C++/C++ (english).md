```
 .´‾‾‾‾‾‾‾`.
/     _____|    _       _ 
▏   /         _| |_   _| |_ 
▏   ▏        |_   _| |_   _|
▏   \          |_|     |_|  
\     ‾‾‾‾‾|
 `.______.´
```

**Author: Kayky Moreira Praxedes**

---

# Contents

- [0. Basic Language Characteristics](#0-basic-language-characteristics)
- [1. Language Fundamentals](#1-language-fundamentals)
- [2. Object-Oriented Programming](#2-object-oriented-programming)
- [3. Memory, Lifetime, and Resources](#3-memory-lifetime-and-resources)
- [4. Preprocessing, Compilation, and Linking](#4-preprocessing-compilation-and-linking)
- [Appendix A. Introduction to Templates](#appendix-a-introduction-to-templates)
- [Sources](#sources)

---

# 0. Basic Language Characteristics

> This guide uses **C++20** as its reference.

C++ is a general-purpose language used in applications and components close to the hardware. It combines functions, classes, and control structures with operations on memory addresses and binary representations.

## Paradigms:

C++ is a **multiparadigm language**: it allows different ways of organizing a program to be combined. In **imperative programming**, instructions modify the state of the program, represented by the values stored in memory.

```cpp
int balance{100};
balance = balance + 50;  // 150.
balance = balance - 30;  // 120.
```

In **procedural programming**, operations are grouped into reusable functions, such as an average calculation applied to different values. **Structured programming** organizes the flow through sequence, selection, and iteration, such as when checking a purchase or going through an inventory.

**Object-oriented programming** allows data and operations to be combined into custom types, such as an account with a balance and deposit and withdrawal operations. **Generic programming** allows tools to be written for different types, like a single structure for storing integers or products.

These approaches can coexist. A simple function does not need to belong to a class, and creating a class does not require building an inheritance hierarchy.

## Relationship with C:

C++ preserves much of C's syntax and tools, but the languages have their own rules. A valid C program may require adjustments to compile or retain the same behavior in C++.

Their shared fundamentals remain useful: conditionals, loops, bitwise operations, and free functions are part of the language. At the same time, references, classes, and automatic resource management offer other ways of solving problems.

> Features inherited from C are neither automatically faster nor prohibited in C++. The choice depends on the problem, the interfaces used, and measurements when performance matters. The examples favor common C++ tools.

## Typing:

C++ is **statically typed**: types are known at compile time and guide the interpretation of data and the validation of operations. The language supports **implicit** (automatic) and **explicit** (specified in the code) conversions.

```cpp
int quantity{3};
double price{12.50};
double total = quantity * price;  // 37.50.
```

In the multiplication, the value of `quantity` is converted to `double` (the variable remains an `int`). Conversions can lose information or produce unexpected results.

> Deducing a type with `auto` does not make typing dynamic: the compiler determines the type, which remains the same at runtime.

## Level of Abstraction:

Functions, classes, and libraries allow programming without describing each CPU instruction. At the same time, C++ provides access to addresses, bits, and memory organization. A variable name identifies an object; pointers also allow working with its address.

A tool can hide details without taking control away from the program. For example, an object can manage an area of memory without requiring every piece of code that uses it to repeat the cleanup procedure.

> Being close to the hardware does not mean unrestricted access to memory: under an operating system, the program remains subject to the permissions and limits of its process.

## Compilation and Execution:

In typical use, `.cpp` files are translated by the **compiler**, and the **linker** combines the parts needed for the executable. This translation must be repeated after changes to the source code for them to appear in the running program.

> **GCC**, used through `g++`, is one of the available tools. Preprocessing, compilation, and linking will be covered in more depth in the corresponding chapter.

### Performance:

Control over data and memory, combined with compiler optimizations, allows efficient programs to be built. Performance also depends on the algorithm, implementation, and hardware (the language alone does not guarantee speed).

An abstraction does not necessarily add runtime work: the compiler may simplify or eliminate part of its implementation. Other choices have costs, such as dynamic allocations and certain forms of polymorphism.

### Portability:

Standard-compliant code can be recompiled for different platforms, but the executable usually depends on the target architecture and system. Type sizes, representations, and system-specific features also limit portability.

## Memory Management:

C++ combines **automatic** storage, as in ordinary local variables, and **dynamic** storage, whose period of use may extend beyond the block that requested it. An object can manage the responsibility for releasing a dynamic allocation.

This link between a resource and an object's lifetime is the basis of **RAII**: when the object's lifetime ends, it performs the cleanup for which it is responsible. Smart pointers apply this idea to managing objects accessed through pointers.

> RAII is not garbage collection and is not limited to memory: it can also manage files and other resources. Its operation will be covered after classes, construction, and destruction.

## Main Applications:

- **Systems and tools:** system components, compilers, databases, and libraries.
- **Embedded systems:** devices with limited resources or peripheral interaction.
- **Applications and games:** general-purpose programs, interfaces, and graphics engines.
- **High performance:** simulations and processing that require control over operation and memory costs.

## Notable Features:

- **Classes and objects:** building types with their own data, operations, and rules.
- **References and pointers:** accessing existing objects without necessarily copying them.
- **Resource management:** construction, destruction, and release tied to object lifetime.
- **Bitwise operations:** manipulating the binary representation of integers.
- **Standard library:** input and output, text, data structures, algorithms, and other tools.
- **Generic programming:** creating tools parameterized by types and other arguments.
- **Preprocessing and compilation:** including files, selecting code sections, and performing checks before execution.

---

# 1. Language Fundamentals

> This chapter covers programming fundamentals and their particularities in C++.

Complete programs include `main` and the headers. In code snippets, statements go inside a function, while function and namespace definitions go outside it. Input and output examples assume `<iostream>`, and those using `std::string` also assume `<string>`. Separate snippets are independent unless stated otherwise.

## Program Structure:

In conventional programs running on an operating system, **`main`** is the entry point defined by the language. The `#include` directive incorporates a header during preprocessing. The `<iostream>` header provides input and output facilities.

```cpp
#include <iostream>

int main() {                                        // Returns int, no parameters.
    int quantity{5};                                // Initial value.
    quantity += 2;                                  // Adds two units.
    std::cout << "Quantity: " << quantity << '\n';  // Quantity: 7.
    /* Block comment,
       which can span multiple lines. */
    return 0;                               // Successful termination.
}
```

In `std::cout`, `std` is the standard library's **namespace**, and `::` indicates where to look for `cout`. The `<<` operator sends values to the output, including the newline character `'\n'`.

The braces of `main` delimit a **block** of statements. The braces in `quantity{5}`, on the other hand, specify the variable's initial value. A semicolon terminates declarations and statements such as assignments, calls, and returns.

Comments beginning with `//` end at the newline. The `/*` and `*/` delimiters allow multiline comments, without nesting. Indentation makes the organization apparent, while syntax determines the blocks.

> Embedded environments without an operating system may use a different, implementation-defined startup procedure. In this chapter's programs, reaching the end of `main` is equivalent to returning zero.

### Basic Compilation:

With the code saved in `program.cpp`, the commands below compile and run the program in a Linux terminal with GCC installed.

```sh
g++ -std=c++20 -Wall -Wextra -Wpedantic program.cpp -o program
./program
```

`-std=c++20` selects the language standard, `-Wall`, `-Wextra`, and `-Wpedantic` enable additional warnings and diagnostics, and `-o` sets the output name. The `g++` command also handles the usual linking with the C++ standard library.

> The absence of warnings does not guarantee that the program works correctly.

## Data Types and Variables:

The **type** determines the representable values and permitted operations. In `int quantity{5};`, `quantity` is the name of the **variable**, and `5` is the initial value of the object of type `int`.

### Basic Types:

| Type | Use | Example |
| --- | --- | --- |
| `char` | Integer type used for characters. | `char letter{'A'};` |
| `int` | Integers. | `int people{4};` |
| `float` | Single-precision floating point. | `float temperature{26.5f};` |
| `double` | Floating point, generally with greater precision. | `double price{12.50};` |
| `bool` | Boolean values (`true` and `false`). | `bool active{true};` |
| `void` | Absence of a return value. | `void show();` |

When converting to `bool`, zero becomes `false`, and any other number becomes `true`. By default, `std::cout` displays these values as `0` and `1`.

The `f` suffix indicates a `float` literal. Without a suffix, `26.5` is a `double`. Both have limited precision and may represent values approximately.

A `char` occupies one byte, normally eight bits. Sizes such as four bytes for `int` and `float` and eight for `double` are common, but depend on the implementation.

> An accented character, for example, may occupy several bytes in encodings such as UTF-8.

### Signed and Unsigned Integers:

`int` is equivalent to `signed int`, while `unsigned int` represents nonnegative values. `short`, `long`, and `long long` select other integer categories, and the word `int` may be omitted in these combinations.

```cpp
int balance{-20};
unsigned int quantity{20};
short small{100};
long population{1000000L};
long long counter{10000000000LL};
unsigned long capacity{500000UL};
```

Distinct types can have the same size. On some platforms, `long` and `int` occupy the same amount of memory. `char`, `signed char`, and `unsigned char` are different types (the signedness of `char` depends on the implementation).

### Literals and Special Characters:

A **literal** is the representation of a value directly in the code, such as `10`, `3.5`, `'A'`, or `"Text"`. Single quotes delimit a character literal, and double quotes delimit a string literal.

```cpp
int decimal{25}, hexadecimal{0x19}, octal{031}, binary{0b11001};  // All equal 25.
int million{1'000'000};                                           // Apostrophes separate groups of digits.
std::cout << "Name:\tAna\nPath: folder\\file\nMessage: \"Hello\"\n";
```

| Escape Sequence | Meaning |
| --- | --- |
| `\n` | Newline. |
| `\t` | Horizontal tab. |
| `\\` | Backslash. |
| `\"` | Double quote. |
| `\'` | Single quote. |
| `\0` | Null character, with value zero. |

> `'0'` represents the digit zero, and `'\0'` represents the null character. In C++, the ordinary literal `'A'` has type `char`. In C17, it has type `int`.

### Declaration, Initialization, and Assignment:

A **declaration** specifies the type and name of a variable, **initialization** provides its initial value, and a subsequent **assignment** modifies the existing object.

```cpp
int a;                     // Declaration without a defined initial value.
a = 10;                    // Assignment before the first read.
int b = 20, c = b;         // Initialization with =.
b = 30;                    // c remains 20.
int width(10);             // Initialization with parentheses.
int height{5};             // Initialization with braces.
int total{};               // For int, initializes to zero.
int area{width * height};  // 50.
```

An ordinary local variable such as `int a;` has an **indeterminate value** until it receives a value. Using it in a calculation before assignment causes **undefined behavior**, a situation in which the language does not specify the outcome of execution.

This guide favors braces because they reject **narrowing** conversions, in which the destination type may lose part of the information.

```cpp
int truncated = 3.8;       // Allowed: stores 3.
// int rejected{3.8};    // Invalid: conversion from double to int.
// bool rejected{5};     // Invalid: 5 is neither 0 nor 1.
double exact{3};          // The constant 3 is representable as double.
int number{3};
// double value{number};  // Invalid: number is not a constant expression.
```

> Integer variables with static storage duration, such as those defined outside functions, start at zero when they have no initializer. Classes may define their own initialization rules.

### Type Deduction with `auto`:

With `auto`, the compiler deduces the variable's type from its initializer. The type remains the same at runtime.

```cpp
auto quantity = 3;    // int.
auto price = 12.5;    // double.
auto text = "Hello";  // const char*, pointer to constant characters.
quantity = 4.9;       // Remains int and receives 4.
// auto undefined;     // Invalid: missing initializer.
```

### Constants with `const` and `constexpr`:

A `const` variable may receive a value calculated at runtime and does not allow subsequent assignments. For a variable, `constexpr` also requires an initializer that is a **constant expression**, evaluable at compile time.

```cpp
int quantity{5};
const int copy{quantity};
quantity = 8;                   // copy remains 5.
// copy = 8;                     // Invalid: copy is constant.
// constexpr int n{quantity};   // Invalid: quantity is a variable.

constexpr int rows{3}, columns{4};
constexpr int capacity{rows * columns};  // 12.
```

> A properly initialized `const int` can also participate in constant expressions. `const` alone does not require this possibility. `constexpr` functions will be revisited in the compilation chapter.

### Size with `sizeof`:

`sizeof` reports the size of a type or object in bytes. Its result has type `std::size_t`, an unsigned integer type provided by `<cstddef>`.

The expression `sizeof(char)` always yields `1`. If `int` occupies four bytes, both `sizeof(int)` and `sizeof number`, for a variable `int number{};`, yield `4`.

## Operators and Expressions:

An **expression** combines values and operations to produce a result. In `7 + 2`, the **operator** `+` acts on the **operands** `7` and `2`. Assignments and increments also modify the state of the program.

### Arithmetic and Conversions:

| Operator | Operation | Expression | Result |
| --- | --- | --- | --- |
| `+` | Addition | `7 + 2` | `9` |
| `-` | Subtraction | `7 - 2` | `5` |
| `*` | Multiplication | `7 * 2` | `14` |
| `/` | Division | `7 / 2` | `3` |
| `%` | Integer remainder | `7 % 2` | `1` |

> If both operands are integers, division discards the fractional part toward zero. For example, `-7 / 2` produces `-3`. The destination type does not retroactively change the operation.

**Implicit** conversions follow the language rules. The `static_cast<type>(expression)` operator allows conversions such as the numerical ones below to be specified explicitly.

```cpp
int sum{15}, elements{2};
double a = sum / elements;                      // 7.0.
double b{static_cast<double>(sum / elements)};  // 7.0.
double c{static_cast<double>(sum) / elements};  // 7.5.
double d{15 / 2.0};                             // 7.5.
int integer_part{static_cast<int>(8.9)};        // 8.
```

> In `a`, the integer result is implicitly converted to `double`. In `b`, `static_cast` makes the same conversion explicit. To obtain $7.5$, the conversion must take place before division, as in `c`.

Mixing signed and unsigned integers can also change the result of a comparison.

```cpp
int balance{-1};
unsigned int limit{10};
bool result{balance < limit};  // false: -1 becomes the largest unsigned int.
```

> Integer division by zero, remainder by zero, and signed integer overflow cause undefined behavior. Unsigned integers follow modular arithmetic. Adding one to the largest `unsigned int` produces zero.

> The `(type) expression` conversion syntax inherited from C is also available. C++'s named casts make the intent clearer. An explicit conversion does not guarantee that the destination can represent the value.

### Assignment and Updates:

`=` assigns a value. Compound operators combine calculation and update. `++` and `--` add or subtract one. The **postfix** form produces the value before the change, and the **prefix** form produces the updated value.

```cpp
int balance{100};
balance += 20;  // Equivalent here to balance = balance + 20.
balance -= 10;  // 110.
balance *= 2;   // 220.
balance /= 5;   // 44.
balance %= 7;   // 2.

int counter{5};
int previous{counter++};  // previous = 5, counter = 6.
int current{++counter};   // current = 7, counter = 7.
```

> `i++ + i++` modifies the same object without the necessary sequencing and causes undefined behavior. Separate updates make the order explicit.

### Comparisons, Logical Operations, and the Conditional Operator:

Comparisons between basic types produce a `bool`. The `==` operator checks equality, while `=` performs an assignment.

| Operators | Relation or Operation |
| --- | --- |
| `==`, `!=` | Equality and inequality. |
| `<`, `<=`, `>`, `>=` | Less than, less than or equal to, greater than, greater than or equal to. |
| `&&` | True when both conditions are true. |
| <code>\|\|</code> | True when at least one condition is true. |
| `!` | Inverts the logical result. |

```cpp
int age{20};
bool has_id{true};
bool entry_allowed{age >= 18 && has_id};  // true.
bool entry_denied{!entry_allowed};        // false.
bool alternative{age < 18 || !has_id};    // false.
int divisor{0};
bool result{divisor != 0 && 20 / divisor > 2};  // Does not perform the division.
```

`&&` and `||` use **short-circuit evaluation** in these expressions. The second condition is evaluated only when it is still needed to determine the result. This is why the last line avoids division by zero.

The **conditional operator** `condition ? value_if_true : value_if_false` evaluates only the selected alternative. In `int larger{a > b ? a : b};`, `larger` receives the greater of the two values.

> To test $0 \leq \text{value} \leq 10$, write `value >= 0 && value <= 10`. In `0 <= value <= 10`, the first comparison produces a Boolean, converted to `0` or `1` in the second comparison.

### Bitwise Operations:

Each bit can be visualized as a switch. The operators act on the positions in the representation of integer values.

| Operator | Operation |
| --- | --- |
| `&` | AND. Bits set in both operands. |
| <code>\|</code> | OR. Bits set in at least one operand. |
| `^` | XOR. Bits that differ. |
| `~` | Inverts all bits of the type used. |
| `<<`, `>>` | Left and right shifts. |

```cpp
unsigned int a{0b0110}, b{0b0011};  // 6 and 3.
unsigned int intersection{a & b};   // 0010 -> 2.
unsigned int bit_union{a | b};      // 0111 -> 7.
unsigned int different{a ^ b};      // 0101 -> 5.
unsigned int twice{a << 1};         // 1100 -> 12.
unsigned int half{a >> 1};          // 0011 -> 3.
a |= 0b0001;                        // Sets the last bit: a = 7.
a &= ~0b0010u;                      // Clears the second bit: a = 5.
```

The **mask** `~0b0010u` contains zero in the second position from the right and one in the others, preserving the other bits of `a`. The `u` suffix indicates an unsigned integer.

> `&` and `|` do not provide short-circuit evaluation. Shifts require a nonnegative count smaller than the width of the promoted operand. `~` also inverts the bits omitted in the abbreviated representation.

### Precedence and Grouping:

**Precedence** determines how operators are grouped. The expression `2 + 3 * 4` yields `14`, while `(2 + 3) * 4` yields `20`. The table summarizes the main operators from highest to lowest precedence.

| Group | Operators |
| --- | --- |
| Scope resolution | `::` |
| Postfix | Call `()`, subscript `[]`, members `.` and `->`, `x++`, `x--` |
| Unary | `++x`, `--x`, `+`, `-`, `!`, `~`, `&`, `*`, `sizeof` |
| Multiplicative | `*`, `/`, `%` |
| Additive | `+`, `-` |
| Shifts | `<<`, `>>` |
| Relational | `<`, `<=`, `>`, `>=` |
| Equality | `==`, `!=` |
| Bitwise AND | `&` |
| Bitwise XOR | `^` |
| Bitwise OR | <code>\|</code> |
| Logical AND | `&&` |
| Logical OR | <code>\|\|</code> |
| Conditional and assignment | `?:`, `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `^=`, <code>\|=</code>, `<<=`, `>>=` |
| Comma | `,` |

**Associativity** determines how operators of the same precedence are grouped. `a - b - c` corresponds to `(a - b) - c`, while `a = b = 0` corresponds to `a = (b = 0)`.

> Grouping does not generally determine evaluation order. In `f() + g()`, there is no guarantee which function is called first. To display a comparison, use parentheses in `std::cout << (a < b);`, because `<<` has higher precedence than `<`.

## Basic Input and Output:

A **stream** is a sequence of data read or written by the program. The `<iostream>` header provides `std::cin` for standard input and `std::cout` for standard output. In interactive execution, both are usually associated with the terminal.

### Output with `std::cout`:

`std::cout << value` sends a value to the output. The operation can be chained, and formatting takes the type of each argument into account, without requiring specifiers such as `%d` and `%f`.

```cpp
// std::setprecision requires <iomanip>.
int quantity{3};
double price{12.5};

std::cout << quantity << " units at " << price << '\n';            // 3 units at 12.5.
std::cout << std::fixed << std::setprecision(2) << price << '\n';  // 12.50.
```

With `std::fixed`, precision indicates the number of decimal places. With default formatting, it indicates the maximum number of significant digits. The setting remains in the stream until changed.

> Between integers, `<<` shifts bits. With `std::cout`, it inserts data into the stream. Operator overloading will be introduced in the OOP chapter.

> `std::endl` adds a newline and requests a stream flush. To simply separate lines, `\n` is usually enough.

### Input with `std::cin`:

`std::cin >> variable` attempts to read and convert a value for the destination. This operation is called **extraction** and already receives access to the variable, eliminating the need for the `&` used in ordinary calls to `scanf` in C.

```cpp
#include <iostream>

int main() {
    int age{};
    double height{};
    char option{};
    std::cout << "Age, height, and option:\n";

    if (!(std::cin >> age >> height >> option)) {
        std::cout << "Invalid input.\n";
        return 1;
    }

    std::cout << "Age: " << age << "; height: " << height
              << "; option: " << option << '\n';
    return 0;
}
```

With `20 1.75 A`, all three reads succeed. With `20 tall A`, reading `height` fails and the `if` ends the program. To try again, the stream state must be restored and the invalid input discarded.

> By default, these extractions skip leading whitespace, even when reading a `char`. A numeric read may also consume only a prefix, such as reading `12` from `12abc` and leaving `abc` pending.

## Conditional Structures:

### `if`, `else if`, and `else`:

`if` executes a block when its condition is true. `else` handles the opposite case. In a chain, the first satisfied test selects its block and the others are skipped.

```cpp
int grade{5};
if (grade >= 6) {
    std::cout << "Passed.\n";
} else if (grade >= 4) {
    std::cout << "Retake.\n";  // Branch executed for grade 5.
} else {
    std::cout << "Failed.\n";
}
```

> Without braces, only the next statement belongs to the branch. C++ also allows initialization before the condition, as in `if (int twice = grade * 2; twice >= 10) { ... }`. The name remains available in the branches of that `if`.

### `switch case`:

`switch` selects an entry point based on an integer or enumeration value. `case` labels use constant expressions. The optional `default` label handles unmatched values. `break` exits the `switch`.

```cpp
int option{2};
switch (option) {
    case 1:
        std::cout << "Register.\n";
        break;
    case 2:
        std::cout << "Look up.\n";
        break;
    case 3:
    case 4:  // Two options share the action.
        std::cout << "Administrative operation.\n";
        break;
    default:
        std::cout << "Unknown option.\n";
        break;
}
// Look up.
```

Without a break, execution continues into the following statements (fall-through). A `case` label does not create a block of its own. To declare and initialize local variables in a branch, its contents can be enclosed in braces.

> `switch` does not directly compare strings or floating-point values. When continuing from one branch to another is intentional, `[[fallthrough]];` can document it before the next label.

## Loop Structures:

### `while` and `do while`:

An **iteration** corresponds to one execution of a loop body. `while` tests the condition before the body and may not execute it. `do while` tests afterward, guaranteeing an initial execution.

```cpp
int counter{5};
while (counter < 3) {
    std::cout << counter++ << '\n';  // Not executed.
}
std::cout << "After while: " << counter << '\n';  // 5.

counter = 5;
do {
    std::cout << counter++ << '\n';  // 5.
} while (counter < 3);
std::cout << "After do while: " << counter << '\n';  // 6.
```

> The `;` after the condition is part of the `do while` syntax.

### `for`:

`for (initialization; condition; update)` executes the initialization once, tests before the body, and updates after each iteration. A variable declared in the header has scope restricted to the loop.

```cpp
for (int i{0}; i < 4; i++) {
    std::cout << i << ' ';
}
std::cout << '\n';  // 0 1 2 3.

int i{};  // Can also be declared before the loop.
for (i = 10; i >= 0; i -= 5) {
    std::cout << i << ' ';
}
std::cout << '\n';  // 10 5 0.
```

Each of the three parts may be omitted. Without a condition, the test is considered true. In `for (;;) { break; }`, the loop ends through `break`.

### `break` and `continue`:

`break` exits the innermost loop or `switch` containing it. `continue` skips the rest of the current iteration. In `for`, execution proceeds to the update and test. In `while` and `do while`, it proceeds to the test.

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

> `goto` also allows jumping to a label in the same function, with restrictions to prevent improperly bypassing initializations. For common decisions and loops, the preceding structures make the execution path clearer.

## Data Groups:

### Arrays:

An **array** groups elements of the same type in consecutive positions, like equal-sized compartments numbered starting at zero. A four-element array has indices from `0` to `3`.

```cpp
int grades[4]{8, 7, 9, 6};
int deduced[]{10, 20, 30};  // Deduced size: 3.
int partial[5]{1, 2};       // {1, 2, 0, 0, 0}.
int zeroed[5]{};            // All receive zero.
int undefined[5];           // Ordinary local array: indeterminate values.
grades[1] = 10;
std::cout << grades[0] << ' ' << grades[1] << '\n';  // 8 10.
// grades = {1, 2, 3, 4};  // Invalid: whole-array assignment is not allowed.
```

A partial initializer also initializes the remaining positions (for integers, they receive zero). After creation, elements can be modified individually. Out-of-bounds accesses cause undefined behavior.

The size of a local array in this form must be a positive constant expression. `constexpr int size{4};` allows declaring `int values[size]{};`. When the quantity is known only at runtime, one alternative is `std::vector`, introduced in the memory chapter.

The `std::size` function, available in `<iterator>`, reports the number of elements in the array. The example uses `std::size_t`, declared in `<cstddef>`, for indices.

```cpp
int grades[]{8, 7, 9, 6};
const std::size_t quantity{std::size(grades)};
int sum{0};

for (std::size_t i{0}; i < quantity; i++) {
    sum += grades[i];
}

double average{static_cast<double>(sum) / quantity};
std::cout << average << '\n';  // 7.5.
```

> For the array itself, `sizeof grades / sizeof grades[0]` also provides the element count. If each integer occupies four bytes, the calculation is $\frac{16\,\text{bytes}}{4\,\text{bytes}} = 4$. This calculation does not apply to a pointer or a parameter adjusted to a pointer.

### Range-Based `for`:

The `for` iterates over the elements of a compatible group without manually managing the index. Each iteration below receives a copy of the grade.

```cpp
int grades[]{8, 7, 9, 6};
for (int grade : grades) {
    std::cout << grade << ' ';  // 8 7 9 6.
}
```

### Matrices:

A matrix can be represented as an array of arrays. In `matrix[row][column]`, the first index selects a row and the second an element within it. Rows follow one another contiguously in memory.

```cpp
int matrix[][3]{
    {1, 2, 3},
    {4, 5, 6}
};

std::cout << matrix[1][2] << '\n';  // 6.
for (int row{0}; row < 2; row++) {
    for (int column{0}; column < 3; column++) {
        std::cout << matrix[row][column] << ' ';
    }
    std::cout << '\n';
}
```

The first dimension can be deduced from the initializer. The remaining dimensions define the organization of each composite element. In the example, the matrix has two rows of three elements.

### Strings:

A **`std::string`** is an object that stores a sequence of characters and manages the space required. The `<string>` header provides this type, which allows text to be assigned, compared, and joined directly.

```cpp
std::string name{"Ana"};
std::string copy{name};
copy[0] = 'I';                                    // copy = "Ina", name = "Ana".
std::string message{"Hello, " + name};            // "Hello, Ana".
name += " Silva";                                 // "Ana Silva".
bool equal{name == "Ana Silva"};                  // true.
std::cout << name << ' ' << name.size() << '\n';  // Ana Silva 9.
```

The dot provides access to the object's operations. `size()` counts `char` elements, which may differ from the number of visible letters. `empty()` checks whether the text is empty. `sizeof name` measures the storage of the object itself in bytes.

> The presence of a `std::string` enables concatenation with `+` in the example. The expression `"Hello" + "Ana"` is invalid.

For the input `Ana Silva`, `std::cin >> name` reads only `Ana`. The `std::getline` function reads the entire line and discards the newline.

```cpp
std::string name{};
if (std::getline(std::cin, name)) {
    std::cout << "Hello, " << name << "!\n";  // Hello, Ana Silva!
}
```

> After a read with `>>`, the newline may remain pending and cause the next `getline` to obtain an empty line. `std::getline(std::cin >> std::ws, name)` discards leading whitespace before reading, including blank lines.

### Strings as Character Arrays:

Text can also be represented as in C, using a `char` array terminated by `'\0'`. The terminator occupies an additional position and indicates where the text ends for operations that follow this convention.

```cpp
char name[]{"Ana"};  // {'A', 'n', 'a', '\0'}: four elements.
name[0] = 'I';
std::cout << name << '\n';  // Ina.
// name = "Bia";           // Invalid: whole-array assignment.
```

In this representation, `=` does not copy the entire array, and `==` between two arrays does not compare their contents. `std::string` will be the usual choice in examples that need to manipulate text.

> The literal `"Ana"` cannot be modified. In the example, its characters initialize a separate, modifiable array. A missing terminator in an array passed as text to `std::cout` can cause reads beyond its bounds.

### `struct`:

A `struct` groups members of possibly different types, each with its own storage, like a record with a code, name, and price. The definition describes the type, and the `.` operator selects a member of the object.

```cpp
struct Product {
    int code{};
    std::string name{};
    double price{};
};

Product product{10, "Notebook", 15.50};
Product empty{};  // code = 0, name is empty, price = 0.0.
Product other{.code = 11, .name = "Pencil", .price = 2.0};
Product copy{product};
copy.price = 20.0;
std::cout << product.name << ' ' << product.price << '\n';  // Notebook 15.5.

Product stock[]{product, other};
stock[1].price = 2.50;
std::cout << stock[1].name << ' ' << stock[1].price << '\n';  // Pencil 2.5.
```

In C++, the name `Product` already identifies the type without repeating `struct` or creating a `typedef`. Members can have default initializers. In these simple structures, copying and assignment copy the members, including the contents of `std::string`.

> Initialization with member names is available starting with C++20 for aggregates like this one. The names must follow declaration order, although members may be omitted. A `struct` can also have member functions, introduced in the next chapter.

### `enum class`:

Enumerations define a type with named values, such as equipment states. `enum class` keeps the names within the enumeration's scope and does not implicitly convert them to integers.

```cpp
enum class Status { Off, On, Standby };
Status status{Status::On};
bool on{status == Status::On};       // true.
int code{static_cast<int>(status)};  // 1.
// status = 1;                         // Invalid: int is not Status.
```

Without an explicit value, the first enumerator receives zero and subsequent ones receive the previous value plus one. In `enum class Code { Success = 0, ReadError = 10, WriteError };`, the value of `WriteError` is `11`.

> The `enum` without `class`, similar to C's, is also available and has less restrictive scope and conversion rules. Converting an integer to an enumeration does not guarantee that the result corresponds to one of the declared names.

### `union`:

The members of a `union` share storage, like a compartment that can hold different formats of content, used one at a time.

```cpp
union Value {
    int integer;
    double decimal;
};

Value value{};
value.integer = 10;
std::cout << value.integer << '\n';  // 10.
value.decimal = 3.5;
std::cout << value.decimal << '\n';  // 3.5.
```

Its size accommodates the largest member and alignment requirements. The last write makes `decimal` the **active member**. Reading `integer` at that point to try to convert `3.5` to `3` causes undefined behavior.

> Members such as `std::string` require additional care with construction and destruction in a `union`.

## References and Pointers:

### References:

A **reference** acts as another name for an object. It must be initialized and remains bound to the same object. `const int&` allows only read access to it through that reference.

```cpp
int number{10};
int copy{number};
int& reference{number};
const int& reading{number};

reference = 20;
std::cout << reading << ' ' << copy << '\n';  // 20 10.
// reading = 30;  // Invalid: read-only access.

int other{30};
reference = other;  // Copies 30 to number.
other = 40;
std::cout << number << ' ' << reference << '\n';  // 30 30.
```

> A reference to an existing object becomes invalid when that object ceases to exist. In the local declaration `const int& value{42};`, the temporary's lifetime is extended to the end of the reference's lifetime. `int& value{42};` would be invalid.

In a range-based `for`, `auto grade` copies each element, `auto& grade` allows modifying it, and `const auto& grade` allows reading it without copying.

```cpp
int grades[]{8, 7, 9, 6};
for (auto& grade : grades) {
    grade++;
}
for (const auto& grade : grades) {
    std::cout << grade << ' ';  // 9 8 10 7.
}
```

### Pointers:

A **pointer** can store the address of an object. The expression `&number` obtains its address, and `*pointer` accesses the pointed-to object, an operation called **dereferencing**.

```cpp
int number{10};
int* pointer{&number};
*pointer = 20;  // Modifies number.

int other{30};
pointer = &other;  // Now points to other.
*pointer = 40;
std::cout << number << ' ' << other << '\n';  // 20 40.

pointer = nullptr;  // No target.
if (pointer != nullptr) {
    std::cout << *pointer << '\n';  // Not executed.
}
```

| Feature | Reference | Pointer |
| --- | --- | --- |
| Initialization | `int& r{number};` | `int* p{&number};` |
| Modifying the integer | `r = 20;` | `*p = 20;` |
| Changing the target | Fixed binding. | `p = &other;` |
| No target | There is no valid null reference. | `p = nullptr;` |
| Read-only access | `const int& r{number};` | `const int* p{&number};` |
| Accessing a structure member | `r.member` | `p->member`, equivalent to `(*p).member` |

Copying a pointer copies the address. Dereferencing a null pointer or accessing an object that no longer exists causes undefined behavior. Testing for `nullptr` does not prove that the object still exists.

## Functions:

A **function** groups operations under a name and specifies inputs and a return value, like a tool with a defined interface. **Parameters** are the variables in the definition, and **arguments** are the expressions supplied in the call.

### Return Values, Prototypes, and Pass by Value:

A **prototype** declares the name, return type, and parameter types before use. The definition may come afterward. With **pass by value**, the parameter receives a copy of the supplied value.

```cpp
#include <iostream>

int increment(int value);  // Could also be int increment(int);

int main() {
    int number{10};
    int result{increment(number)};
    std::cout << number << ' ' << result << '\n';  // 10 11.
    return 0;
}

int increment(int value) {
    value++;
    return value;
}
```

The statement `return expression;` ends the function and provides its result. A `void` function returns no value and may end by reaching the end of its body or early with `return;`.

> In C++, `void function();` declares a function without parameters, as does `void function(void);`. In C17, the former declaration leaves the parameters unspecified. An ordinary non-`void` function must provide a result on paths that end normally, with the previously noted exception of `main`.

### Pass by Reference and by Pointer:

A `T&` parameter allows operating on the caller's object itself. `const T&` allows reading it without copying its data or modifying it through this reference. In this notation, `T` represents a type, such as `int` or `Student`.

```cpp
#include <iostream>
#include <string>

struct Student {
    std::string name{};
    double grade{};
};

void apply_bonus(Student& student, double bonus = 0.5) {
    student.grade += bonus;
    if (student.grade > 10.0) {
        student.grade = 10.0;
    }
}

void show(const Student& student) {
    std::cout << student.name << ": " << student.grade << '\n';
}

int main() {
    Student classroom[]{{"Ana", 8.0}, {"Bruno", 6.5}, {"Carla", 9.0}};

    for (auto& student : classroom) {
        apply_bonus(student);
    }
    for (const auto& student : classroom) {
        show(student);
    }
    return 0;
}
```

The group ends up with grades `8.5`, `7`, and `9.5`. If the first loop uses `auto student` or the function receives `Student student`, the bonus modifies a copy and the original grades remain `8`, `6.5`, and `9`.

The **default argument** `bonus = 0.5` allows the last argument to be omitted. The call `apply_bonus(student, 1.0)` uses `1.0` during that invocation. Default arguments appear to the right of required ones and, when there is a separate prototype, are usually specified only in it.

> The example assumes initial grades between zero and ten and nonnegative bonuses. Another part of the program could still execute `classroom[0].grade = 25.0;`. In the next chapter, encapsulation will allow these changes to be controlled.

A pointer parameter also allows access to the caller's object. The pointer is passed by value, so the function receives a copy of the address.

```cpp
void increment_if_present(int* value) {
    if (value != nullptr) {
        (*value)++;
    }
}
```

With `int number{10};`, the call `increment_if_present(&number);` increases `number` to `11`. The call `increment_if_present(nullptr);` ends without accessing an integer.

| Parameter | Common Use |
| --- | --- |
| `T value` | Receive a value of its own, especially for small types. |
| `T& value` | Access and possibly modify an existing object. |
| `const T& value` | Read an existing object without copying it. |
| `T* value` | Access an object by address, with the possibility of no target. |
| `const T* value` | Read by address without modifying the object through that access. |

> A pointer or reference to an ordinary local variable should not be returned, because it ceases to exist when leaving the function. Returning its value is permitted.

### Arrays as Parameters:

In a function parameter, `const int grades[]` is equivalent to `const int* grades`. The function receives a pointer to the first element of the array and needs to obtain the element count separately.

```cpp
// Requires <cstddef>.
int sum_grades(const int grades[], std::size_t quantity) {
    int sum{0};
    for (std::size_t i{0}; i < quantity; i++) {
        sum += grades[i];
    }
    return sum;
}
```

For `int grades[]{8, 7, 9, 6};`, calling `sum_grades(grades, std::size(grades))` yields `30`. Inside the function, `std::size(grades)` would be invalid, and `sizeof grades` would measure the pointer's size.

### Function Overloading:

**Overloading** allows the same name to be used for functions with different parameter lists. The compiler selects the applicable alternative based on the arguments of the call.

```cpp
int add(int a, int b) {
    return a + b;
}

double add(double a, double b) {
    return a + b;
}
```

| Call | Selected Function | Result |
| --- | --- | --- |
| `add(2, 3)` | `add(int, int)` | `5` |
| `add(2.5, 3.5)` | `add(double, double)` | `6.0` |
| `add(2, 3.5)` | No uniquely best alternative. | Ambiguity error. |

Functions can differ in the number or types of parameters. Changing only the return type or parameter names does not create an overload.

### Recursion:

A **recursive** function calls itself, directly or through other functions, reducing the problem until a termination condition called the **base case** is reached.

```cpp
unsigned int factorial(unsigned int n) {
    if (n <= 1) {
        return 1;
    }
    return n * factorial(n - 1);
}
```

The call `factorial(5)` depends on `factorial(4)` and so on until `factorial(1)`. As the calls return, the results are combined, producing $5 \times 4 \times 3 \times 2 \times 1 = 120$.

> Each call has its own parameters and ordinary local variables. Excessive depth may exhaust resources, and large results may exceed the type's range. The example is intended for small values.

## Lambda Expressions:

A **lambda expression** defines an operation at the point of use. The object created, called a **closure**, has its own type, can store data, and can be called like a function.

> Lambdas are widely used as **anonymous functions**. Imagine an operation that is repeated several times within a function but has no use anywhere else in the program. A lambda can be created within that function, avoiding both code repetition and cluttering the global scope with functions intended for local use only.

```cpp
auto average = [](int a, int b) -> double { return (a + b) / 2.0; };
auto add = [](auto a, auto b) { return a + b; };

std::cout << average(7, 8) << '\n';  // 7.5.
std::cout << add(2, 3.5) << '\n';    // 5.5.
```

In `[captures](parameters) -> type { body }`, `-> type` can be omitted so the compiler deduces the return type. The `auto` before the variable name deduces the closure's type.

> Using `auto` in the parameters makes the lambda **generic**. In `add(2, 3.5)`, the compiler deduces `int` for `a` and `double` for `b` through a mechanism related to the templates in Appendix A.

### Captures by Value and by Reference:

A **capture** allows local variables external to the lambda to be used. Captures are established when the object is created, and arguments are supplied with each call.

```cpp
int minimum{6};
auto by_value = [minimum](int grade) { return grade >= minimum; };
auto by_reference = [&minimum](int grade) { return grade >= minimum; };

minimum = 7;
std::cout << by_value(6) << '\n';      // 1: retains the copy with value 6.
std::cout << by_reference(6) << '\n';  // 0: observes the current value, 7.
```

| Capture | Behavior |
| --- | --- |
| `[]` | No captures. |
| `[x]` | Captures `x` by value. |
| `[&x]` | Captures `x` by reference. |
| `[=]` | Captures the required local variables by value. |
| `[&]` | Captures the required local variables by reference. |
| `[x, &y]` | Captures `x` by value and `y` by reference. |
| `[=, &x]` | Captures `x` by reference and the other required variables by value. |
| `[&, x]` | Captures `x` by value and the other required variables by reference. |

> Capturing by reference does not extend the object's lifetime. If a function returns a lambda that captures an ordinary local variable by reference, accessing that variable after the return causes undefined behavior.

### Lambdas as Arguments:

The `std::ranges::count_if` function, available in `<algorithm>` since C++20, counts elements that satisfy a condition. With the previous lambdas, simply change the argument to change the passing criterion.

```cpp
int grades[]{8, 5, 9, 6, 4};
std::cout << std::ranges::count_if(grades, by_value) << '\n';      // 3: 8, 9 and 6.
std::cout << std::ranges::count_if(grades, by_reference) << '\n';  // 2: 8 and 9.
```

### Capturing `this`:

> The `this` pointer and instance methods will be introduced in the Object-Oriented Programming chapter.

In an instance method, `[this]` captures the pointer to the original object. Since C++17, `[*this]` allows a copy of the object to be captured.

```cpp
struct Assessment {
    int minimum{6};

    auto criterion() const {
        return [this](int grade) { return grade >= minimum; };
    }
};

Assessment assessment{};
auto passed = assessment.criterion();
assessment.minimum = 7;
std::cout << passed(6) << '\n';  // 0.
```

With `[this]`, the lambda reads `this->minimum`, which has changed to `7`. With `[*this]`, the copy would retain `6` and the output would be `1`.

> Capturing `this` does not extend the original object's lifetime. Accessing its members through this pointer after the object's destruction causes undefined behavior.

### Modifying Copies with `mutable`:

By default, the lambda treats captured copies as constant. `mutable` allows them to be modified and the changes to be retained between calls to the same object.

```cpp
int counter{0};
auto next = [counter]() mutable { return ++counter; };

std::cout << next() << '\n';   // 1.
std::cout << next() << '\n';   // 2.
std::cout << counter << '\n';  // 0.
```

With `[&counter]`, the increment would modify the original variable and would not require `mutable`.

## Scopes and Name Organization:

### Scope and Shadowing:

**Scope** determines where a name can be used. A local variable is available from its declaration to the end of the block, including nested blocks, subject to any declarations that hide its name. The outermost scope is called **global scope**.

```cpp
#include <iostream>

int total{100};

int main() {
    int quantity{5};
    {
        int quantity{2};                // Shadows the outer name.
        std::cout << quantity << '\n';  // 2.
    }
    std::cout << quantity << ' ' << total << '\n';  // 5 100.
    return 0;
}
```

**Shadowing** makes the name identify the innermost declaration without removing the outer object. Scope indicates where the name can be used, while lifetime indicates how long the object exists.

### `namespace`:

A **namespace** groups declarations under a name, like folders that allow files with identical names to be organized. The `::` operator selects a name within this group.

```cpp
namespace measurements {
    constexpr double pi{3.141592653589793};

    double circle_area(double radius) {
        return pi * radius * radius;
    }
}

using measurements::circle_area;  // Makes the individual name available.
namespace med = measurements;     // Alias for the namespace.
```

The calls `measurements::circle_area(2.0)`, `circle_area(2.0)`, and `med::circle_area(2.0)` produce the same result, approximately $12.5664$.

> `using namespace std;` allows names throughout that namespace to be looked up without writing `std::`, but it can cause conflicts and make their origin less clear. The examples keep the prefix explicit. `::name`, without another name to the left, looks in the global scope.

### Aliases with `using` and `typedef`:

`using Name = Type;` creates an alternative name for an existing type, without creating a different type or modifying its storage. For example, `using Counter = unsigned long;` allows declaring `Counter accesses{0};`.

The equivalent declaration with `typedef` is `typedef unsigned long Counter;`.

---

# 2. Object-Oriented Programming

**Object-Oriented Programming** (OOP) allows a program to be organized around objects with their own characteristics and behaviors. A bank account, for example, has a balance and supports operations such as deposits and withdrawals.

In C++, creating these objects involves defining custom types that can be used alongside free functions and other features introduced in the previous chapter.

## Classes and Objects:

A **class** defines a data type through its members. Members that store data are called **attributes** (or data members), while functions belonging to the class are called **methods** (or member functions).

An **object** of a given class is an **instance** of that class. The class can be compared to a blank registration form, while each completed form corresponds to an object with its own data.

In the previous chapter, the `Student` structure stored a student's name and grade, while an external function applied the bonus. This operation can also belong to the structure itself:

```cpp
#include <iostream>
#include <string>

struct Student {
    std::string name{};
    double grade{};

    void apply_bonus(double bonus) {
        grade += bonus;
        if (grade > 10.0) {
            grade = 10.0;
        }
    }
};

int main() {
    Student ana{"Ana", 8.0};
    Student bruno{"Bruno", 6.5};

    ana.apply_bonus(0.5);

    std::cout << ana.grade << '\n';    // 8.5.
    std::cout << bruno.grade << '\n';  // 6.5.
    return 0;
}
```

The call `ana.apply_bonus(0.5)` uses the attributes of `ana`. Although both objects have the same method, each retains its own grade.

Inside an ordinary member function, **`this`** is a pointer to the object on which the function was called. Thus, in the example, `grade += bonus;` is equivalent to `this->grade += bonus;`.

Explicit use of `this` also makes it possible to distinguish an attribute from a parameter with the same name:

```cpp
// Inside Student.
void change_name(const std::string& name) {
    this->name = name;
}
```

In C++, both `struct` and `class` define classes and support attributes, methods, constructors, and inheritance. The difference lies in the **default access** of members and inheritance.

| Declaration | Default Member Access | Default Inheritance |
| --- | --- | --- |
| `struct` | Public | Public |
| `class` | Private | Private |

By convention, `struct` is often used to group publicly accessible data, while `class` is common for types that control access to their members.

### Constructors and Destructors:

A **constructor** is a special member function used when initializing an object. It has the same name as the class and declares no return type. A class may have several constructors, distinguished by their parameters.

```cpp
#include <iostream>
#include <string>

class Student {
public:
    std::string name{};
    double grade{};

    Student() = default;

    Student(const std::string& name, double grade)
        : name{name}, grade{grade} {}

    ~Student() = default;
};

int main() {
    Student a{};
    Student b{"Ana", 8.0};

    std::cout << a.grade << '\n';                   // 0.
    std::cout << b.name << ' ' << b.grade << '\n';  // Ana 8.
    return 0;
}
```

A **default constructor** can be called without arguments. In the example, `Student() = default;` requests the compiler's usual implementation of this constructor, which uses the attributes' initializers.

The second constructor receives the initial values. The part after `:` is the **member initializer list**. In `name{name}`, the first `name` identifies the attribute and the second identifies the parameter.

> Members are initialized before the constructor body executes, in the order in which they were declared in the class. The initializer list also allows constant attributes and references to be initialized.

```cpp
class Product {
public:
    const int code;
    double price;

    Product(int code, double price)
        : code{code}, price{price} {}
};
```

The `code` attribute must receive its value during initialization, since a subsequent assignment to a `const` object would be invalid.

A **destructor** is a special member function executed during the destruction of an object. Its name is the class name preceded by `~`, as in `~Student()`. It takes no arguments and declares no return type.

```cpp
#include <iostream>

class Example {
public:
    Example() {
        std::cout << "Object created.\n";
    }

    ~Example() {
        std::cout << "Object destroyed.\n";
    }
};

int main() {
    std::cout << "Start.\n";
    {
        Example object{};
        std::cout << "Inside the block.\n";
    }
    std::cout << "End.\n";
    return 0;
}
```

The output follows the lifetime of the local object:

```text
Start.
Object created.
Inside the block.
Object destroyed.
End.
```

> The compiler can automatically generate constructors and destructors when the class's conditions permit. Examples with `= default` make this possibility explicit. The use of destructors in managing memory and other resources will be covered in more depth in the next chapter.

## Abstraction and Encapsulation:

**Abstraction** consists of representing the relevant characteristics and operations of an entity, allowing it to be used without knowing all the details of its implementation.

**Encapsulation** groups related data and operations into a unit and allows access to its internal state to be controlled.

In a bank account, for example, the user can request a withdrawal by specifying the desired amount. Checking and updating the balance are the responsibility of the account. The user needs to know the available operations and their conditions of use, while internal details can remain hidden.

C++ offers three access specifiers:

| Specifier | Permitted Access |
| --- | --- |
| `public` | Any part of the program that has access to the object or class. |
| `private` | Members of the class itself and entities declared as friends. |
| `protected` | Class members, friend entities, and derived classes, subject to inheritance access rules. |

Each specifier remains in effect until the next access specifier or the end of the class.

In the `Student` example, the `apply_bonus` method limits the grade to ten, but a direct assignment such as `ana.grade = 25.0;` still allows this rule to be violated. A `Grade` type can be defined to control the permitted changes.

```cpp
#include <iostream>

class Grade {
private:
    double value_{};

public:
    bool set(double value) {
        if (value >= 0.0 && value <= 10.0) {
            value_ = value;
            return true;
        }
        return false;
    }

    bool apply_bonus(double bonus) {
        if (!(bonus >= 0.0)) {
            return false;
        }

        value_ += bonus;
        if (value_ > 10.0) {
            value_ = 10.0;
        }
        return true;
    }

    double value() const {
        return value_;
    }
};

int main() {
    Grade grade{};

    grade.set(9.5);
    grade.apply_bonus(1.0);
    std::cout << grade.value() << '\n';  // 10.

    bool accepts{grade.set(25.0)};
    std::cout << accepts << '\n';        // 0.
    std::cout << grade.value() << '\n';  // 10.

    // grade.value_ = 25.0;  // Invalid: private member.
    return 0;
}
```

The grade starts at zero. The `set` method accepts only values between zero and ten, while `apply_bonus` rejects negative bonuses and limits the result to the maximum allowed.

| Operation | Return Value | Grade after the Operation |
| --- | --- | --- |
| Object creation | — | `0.0` |
| `set(9.5)` | `true` | `9.5` |
| `apply_bonus(1.0)` | `true` | `10.0` |
| `set(25.0)` | `false` | `10.0` |
| `apply_bonus(-2.0)` | `false` | `10.0` |

The set of public operations constitutes the class's **interface**. The condition that must remain true for the object, in this case $0 \leq \text{grade} \leq 10$, is called its class **invariant**.

> Methods used to read and modify attributes are often called getters and setters, respectively. The class can also offer more specific operations, such as `apply_bonus`, or make certain attributes available for reading only.

> The `_` suffix in `value_` is a convention used to distinguish attributes from other variables. It has no special meaning in this declaration.

### Const Methods:

The `const` after the parameter list indicates that the method cannot modify ordinary attributes of the object through `this`. This qualification also allows the method to be called on constant objects.

```cpp
// Using the previously defined Grade class.
void show(const Grade& grade) {
    std::cout << grade.value() << '\n';  // Allowed.
    // grade.set(5.0);               // Invalid.
}
```

In `double value() const`, `const` qualifies access to the object. The return type remains `double`.

> Attributes declared with `mutable` are an exception to the modification restrictions of const methods. This feature can be used for auxiliary internal information, such as results stored for later queries.

## Composition and Inheritance:

Classes can be related by using other objects as components or by creating specialized types from existing types.

### Composition:

In **composition**, an object has other objects as members. Each component can have its own attributes, methods, and operating rules.

A student record, for instance, can combine a name and a grade. Management of the permitted values is concentrated in the `Grade` class.

```cpp
// Using the previously defined Grade class.
struct Student {
    std::string name{};
    Grade grade{};
};

Student student{"Ana"};

student.grade.set(8.0);
student.grade.apply_bonus(0.5);

std::cout << student.name << ' '
          << student.grade.value() << '\n';  // Ana 8.5.
```

The expression `student.grade.value()` selects the `grade` member of `student` and calls that component's `value()` method.

Objects stored directly as members are constructed during the construction of the containing object and destroyed during its destruction.

### Inheritance:

**Inheritance** allows a class to be defined from another. The original class is called the **base class** (or superclass), and the specialized class is called the **derived class** (or subclass).

A derived class can add attributes and methods, as well as use inherited members according to the access rules.

```cpp
#include <iostream>
#include <string>

class Person {
private:
    std::string name_;

public:
    Person(const std::string& name)
        : name_{name} {}

    const std::string& name() const {
        return name_;
    }
};

class Student : public Person {
private:
    int enrollment_;

public:
    Student(const std::string& name, int enrollment)
        : Person{name}, enrollment_{enrollment} {}

    int enrollment() const {
        return enrollment_;
    }
};

int main() {
    Student student{"Ana", 123};

    std::cout << student.name() << '\n';        // Ana.
    std::cout << student.enrollment() << '\n';  // 123.
    return 0;
}
```

In `class Student : public Person`, `Student` publicly inherits from `Person`. The `name()` method is available in `Student`, and the `enrollment()` method adds an operation specific to that type.

In the initializer list, `Person{name}` calls the base class constructor. The base part is constructed before the derived class's own attributes. During destruction, the order is reversed.

The `name_` attribute still belongs to the `Person` part of the object, but direct access to it remains private. The methods of `Student` can read it through `name()`.

### Inheritance Access Specifiers:

The specifier used in inheritance determines how the base class's public and protected members are accessible in the derived class.

| Original Access in the Base | `public` Inheritance | `protected` Inheritance | `private` Inheritance |
| --- | --- | --- | --- |
| `public` | Public | Protected | Private |
| `protected` | Protected | Protected | Private |
| `private` | No direct access | No direct access | No direct access |

Public inheritance allows an object of the derived class to be treated as an object of the base class through references and pointers.

```cpp
// Using the previous Person and Student classes.
Student student{"Ana", 123};

const Person& person{student};
const Person* pointer{&student};

std::cout << person.name() << '\n';    // Ana.
std::cout << pointer->name() << '\n';  // Ana.
// person.enrollment();  // Invalid: Person does not declare enrollment().
```

The reference `person` remains associated with the same `Student` object, but exposes the operations declared in the `Person` interface.

> C++ also supports **multiple inheritance**, in which a class has more than one base class, as in `class C : public A, public B`. This possibility requires additional care with ambiguities and the existence of common bases.

## Polymorphism:

**Polymorphism** allows the same operation to be used with different types, obtaining behavior appropriate to each of them.

In C++, two common forms are:

- **Static polymorphism:** the operation is determined at compile time, as in function overloading and the use of templates.
- **Dynamic polymorphism:** the implementation of a virtual function may be selected at runtime according to the type of the object accessed.

Consider a program that needs to calculate the areas of different geometric shapes. A rectangle uses the product of its base and height, while a circle uses the product of $\pi$ and the square of its radius. Both support the `area()` operation, but perform different calculations.

### Virtual Functions and Overriding:

The **`virtual`** keyword allows a member function's implementation to be replaced in derived classes. This redefinition is called **overriding**.

The **`override`** specifier requests that the compiler check whether the method actually overrides a virtual function of the base class.

```cpp
#include <iostream>
#include <numbers>

class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

class Rectangle : public Shape {
private:
    double base_;
    double height_;

public:
    Rectangle(double base, double height)
        : base_{base}, height_{height} {}

    double area() const override {
        return base_ * height_;
    }
};

class Circle : public Shape {
private:
    double radius_;

public:
    Circle(double radius)
        : radius_{radius} {}

    double area() const override {
        return std::numbers::pi * radius_ * radius_;
    }
};

void show_area(const Shape& shape) {
    std::cout << shape.area() << '\n';
}

int main() {
    Rectangle rectangle{4.0, 3.0};
    Circle circle{2.0};

    show_area(rectangle);  // 12.
    show_area(circle);     // Approximately 12.5664.
    return 0;
}
```

The `show_area` function receives a reference to `Shape`. The call `shape.area()` selects the implementation corresponding to the received object.

| Received Object | Implementation Used | Calculation |
| --- | --- | --- |
| `rectangle` | `Rectangle::area()` | $4 \times 3 = 12$ |
| `circle` | `Circle::area()` | $\pi \times 2^2 \approx 12.5664$ |

Other shapes can be added through new derived classes that implement `area()`. The `show_area` function remains applicable to all of them.

> The `<numbers>` header, available starting with C++20, provides mathematical constants such as `std::numbers::pi`. The example assumes valid dimensions.

### Abstract Classes:

A **pure virtual function** is declared using `= 0`, as in `virtual double area() const = 0;`. A class with at least one pure virtual function without a corresponding concrete override is called an **abstract class**.

An abstract class cannot be instantiated directly, but may have attributes, constructors, and implemented methods, and may serve as a reference or pointer type.

```cpp
// Using the previous geometric classes.
// Shape shape;  // Invalid: abstract class.

Rectangle rectangle{4.0, 3.0};
Circle circle{2.0};

const Shape* shapes[]{&rectangle, &circle};

for (const Shape* shape : shapes) {
    std::cout << shape->area() << '\n';
}
// 12.
// 12.5664.
```

The array stores pointers of the same type, `const Shape*`, that point to objects of different types. Each call uses the implementation corresponding to its target.

A derived class that still has pure virtual functions without concrete implementations also remains abstract.

> The destructor of `Shape` was declared `virtual` to allow proper destruction of derived objects when they are released through a pointer to the base. This case will be revisited in the memory chapter.

### Overloading and Overriding:

Despite the similarity of the terms, the mechanisms have different purposes.

| Feature | Overloading | Overriding |
| --- | --- | --- |
| Purpose | Offer different operations under the same name. | Specialize an inherited virtual operation. |
| Parameters | Different parameter lists. | Parameters matching those of the virtual function. |
| Inheritance | Not required. | Required. |
| Selection | During compilation. | May occur at runtime. |
| Example | `add(int, int)` and `add(double, double)`. | `Shape::area()` and `Circle::area()`. |

A member function's `const` qualification also participates in the matching required for overriding. If `Circle` declared `double area() override`, the absence of `const` would produce a compilation error.

> A virtual function can be marked `final` to prevent further overrides. A class can also receive this specifier, as in `class Circle final : public Shape`, preventing other classes from deriving from it.

## Static and Instance Members:

Ordinary data members belong to each object individually. A data member declared with **`static`** belongs to the class and has storage shared among its instances.

For example, each grade has an individual value, but all grades can use the same maximum limit and validation operation.

```cpp
#include <iostream>

class Grade {
private:
    double value_{};

public:
    static constexpr double maximum{10.0};

    static bool valid(double value) {
        return value >= 0.0 && value <= maximum;
    }

    bool set(double value) {
        if (!valid(value)) {
            return false;
        }
        value_ = value;
        return true;
    }

    double value() const {
        return value_;
    }
};

int main() {
    Grade a{}, b{};
    a.set(8.0);
    b.set(6.5);

    std::cout << a.value() << '\n';         // 8.
    std::cout << b.value() << '\n';         // 6.5.
    std::cout << Grade::maximum << '\n';    // 10.
    std::cout << Grade::valid(12) << '\n';  // 0.
    return 0;
}
```

Each object has its own `value_`. The `maximum` attribute is shared by the class, and the `valid` method can check any supplied value without needing to consult a specific grade.

The `::` operator provides access to static members directly through the class name, even when no object has been created.

| Feature | Instance Member | Static Member |
| --- | --- | --- |
| Association | Individual object. | Class. |
| Attribute storage | One occurrence per object. | One shared occurrence. |
| Typical access | `a.value()` | `Grade::valid(8.0)` |
| `this` pointer in methods | Available. | Unavailable. |
| Direct access to instance attributes | Allowed. | Requires an explicit object. |

A static method can receive an object as an argument and access its members normally, subject to access rules. Because it belongs to the class, it also has access to its private members.

```cpp
// Inside the public section of Grade.
static bool equal(const Grade& a, const Grade& b) {
    return a.value_ == b.value_;
}
```

`static` can also be used with modifiable attributes. Starting with C++17, `inline static` allows them to be defined and initialized directly in the class.

```cpp
class Configuration {
public:
    inline static int volume{50};
};

Configuration a{}, b{};
a.volume = 80;

std::cout << b.volume << '\n';               // 80.
std::cout << Configuration::volume << '\n';  // 80.
```

> `static` and `const` have independent purposes. The former indicates the member's association with the class, while the latter restricts modification. A `static constexpr` member, such as `Grade::maximum`, is also implicitly `inline` in C++20.

## Operator Overloading:

**Operator overloading** allows the behavior of existing operators to be defined when applied to custom types.

The `+` operator, for example, performs addition between numbers and concatenation between `std::string` objects. A class representing mathematical vectors can define that same operator to add their components.

```cpp
#include <iostream>

class Vector {
private:
    int x_;
    int y_;

public:
    Vector(int x, int y)
        : x_{x}, y_{y} {}

    Vector operator+(const Vector& other) const {
        return Vector{x_ + other.x_, y_ + other.y_};
    }

    bool operator==(const Vector& other) const {
        return x_ == other.x_ && y_ == other.y_;
    }

    void show() const {
        std::cout << '(' << x_ << ", " << y_ << ')';
    }
};

int main() {
    Vector a{2, 3};
    Vector b{4, 1};

    Vector sum{a + b};
    sum.show();                       // (6, 4).
    std::cout << '\n';

    std::cout << (a == b) << '\n';               // 0.
    std::cout << (sum == Vector{6, 4}) << '\n';  // 1.
    return 0;
}
```

The keyword `operator`, followed by the desired symbol, identifies the implemented operation. In the example, the two expressions below are equivalent:

```cpp
Vector sum{a + b};
Vector another_sum{a.operator+(b)};
```

The first operand corresponds to the object making the call, and the second is received through the parameter `other`. The method can access the private attributes of `other` because both objects belong to the same class.

Overloading has some restrictions:

- At least one operand must have a class or enumeration type in ordinary operator overloads.
- New operator symbols cannot be created.
- The precedence, associativity, and number of operands of existing operators are preserved.
- Some operators, such as `::`, `.`, `.*`, and `?:`, cannot be overloaded.
- In C++20, operators such as `=`, `[]`, `()`, and `->` must be implemented as member functions.

> A good overload preserves the expected meaning of the operation. In the example, `a + b` produces a new vector and preserves the original operands. An implementation of `a += b` would normally modify `a` itself.

## `friend` Functions:

A **`friend` function** is a function that receives explicit permission to access a class's private and protected members. Permission is granted by the class itself.

> This feature is useful, for example, when overloading `<<` to allow an object to be printed with `std::cout`.

In the expression `std::cout << vector`, the first operand is the output stream. Since the `Vector` object appears on the right, the operation can be implemented by a free function that receives both operands.

```cpp
#include <iostream>

class Vector {
private:
    int x_;
    int y_;

public:
    Vector(int x, int y)
        : x_{x}, y_{y} {}

    friend std::ostream& operator<<(std::ostream& output,
                                    const Vector& vector);
};

std::ostream& operator<<(std::ostream& output, const Vector& vector) {
    output << '(' << vector.x_ << ", " << vector.y_ << ')';
    return output;
}

int main() {
    Vector a{2, 3};
    Vector b{4, 1};

    std::cout << a << " and " << b << '\n';  // (2, 3) and (4, 1).
    return 0;
}
```

The `friend` declaration allows the external function to read `x_` and `y_` directly. It remains a free function, without a `this` pointer associated with the `Vector` class.

The `std::ostream&` parameter receives a reference to the output stream. Returning the same reference allows operations to be chained, as in `std::cout << a << b;`.

`friend` functions can also be used independently of operator overloading. Likewise, an external function can implement an operator without receiving `friend` permission when the class's public interface already provides the necessary data.

> This access may be granted to an entire class with `friend class Name;`. Friendship is not automatically reciprocal, transitive, or inherited.

---

# 3. Memory, Lifetime, and Resources

A function can create a group of students, fill in its data, and return it to the caller. When the function ends, its ordinary local variables cease to exist. To understand which data remains available, it is necessary to distinguish the reserved space, the objects using it, and the responsibility for releasing it.

> Snippets with `Student` use the structure defined in **Memory Allocation**. Smart pointer examples assume `<memory>` and those using `std::move` also assume `<utility>`.

## Storage and Lifetime:

- **Scope:** region of the code where a name can be used.
- **Storage duration:** period during which memory space remains reserved.
- **Lifetime:** period during which an object exists in that space.

C++ has four categories of storage duration.

| Duration | Example | Storage Period |
| --- | --- | --- |
| Automatic | Ordinary local variable. | Normally until exiting the block. |
| Static | Global or local variable with `static`. | Entire execution of the program. |
| Thread | Variable with `thread_local`. | Duration of the corresponding thread. |
| Dynamic | Space obtained through `new`. | From allocation until the corresponding release. |

A local variable with `static` retains its value between calls, although its name remains restricted to the block.

```cpp
#include <iostream>

void record() {
    int local{};
    static int persistent{};

    std::cout << ++local << ' ' << ++persistent << '\n';
}

int main() {
    record();  // 1 1.
    record();  // 1 2.
    record();  // 1 3.
    return 0;
}
```

Each call creates a new `local`. All three calls use the same `persistent`, initialized only once.

> In C++20, `auto` requests type deduction. A declaration such as `static auto counter = 0;` combines static storage duration with deduction of the type `int`.

### Validity of References and Pointers:

A pointer's lifetime may extend beyond that of the pointed-to object. In this case, the pointer becomes a **dangling pointer**.

```cpp
int* pointer{nullptr};
{
    int number{10};
    pointer = &number;
    std::cout << *pointer << '\n';  // 10.
}
// std::cout << *pointer;  // Undefined behavior.
pointer = nullptr;
```

The same problem occurs when returning a reference or pointer to an ordinary local variable. Returning the object by value allows the caller to receive a result with its own lifetime.

> In typical implementations, the call stack holds call data and automatic variables, while the dynamic allocation area (heap) handles allocations of varying durations. The language does not require this physical organization. Deep recursion and large local objects may exhaust the available stack.

## Memory Allocation:

**Allocating memory** means reserving space to store data. An array such as `Student classroom[30];` has a fixed size. For a number of students specified at runtime, `std::vector`, available in `<vector>`, can be used.

In `std::vector<Student>`, the type between `<` and `>` indicates the element type. The vector itself manages the memory needed to store them.

```cpp
#include <iostream>
#include <string>
#include <vector>

struct Student {
    std::string name{};
    double grade{};
};

int main() {
    int quantity{};
    if (!(std::cin >> quantity) || quantity < 1 || quantity > 60) {
        return 1;
    }

    std::vector<Student> classroom(quantity);
    classroom[0] = {"Ana", 8.0};

    std::cout << classroom.size() << ' ' << classroom[0].name << '\n';
    return 0;
}
```

With the input `3`, the output is `3 Ana`. The variable `classroom` has automatic storage duration, while the three students occupy dynamic storage managed by the vector. On leaving `main`, destruction of the vector also releases that storage.

> In vectors of numbers, the choice of delimiters can change the meaning of initialization. `std::vector<int> a(3);` creates three integers with value zero. `std::vector<int> b{3};` creates a single integer with value three.

The distinction between storage and lifetime also appears when the vector is emptied. The snippet below continues the previous example, before the return from `main`.

```cpp
Student& first_student{classroom[0]};
std::cout << first_student.name << '\n';  // Ana.

classroom.clear();

std::cout << classroom.size() << '\n';  // 0.
// std::cout << first_student.name;      // The student has already been destroyed.
```

`clear()` destroys the elements, but preserves the vector's capacity for future insertions. The space may remain reserved even after the objects have ceased to exist.

> A growth operation that reallocates the elements also invalidates references and pointers to the previous addresses.

### Manual Allocation with `new` and `delete`:

A `new` expression reserves storage, initializes the object, and provides a pointer to it. The `delete` expression destroys the object and releases its corresponding storage.

```cpp
Student* student{new Student{"Ana", 8.0}};
Student* other{student};  // Copies the address.

other->grade = 9.0;
std::cout << student->grade << '\n';  // 9.

delete student;
student = nullptr;
// other->grade = 7.0;  // Error: use after release.
// delete other;       // Error: double release.
```

Both pointers provided access to the same student. Assigning `nullptr` to one does not change the other. If the program lost both addresses before `delete`, the allocation would become inaccessible, causing a **memory leak**.

| Allocation | Corresponding Release |
| --- | --- |
| `new Student{}` | `delete student;` |
| `new Student[quantity]` | `delete[] classroom;` |
| `std::malloc` or `std::calloc` from `<cstdlib>` | `std::free` |

In its usual form, if `new` cannot allocate the memory, a `std::bad_alloc` exception, defined in `<new>`, is thrown. Applying `delete` to a null pointer is permitted.

> The functions inherited from C manage blocks of memory without calling constructors and destructors. The release methods in the table are not interchangeable. For groups of variable size, `std::vector` already manages allocation and release.

## Destructors and Resource Management with RAII:

Ordinary local objects are destroyed in reverse order of completion of their construction. In a class, the destructor body executes first, then members are destroyed in reverse order of declaration, and finally base classes are destroyed in reverse order of construction.

```cpp
#include <iostream>
#include <string>

struct Record {
    std::string name;

    ~Record() {
        std::cout << name << '\n';
    }
};

struct Report {
    Record header{"Header"};
    Record data{"Data"};

    ~Report() {
        std::cout << "Report\n";
    }
};

int main() {
    Record start{"Start"};
    Report report{};
    return 0;
}
```

The output follows the order of destruction of the objects.

```text
Report
Data
Header
Start
```

> The `report` object was constructed last. After the body of `~Report()` executes, its members are automatically destroyed, starting with `data`.

### Resource Management:

A **resource** is something that the program acquires to use and must release afterward, such as an area of memory, an open file, or a network connection.

**RAII** (Resource Acquisition Is Initialization) is a technique that associates responsibility for a resource with an object's lifetime. Initialization establishes this responsibility and the destructor performs the release.

The `std::ifstream` class, available in `<fstream>`, allows a file to be opened for reading. Its destructor closes the file if it is open.

```cpp
#include <fstream>

bool get_grade(double& grade) {
    std::ifstream file{"grade.txt"};
    double value{};

    if (!(file >> value)) {
        return false;
    }

    grade = value;
    return true;
}
```

If `grade.txt` contains `8.5`, the function assigns that value to `grade` and returns `true`. If it contains `abc`, reading fails and the function returns `false`, preserving the previous value of `grade`. In both paths, the `file` object is destroyed and the file is closed.

The same principle allows `std::string` and `std::vector` to release the memory they manage. A class using them as members already benefits from their destructors.

> RAII also applies when leaving a block while handling an exception. The resource can be released as soon as the object's responsibility ends, without depending on a garbage collector.

## Exception Handling:

An **exception** allows the normal flow of execution to be interrupted and a failure to be communicated to a piece of code capable of handling it. Handling may occur in the function itself or in one of the functions that called it.

| Keyword | Purpose |
| --- | --- |
| `throw` | Throws an exception. |
| `try` | Delimits the section for which handlers are defined. |
| `catch` | Receives and handles an exception of a compatible type. |

The previous function can return the grade directly and throw an exception when it cannot obtain it.

```cpp
#include <fstream>
#include <iostream>
#include <stdexcept>

double get_grade() {
    std::ifstream file{"grade.txt"};
    if (!file) {
        throw std::runtime_error{"Failed to open the file."};
    }

    double grade{};
    if (!(file >> grade)) {
        throw std::runtime_error{"Failed to read the grade."};
    }

    return grade;
}

int main() {
    try {
        double grade{get_grade()};
        std::cout << "Grade: " << grade << '\n';
    } catch (const std::runtime_error& error) {
        std::cerr << error.what() << '\n';
        return 1;
    }
    return 0;
}
```

`std::runtime_error` represents an error detected at runtime. The `what()` method provides the message stored in the exception, and `std::cerr` is the standard error output stream.

If `grade.txt` contains `abc`, execution proceeds in the following order:

1. Opening succeeds, but extraction into a `double` fails.
2. `throw` throws the exception with the message `Failed to read the grade.`
3. When leaving `get_grade`, the `file` object is destroyed and closes the file.
4. The `catch` in `main` receives the exception and displays the message. Printing the grade is skipped.

Exiting blocks and destroying already constructed local objects during exception propagation is called **stack unwinding**. A local raw pointer also ceases to exist on exit, but this does not release an allocation made manually with `new`.

> A `try` may have multiple handlers. The first compatible `catch` is selected, so more specific types should appear before more general ones. `catch (...)` accepts any exception and must be last. Without a compatible handler, the program calls `std::terminate`.

## Ownership and Smart Pointers:

**Ownership** of a resource indicates who is responsible for releasing it. A function that receives `const Student&` to display a grade only needs to access the student. A function that dynamically creates a student needs to define who will be responsible for it.

**Smart pointers**, available in `<memory>`, apply RAII to managing objects accessed through pointers.

| Type | Relationship with the Object | When the Object Is Destroyed |
| --- | --- | --- |
| `T&` or `T*` for simple access | No ownership. | Depends on who manages the object. |
| `std::unique_ptr<T>` | Exclusive ownership. | When the owner releases the object. |
| `std::shared_ptr<T>` | Shared ownership. | When the last owner releases the object. |
| `std::weak_ptr<T>` | Observation of a shared object. | The observer's existence does not postpone destruction. |

### Exclusive Ownership with `std::unique_ptr`:

`std::make_unique<T>` creates an object and returns a `std::unique_ptr<T>` responsible for it. Supplied arguments are forwarded to the object's initialization.

```cpp
auto student = std::make_unique<Student>();
student->name = "Ana";
student->grade = 8.0;

Student* access{student.get()};
std::cout << access->name << '\n';  // Ana.

// auto copy = student;  // Invalid: exclusive ownership.
student.reset();          // Destroys the student and empties the pointer.
// access->grade = 9.0;  // Invalid: the target no longer exists.
```

`get()` provides the raw pointer for accessing the object. If `reset()` were omitted, the student would be destroyed automatically at the end of the block.

> Do not apply `delete` to the result of `get()` or create another independent owner from that address. This may cause a double release.

### Virtual Destructors:

In the previous chapter, `Shape` had a virtual destructor. The importance of this declaration becomes apparent when the owner uses the base type to manage a derived object.

```cpp
// Using Shape and Circle from the OOP chapter.
std::unique_ptr<Shape> shape{std::make_unique<Circle>(2.0)};
std::cout << shape->area() << '\n';  // Approximately 12.5664.
```

When leaving the block, the smart pointer releases the circle through a `Shape*`. The declaration `virtual ~Shape() = default;` allows the destruction of `Circle` and then `Shape` to be performed. Without the virtual destructor, this form of release would have undefined behavior.

### Shared Ownership and Observation:

`std::shared_ptr` allows several pointers to share ownership of the same object. For this purpose, a **strong reference count** is maintained, corresponding to the number of owners of the object.

Copying a `shared_ptr` increases this count. When one of the owners is destroyed or relinquishes ownership through `reset()`, the count decreases. When it reaches zero, the object is destroyed automatically.

In some situations, however, a part of the program needs to access an object while it exists, but should not prevent its destruction. This is what **`std::weak_ptr`** is used for.

A `weak_ptr` is a smart pointer that holds a **weak reference** to an object managed by `shared_ptr`. Creating it does not increase the strong reference count. When the last owner releases the object, it is destroyed normally and the associated `weak_ptr` objects indicate that it has expired.

```cpp
auto a = std::make_shared<Student>();
a->name = "Ana";
a->grade = 8.0;

auto b = a;                          // Two owners.
std::weak_ptr<Student> observer{a};  // Observer, without ownership.

b->grade = 9.0;
std::cout << a->grade << '\n';  // 9.
a.reset();                      // One owner remains.

if (auto student = observer.lock()) {
    std::cout << student->name << '\n';  // Ana.
}

b.reset();  // Last owner released. The student is destroyed.

std::cout << observer.expired() << '\n';  // 1.

if (auto student = observer.lock()) {
    std::cout << student->name << '\n';     // Not executed.
}
```

Because the observed object may cease to exist, `weak_ptr` does not allow direct access through `*` or `->`. To check or access the object, use one of the following methods:

- **`expired()`** checks whether the object no longer has any owners.
- **`lock()`** attempts to obtain a `shared_ptr` to the observed object. If it still exists, the operation creates a new owner temporarily, ensuring that the object remains alive during access. Otherwise, it returns an empty `shared_ptr`.

| Moment | Owners of the Student | Strong References |
| --- | --- | --- |
| After `make_shared` | `a` | 1 |
| After `auto b = a` | `a` and `b` | 2 |
| After creating `observer` | `a` and `b` | 2 |
| After `a.reset()` | `b` | 1 |
| Inside the first `if` | `b` and `student` | 2 |
| After the first `if` | `b` | 1 |
| After `b.reset()` | None. The student is destroyed. | 0 |
| After the second call to `lock()` | None. The call returns an empty pointer. | 0 |

The `weak_ptr` itself continues to exist after the student is destroyed. The control information needed to identify that the object has expired remains available as long as there are associated observers.

One application of this feature would be a system in which a school maintains ownership of student records, while other parts of the program merely consult those records. Using `weak_ptr` allows the school's removal of a record to result in destruction of the object once there are no more owners, even if observation references still exist.

> Another application is avoiding **ownership cycles**. If two objects hold a `shared_ptr` to each other, even after the rest of the program abandons both, each will keep the other alive. Replacing one ownership relationship with a `weak_ptr` breaks the cycle.

## Copying and Moving:

In a **copy**, an object receives the value of another. What becomes independent or shared depends on how the type implements this operation.

**Moving** allows the destination to make use of the source's resources. The `std::move` function, available in `<utility>`, indicates that the source may be used this way. The transfer is performed by the selected construction or assignment operation.

```cpp
auto source = std::make_unique<Student>();
source->name = "Ana";

auto destination = std::move(source);

std::cout << (source == nullptr) << '\n';  // 1.
std::cout << destination->name << '\n';    // Ana.
```

The student remains at the same address. Only the responsibility for its destruction passes from `source` to `destination`.

| Operation | Source after the Operation | Destination |
| --- | --- | --- |
| Copy a `Student` with a name and grade | Retains its data. | Another student with the same initial values. |
| Copy a `shared_ptr<Student>` | Remains an owner. | Shares the same student. |
| Move a `unique_ptr<Student>` | Becomes empty. | Assumes exclusive ownership. |

> The empty state after moving is guaranteed for `std::unique_ptr`. For other types, such as `std::string`, the source object remains valid, but its contents may be in an unspecified state. A new value can be assigned before reusing it.

## Rule of Zero:

When defining a class, the compiler can automatically generate the operations necessary to copy, move, and destroy its objects. These operations use the corresponding mechanisms of each class member.

However, when a class manages a resource directly, compiler-generated operations may produce undesirable results.

Consider a classroom object that stores its students in a dynamically allocated array.

```cpp
struct Classroom {
    Student* students{new Student[30]};

    ~Classroom() {
        delete[] students;
    }
};
```

The destructor ensures that the array is released at the end of the object's lifetime. A problem arises, however, when the classroom object is copied.

```cpp
Classroom original{};
Classroom copy{original};  // Copies the array's address.

copy.students[0].grade = 10.0;

std::cout << original.students[0].grade << '\n';  // 10.
std::cout << copy.students[0].grade << '\n';      // 10.

// At the end of the block, both destructors will attempt to
// release the same array, causing undefined behavior.
```

Automatically copying a raw pointer copies only the stored address. Consequently, the two classroom objects access the same students, and both consider themselves responsible for releasing the same memory.

For each classroom object to have its own students, it would be necessary to implement copying that allocates another array and copies its elements. Resource replacement during assignment and transfer during moves would also need to be handled correctly.

The **Rule of Zero** recommends delegating these responsibilities to members that already implement proper resource management. This allows the class to avoid manually implementing five special member functions:

- Destructor.
- Copy constructor.
- Copy assignment operator.
- Move constructor.
- Move assignment operator.

In the classroom example, `std::vector` can take responsibility for storing the students.

```cpp
struct Classroom {
    std::string name;
    std::vector<Student> students;
};

Classroom original{"Classroom A", {{"Ana", 8.0}, {"Bruno", 6.5}}};
Classroom copy{original};       // Copy construction.
copy.students[0].grade = 10.0;

std::cout << original.students[0].grade << '\n';  // 8.
std::cout << copy.students[0].grade << '\n';      // 10.

Classroom another{};
another = std::move(copy);                     // Move assignment.
std::cout << another.students.size() << '\n';  // 2.
```

The compiler-generated implementation uses the operations already defined by `std::string` and `std::vector`. Copying the vector creates independent elements, moving allows transferring its storage, and the destructor automatically releases the resources it manages.

The name **Rule of Zero** refers to the number of special functions the programmer needed to implement manually in that class.

> The choice of members also determines the operations available to the class. If one of the members were a `std::unique_ptr`, automatic copying of the class would be unavailable, preserving exclusive ownership of the resource.

---

# 4. Preprocessing, Compilation, and Linking

In the preceding examples, a single `.cpp` file contained the `main` function and the definitions used by the program. In a project with several files, a class definition can be shared among them, while its methods can be implemented and compiled separately.

## Program Build Stages:

Building an executable usually involves four stages. GCC allows the process to be stopped at the end of each of the first three to examine the result.

| Stage | Operation | Usual Result | `g++` Option |
| --- | --- | --- | --- |
| Preprocessing | Processes directives, includes headers, and expands macros. | Preprocessed code (`.ii`). | `-E` |
| Compilation proper | Analyzes code, checks types, and translates operations. | Assembly code (`.s`). | `-S` |
| Assembly | Converts assembly instructions into machine code. | Object file (`.o`). | `-c` |
| Linking | Combines object files and libraries, resolving references among them. | Executable. | Default behavior. |

Each `.cpp` file, after its inclusions and directives have been processed, forms a **translation unit**. The compiler can analyze a call knowing only the function declaration. The **linker** looks for the corresponding definition when it is needed in another object file or library.

> Tools may combine stages internally. The extensions and commands in this chapter follow typical use of `g++` on Linux with C++20.

## Directives and Macros:

**Preprocessing directives** start with `#` and normally end at the newline, without a `;`. A backslash `\` immediately before the newline allows the directive to continue on the next line.

### Inclusion with `#include`:

`#include` makes the contents of a header available at the point of inclusion.

```cpp
#include <iostream>     // Standard library header.
#include "Student.hpp"  // Project header.
```

In GCC, quotes start the search in the directory of the file performing the inclusion, while `<...>` uses the configured header search paths. The `-Iinclude` option adds the `include` directory to the search.

### Macros with `#define` and `#undef`:

A **macro** associates a name with a sequence of tokens that the preprocessor substitutes at the points of use. It may represent a value or receive arguments.

```cpp
#define LIMIT 10
#define SQUARE(x) ((x) * (x))

int maximum{LIMIT};              // int maximum{10};
int result{SQUARE(2 + 1)}; // ((2 + 1) * (2 + 1)) -> 9.

#undef LIMIT
#undef SQUARE
```

Parentheses preserve the grouping of the arguments and the resulting expression, but expansion may repeat the evaluation of the argument. For example, `SQUARE(i++)` would produce `((i++) * (i++))`, causing undefined behavior.

In C++, typed constants and functions cover many of these uses.

```cpp
constexpr int limit{10};

int square(int value) {
    return value * value;
}
```

With `int i{2};`, the call `square(i++)` returns `4` and leaves `i` equal to `3`. The argument is evaluated only once, and the function uses the received value in both occurrences of the multiplication.

> A macro remains defined until `#undef` or the end of the unit being processed. The braces of functions, classes, and namespaces do not delimit its reach.

### Conditional Compilation:

Conditional directives select the sections passed to compilation. One application is including diagnostic messages only in certain builds of the program.

| Directive | Purpose |
| --- | --- |
| `#if expression` | Tests a preprocessor integer expression. |
| `#ifdef NAME` | Tests whether the macro is defined. |
| `#ifndef NAME` | Tests whether the macro is not defined. |
| `#elif expression` | Tests another condition. |
| `#else` | Selects the remaining alternative. |
| `#endif` | Ends the conditional group. |
| `#error message` | Emits an error diagnostic. |

```cpp
// directives.cpp
#include <iostream>

#ifndef LEVEL
#define LEVEL 0
#endif

int main() {
#if LEVEL == 0
    std::cout << "Simple mode\n";
#elif LEVEL == 1
    std::cout << "Detailed mode\n";
#else
#error "LEVEL must be 0 or 1"
#endif
    return 0;
}
```

The `-D` option allows a macro to be defined in the compilation command.

```sh
g++ -std=c++20 -DLEVEL=1 directives.cpp -o program
./program
```

The program displays `Detailed mode`. Without `-DLEVEL=1`, `#ifndef` allows `LEVEL` to be defined as zero, and the output becomes `Simple mode`. With `-DLEVEL=2`, the build fails at `#error`.

> `#ifdef LEVEL` is equivalent to `#if defined(LEVEL)`. A macro defined as zero satisfies `#ifdef LEVEL`, but does not satisfy `#if LEVEL`.

### Predefined Macros:

| Macro | Information |
| --- | --- |
| `__FILE__` | Current source filename, as a string. |
| `__LINE__` | Current line number, as an integer constant. |
| `__DATE__` and `__TIME__` | Date and time of file processing. |
| `__cplusplus` | C++ standard version. In C++20, `202002L`. |

```cpp
std::cout << __FILE__ << ':' << __LINE__ << '\n';
std::cout << "Build: " << __DATE__ << ' ' << __TIME__ << '\n';
```

## Headers, Declarations, and Definitions:

A **declaration** introduces a name and the information necessary to use it. A **definition** provides, as appropriate, a function body, the complete description of a class, or the object associated with a variable.

A **header**, usually with the extension `.hpp` or `.h`, groups information shared between files. The example distributes a student's record across three files in the same directory.

```cpp
// Student.hpp
#ifndef GUIDE_STUDENT_HPP
#define GUIDE_STUDENT_HPP

#include <string>

constexpr bool grade_valid(double grade) {
    return grade >= 0.0 && grade <= 10.0;
}

class Student {
private:
    std::string name_;
    double grade_{};

public:
    Student(const std::string& name);
    bool set_grade(double grade);

    const std::string& name() const {
        return name_;
    }

    double grade() const {
        return grade_;
    }
};

#endif
```

The header contains the definition of the `Student` class. The constructor and `set_grade` are only declared, while the methods `name` and `grade` already have their bodies. The `grade_valid` function is also defined in the header and will be used to check the range of grades.

```cpp
// Student.cpp
#include "Student.hpp"

Student::Student(const std::string& name)
    : name_{name} {}

bool Student::set_grade(double grade) {
    if (!grade_valid(grade)) {
        return false;
    }
    grade_ = grade;
    return true;
}
```

The `::` operator identifies the class to which each definition belongs. Including `Student.hpp` allows the compiler to check whether the definitions match the class declarations.

```cpp
// main.cpp
#include <iostream>
#include "Student.hpp"

int main() {
    Student student{"Ana"};
    double grade{};

    if (!(std::cin >> grade) || !student.set_grade(grade)) {
        std::cout << "Invalid grade.\n";
        return 1;
    }

    std::cout << student.name() << ": " << student.grade() << '\n';
    return 0;
}
```

With the input `8.5`, the output is `Ana: 8.5`. Both an input such as `abc` and a grade such as `12` produce `Invalid grade.` In the first case, the short-circuit behavior of `||` avoids the call to `set_grade`.

> Each header should include the dependencies needed for its declarations. This is why `Student.hpp` includes `<string>`. The `.cpp` files are compiled separately, without needing to include one another.

### Protection against Repeated Inclusion:

The combination of `#ifndef`, `#define`, and `#endif` in `Student.hpp` forms an **include guard**.

Suppose `main.cpp` includes `Student.hpp` and `Classroom.hpp`, and `Classroom.hpp` also includes `Student.hpp`.

1. The first inclusion of `Student.hpp` defines `GUIDE_STUDENT_HPP` and presents the class to the compiler.
2. During the inclusion of `Classroom.hpp`, the preprocessor encounters `Student.hpp` again.
3. Because the macro is already defined, the protected content is skipped.

The guard prevents the class definition from being repeated within the same translation unit. When processing `Student.cpp`, the preprocessor begins another unit, in which the header must be made available again.

> Each header must use a distinct guard name. The `#pragma once` directive is an alternative accepted by GCC and other compilers.

## ODR and `inline`:

The **ODR** (One Definition Rule) sets limits on definitions of the same entity. Within a translation unit, a class, function, or variable can only be defined once.

Across different units, the rules depend on the entity. In the preceding project, both `main.cpp` and `Student.cpp` receive the definition of the `Student` class. The body of `Student::set_grade`, however, appears only in `Student.cpp`.

Consider temporarily removing `constexpr` from the definition of `grade_valid` in `Student.hpp`.

Each `.cpp` file would receive a definition of the same ordinary free function with external linkage. The files could be compiled individually, but the linker would normally report a **multiple definition**.

There are two common ways to organize this function:

- Keep only `bool grade_valid(double grade);` in the header and place the definition in a single `.cpp` file.
- Define the function in the header with `inline`, allowing the same definition to appear in different translation units.

```cpp
inline bool grade_valid(double grade) {
    return grade >= 0.0 && grade <= 10.0;
}
```

In the original project, `grade_valid` is already implicitly `inline` because it was declared `constexpr`. Methods defined inside the class, such as `name()` and `grade()`, are also implicitly `inline` in this use of headers.

Repeated definitions permitted by the ODR must follow the same sequence of code tokens and generally refer to the same entities. A macro that changes the definition of `Student` in only one of the files may violate this rule even if linking finishes without errors.

> Expansion of a call by the compiler (inlining) is an independent optimization. The compiler may preserve a call to an `inline` function or eliminate a call to a function that did not receive this specifier.

### Shared Variables:

To share a global variable, it can be declared in the header with `extern int total;` and its definition, `int total{0};`, supplied in a single implementation file.

Starting with C++17, the definition `inline int total{0};` in the header also allows a single object to be shared among translation units. Meanwhile, `static int total{0};` outside functions and classes establishes **internal linkage** and creates an independent object in each unit including the header.

## `constexpr` Functions and Checks with `static_assert`:

A `constexpr` function can participate in constant expressions when its arguments and the operations performed permit such evaluation. The same function can receive values obtained at runtime.

The `static_assert` declaration requires a true constant condition. If the condition is false, compilation fails and the compiler may display the supplied message.

```cpp
// In main.cpp, after including the original Student.hpp.
static_assert(grade_valid(0.0));
static_assert(grade_valid(10.0));
static_assert(!grade_valid(10.5), "Grade above the accepted limit");

// static_assert(grade_valid(12.0), "Invalid grade");  // Fails.
```

The checks test both accepted limits and a value above the maximum. If the upper limit of `grade_valid` were changed from `<= 10.0` to `< 10.0`, the second check would prevent compilation.

In `Student::set_grade`, the call to `grade_valid(grade)` also accepts the grade read by `std::cin`. In this case, validation occurs at runtime.

| Feature | What It Determines | Example |
| --- | --- | --- |
| `#if` | Which section proceeds to compilation. | `#if LEVEL == 1` |
| `static_assert` | Whether a required constant condition is satisfied. | `static_assert(grade_valid(10.0));` |
| `if` | Which branch to execute according to the condition. | `if (!grade_valid(grade))` |

> The preprocessor does not consult C++ variables or functions, even when declared with `constexpr`. To use `grade_valid` in `static_assert`, the compiler must have access to its definition at the point of evaluation.

## Compiling and Linking Multiple Files:

With the original files `main.cpp`, `Student.cpp`, and `Student.hpp` in the same directory, the build can be performed with a single command.

```sh
g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp Student.cpp -o program
./program
```

The header already participates in the build through the inclusions in both source files. To examine the preprocessing result and assembly code of `main.cpp`, the commands below can be used.

```sh
g++ -std=c++20 -E main.cpp -o main.ii
g++ -std=c++20 -S main.cpp -o main.s
```

The `-c` option allows object files to be generated separately and linking to be performed in another command.

```sh
g++ -std=c++20 -Wall -Wextra -Wpedantic -c main.cpp -o main.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -c Student.cpp -o Student.o
g++ main.o Student.o -o program
./program
```

If only `main.o` participates in linking, the linker will encounter calls to the constructor and to `set_grade` without their respective definitions.

```sh
g++ main.o -o incomplete  # Linking error: undefined reference.
```

### Recompilation:

Separate compilation allows object files whose dependencies have remained unchanged to be reused.

| Modified File | Object Files to Regenerate | Linking |
| --- | --- | --- |
| `main.cpp` | `main.o` | Repeat. |
| `Student.cpp` | `Student.o` | Repeat. |
| `Student.hpp` | `main.o` and `Student.o` | Repeat. |

A change to a header may require several files to be recompiled, including those that include it indirectly through other headers.

### Identifying Errors:

| Stage | Example in the Project | What to Check |
| --- | --- | --- |
| Preprocessing | `Student.hpp` not found. | Name, path, and include directories. |
| Compilation | Call to `student.set_grade()` without an argument. | Declaration, number, and types of arguments. |
| Linking | `undefined reference` | Missing definition or omitted object file. |
| Linking | `multiple definition` | Repeated definitions with external linkage. |
| Execution | A grade equal to ten is rejected. | Validation condition and input values. |

> In GCC, `-O2` enables a set of optimizations, and `-g` adds debugging information. Optimizations may eliminate operations or reorganize instructions, making step-by-step inspection harder. A successful build does not guarantee that the program is correct.

---

# Appendix A. Introduction to Templates

**Generic programming** allows functions and classes to be written whose operation can be applied to different data types. In C++, one of the main features used for this purpose is **templates**.

> A template allows a definition to be parameterized, leaving certain information, such as the types used, to be specified or deduced **at compile time**.

## Function Templates and Type Deduction:

In the fundamentals chapter, overloading made it possible to implement an addition function for different number types.

```cpp
int add(int a, int b) {
    return a + b;
}

double add(double a, double b) {
    return a + b;
}
```

The two functions perform exactly the same operation. To support other types, it would be necessary to add similar implementations. A template allows these definitions to be combined.

```cpp
#include <iostream>
#include <string>

template<typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    std::cout << add(2, 3) << '\n';            // 5.
    std::cout << add(2.5, 3.5) << '\n';        // 6.
    std::cout << add<double>(2, 3.5) << '\n';  // 5.5.

    std::string name{"Ana "}, surname{"Silva"};
    std::cout << add(name, surname) << '\n';  // Ana Silva.
    return 0;
}
```

In `template<typename T>`, `T` is a **type parameter**. It can be used in function parameter declarations, in the return type, and in declarations inside its body.

The compiler can determine `T` from the call arguments, a process called **type deduction**. **Instantiation** produces a specialization of the template for the supplied arguments when its definition is needed.

| Call | Type `T` | Operation |
| --- | --- | --- |
| `add(2, 3)` | `int` | Integer addition. |
| `add(2.5, 3.5)` | `double` | Floating-point addition. |
| `add<double>(2, 3.5)` | Explicit `double` | Addition after converting `2` to `double`. |
| `add(name, surname)` | `std::string` | Concatenation of the strings. |

The behavior of `+` depends on the type used. For instantiation of the function to be valid, the type must support this operation and allow its result to be converted to `T`.

> `template<class T>` can also be used in place of `template<typename T>`. In this context, `class` also accepts basic types. The name `T` is conventional and can be replaced by another identifier.

### Arguments of Different Types:

In the preceding definition, both parameters use the same type `T`. Calling `add(2, 3.5)` leads the compiler to deduce `int` for the first argument and `double` for the second, causing deduction to fail.

This case illustrates a difference from the overloading presented earlier.

| Implementation | Result of `add(2, 3.5)` |
| --- | --- |
| Overloads for `int` and `double` | Ambiguity, since each function is a better match for one argument. |
| Template with a single type `T` | Failure to deduce a common type for both parameters. |

One option is to specify the type explicitly, as in `add<double>(2, 3.5)`. Another possibility is using independent type parameters, replacing the preceding definition with the following one.

```cpp
template<typename T, typename U>
auto add(T a, U b) {
    return a + b;
}
```

The `auto` return type allows the compiler to deduce the type from the returned expression.

```cpp
auto a = add(2, 3);       // T = int, U = int. int result: 5.
auto b = add(2, 3.5);     // T = int, U = double. double result: 5.5.
auto c = add(2.5f, 3.5);  // T = float, U = double. double result: 6.0.
```

> Deduction depends on the argument types. In `add("Ana ", "Silva")`, both literals supply pointers to constant characters to the by-value parameters, and `+` does not support adding two pointers. Using `std::string` objects allows concatenation.

## Class Templates:

A class template allows a data structure and its operations to be defined using parameterized types. For example, a class that stores two values and identifies the greater one can be used for integer quantities or floating-point grades.

```cpp
// Pair.hpp
#ifndef GUIDE_PAIR_HPP
#define GUIDE_PAIR_HPP

template<typename T>
class Pair {
private:
    T first_;
    T second_;

public:
    Pair(T first, T second)
        : first_{first}, second_{second} {}

    T larger() const {
        return first_ > second_ ? first_ : second_;
    }
};

#endif
```

Specifying the type argument between `<` and `>` produces a concrete type that can be used to create objects.

```cpp
// main.cpp
#include <iostream>
#include "Pair.hpp"

int main() {
    Pair<int> quantities{12, 20};
    Pair<double> grades{8.5, 7.0};

    std::cout << quantities.larger() << '\n';  // 20.
    std::cout << grades.larger() << '\n';      // 8.5.
    return 0;
}
```

`Pair<int>` and `Pair<double>` are distinct types, produced from the same template. In the first, the attributes and return value of `larger()` have type `int`. In the second, they have type `double`.

> Starting with C++17, the compiler can also deduce class template arguments from initialization in certain situations. In the example, `Pair grades{8.5, 7.0};` allows `Pair<double>` to be deduced.

### Type Requirements:

The operations used by the template determine which characteristics the supplied type must have.

The `larger()` method requires that the two values can be compared with `>`. Considering the `Student` structure from preceding chapters, without a definition of that operator:

```cpp
Pair<Student> students{Student{"Ana", 8.0}, Student{"Bruno", 6.5}};

// Student best{students.larger()};  // Error: Student does not support comparison with >.
```

When a generic class is implicitly instantiated, the bodies of its ordinary methods are normally instantiated as needed. This is why the `students` object can be created and the error encountered only when using `larger()`.

> Overloading `operator>` for `Student`, establishing a criterion for comparing students, would allow this method to be used.

### Use in the Standard Library:

Several features presented earlier are implemented through templates. The supplied argument determines the type of data that will be manipulated.

| Type | Application |
| --- | --- |
| `std::vector<int>` | Dynamic vector of integers. |
| `std::vector<Student>` | Dynamic vector of students. |
| `std::unique_ptr<Shape>` | Exclusive-ownership pointer to a shape. |
| `std::shared_ptr<Student>` | Shared-ownership pointer to a student. |
| `std::weak_ptr<Student>` | Observation of a student managed through shared ownership. |

A parameterized type can also be used as an argument to another template.

```cpp
#include <vector>

std::vector<Pair<int>> pairs{{2, 5}, {8, 3}, {4, 7}};

for (const auto& pair : pairs) {
    std::cout << pair.larger() << ' ';
}
// 5 8 7.
```

In this example, each element of the vector is a `Pair<int>` object, and `auto` allows this type to be deduced during iteration.

### Definitions in Headers:

To implicitly instantiate a template, the compiler normally needs access to its definition at the point of use. For this reason, implementations of generic functions and classes are commonly placed directly in headers, as in `Pair.hpp`.

If the header contained only the declarations and the implementations were in a separate `Pair.cpp` file, compiling `main.cpp` might not produce the necessary specializations for `Pair<int>` and `Pair<double>`, resulting in linker errors.

In the example presented, it is enough to compile the file that uses the header.

```sh
g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp -o program
./program
```

> Explicit instantiation allows other ways of organizing the implementations. Custom specializations, type constraints, and metaprogramming are also among the more advanced template features in C++.

---

# Sources:

- STANDARD C++ FOUNDATION. *Learning C++ if you already know C*. \[S. l.\], 2026. Available at: [https://isocpp.org/wiki/faq/c](https://isocpp.org/wiki/faq/c). Accessed: 5 Oct. 2026.
- STROUSTRUP, Bjarne; SUTTER, Herb (eds.). *C++ Core Guidelines*. \[S. l.\], 2026. Available at: [https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines). Accessed: 5 Oct. 2026.
- FREE SOFTWARE FOUNDATION. *Compiling C++ Programs*. In: *Using the GNU Compiler Collection (GCC)*. Boston: Free Software Foundation, 2026. Available at: [https://gcc.gnu.org/onlinedocs/gcc/Invoking-G_002b_002b.html](https://gcc.gnu.org/onlinedocs/gcc/Invoking-G_002b_002b.html). Accessed: 5 Oct. 2026.
- LEARNCPP. *Lvalue references*. \[S. l.\], 2024. Available at: [https://www.learncpp.com/cpp-tutorial/lvalue-references/](https://www.learncpp.com/cpp-tutorial/lvalue-references/). Accessed: 5 Oct. 2026.
- LEARNCPP. *Constexpr variables*. \[S. l.\], 5 Feb. 2025. Available at: [https://www.learncpp.com/cpp-tutorial/constexpr-variables/](https://www.learncpp.com/cpp-tutorial/constexpr-variables/). Accessed: 5 Oct. 2026.
- LEARNCPP. *Struct aggregate initialization*. \[S. l.\], 6 Jan. 2025. Available at: [https://www.learncpp.com/cpp-tutorial/struct-aggregate-initialization/](https://www.learncpp.com/cpp-tutorial/struct-aggregate-initialization/). Accessed: 5 Oct. 2026.
- LEARNCPP. *Default arguments*. \[S. l.\], 2024. Available at: [https://www.learncpp.com/cpp-tutorial/default-arguments/](https://www.learncpp.com/cpp-tutorial/default-arguments/). Accessed: 5 Oct. 2026.
