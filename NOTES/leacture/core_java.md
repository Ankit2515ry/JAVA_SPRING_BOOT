# Core Java

- **Video:** [starts at 00:00:00](https://www.youtube.com/watch?v=q6z_UCBM5Ek)
- **Source code:** [navinreddy20/Javacode](https://github.com/navinreddy20/Javacode)

## 1. Installing the JDK and VS Code

**JDK (Java Development Kit)** is the toolkit for writing, compiling and running Java programs.

1. Download the JDK from [Oracle](https://www.oracle.com/java/technologies/downloads/) or [Adoptium](https://adoptium.net/) and install it. Prefer an LTS (Long-Term Support) version: 17, 21 or 25.
2. Check it in a **new** terminal:

   ```powershell
   java -version
   javac -version
   ```

3. Install [VS Code](https://code.visualstudio.com/), then add the **Extension Pack for Java** from the Extensions tab.

**PATH** is the list of folders the terminal searches for commands. If `java` is "not recognized", either the JDK is not on PATH or the terminal was opened before it was added.

### JDK vs JRE vs JVM

| Name | Contains | Purpose |
|---|---|---|
| **JVM** (Java Virtual Machine) | The engine that runs bytecode | Runs the program |
| **JRE** (Java Runtime Environment) | JVM + standard libraries | Everything needed to *run* Java |
| **JDK** (Java Development Kit) | JRE + tools such as `javac` and `jshell` | Everything needed to *develop* Java |

So: **JDK ⊃ JRE ⊃ JVM**

## 2. JShell

JShell is an interactive tool for trying Java one line at a time, without a class, a `main` method or a separate compile step. It was added in Java 9.

```text
> jshell
jshell> int a = 5
a ==> 5

jshell> a + 3
$2 ==> 8

jshell> System.out.println("Hi")
Hi

jshell> /exit
```

`$2` is a variable JShell creates to hold a result you did not name.

JShell is good for quick experiments. Real programs go in `.java` files.

## 3. Hello World

Create `Hello.java`:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

Compile and run:

```powershell
javac Hello.java    # creates Hello.class
java Hello          # prints Hello World (no .class here)
```

**The file name must match the public class name**, including capital letters: `public class Hello` goes in `Hello.java`.

### What each word means

| Part | Meaning |
|---|---|
| `public` | Accessible from anywhere, so the JVM can call it |
| `class Hello` | Defines a class; Java code lives inside classes |
| `static` | Belongs to the class, so the JVM can call it without creating an object |
| `void` | The method returns nothing |
| `main` | The name the JVM looks for; execution starts here |
| `String[] args` | Receives command-line arguments |
| `System.out.println()` | Prints text and moves to a new line |

`String a[]` and `String[] args` mean the same thing. The variable name can be anything.

> **Java 25:** the short form `void main() { IO.println("Hello World"); }` also works. Learn the full form first, because most existing code and Spring Boot projects use it.

## 4. Compiler (`javac`)

The compiler translates Java source code (`.java`) into bytecode (`.class`).

It also checks the code before it runs. A missing semicolon or a wrong type gives a **compile-time error**, and no `.class` file is created for that code. Problems that appear while the program is running, such as dividing an integer by zero, are **runtime errors**.

## 5. Bytecode

Bytecode is the compiler's output, stored in `.class` files. It sits between the two languages involved:

- Humans write Java code.
- The **JVM** understands bytecode.
- The **CPU** understands only machine code.

View the bytecode of a class with `javap -c Hello`. The `main` method above becomes:

```text
0: getstatic      // get System.out
3: ldc            // load "Hello World"
5: invokevirtual  // call println
8: return
```

## 6. JVM, OS and Hardware

```text
You → Hello.java → javac → Hello.class (bytecode)
                                 │
                                 ▼
                        ┌─────────────────┐
                        │       JVM       │  finds and runs main()
                        ├─────────────────┤
                        │ OS (Windows...) │
                        ├─────────────────┤
                        │  Hardware (CPU) │
                        └─────────────────┘
```

- **Hardware** is the physical machine: CPU, memory, disk.
- The **OS** runs on the hardware and manages it.
- The **JVM** is a program that runs on the OS.
- **Your Java program** runs inside the JVM.

When you run `java Hello`, the JVM:

1. Loads `Hello.class`.
2. Verifies that the bytecode is safe and valid.
3. Finds `main` and starts executing.
4. Interprets the bytecode, and compiles frequently used parts into machine code for speed. This is the **JIT (Just-In-Time) compiler**.

The JVM also frees memory that is no longer used (**garbage collection**).

**Two compilers:** `javac` turns source code into bytecode *before* running. JIT turns bytecode into machine code *while* running.

## 7. Platform Independence

A **platform** is the combination of OS and hardware, such as Windows on an Intel CPU.

A C program is normally compiled to machine code for one platform, so it must be compiled again for another. Java compiles to bytecode, and the same `.class` file runs on any platform that has a compatible JVM.

```text
                    ┌→ JVM for Windows → runs on Windows
Hello.class ────────┼→ JVM for Linux   → runs on Linux
                    └→ JVM for macOS   → runs on macOS
```

This is called **WORA: Write Once, Run Anywhere**.

**Java is platform independent, but the JVM is platform dependent.** Each OS needs its own JVM, which is why the JDK has separate downloads for Windows, Linux and macOS.

The JVM must also be new enough: code compiled for Java 25 will not run on a Java 17 JVM.

## 8. `.java`, `.class` and Runtime

| | `.java` | `.class` |
|---|---|---|
| Contains | Source code | Bytecode |
| Written by | You | `javac` |
| Read by | Humans and the compiler | The JVM |

```text
Hello.java ──javac──→ Hello.class ──java──→ Output
           COMPILE TIME            RUNTIME
```

- **Compile time** is when `javac` checks and translates your code.
- **Runtime** is when the JVM is running your program.

`javac` creates one `.class` file **per class**, not per `.java` file. If one file has classes `A` and `B`, you get `A.class` and `B.class`.

### Where the JVM, JRE and JDK fit

```text
┌─ JDK ─────────────────────────────────┐
│  javac, jshell, javap...              │
│  ┌─ JRE ───────────────────────────┐  │
│  │  Libraries (String, System...)  │  │
│  │  ┌─ JVM ─────────────────────┐  │  │
│  │  │  Runs bytecode            │  │  │
│  │  └───────────────────────────┘  │  │
│  └─────────────────────────────────┘  │
└───────────────────────────────────────┘
```

The **libraries (lib)** are ready-made classes that come with Java. You never wrote `System` or `String`; they come from here. The JVM needs them to run your program, so JRE = JVM + libraries.

## 9. `print()` vs `println()`

| Method | After printing |
|---|---|
| `System.out.print()` | Stays on the same line |
| `System.out.println()` | Moves to a new line (`ln` = line) |

```java
System.out.print("A");
System.out.print("B");
System.out.println("C");
System.out.println("D");
```

```text
ABC
D
```

`System` is a class, `out` is the output stream inside it (the console), and `println` is the method that prints. `System` needs a capital `S`.

## 10. Why We Need Variables

Software solves real-world problems in the virtual world. A shopping app, for example, replaces a trip to the shop. To do that, it takes **data** from the user and **processes** it.

- A **database** stores data permanently.
- A **variable** holds data temporarily in memory while the program processes it.

A **variable** is a named box that holds a value:

```text
 int            double          String
┌─────┐        ┌───────┐       ┌─────────┐
│  5  │        │  6.5  │       │ "Navin" │
└─────┘        └───────┘       └─────────┘
  num            marks            user
```

```java
int num = 5;
double marks = 6.5;
String user = "Navin";
```

```text
int    num    =    5    ;
type   name        value
```

The value can change later, but the type cannot:

```java
num = 10;       // allowed
num = "hello";  // error: num is an int
```

## 11. Java Is Strongly Typed

Every variable has a type, and Java only lets you store compatible values in it. The compiler reports a mismatch before the program runs:

```java
int num = "hello";  // error: String cannot be converted to int
int n = 6.5;        // error: possible lossy conversion from double to int
```

Having to fix types at compile time is also called **static typing**. Java is both statically and strongly typed.

## 12. Data Types

```text
Data types
├── Primitive (8)
│   ├── Integer:   byte, short, int, long
│   ├── Decimal:   float, double
│   ├── Character: char
│   └── Boolean:   boolean
└── Non-primitive (reference)
    └── String, arrays, classes, interfaces...
```

### Primitive types

| Type | Size | Range | Example |
|---|---|---|---|
| `byte` | 1 byte | -128 to 127 | `byte b = 127;` |
| `short` | 2 bytes | -32,768 to 32,767 | `short s = 1000;` |
| `int` | 4 bytes | about ±2.1 billion | `int num = 5;` |
| `long` | 8 bytes | about ±9.2 × 10¹⁸ | `long p = 8000000000L;` |
| `float` | 4 bytes | about 6–7 digits of precision | `float f = 99.5f;` |
| `double` | 8 bytes | about 15 digits of precision | `double d = 6.5;` |
| `char` | 2 bytes | 0 to 65,535 | `char c = 'A';` |
| `boolean` | Depends on the JVM | `true` or `false` | `boolean ok = true;` |

1 byte = 8 bits. A `byte` can hold 2⁸ = 256 different values, which gives -128 to 127.

**Defaults to remember:**

- A whole number is an `int`. Add `L` for a `long` value that is too big for `int`.
- A decimal number is a `double`. Add `f` for `float`.

```java
long p = 8000000000;  // error: integer number too large
float f = 6.5;        // error: 6.5 is a double
```

**Which to use:** normally `int` for whole numbers, `double` for decimals, and `long` for very large numbers.

### Primitive vs non-primitive

| | Primitive | Non-primitive |
|---|---|---|
| Variable holds | The value itself | A reference to an object |
| Examples | `int`, `char`, `boolean` | `String`, arrays, your own classes |
| Can be `null` | No | Yes |
| Has methods | No | Yes, such as `user.length()` |
| Name starts with | Lowercase | Usually a capital letter |

**`String` is not a primitive.** It is a class, which is why it has a capital `S`.

## 13. `char` and Unicode

A computer stores only numbers, so each character needs a number.

- **ASCII** has 128 characters: English letters, digits and common symbols.
- **Unicode** covers the world's writing systems, including Hindi, Chinese and Arabic, plus emoji. Its first 128 characters are the same as ASCII.

Java uses Unicode, so `char` takes **2 bytes** instead of the 1 byte used in C.

These three lines all store `A`:

```java
char c1 = 'A';
char c2 = 65;        // Unicode number in decimal
char c3 = 'A';  // the same number in hexadecimal
```

| Character | Decimal | Unicode |
|---|---|---|
| `0` | 48 | `0` |
| `A` | 65 | `A` |
| `a` | 97 | `a` |
| `अ` | 2309 | `अ` |

Because a `char` is a number, you can do arithmetic with it:

```java
char c = 'A';
c++;
System.out.println(c);        // B
System.out.println('A' + 1);  // 66, because the result is an int
System.out.println((int) c);  // 66, the number for B
```

**Quotes matter:** `'A'` is a `char` and `"A"` is a `String`. A `char` holds one character, so `'AB'` is an error.

A single `char` cannot hold most emoji, because their numbers are above 65,535. Java uses two `char` values for them, so store them in a `String`.

## 14. Common Surprises

```java
System.out.println(5 / 2);      // 2, because int / int gives an int
System.out.println(5.0 / 2);    // 2.5
System.out.println(0.1 + 0.2);  // 0.30000000000000004
```

`float` and `double` are approximate, so do not use them for money. Use `BigDecimal` instead.

## 15. Practice Program

Save as `DataTypes.java`, and guess the output before running it:

```java
public class DataTypes {
    public static void main(String[] args) {
        int num = 5;
        double marks = 6.5;
        char grade = 'A';
        boolean passed = true;
        String user = "Navin";

        System.out.print(user + " ");
        System.out.println(marks);
        System.out.println(num / 2);
        System.out.println(grade + 1);
        System.out.println(passed);
    }
}
```

<details>
<summary>Output</summary>

```text
Navin 6.5
2
66
true
```

</details>

## 16. Literals

A **literal** is a fixed value written directly in the code.

```text
int    num    =    5    ;
type   variable    literal
```

`num` can change later. `5` is always `5`.

### Types of literals

| Literal | Examples | Default type |
|---|---|---|
| Integer | `10`, `0b1010`, `8000000000L` | `int` (`long` with `L`) |
| Decimal (floating-point) | `6.5`, `12e3`, `6.5f` | `double` (`float` with `f`) |
| Character | `'A'`, `'\n'`, `'\u0041'` | `char` |
| String | `"Navin"` | `String` |
| Boolean | `true`, `false` | `boolean` |
| Null | `null` | No object; only for non-primitive types |

### Integer literals in different number systems

The same number can be written in four ways. A prefix tells Java which one you are using:

| System | Digits used | Prefix | Writing 10 |
|---|---|---|---|
| Decimal | 0–9 | none | `10` |
| Binary | 0–1 | `0b` | `0b1010` |
| Octal | 0–7 | `0` | `012` |
| Hexadecimal | 0–9, A–F | `0x` | `0xA` |

```java
int binary = 0b1010;
System.out.println(binary);  // 10, because println shows decimal
```

**Be careful with a leading zero:** `012` is octal, so its value is 10, not 12.

### Underscores in numbers

Underscores make large numbers easier to read. Java ignores them:

```java
int crore = 1_00_00_000;
System.out.println(crore);  // 10000000
```

An underscore must be between digits, so `_100` and `100_` do not work as numbers.

### Scientific notation

`e` means "times 10 to the power of". The result is a `double`:

```java
System.out.println(12e3);    // 12000.0  (12 × 10³)
System.out.println(2.5e-3);  // 0.0025   (2.5 × 10⁻³)
```

### Escape sequences

These represent characters that are hard to type directly inside quotes:

| Escape | Meaning |
|---|---|
| `\n` | New line |
| `\t` | Tab |
| `\"` | Double quote |
| `\'` | Single quote |
| `\\` | Backslash |

```java
System.out.println("She said \"Hi\"");  // She said "Hi"
System.out.println("C:\\Users");        // C:\Users
```

### Rules to remember

- `true`, `false` and `null` are lowercase. `True` does not work.
- Java does not treat `1` as `true` or `0` as `false`, unlike C.
- `int x = null;` is an error, because a primitive cannot be `null`.
- `double d = 56;` works and stores `56.0`, because an `int` fits in a `double`.

## 17. Type Conversion and Casting

Sometimes a value of one type has to be stored in a variable of another type. There are two ways this happens:

| | Conversion (implicit / widening) | Casting (explicit / narrowing) |
|---|---|---|
| Direction | Smaller range → larger range | Larger range → smaller range |
| Done by | Java, automatically | You, using `(type)` |
| Data loss | Usually none | Possible |
| Example | `int a = b;` (`b` is a `byte`) | `byte b = (byte) a;` (`a` is an `int`) |

### Conversion (automatic)

```java
byte b = 125;
int a = b;      // byte fits in int
double d = 10;  // stores 10.0
```

Java converts automatically in this direction:

```text
byte → short → int → long → float → double
               ↑
              char
```

`long` (8 bytes) converts to `float` (4 bytes) automatically because `float` has a larger *range*. It has less *precision*, though, so large `int` and `long` values can lose some digits.

### Casting (manual)

```java
int a = 10;
byte b = a;         // error: possible lossy conversion from int to byte
byte c = (byte) a;  // works
```

**Decimal to integer:** the decimal part is removed, not rounded.

```java
int t = (int) 5.6f;  // 5
```

**Value too big for the type:** it wraps around. A `byte` has 256 possible values, so Java keeps the remainder after dividing by 256:

```java
byte k = (byte) 257;  // 1     (257 - 256)
byte m = (byte) 130;  // -126  (130 - 256, because byte stops at 127)
```

**`char` and `int`:**

```java
int n = (int) 'A';   // 65
char c = (char) 98;  // 'b'
```

### What cannot be cast

- `boolean` cannot be converted to or from any other primitive type.
- A `String` cannot be cast to a number. Use a method instead:

```java
int n = (int) "5";              // error
int m = Integer.parseInt("5");  // 5
```

## 18. Type Promotion

In arithmetic, Java automatically **promotes** `byte`, `short` and `char` to `int` before calculating.

```java
byte a = 10;
byte b = 20;
int t = a * b;   // 200
byte r = a * b;  // error: the result is an int
```

This is useful here, because 200 does not fit in a `byte`.

If the operands have different types, the result uses the larger one:

| If either operand is | Result |
|---|---|
| `double` | `double` |
| otherwise `float` | `float` |
| otherwise `long` | `long` |
| otherwise | `int` |

```java
System.out.println(5 / 2);           // 2    (int / int)
System.out.println((double) 5 / 2);  // 2.5  (double / int)
System.out.println((double) (5 / 2)); // 2.0  (divided first, then cast)
```

**Promotion stops at `int`.** Two `int` values give an `int`, even when the result is too big or you store it in a `long`:

```java
long w = 1000000 * 1000000;   // -727379968 (overflowed before being stored)
long x = 1000000L * 1000000;  // 1000000000000
```

## 19. Operators

An **operator** does something with values. The values are called **operands**. In `a + b`, the operator is `+` and the operands are `a` and `b`.

### Arithmetic operators

For `num1 = 7` and `num2 = 5`:

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Add | `num1 + num2` | 12 |
| `-` | Subtract | `num1 - num2` | 2 |
| `*` | Multiply | `num1 * num2` | 35 |
| `/` | Divide (quotient) | `num1 / num2` | 1 |
| `%` | Modulus (remainder) | `num1 % num2` | 2 |

- `%` is often used to check for even numbers: `n % 2 == 0`.
- With a negative number, `%` takes the sign of the left side: `-7 % 5` is `-2`.
- Dividing an integer by zero throws an `ArithmeticException` at runtime. `7.0 / 0` gives `Infinity`.

### Assignment operators

`=` stores a value. The compound forms calculate and store in one step:

| Short form | Same as |
|---|---|
| `num += 2` | `num = num + 2` |
| `num -= 2` | `num = num - 2` |
| `num *= 2` | `num = num * 2` |
| `num /= 2` | `num = num / 2` |
| `num %= 2` | `num = num % 2` |

There is one difference: compound operators also cast the result for you.

```java
byte c = 10;
c = c + 5;  // error: c + 5 is an int
c += 5;     // works, c is 15
```

## 20. Increment and Decrement

`++` adds 1 and `--` subtracts 1.

| Form | Name | What it does |
|---|---|---|
| `++num` | Pre-increment | Adds 1, **then** gives the value |
| `num++` | Post-increment | Gives the value, **then** adds 1 |
| `--num` | Pre-decrement | Subtracts 1, then gives the value |
| `num--` | Post-decrement | Gives the value, then subtracts 1 |

On its own line, `num++;` and `++num;` have the same effect. The difference matters only when you use the value in the same statement:

```java
int num = 7;
int result = num++;  // result = 7, num = 8

num = 7;
result = ++num;      // result = 8, num = 8
```

**Remember:** look at what comes first. In `++num` the `++` comes first, so it adds first. In `num++` the `num` comes first, so it gives the value first.

**Interview favourites:**

```java
int n = 5;
n = n++;              // n is still 5: the old value is stored back

n = 5;
int z = n++ + ++n;    // 5 + 7 = 12, and n is 7
```

Java evaluates operands from left to right, so these results are always the same. In C and C++, `n++ + ++n` is undefined behaviour. Avoid writing code like this in real programs.

## 21. Relational Operators

Relational operators compare two values. The result is always a `boolean`.

For `x = 6` and `y = 5`:

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `<` | Less than | `x < y` | `false` |
| `>` | Greater than | `x > y` | `true` |
| `<=` | Less than or equal to | `x <= y` | `false` |
| `>=` | Greater than or equal to | `x >= y` | `true` |
| `==` | Equal to | `x == y` | `false` |
| `!=` | Not equal to | `x != y` | `true` |

```java
int x = 6;
int y = 5;
boolean result = x > y;
System.out.println(result);  // true
```

**Easy to get wrong:**

- `=` stores a value and `==` compares. `if (x = 5)` is an error in Java when `x` is an `int`.
- Types are promoted before comparing, so `5 == 5.0` and `'A' == 65` are both `true`.
- Avoid `==` with decimals: `0.1 + 0.2 == 0.3` is `false`.
- Compare the text of `String` values with `.equals()`, not `==`. `==` checks whether both refer to the same object.

## 22. Logical Operators

Logical operators combine `boolean` values.

| Operator | Name | `true` when |
|---|---|---|
| `&&` | AND | Both sides are `true` |
| `\|\|` | OR | At least one side is `true` |
| `!` | NOT | The value is `false` (it reverses the value) |

| A | B | `A && B` | `A \|\| B` |
|---|---|---|---|
| true | true | true | true |
| true | false | false | true |
| false | true | false | true |
| false | false | false | false |

```java
int x = 7, y = 5, a = 5, b = 9;
System.out.println(x > y && a < b);  // true
System.out.println(x > y && a > b);  // false
System.out.println(x > y || a > b);  // true
System.out.println(!(a > b));        // true
```

Java has no `10 < x < 20`. Write `x > 10 && x < 20`.

### Short-circuit

Java skips the right side when the left side already decides the answer:

- `false && ...` is always `false`, so the right side does not run.
- `true || ...` is always `true`, so the right side does not run.

```java
int n = 5;
boolean r = n > 10 && ++n > 0;
System.out.println(n);  // 5, because ++n never ran
```

This is used to avoid errors. Here `name.length()` would crash if `name` were `null`, but it is never reached:

```java
if (name != null && name.length() > 0) { ... }
```

## 23. Bitwise Operators

Bitwise operators work on the individual bits of whole numbers.

For `5` (`0101`) and `3` (`0011`):

| Operator | Name | Rule for each bit | Example | Result |
|---|---|---|---|---|
| `&` | AND | 1 if both are 1 | `5 & 3` | 1 (`0001`) |
| `\|` | OR | 1 if at least one is 1 | `5 \| 3` | 7 (`0111`) |
| `^` | XOR | 1 if they are different | `5 ^ 3` | 6 (`0110`) |
| `~` | NOT | Flips every bit | `~5` | -6 |
| `<<` | Left shift | Moves bits left | `5 << 1` | 10 |
| `>>` | Right shift | Moves bits right, keeps the sign | `-8 >> 1` | -4 |
| `>>>` | Unsigned right shift | Moves bits right, fills with 0 | `-8 >>> 28` | 15 |

- `~n` equals `-n - 1`.
- `n << 1` multiplies by 2, unless it overflows.
- `(n & 1) == 0` checks whether `n` is even.

**`&&` vs `&`:** `&` and `|` also work on `boolean` values, but they always evaluate both sides. Use `&&` and `||` for conditions.

## 24. Conditional Statements (`if`, `else if`, `else`)

Conditional statements run code only when a condition is `true`.

```java
int x = 8, y = 7, z = 9;

if (x > y && x > z) {
    System.out.println(x);
} else if (y > z) {
    System.out.println(y);
} else {
    System.out.println(z);  // 9
}
```

- Conditions are checked from top to bottom. Only the **first** match runs.
- `else if` and `else` are optional.
- The condition must be a `boolean`. `if (1)` works in C but not in Java.

### Does indentation matter in Java?

**No.** Java uses braces `{ }` to group code, not spaces. Python uses indentation; Java ignores it.

Without braces, only the **next one statement** belongs to the `if`:

```java
if (false)
    System.out.println("A");
    System.out.println("B");  // prints B: it is not part of the if
```

Indentation still matters to people. Indent properly and always use braces.

## 25. Ternary Operator

A short form of `if`-`else` that gives a value:

```text
condition ? valueIfTrue : valueIfFalse
```

```java
int n = 5;
int result = n % 2 == 0 ? 10 : 20;  // 20
```

It is called ternary because it has three operands. Use it for simple choices; nested ternaries are hard to read.

## 26. `switch` Statement

`switch` compares one value with several fixed options. It is often cleaner than a long `else if` chain.

```java
int day = 2;
switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    default:
        System.out.println("Enter a valid number");
}
```

- `break` leaves the `switch`.
- `default` runs when nothing matches.
- It works with `int`, `byte`, `short`, `char`, `String` and enums, but not with `boolean`, `long`, `float` or `double` in standard Java 25.

**Fall-through:** without `break`, Java continues into the next cases. If both `break` lines above are removed, `day = 2` prints `Tuesday` and also `Enter a valid number`.

### Modern `switch` (Java 14+)

The arrow form needs no `break` and can give a value:

```java
String type = switch (day) {
    case 1, 2, 3, 4, 5 -> "Weekday";
    case 6, 7 -> "Weekend";
    default -> "Invalid";
};
```

## 27. Loops

A loop repeats code while a condition is `true`. Most loops need a **start value**, a **condition** and an **update**.

### `while`

Checks the condition first, then runs:

```java
int i = 1;
while (i <= 4) {
    System.out.println("Hi" + i);
    i++;
}
System.out.println("Bye" + i);  // Bye5
```

If you forget `i++`, the condition never becomes `false` and the loop never stops (an **infinite loop**).

### `do while`

Runs first, then checks, so it runs **at least once**:

```java
int i = 10;
do {
    System.out.println("Hi" + i);  // prints Hi10 once
    i++;
} while (i <= 4);
```

Note the `;` at the end.

### `for`

Keeps the start, condition and update on one line:

```java
for (int i = 1; i <= 4; i++) {
    System.out.println("Hi" + i);
}
```

```text
start → condition → body → update → condition → body → update → ... → stop
        (if false, stop)
```

`i` is declared in the loop, so it does not exist after the loop. All three parts are optional: `for (;;)` is an infinite loop.

### `break` and `continue`

```java
for (int i = 1; i <= 5; i++) {
    if (i == 2) continue;  // skip this round
    if (i == 4) break;     // leave the loop
    System.out.print(i + " ");
}
// 1 3
```

### Nested loops

A loop inside another loop. The inner loop finishes completely for **each** round of the outer loop:

```java
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= i; j++) {
        System.out.print("* ");
    }
    System.out.println();
}
```

```text
*
* *
* * *
```

If the outer loop runs `n` times and the inner loop runs `m` times each round, the body runs `n × m` times. With large data this becomes slow.

### Which loop to use

| Loop | Use when |
|---|---|
| `for` | You know how many times to repeat |
| `while` | You do not know how many times, only when to stop |
| `do while` | The code must run at least once |

## 28. Loops in Real Projects

| Situation | Loop | Why |
|---|---|---|
| Reading rows from a database | `while` | You do not know how many rows will come back |
| Reading a file or network data | `while` | Continue until the data ends |
| Server waiting for clients | `while (true)` | It must keep running |
| Going through a list of products | `for` | The size is known |
| Retrying a failed request 3 times | `for` | The limit is known |
| Showing a menu until the user exits | `do while` | The menu must appear at least once |

These are simplified to show the pattern. You will learn the classes later.

```java
// Database: next() moves to the next row and returns false when there are no more
while (resultSet.next()) {
    System.out.println(resultSet.getString("name"));
}

// Network: read until the end of the data, which is marked by -1
int count;
while ((count = input.read(buffer)) != -1) {
    process(buffer, count);
}

// Server: wait for a client, handle it, repeat
while (true) {
    Socket client = server.accept();
    handle(client);
}

// Retry: stop after success or 3 attempts
for (int attempt = 1; attempt <= 3; attempt++) {
    if (sendRequest()) break;
}
```

**Avoid running a database query inside a loop.** With 1,000 users, that means 1,000 trips over the network. Fetch the data in one query where possible. You will meet this again in Hibernate as the **N+1 problem**.

Spring Boot hides many of these loops. Its web server waits for requests, and Spring Data JPA turns rows into objects for you.

## 29. Object-Oriented Programming: Class and Object

**Object-oriented programming (OOP)** means building a program from objects that work together, as in the real world.

Every object has two things:

| | Meaning | Student example | In Java |
|---|---|---|---|
| **Properties** | What it knows | name, age | Variables |
| **Behaviour** | What it does | study, write exam | Methods |

A **class** is the design (blueprint). An **object** is the real thing made from it. One house plan can be used to build many houses.

```text
You write the class → javac compiles it → the JVM creates objects from it

 class Student        ┌→ object: name = "Navin", age = 20
 (one blueprint) ─────┤
                      └→ object: name = "Asha",  age = 22
```

The class is the design you give to the JVM, and the JVM creates the object in memory while the program runs. These are "virtual" objects: they exist in memory and represent real-world things.

### Creating an object

```java
class Student {
    String name;                 // properties
    int age;

    void study() {               // behaviour
        System.out.println(name + " is studying");
    }
}

public class Demo {
    public static void main(String[] args) {
        Student s = new Student();
        s.name = "Navin";
        s.study();               // Navin is studying
    }
}
```

```text
Student    s    =    new Student();
type   reference     creates the object
```

- `new` creates the object in memory.
- `Student()` calls the **constructor**, which sets up the object.
- `s` is a **reference** to the object, not the object itself.
- `.` accesses the variables and methods of the object.

Java is object oriented, but not *purely*, because primitives such as `int` are not objects.

## 30. Why We Need the JDK, JRE and JVM

| | Why it is needed | Who needs it |
|---|---|---|
| **JDK** | To write and compile code, because it has `javac` and other tools | Developers |
| **JRE** | To provide the libraries a program uses, such as `String` and `System` | Anyone running Java |
| **JVM** | To run bytecode on a particular OS, create objects and manage memory | Every running Java program |

Think of cooking: the JDK is the full kitchen with tools, the JRE is what you need to serve the meal, and the JVM is the stove that does the work.

Since Java 11, Oracle does not offer a separate JRE download. You normally install the JDK, which includes everything.

## 31. Methods

A method is a named block of code that does one job. It avoids writing the same code again.

```java
class Computer {
    public void playMusic() {                // no input, returns nothing
        System.out.println("Music playing...");
    }

    public String getMeAPen(int cost) {      // takes an int, returns a String
        if (cost >= 10)
            return "Pen";
        return "Nothing";
    }
}
```

```text
public     String        getMeAPen   (int cost)
access     return type   name        parameters
```

- `void` means the method returns nothing.
- `return` sends a value back and ends the method.
- **Parameters** are the variables in the method (`cost`). **Arguments** are the values you pass (`10`).
- A method runs only when it is called: `obj.getMeAPen(10)`.

## 32. Method Overloading and Overriding

### Overloading: same class, same name, different parameters

```java
class Calculator {
    public int add(int n1, int n2)            { return n1 + n2; }
    public int add(int n1, int n2, int n3)    { return n1 + n2 + n3; }
    public double add(double n1, double n2)   { return n1 + n2; }
}
```

The compiler chooses the method from the arguments: `add(3, 4)` gives 7 and `add(3, 4, 5)` gives 12.

The **number, type or order of types** of the parameters must differ. Changing only the return type is an error. `println` is overloaded, which is why it can print an `int`, a `String` and more.

### Overriding: child class replaces a parent's method

`extends` makes one class inherit from another (covered in detail under inheritance):

```java
class AdvCalc extends Calculator {
    @Override
    public int add(int n1, int n2) {  // same name and parameters as the parent
        return n1 + n2 + 1;
    }
}
```

```java
Calculator obj = new AdvCalc();
System.out.println(obj.add(3, 4));  // 8: the object's version runs
```

`@Override` is optional but recommended. The compiler then reports an error if you are not really overriding anything.

| | Overloading | Overriding |
|---|---|---|
| Where | Usually the same class | Parent and child classes |
| Parameters | Must differ | Must be the same |
| Return type | Can differ | Same, or a subclass of the original |
| Chosen by | Compiler, from the arguments | JVM, from the actual object |
| Also called | Compile-time polymorphism | Runtime polymorphism |

## 33. Stack and Heap Memory

The JVM keeps data mainly in two areas:

| | Stack | Heap |
|---|---|---|
| Stores | Method calls and local variables | Objects and their instance variables |
| Order | Last in, first out (LIFO) | No fixed order |
| Belongs to | One thread | Shared by all threads |
| Cleared | When the method ends | By the garbage collector, when the object is no longer reachable |
| When full | `StackOverflowError` | `OutOfMemoryError` |

### Local and instance variables

| | Local variable | Instance variable |
|---|---|---|
| Declared | Inside a method | Inside a class, outside methods |
| Stored in | Stack | Heap, inside the object |
| Lives until | The method ends | The object is removed |
| Default value | None; you must set it before use | `0`, `false` or `null` |
| Copies | One per method call | One per object |

### Example

```java
class Calculator {
    int num = 5;                    // instance variable

    public int add(int n1, int n2) {
        return n1 + n2;             // n1, n2: local variables
    }
}

public class Demo {
    public static void main(String[] args) {
        int data = 10;
        Calculator obj = new Calculator();
        Calculator obj1 = new Calculator();

        int r1 = obj.add(3, 4);
        obj.num = 8;
        System.out.println(obj.num);   // 8
        System.out.println(obj1.num);  // 5: a separate object
    }
}
```

While `add` is running:

```text
        STACK                              HEAP
┌─ add() ────────────┐
│ n1 = 3             │
│ n2 = 4             │
│ this = 101 ────────┼──────┐
├─ main() ───────────┤      ▼
│ data = 10          │   ┌─ 101 ─────────┐
│ obj  = 101 ────────┼──→│ num = 5       │
│ obj1 = 205 ────────┼─┐ └───────────────┘
└────────────────────┘ │ ┌─ 205 ─────────┐
                       └→│ num = 5       │
                         └───────────────┘
```

1. Each method call gets its own **stack frame** holding its local variables.
2. `new` creates the object in the heap.
3. `obj` is on the stack and holds the **address** of the object. This address is the **link between the stack and the heap**. (101 and 205 are made-up addresses.)
4. When `add` ends, its frame is removed.

The code of a method is stored once in a separate area, the **method area**. It is not copied into every object.

### Two references, one object

```java
Calculator a = new Calculator();
Calculator b = a;  // copies the address, not the object
b.num = 20;
System.out.println(a.num);  // 20
```

**Easy to get wrong:** "primitives are on the stack" is true only for *local* primitives. `num` above is an `int`, but it is in the heap because it belongs to an object.

## 34. Arrays

An **array** stores several values of the same type under one name. Without it, you would need `i`, `j`, `k` and so on for every value.

```java
int[] nums = {3, 7, 2, 4};  // when you know the values
int[] marks = new int[4];   // when you know only the size: [0, 0, 0, 0]

nums[1] = 6;                    // change a value
System.out.println(nums[1]);    // 6
System.out.println(nums.length); // 4
```

- The **index** starts at 0, so the last index is `length - 1`.
- New arrays are filled with default values: `0`, `0.0`, `false` or `null`.
- An invalid index throws `ArrayIndexOutOfBoundsException` at runtime.
- `int[] nums` and `int nums[]` mean the same. The first is preferred.
- An array is an object, so it lives in the **heap**. `nums` holds its address.

```java
for (int i = 0; i < nums.length; i++) {
    System.out.println(nums[i]);
}
```

`System.out.println(nums)` prints something like `[I@1b6d3586`, not the values. Use `Arrays.toString(nums)` (from `java.util.Arrays`).

### Fixed and variable size, compared with C++

| | C++ | Java |
|---|---|---|
| Fixed size | `int arr[5];` | `int[] arr = new int[5];` |
| Size chosen at runtime | `new int[n]` | `new int[n]` |
| Can grow and shrink | `vector<int>` | `ArrayList<Integer>` |
| Memory freed by | You, if you used `new` | Garbage collector |

In Java, `n` can be a runtime value, but the size **cannot change** once the array is created. For a size that changes, use `ArrayList`:

```java
ArrayList<Integer> list = new ArrayList<>();
list.add(5);                      // like push_back
list.add(8);
System.out.println(list.get(0));  // 5
System.out.println(list.size());  // 2
```

`ArrayList` holds objects, so you write `Integer` and not `int`. It is covered in detail under collections.

### Drawbacks of arrays

- The size is fixed.
- All values must be of the same type.
- Inserting or deleting in the middle means shifting the other values.
- Searching an unsorted array means checking the values one by one.
- A large array needs one large continuous block of memory.

The advantage is speed: reading `nums[i]` takes the same time for any `i`.

## 35. Enhanced `for` Loop

Also called **for-each**. It gives you each value without using an index:

```java
for (int n : nums) {
    System.out.println(n);
}
```

Read it as "for each `n` in `nums`".

| Use normal `for` when | Use enhanced `for` when |
|---|---|
| You need the index | You only need the values |
| You want to change array values | You are only reading |
| You want to go backwards or skip | You want every value in order |

**Easy to get wrong:** `n` is a copy, so `n = 0` inside the loop does not change the array.

## 36. Multidimensional and Jagged Arrays

A 2D array is an **array of arrays**, like a table with rows and columns:

```java
int[][] nums = new int[3][4];            // 3 rows, 4 columns
int[][] table = {{1, 2, 3}, {4, 5, 6}};  // 2 rows, 3 columns
System.out.println(table[1][2]);         // 6
```

- `nums.length` is the number of rows.
- `nums[i].length` is the number of columns in row `i`.
- A 3D array is `new int[3][4][5]`.

### Random values

`Math.random()` gives a `double` from 0.0 up to, but not including, 1.0:

```java
int r = (int) (Math.random() * 100);  // 0 to 99
```

**Be careful with the brackets:** `(int) Math.random() * 100` is always `0`. The cast happens first and turns a value such as 0.73 into 0.

```java
for (int i = 0; i < nums.length; i++) {
    for (int j = 0; j < nums[i].length; j++) {
        nums[i][j] = (int) (Math.random() * 100);
    }
}

for (int[] row : nums) {      // each row is an array
    for (int value : row) {
        System.out.print(value + " ");
    }
    System.out.println();
}
```

### Jagged array

The rows have **different lengths**. Leave the column size empty and create each row separately:

```java
int[][] nums = new int[3][];
nums[0] = new int[3];
nums[1] = new int[4];
nums[2] = new int[2];
```

```text
nums ─→ [0] → □ □ □
        [1] → □ □ □ □
        [2] → □ □
```

Use `nums[i].length` in the inner loop, not a fixed number.

## 37. Array of Objects

```java
class Student {
    int rollno;
    String name;
    int marks;
}
```

```java
Student s1 = new Student();
s1.name = "Navin";
s1.marks = 88;

Student[] students = new Student[3];  // 3 empty places, not 3 students
students[0] = s1;

Student s2 = new Student();
s2.name = "Harsh";
s2.marks = 67;
students[1] = s2;

for (Student s : students) {
    if (s != null) {
        System.out.println(s.name + " : " + s.marks);
    }
}
```

`new Student[3]` creates only the array, and every place holds `null`. The array stores **addresses** of objects. Using `students[2].name` before setting `students[2]` throws a `NullPointerException`.

## 38. Strings

A **String** is a sequence of characters. It is a class, so a string is an object.

```java
String s1 = "Navin";              // string literal: normal way
String s2 = new String("Navin");  // using new: rarely needed
```

### Useful methods

For `String s = "Navin";`:

| Method | Result | Meaning |
|---|---|---|
| `s.length()` | `5` | Number of characters |
| `s.charAt(0)` | `'N'` | Character at an index |
| `s.concat(" Reddy")` | `"Navin Reddy"` | Joins; same idea as `+` |
| `s.equals("Navin")` | `true` | Compares the text |
| `s.toUpperCase()` | `"NAVIN"` | Capital letters |
| `s.substring(0, 3)` | `"Nav"` | From index 0 up to, but not including, 3 |

**`length` vs `length()`:** arrays use `nums.length` (a variable). Strings use `s.length()` (a method). `ArrayList` uses `list.size()`.

### `char` array

```java
char[] c = {'J', 'a', 'v', 'a'};
String s = new String(c);        // char array → String
char[] back = s.toCharArray();   // String → char array
```

Unlike C, a Java `char[]` has no `\0` at the end, and a `String` is not a `char[]`. `s[0]` is an error in Java, so use `s.charAt(0)`.

### String constant pool

The **string constant pool** is a special area **inside the heap**. Java stores each string literal there once and reuses it:

```java
String s1 = "Navin";
String s2 = "Navin";
String s3 = new String("Navin");

System.out.println(s1 == s2);       // true:  same object in the pool
System.out.println(s1 == s3);       // false: s3 is a separate object
System.out.println(s1.equals(s3));  // true:  same text
```

```text
  STACK              HEAP (inside the JVM)
┌─────────┐      ┌───────────────────────────┐
│ s1 ─────┼──┐   │  ┌─ String pool ───────┐  │
│ s2 ─────┼──┴───┼─→│  "Navin"            │  │
│         │      │  └─────────────────────┘  │
│ s3 ─────┼──────┼─→ "Navin" (separate)      │
└─────────┘      └───────────────────────────┘
```

**Always compare strings with `.equals()`.** `==` compares addresses.

### Strings are immutable

**Immutable** means it cannot be changed after it is created. **Mutable** means it can.

```java
String name = "Navin";
name.concat(" Reddy");
System.out.println(name);  // Navin: the original did not change

name = name + " Reddy";    // creates a new String; name now points to it
System.out.println(name);  // Navin Reddy
```

The variable `name` can point to another string, but the string object itself never changes.

Why Java does this:

- **Sharing:** many variables can safely use one string from the pool.
- **Security:** a file path or URL cannot change after it has been checked.
- **Threads:** several threads can read it safely.

## 39. `StringBuffer` and `StringBuilder`

These are **mutable** strings: they change the same object instead of creating a new one.

| | `String` | `StringBuffer` | `StringBuilder` |
|---|---|---|---|
| Can change | No | Yes | Yes |
| Thread-safe | Yes | Yes | No |
| Speed when changing often | Slow | Fast | Usually fastest |
| Use for | Normal text | Text changed by several threads (rare) | Building text, such as in a loop |

**Thread-safe** means several threads can use it at the same time without corrupting it. Both classes have the same methods.

```java
StringBuilder sb = new StringBuilder("Navin");
```

Each row continues from the one above:

| Method | `sb` after it | Meaning |
|---|---|---|
| `sb.append(" Reddy")` | `Navin Reddy` | Adds at the end |
| `sb.deleteCharAt(2)` | `Nain Reddy` | Removes the character at an index |
| `sb.insert(0, "Java ")` | `Java Nain Reddy` | Adds at an index |
| `sb.setLength(4)` | `Java` | Cuts to this length; a larger length adds empty (`\0`) characters |
| `sb.toString()` | `Java` | Gives a normal `String` |

### `length()` and `capacity()`

- **`length()`** is the number of characters stored.
- **`capacity()`** is how many it can hold before it needs more memory.

```java
StringBuilder a = new StringBuilder();         // capacity 16
StringBuilder b = new StringBuilder("Navin");  // length 5, capacity 21 (5 + 16)
b.ensureCapacity(100);                         // capacity is now at least 100
```

It grows automatically, like a C++ `vector`. `ensureCapacity()` is useful when you know the text will be large, because it avoids growing many times.

**Why it matters:** `s += "x"` in a loop copies the whole string each time. For 100,000 rounds, one test on this computer took about 750 ms with `String` and about 1 ms with `StringBuilder`.

`sb.equals(...)` does not compare text. Use `sb.toString().equals(...)`.

## 40. `static`

A `static` member belongs to the **class**, so all objects share one copy.

```java
class Mobile {
    String brand;        // each object has its own
    static String name;  // shared by all objects

    static {             // static block
        name = "Phone";
    }

    static void show(Mobile m) {
        System.out.println(m.brand + " : " + name);
    }
}
```

```java
Mobile m = new Mobile();
m.brand = "Apple";
Mobile.name = "SmartPhone";  // use the class name
Mobile.show(m);              // Apple : SmartPhone
```

| | Meaning |
|---|---|
| **Static variable** | One copy shared by all objects |
| **Static method** | Called with the class name, without an object |
| **Static block** | Runs once, when the class is initialized, before any constructor |

A static method cannot directly use instance variables, because it has no `this` object. Pass an object to it, as `show(Mobile m)` does.

This is why `main` is `static`: the JVM can call it without creating an object.

## 41. Encapsulation

**Encapsulation** is one of the four main ideas of OOP. It means keeping data and the methods that use it together in a class, and controlling access to that data.

1. Make the variables `private`.
2. Give access through `public` methods.

```java
class Human {
    private int age;
    private String name;

    public int getAge() {            // getter: reads the value
        return age;
    }

    public void setAge(int age) {    // setter: changes the value
        if (age < 0) {
            throw new IllegalArgumentException("Age cannot be negative");
        }
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```

```java
Human obj = new Human();
obj.age = -5;      // error: age has private access in Human
obj.setAge(30);    // works
```

**Why use it:** the setter can reject wrong values, you can make data read-only by not writing a setter, and you can change the inside of the class without breaking other code. A bank balance, for example, should change only through `deposit()` and `withdraw()`.

**Naming:** use `getAge()` and `setAge()`, and `isActive()` for a `boolean`. Spring and Hibernate often rely on these names, so follow them exactly. The course's repo has `SetAge` with a capital `S`, which does not follow the convention.

### Access modifiers

| Modifier | Same class | Same package | Child class in another package | Everywhere |
|---|---|---|---|---|
| `private` | Yes | No | No | No |
| *default* (nothing written) | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes | No |
| `public` | Yes | Yes | Yes | Yes |

A **package** is a folder of related classes. As a starting point, make variables `private` and make methods `public` only when other classes need them. A top-level class can only be `public` or default.

### Generating code in VS Code

You do not have to type getters, setters and constructors yourself:

1. Write the class and its private variables.
2. Right-click inside the class and choose **Source Action...**
3. Choose **Generate Getters and Setters** or **Generate Constructors**, then select the variables.

This needs the Extension Pack for Java. Eclipse has a **Source** menu, and IntelliJ uses **Alt + Insert**.

## 42. `this` Keyword

`this` refers to the **current object**: the one the method was called on.

### The problem it solves

```java
public void setAge(int age) {
    age = age;       // wrong: the parameter is assigned to itself
}
```

When a local variable and an instance variable have the same name, Java uses the local one. This is called **shadowing**. The object's `age` does not change, and there is no error.

```java
public void setAge(int age) {
    this.age = age;  // object's age = parameter age
}
```

### How the lecture reaches `this`

**Attempt 1: create another object.** This does not work, because it changes a different object:

```java
public void setAge(int age) {
    Human obj1 = new Human();
    obj1.age = age;   // changes the new object, not yours
}
```

**Attempt 2: pass the object.** This works, but you write `obj` twice:

```java
public void setAge(int age, Human obj) {
    obj.age = age;
}

obj.setAge(30, obj);
```

**Solution: `this`.** Java already gives the method the current object, so `obj.setAge(30)` is enough. Inside the method, `this` is `obj`.

### Passing an object to a method

Java copies the **address**, so both variables refer to the same object:

```java
static void birthday(Human h) {
    h.setAge(h.getAge() + 1);  // changes the original object
}

static void replace(Human h) {
    h = new Human();           // changes only the local copy of the address
}
```

Java is always **pass by value**. For objects, the value passed is the address. Java has no C++-style `&` reference parameter.

## 43. Constructors

A **constructor** sets up an object when it is created. It runs automatically with `new`.

Rules:

- It has the **same name as the class**.
- It has **no return type**, not even `void`.
- It runs once for each object.

```java
class Human {
    private int age;
    private String name;

    public Human() {                      // no parameters
        age = 12;
        name = "John";
    }

    public Human(int age, String name) {  // parameterized
        this.age = age;
        this.name = name;
    }
}
```

```java
Human h1 = new Human();             // John, 12
Human h2 = new Human(18, "Navin");  // Navin, 18
```

| | Method | Constructor |
|---|---|---|
| Name | Any | Same as the class |
| Return type | Required (or `void`) | None |
| Called | By you, any number of times | By `new`, once per object |

### Types of constructors

- **Default constructor:** added by the compiler when you write **no** constructor. It has no parameters.
- **No-argument constructor:** one you write yourself with no parameters. The lecture calls this "default" too.
- **Parameterized constructor:** takes values.

**Easy to get wrong:** if you write only `Human(int age, String name)`, Java no longer adds the default one, and `new Human()` is an error. Hibernate needs a no-argument constructor, so you will often write both.

If you write `void Human() { }`, it compiles, but it is a normal method and not a constructor.

### Constructor overloading

A class can have several constructors with different parameters, as above. Use `this(...)` to call one from another and avoid repeating code:

```java
public Human() {
    this(12, "John");  // calls Human(int, String)
}
```

### Anonymous object

An object without a variable name. It is useful when you need it only once:

```java
new Human(18, "Navin").getAge();
```

### Naming convention

| For | Style | Example |
|---|---|---|
| Class, interface, constructor | Every word starts with a capital | `MyData` |
| Variable, method | First word small, next words capital (camelCase) | `showMyMarks()` |
| Constant | All capitals with `_` | `MAX_SIZE` |

## Quick Revision

| Term | One line |
|---|---|
| JDK | Tools to develop and run Java |
| JShell | Try Java line by line |
| `javac` | Converts `.java` to `.class` |
| Bytecode | Instructions the JVM understands |
| JVM | Runs bytecode; starts from `main` |
| JIT | Converts frequently used bytecode to machine code while running |
| Platform independent | Same bytecode runs on any OS with a compatible JVM |
| Runtime | When the JVM is running the program |
| Variable | Named box that holds data in memory |
| Strongly typed | A variable only accepts compatible values |
| Primitive | 8 basic types that hold the value itself |
| Non-primitive | Holds a reference to an object |
| Unicode | Gives every character a number |
| Literal | Fixed value written directly in the code |
| Conversion | Automatic change from a smaller range to a larger one |
| Casting | Manual change using `(type)`; may lose data |
| Type promotion | `byte`, `short` and `char` become `int` in arithmetic |
| `++num` / `num++` | Add first, then use / use first, then add |
| Relational operators | Compare two values and give a `boolean` |
| Short-circuit | `&&` and `\|\|` skip the right side when the left decides the answer |
| Bitwise operators | Work on individual bits |
| Ternary | `condition ? a : b` |
| `switch` | Compares one value with fixed options; remember `break` |
| `for` / `while` / `do while` | Known count / unknown count / at least once |
| Class / object | Blueprint / real instance created with `new` |
| Overloading | Same name, different parameters |
| Overriding | Child class replaces the parent's method |
| Stack | Method calls and local variables |
| Heap | Objects and their instance variables |
| Array | Fixed number of values of the same type; index starts at 0 |
| Jagged array | 2D array whose rows have different lengths |
| `ArrayList` | Can grow and shrink, like a C++ `vector` |
| String pool | Area in the heap where string literals are shared |
| Immutable | Cannot change after it is created, such as `String` |
| `StringBuilder` / `StringBuffer` | Mutable; not thread-safe / thread-safe |
| `static` | Belongs to the class; shared by all objects |
| Encapsulation | Private data, accessed through methods |
| `this` | The current object |
| Constructor | Sets up an object; class name and no return type |

## Check Yourself

1. Why is Java platform independent when the JVM is not?
2. What is the difference between `javac Hello.java` and `java Hello`?
3. Why is `main` declared `static`?
4. What is the difference between `javac` and the JIT compiler?
5. Can you run a `.class` file with only a JRE? Can you compile a `.java` file with it?
6. What is the difference between a variable and a database?
7. Why does `float f = 6.5;` give an error?
8. Is `String` a primitive type?
9. Why is `char` 2 bytes in Java?
10. One `.java` file has three classes. How many `.class` files are created?
11. In `int age = 20;`, which part is the variable and which is the literal?
12. What does `System.out.println(012);` print, and why?
13. What is the difference between conversion and casting?
14. What is the value of `(byte) 257`, and why?
15. Why does `byte r = a * b;` fail when `a` and `b` are both `byte`?
16. If `num` is 7, what are `result` and `num` after `int result = num++;`?
17. What is the difference between `=` and `==`?
18. What is the value of `n` after `int n = 5; boolean r = n > 10 && ++n > 0;`?
19. What is the difference between `&&` and `&` on `boolean` values?
20. What happens if you forget `break` in a `switch`?
21. Which loop would you use to read database rows, and why?
22. What is the difference between a class and an object?
23. What is the difference between overloading and overriding?
24. An `int` instance variable: is it stored in the stack or the heap?
25. After `Calculator b = a;`, how many objects are there?
26. Can the size of an array change after it is created? What would you use instead?
27. Why is `(int) Math.random() * 100` always 0?
28. What does `new Student[3]` create?
29. What is the difference between `==` and `.equals()` for strings?
30. After `String s = "Navin"; s.concat(" Reddy");`, what is `s`?
31. When would you use `StringBuilder` instead of `String`?
32. Why do we make variables `private` and write getters and setters?
33. Why does `age = age;` in a setter not work?
34. When does Java add a default constructor?

<details>
<summary>Answers</summary>

1. The same bytecode runs everywhere, but each OS needs its own JVM to run it.
2. The first compiles source code to bytecode. The second starts the JVM and runs that bytecode.
3. So the JVM can call it without creating an object first.
4. `javac` converts source to bytecode before running. JIT converts bytecode to machine code while running.
5. Yes, you can run it. No, you cannot compile, because `javac` comes with the JDK.
6. A variable holds data temporarily while the program runs. A database stores it permanently.
7. `6.5` is a `double`, which does not fit safely in a `float`. Write `6.5f`.
8. No, it is a class.
9. Java uses Unicode, which has far more characters than 1 byte can represent.
10. Three, one for each class.
11. `age` is the variable and `20` is the literal.
12. `10`. The leading zero makes it octal: 1 × 8 + 2 = 10.
13. Conversion is automatic and goes to a larger range. Casting is written by you and can lose data.
14. `1`. A `byte` has 256 values, so it wraps around: 257 - 256 = 1.
15. Java promotes both to `int`, so the result is an `int`. Use `int r` or cast with `(byte) (a * b)`.
16. `result` is 7 and `num` is 8.
17. `=` stores a value. `==` compares two values and gives `true` or `false`.
18. `5`. The left side is `false`, so `++n` is skipped.
19. `&&` skips the right side when the left is `false`. `&` always evaluates both sides.
20. Java continues into the next cases until it finds a `break` or the `switch` ends.
21. `while`, because you do not know how many rows there are.
22. A class is the blueprint. An object is created from it in memory with `new`.
23. Overloading uses the same name with different parameters. Overriding redefines a parent's method in a child class with the same parameters.
24. The heap, because it is part of the object.
25. One. `a` and `b` hold the address of the same object.
26. No. Use an `ArrayList`.
27. The cast applies to `Math.random()` first and gives 0. Write `(int) (Math.random() * 100)`.
28. An array with 3 places, all `null`. It does not create any `Student` objects.
29. `==` checks whether both are the same object. `.equals()` compares the text.
30. Still `"Navin"`. Strings are immutable, and the new string was not stored.
31. When the text changes many times, such as in a loop.
32. To control how the data is read and changed, such as rejecting a negative age.
33. Both names refer to the parameter. Use `this.age = age;`.
34. Only when the class has no constructor at all.

</details>
