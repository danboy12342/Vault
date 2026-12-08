---
tags: [aero2/compressible, aero2/example, aero2/past-exam]
answer: "Equations: Ma2 = 0.673, T2 = 374.4 K; table (interpolated): Ma2 = 0.674, T2 = 374.5 K"
source-problem: 2025 Q13c, 2024 Q13c, 2023 Q13d
---
# Ex - Normal Shock in Carbon Dioxide (2025 Q13c)

Uses [[Mach Waves and Shock Waves]]

> [!note] Not in the current lectures
> The normal shock relations come from the previous version of the course. The current lectures describe shocks qualitatively. Included because three past papers in a row have a 6-mark question on them.

> [!question] 2025 Q13c
> A normal shock is generated in a shock tube using carbon dioxide, $\gamma = 1.2996$. The shock Mach number is $Ma_1 = 1.56$ and $T_1 = 293$ K.
> (i) Find $Ma_2$ and $T_2$ from the shock relations given. [3]
> (ii) Find them from Table Q13c, interpolating between the two closest $Ma_1$. [3]

The relations given on the paper:
$$Ma_2^2 = \frac{1 + \frac{\gamma-1}{2}Ma_1^2}{\gamma Ma_1^2 - \frac{\gamma-1}{2}}, \qquad \frac{T_2}{T_1} = \left[1 + \frac{2\gamma}{\gamma+1}(Ma_1^2 - 1)\right]\frac{2 + (\gamma-1)Ma_1^2}{(\gamma+1)Ma_1^2}$$

## (i) From the equations
$Ma_1^2 = 2.4336$, $\frac{\gamma-1}{2} = 0.1498$.
$$Ma_2^2 = \frac{1 + 0.1498 \times 2.4336}{1.2996 \times 2.4336 - 0.1498} = \frac{1.3646}{3.0129} = 0.4529 \quad\Rightarrow\quad Ma_2 = 0.673$$

Temperature ratio, in two parts:
$$1 + \frac{2 \times 1.2996}{2.2996}(2.4336 - 1) = 1 + 1.1303 \times 1.4336 = 2.6204$$
$$\frac{2 + 0.2996 \times 2.4336}{2.2996 \times 2.4336} = \frac{2.7291}{5.5963} = 0.4877$$
$$\frac{T_2}{T_1} = 2.6204 \times 0.4877 = 1.278 \quad\Rightarrow\quad T_2 = 1.278 \times 293 = 374.4 \text{ K}$$

## (ii) From the table
$Ma_1 = 1.56$ lies between 1.5 and 1.6, 0.6 of the way along.

| $Ma_1$ | $Ma_2$ | $T_2/T_1$ |
| :--- | :--- | :--- |
| 1.5 | 0.694 | 1.247 |
| 1.6 | 0.660 | 1.299 |
| **1.56** | $0.694 + 0.6(0.660 - 0.694) = $ **0.674** | $1.247 + 0.6(0.052) = $ **1.278** |

$T_2 = 1.278 \times 293 = 374.5$ K.

## Answers
Equations: $Ma_2 = 0.673$, $T_2 = 374.4$ K. Table: $Ma_2 = 0.674$, $T_2 = 374.5$ K. Linear interpolation is very close here.

## Earlier versions of the same question
| Paper | Gas, $\gamma$ | $Ma_1$ | $T_1$ | $Ma_2$ (equation) | $T_2$ (equation) | Table (nearest $Ma_1$) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2023 Q13d | Air, 1.4 | 1.34 | 262 K | 0.766 | 318.7 K | $Ma_1 = 1.3$: 0.786, 312.0 K |
| 2024 Q13c | Helium, 1.667 | 2.43 | 293 K | 0.559 | 788 K | $Ma_1 = 2.4$: 0.561, 774.4 K |

In 2023 and 2024 the question said "taking the nearest value", not "interpolating", so the table answers are noticeably off. Read the wording.

## Physical checks
- Flow after a normal shock is always **subsonic**: $Ma_2 < 1$.
- Temperature, pressure and density all **rise**; total pressure falls (the shock is irreversible).
- A higher $\gamma$ gas (helium) heats up much more across a shock of the same strength.
