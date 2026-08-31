# Mathematics Foundation for Machine Learning

## Purpose

These notes cover the **basic mathematics you should be comfortable with
before moving into Linear Algebra, Calculus, Probability, and Statistics
for Machine Learning**.

The goal is not to memorize formulas. You should be able to: -
understand what a number or expression means, - calculate it
correctly, - explain why the calculation works, - recognize which
operation to use, - and apply the idea to simple ML problems.

------------------------------------------------------------------------

# 1. Integers

## What are integers?

**Integers are whole numbers, including negative numbers and zero.**

Examples:

`..., -5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5, ...`

Numbers such as `2.5` and `1/2` are **not** integers.

### Number line

``` text
← smaller                                      larger →
---|---|---|---|---|---|---|---
  -3  -2  -1   0   1   2   3
```

Moving right means the value increases. Moving left means the value
decreases.

## Addition

### Same signs

Add the absolute values and keep the sign.

`(+4) + (+3) = +7`

`(-4) + (-3) = -7`

### Different signs

Subtract the smaller absolute value from the larger absolute value and
keep the sign of the number with the larger absolute value.

`(+8) + (-3) = +5`

`(-8) + (+3) = -5`

## Subtraction

Turn subtraction into addition of the opposite:

`7 - 3 = 7 + (-3) = 4`

`7 - (-3) = 7 + 3 = 10`

## Multiplication and division

  Signs                 Result
  --------------------- ----------
  positive × positive   positive
  negative × negative   positive
  positive × negative   negative
  negative × positive   negative

Examples:

`(-4)(-2) = 8`

`(-4)(2) = -8`

`12 ÷ (-3) = -4`

## What you should learn

-   Number line
-   Comparing integers
-   Addition and subtraction
-   Multiplication and division
-   Sign rules
-   Converting subtraction into addition of the opposite

------------------------------------------------------------------------

# 2. Fractions

## What is a fraction?

A fraction represents a part of a whole:

`a/b`

-   `a` = numerator
-   `b` = denominator
-   `b ≠ 0`

Example:

`3/4`

means 3 parts out of 4 equal parts.

## Equivalent fractions

Multiplying the numerator and denominator by the same non-zero number
does not change the value.

`1/2 = 2/4 = 4/8`

## Simplifying fractions

Divide the numerator and denominator by their greatest common factor.

Example:

`12/18`

Divide both by `6`:

`12/18 = 2/3`

## Adding and subtracting

### Same denominator

Add or subtract the numerators.

`2/7 + 3/7 = 5/7`

### Different denominators

Find a common denominator first.

Example:

`1/2 + 1/3`

LCM of 2 and 3 = 6.

`1/2 = 3/6`

`1/3 = 2/6`

Therefore:

`3/6 + 2/6 = 5/6`

## Multiplication

Multiply numerator × numerator and denominator × denominator.

`2/3 × 4/5 = 8/15`

## Division

Multiply by the reciprocal of the second fraction.

`2/3 ÷ 4/5`

`= 2/3 × 5/4`

`= 10/12`

`= 5/6`

## Mixed numbers

Convert a mixed number to an improper fraction when useful.

`2 1/3 = (2×3 + 1)/3 = 7/3`

## What you should learn

-   Numerator and denominator
-   Proper and improper fractions
-   Mixed numbers
-   Equivalent fractions
-   Simplification
-   GCF and LCM
-   Addition/subtraction
-   Multiplication/division
-   Fraction ↔ decimal conversion

------------------------------------------------------------------------

# 3. Decimals

## What is a decimal?

A decimal represents a number using a base-10 place-value system.

Example:

`3.472`

``` text
3       .       4      7      2
ones            tenths hundredths thousandths
```

So:

`3.472 = 3 + 4/10 + 7/100 + 2/1000`

## Decimal and fraction conversion

To convert a terminating decimal to a fraction, write it over the
appropriate power of 10.

Example:

`0.75 = 75/100 = 3/4`

`0.125 = 125/1000 = 1/8`

## Decimal to percentage

Multiply by 100.

`0.35 × 100 = 35%`

## Percentage to decimal

Divide by 100.

`65% = 0.65`

## Comparing decimals

Compare digits from left to right.

`0.7 = 0.70`

Therefore:

`0.70 > 0.65`

## Multiplication

Example:

`2.5 × 0.4 = 1.0`

