---
tags: [aero2/compressible, aero2/concept, aero2/memorise]
aliases: [Wave drag, Supersonic lift coefficient, Flat plate supersonic, cdw]
lecture: L6
---
# Supersonic Aerofoils and Wave Drag

Part of [[Aerodynamics Part 1]] · force produced by [[Mach Waves and Shock Waves]] · third part of [[Drag Breakdown]]

## Where wave drag comes from
![[Wave Drag on Wedge.png|500]]
*Supersonic flow over a wedge: the pressure behind the oblique shock acts on the inclined faces and has a component in the drag direction.*

- Pressure **increases** behind a shock wave, so the surface pressure on the wedge is $p > p_\infty$.
- Pressure acts normal to the surface. On the inclined faces of a wedge, that normal force has a component in the **drag** direction.
- This drag is called **wave drag**, because it arises from the pressure increase across the shock.

Wave drag exists even with no viscosity. It is the supersonic analogue of the pressure drag picture: an unbalanced pressure distribution in the flow direction.

## Minimising it
We minimise wave drag by minimising the **strength** of the shock waves. So supersonic aerofoils are:
- **thin**, and
- have **sharp leading edges** (a round nose would create a strong detached bow shock).

Thin, sharp supersonic sections can be approximated as **flat plates**.

![[Flat Plate Supersonic Waves.png|480]]
*A flat plate at angle of attack in supersonic flow: an expansion wave and a shock at the leading edge; a shock and an expansion at the trailing edge. Higher pressure underneath, lower on top.*

## Flat plate results
For a flat plate of infinite span at small $\alpha$ in supersonic flow (derivation in Anderson, *Fundamentals of Aerodynamics* §12.2 to 12.3):
$$\boxed{c_l = \frac{4\alpha}{\sqrt{Ma_\infty^2 - 1}}} \qquad \boxed{c_{d,w} = \frac{4\alpha^2}{\sqrt{Ma_\infty^2 - 1}}}$$

> [!warning] $\alpha$ must be in radians
> This is Tutorial Q54. The formulas come from linearised theory where pressure changes are proportional to flow deflection angles, and the angle enters as a pure number. Dimensionally $c_l$ and $c_{d,w}$ are dimensionless, and only the radian is a true dimensionless measure of angle (arc length over radius). Using degrees would multiply $c_l$ by 57.3 and $c_{d,w}$ by 3283.

Points to notice:
- $c_l$ **falls** as $Ma_\infty$ rises above 1. Compare the subsonic trend ([[Prandtl-Glauert Correction]]), where $c_l$ grows with Mach number.
- $c_{d,w} = \alpha\,c_l$: wave drag is the lift tilted back by $\alpha$ (a flat plate's resultant is normal to the plate).
- $c_{d,w} \propto \alpha^2$, so at small angles wave drag can be smaller than skin friction, while at larger angles it dominates (Tutorial Q20).

For a finite wing, Tutorial Q55 gives a corrected form:
$$C_{D,w} = \frac{4\alpha^2}{\sqrt{Ma_\infty^2 - 1}}\left(1 - \frac{1}{2AR\sqrt{Ma_\infty^2 - 1}}\right)$$

## Total drag
$$D = D_f + D_p + D_w, \qquad c_d = c_{d,f} + c_{d,p} + c_{d,w}$$
$c_{d,f} + c_{d,p}$ is the **profile drag**, taken from experimental data as before; it stays fairly constant at subsonic Mach numbers.

![[Drag Coefficient Across Mach Range.png|500]]
*Across the whole Mach range: flat profile drag, the transonic rise, and the supersonic decay of mainly wave drag as 1/√(Ma² − 1).*

> [!example] Concorde-sized flat plate (Tutorial Q20)
> Mach 2.2, 15.2 km, length 61.6 m, turbulent, $C_f$ reduced 20% for compressibility. $Re_L = 5.3\times10^8$, so $C_f = 0.8 \times 0.074/Re_L^{0.2} = 0.00107$ per side.
> - $\alpha = 2^\circ$: $c_{d,w} = 4(0.0349)^2/\sqrt{3.84} = 0.0025$; friction (two sides) $0.0021$; total $\approx 0.0046$. The two are comparable.
> - $\alpha = 5^\circ$: $c_{d,w} = 0.0155$; total $\approx 0.0177$. Wave drag is now seven times the friction drag.
> Conclusion: at supersonic speeds, wave drag dominates as soon as $\alpha$ is more than a couple of degrees.

> [!example] F-104 wave drag (Tutorial Q19)
> $S = 19.51$ m², $m = 7257.5$ kg, Mach 2.2 at 11 km ($\rho = 0.364$ kg/m³, $a = 295$ m/s).
> $q_\infty = 76{,}700$ Pa and $C_L = W/(q_\infty S) = 0.0476$. Invert the lift formula: $\alpha = C_L\sqrt{Ma^2 - 1}/4 = 0.0233$ rad $= 1.34^\circ$. Then $c_{d,w} = 4\alpha^2/\sqrt{Ma^2-1} = 0.00111$ and $D_w = q_\infty S c_{d,w} \approx 1.66$ kN (answer sheet 1.62 kN). Full working in [[Ex - Wave Drag on F-104]].

## Supersonic design features (Tutorial Q52)
The F-104 was designed for sustained Mach 2, where wave drag is the dominant mechanism. Features that follow from that:
- very **thin** wing section (3.5% thickness) with a **sharp** leading edge,
- **low aspect ratio**, short span wings,
- long, slender, pointed fuselage (gradual area change),
- wings placed well back, inside the Mach cone from the nose.

## Related
- [[Swept Wings and the Area Rule]]
- [[Mach Waves and Shock Waves]]

> [!quote] Source
> [[ENG2037 L6 - Compressible Flows.pdf#page=44|L6 slides 44–48]] · Anderson, *Introduction to Flight* §5.11 pp. 348–358, *Fundamentals of Aerodynamics* §12.2–12.3
