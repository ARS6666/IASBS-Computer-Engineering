# Physics I — Session 02
## Dimensional Analysis, Soil Density, Displacement, and Velocity

> **Documentation note:** This file consolidates the available transcript parts from this lecture. Repetitions and obvious speech-to-text errors have been cleaned up. Ambiguous numerical details are explicitly identified rather than guessed.

## Table of Contents

1. Review: The Definition of the Meter
2. Dimensional Analysis and Planck Mass
3. Worked Example: Rope Length for a Sphere
4. Soil Density and Void Ratio
5. Position, Distance, and Displacement
6. Speed and Velocity
7. Average Velocity
8. Instantaneous Velocity and Position–Time Graphs
9. Scalar and Vector Quantities
10. Formula Sheet
11. Exam Review
12. Transcription Notes

---

## 1. Review: The Definition of the Meter

The lecture briefly revisited the evolution of length standards. The instructor indicated that memorizing every historical detail and numerical value is unnecessary, but students should understand the general evolution of the meter standard and know its current definition.

The modern SI meter is defined using the exact speed of light in vacuum:

\[
c=299,792,458\ \mathrm{m/s}
\]

One meter is the distance traveled by light in vacuum during \(1/299,792,458\) of a second.

The purpose of standardization is to provide a stable, reproducible, accurate, and internationally consistent reference for measurement.

## 2. Dimensional Analysis and Planck Mass

The lecture considered constructing a quantity with the dimension of mass from three fundamental constants:

- Planck constant, \(h\)
- Speed of light, \(c\)
- Universal gravitational constant, \(G\)

### 2.1 Dimensions of the constants

From the photon-energy relation,

\[
E=h\nu
\]

and using \([E]=ML^2T^{-2}\) and \([\nu]=T^{-1}\),

\[
[h]=ML^2T^{-1}
\]

The speed of light has dimensions:

\[
[c]=LT^{-1}
\]

The gravitational constant has dimensions:

\[
[G]=L^3M^{-1}T^{-2}
\]

### 2.2 Constructing a mass scale

Assume:

\[
m=h^a c^b G^d
\]

Substituting dimensions:

\[
M=(ML^2T^{-1})^a(LT^{-1})^b(L^3M^{-1}T^{-2})^d
\]

Equating powers of each fundamental dimension gives:

\[
a-d=1
\]

\[
2a+b+3d=0
\]

\[
-a-b-2d=0
\]

Solving:

\[
a=\frac12,\qquad b=\frac12,\qquad d=-\frac12
\]

Therefore, dimensional analysis gives:

\[
m\propto\sqrt{\frac{hc}{G}}
\]

### 2.3 Important distinction: \(h\) and \(\hbar\)

The conventional Planck mass uses the reduced Planck constant:

\[
\hbar=\frac{h}{2\pi}
\]

Thus the standard Planck mass is:

\[
\boxed{m_P=\sqrt{\frac{\hbar c}{G}}}
\]

Equivalently, when written using \(h\):

\[
m_P=\sqrt{\frac{hc}{2\pi G}}
\]

Dimensional analysis determines the powers of the constants, but it cannot determine an arbitrary dimensionless numerical coefficient. The Planck mass is a characteristic scale at which quantum and gravitational effects are both important.

## 3. Worked Example: Rope Length for a Sphere

A rope with constant cross-sectional area is used to form a completely compact sphere. Assume there are no gaps between the rope turns.

**Given:**

- Sphere radius: \(R=2\ \mathrm{m}\)
- Rope cross-sectional area: \(A=4\ \mathrm{mm^2}\)

The rope volume is:

\[
V_{\mathrm{rope}}=AL
\]

The sphere volume is:

\[
V_{\mathrm{sphere}}=\frac43\pi R^3
\]

Under the no-void assumption:

\[
AL=\frac43\pi R^3
\]

Therefore:

\[
\boxed{L=\frac{4\pi R^3}{3A}}
\]

Convert the area:

\[
4\ \mathrm{mm^2}=4\times10^{-6}\ \mathrm{m^2}
\]

Substitute:

\[
L=\frac{4\pi(2)^3}{3(4\times10^{-6})}
\]

\[
\boxed{L\approx8.38\times10^6\ \mathrm{m}
\approx8.38\times10^3\ \mathrm{km}}
\]

This result depends on the idealized assumption that the rope completely fills the sphere's volume. If gaps remain between rope turns, the model must be modified.

## 4. Soil Density and Void Ratio