Ignore the decimal points first:

`25 × 4 = 100`

There are two decimal places in total, so the answer is `1.00 = 1`.

## What you should learn

-   Place value
-   Comparing decimals
-   Addition/subtraction
-   Multiplication/division
-   Terminating decimals
-   Decimal ↔ fraction
-   Decimal ↔ percentage

------------------------------------------------------------------------

# 4. Percentages

## What is a percentage?

Percentage means **per hundred**.

`25% = 25/100 = 0.25`

## Finding a percentage of a number

Formula:

`percentage of number = (percentage/100) × number`

Example:

`20% of 150`

`= 20/100 × 150`

`= 30`

## Finding what percentage one number is of another

Formula:

`percentage = (part/whole) × 100`

Example:

`30 is what percentage of 120?`

`30/120 × 100 = 25%`

## Percentage increase

Formula:

`percentage increase = (increase/original) × 100`

Example:

A price increases from 200 to 250.

Increase:

`250 - 200 = 50`

Percentage increase:

`50/200 × 100 = 25%`

## Percentage decrease

Example:

A value decreases from 500 to 400.

Decrease:

`500 - 400 = 100`

Percentage decrease:

`100/500 × 100 = 20%`

## Important distinction

A change from `100` to `120` is a **20% increase**.

But a change from `120` back to `100` is not a 20% decrease.

`20/120 × 100 = 16.67%`

The denominator matters.

## What you should learn

-   Percentage ↔ decimal ↔ fraction
-   Percentage of a number
-   Finding the percentage
-   Percentage increase
-   Percentage decrease
-   Relative change
-   Percentage points vs percentage change

------------------------------------------------------------------------

# 5. Ratios & Proportions

## Ratio

A ratio compares quantities.

Example:

If there are 2 red balls and 3 blue balls:

`red : blue = 2 : 3`

This means for every 2 red balls, there are 3 blue balls.

## Simplifying ratios

Divide both sides by their greatest common factor.

`8 : 12`

Divide by 4:

`2 : 3`

## Ratio as a fraction

`2 : 3` can be written as:

`2/3`

but remember that a ratio and a fraction can represent different ideas
depending on context.

## Proportion

A proportion says that two ratios are equal.

`a/b = c/d`

Example:

`2/3 = 4/6`

## Cross multiplication

If:

`a/b = c/d`

then:

`a × d = b × c`

Example:

`3/5 = x/20`

Cross multiply:

`3 × 20 = 5x`

`60 = 5x`

`x = 12`

## Direct proportion

If one quantity increases in the same ratio as another:

`y ∝ x`

or:

`y = kx`

Example:

If 1 notebook costs ₹50, then 4 notebooks cost:

`4 × 50 = ₹200`

## What you should learn

-   Ratio notation
-   Simplifying ratios
-   Equivalent ratios
-   Proportions
-   Cross multiplication
-   Direct proportion
-   Solving unknown quantities

------------------------------------------------------------------------

# 6. Order of Operations --- BODMAS / PEMDAS

When an expression contains multiple operations, use a consistent order.

### BODMAS

**B**rackets\
**O**rders (powers/roots)\
**D**ivision\
**M**ultiplication\
**A**ddition\
**S**ubtraction

### PEMDAS

**P**arentheses\
**E**xponents\
**M**ultiplication\
**D**ivision\
**A**ddition\
**S**ubtraction

### Important rule

Multiplication and division have the **same priority**.

Addition and subtraction also have the **same priority**.

When operations have the same priority, work **from left to right**.

## Example 1

`8 + 3 × 2`

Multiplication first:

`8 + 6 = 14`

Not `22`.

## Example 2

`(8 + 3) × 2`

Brackets first:

`11 × 2 = 22`

## Example 3

`18 ÷ 3 × 2`

Division and multiplication have equal priority, so go left to right:

`18 ÷ 3 = 6`

`6 × 2 = 12`

## Example 4

`2 + 3² × 4`

Power first:

`2 + 9 × 4`

Multiplication:

`2 + 36`

Answer:

`38`

## What you should learn

-   BODMAS/PEMDAS
-   Brackets
-   Exponents
-   Left-to-right evaluation
-   Nested expressions
-   Writing calculations step by step

------------------------------------------------------------------------

# 7. Negative Numbers

Negative numbers are numbers less than zero.

Examples:

