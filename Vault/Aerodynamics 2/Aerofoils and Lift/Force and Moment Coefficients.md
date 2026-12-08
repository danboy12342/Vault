---
tags: [aero2/aerofoils, aero2/concept, aero2/derivation, aero2/bookwork]
aliases: [Lift coefficient, Drag coefficient, Moment coefficient, Dynamic pressure, Dimensional analysis of lift, cl cd cm]
lecture: L2
---
# Force and Moment Coefficients

Part of [[Aerodynamics Part 1]] · non-dimensional form of [[Aerodynamic Forces and Moments]] · justified by [[Flow Similarity]]

## Why coefficients
The raw forces $L$, $D$ and $M$ depend on how fast you fly, how high, and how big the wing is. Dimensionless coefficients strip that out, so one set of curves describes a shape at every size and speed (as long as the [[Flow Similarity|similarity parameters]] match). Every aerofoil data sheet and every wind tunnel result is reported this way.

## Dynamic pressure
With $\rho_\infty$ and $V_\infty$ the density and velocity far upstream, the **free-stream dynamic pressure** is
$$q_\infty = \tfrac12 \rho_\infty V_\infty^2$$
Its units are kg m$^{-1}$ s$^{-2}$, which is N m$^{-2}$: it is a pressure. It is the natural pressure scale of the flow and appears in the denominator of every coefficient.

## Definitions
With a reference area $S$ and reference length $l$:

