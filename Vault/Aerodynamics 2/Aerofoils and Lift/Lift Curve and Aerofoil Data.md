---
tags: [aero2/aerofoils, aero2/concept, aero2/method]
aliases: [Lift curve, Lift slope, a0, Zero-lift angle, Reading aerofoil data, Infinite wing data, cl vs alpha]
lecture: L3
---
# Lift Curve and Aerofoil Data

Part of [[Aerodynamics Part 1]] · uses [[Force and Moment Coefficients]] · needed for almost every tutorial calculation

## Infinite wing data
In the 1940s NACA tested sections in the Langley two-dimensional low-turbulence pressure tunnel. The constant-chord models spanned the test section from wall to wall, so the flow "saw" a wing with no tips: an **infinite wing**. An infinite wing has exactly the same properties as the aerofoil section, so these tests give true 2D data. This is the data in the [[ENG2037 Aerofoil Data.pdf|ENG2037 Aerofoil Data]] handout and in Appendix D of Anderson.

![[NACA 2412 Lift and Moment Data.png|560]]
*NACA 2412 data: c_l and c_m,c/4 against α (left axis and right axis), for two Reynolds numbers.*

## The lift curve
![[Lift Curve Schematic.png|560]]
*Schematic lift curve: linear region with slope a₀, zero-lift angle, c_l,max and stall due to separation.*

Features you must be able to read off and explain:

| Feature | Symbol | Typical value | What sets it |
| :--- | :--- | :--- | :--- |
| Lift slope | $a_0 = dc_l/d\alpha$ | $\approx 0.1$ per degree | Nearly the same for all thin sections |
| Zero-lift angle | $\alpha_{L=0}$ | $0$ (symmetric), about $-2^\circ$ (2% camber) | Camber |
| Maximum lift | $c_{l,max}$ | 1.3 to 1.7 for plain sections | Shape, $Re$, roughness |
| Stall angle | $\alpha_{stall}$ | 12° to 16° | Flow separation, see [[Aerofoil Stall]] |

**Thin aerofoil theory** predicts $a_0 = 2\pi$ per radian $= 0.1097$ per degree. Real data is close: NACA 2412 gives about 0.108 per degree. If a question just says "thin aerofoil", use $2\pi$ per radian.

In the linear region:
$$c_l = a_0(\alpha - \alpha_{L=0})$$

### Camber shifts the curve, it does not tilt it
![[Cambered vs Symmetric Lift Curves.png|520]]
*Cambered aerofoil (left) has lift at α = 0 and a negative zero-lift angle. Symmetric aerofoil (right) passes through the origin.*

- **Symmetric** section: curve passes through the origin, $\alpha_{L=0} = 0$, $c_l = 0$ at $\alpha = 0$.
- **Cambered** section: curve is shifted left; it produces lift at $\alpha = 0$ and $\alpha_{L=0}$ is negative.
- The **slope is the same** in both cases.

Tutorial Q47 shows a 4-series lift curve and asks if it is symmetric or cambered: look at whether $c_l = 0$ at $\alpha = 0$.

![[NACA 0012 Lift and Moment Data.png|520]]
*NACA 0012: symmetric, curve through the origin, c_m,c/4 close to zero across the linear range.*

### The stall
At high $\alpha$ the curve bends over, reaches $c_{l,max}$, then drops. This is caused by the flow separating from the upper surface, starting at the trailing edge and moving forward. Full explanation in [[Aerofoil Stall]].

![[Stall on Lift Curve.png|440]]
*Attached flow on the linear part, separated flow beyond c_l,max.*

## The drag and moment curves
![[NACA 2412 Drag Data.png|520]]
*NACA 2412: c_d against c_l (drag polar) and c_m,ac against c_l.*

- $c_d$ is plotted against $c_l$ (not $\alpha$). At low $c_l$ it is nearly flat (mostly skin friction); it rises steeply near stall as pressure drag from separation grows ([[Drag Breakdown]]).
- 6-series laminar sections show a **drag bucket**: a narrow band of $c_l$ with much lower $c_d$.
- $c_{m,c/4}$ is roughly constant (small and negative for positive camber) in the linear range. The point about which $c_m$ is exactly constant is the [[Aerodynamic Centre]], and $c_{m,ac}$ is usually plotted on the drag chart.

## Reynolds number effects
Data sheets show several $Re$ values. Increasing $Re$:
- barely changes $a_0$ and $\alpha_{L=0}$,
- **increases $c_{l,max}$ and $\alpha_{stall}$** (a thinner, more turbulent boundary layer resists separation, see [[Laminar and Turbulent Boundary Layers]]),
- **lowers $c_d$** at a given $c_l$ (skin friction falls with $Re$, see [[Skin Friction Drag]]).

This is a short-answer question (2023 Q11a(iii)): sketch both $c_l$-$\alpha$ and $c_l$-$c_d$ for two $Re$ and describe these points.

## Flying upside down (Anderson Example 5.10)
Can an aerofoil make lift upside down? Take a NACA 2415, chord 1.5 m, at 150 m/s and 2 km altitude ($\rho = 0.909$ kg/m³, $q_\infty = 10.2$ kPa), at 6° angle of attack.
- **Right way up**: the data give $c_l = 0.8$ at $\alpha = 6°$, so $L' = 10{,}230 \times 1.5 \times 0.8 = 12.3$ kN per metre span.
- **Upside down at 6°**: this is the same aerofoil seen at $\alpha = -6°$, rotated 180°. The data give $c_l = -0.44$ at $-6°$, a downward lift on the right-way-up aerofoil, which becomes **upward** when inverted: $L' = 6.8$ kN/m.

So yes, it lifts upside down, but only a little over half as well. The camber that helps when the right way up works against it inverted: the zero-lift angle of $-2°$ becomes effectively $+2°$. To fly inverted the pilot needs a larger angle of attack. Aerobatic aircraft use **symmetric** aerofoils so they behave the same either way up.

## Method: using the data sheet
1. Compute the conditions: $q_\infty = \tfrac12\rho V^2$, and $Re = \rho V c/\mu$ to pick the closest curve.
2. Read $c_l$ at the given $\alpha$ from the lift curve (or $\alpha$ for a given $c_l$).
3. Read $c_d$ at that $c_l$ from the drag polar.
4. Read $c_{m,c/4}$ at that $\alpha$.
5. Convert: $L' = q_\infty c\,c_l$, $D' = q_\infty c\,c_d$, $M'_{c/4} = q_\infty c^2 c_{m,c/4}$.

For finite wings this is step one, followed by the [[Finite Wing Lift Slope]] correction. For high speed, follow with the [[Prandtl-Glauert Correction]].

> [!tip] Maximum L/D (Tutorial Q6)
> $L/D = c_l/c_d$. On an infinite wing there is no induced drag, so you find $(c_l/c_d)_{max}$ by tabulating $c_l/c_d$ at several $\alpha$ from the data sheet. For NACA 2412 at $Re = 9\times10^6$ the tutorial answer has the maximum at about $\alpha = 7^\circ$.

## Related
- [[Ex - Infinite Wing Lift Drag and Moment]] for steps 1 to 5 with numbers
- [[Finite Wing Lift Slope]] for $a$ vs $a_0$
- [[High-Lift Devices]] for how flaps move this curve

> [!quote] Source
> [[ENG2037 L3 - Aerodynamic Principles.pdf#page=7|L3 slides 7–12]] · Anderson, *Introduction to Flight* §5.4 pp. 300–315 and App. D
