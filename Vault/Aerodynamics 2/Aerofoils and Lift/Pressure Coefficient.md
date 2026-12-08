---
tags: [aero2/aerofoils, aero2/concept, aero2/memorise, aero2/past-exam]
aliases: [Cp, Pressure coefficient, Stagnation Cp, Cp distribution]
lecture: L3
---
# Pressure Coefficient

Part of [[Aerodynamics Part 1]] · integrated in [[Lift from Pressure Distribution]] · corrected for compressibility in [[Prandtl-Glauert Correction]]

## Definition
Pressure is dimensional, so we non-dimensionalise it like the force coefficients:
$$\boxed{C_p = \frac{p - p_\infty}{q_\infty}}, \qquad q_\infty = \tfrac12\rho_\infty V_\infty^2$$

$C_p$ is the pressure **relative to the free stream**, measured in units of dynamic pressure. Papers and data sheets almost always report $C_p$ rather than $p$, because like $Re$ and $Ma$ it is a similarity parameter: the same shape at the same $Re$, $Ma$ and $\alpha$ has the same $C_p$ distribution.

## Incompressible form
For low-speed flow ($Ma < 0.3$), Bernoulli along a streamline from the free stream to a point on the surface:
$$p_\infty + \tfrac12\rho V_\infty^2 = p + \tfrac12\rho V^2 \quad\Rightarrow\quad p - p_\infty = \tfrac12\rho\left(V_\infty^2 - V^2\right)$$
Divide by $q_\infty$:
$$\boxed{C_p = 1 - \left(\frac{V}{V_\infty}\right)^2} \qquad \text{(incompressible only)}$$

What this tells you:

| Location | Velocity | $C_p$ |
| :--- | :--- | :--- |
| Stagnation point | $V = 0$ | $C_p = 1$, the **maximum possible** in incompressible flow |
| Where flow speeds up | $V > V_\infty$, $p < p_\infty$ | $C_p < 0$ (suction) |
| Where flow slows down | $V < V_\infty$, $p > p_\infty$ | $0 < C_p < 1$ |
| Free stream | $V = V_\infty$ | $C_p = 0$ |

> [!warning] $C_p$ can be very negative but never above 1 (at low speed)
> Suction peaks near the leading edge commonly reach $C_p = -1$ to $-3$ or lower. A positive value above 1 means you have made an error (or the flow is compressible, where stagnation $C_p$ slightly exceeds 1).

## Reading a $C_p$ plot
![[Cp Distribution NACA 0012.png|520]]
*NACA 0012 at α = 3.93°, Ma∞ = 0.345, Re = 3.245×10⁶. Note the inverted vertical axis: negative Cp is plotted upward.*

- The vertical axis is **inverted** by convention, so suction (negative $C_p$) plots upward and the upper surface curve sits on top.
- Near the leading edge $C_p$ is positive: this is the stagnation region, where $p > p_\infty$.
- The flow then accelerates rapidly round the nose onto the upper surface, so $C_p$ drops quickly to a strong suction peak.
- Behind the peak, pressure rises again towards the trailing edge. A rising pressure in the flow direction is an **adverse pressure gradient**, which is what drives [[Flow Separation]].
- The lower surface stays near zero or slightly positive.
- The **area enclosed between the two curves** is $c_n \approx c_l$, see [[Lift from Pressure Distribution]].

## Exam pattern (2025 Q11)
A $C_p$ vs $x/c$ plot for a symmetric aerofoil at $4^\circ$ was given. The parts were:

1. **Stagnation point and its $C_p$.** The point where the flow is brought to rest, $V = 0$, so $C_p = 1$ (incompressible).
2. **Maximum speed.** Find the most negative $C_p$ on the plot, then $V_{max} = V_\infty\sqrt{1 - C_{p,min}}$.
3. **Pressure difference at a station.** $p_l - p_u = q_\infty(C_{p,l} - C_{p,u})$.
4. **Sketch at other $\alpha$.** At $0^\circ$ a symmetric section has identical upper and lower curves (zero area, zero lift). At $8^\circ$ the suction peak is taller and moves closer to the LE, the gap between the curves grows, so $c_l$ roughly doubles from $4^\circ$, in line with the linear lift curve.
5. **Adverse gradient region.** Where $C_p$ rises (becomes less negative) with $x/c$: behind the suction peak on the upper surface. Link it to separation and stall ([[Aerofoil Stall]]).

See [[Ex - Pressure Coefficient Calculations]] for the arithmetic.

> [!tip] Velocity from $C_p$
> Rearranging $C_p = 1 - (V/V_\infty)^2$ gives $V = V_\infty\sqrt{1 - C_p}$. With $C_p = -2$, the local speed is $\sqrt3 = 1.73$ times the free stream.

## When compressibility matters
Above about $Ma_\infty = 0.3$, density changes and Bernoulli in this form no longer holds. Two changes:
- The incompressible formula above is no longer valid; use the isentropic relations or the [[Prandtl-Glauert Correction]].
- The magnitude of $C_p$ grows with Mach number, $C_p = C_{p,0}/\sqrt{1 - Ma_\infty^2}$, which leads to the [[Critical Mach Number]].

Tutorial Q11 and Q12 show the difference: at $Ma_\infty = 0.71$ the compressible $C_p$ at a point is $-0.183$; at low speed the same point gives $C_{p,0} = -0.129$, consistent with Prandtl-Glauert.

## Related
- [[Lift from Pressure Distribution]] for the integration
- [[Pressure Distribution Lab]] for how you measure it
- [[Aerofoil Centre of Pressure]] for where the integrated force acts

> [!quote] Source
> [[ENG2037 L3 - Aerodynamic Principles.pdf#page=13|L3 slides 13–17]] · Anderson, *Introduction to Flight* §5.6 pp. 316–322