| Coefficient | 3D body / finite wing | 2D aerofoil (per unit span) |
| :--- | :--- | :--- |
| Lift | $C_L = \dfrac{L}{q_\infty S}$ | $c_l = \dfrac{L'}{q_\infty c}$ |
| Drag | $C_D = \dfrac{D}{q_\infty S}$ | $c_d = \dfrac{D'}{q_\infty c}$ |
| Normal force | $C_N = \dfrac{N}{q_\infty S}$ | $c_n = \dfrac{N'}{q_\infty c}$ |
| Axial force | $C_A = \dfrac{A}{q_\infty S}$ | $c_a = \dfrac{A'}{q_\infty c}$ |
| Moment | $C_M = \dfrac{M}{q_\infty S l}$ | $c_m = \dfrac{M'}{q_\infty c^2}$ |

Two point quantities complete the set:
$$C_p = \frac{p - p_\infty}{q_\infty} \qquad c_f = \frac{\tau}{q_\infty}$$
the [[Pressure Coefficient]] and the skin friction coefficient ([[Skin Friction Drag]]).

> [!important] Upper case vs lower case
> Upper case ($C_L$, $C_D$, $C_M$) is for 3D bodies: a whole aircraft or a finite wing. Lower case ($c_l$, $c_d$, $c_m$) is for a 2D aerofoil, where forces are per unit span (primed) and the reference area is $S = c \times 1 = c$. Mixing them up is a common way to lose marks, especially in [[Finite Wing Lift Slope]] where $a_0$ (aerofoil) and $a$ (wing) are both used.

### Choosing $S$ and $l$
The reference quantities are a choice, but a conventional one:
- Wing or aircraft: $S$ is the **planform area** (the projected area seen from above), $l$ is the chord $c$ (or mean chord $\bar c$).
- Sphere: $S$ is the frontal cross-sectional area $\pi d^2/4$, $l$ is the diameter.

![[Wing Planform Area.png|420]]
*For a wing, S is the planform area seen from above.*

## Derivation by dimensional analysis
Tutorial Q1 asks you to derive $M = q_\infty S c\, c_m$ this way, so it is bookwork. The lecture does it for lift.

**Step 1: list the variables.** For a given shape at a given $\alpha$, lift depends on
$$L = f(V_\infty, \rho_\infty, S, a_\infty, \mu_\infty)$$
($a_\infty$ is the speed of sound, bringing in compressibility; $\mu_\infty$ is viscosity, bringing in friction.)

**Step 2: assume a power law.**
$$L = Z\, V_\infty^{a}\, \rho_\infty^{b}\, S^{d}\, a_\infty^{e}\, \mu_\infty^{f}$$
with $Z$ dimensionless.

**Step 3: match dimensions** (mass $m$, length $l$, time $t$). $[L] = ml/t^2$, $[V] = l/t$, $[\rho] = m/l^3$, $[S] = l^2$, $[a] = l/t$, $[\mu] = m/(lt)$:
$$\frac{ml}{t^2} = \left(\frac{l}{t}\right)^a\left(\frac{m}{l^3}\right)^b (l^2)^d \left(\frac{l}{t}\right)^e \left(\frac{m}{lt}\right)^f$$

| Dimension | Equation |
| :--- | :--- |
| $m$ | $1 = b + f$ |
| $t$ | $-2 = -a - e - f$ |
| $l$ | $1 = a - 3b + 2d + e - f$ |

Three equations, five unknowns: solve for $a$, $b$, $d$ in terms of $e$ and $f$:
$$b = 1 - f, \qquad a = 2 - e - f, \qquad d = 1 - \tfrac{f}{2}$$

**Step 4: regroup.**
$$L = Z\,\rho_\infty V_\infty^2 S\left(\frac{a_\infty}{V_\infty}\right)^{e}\left(\frac{\mu_\infty}{\rho_\infty V_\infty S^{1/2}}\right)^{f}$$
$S^{1/2}$ is a length, and we choose it to be the chord $c$. Recognising the groups:
$$\frac{a_\infty}{V_\infty} = \frac{1}{Ma_\infty}, \qquad \frac{\mu_\infty}{\rho_\infty V_\infty c} = \frac{1}{Re}$$
$$L = Z\,\rho_\infty V_\infty^2 S\left(\frac{1}{Ma_\infty}\right)^{e}\left(\frac{1}{Re}\right)^{f}$$

**Step 5: define the coefficient.** Let $\dfrac{c_l}{2} \equiv Z\left(\dfrac{1}{Ma_\infty}\right)^e\left(\dfrac{1}{Re}\right)^f$. Then
$$L = \tfrac12\rho_\infty V_\infty^2 S\, c_l = q_\infty S c_l$$

The same steps for drag and moment (for moment the left-hand side has dimensions $ml^2/t^2$, so an extra length appears, which is the chord) give
$$D = q_\infty S c_d, \qquad M = q_\infty S c\, c_m$$

## What the derivation tells you
$$\boxed{c_l = f_1(\alpha, Ma_\infty, Re)} \qquad c_d = f_2(\alpha, Ma_\infty, Re) \qquad c_m = f_3(\alpha, Ma_\infty, Re)$$

For a given shape, the coefficients depend only on angle of attack, Mach number and Reynolds number, not on $V_\infty$, $\rho_\infty$, $S$, $a_\infty$ and $\mu_\infty$ separately. Seven variables have collapsed into three. That single result is why wind tunnel testing works ([[Flow Similarity]]) and why aerofoil data sheets are plotted against $\alpha$ for a few values of $Re$ ([[Lift Curve and Aerofoil Data]]).

> [!example] Using the coefficients
> NACA 2412 at $\alpha = 5^\circ$ might have $c_l \approx 0.75$. At sea level ($\rho = 1.225$ kg/m³) and 30 m/s, a 1 m chord section produces $L' = \tfrac12(1.225)(30^2)(1)(0.75) = 413$ N per metre span. At 60 m/s it produces four times that, because $q_\infty \propto V^2$ while $c_l$ stays the same (ignoring the small change in $Re$).

## Related
- [[Flow Similarity]] for when two flows share the same coefficients
- [[Lift Curve and Aerofoil Data]] for reading $c_l(\alpha)$, $c_d(\alpha)$, $c_m(\alpha)$
- [[Ex - Infinite Wing Lift Drag and Moment]] for a full use of the definitions with tabulated data

> [!quote] Source
> [[ENG2037 L2 - Aerofoils.pdf#page=27|L2 slides 27–38]] · Anderson, *Introduction to Flight* §5.3 pp. 294–300
