Understood. From now on, I'll use **plain Markdown only**. No interactive components, cards, badges, or special formatting. Everything will be suitable for saving directly as `.md` files in your repository.

# **C Programming — Chapter 1: C Fundamentals**

**Preparation:** GATE 2027 — Computer Science and Information Technology\
**Approach:** Revision for someone with existing programming experience\
**Chapter status:** In Progress

## **Chapter contents**

We'll cover the following topics sequentially:

| Section | Topic                             | Status  |
| ------- | --------------------------------- | ------- |
| 1.1     | Introduction to C                 | Pending |
| 1.2     | Structure of a C Program          | Pending |
| 1.3     | Compilation and Execution Process | Pending |
| 1.4     | Tokens in C                       | Pending |
| 1.5     | Keywords and Identifiers          | Pending |
| 1.6     | Constants and Literals            | Pending |
| 1.7     | Variables and Declarations        | Pending |
| 1.8     | Fundamental Data Types            | Pending |
| 1.9     | Type Modifiers and Qualifiers     | Pending |
| 1.10    | Scope, Lifetime and Linkage       | Pending |

# **1.1 Introduction to C**

## **1.1.1 What is C?**

C is a general-purpose, procedural, statically typed, compiled programming language developed by Dennis Ritchie at Bell Labs in the early 1970s.

It was primarily developed for implementing the UNIX operating system.

Some important characteristics:

1. **Procedural:** Programs are organised around functions and procedures.
2. **Statically typed:** Types are determined during compilation.
3. **Compiled:** Source code is translated into machine code through a compilation toolchain.
4. **Portable:** Programs can be compiled on different platforms with appropriate implementations and adjustments.
5. **Low-level memory access:** Supports pointers and direct memory manipulation through its language facilities.
6. **Efficient:** Provides relatively little runtime overhead.
7. **Structured:** Supports functions, loops, conditional statements and block structures.

## **1.1.2 C Language Standards**

Understanding the evolution of C is useful because GATE questions sometimes depend on standard language behaviour.

| Standard     | Year | Important development                                                          |
| ------------ | ---- | ------------------------------------------------------------------------------ |
| K&R C        | 1978 | First widely influential description of C                                      |
| ANSI C (C89) | 1989 | First standardisation by ANSI                                                  |
| ISO C (C90)  | 1990 | International standard                                                         |
| C99          | 1999 | Variable-length arrays, `long long`, inline functions, designated initialisers |
| C11          | 2011 | Multithreading support, `_Generic`, alignment features                         |
| C17/C18      | 2018 | Defect corrections to C11                                                      |
| C23          | 2023 | Latest published major C standard revision                                     |

For our preparation, we will primarily use standard C semantics and explicitly mention when behaviour depends on the language version.

**Important:** Compiler behaviour is not automatically equivalent to standard C behaviour. A program compiling successfully does not mean every expression in it has well-defined behaviour.

## **1.1.3 C versus C++**

A common conceptual distinction:

| C                                                         | C++                           |
| --------------------------------------------------------- | ----------------------------- |
| Procedural language                                       | Multi-paradigm language       |
| No built-in classes                                       | Supports classes and objects  |
| No function overloading                                   | Supports function overloading |
| No references as a language type                          | Supports references           |
| Uses `malloc()` and `free()` for dynamic allocation       | Supports `new` and `delete`   |
| Does not support exception handling as a language feature | Supports exception handling   |

C and C++ share much syntax, but they are different languages with different standards and type rules.

For GATE C programming, always evaluate code according to C rules, not C++ rules.

# **1.2 Structure of a C Program**

Consider a simple C program:

```
#include <stdio.h>

#define PI 3.14159

int global_variable = 100;

int add(int a, int b);

int main(void)
{
    int x = 10;
    int y = 20;

    int result = add(x, y);

    printf("Result = %d\n", result);

    return 0;
}

int add(int a, int b)
{
    return a + b;
}
```

Let's understand its components.

## **1.2.1 Documentation Section**

Comments provide information about the program.

C supports two types of comments:

**Single-line comment:**

```
// This is a single-line comment
```

**Multi-line comment:**

```
/*
   This is a
   multi-line comment
*/
```

Important points:

- Comments are ignored during compilation, except that comment removal participates in translation-phase processing.
- C does not support nested block comments.
- Comments do not affect program execution.

For example:

```
/* Outer comment
   /* Inner comment */
*/
```

This is not a valid way to nest block comments. The first `*/` terminates the comment.

## **1.2.2 Preprocessor Directives**

Example:

```
#include <stdio.h>
#define MAX 100
```

Preprocessor directives begin with `#`.

They are handled during the preprocessing stage.

Common directives:

| Directive  | Purpose                               |
| ---------- | ------------------------------------- |
| `#include` | Includes a header file                |
| `#define`  | Defines a macro                       |
| `#undef`   | Removes a macro definition            |
| `#ifdef`   | Checks whether a macro is defined     |
| `#ifndef`  | Checks whether a macro is not defined |
| `#if`      | Conditional preprocessing             |
| `#else`    | Alternative preprocessing branch      |
| `#elif`    | Additional conditional branch         |
| `#endif`   | Ends conditional preprocessing        |

Example:

```
#define SIZE 10

int arr[SIZE];
```

During preprocessing, the macro name `SIZE` is replaced by its replacement list.

Conceptually:

```
int arr[10];
```

Important distinction:

`#define` performs preprocessing token replacement. It does not create a typed variable or a normal runtime constant.

## **1.2.3 Global Declarations**

Declarations outside all functions have file scope.

Example:

```
int count = 10;

int main(void)
{
    return 0;
}
```

