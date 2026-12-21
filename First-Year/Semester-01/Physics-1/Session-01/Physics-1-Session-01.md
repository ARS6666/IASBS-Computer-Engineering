# Physics I — Session 01
## Measurement, Physical Quantities, Units, and Structure of Matter

> **Purpose:** This document consolidates the first Physics I lecture based on the two lecture-transcription parts. Repeated material has been merged, obvious speech-to-text errors have been corrected, and equations have been formatted for study and GitHub documentation.

---

## Table of Contents
1. Classical and Modern Physics
2. Physical Quantities and Measurement
3. Fundamental Quantities and the SI System
4. Scientific Notation
5. SI Prefixes
6. SI and CGS Systems and Unit Conversion
7. Standards for Measuring Length, Mass, and Time
8. Atomic Structure and Elementary Particles
9. Density
10. The Mole, Avogadro's Number, and Molar Mass
11. Worked Example: Number of Aluminum Atoms
12. Dimensional Analysis
13. Dimensional Analysis of Circular Motion
14. Assignment: Deriving the Planck Mass
15. Formula Sheet and Exam Notes

---

## 1. Classical and Modern Physics

Physics is the study of natural phenomena and the laws that govern them. A broad classification divides it into two major areas:

- **Classical physics:** Includes theories and laws such as Newtonian mechanics and classical electromagnetism.
- **Modern physics:** Includes theories such as quantum mechanics and relativity.

Quantum concepts are required to describe the behavior of particles at atomic and subatomic scales. Relativity becomes important at speeds close to the speed of light and in particular gravitational conditions.

## 2. Physical Quantities and Measurement

To investigate physical phenomena and express the laws of nature, we need to measure physical quantities. Measurement requires a clearly defined reference or standard.

A suitable measurement standard should be:
1. Universal and usable in different locations.
2. Accessible and reproducible.
3. Accurate and stable.
4. Suitable for comparing measurements and converting between measurement systems.

Standardization makes measurements comparable worldwide and ensures that everyone uses the same definitions.

## 3. Fundamental Quantities and the International System of Units (SI)

The International System of Units (SI) defines seven fundamental quantities:

| Fundamental quantity | SI unit | Unit symbol |
|---|---|---|
| Length | meter | `m` |
| Mass | kilogram | `kg` |
| Time | second | `s` |
| Electric current | ampere | `A` |
| Thermodynamic temperature | kelvin | `K` |
| Amount of substance | mole | `mol` |
| Luminous intensity | candela | `cd` |

In mechanics, the three commonly used fundamental quantities are:
- Length, with dimension \(L\)
- Mass, with dimension \(M\)
- Time, with dimension \(T\)

Many other quantities are derived by combining these fundamental quantities. They are called **derived quantities**.

### Examples of derived quantities

| Quantity | Relationship | SI unit |
|---|---|---|
| Area | Length × length | \(m^2\) |
| Volume | Length × length × length | \(m^3\) |
| Velocity | Displacement ÷ time | \(m/s\) |
| Acceleration | Change in velocity ÷ time | \(m/s^2\) |
| Density | Mass ÷ volume | \(kg/m^3\) |

## 4. Scientific Notation

Physics deals with extremely large and extremely small numbers. Scientific notation makes these numbers easier to write and read.

The standard form is:

\[
a\times10^n
\]

where:

\[
1\leq |a|<10
\]

and \(n\) is an integer.

### Examples

\[
0.000012=1.2\times10^{-5}
\]

\[
4500000=4.5\times10^6
\]

In programming and some technical notation, the letter `e` is commonly used to represent a power of ten:

```text
4.5e6  = 4.5 × 10^6
1.2e-5 = 1.2 × 10^-5
```

### Orders of magnitude and scales

Examples of scales discussed in class:
- Age of the universe: approximately \(13.8\times10^9\) years
- Approximate diameter of a hydrogen atom: about \(10^{-10}\ m\)
- Earth's radius: about \(10^6\ m\)
- Average Earth–Sun distance: about \(1.5\times10^{11}\ m\)
- One light-year: about \(10^{16}\ m\)
- Size of the observable universe: about \(10^{26}\ m\)

These examples show why scientific notation is useful in physics.

## 5. SI Prefixes

Standard prefixes are used to express multiples and submultiples of units.

| Prefix | Symbol | Factor |
|---|---:|---:|
| deca | da | \(10^1\) |
| hecto | h | \(10^2\) |
| kilo | k | \(10^3\) |
| mega | M | \(10^6\) |
| giga | G | \(10^9\) |
| tera | T | \(10^{12}\) |
| peta | P | \(10^{15}\) |
| deci | d | \(10^{-1}\) |
| centi | c | \(10^{-2}\) |
| milli | m | \(10^{-3}\) |
| micro | \(\mu\) | \(10^{-6}\) |
| nano | n | \(10^{-9}\) |
| pico | p | \(10^{-12}\) |
| femto | f | \(10^{-15}\) |