The lecture derived the bulk density of a soil sample from the density of its solid particles and its void ratio.

### 4.1 Volume and mass

The total soil volume consists of solid-particle volume and void volume:

\[
V=V_s+V_v
\]

where:

- \(V_s\): volume of soil solids
- \(V_v\): volume of voids

The mass of air in the voids is neglected, so:

\[
m\approx m_s
\]

### 4.2 Void ratio

The void ratio is defined as:

\[
\boxed{e=\frac{V_v}{V_s}}
\]

Therefore:

\[
V_v=eV_s
\]

and:

\[
V=V_s+eV_s=V_s(1+e)
\]

### 4.3 Deriving bulk density

The density of the solid particles is:

\[
\rho_s=\frac{m_s}{V_s}
\]

The bulk density of the soil sample is:

\[
\rho=\frac{m}{V}
\]

Substituting \(m\approx m_s\) and \(V=V_s(1+e)\):

\[
\rho=\frac{m_s}{V_s(1+e)}
\]

Hence:

\[
\boxed{\rho=\frac{\rho_s}{1+e}}
\]

### 4.4 Numerical example

The transcript identifies the soil particles as \(SiO_2\) (silica/silicon dioxide). The numerical data are reconstructed as:

\[
\rho_s=2.6\ \mathrm{g/cm^3},\qquad e=0.8
\]

Then:

\[
\rho=\frac{2.6}{1+0.8}
=\frac{2.6}{1.8}
\]

\[
\boxed{\rho\approx1.44\ \mathrm{g/cm^3}
=1.44\times10^3\ \mathrm{kg/m^3}}
\]

The bulk density is lower than the particle density because the total sample volume includes voids, while the mass of the air in those voids is neglected.

## 5. Position, Distance, and Displacement

Motion must be described relative to a chosen reference frame, origin, and coordinate axis.

### Position

Position describes an object's location relative to the selected origin. In one-dimensional motion, it is represented by \(x\) and may be positive or negative.

### Distance

Distance is the total length of the path traveled. It is a scalar quantity and is never negative.

### Displacement

Displacement is the change in position:

\[
\boxed{\Delta x=x_f-x_i}
\]

In one dimension, its sign indicates direction relative to the chosen positive axis.

**Example:** If the initial position is \(x_i=2\ \mathrm{m}\) and the final position is \(x_f=4\ \mathrm{m}\),

\[
\Delta x=4-2=+2\ \mathrm{m}
\]

The displacement is two meters in the positive direction.

Distance depends on the entire path, whereas displacement depends only on the initial and final positions. An object can travel a nonzero distance and still have zero displacement.

## 6. Speed and Velocity

### Speed

Speed is the distance traveled per unit time. Average speed is:

\[
\boxed{\text{Average speed}=
\frac{\text{total distance}}{\text{elapsed time}}}
\]

Speed is a scalar: it has magnitude but no direction.

### Velocity

Velocity is the rate of change of position. Average velocity is:

\[
\boxed{\vec v_{\mathrm{avg}}=
\frac{\Delta\vec r}{\Delta t}}
\]

For one-dimensional motion:

\[
\boxed{v_{\mathrm{avg}}=
\frac{x_f-x_i}{t_f-t_i}}
\]

Velocity is a vector. Its sign in one dimension indicates direction.

### Average speed versus magnitude of average velocity

\[
\text{Average speed}=
\frac{\text{total distance}}{\Delta t}
\]

\[
|\vec v_{\mathrm{avg}}|=
\frac{|\text{displacement}|}{\Delta t}
\]

In general:

\[
\text{Average speed}\geq|\vec v_{\mathrm{avg}}|
\]

They are equal when the object moves along a straight line without reversing direction.

## 7. Average Velocity

To calculate average velocity, identify the initial and final positions and their corresponding times:

\[
\boxed{v_{\mathrm{avg}}=
\frac{x_2-x_1}{t_2-t_1}}
\]

In the graph example discussed in class, the spoken time values appear to be \(t_1=1\ \mathrm{s}\) and \(t_2=3\ \mathrm{s}\), giving:

\[
\Delta t=3-1=2\ \mathrm{s}
\]

However, the exact coordinates and the final arithmetic are not reliably recoverable from the speech-to-text output. The method is retained here, but the numerical result should be checked against the original graph.

**General procedure:**

