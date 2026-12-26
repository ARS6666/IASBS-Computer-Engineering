# Physics I — Problem-Solving Session 01

## Overview

This session reviews fundamental concepts from Chapter 1 of *Fundamentals of Physics* by Halliday, Resnick, and Walker.

The main topics include:

- International System of Units (SI)
- SI prefixes and powers of ten
- Unit conversion
- Scientific notation
- Order-of-magnitude estimation
- Standards of time and length
- Mass and atomic mass unit
- Density
- Physical estimation using geometrical models

---

## 1. International System of Units (SI)

The International System of Units (SI) defines seven fundamental physical quantities.

| Physical Quantity | SI Base Unit | Symbol |
|---|---|---|
| Length | Metre | m |
| Mass | Kilogram | kg |
| Time | Second | s |
| Electric current | Ampere | A |
| Thermodynamic temperature | Kelvin | K |
| Amount of substance | Mole | mol |
| Luminous intensity | Candela | cd |

These seven quantities form the foundation of the SI system. Other physical quantities are derived from them.

For example, velocity is defined as displacement divided by time:

\[
v=\frac{\Delta x}{\Delta t}
\]

Its SI unit is:

\[
[v]=\mathrm{m\,s^{-1}}
\]

## 2. SI Prefixes

SI prefixes represent powers of ten and simplify the expression of very large or very small measurements.

| Prefix | Symbol | Power of Ten |
|---|---|---|
| Giga | G | \(10^9\) |
| Mega | M | \(10^6\) |
| Kilo | k | \(10^3\) |
| Centi | c | \(10^{-2}\) |
| Nano | n | \(10^{-9}\) |

Examples:

\[
1\,\mathrm{km}=10^3\,\mathrm{m}
\]

\[
1\,\mathrm{cm}=10^{-2}\,\mathrm{m}
\]

\[
1\,\mathrm{nm}=10^{-9}\,\mathrm{m}
\]

**Important:** Prefix symbols are case-sensitive. For example, M represents mega, while m represents milli.

## 3. Unit Conversion

Unit conversion is performed by multiplying a measurement by a conversion factor equal to one.

The conversion factor must be arranged so that the original unit cancels.

### Example: Converting Minutes to Seconds

Convert \(2\) minutes into seconds.

Given:

\[
1\,\mathrm{min}=60\,\mathrm{s}
\]

Therefore:

\[
2\,\mathrm{min}\times
\frac{60\,\mathrm{s}}{1\,\mathrm{min}}
=120\,\mathrm{s}
\]

The minute units cancel, leaving the result in seconds.

This approach is known as the **factor-label method**.

## 4. Scientific Notation

Scientific notation expresses a number in the form:

\[
a\times10^n
\]

where:

\[
1\leq |a|<10
\]

and \(n\) is an integer.

Examples:

\[
2\,500\,000=2.5\times10^6
\]

\[
0.0000042=4.2\times10^{-6}
\]

Scientific notation is useful for representing extremely large and small physical quantities.

## 5. Order-of-Magnitude Estimation

An order-of-magnitude estimate describes the approximate scale of a quantity using a power of ten.

Examples:

\[
2\times10^{26}\approx10^{26}
\]

\[
9\times10^3\approx10^4
\]

The purpose is to estimate the scale of a quantity without requiring an exact calculation.

An order-of-magnitude estimate is not the same as the exact numerical value.

## 6. Standards of Measurement

### 6.1. Definition of the Second

The SI second is defined using the frequency of radiation associated with a transition in the caesium-133 atom.

One second corresponds to exactly:

\[
9\,192\,631\,770
\]

periods of this radiation.

### 6.2. Definition of the Metre

The metre is defined using the speed of light in vacuum.

The speed of light has the exact value:

\[
c=299\,792\,458\,\mathrm{m\,s^{-1}}
\]

One metre is the distance travelled by light in vacuum during:

\[
\frac{1}{299\,792\,458}\,\mathrm{s}
\]

