---
tags: [aero2/compressible, aero2/concept, aero2/method, aero2/past-exam]
aliases: [Mcr, Critical Mach, Critical pressure coefficient, Cp,cr, Sonic point]
lecture: L6
---
# Critical Mach Number

Part of [[Aerodynamics Part 1]] · uses the [[Prandtl-Glauert Correction]] · the onset of [[Drag Divergence]]

## Definition
As air flows over the top of an aerofoil it speeds up, so the **local** Mach number on the surface is higher than the free-stream Mach number. Point A, the point of minimum pressure (the suction peak), has the highest local Mach number.

![[Flow Below Critical Mach.png|420]]
*(a) Ma∞ below critical: the flow is subsonic everywhere.*

Now carefully increase $Ma_\infty$. At some value the local Mach number at A just reaches 1. That free-stream Mach number is the **critical Mach number**, $Ma_{cr}$:

> $Ma_{cr}$ is the free-stream Mach number at which sonic flow is first reached somewhere on the aerofoil (or wing). For example, $Ma_{cr} = 0.72$.

![[Shock Development on Aerofoil.png|420]]
*At Ma∞ = 0.72 the maximum local velocity just reaches sonic. At 0.77 a supersonic pocket ends in a normal shock; at 0.82 shocks form on both surfaces with separation behind them.*

## Critical pressure coefficient
The point where the local Mach peak is, is also where $C_p$ is most negative. Following Prandtl-Glauert, as $Ma_\infty$ increases that minimum $C_p$ becomes even more negative.

The value of $C_p$ that corresponds to **sonic flow** at a point is the **critical pressure coefficient** $C_{p,cr}$. From the isentropic relations:
$$\boxed{C_{p,cr} = \frac{2}{\gamma Ma_\infty^2}\left[\left(\frac{2 + (\gamma - 1)Ma_\infty^2}{\gamma + 1}\right)^{\gamma/(\gamma - 1)} - 1\right]}$$

Note that this is a **pure aerodynamics** equation: it has nothing to do with the angle of attack or the aerofoil shape. It just says "if the local flow is sonic and the free stream is at $Ma_\infty$, this is what $C_p$ must be". With $\gamma = 1.4$ it simplifies to
$$C_{p,cr} = \frac{2}{1.4\,Ma_\infty^2}\left[\left(\frac{2 + 0.4\,Ma_\infty^2}{2.4}\right)^{3.5} - 1\right]$$

## Finding $Ma_{cr}$: the graphical (or iterative) method
You have two curves of $C_p$ at the minimum pressure point against $Ma_\infty$:
1. The **aerofoil's** actual minimum $C_p$, from Prandtl-Glauert: $C_{p,A} = C_{p,0}/\sqrt{1 - Ma_\infty^2}$. Depends on shape and $\alpha$ through $C_{p,0}$.
2. The **sonic** value $C_{p,cr}(Ma_\infty)$. Universal.

Where they cross, the minimum pressure point has just reached sonic speed: that is $Ma_{cr}$.

![[Critical Mach Graphical Solution.png|580]]
*C_p,cr (black) and Prandtl-Glauert curves for three values of C_p,0. Each crossing gives that aerofoil's critical Mach number.*

**Method:**
1. Get $C_{p,0}$ at the minimum pressure point (low-speed data or the question).
2. Guess $Ma_\infty$, compute both $C_{p,A}$ and $C_{p,cr}$.
3. Adjust $Ma_\infty$ until they are equal (or plot both and read the crossing).

| $C_{p,0}$ | $Ma_{cr}$ | Source |
| :--- | :--- | :--- |
| $-0.43$ | 0.74 | Anderson's NACA 0012 example |
| $-0.65$ | 0.68 | Tutorial Q16 |
| $-0.90$ | 0.62 | Tutorial Q15 |

A table of $C_{p,cr}$ helps when iterating by hand: $Ma = 0.6$: $-1.29$; $0.65$: $-1.01$; $0.7$: $-0.78$; $0.75$: $-0.59$; $0.8$: $-0.43$.

See [[Ex - Critical Mach Number by Iteration]].

## How good is the estimate?
Anderson checks the NACA 0012 calculation ($C_{p,0} = -0.43$ at zero angle, giving $Ma_{cr} = 0.74$) against wind tunnel pressure measurements:
- At $Ma_\infty = 0.575$, $C_{p,cr} = -1.465$ and the measured $C_p$ stays well above it everywhere: **subcritical**.
- At $Ma_\infty = 0.725$, $C_{p,cr} = -0.681$ and the measured minimum $C_p$ just touches it: **sonic at one point**.

So the measured critical Mach number is about **0.73**, within about 1% of the Prandtl-Glauert estimate. Not bad for a linear theory used right at the edge of its validity.

> [!note] The minimum pressure isn't at maximum thickness
> The NACA 0012 is thickest at $x/c = 0.30$, but its minimum pressure (maximum velocity) is at $x/c \approx 0.11$. The velocity at each point depends on the shape of the whole aerofoil, not just the local thickness. So the first sonic point, and later the shock, appears well forward of maximum thickness.

## Thickness and $Ma_{cr}$
![[Critical Mach vs Thickness.png|440]]
*Minimum C_p and critical Mach number for thin, medium and thick aerofoils.*

A thin aerofoil barely disturbs the free stream. As thickness increases, the flow accelerates more over the surface, the pressure falls lower, and $|C_{p,0}|$ increases. So:
$$\text{thicker section} \Rightarrow \text{more negative } C_{p,0} \Rightarrow \text{lower } Ma_{cr}$$

The same reasoning applies to **angle of attack**: a larger $\alpha$ deepens the suction peak and lowers $Ma_{cr}$ (compare Tutorial Q15 and Q16, same aerofoil at two angles).

Tutorial Q49 asks you to explain this and its consequence: a transonic aircraft wants **thin** sections, but airliners store fuel in the wings and need structural depth, which is the tension behind [[Supercritical Aerofoils and Thin Sections]] and [[Swept Wings and the Area Rule]].

## What happens above $Ma_{cr}$
Exceeding $Ma_{cr}$ is not a problem in itself: a small supersonic region appears and drag barely changes. Shortly after, a shock wave forms, the drag rises steeply and the drag divergence Mach number is reached. See [[Drag Divergence]].

> [!note] Exam phrasing (2023 Q13b)
> "Explain the concept of critical Mach number and how it affects drag": define it (free-stream Mach at which sonic flow first appears on the surface), say it is reached first at the minimum pressure point, and explain that above it a supersonic pocket and then a shock form, leading to drag divergence a little above $Ma_{cr}$.

## Related
- [[Prandtl-Glauert Correction]]
- [[Drag Divergence]]
- [[Retreating Blade Stall and Forward Flight]]: the advancing rotor tip can reach $Ma_{cr}$, which limits helicopter speed

> [!quote] Source
> [[ENG2037 L6 - Compressible Flows.pdf#page=21|L6 slides 21–24]] · Anderson, *Introduction to Flight* §5.9 pp. 328–339