Examples:

\[
1\ km=10^3\ m
\]
\[
1\ cm=10^{-2}\ m
\]
\[
1\ nm=10^{-9}\ m
\]

## 6. SI and CGS Systems and Unit Conversion

Two measurement systems discussed in class are:

### SI system

The base mechanical units commonly used are:
- meter (m)
- kilogram (kg)
- second (s)

### CGS system

The mechanical base units are:
- centimeter (cm)
- gram (g)
- second (s)

Measurements must often be converted from one unit system to another. A useful method is **dimensional (factor-label) conversion**: multiply by conversion fractions so that unwanted units cancel and the required units remain.

### Example 1: Converting density

\[
3\frac{kg}{m^3}
\]

Since:

\[
1\ kg=10^3\ g
\]
\[
1\ m=10^2\ cm\Rightarrow 1\ m^3=10^6\ cm^3
\]

Therefore:

\[
3\frac{kg}{m^3}=3\frac{10^3\ g}{10^6\ cm^3}
\]

\[
\boxed{3\ kg/m^3=3\times10^{-3}\ g/cm^3}
\]

### Example 2: Converting speed

\[
72\ km/h
\]

Convert kilometers to meters and hours to seconds:

\[
72\times\frac{1000\ m}{1\ km}\times\frac{1\ h}{3600\ s}
=\frac{72000}{3600}\ m/s
\]

\[
\boxed{72\ km/h=20\ m/s}
\]

**Note:** In factor-label conversion, arrange the conversion fractions so that unwanted units cancel between the numerator and denominator.

## 7. Standards for Measuring Length, Mass, and Time

### 7.1. Definition of the meter

The meter is defined using the speed of light in vacuum. One meter is the distance traveled by light in vacuum during \(1/299,792,458\) of a second.

The speed of light in vacuum is exactly:

\[
\boxed{c=299,792,458\ m/s}
\]

### 7.2. Definition of the kilogram

Historically, the kilogram was defined using a physical artifact made from a platinum–iridium alloy. A limitation of a material standard is that it may change over time, and access to the reference artifact is limited.

In the modern SI definition, the kilogram is defined by fixing the value of the Planck constant:

\[
\boxed{h=6.62607015\times10^{-34}\ J\cdot s}
\]

The modern definition is therefore not dependent on a particular physical object.

### Atomic mass unit

The unified atomic mass unit, symbol \(u\), is defined as:

\[
\boxed{1u=\frac{1}{12}m(^{12}C)}
\]

That is, one-twelfth of the mass of a carbon-12 atom.

### 7.3. Measurement of time

Time can be measured using repeating, periodic phenomena. Examples include:
- Heartbeats
- Earth's rotation
- Periodic motion of an oscillator
- Oscillations of a quartz crystal
- Atomic transitions

However, not all periodic phenomena are suitable for a highly accurate universal standard.

For example:
- Heart rate varies between people and with physical condition.
- Earth's rotation is not perfectly uniform.
- Material oscillators may be affected by temperature, wear, and environmental conditions.

### Atomic clocks and the definition of the second

Atomic clocks use the radiation frequency corresponding to a transition between two very closely spaced energy levels in the hyperfine structure of the ground state of the cesium-133 atom.

One second is the duration of 9,192,631,770 periods of this radiation:

\[
\boxed{1\ s=9,192,631,770\ \text{periods}}
\]

### Frequency and photon energy

Frequency is the number of cycles or oscillations per unit time:

\[
\boxed{\nu=\frac{N}{\Delta t}}
\]

The SI unit of frequency is the hertz:

\[
1\ Hz=1\ s^{-1}
\]

The energy of a photon is related to its frequency by:

\[
\boxed{E=h\nu}
\]

In an atom, an electron can transition between energy levels. When it moves to a lower energy level, a photon may be emitted with energy equal to the difference between the two levels.

## 8. Atomic Structure and Elementary Particles

An atom consists of a nucleus and electrons:
- The nucleus contains protons and neutrons.
- Electrons occupy the region around the nucleus.

In the quantum description, electrons do not move around the nucleus like planets following well-defined classical orbits. Instead, they are described using orbitals and probability distributions.

### Protons and neutrons are not elementary

Protons and neutrons are made of smaller particles called quarks. Gluons are the particles that mediate the strong interaction between quarks.

In the Standard Model, electrons and quarks are considered elementary particles, whereas protons and neutrons are composite particles.

### Atomic number and mass number

The **atomic number**, represented by \(Z\), equals the number of protons in the nucleus:

\[
\boxed{Z=N_p}
\]

For a neutral atom:

