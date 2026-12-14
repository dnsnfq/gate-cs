# **C Programming — Chapter 1: C Fundamentals**

## **1.4 Tokens in C**

**Previous sections completed:**

- 1.1 Introduction to C
- 1.2 Structure of a C Program
- 1.3 Compilation and Execution Process

**Current section:** 1.4 Tokens in C

### **1.4.1 What are tokens?**

A token is the smallest meaningful unit recognised by the C compiler during lexical analysis.

Consider:

```
int result = a + b;
```

The compiler identifies the following tokens:

| Token    | Classification |
| -------- | -------------- |
| `int`    | Keyword        |
| `result` | Identifier     |
| `=`      | Operator       |
| `a`      | Identifier     |
| `+`      | Operator       |
| `b`      | Identifier     |
| `;`      | Punctuator     |

Spaces are generally used to separate tokens, but they are not themselves tokens.

For example:

```
int result;
```

And:

```
int     result;
```

Both contain the same sequence of tokens.

### **1.4.2 Classification of tokens**

C tokens are commonly classified into six categories:

1. Keywords
2. Identifiers
3. Constants
4. String literals
5. Operators
6. Punctuators

Let's understand each.

### **A. Keywords**

Keywords are reserved words that have predefined meanings in the C language.

Examples:

```
int
char
float
if
else
while
for
return
switch
break
continue
```

You cannot use a keyword as an ordinary identifier.

For example:

```
int return = 10;  // Invalid
```

We will cover all standard C keywords in Section 1.5.

### **B. Identifiers**

Identifiers are names given to program entities, such as:

- Variables
- Functions
- Arrays
- Structures
- Unions
- Labels

Example:

```
int student_age;
float salary;
void calculate_total(void);
```

Here:

- `student_age` is an identifier.
- `salary` is an identifier.
- `calculate_total` is an identifier.

Rules for identifiers:

1. They can contain letters, digits and underscores.
2. They cannot begin with a digit.
3. They cannot contain spaces.
4. They cannot be keywords.
5. C identifiers are case-sensitive.

Examples:

| Identifier    | Validity |
| ------------- | -------- |
| `total`       | Valid    |
| `_count`      | Valid    |
| `value123`    | Valid    |
| `123value`    | Invalid  |
| `total-value` | Invalid  |
| `float`       | Invalid  |
| `Total`       | Valid    |
| `total`       | Valid    |

Notice that `Total` and `total` are different identifiers.

**GATE consideration:** C also has reserved identifier rules. Certain identifiers beginning with underscores are reserved for the implementation, particularly at file scope. Avoid using such names in ordinary programs.

### **C. Constants**

Constants represent fixed values.

Examples:

```
10
3.14
'A'
100U
```

Common categories include:

- Integer constants
- Floating-point constants
- Character constants
- Enumeration constants

Example:

```
int age = 25;
float pi = 3.14f;
char grade = 'A';
```

Here, `25`, `3.14f` and `'A'` are constants.

We will study their types and representations in Section 1.6.

### **D. String literals**

A string literal is a sequence of characters enclosed in double quotation marks.

Example:

```
"Hello World"
"Gate Preparation"
"12345"
```

Consider:

```
char name[] = "Danishan";
```

The string literal is used to initialise the character array.

An important distinction:

```
'A'
```

is a character constant.

Whereas:

```
"A"
```

is a string literal.

In C:

- `'A'` has type `int`.
- `"A"` is an array of two `char` elements, including the terminating null character.

This distinction is particularly important for GATE.

### **E. Operators**

Operators perform operations on operands.

Examples:

```
+
-
*
/
%
==
!=
&&
||
```

Example:

```
int result = a + b;
```

Here, `+` is an operator.

Operators will be covered in detail in Chapter 2.

### **F. Punctuators**

Punctuators provide structural information to the C compiler.

Examples:

```
;
,
()
{}
[]
:
.
->
```

Their purposes include:

| Punctuator | Purpose                                            |
| ---------- | -------------------------------------------------- |
| `;`        | Terminates a declaration or statement              |
| `,`        | Separates expressions or declarations              |
| `()`       | Function calls and grouping                        |
| `{}`       | Defines a block                                    |
| `[]`       | Array subscripting                                 |
| `:`        | Used in labels and conditional expressions         |
| `.`        | Structure or union member access                   |
| `->`       | Structure or union member access through a pointer |

## **1.4.3 Tokenisation and longest-match rule**

This is particularly interesting from the GATE perspective.

During lexical analysis, the compiler identifies tokens from the source code.

