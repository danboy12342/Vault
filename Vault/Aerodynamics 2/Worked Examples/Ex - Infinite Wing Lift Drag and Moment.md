---
tags: [aero2/aerofoils, aero2/example]
answer: "L' = 348.4 N/m, D' = 3.64 N/m, M_c/4 = -11.88 N·m/m"
source-problem: Tutorial Q2
---
# Ex - Infinite Wing Lift, Drag and Moment

Uses [[Force and Moment Coefficients]] · [[Lift Curve and Aerofoil Data]]

> [!question] Tutorial Q2
> An infinite wing with a NACA 1412 section and chord 0.914 m is at 5° angle of attack in a 30.48 m/s airflow at standard sea level. Calculate the lift, drag and moment about the quarter chord per unit span.

## Plan
"Infinite wing" means 2D: use the **section** coefficients $c_l$, $c_d$, $c_{m,c/4}$ straight from the aerofoil data, with no finite-wing corrections. Then undo the definitions:
$$L' = q_\infty c\,c_l, \qquad D' = q_\infty c\,c_d, \qquad M' = q_\infty c^2c_m$$
The primes mean per unit span, so the reference area is $c \times 1$.

## Working
**Dynamic pressure**
$$q_\infty = \tfrac12 \times 1.225 \times 30.48^2 = 569.0 \text{ Pa}$$

**Reynolds number** (needed to choose the right drag curve)
$$Re = \frac{\rho Vc}{\mu} = \frac{1.225 \times 30.48 \times 0.914}{1.789\times10^{-5}} = 1.9\times10^6$$
The NACA data has curves at $Re \approx 3$, 6 and $9\times10^6$; use the lowest one. In practice $c_d$ changes little.

**Read the aerofoil data** for NACA 1412 at $\alpha = 5°$:
- $c_l \approx 0.67$ (the lift curve passes through about $-1°$ at zero lift with a slope of about 0.11 per degree)
- $c_d \approx 0.0070$ at $c_l = 0.67$ (from the drag polar)
- $c_{m,c/4} \approx -0.025$

**Forces and moment**
$$L' = 569.0 \times 0.914 \times 0.67 = 348 \text{ N per metre span}$$
$$D' = 569.0 \times 0.914 \times 0.0070 = 3.64 \text{ N/m}$$
$$M'_{c/4} = 569.0 \times 0.914^2 \times (-0.025) = -11.9 \text{ N·m/m}$$

## Answer
$L' = 348$ N/m, $D' = 3.64$ N/m, $M'_{c/4} = -11.9$ N·m/m (nose down). The answer sheet gives 348.4 N, 3.64 N and −11.88 N·m.

## Notes
- The **moment uses $c^2$**, not $c$: one $c$ for the area, one for the moment arm.
- Negative moment means **nose down** with the usual sign convention (positive nose up). A cambered aerofoil always has a negative $c_{m,c/4}$.
- $c_d$ is read from the drag polar at the **lift coefficient** you just found, not at the angle of attack. The drag polar's x-axis is $c_l$.
- $L/D = 96$ here: a 2D section has no induced drag, which is why section L/D values look so high. A real wing is far lower ([[Induced Drag]]).
- Tutorial Q3 is the same method for NACA 23012 at 8° (1 atm, 303 K, 42 m/s), where you must work out $\rho = p/RT = 1.165$ kg/m³ first. Answers: 301 N, 3.07 N, −1.1 N·m. The 230-series has a very small $c_m$.
