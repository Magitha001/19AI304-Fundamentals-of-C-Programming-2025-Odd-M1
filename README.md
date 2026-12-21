# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
#include <stdio.h>

int main(void) {
    printf("Integer literal   : %d\n", 75);
    printf("Float literal     : %.2f\n", 45.8f);
    printf("Character literal : %c\n", 'Q');
    printf("String literal    : %s\n", "C Programming Lab");

    return 0;
}
# Output:
Integer literal   : 75
Float literal     : 45.80
Character literal : Q
String literal    : C Programming Lab

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:
#include <stdio.h>

#define FREEZING_C 0.0
#define SCALE_FACTOR 1.8
#define OFFSET 32.0

int main(void) {
    const double celsius = 25.0;
    const char scale = 'F';

    double fahrenheit = (celsius * SCALE_FACTOR) + OFFSET;

    printf("Water Freezing Point : %.1f C\n", FREEZING_C);
    printf("Celsius Temperature  : %.1f C\n", celsius);
    printf("Converted Value      : %.1f %c\n", fahrenheit, scale);

    return 0;
}
# Output:
Water Freezing Point : 0.0 C
Celsius Temperature  : 25.0 C
Converted Value      : 77.0 F

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:
#include <stdio.h>

int main(void) {
    int units = 240;
    float rate = 6.50f;
    double total_bill = 1560.7525;
    char tariff_code = 'D';

    printf("Units (int)         : %d\n", units);
    printf("Rate (float)        : %.2f\n", rate);
    printf("Total Bill (double) : %.4lf\n", total_bill);
    printf("Tariff Code (char)  : %c\n", tariff_code);

    return 0;
}
# Output:
Units (int)         : 240
Rate (float)        : 6.50
Total Bill (double) : 1560.7525
Tariff Code (char)  : D

# Result: 

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main(void) {
    int a, b;

    printf("Enter two integers: ");
    if (scanf("%d %d", &a, &b) != 2) {
        printf("Invalid input. Please enter two integers.\n");
        return 1;
    }

    printf("\nArithmetic Operations:\n");
    printf("%d + %d = %d\n", a, b, a + b);
    printf("%d - %d = %d\n", a, b, a - b);
    printf("%d * %d = %d\n", a, b, a * b);

    if (b != 0) {
        printf("%d / %d = %d\n", a, b, a / b);
        printf("%d %% %d = %d\n", a, b, a % b);
    } else {
        printf("Division and modulus skipped (divisor is 0).\n");
    }

    printf("\nBitwise Operations:\n");
    printf("%d & %d  = %d\n", a, b, a & b);
    printf("%d | %d  = %d\n", a, b, a | b);
    printf("%d ^ %d  = %d\n", a, b, a ^ b);
    printf("~%d     = %d\n", a, ~a);
    printf("~%d     = %d\n", b, ~b);

    if (a >= 0) {
        printf("%d << 1 = %d\n", a, a << 1);
        printf("%d >> 1 = %d\n", a, a >> 1);
    } else {
        printf("Bit shifts skipped (first integer is negative).\n");
    }

    return 0;
    }
# Output:
Arithmetic Operations:
3 + 20 = 23
3 - 20 = -17
3 * 20 = 60
3 / 20 = 0
3 % 20 = 3

Bitwise Operations:
3 & 20  = 0
3 | 20  = 23
3 ^ 20  = 23
~3     = -4
~20     = -21
3 << 1 = 6
3 >> 1 = 1

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main(void) {
    char ch;

    printf("Enter a character: ");
    if (scanf("%c", &ch) != 1) {
        return 1;
    }

    int is_vowel = (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
                    ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U');
    int is_alpha = (ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z');
    int is_digit = (ch >= '0' && ch <= '9');

    const char *label = is_vowel
        ? "Vowel"
        : is_alpha
            ? "Consonant"
            : is_digit
                ? "Digit"
                : "Special symbol";

    printf("'%c' is a %s.\n", ch, label);

    return 0;
}
# Output:
Enter a character: k
'k' is a Consonant.

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