Here, `count` is declared outside `main()`.

It has static storage duration because it is an ordinary file-scope object.

We will revisit storage duration, scope and linkage later.

## **1.2.4 Function Declaration (Prototype)**

Example:

```
int add(int a, int b);
```

This informs the compiler about:

- Function name.
- Return type.
- Number of parameters.
- Parameter types.

It allows the compiler to check function calls before encountering the actual function definition.

A function declaration is also called a function prototype when it specifies parameter types.

## **1.2.5 Main Function**

The execution of a hosted C program begins at `main()`.

Standard forms include:

```
int main(void)
{
    return 0;
}
```

And:

```
int main(int argc, char *argv[])
{
    return 0;
}
```

Important points:

- `int` is the standard return type for `main` in hosted C.
- `void` inside `main(void)` explicitly indicates that it accepts no parameters.
- Returning `0` indicates successful termination.
- In hosted C, reaching the closing brace of `main` is equivalent to returning zero.

A common GATE distinction:

```
int main()
```

In C, unlike C++, an empty parameter list in a function declaration does not provide a prototype specifying that the function accepts no arguments. For a definition, it specifies that the function has no parameters, but `int main(void)` is the clearer standard form.

## **1.2.6 Function Definition**

Example:

```
int add(int a, int b)
{
    return a + b;
}
```

A function definition contains:

1. Return type.
2. Function name.
3. Parameter list.
4. Function body.

The function can be called from another function:

```
int result = add(10, 20);
```

# **1.3 Compilation and Execution Process**

This is an important foundational topic.

A C program typically passes through four major stages:

1. Preprocessing
2. Compilation
3. Assembly
4. Linking

The resulting executable is then loaded and executed by the operating system.

## **1.3.1 Preprocessing**

Input:

```
#include <stdio.h>

#define VALUE 10

int main(void)
{
    printf("%d", VALUE);
    return 0;
}
```

During preprocessing:

- Header inclusion is processed.
- Macros are expanded.
- Conditional compilation is handled.
- Comments are replaced during translation-phase processing.

The preprocessed source contains the expanded content.

Example:

```
printf("%d", 10);
```

Command using GCC:

```
gcc -E program.c -o program.i
```

Output file: `program.i`

## **1.3.2 Compilation**

The compiler translates preprocessed C code into assembly language.

During this stage, the compiler performs:

- Syntax analysis.
- Semantic analysis.
- Type checking.
- Intermediate representation generation.
- Optimisation.
- Assembly code generation.

Command:

```
gcc -S program.i -o program.s
```

Output file: `program.s`

Note: Actual compiler pipelines can contain additional intermediate stages and representations.

## **1.3.3 Assembly**

The assembler translates assembly instructions into machine code.

The result is generally an object file.

Command:

```
gcc -c program.s -o program.o
```

Output file: `program.o`

An object file generally contains:

- Machine instructions.
- Data sections.
- Symbol information.
- Relocation information.

It may not yet be a complete executable.

## **1.3.4 Linking**

The linker combines object files and required libraries.

Its responsibilities include:

- Resolving external symbols.
- Connecting function references to definitions.
- Combining required object code.
- Handling relocations.
- Producing the final executable.

Example:

```
gcc program.o -o program
```

## **1.3.5 Complete compilation pipeline**

```
        C Source Code
             |
             v
       Preprocessor
             |
             v
      Expanded Source
             |
             v
         Compiler
             |
             v
       Assembly Code
             |
             v
         Assembler
             |
             v
         Object File
             |
             v
          Linker
             |
             v
       Executable File
             |
             v
           Loader
             |
             v
          Execution
```

## **1.3.6 Important distinction: Compiler versus Linker**

Consider:

```
#include <stdio.h>

int main(void)
{
    display();
    return 0;
}
```

Suppose `display()` has not been declared or defined.

This can cause a compilation-time diagnostic because the function call violates C's declaration requirements.

Now consider:

```
void display(void);

int main(void)
{
    display();
    return 0;
}
```

The function has been declared, but suppose no definition is provided anywhere in the linked program.

Compilation may succeed, but linking will generally fail because the linker cannot resolve the external function reference.

This distinction is useful in questions involving compilation errors, linker errors and undefined references.

# **1.4 Important GATE Takeaways**

1. C is a statically typed, procedural language.
2. C89/C90, C99, C11, C17 and C23 are important standards.
3. Preprocessor directives are processed before compilation.
4. `#define` performs macro replacement, not variable declaration.
5. `int main(void)` explicitly declares a function accepting no parameters.
6. `main` returns an integer in hosted C.
7. Compilation and linking are different stages.
8. An object file is not necessarily a complete executable.
9. A successful compilation does not guarantee defined runtime behaviour.

# **Chapter 1 — Progress Tracker**

| Section | Topic                         | Status  |
| ------- | ----------------------------- | ------- |
| 1.1     | Introduction to C             | Revised |
| 1.2     | Structure of a C Program      | Revised |
| 1.3     | Compilation and Execution     | Revised |
| 1.4     | Tokens in C                   | Pending |
| 1.5     | Keywords and Identifiers      | Pending |
| 1.6     | Constants and Literals        | Pending |
| 1.7     | Variables and Declarations    | Pending |
| 1.8     | Fundamental Data Types        | Pending |
| 1.9     | Type Modifiers and Qualifiers | Pending |
| 1.10    | Scope, Lifetime and Linkage   | Pending |

**Next section: 1.4 — Tokens in C**

We'll cover tokens, their classification, lexical rules, punctuators, operators, and how the compiler identifies individual tokens. These concepts will provide the foundation for the remaining chapters.

*This is our first revision installment, not the completion of Chapter 1.*