## Modulo Parity Checker

A simple logic utility that uses the concept of Parity to determine if a number is divisible by 2.

### The Logic

The function relies on the **Modulo Operator** (`%`), which returns the remainder of a division.

    1. The Operation: We divide the number `n` by `2`.

    2. The Result: If the remainder is **0**, the number is perfectly divisible by 2 (Even).
        - If the remainder is **1**, the number has a leftover digit (Odd).

    3. The Ternary: The condition `n % 2 === 0` acts as a fork in the road, returning "Even" if true and "Odd" if false.

### Implementation

```JavaScript

function oddOrEven(n) {
    // If n divided by 2 has 0 remainder, it's Even.
    // Otherwise, it's Odd.
    return n % 2 === 0 ? 'Even' : 'Odd';
}

```

### What I Learned

1. Parity and Bitwise Thinking
   I learned that evenness and oddness (parity) can be determined by checking the very last bit or the remainder of a division. In programming, this is one of the most common ways to alternate colors in a list or group data into pairs.

2. Ternary Operator
   I practiced using the ternary operator (`condition ? expr1 : expr2`) to keep my code clean. It replaces a 4-line `if/else` block with a single, readable line.

3. Truthy/Falsy Shortcuts
   I realised that since `n % 2` results in either `0` (which is "falsy" in JS) or `1` (which is "truthy"), some developers write this even shorter as `return n % 2 ? "Odd" : "Even";`
