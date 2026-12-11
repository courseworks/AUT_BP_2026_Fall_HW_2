<h1 align="center">AUT_BP_2026_Fall Homework 2</h1>

<p align="center"><strong>Conditional Statements and Loops</strong></p>
<p align="center"><strong>Deadline: 4 Dey 1405 — Friday, December 25, 2026 — 23:59 (Tehran time)</strong></p>

---

## Instructions

- **Submission Method:** Submit your `.c` source files via your account at [courses.aut.ac.ir](https://courses.aut.ac.ir/).
- **Starter Files:** Complete the provided `.c` starter files in this repository. Each file corresponds to one problem; keep the filenames unchanged.
- **File Naming Convention:** Save each solution using the filename specified in the problem. Compress all seven source files into a ZIP archive named `StudentNumber_HW2.zip`.
- **Allowed Topics:** Use standard C, conditional statements, arithmetic and logical operators, and loops (`for`, `while`, or `do-while`). Use `stdio.h` for input and output.
- **Restrictions:** Do not use arrays, strings for processing input data, user-defined functions other than `main`, recursion, or the CS50 library. String literals used with `printf` and `scanf` are allowed.
- **Input Assumptions:** All input tokens are valid integers within the stated input ranges, unless a problem explicitly requires checking their values. Non-integer input handling is not required.
- **Output Format:** Follow the examples exactly, including capitalization, punctuation, and spaces. Do not print additional prompts or messages. End each output line with a newline.
- **Plagiarism Notice:** All submissions must be your own work. Plagiarism will result in disciplinary action.

---

## Table of Contents

1. [ATM PIN Verification](#1-atm-pin-verification)
2. [Cash — Minimum Coin Change](#2-cash--minimum-coin-change)
3. [Collatz Sequence](#3-collatz-sequence)
4. [Prime Numbers up to a Specified Number](#4-prime-numbers-up-to-a-specified-number)
5. [Mario — Double Pyramid](#5-mario--double-pyramid)
6. [Number Analyzer](#6-number-analyzer)
7. [Credit — Card Number Validator](#7-credit--card-number-validator)

---

## 1. ATM PIN Verification

**Source file:** `Q1_atm.c`

### Description

An automated teller machine (ATM) protects a bank account with a four-digit personal identification number (PIN). The correct PIN is `4826`, and the user has at most three attempts to enter it.

Write a C program that simulates the verification process according to these rules:

- Before reading the first PIN, print `Enter your PIN code:` once.
- If the entered PIN matches the correct PIN, print `Access granted.` and terminate immediately.
- After an incorrect attempt, if another attempt is available, print the number of remaining attempts and read the next PIN.
- After three incorrect attempts, print `Account locked.` and terminate.
- Use `attempt remaining` when only one attempt is left and `attempts remaining` otherwise.

### Example Input/Output

**Example 1 — Correct PIN on the second attempt**

Input:

```text
1234
4826
```

Output:

```text
Enter your PIN code:
Incorrect PIN. 2 attempts remaining.
Access granted.
```

**Example 2 — Three incorrect attempts**

Input:

```text
1234
1111
9999
```

Output:

```text
Enter your PIN code:
Incorrect PIN. 2 attempts remaining.
Incorrect PIN. 1 attempt remaining.
Account locked.
```

**Example 3 — Correct PIN on the first attempt**

Input:

```text
4826
```

Output:

```text
Enter your PIN code:
Access granted.
```

### Constraints

- Each PIN is an integer from 1000 to 9999.
- The input contains enough PIN values to complete the simulation.
- Use a loop to control the attempts.

---

## 2. Cash — Minimum Coin Change

**Source file:** `Q2_cash.c`

<p align="center">
  <img src="images/coins.webp" alt="Coins worth 25, 10, 5 and 1 cent" width="650">
</p>

### Description

A cashier needs to return change using as few coins as possible. The available denominations are:

| Coin | Value (cents) |
| --- | ---: |
| Quarter | 25 |
| Dime | 10 |
| Nickel | 5 |
| Penny | 1 |

Given an amount in cents, calculate the minimum number of coins required. Assume an unlimited supply of each denomination.

For instance, 41 cents can be returned using one coin of each denomination, for a total of four coins. A **greedy algorithm** repeatedly selects the largest coin whose value does not exceed the unpaid amount. For these denominations, this strategy minimizes the number of coins.

Read integers until a nonnegative amount is received. Print only the minimum coin count for that amount.

### Example Input/Output

**Example 1**

Input:

```text
70
```

Output:

```text
4
```

**Example 2**

Input:

```text
41
```

Output:

```text
4
```

**Example 3 — Invalid amounts followed by zero**

Input:

```text
-5
-1
0
```

Output:

```text
0
```

### Constraints

- Each input integer is between -1000000 and 1000000.
- At least one nonnegative amount is provided.
- Use a loop to calculate the coin count and conditional statements to select denominations. A solution based solely on integer division and remainder without a loop is not accepted.

---

## 3. Collatz Sequence

**Source file:** `Q3_collatz.c`

### Description

Starting with a positive integer `n`, generate a sequence by repeatedly applying the following rules until the value reaches 1:

- If the current number is even, divide it by 2.
- If the current number is odd, multiply it by 3 and add 1.

Print the sequence, including both the starting number and the final 1. Then print the number of steps performed. A step is one application of either rule; the initial value is not a step.

### Example Input/Output

**Example 1**

Input:

```text
6
```

Output:

```text
Sequence: 6 3 10 5 16 8 4 2 1
Steps: 8
```

**Example 2**

Input:

```text
10
```

Output:

```text
Sequence: 10 5 16 8 4 2 1
Steps: 6
```

**Example 3**

Input:

```text
1
```

Output:

```text
Sequence: 1
Steps: 0
```

### Constraints

- `1 ≤ n ≤ 1000`
- For all inputs in this range, the sequence reaches 1.
- Use a loop and conditional statements.
- Separate consecutive numbers with a single space. Do not add a trailing space.

---

## 4. Prime Numbers up to a Specified Number

**Source file:** `Q4_primes.c`

### Description

A prime number is an integer greater than 1 that has exactly two positive divisors: 1 and itself.

Write a C program that reads a nonnegative integer `n` and prints every prime number less than or equal to `n`, in increasing order.

Separate consecutive prime numbers using a comma followed by one space. Do not print a comma after the last prime. If there are no prime numbers in the range, print an empty line.

### Example Input/Output

**Example 1**

Input:

```text
20
```

Output:

```text
2, 3, 5, 7, 11, 13, 17, 19
```

**Example 2**

Input:

```text
13
```

Output:

```text
2, 3, 5, 7, 11, 13
```

**Example 3**

Input:

```text
2
```

Output:

```text
2
```

### Constraints

- `0 ≤ n ≤ 10000`
- Use nested loops and conditional statements to test divisibility.
- Remember that 0 and 1 are not prime numbers.
- If `n` is prime, include it in the output.

---

## 5. Mario — Double Pyramid

**Source file:** `Q5_mario.c`

<p align="center">
  <img src="images/pyramids.webp" alt="Two adjacent stair-shaped pyramids in Super Mario Bros." width="400">
</p>

### Description

Inspired by the stair-shaped obstacles in Super Mario Bros., write a C program that draws two adjacent pyramids using the character `#`.

The first pyramid is right-aligned, and the second is left-aligned. Both have the same height, with a fixed gap of exactly two spaces between them. The number of bricks on each side starts at one and increases by one per row.

Read integers until a height between 1 and 8 (inclusive) is entered. Then print the pyramids using that height.

### Example Input/Output

**Example 1**

Input:

```text
4
```

Output:

```text
   #  #
  ##  ##
 ###  ###
####  ####
```

**Example 2**

Input:

```text
8
```

Output:

```text
       #  #
      ##  ##
     ###  ###
    ####  ####
   #####  #####
  ######  ######
 #######  #######
########  ########
```

**Example 3 — Invalid heights followed by a valid height**

Input:

```text
0
9
2
```

Output:

```text
 #  #
##  ##
```

### Constraints

- Each input integer is between -1000 and 1000.
- At least one valid height in the range `1 ≤ height ≤ 8` is provided.
- Use nested loops to construct the pattern. Do not hard-code the rows.
- The gap must always contain exactly two spaces. Do not print trailing spaces.

---

## 6. Number Analyzer

**Source file:** `Q6_analyzer.c`

### Description

Write a C program that analyzes the decimal digits of a positive integer `n`.

Report the following six properties:

1. The number of digits.
2. The sum of its digits.
3. The largest digit.
4. The smallest digit.
5. The digit that occurs most frequently.
6. The number of different digits that appear at least once.

If multiple digits share the highest frequency, report the smallest of them. A zero that appears within the number is counted like any other digit.

### Example Input/Output

**Example 1**

Input:

```text
527252
```

Output:

```text
Number of digits: 6
Sum of digits: 23
Maximum digit: 7
Minimum digit: 2
Most frequent digit: 2
Distinct digits: 3
```

**Example 2 — Equal maximum frequencies**

Input:

```text
122330
```

Output:

```text
Number of digits: 6
Sum of digits: 11
Maximum digit: 3
Minimum digit: 0
Most frequent digit: 2
Distinct digits: 4
```

**Example 3 — One digit**

Input:

```text
7
```

Output:

```text
Number of digits: 1
Sum of digits: 7
Maximum digit: 7
Minimum digit: 7
Most frequent digit: 7
Distinct digits: 1
```

### Constraints

- `1 ≤ n ≤ 1000000000`
- Use arithmetic digit extraction, conditional statements, and loops.
- Do not use arrays or strings to store digits or their frequencies.

---

## 7. Credit — Card Number Validator

**Source file:** `Q7_credit.c`

<p align="center">
  <img src="images/credit_cards.webp" alt="Example payment cards" width="480">
</p>

### Description

Payment card numbers contain structural information and a checksum that can detect many accidental typing errors. Write a C program that reads a positive integer representing a test card number, verifies its checksum using Luhn's algorithm, and classifies it according to the simplified card formats below.

### Luhn's Algorithm

Number the digits from the right, with the rightmost digit at position 1. Double the digits at even positions. If doubling creates a two-digit number, add its digits together instead of using the doubled value directly. Add all these contributions, including unchanged digits at odd positions. The checksum passes if this sum is divisible by 10.

For example, consider the fictional four-digit number `1230` to illustrate the checksum calculation:

| Original digit (left to right) | 1 | 2 | 3 | 0 |
| --- | ---: | ---: | ---: | ---: |
| Multiplier | 2 | 1 | 2 | 1 |
| Contribution | 2 | 2 | 6 | 0 |

The total is `10`, so the checksum passes. However, this is **not** a valid card format because its length is incorrect.

### Card Classification

| Output | Number of digits | Starting digits |
| --- | ---: | --- |
| `AMEX` | 15 | 34 or 37 |
| `MASTERCARD` | 16 | 51, 52, 53, 54, or 55 |
| `VISA` | 13 or 16 | 4 |
| `INVALID` | Any other case | Invalid checksum or unsupported format |

A number must satisfy **both** the checksum and the corresponding length and prefix rules to be classified as a valid card number. Otherwise, report `INVALID`.

### Example Input/Output

**Example 1**

Input:

```text
4003600000000014
```

Output:

```text
VISA
```

**Example 2**

Input:

```text
378282246310005
```

Output:

```text
AMEX
```

**Example 3**

Input:

```text
5555555555554444
```

Output:

```text
MASTERCARD
```

**Example 4 — Incorrect checksum**

Input:

```text
4003600000000015
```

Output:

```text
INVALID
```

**Example 5 — Valid checksum but incorrect length**

Input:

```text
1230
```

Output:

```text
INVALID
```

### Constraints

- `1 ≤ number ≤ 9999999999999999`
- The input contains decimal digits only, with no separators or leading zeros.
- Use a `long long` variable to store the input number, and use `%lld` with `scanf`.
- Use arithmetic digit extraction, loops, and conditional statements.
- Print exactly one of `AMEX`, `MASTERCARD`, `VISA`, or `INVALID`.

> This is an educational exercise with deliberately simplified card-format rules. A passing checksum does not establish that a payment card exists, is active, or is authorized. Use only synthetic or public test numbers, never real personal card details.

---

## Final Note

Test your programs with ordinary inputs, boundary values, and special cases before submission. Focus on the logic of your conditions and loops, not just on matching the sample outputs.

**Wishing you success and enjoyable coding!**

---

## Acknowledgments

Problems 2, 5, and 7 are adapted for the AUT Basic Programming course from Harvard University's CS50x 2026 Problem Set 1: [Cash](https://cs50.harvard.edu/x/psets/1/cash/), [Mario (More)](https://cs50.harvard.edu/x/psets/1/mario/more/), and [Credit](https://cs50.harvard.edu/x/psets/1/credit/). The wording, examples, input conventions, and implementation restrictions have been adapted for this course. These adapted sections are distributed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), consistent with the [CS50 course license](https://cs50.harvard.edu/x/license/). No affiliation or endorsement is implied. Illustrations are supplied separately; third-party image rights remain with their respective owners.
