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

</details>
