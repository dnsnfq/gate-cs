# **C Program: Demonstrating Common Preprocessor Directives**

The following program demonstrates all nine preprocessor directives in one program.

```c
#include <stdio.h>              // Includes the standard input/output header

#define PI 3.14159              // Defines a macro
#define VERSION 2               // Defines another macro
#define DEBUG                   // Defines a macro without a value

#undef VERSION                  // Removes the VERSION macro definition

#ifdef DEBUG                    // Checks whether DEBUG is defined
    #define MESSAGE "Debug mode is ON"
#else
    #define MESSAGE "Debug mode is OFF"
#endif

#ifndef MAX_VALUE               // Checks whether MAX_VALUE is not defined
    #define MAX_VALUE 100
#endif

#if MAX_VALUE > 100             // Checks a condition during preprocessing
    #define LIMIT_MESSAGE "Maximum value is greater than 100"
#elif MAX_VALUE == 100          // Checks another condition
    #define LIMIT_MESSAGE "Maximum value is exactly 100"
#else                           // Alternative preprocessing branch
    #define LIMIT_MESSAGE "Maximum value is less than 100"
#endif                          // Ends the conditional preprocessing block

int main()
{
    float radius, area;

    printf("Enter the radius of a circle: ");
    scanf("%f", &radius);

    area = PI * radius * radius;

    printf("\n--- Program Output ---\n");
    printf("PI = %.5f\n", PI);
    printf("Radius = %.2f\n", radius);
    printf("Area = %.2f\n", area);

    printf("\n%s\n", MESSAGE);
    printf("%s\n", LIMIT_MESSAGE);

    printf("Maximum allowed value = %d\n", MAX_VALUE);

    return 0;
}
```

## **1. Understanding each directive**

| Directive  | Where used               | What happens                                          |
| ---------- | ------------------------ | ----------------------------------------------------- |
| `#include` | `#include <stdio.h>`     | Includes the standard input/output header.            |
| `#define`  | `#define PI 3.14159`     | Creates a macro named `PI`.                           |
| `#undef`   | `#undef VERSION`         | Removes the definition of `VERSION`.                  |
| `#ifdef`   | `#ifdef DEBUG`           | Checks whether `DEBUG` exists.                        |
| `#ifndef`  | `#ifndef MAX_VALUE`      | Checks whether `MAX_VALUE` does not exist.            |
| `#if`      | `#if MAX_VALUE > 100`    | Checks a compile-time condition.                      |
| `#else`    | `#else`                  | Provides an alternative branch.                       |
| `#elif`    | `#elif MAX_VALUE == 100` | Checks another condition if previous conditions fail. |
| `#endif`   | `#endif`                 | Ends a conditional preprocessing block.               |

## **2. Expected output**

If you enter `5` as the radius:

```
Enter the radius of a circle: 5

--- Program Output ---
PI = 3.14159
Radius = 5.00
Area = 78.54

Debug mode is ON
Maximum value is exactly 100
Maximum allowed value = 100
```

## **3. Important concepts to understand**

**1. Preprocessor directives execute before compilation.**

They begin with `#` and are handled by the preprocessor, not executed as ordinary C statements.

**2. Macros are replaced before compilation.**

For example:

```
#define PI 3.14159

area = PI * radius * radius;
```

The preprocessor effectively replaces it with:

```
area = 3.14159 * radius * radius;
```

**3. Conditional compilation is different from normal conditional statements.**

| Preprocessor | C language           |
| ------------ | -------------------- |
| `#if`        | `if`                 |
| `#else`      | `else`               |
| `#elif`      | Similar to `else if` |
| `#endif`     | No direct equivalent |

The preprocessor decides which sections of code are included before the compiler processes the program.

**4.&#x20;**`#undef`**&#x20;removes a macro, not a variable.**

For example:

```
#define VERSION 2
#undef VERSION
```

After `#undef`, `VERSION` is no longer a defined macro.

**Practice exercise:** Try changing `#define MAX_VALUE 100` to `#define MAX_VALUE 150`, then run the program again. Observe how the output changes without modifying the `main()` function.