\[
N_e=N_p=Z
\]

In ions, the number of electrons is not equal to the number of protons.

The **mass number**, represented by \(A\), is the total number of protons and neutrons:

\[
\boxed{A=N_p+N_n}
\]

Therefore, the number of neutrons is:

\[
\boxed{N_n=A-Z}
\]

### Isotopes

Atoms with the same atomic number but different numbers of neutrons are isotopes of the same element.

Therefore, isotopes have:
- The same number of protons.
- The same atomic number.
- Different numbers of neutrons.
- Different mass numbers.

## 9. Density

Density describes how much mass of a material is contained in a unit volume.

\[
\boxed{\rho=\frac{m}{V}}
\]

where:
- \(\rho\): density
- \(m\): mass
- \(V\): volume

The same relationship can be rearranged to obtain:

\[
\boxed{m=\rho V}
\]
\[
\boxed{V=\frac{m}{\rho}}
\]

### Units of density

In SI:

\[
kg/m^3
\]

In CGS:

\[
g/cm^3
\]

The approximate density of water under ordinary conditions is:

\[
\boxed{\rho_{water}\approx1000\ kg/m^3=1\ g/cm^3}
\]

For two objects with the same volume, the one with the greater mass has the greater density.

### Density and buoyancy

The buoyancy of a ship does not depend on its mass alone. The volume of displaced water and the ship's average density are also important. The hull's shape and the empty spaces inside the ship make its average density lower than the density of water, allowing the buoyant force to balance its weight.

## 10. The Mole, Avogadro's Number, and Molar Mass

The mole is the SI unit for amount of substance. One mole of any substance contains a specified number of elementary entities, such as atoms, molecules, or ions.

This number is the **Avogadro constant**:

\[
\boxed{N_A=6.02214076\times10^{23}\ mol^{-1}}
\]

Thus:

\[
1\ mol=N_A\ \text{elementary entities}
\]

### Molar mass

Molar mass is the mass of one mole of a substance and is usually represented by \(M\).

Common units are:

\[
g/mol\qquad\text{or}\qquad kg/mol
\]

For example, the molar mass of aluminum is approximately:

\[
M_{Al}\approx27\ g/mol
\]

### Calculating the amount of substance from mass

\[
\boxed{n=\frac{m}{M}}
\]

### Calculating the number of particles

\[
\boxed{N=nN_A}
\]

Combining the two equations gives:

\[
\boxed{N=\frac{m}{M}N_A}
\]

### Mass of one atom

Dividing the molar mass by Avogadro's number gives the mass of one particle:

\[
\boxed{m_{atom}=\frac{M}{N_A}}
\]

The units must be consistent. For example, if \(M\) is expressed in grams per mole, the mass of one atom will be in grams.

## 11. Worked Example: Number of Aluminum Atoms

**Given:**

\[
\rho=2.7\ g/cm^3,\qquad V=20\ cm^3
\]
\[
M_{Al}=27\ g/mol
\]
\[
N_A=6.02214076\times10^{23}\ mol^{-1}
\]

**Goal:** Calculate the number of atoms in the sample.

### Step 1: Calculate the mass

\[
m=\rho V
\]
\[
m=2.7\times20=54\ g
\]

### Step 2: Calculate the amount of substance

\[
n=\frac{m}{M}=\frac{54}{27}=2\ mol
\]

### Step 3: Calculate the number of atoms

\[
N=nN_A
\]
\[
N=2\times6.02214076\times10^{23}
\]
\[
\boxed{N\approx1.2044\times10^{24}\ \text{atoms}}
\]

**General method:**
1. Calculate the mass using density and volume.
2. Divide the mass by the molar mass to find the amount in moles.
3. Multiply the amount in moles by Avogadro's number to find the number of particles.

## 12. Dimensional Analysis

Dimensional analysis is a method used to check the dimensional consistency of physical equations and to find unknown powers in relationships.

In mechanics, the dimensions of the three fundamental quantities are represented as:
- Mass: \(M\)
- Length: \(L\)
- Time: \(T\)

### Dimensions of common quantities

| Quantity | Dimension |
|---|---|
| Length | \(L\) |
| Mass | \(M\) |
| Time | \(T\) |
| Velocity | \(LT^{-1}\) |
| Acceleration | \(LT^{-2}\) |
| Area | \(L^2\) |
| Volume | \(L^3\) |
| Density | \(ML^{-3}\) |

### Principle of dimensional homogeneity

In a physically valid equation, the dimensions on both sides must be the same. Terms that are added or subtracted must also have the same dimensions.

For example:

\[
v=\frac{x}{t}
\]

The dimensions of the right-hand side are:

\[
\frac{L}{T}=LT^{-1}
\]

which is the dimension of velocity.

