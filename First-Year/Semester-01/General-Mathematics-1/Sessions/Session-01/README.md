# Calculus I — Session 01
## Foundations of Real Numbers and Set Properties

### 1. Number Systems

Number systems are mathematical sets used to represent different types of numbers.

The main number systems are:

| Symbol | Name | Description |
|---|---|---|
| \(\mathbb{N}\) | Natural Numbers | Counting numbers |
| \(\mathbb{Z}\) | Integers | Positive numbers, negative numbers, and zero |
| \(\mathbb{Q}\) | Rational Numbers | Numbers expressible as a fraction of two integers |
| \(\mathbb{R}\) | Real Numbers | Rational and irrational numbers |

Their inclusion relationship is:

\[
\mathbb{N}\subset\mathbb{Z}\subset\mathbb{Q}\subset\mathbb{R}
\]

### 2. Closure Property

A set is closed under a mathematical operation if performing that operation on elements of the set always produces another element of the same set.

For example, integers are closed under addition, subtraction, and multiplication.

However, they are not closed under division.

\[
3\div 2=\frac{3}{2}\notin\mathbb{Z}
\]

This limitation motivates the introduction of rational numbers.

### 3. Rational Numbers (\(\mathbb{Q}\))

A rational number is any number that can be expressed as:

\[
\frac{a}{b},\quad a,b\in\mathbb{Z},\quad b\neq0
\]

The rational numbers are closed under addition, subtraction, multiplication, and division by nonzero rational numbers.

### 4. Irrational Numbers

Irrational numbers cannot be expressed as a ratio of two integers.

Their decimal expansions are infinite and non-repeating.

Examples include:

\[
\sqrt{2},\quad \sqrt{3},\quad \pi,\quad e
\]

#### Proof: \(\sqrt{2}\) Is Irrational

Assume, for contradiction, that:

\[
\sqrt{2}=\frac{a}{b}
\]

where \(a\) and \(b\) are relatively prime integers and \(b\neq0\).

Squaring both sides:

\[
2=\frac{a^2}{b^2}
\]

Therefore:

\[
a^2=2b^2
\]

Thus, \(a^2\) is even, meaning \(a\) must also be even.

Let \(a=2k\). Substituting:

\[
4k^2=2b^2
\]

\[
b^2=2k^2
\]

Therefore, \(b\) is also even.

This contradicts the assumption that \(a\) and \(b\) are relatively prime.

Hence:

\[
\boxed{\sqrt{2}\notin\mathbb{Q}}
\]

### 5. Density of Sets

A set \(A\) is dense in \(\mathbb{R}\) if between every two distinct real numbers, there exists at least one element of \(A\).

Formally:

\[
\forall a,b\in\mathbb{R},\ a<b
\]

There exists \(x\in A\) such that:

\[
a<x<b
\]

Examples:

- Rational numbers are dense in real numbers.
- Irrational numbers are dense in real numbers.
- Integers are not dense in real numbers.

### 6. Completeness Property (Axiom of Completeness)

The completeness property states:

Every nonempty subset of real numbers that is bounded above has a least upper bound (supremum) in \(\mathbb{R}\).

This property distinguishes real numbers from rational numbers.

Consider:

\[
A=\{x\in\mathbb{Q}:x>0,\ x^2<2\}
\]

The least upper bound of this set in the real numbers is:

\[
\sup A=\sqrt{2}
\]

However:

\[
\sqrt{2}\notin\mathbb{Q}
\]

Therefore, this set has no supremum in \(\mathbb{Q}\).

### 7. Upper and Lower Bounds

**Upper Bound:**

A number \(M\) is an upper bound of a set \(A\) if:

\[
x\leq M,\quad \forall x\in A
\]

**Lower Bound:**

A number \(m\) is a lower bound of a set \(A\) if:

\[
m\leq x,\quad \forall x\in A
\]

A set is bounded if it has both an upper bound and a lower bound.

### 8. Supremum and Infimum

**Supremum (Least Upper Bound):**

The smallest upper bound of a set.

\[
\sup A
\]

**Infimum (Greatest Lower Bound):**

The largest lower bound of a set.

\[
\inf A
\]

Example:

\[
A=(2,8)
\]

Then:

\[
\inf A=2
\]

\[
\sup A=8
\]

Neither 2 nor 8 belongs to the set.

### 9. Maximum and Minimum

**Maximum:**

The greatest element of a set, provided it belongs to the set.

\[
\max A=M
\]

**Minimum:**

The smallest element of a set, provided it belongs to the set.

\[
\min A=m
\]

Example 1:

\[
A=\{1,2,3,4,5\}
\]

\[
\max A=5,\quad \min A=1
\]

Example 2:

\[
A=(0,5)
\]

\[
\sup A=5,\quad \inf A=0
\]

This set has neither a maximum nor a minimum.

Important relationships:

\[
\max A=\sup A
\]

when the maximum exists, and:

\[
\min A=\inf A
\]

when the minimum exists.

### 10. Countability of Sets

A set is countable if it is finite or if its elements can be placed in one-to-one correspondence with the natural numbers.

**Countably Infinite Sets:**

- Natural numbers \(\mathbb{N}\)
- Integers \(\mathbb{Z}\)
- Rational numbers \(\mathbb{Q}\)

For example, even natural numbers are countable because:

\[
f(n)=2n
\]

**Uncountable Sets:**

- Real numbers \(\mathbb{R}\)
- Irrational numbers

The real numbers cannot be placed in one-to-one correspondence with the natural numbers.

### 11. Summary Table

| Concept | Definition |
|---|---|
| Closure | Results remain inside the set |
| Rational Numbers | Numbers expressible as fractions |
| Irrational Numbers | Numbers not expressible as fractions |
| Density | An element exists between any two distinct real numbers |
| Completeness | Every nonempty upper-bounded real set has a supremum |
| Upper Bound | A number greater than or equal to every element |
| Lower Bound | A number less than or equal to every element |
| Supremum | Least upper bound |
| Infimum | Greatest lower bound |
| Maximum | Greatest element belonging to the set |
| Minimum | Smallest element belonging to the set |
| Countability | Finite or enumerable by natural numbers |

---

**End of Session 01**

*Course: Calculus I*  
*Topic: Foundations of Real Numbers and Set Properties*