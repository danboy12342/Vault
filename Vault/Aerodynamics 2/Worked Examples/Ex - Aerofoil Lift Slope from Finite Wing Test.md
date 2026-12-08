---
tags: [aero2/finite-wings, aero2/example]
answer: "a = 0.0839 per degree, a0 = 0.115 per degree (answer sheet 0.11)"
source-problem: Tutorial Q24
---
# Ex - Aerofoil Lift Slope from Finite Wing Test

Uses [[Finite Wing Lift Slope]]

> [!question] Tutorial Q24
> In the 1920s NACA tested finite wings of aspect ratio 6 and "corrected" the results to infinite-wing data. A wing of area 0.139 m² and AR 6 is tested at 30.48 m/s, standard sea level. At $\alpha = -2°$ there is no lift; at $\alpha = 10°$ the lift is 79.62 N. Find the aerofoil (infinite wing) lift slope, with span efficiency 0.95.

## Plan
1. Measured lift gives the **finite** wing slope $a$.
2. Invert the finite wing relation to get the **aerofoil** slope $a_0$.

$$a = \frac{a_0}{1 + \dfrac{57.3a_0}{\pi e AR}} \quad\Longleftrightarrow\quad a_0 = \frac{a}{1 - \dfrac{57.3a}{\pi e AR}}$$
(slopes per degree; the 57.3 converts the radian-based $C_L/\pi eAR$ term).

## Working
$$q_\infty S = \tfrac12 \times 1.225 \times 30.48^2 \times 0.139 = 79.10 \text{ N}$$
$$C_L = \frac{79.62}{79.10} = 1.007$$

Zero lift is at $-2°$, so over the 12° from $-2°$ to $10°$:
$$a = \frac{1.007 - 0}{10 - (-2)} = 0.0839 \text{ per degree}$$

Invert:
$$\frac{57.3a}{\pi eAR} = \frac{57.3 \times 0.0839}{\pi \times 0.95 \times 6} = \frac{4.807}{17.91} = 0.268$$
$$a_0 = \frac{0.0839}{1 - 0.268} = 0.115 \text{ per degree}$$

## Answer
$a_0 = 0.115$ per degree (6.6 per radian), compared with the thin aerofoil value of $2\pi$ per radian = 0.110 per degree. The answer sheet rounds to 0.11.

## Notes
- Use the angle measured **from zero lift**, not from zero. Using $C_L/10°$ gives 0.1007 and a wrong $a_0$.
- The aerofoil slope is always **higher** than the wing slope: the downwash of a finite wing reduces the effective angle of attack.
- This is how historical aerofoil data was produced, before two-dimensional tunnels where the model spans wall to wall.