`-1, -2, -10, -0.5`

On the number line, they are located to the left of zero.

``` text
← smaller                         larger →
---|---|---|---|---|---|---
 -3  -2  -1   0   1   2   3
```

## Comparing negative numbers

The number farther to the left is smaller.

Therefore:

`-5 < -2`

Even though `5 > 2`, the negative signs reverse the comparison.

## Addition

`-5 + 2 = -3`

Think of moving 5 units left and then 2 units right.

## Subtraction

`-5 - 2 = -7`

`-5 - (-2) = -5 + 2 = -3`

## Multiplication

Two negative signs produce a positive:

`(-3)(-4) = 12`

A positive and negative produce a negative:

`(-3)(4) = -12`

## What you should learn

-   Number-line interpretation
-   Comparing negative numbers
-   Addition/subtraction
-   Multiplication/division
-   Sign rules
-   Negative values in equations

------------------------------------------------------------------------

# 8. Absolute Value

## What is absolute value?

Absolute value is the **distance of a number from zero** on the number
line.

It is written using vertical bars:

`|x|`

Distance cannot be negative.

Therefore:

`|-5| = 5`

`|5| = 5`

`|0| = 0`

A useful definition is:

``` text
|x| = x    if x ≥ 0
|x| = -x   if x < 0
```

## Examples

`|-10| = 10`

`|3| = 3`

`|-2.5| = 2.5`

## Important property

Absolute value is always non-negative:

`|x| ≥ 0`

Also:

`|-x| = |x|`

because `x` and `-x` are equally far from zero.

## ML connection

Absolute values appear in concepts such as: - distance - error
magnitude - L1 loss / Mean Absolute Error - vector norms

For example:

`actual = 10`

`prediction = 7`

Absolute error:

`|10 - 7| = 3`

## What you should learn

-   Absolute value notation
-   Distance from zero
-   Absolute-value equations
-   Absolute error
-   Basic connection to distance and ML loss

------------------------------------------------------------------------

# 9. Powers

## What is a power?

A power represents repeated multiplication.

`aⁿ`

-   `a` = base
-   `n` = exponent

Example:

`2³ = 2 × 2 × 2 = 8`

## Important rules

### Multiplication with the same base

`aᵐ × aⁿ = aᵐ⁺ⁿ`

Example:

`2³ × 2² = 2⁵ = 32`

### Division with the same base

`aᵐ / aⁿ = aᵐ⁻ⁿ`

Example:

`2⁵ / 2² = 2³ = 8`

### Power of a power

`(aᵐ)ⁿ = aᵐⁿ`

Example:

`(2³)² = 2⁶ = 64`

### Power of a product

`(ab)ⁿ = aⁿbⁿ`

Example:

`(2×3)² = 2²×3² = 36`

### Zero exponent

For `a ≠ 0`:

`a⁰ = 1`

Example:

`5⁰ = 1`

### Negative exponent

`a⁻ⁿ = 1/aⁿ`

Example:

`2⁻³ = 1/2³ = 1/8`

## Negative bases

The parentheses matter.

`(-2)² = 4`

but:

`-2² = -4`

because the exponent applies to `2` before the negative sign.

## What you should learn

-   Base and exponent
-   Repeated multiplication
-   Exponent laws
-   Zero exponents
-   Negative exponents
-   Powers of negative numbers
-   Scientific notation using powers of 10

------------------------------------------------------------------------

# 10. Roots

## What is a root?

A root reverses a power.

A square root asks:

> What number multiplied by itself gives this value?

Example:

`√25 = 5`

because:

`5² = 25`

## Common roots

`√4 = 2`

`√9 = 3`

`√16 = 4`

`√25 = 5`

`√100 = 10`

## Cube root

A cube root asks:

> What number multiplied by itself three times gives this value?

`∛27 = 3`

because:

`3³ = 27`

## Root and exponent connection

`√a = a^(1/2)`

`∛a = a^(1/3)`

More generally:

`ⁿ√a = a^(1/n)`

## Important distinction

For real numbers, the principal square root `√a` is non-negative.

`√25 = 5`

But the equation:

`x² = 25`

has two solutions:

`x = ±5`

These are different statements.

## Negative numbers and roots

There is no real number whose square is `-9`.

Therefore:

`√(-9)`

is not a real number.

Complex numbers are introduced later if needed.

## What you should learn