1. Read the initial and final positions from the graph.
2. Calculate displacement using \(x_2-x_1\).
3. Calculate the time interval using \(t_2-t_1\).
4. Divide displacement by the time interval.
5. Preserve the sign to indicate direction.

## 8. Instantaneous Velocity and Position–Time Graphs

Average velocity describes motion over a time interval. Instantaneous velocity describes the motion at a particular instant.

### 8.1 Limit definition

As the time interval becomes smaller and approaches zero, average velocity approaches instantaneous velocity:

\[
\boxed{v(t)=\lim_{\Delta t\to0}
\frac{\Delta x}{\Delta t}
=\frac{dx}{dt}}
\]

Instantaneous velocity is the derivative of position with respect to time.

### 8.2 Graphical interpretation

On a position–time (\(x-t\)) graph:

- The slope of a secant line connecting two points gives average velocity over that interval.
- As the two points approach one another, the secant approaches the tangent.
- The slope of the tangent at a point gives instantaneous velocity at that instant.

Therefore:

\[
\boxed{\text{Slope of an }x-t\text{ graph}=\text{velocity}}
\]

A positive slope indicates motion in the positive direction, a negative slope indicates motion in the negative direction, and a zero slope indicates zero instantaneous velocity.

## 9. Scalar and Vector Quantities

### Scalars

Scalars have magnitude only and no direction. Examples:

- Distance
- Speed
- Time
- Mass
- Density

### Vectors

Vectors have both magnitude and direction. Examples:

- Position vector
- Displacement
- Velocity
- Acceleration
- Force

Always specify the reference frame, origin, and positive direction before solving a motion problem.

## 10. Formula Sheet

| Concept | Formula |
|---|---|
| Sphere volume | \(V=\frac43\pi R^3\) |
| Rope volume | \(V=AL\) |
| Rope length for a compact sphere | \(L=\frac{4\pi R^3}{3A}\) |
| Void ratio | \(e=\frac{V_v}{V_s}\) |
| Total soil volume | \(V=V_s+V_v=V_s(1+e)\) |
| Particle density | \(\rho_s=\frac{m_s}{V_s}\) |
| Bulk soil density | \(\rho=\frac{\rho_s}{1+e}\) |
| One-dimensional displacement | \(\Delta x=x_f-x_i\) |
| Average velocity | \(v_{\mathrm{avg}}=\frac{\Delta x}{\Delta t}\) |
| Average speed | \(\frac{\text{total distance}}{\Delta t}\) |
| Instantaneous velocity | \(v=\frac{dx}{dt}\) |
| Slope of position–time graph | Velocity |

## 11. Exam Review

1. In dimensional analysis, write the dimensions of each constant and equate the powers of \(M\), \(L\), and \(T\) separately.
2. Dimensional analysis cannot determine an unknown dimensionless numerical coefficient.
3. Distinguish Planck's constant \(h\) from the reduced Planck constant \(\hbar\).
4. Convert cross-sectional area carefully: \(1\ \mathrm{mm^2}=10^{-6}\ \mathrm{m^2}\).
5. Void ratio is the ratio of void volume to solid volume, not void volume to total volume.
6. In the simplified soil model, the mass of air in the voids is neglected.
7. Distance and displacement are not interchangeable.
8. Average velocity uses displacement; average speed uses total distance.
9. Velocity can be positive or negative in one dimension; speed cannot be negative.
10. The slope of a position–time graph gives velocity: secant slope gives average velocity, tangent slope gives instantaneous velocity.
11. Define the reference frame and positive axis before solving a motion problem.

## 12. Transcription Notes

- **Rope-and-sphere example:** The values \(A=4\ \mathrm{mm^2}\) and \(R=2\ \mathrm{m}\) are recoverable from the transcript. The calculation assumes the rope fills the sphere without voids.
- **Soil example:** The spoken density value is unclear. The calculation is reconstructed using \(\rho_s=2.6\ \mathrm{g/cm^3}\) (equivalent to \(2.6\times10^3\ \mathrm{kg/m^3}\)) and \(e=0.8\).
- **Position–time graph example:** The time values 1 s and 3 s are audible, but the exact graph coordinates and final arithmetic are unclear. No uncertain numerical answer has been attributed to the instructor.
- **Planck mass:** The standard formula is written using \(\hbar\). If the classroom derivation used \(h\), the factor \(2\pi\) must be accounted for to match the conventional definition.
- The closing administrative discussion about sharing handwritten notes and correcting the graph drawing did not introduce additional physics concepts and has not been expanded into separate lecture material.
