---
tags: [aero2/finite-wings, aero2/example]
answer: "L/D rises from 29 to 34.6 (answer sheet 34.36)"
source-problem: Tutorial Q29
---
# Ex - Aspect Ratio and Lift to Drag

Uses [[Finite Wing Lift Slope]] · [[Induced Drag]] · [[Drag Polar]]

> [!question] Tutorial Q29
> A finite wing of aspect ratio 7 has a symmetric aerofoil with $a_0 = 0.11$ per degree. Its $L/D$ is 29 at $C_L = 0.35$. The angle of attack stays the same and the aspect ratio is increased to 10 by adding span extensions. Find the new $L/D$, with $e = e_1 = 0.9$ in both cases.

## Plan
Increasing AR changes **two** things at the same angle of attack:
1. the lift slope goes up, so $C_L$ rises,
2. the induced drag factor $1/(\pi eAR)$ goes down.

The profile drag coefficient $C_{D,0}$ is assumed to stay the same. Steps: find $\alpha$ and $C_{D,0}$ from the AR 7 case, then rebuild $C_L$ and $C_D$ for AR 10.

## Working: AR = 7
$$a_7 = \frac{0.11}{1 + \dfrac{57.3 \times 0.11}{\pi \times 0.9 \times 7}} = \frac{0.11}{1.318} = 0.0834 \text{ per degree}$$
Symmetric aerofoil, so zero lift at $\alpha = 0$:
$$\alpha = \frac{0.35}{0.0834} = 4.20°$$
$$C_D = \frac{0.35}{29} = 0.01207, \quad C_{D,i} = \frac{0.35^2}{\pi \times 0.9 \times 7} = 0.00619, \quad C_{D,0} = 0.00588$$

## Working: AR = 10
$$a_{10} = \frac{0.11}{1 + \dfrac{57.3 \times 0.11}{\pi \times 0.9 \times 10}} = \frac{0.11}{1.223} = 0.0899 \text{ per degree}$$
$$C_L = 0.0899 \times 4.20 = 0.377$$
$$C_D = 0.00588 + \frac{0.377^2}{\pi \times 0.9 \times 10} = 0.00588 + 0.00504 = 0.01092$$
$$\frac{L}{D} = \frac{0.377}{0.01092} = 34.6$$

## Answer
$L/D$ rises from 29 to about **34.6**, a 19% improvement. The answer sheet's 34.36 comes from rounding $a$ earlier.

## Why it matters
Both effects help: more lift **and** less induced drag at the same angle. This is why gliders and long-range aircraft (and the U-2, Tutorial Q46) have very high aspect ratios, and why winglets, which raise the effective span, are worth their weight. The cost is a heavier, more flexible wing, because bending moment at the root grows with span.

## Traps
- Don't keep $C_L$ fixed: the question fixes $\alpha$.
- The 57.3 is there because $a_0$ is per degree; drop it if you work in radians.