When the next token can be identified in multiple ways, C generally uses the longest sequence of characters that can form a preprocessing token.

This is commonly called the **maximal munch rule**.

Consider:

```
int a = 10;
int b = 20;

int result = a+++b;
```

How will the expression be tokenised?

The relevant sequence is:

```
a+++b
```

The compiler identifies:

```
a++ + b
```

Not:

```
a + ++b
```

Why?

Because the longest valid token is `++`, which is recognised first.

Therefore, the expression is equivalent to:

```
(a++) + b
```

The result is 30, and `a` is incremented afterwards.

Another example:

```
int x = 10;
int y = 5;

int result = x---y;
```

Tokenisation:

```
x-- - y
```

Not:

```
x - --y
```

This gives:

\\[ 10-5=5 \\]

**Important:** Tokenisation happens before expression parsing. Operator precedence cannot change how characters have already been divided into tokens.

## **1.4.4 Whitespace and token separation**

Whitespace includes:

- Spaces
- Horizontal tabs
- Newlines
- Other whitespace characters recognised by the language's lexical rules.

Consider:

```
int a = 10;
```

And:

```
int
a
=
10
;
```

Both represent the same sequence of tokens.

However, whitespace can affect tokenisation.

Consider:

```
int a = 10;
```

Versus:

```
inta = 10;
```

In the second example, `inta` is a single identifier, not the keyword `int` followed by identifier `a`.

Similarly:

```
int x = 10;
```

And:

```
intx = 10;
```

These are not equivalent.

## **1.4.5 Comments and tokens**

Consider:

```
int a = 10; // Variable declaration
```

The comment is not a token in the resulting C token sequence.

An interesting rule is that comments are replaced by a single space during translation-phase processing.

For example:

```
int/**/value = 10;
```

Is effectively processed as:

```
int value = 10;
```

It does not become:

```
intvalue = 10;
```

This is a useful lexical-analysis detail.

## **1.4.6 Preprocessing tokens versus C tokens**

There is a subtle distinction here.

C translation begins by identifying preprocessing tokens.

After preprocessing directives and macro expansion have been handled, the resulting source is converted into the normal C tokens used for syntactic and semantic analysis.

For most introductory questions, you can simply think of tokens as the smallest meaningful units of C source code.

However, for macro-related questions, remember that preprocessing tokens and ordinary C tokens are not exactly the same concept.

# **1.5 Keywords and Identifiers**

Now let's examine keywords in more detail.

## **1.5.1 Standard C keywords**

The following table lists the traditional 32 keywords introduced by C89/C90.

| Category           | Keywords                                  |
| ------------------ | ----------------------------------------- |
| Data types         | `char`, `int`, `float`, `double`, `void`  |
| Type modifiers     | `short`, `long`, `signed`, `unsigned`     |
| Storage classes    | `auto`, `register`, `static`, `extern`    |
| Decision making    | `if`, `else`, `switch`, `case`, `default` |
| Loops              | `for`, `while`, `do`                      |
| Jump statements    | `break`, `continue`, `goto`, `return`     |
| User-defined types | `struct`, `union`, `enum`, `typedef`      |
| Type qualifiers    | `const`, `volatile`                       |
| Other              | `sizeof`                                  |

C99 introduced five additional keywords:

```
inline
restrict
_Bool
_Complex
_Imaginary
```

C11 introduced seven additional keywords:

```
_Alignas
_Alignof
_Atomic
_Generic
_Noreturn
_Static_assert
_Thread_local
```

C23 introduced additional keywords and keyword spellings, including:

```
bool
true
false
nullptr
typeof
typeof_unqual
constexpr
```

Some earlier underscore-prefixed forms also have alternative spellings in C23.

For GATE, we will primarily focus on the commonly used keywords and their semantics rather than memorising every standard revision.

## **1.5.2 Case sensitivity**

C is case-sensitive.

Consider:

```
int value = 10;
int Value = 20;
int VALUE = 30;
```

These are three separate identifiers.

Similarly:

```
int main(void)
```

is valid, but:

```
int Main(void)
```

does not define the standard program entry-point function `main`.

## **1.5.3 Identifier naming rules**

Consider:

```
int _value;
int value_1;
int studentMarks;
int total_amount;
```

All are valid identifiers.

However:

```
int 1value;
int student marks;
int total-amount;
```

These are invalid.

Remember that identifiers can contain underscores, but cannot contain hyphens as ordinary identifier characters.

## **1.5.4 Scope of identifier uniqueness**

Identifiers do not always need to be unique throughout the entire program.

For example:

```
int value = 100;

int main(void)
{
    int value = 200;

    printf("%d", value);

    return 0;
}
```

