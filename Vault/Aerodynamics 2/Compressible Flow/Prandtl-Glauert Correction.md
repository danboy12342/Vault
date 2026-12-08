---
tags: [aero2/compressible, aero2/concept, aero2/memorise]
aliases: [Prandtl-Glauert rule, Compressibility correction, Cp0, Compressible lift coefficient]
lecture: L6
---
# Prandtl-Glauert Correction

Part of [[Aerodynamics Part 1]] · corrects the [[Pressure Coefficient]] for compressibility · leads to the [[Critical Mach Number]]

## What happens to $C_p$ as Mach number rises
Pick a point on an aerofoil surface and measure $C_p$ there in a wind tunnel as $Ma_\infty$ is gradually increased, with $\alpha$ fixed.

![[Cp vs Mach at a Point.png|480]]
*C_p at a fixed point on an aerofoil as Ma∞ increases.*

- At low speed ($Ma_\infty < 0.3$), $C_p$ is practically constant. Call this low-speed value $C_{p,0}$.
- Above about $Ma_\infty = 0.3$, the **magnitude** of $C_p$ starts to increase: suction gets stronger and positive pressures get larger.

## The rule
An approximate theoretical analysis (linearised small-disturbance theory) gives the **Prandtl-Glauert rule**:
$$\boxed{C_p = \frac{C_{p,0}}{\sqrt{1 - Ma_\infty^2}}}$$
It works reasonably well for $Ma_\infty$ up to about 0.7. More accurate (and more complicated) corrections exist for near-sonic Mach numbers, such as Kármán-Tsien and Laitone, but they are not needed here.

This is an example of a **compressibility correction**: you start from a known, correct incompressible value $C_{p,0}$ (from low-speed tests or theory) and modify it to account for compressibility.

![[Prandtl-Glauert Factor.png|500]]
*The amplification factor 1/√(1 − Ma²). Below Ma = 0.3 it is within 5% of 1; it reaches 1.4 at Ma = 0.7 and grows without bound towards Ma = 1.*

## Lift coefficient
Every $C_p$ in the [[Lift from Pressure Distribution|lift integral]] is scaled by the same factor, so lift is too:
$$c_l = \frac1c\int_0^c\left(C_{p,l} - C_{p,u}\right)dx = \frac{1}{\sqrt{1 - Ma_\infty^2}}\,\frac1c\int_0^c\left(C_{p,l} - C_{p,u}\right)_0 dx$$
The last integral is the low-speed lift coefficient $c_{l,0}$, so
$$\boxed{c_l = \frac{c_{l,0}}{\sqrt{1 - Ma_\infty^2}}}$$
where $c_{l,0}$ is the lift coefficient read from (low-speed) experimental data. The same applies to the lift slope: $a = a_0/\sqrt{1 - Ma_\infty^2}$, and to $c_m$.

![[Lift Coefficient Across Mach Range.png|520]]
*c_l at α = 5° for a thin aerofoil: rising with Prandtl-Glauert in subsonic flow, then falling with 4α/√(Ma² − 1) in supersonic flow (Tutorial Q27).*

## Method
**Forward (Tutorial Q13):** given aerofoil, $\alpha$ and $Ma_\infty$, find $c_l$.
1. Read $c_{l,0}$ at $\alpha$ from the low-speed data sheet.
2. $c_l = c_{l,0}/\sqrt{1 - Ma_\infty^2}$.

Example: NACA 1412 at $4^\circ$: $c_{l,0} \approx 0.58$; at $Ma = 0.8$, $c_l = 0.58/0.6 = 0.97$.

**Backward (Tutorial Q14):** given measured $c_l$ at $Ma_\infty$, find $\alpha$.
1. $c_{l,0} = c_l\sqrt{1 - Ma_\infty^2}$.
2. Read $\alpha$ for that $c_{l,0}$ from the data sheet.

Example: NACA 4415, $c_l = 0.85$ at $Ma = 0.7$: $c_{l,0} = 0.85 \times 0.714 = 0.607$, which gives $\alpha \approx 2^\circ$.

**Pressure at a point (Tutorial Q11, Q12):** at high speed, compute the true compressible $C_p$ from the energy equation and isentropic relations, then $C_{p,0} = C_p\sqrt{1 - Ma_\infty^2}$. With $Ma_\infty = 0.708$: $C_p = -0.183$, $C_{p,0} = -0.129$. See [[Ex - Pressure Coefficient Calculations]].

> [!warning] Where it breaks down
> The rule predicts $C_p \to \infty$ as $Ma_\infty \to 1$, which is obviously not physical. Once there is a region of sonic flow on the surface (above the [[Critical Mach Number]]) and shock waves form, linear theory is no longer valid. Treat any Prandtl-Glauert result above about $Ma_\infty = 0.8$ with suspicion.

## Related
- [[Critical Mach Number]] for where the corrected $C_p$ reaches the sonic value
- [[Supersonic Aerofoils and Wave Drag]] for the supersonic counterpart, $c_l = 4\alpha/\sqrt{Ma_\infty^2 - 1}$

> [!quote] Source
> [[ENG2037 L6 - Compressible Flows.pdf#page=17|L6 slides 17–20]] · Anderson, *Introduction to Flight* §5.8 p. 327
