# General Mathematics I — Session 01

## Topics Covered

- Number Systems
- Closure Property
- Rational and Irrational Numbers
- Density of Sets
- Completeness Property
- Upper and Lower Bounds
- Supremum and Infimum
- Maximum and Minimum
- Countability of Sets

---

## 1. Number Systems

Number systems are mathematical sets used to classify different types of numbers.

- **Natural Numbers (N):** Counting numbers.
- **Integers (Z):** Positive numbers, negative numbers, and zero.
- **Rational Numbers (Q):** Numbers that can be expressed as a fraction of two integers.
- **Real Numbers (R):** All rational and irrational numbers.

The inclusion relationship is:

`N ⊆ Z ⊆ Q ⊆ R`

## 2. Closure Property

A set is closed under an operation if applying that operation to elements of the set always produces another element of the same set.

For example, integers are closed under:

- Addition
- Subtraction
- Multiplication

However, integers are not closed under division.

Example:

`3 / 2 = 1.5`

Since 1.5 is not an integer, the integers are not closed under division.

This motivates the introduction of rational numbers.

## 3. Rational Numbers (Q)

A rational number is any number that can be written as:

`a / b`

Where:
- a and b are integers.
- b is not zero.

Examples:

`1/2, -3/4, 5, 0`

Rational numbers are closed under addition, subtraction, multiplication, and division by nonzero rational numbers.

## 4. Irrational Numbers

Irrational numbers cannot be expressed as a fraction of two integers.

Their decimal expansions are infinite and non-repeating.

Examples:

- √2
- √3
- π
- e

### Proof: √2 Is Irrational

Assume that √2 is rational.

Then:

`√2 = a / b`

Where a and b are relatively prime integers and b ≠ 0.

Squaring both sides:

`2 = a² / b²`

Therefore:

`a² = 2b²`

This means a² is even, so a must also be even.

Let:

`a = 2k`

Substituting:

`4k² = 2b²`

Therefore:

`b² = 2k²`

This means b is also even.

Thus, both a and b are divisible by 2, contradicting the assumption that they are relatively prime.

Therefore:

**√2 is irrational.**

## 5. Density of Sets

A set A is dense in the real numbers if there is at least one element of A between any two distinct real numbers.

Examples:

- Rational numbers are dense in the real numbers.
- Irrational numbers are dense in the real numbers.
- Integers are not dense in the real numbers.

For example, between 1 and 2, there are infinitely many rational numbers.

`1 < 3/2 < 2`

## 6. Completeness Property

The completeness property states:

Every nonempty subset of real numbers that is bounded above has a least upper bound (supremum) in the real numbers.

This property distinguishes real numbers from rational numbers.

Consider the set:

`A = {x ∈ Q | x > 0 and x² < 2}`

Its supremum in the real numbers is:

`sup(A) = √2`

However, √2 is not rational.

Therefore, this set does not have a supremum in the rational numbers.

## 7. Upper and Lower Bounds

**Upper Bound**

A number M is an upper bound of a set if it is greater than or equal to every element of that set.

**Lower Bound**

A number m is a lower bound of a set if it is less than or equal to every element of that set.

A set is bounded if it has both an upper bound and a lower bound.

Example:

`A = {1, 2, 3, 4, 5}`

- 5 is an upper bound.
- 10 is also an upper bound.
- 1 is a lower bound.
- 0 is also a lower bound.

A set can have infinitely many upper and lower bounds.

## 8. Supremum and Infimum

**Supremum (sup)**

The smallest upper bound of a set.

**Infimum (inf)**

The greatest lower bound of a set.

Example:

`A = (2, 8)`

- Supremum = 8
- Infimum = 2

Neither 2 nor 8 belongs to the set.

## 9. Maximum and Minimum

**Maximum (max)**

The greatest element that actually belongs to the set.

**Minimum (min)**

The smallest element that actually belongs to the set.

Example 1:

`A = {1, 2, 3, 4, 5}`

- Maximum = 5
- Minimum = 1

Example 2:

`A = (0, 5)`

- Supremum = 5
- Infimum = 0
- Maximum does not exist.
- Minimum does not exist.

Important relationships:

- If a maximum exists, it equals the supremum.
- If a minimum exists, it equals the infimum.

## 10. Countability of Sets

A set is countable if it is finite or if its elements can be placed in one-to-one correspondence with the natural numbers.

**Countably Infinite Sets:**

- Natural numbers (N)
- Integers (Z)
- Rational numbers (Q)

For example, the positive even integers are countable because each natural number can be matched with an even number using:

`f(n) = 2n`

**Uncountable Sets:**

- Real numbers (R)
- Irrational numbers

The real numbers cannot be placed in one-to-one correspondence with the natural numbers.

---

## Session Summary

In this session, we studied the foundations of real numbers and important properties of mathematical sets.

Key concepts:

1. Closure
2. Rational and irrational numbers
3. Density
4. Completeness
5. Upper and lower bounds
6. Supremum and infimum
7. Maximum and minimum
8. Countability

---

**Course:** General Mathematics I  
**Session:** 01  
**Repository:** IASBS Computer Engineering