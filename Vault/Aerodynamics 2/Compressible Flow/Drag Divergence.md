---
tags: [aero2/compressible, aero2/concept, aero2/past-exam]
aliases: [Drag divergence Mach number, Transonic drag rise, Sound barrier, Shock-induced separation]
lecture: L6
---
# Drag Divergence

Part of [[Aerodynamics Part 1]] · follows the [[Critical Mach Number]] · motivates [[Supercritical Aerofoils and Thin Sections]] and [[Swept Wings and the Area Rule]]

## The drag rise
![[Drag Divergence Curve.png|520]]
*Drag coefficient against Ma∞. Flat until Ma_cr, then a small rise, then a dramatic rise beyond the drag divergence Mach number, peaking near Ma = 1.*

Follow $c_d$ as $Ma_\infty$ is increased at fixed $\alpha$:

| Range | Flow | $c_d$ |
| :--- | :--- | :--- |
| $Ma_\infty < Ma_{cr}$ | Subsonic everywhere | Constant (just profile drag) |
| Just above $Ma_{cr}$ | A small pocket of supersonic flow on top of the wing | Barely changes |
| Approaching $Ma_{drag\ divergence}$ | Supersonic pocket ends in a **shock wave** | Starts to rise |
| Above $Ma_{drag\ divergence}$ | Strong shock, separation behind it | Rises **dramatically** |
| $Ma_\infty \approx 1$ | Shocks on both surfaces, large separation | Maximum |
| $Ma_\infty > 1$ | Bow shock, supersonic flow | Falls as $1/\sqrt{Ma^2 - 1}$ |

$$Ma_{cr} < Ma_{drag\ divergence} < 1$$

This large drag rise is what was once called the "sound barrier".

![[Flow Above Critical Mach.png|420]]
*(b) Ma_cr < Ma∞ < Ma_drag divergence: a supersonic pocket on top.*

![[Flow Beyond Drag Divergence.png|460]]
*(c) Ma∞ > Ma_drag divergence: a shock wave terminates the pocket and the boundary layer separates behind it.*

## Shock waves
A **shock wave** is a type of wave in a fluid characterised by a sudden change in pressure, temperature and density over a very short distance. It is caused by a solid object moving faster than the local speed of sound, or by an intense explosion. More detail in [[Mach Waves and Shock Waves]].

## Why the drag rises
Two reasons:
1. **The shock itself increases drag.** Flow through a shock loses total pressure (entropy rises), which shows up as **wave drag**.
2. **Shock-induced separation.** The shock is a very strong, very sudden **adverse pressure gradient**. The boundary layer cannot cope and separates behind the shock, causing a large increase in **pressure drag** ([[Flow Separation]]).

## Seeing it in a pressure distribution
![[NACA 0012 Cp at Mach 0.808.png|500]]
*NACA 0012, Ma∞ = 0.808, α = 0°, Re = 6.12×10⁶. The dashed line is C_p,cr = −0.412.*

- This is above $Ma_{cr}$ for this section at this angle.
- Wherever $C_p$ is more negative than $C_{p,cr}$ (above the dashed line), the local flow is **supersonic**: here for $0.11 < x/c < 0.45$.
- At $x/c \approx 0.45$ the pressure **jumps** suddenly: that is the shock. Behind it the flow is subsonic again.
- The strong adverse gradient through the shock causes flow separation.

![[NACA 0012 Transonic Simulations.png|500]]
*2D simulations of a NACA 0012 at increasing Mach number. A normal shock begins forming at about Ma∞ = 0.75.*

![[NACA 2315 Drag vs Mach.png|440]]
*Experimental drag coefficient against Mach number for a NACA 2315 at several angles of attack.*

## Exam pattern (2025 Q13b)
A $C_D$ vs $Ma_\infty$ plot with points a to h is given: explain the shape.
- Low Mach (a to b): constant profile drag.
- At $Ma_{cr}$: sonic flow first appears on the surface; no immediate rise.
- Between $Ma_{cr}$ and drag divergence: supersonic pocket grows, a weak shock forms.
- Beyond drag divergence: strong shock, wave drag plus shock-induced separation, steep rise.
- Peak near $Ma = 1$.
- Supersonic side: drag falls again, roughly as $1/\sqrt{Ma^2 - 1}$ ([[Supersonic Aerofoils and Wave Drag]]).

Then "name a method of reducing drag at point g (near Mach 1) without changing the aerofoil": the **area rule** ([[Swept Wings and the Area Rule]]). Sweep also works if the planform may change.

## Increasing $Ma_{cr}$ or delaying the rise
Several engineering solutions exist, each with its own note:

| Approach | What it does |
| :--- | :--- |
| Thin sections | Raises $Ma_{cr}$ |
| Supercritical aerofoils | Keeps $Ma_{cr}$, but widens the gap to drag divergence |
| Swept wings | Wing sees only the normal component of the flow; raises effective $Ma_{cr}$ and delays drag divergence |
| Area rule | Smooths the cross-sectional area distribution; cuts the transonic drag peak |

See [[Supercritical Aerofoils and Thin Sections]] and [[Swept Wings and the Area Rule]].

## Related
- [[Critical Mach Number]]
- [[Retreating Blade Stall and Forward Flight]]: the advancing helicopter blade tip hits the same limit

> [!quote] Source
> [[ENG2037 L6 - Compressible Flows.pdf#page=25|L6 slides 25–31]] · Anderson, *Introduction to Flight* §5.10 pp. 339–348
