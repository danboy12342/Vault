---
tags: [aero2/compressible, aero2/concept, aero2/past-exam]
aliases: [Swept wing, Sweep angle, Area rule, Coke bottle fuselage, Whitcomb area rule]
lecture: L6
---
# Swept Wings and the Area Rule

Part of [[Aerodynamics Part 1]] · end of Lecture 6 · planform and fuselage answers to [[Drag Divergence]]

## Swept wings in transonic flight
Sweeping the wing back makes the airflow "see" a **thinner** aerofoil.

![[Swept Wing Normal Component.png|460]]
*Top: unswept wing, the flow sees the full Mach number. Bottom: wing swept by Ω; only the component normal to the leading edge, Ma∞ cos Ω, matters for compressibility.*

- The section's own critical Mach number is unchanged, but the wing only responds to the component of the flow **normal to the leading edge**, $Ma_\infty\cos\Omega$.
- So the free-stream Mach number at which sonic flow first appears is raised:
$$Ma_{cr,\,swept} = \frac{Ma_{cr,\,straight}}{\cos\Omega}, \qquad Ma_{cr,\,straight} < Ma_{cr,\,swept}$$
where $\Omega$ is the sweep angle.
- Drag divergence is delayed to a higher $Ma_\infty$.

Why "thinner"? Measured in the direction of the flow, the swept chord is longer: $c_2 = c_1/\cos\Omega$, where $c_1$ is the unswept chord. The thickness $t$ does not change, so the effective thickness ratio $t/c$ is smaller.

> [!example] Numbers
> A section with $Ma_{cr} = 0.70$ on a wing swept $30^\circ$: $Ma_{cr,swept} = 0.70/\cos30^\circ = 0.81$. At $35^\circ$ (typical airliner), $0.85$.

![[F-86 Swept Wing.jpg|440]]
*The F-86 Sabre, an early swept-wing fighter.*

### The downside
Sweeping the wing **reduces the lift coefficient** (the wing also only uses the normal component to make lift), and $L/D$ falls quite quickly as sweep increases. It also makes low-speed handling and tip stall harder to manage.

![[Lift to Drag vs Sweep.png|440]]
*Maximum lift-to-drag ratio falls as the sweep angle increases.*

## Swept wings in supersonic flight
Swept wings are also good for supersonic flight, but for a different reason. It is important that the wings sit **inside the Mach cone** from the nose, so that the leading edge "sees" subsonic flow normal to it (a **subsonic leading edge**). If any part of the wing is outside the Mach cone, it meets supersonic flow head-on, forms an oblique shock, and has high wave drag.

Condition for a subsonic leading edge: the sweep angle measured from the flow direction must be greater than the complement of the Mach angle, i.e. $\Omega > 90^\circ - \mu$.

> [!example] English Electric Lightning (Anderson §5.16)
> At Mach 2, $\mu = \sin^{-1}(1/2) = 30°$, so a subsonic leading edge needs $\Omega > 90° - 30° = 60°$. The Lightning's wing is swept exactly 60°: just inside the Mach cone at its design speed.

### The other supersonic option: low aspect ratio
Anderson presents two routes to low supersonic wave drag. One is the highly swept wing above. The other is a **thin, straight wing of very low aspect ratio**, like the F-104's. For a finite flat plate, the wave drag coefficient falls sharply as aspect ratio drops (Tutorial Q55 asks you to plot $C_{D,w}/\alpha^2$ against $AR$ at Mach 2), because more of the wing sits inside the Mach cones from its tips. The cost is the same as at low speed: lift slope falls with aspect ratio. And a thin, sharp leading edge separates early at subsonic speeds, which raises landing and take-off speeds. The F-104 had an unusually high number of low-speed stall accidents.

### Forward sweep and deltas
- **Forward sweep** gives the same $\cos\Omega$ benefit. Separation starts near the root, not the tip, so the ailerons keep working near stall, and the wing root can sit further back on the fuselage. The problem is aeroelastic: a forward-swept wing twists to a higher angle of attack as it bends, which can diverge. Composite structures made it practical (Grumman X-29).
- **Delta wings** fill in the notch between a swept wing's trailing edge and the fuselage. They give a stiff, deep structure with room for fuel, a low thickness ratio, and good supersonic behaviour, at the price of high angles of attack for landing. Examples: the Mirage 2000 (no horizontal tail) and Concorde's ogival delta.

![[F-102 Area Ruled.jpg|380]]
*The Convair F-102, redesigned with an area-ruled fuselage.*

## The area rule
Inspired by the design of projectiles, aircraft began to be designed with **smooth variations of cross-sectional area** along their length. The idea, due to Richard Whitcomb (NACA, 1952): at transonic and supersonic speed, the wave drag of an aircraft depends mainly on how its **total cross-sectional area** (fuselage plus wings plus tail, cut perpendicular to the flight direction) varies along its length. A smooth, gradually varying area distribution gives much less wave drag than one with sudden jumps.

![[Area Rule Distribution.png|520]]
*Planform, cross-section and the total area distribution A(x). Where the wing adds area, the fuselage is narrowed so that the total varies smoothly.*

In practice, where the wings join the fuselage, the fuselage is **pinched in** so the total area stays smooth: the "**Coke-bottle**" (wasp-waisted) fuselage. It was a big breakthrough on the way to practical supersonic flight. The Convair F-102 could not exceed Mach 1 in level flight until its fuselage was redesigned with the area rule.

![[Area Rule Drag Reduction.png|420]]
*Transonic drag rise with and without area ruling.*

The area rule is the answer to "how can you reduce drag near Mach 1 without changing the aerofoil?" (2025 Q13b(ii)).

## Summary of the four transonic solutions

| Solution | Changes | Effect |
| :--- | :--- | :--- |
| Thin section | Aerofoil | Higher $Ma_{cr}$ |
| Supercritical section | Aerofoil | Larger gap from $Ma_{cr}$ to drag divergence |
| Sweep | Planform | Higher effective $Ma_{cr}$; delayed drag divergence |
| Area rule | Fuselage and layout | Lower transonic drag peak |

## Related
- [[Supercritical Aerofoils and Thin Sections]]
- [[Mach Waves and Shock Waves]] for the Mach cone
- [[Supersonic Aerofoils and Wave Drag]]

> [!quote] Source
> [[ENG2037 L6 - Compressible Flows.pdf#page=49|L6 slides 49–53]] · Anderson, *Introduction to Flight* §5.16 pp. 382–395 (swept and delta wings)
