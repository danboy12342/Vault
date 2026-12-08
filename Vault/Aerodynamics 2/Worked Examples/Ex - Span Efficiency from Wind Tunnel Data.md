---
tags: [aero2/finite-wings, aero2/example]
answer: "e = 0.90, a0 = 0.068 per degree"
source-problem: Tutorial Q25
---
# Ex - Span Efficiency from Wind Tunnel Data

Uses [[Induced Drag]] · [[Finite Wing Lift Slope]] · [[Drag Polar]]

> [!question] Tutorial Q25
> A finite wing of area 0.139 m² and AR 6 is tested at 39.62 m/s, standard sea level. At $\alpha = -1°$: lift 0, drag 0.805 N. At $\alpha = 2°$: lift 22.24 N, drag 1.023 N. Find the span efficiency factor and the infinite wing lift slope.

## Plan
The trick is the zero-lift point. At zero lift there is **no induced drag**, so the drag there is pure profile drag. The extra drag at $\alpha = 2°$ is then induced drag (assuming profile drag barely changes over a few degrees), which gives $e$. Then the lift slope, as in [[Ex - Aerofoil Lift Slope from Finite Wing Test]].

## Working
$$q_\infty S = \tfrac12 \times 1.225 \times 39.62^2 \times 0.139 = 133.6 \text{ N}$$

| $\alpha$ | $C_L$ | $C_D$ |
| :--- | :--- | :--- |
| $-1°$ | 0 | $0.805/133.6 = 0.00602$ |
| $2°$ | $22.24/133.6 = 0.1664$ | $1.023/133.6 = 0.00766$ |

**Induced drag at 2°:**
$$C_{D,i} = 0.00766 - 0.00602 = 0.00163$$

**Span efficiency:**
$$e = \frac{C_L^2}{\pi AR\,C_{D,i}} = \frac{0.1664^2}{\pi \times 6 \times 0.00163} = \frac{0.02769}{0.0308} = 0.90$$

**Finite wing slope** (zero lift at $-1°$, so 3° of range):
$$a = \frac{0.1664}{3} = 0.0555 \text{ per degree}$$

**Aerofoil slope:**
$$a_0 = \frac{a}{1 - 57.3a/(\pi eAR)} = \frac{0.0555}{1 - \dfrac{57.3 \times 0.0555}{\pi \times 0.90 \times 6}} = \frac{0.0555}{1 - 0.187} = 0.068 \text{ per degree}$$

## Answer
$e = 0.90$ and $a_0 = 0.068$ per degree.

## Notes
- $a_0 = 0.068$/deg is well below $2\pi$/rad (0.11/deg), so this section performs worse than thin aerofoil theory predicts. A small model at a low Reynolds number (here about $4\times10^5$ for a 0.15 m chord) has thick boundary layers that reduce the lift slope.
- The same $e$ appears in both the drag and the lift slope formula here. Strictly the lift slope uses a slightly different factor $e_1$, but the course takes them as equal.
- The drag numbers differ in the third significant figure, so keep 4 figures through the subtraction.