Dimensional analysis can reveal dimensional errors, but it cannot by itself prove that an equation is completely correct or determine its numerical dimensionless coefficient.

**Velocity notation:** If \(x\) represents position or displacement, \(\Delta x/\Delta t\) is average velocity. If the numerator is the total distance traveled, the result is average speed.

## 13. Dimensional Analysis of Circular Motion

A particle moves at constant speed \(v\) along a circle of radius \(R\). Assume that its acceleration has the form:

\[
a=KR^n v^m
\]

where \(K\) is a dimensionless constant and \(n\) and \(m\) are unknown powers.

### Step 1: Write the dimensions

\[
[a]=LT^{-2},\qquad [R]=L,\qquad [v]=LT^{-1}
\]

### Step 2: Substitute the dimensions

\[
LT^{-2}=L^n(LT^{-1})^m
\]
\[
LT^{-2}=L^{n+m}T^{-m}
\]

### Step 3: Equate the powers

For time:

\[
-m=-2\Rightarrow m=2
\]

For length:

\[
n+m=1
\]

Therefore:

\[
n+2=1\Rightarrow n=-1
\]

The resulting relationship is:

\[
\boxed{a=K\frac{v^2}{R}}
\]

This has the same form as the centripetal acceleration equation:

\[
a_c=\frac{v^2}{R}
\]

For uniform circular motion, the corresponding coefficient is \(K=1\).

## 14. Assignment: Deriving the Planck Mass

At the end of the lecture, the instructor assigned a dimensional-analysis exercise: derive the Planck mass using the following three fundamental constants:
1. Planck's constant \(h\)
2. Speed of light \(c\)
3. Universal gravitational constant \(G\)

Their dimensions are:

\[
[h]=ML^2T^{-1}
\]
\[
[c]=LT^{-1}
\]
\[
[G]=L^3M^{-1}T^{-2}
\]

Assume:

\[
m_p=h^a c^b G^d
\]

Substitute the dimensions and equate the powers of \(M\), \(L\), and \(T\) to determine the unknown exponents.

**Important notation note:** The conventional Planck mass is defined using the reduced Planck constant, \(\hbar=h/(2\pi)\):

\[
\boxed{m_p=\sqrt{\frac{\hbar c}{G}}}
\]

If \(h\) is used instead of \(\hbar\), the numerical factor is different:

\[
m_p=\sqrt{\frac{hc}{2\pi G}}
\]

This exercise is intended to practice dimensional analysis. Dimensional analysis determines the powers of the constants, but not necessarily a dimensionless numerical coefficient.

## 15. Formula Sheet and Exam Notes

| Topic | Formula |
|---|---|
| Average velocity | \(\bar v=\Delta x/\Delta t\) |
| Acceleration | \(a=\Delta v/\Delta t\) |
| Density | \(\rho=m/V\) |
| Mass | \(m=\rho V\) |
| Volume | \(V=m/\rho\) |
| Amount of substance | \(n=m/M\) |
| Number of particles | \(N=nN_A\) |
| Number of particles from mass | \(N=(m/M)N_A\) |
| Mass of one atom | \(m_{atom}=M/N_A\) |
| Frequency | \(\nu=N/\Delta t\) |
| Photon energy | \(E=h\nu\) |
| Atomic number | \(Z=N_p\) |
| Mass number | \(A=N_p+N_n\) |
| Number of neutrons | \(N_n=A-Z\) |
| Centripetal acceleration | \(a_c=v^2/R\) |

### Important exam notes

- Know the seven SI base quantities and their units.
- In mechanics, length, mass, and time are the main bases for dimensional analysis.
- Use the factor-label method for unit conversions and check that unwanted units cancel.
- Density equals mass divided by volume.
- One mole contains Avogadro's number of elementary entities.
- To calculate the number of atoms from a sample's mass, first calculate the amount in moles and then the number of particles.
- In a neutral atom, the numbers of electrons and protons are equal; in ions, they are not necessarily equal.
- Isotopes have the same atomic number but different numbers of neutrons.
- In dimensional analysis, the powers of each independent dimension must match on both sides of an equation.
- Dimensional analysis alone cannot determine a dimensionless numerical coefficient.

---

## Notes on the Transcription and Editing

- The spoken term in the assignment section refers to the **Planck mass**. In the kilogram-definition section, the constant used is **Planck's constant**.
- The description of electrons has been phrased in terms of orbitals and probability to remain consistent with the quantum-mechanical description.
- The aluminum sample volume of \(20\ cm^3\) was taken from the continuation of the lecture discussion.
- In the circular-motion dimensional-analysis example, \(K\) is assumed to be dimensionless. Assigning dimensions to \(K\) would change the problem.
- The Planck-mass exercise is retained as an assignment, with the standard expression using \(\hbar\) included to clarify the notation.
