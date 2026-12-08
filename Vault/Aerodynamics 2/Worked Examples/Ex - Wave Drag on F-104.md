---
tags: [aero2/compressible, aero2/example]
answer: "Dw ≈ 1.66 kN (answer sheet 1.62 kN)"
source-problem: Tutorial Q19 (with Q20 and Q27)
---
# Ex - Wave Drag on F-104

Uses [[Supersonic Aerofoils and Wave Drag]] · [[Prandtl-Glauert Correction]]

> [!question] Tutorial Q19
> The Lockheed F-104 has a wing area of about 19.51 m². At a mass of 7257.5 kg it flies level at Mach 2.2 at a standard altitude of 11 km. Estimate the wave drag on the wings.

## Plan
Model the thin F-104 wing as a flat plate in supersonic flow:
$$c_l = \frac{4\alpha}{\sqrt{Ma_\infty^2 - 1}}, \qquad c_{d,w} = \frac{4\alpha^2}{\sqrt{Ma_\infty^2 - 1}}$$
Level flight fixes $C_L$, that gives $\alpha$, and $\alpha$ gives the wave drag.

## Working
**Atmosphere at 11 km** (standard tables): $T = 216.8$ K, $p = 22.7$ kPa, $\rho = 0.3648$ kg/m³.
$$a = \sqrt{1.4 \times 287 \times 216.8} = 295.1 \text{ m/s}, \qquad V = 2.2 \times 295.1 = 649.3 \text{ m/s}$$
$$q_\infty = \tfrac12 \times 0.3648 \times 649.3^2 = 76.9 \text{ kPa}$$
(Check: $q_\infty = \tfrac{\gamma}{2}p\,Ma^2 = 0.7 \times 22{,}700 \times 4.84 = 76.9$ kPa. This form is quicker at high speed.)

**Lift coefficient**
$$C_L = \frac{W}{q_\infty S} = \frac{7257.5 \times 9.81}{76{,}900 \times 19.51} = 0.0475$$

**Angle of attack** ($\sqrt{2.2^2 - 1} = 1.960$)
$$\alpha = \frac{C_L\sqrt{Ma^2 - 1}}{4} = \frac{0.0475 \times 1.960}{4} = 0.0233 \text{ rad} = 1.33°$$

**Wave drag**
$$c_{d,w} = \frac{4 \times 0.0233^2}{1.960} = 0.00110$$
$$D_w = q_\infty Sc_{d,w} = 76{,}900 \times 19.51 \times 0.00110 = 1.66 \text{ kN}$$

## Answer
About **1.66 kN** of wave drag on the wings (answer sheet 1.62 kN, with slightly different atmosphere values). $L/D_w = 71{,}200/1660 = 43$ from wave drag alone; skin friction and the fuselage cut the real figure a lot.

## Shortcut
Substituting $\alpha$ from the lift equation:
$$c_{d,w} = \frac{C_L^2\sqrt{Ma^2 - 1}}{4}$$
So at fixed lift coefficient, wave drag **grows** with Mach number above about 1.4, which is one reason supersonic aircraft cruise high, where $q$ is lower for a given Mach.

## Related tutorial questions
**Q27: lift across the Mach range.** F-104 section (3.5% thick), $\alpha = 5° = 0.0873$ rad, incompressible $c_l = 2\pi\alpha = 0.548$.
- $Ma = 0.2$: Prandtl-Glauert, $c_l = 0.548/\sqrt{0.96} = 0.56$
- $Ma = 0.7$: $c_l = 0.548/\sqrt{0.51} = 0.77$
- $Ma = 2.0$: supersonic, $c_l = 4 \times 0.0873/\sqrt3 = 0.20$

Lift per unit angle rises towards Mach 1, then falls sharply in supersonic flow.

![[Lift Coefficient Across Mach Range.png|500]]
*The same aerofoil at the same angle: Prandtl-Glauert below Mach 1, the supersonic flat plate result above.*

**Q20: Concorde as a flat plate.** Length 61.6 m, Mach 2.2 at 15.2 km, turbulent skin friction reduced 20% for compressibility. $Re = 5.5\times10^8$ and $C_f = 0.8 \times 0.074/Re^{0.2} = 0.00106$ per side.
- At 2°: $c_{d,w} = 4(0.0349)^2/1.96 = 0.00249$; total $= 0.00249 + 2 \times 0.00106 = 0.0046$
- At 5°: $c_{d,w} = 0.0155$; total $= 0.0177$

At 2° wave drag and skin friction are similar in size. At 5° wave drag is 88% of the total, because it grows with $\alpha^2$.