-   Square roots
-   Cube roots
-   nth roots
-   Perfect squares/cubes
-   Root ↔ exponent relationship
-   Difference between `√x` and solving `x² = a`

------------------------------------------------------------------------

# 11. Scientific Notation

## What is scientific notation?

Scientific notation represents very large or very small numbers as:

`a × 10ⁿ`

where:

`1 ≤ |a| < 10`

Examples:

`4,500 = 4.5 × 10³`

`0.0072 = 7.2 × 10⁻³`

`560,000 = 5.6 × 10⁵`

`0.000034 = 3.4 × 10⁻⁵`

## Why use it?

It makes very large and very small numbers easier to read and calculate.

For example:

`300,000,000`

becomes:

`3 × 10⁸`

## Converting standard form to scientific notation

### Large number

`45,000`

Move the decimal until the first number is between 1 and 10:

`4.5`

The decimal moved 4 places left:

`45,000 = 4.5 × 10⁴`

### Small number

`0.00045`

Move the decimal 4 places right:

`4.5`

Because the original number is small, the exponent is negative:

`0.00045 = 4.5 × 10⁻⁴`

## Converting scientific notation back

Positive exponent → move decimal right.

`3.2 × 10⁴ = 32,000`

Negative exponent → move decimal left.

`3.2 × 10⁻⁴ = 0.00032`

## Multiplication

Multiply coefficients and add exponents.

`(2 × 10³)(3 × 10⁴)`

`= 6 × 10⁷`

## Division

Divide coefficients and subtract exponents.

`(8 × 10⁶)/(2 × 10²)`

`= 4 × 10⁴`

## ML connection

Scientific notation is useful when working with: - very small learning
rates, - very large datasets, - probabilities, - numerical values, -
model parameters, - floating-point calculations.

------------------------------------------------------------------------

# Final Checklist

Before moving to the next mathematics stage, you should be able to do
these without needing to look up the rules.

## Numbers

-   [ ] Identify integers
-   [ ] Compare positive and negative numbers
-   [ ] Perform operations with negative numbers
-   [ ] Calculate absolute values

## Fractions

-   [ ] Simplify fractions
-   [ ] Find LCM/GCF
-   [ ] Add/subtract fractions
-   [ ] Multiply/divide fractions
-   [ ] Convert fractions to decimals

## Decimals

-   [ ] Understand place value
-   [ ] Perform arithmetic with decimals
-   [ ] Convert decimals to fractions
-   [ ] Convert decimals to percentages

## Percentages

-   [ ] Find a percentage of a number
-   [ ] Find what percentage one number is of another
-   [ ] Calculate percentage increase/decrease

## Ratios & Proportions

-   [ ] Simplify ratios
-   [ ] Create equivalent ratios
-   [ ] Solve proportions
-   [ ] Use cross multiplication

## Order of Operations

-   [ ] Apply BODMAS/PEMDAS
-   [ ] Handle nested brackets
-   [ ] Evaluate powers correctly
-   [ ] Apply left-to-right rules

## Powers & Roots

-   [ ] Apply exponent rules
-   [ ] Understand negative and zero exponents
-   [ ] Calculate common roots
-   [ ] Understand roots as fractional powers

## Scientific Notation

-   [ ] Convert large numbers
-   [ ] Convert small numbers
-   [ ] Multiply scientific notation
-   [ ] Divide scientific notation

------------------------------------------------------------------------

# Recommended Learning Order

Do not study these randomly.

``` text
Integers
   ↓
Fractions
   ↓
Decimals
   ↓
Percentages
   ↓
Ratios & Proportions
   ↓
BODMAS / PEMDAS
   ↓
Negative Numbers
   ↓
Absolute Value
   ↓
Powers
   ↓
Roots
   ↓
Scientific Notation
   ↓
Algebra
   ↓
Functions & Graphs
   ↓
Linear Algebra
   ↓
Calculus
   ↓
Probability & Statistics
```

## The standard you should aim for

You do **not** need to become a mathematician before starting Machine
Learning.

For this foundation stage, the target is:

> **Understand the concept → solve basic problems → solve mixed problems
> → explain your reasoning → recognize the concept when it appears
> inside an ML formula.**

Once these foundations are comfortable, **Algebra should be your next
major topic**, because it connects directly to Linear Algebra, Calculus,
Probability, and Machine Learning.
