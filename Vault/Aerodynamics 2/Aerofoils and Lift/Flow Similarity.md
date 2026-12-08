---
tags: [aero2/aerofoils, aero2/concept, aero2/past-exam]
aliases: [Dynamic similarity, Reynolds number, Wind tunnel scaling, Similarity parameters]
lecture: L3
---
# Flow Similarity

Part of [[Aerodynamics Part 1]] · consequence of [[Force and Moment Coefficients]] · appears every year in the exam

## Definition
Two different flows are **dynamically similar** if:
1. the streamline patterns are geometrically similar,
2. the distributions of $V/V_\infty$, $p/p_\infty$, $T/T_\infty$, etc. are the same when plotted against common non-dimensional coordinates, and
3. the force coefficients are identical.

![[Geometrically Similar Bodies.png|520]]
*Two geometrically similar bodies of different size in different free streams. If Re and Ma match, the flows are dynamically similar.*

## Conditions for similarity
Two flows are dynamically similar when
1. the bodies (and any other solid boundaries) are **geometrically similar**, and
2. the **similarity parameters** are the same in both flows.

For the problems in this course the dominant similarity parameters are
$$Re = \frac{\rho_\infty V_\infty c}{\mu_\infty} \qquad\text{and}\qquad Ma_\infty = \frac{V_\infty}{a_\infty}$$

This follows directly from the dimensional analysis in [[Force and Moment Coefficients]]: since $c_l = f(\alpha, Ma_\infty, Re)$, two geometrically similar bodies at the same $\alpha$, $Ma_\infty$ and $Re$ must have the same $c_l$, $c_d$ and $c_m$.

## Why it matters: wind tunnels
A scale model in a wind tunnel will have the same force coefficients as the full-size aircraft in flight **only if** the Mach and Reynolds numbers in the test section match the flight values. You then get full-scale forces by multiplying the measured coefficients by the full-scale $q_\infty S$.

![[Wind Tunnel Model.png|520]]
*A scale model in a wind tunnel test section.*

The difficulty is that a small model makes $Re$ small. To restore it you can:
- **raise the density** by pressurising the tunnel (the NACA Variable Density Tunnel and the Low Turbulence Pressure Tunnel did this),
- **lower the viscosity and the temperature** with a cryogenic tunnel, which also lowers the speed of sound, so the velocity needed for the right Mach number falls,
- **raise the velocity**, but that changes $Ma$ too, so it can only go so far.

## Exam method
Past papers ask this in two forms.

**Form 1: are these two flows similar?** (2023 Q12b.) Compute $Re$ and $Ma$ for both. If both match, they are similar. Worked in [[Ex - Wind Tunnel Similarity (2023 Q12b and 2024 Q12a)]].
- You will usually be told $\mu \propto T^{1/2}$ (or similar), so work in ratios: $\dfrac{\mu_2}{\mu_1} = \sqrt{T_2/T_1}$.
- $a \propto \sqrt{T}$, so $\dfrac{a_2}{a_1} = \sqrt{T_2/T_1}$.

**Form 2: what tunnel conditions give similarity?** (2024 Q12a, 2025 Q12c.)
1. Match Mach: $V_{wt} = Ma_{flight}\, a_{wt}$, with $a_{wt} = a_{flight}\sqrt{T_{wt}/T_{flight}}$.
2. Match Reynolds: $\rho_{wt} V_{wt} c_{wt}/\mu_{wt} = \rho_f V_f c_f/\mu_f$; solve for the unknown (pressure via $p = \rho R T$, or temperature).
3. If asked for the force ratio: same $C_L$, so $\dfrac{L_f}{L_{wt}} = \dfrac{q_f S_f}{q_{wt} S_{wt}} = \dfrac{\rho_f V_f^2}{\rho_{wt}V_{wt}^2}\left(\dfrac{c_f}{c_{wt}}\right)^2$.

See [[Ex - Cryogenic Tunnel Similarity (2025 Q12c)]] for a full worked version.

> [!tip] Work in ratios
> Writing $Re_{wt}/Re_f = 1$ as a product of ratios ($\rho$ ratio × $V$ ratio × scale ratio × $\mu$ ratio) avoids carrying absolute viscosities, which the question often does not give you.

## Related
- [[Lift Curve and Aerofoil Data]]: data sheets show curves for several $Re$, which is the similarity parameter in action
- [[Laminar and Turbulent Boundary Layers]]: why $Re$ changes $c_d$ and $c_{l,max}$
- [[Prandtl-Glauert Correction]]: what happens when $Ma$ is not matched

> [!quote] Source
> [[ENG2037 L3 - Aerodynamic Principles.pdf#page=4|L3 slides 4–6]] · Anderson, *Introduction to Flight* §5.3 to 5.4, *Fundamentals of Aerodynamics* §1.8