Historically, the metre was associated with the Earth's meridian and later represented by a physical prototype bar. Its modern definition is based on the speed of light.

## 7. Estimating the Length of a Thread

A practical estimation problem discussed in the session involves finding the approximate length of a thread wound into a spherical ball.

Instead of unwinding the thread, we can estimate its length by comparing volumes.

Let:

- \(R\): Radius of the spherical ball
- \(r\): Radius of the thread's cross-section
- \(L\): Total length of the thread

The volume of the spherical ball is:

\[
V_{\mathrm{sphere}}=\frac{4}{3}\pi R^3
\]

The volume of the thread is approximately:

\[
V_{\mathrm{thread}}=\pi r^2L
\]

Assuming that the gaps between the wound layers are negligible:

\[
V_{\mathrm{thread}}\approx V_{\mathrm{sphere}}
\]

Therefore:

\[
\pi r^2L=\frac{4}{3}\pi R^3
\]

Solving for \(L\):

\[
r^2L=\frac{4R^3}{3}
\]

\[
\boxed{L=\frac{4R^3}{3r^2}}
\]

This model demonstrates how geometrical reasoning can be used to estimate a quantity that cannot easily be measured directly.

**Assumptions:**

1. The overall shape of the wound thread is approximately spherical.
2. The thread has a nearly constant cross-sectional radius.
3. Empty spaces between the layers are neglected.

## 8. Mass and Atomic Mass Unit

The SI base unit of mass is the kilogram:

\[
[m]=\mathrm{kg}
\]

For atomic-scale measurements, the unified atomic mass unit is more convenient.

Its approximate value is:

\[
1\,\mathrm{u}\approx1.66054\times10^{-27}\,\mathrm{kg}
\]

It is commonly used to express the masses of atoms and molecules.

## 9. Density

Density describes the mass contained in a unit volume of a substance.

It is defined as:

\[
\boxed{\rho=\frac{m}{V}}
\]

where:

- \(\rho\): Density
- \(m\): Mass
- \(V\): Volume

The SI unit of density is:

\[
[\rho]=\mathrm{kg\,m^{-3}}
\]

### Example

Suppose an object has a mass of \(10\,\mathrm{kg}\) and a volume of \(2\,\mathrm{m^3}\).

Its density is:

\[
\rho=\frac{10}{2}
\]

\[
\boxed{\rho=5\,\mathrm{kg\,m^{-3}}}
\]

## 10. Problem-Solving Guidelines

When solving physics problems, the following procedure is useful:

1. Read the problem carefully.
2. Identify the known and unknown quantities.
3. Check the units of all given values.
4. Convert units when necessary.
5. Select the appropriate physical relationship.
6. Perform the calculations.
7. Verify the unit of the final result.
8. Check whether the result has a reasonable order of magnitude.

## 11. Session Summary

| Topic | Main Concept or Equation |
|---|---|
| SI base quantities | Seven fundamental quantities |
| Unit conversion | Multiplication by conversion factors |
| Scientific notation | \(a\times10^n\) |
| Sphere volume | \(V=\frac{4}{3}\pi R^3\) |
| Thread volume | \(V=\pi r^2L\) |
| Thread length estimate | \(L=\frac{4R^3}{3r^2}\) |
| Atomic mass unit | \(1\,\mathrm{u}\approx1.66054\times10^{-27}\,\mathrm{kg}\) |
| Density | \(\rho=\frac{m}{V}\) |
| Density SI unit | \(\mathrm{kg\,m^{-3}}\) |

## 12. Notes and Limitations

- This session mainly reviews Chapter 1 concepts.
- Students requested additional practice with end-of-chapter exercises.
- The instructor discussed solving selected exercises in future sessions.
- The provided transcript does not contain a complete numerical solution to an end-of-chapter problem.
- The transcript ends during the discussion of density, so the final explanation may be incomplete.

## References

- Halliday, D., Resnick, R., and Walker, J. *Fundamentals of Physics*.
- Bureau International des Poids et Mesures (BIPM), *The International System of Units (SI)*.