The local variable shadows the file-scope variable within its scope.

The output is:

```
200
```

We will study this properly in Section 1.10.

# **1.6 Constants and Literals**

A constant is a value that does not change during the relevant execution.

In C, we need to distinguish between different kinds of constants and between constants and constant objects.

## **1.6.1 Integer constants**

Examples:

```
10
25
100
```

C supports different integer constant bases.

**Decimal:**

```
int a = 10;
```

**Octal:**

```
int b = 012;
```

An integer constant beginning with `0` is interpreted as octal.

Therefore:

\\[ 012_8 = 10\_{10} \\]

**Hexadecimal:**

```
int c = 0xA;
```

Hexadecimal constants begin with `0x` or `0X`.

Therefore:

\\[ 0xA = 10\_{10} \\]

**Binary:**

C23 supports binary integer constants:

```
int d = 0b1010;
```

This represents decimal 10.

Do not assume binary integer constants are supported by older C standards.

### **Integer constant suffixes**

Suffixes influence the type of integer constants.

| Suffix       | Meaning            |
| ------------ | ------------------ |
| `U` or `u`   | Unsigned           |
| `L` or `l`   | Long               |
| `LL` or `ll` | Long long          |
| `UL`         | Unsigned long      |
| `ULL`        | Unsigned long long |

Examples:

```
10U
100L
200LL
300UL
400ULL
```

The exact type of an integer constant is determined by its base, value and suffix according to the standard's candidate-type rules.

## **1.6.2 Floating-point constants**

Examples:

```
3.14
10.5
0.25
```

By default, a floating-point constant without a suffix has type `double`.

Examples:

```
3.14       // double
3.14f      // float
3.14L      // long double
```

Scientific notation is also supported:

```
1.5e2
```

This represents:

\\[ 1.5 \times 10^2 = 150 \\]

Similarly:

```
2.5e-2
```

Represents:

\\[ 2.5 \times 10^{-2} = 0.025 \\]

## **1.6.3 Character constants**

Character constants are enclosed in single quotes.

Examples:

```
'A'
'b'
'5'
'\n'
'\t'
```

An important C-specific rule:

An ordinary character constant such as `'A'` has type `int`, not `char`.

Example:

```
printf("%zu", sizeof('A'));
```

On a typical system where `sizeof(int) = 4`, the output is:

```
4
```

However, the numeric value of `'A'` depends on the execution character set. On ASCII-compatible systems, it is 65.

## **1.6.4 Escape sequences**

Escape sequences represent special characters.

| Escape sequence | Meaning               |
| --------------- | --------------------- |
| `\n`            | Newline               |
| `\t`            | Horizontal tab        |
| `\r`            | Carriage return       |
| `\b`            | Backspace             |
| `\a`            | Alert                 |
| `\\`            | Backslash             |
| `\'`            | Single quotation mark |
| `\"`            | Double quotation mark |
| `\0`            | Null character        |

Example:

```
printf("Hello\nWorld");
```

Output:

```
Hello
World
```

## **1.6.5 String literals**

String literals are enclosed in double quotes.

Example:

```
"Hello"
```

A string literal automatically includes a terminating null character.

Conceptually, the string:

```
"ABC"
```

Contains:

```
'A' 'B' 'C' '\0'
```

Therefore:

```
sizeof("ABC")
```

is 4.

A critical distinction:

```
char str[] = "ABC";
```

Creates a modifiable array containing four characters.

But:

```
char *str = "ABC";
```

Makes `str` point to a string literal. Attempting to modify that literal produces undefined behaviour.

# **Chapter 1 — Updated Progress Tracker**

| Section | Topic                         | Status  |
| ------- | ----------------------------- | ------- |
| 1.1     | Introduction to C             | Revised |
| 1.2     | Structure of a C Program      | Revised |
| 1.3     | Compilation and Execution     | Revised |
| 1.4     | Tokens in C                   | Revised |
| 1.5     | Keywords and Identifiers      | Revised |
| 1.6     | Constants and Literals        | Revised |
| 1.7     | Variables and Declarations    | Next    |
| 1.8     | Fundamental Data Types        | Pending |
| 1.9     | Type Modifiers and Qualifiers | Pending |
| 1.10    | Scope, Lifetime and Linkage   | Pending |

**Next installment:**

- 1.7 Variables and Declarations
- Declaration versus definition
- Initialisation versus assignment
- Local and global variables
- Multiple declarations
- Uninitialised variables
- Storage duration basics

We'll continue in this order without jumping ahead to unrelated topics.