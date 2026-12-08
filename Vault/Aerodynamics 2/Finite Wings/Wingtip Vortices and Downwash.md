---
tags: [aero2/finite-wings, aero2/concept]
aliases: [Tip vortices, Downwash, Finite wing, Infinite wing, Induced angle of attack, Aspect ratio]
lecture: L5
---
# Wingtip Vortices and Downwash

Part of [[Aerodynamics Part 1]] · start of Lecture 5 · causes [[Induced Drag]] and the reduced [[Finite Wing Lift Slope]]

## Aerofoil vs finite wing
Up to now we have studied aerofoils, which is the same as studying a wing of **infinite span**. An aerofoil is 2D. A real wing has tips, so the flow over it is 3D: there is an extra, spanwise flow direction. The question for this lecture is whether the aerodynamic characteristics of a finite wing differ from those of its aerofoil section. They do.

## Geometry
- **Span** $b$: tip to tip.
- **Planform area** $S$.
- **Aspect ratio** $AR = \dfrac{b^2}{S}$. For a rectangular wing of chord $c$, $AR = b/c$.
- **Taper ratio** $\lambda = c_t/c_r$ (tip chord over root chord).

![[Wing Planforms.png|360]]
*Elliptic, rectangular and tapered planforms.*

High aspect ratio means long and slender (gliders, the U-2); low aspect ratio means short and broad (fighters, delta wings).

## Where the vortices come from
A wing makes lift by having **higher pressure underneath** than on top. Near the tips nothing separates the two, so the air leaks round the tip from the high-pressure region underneath to the low-pressure region on top.

![[Tip Flow on Finite Wing.png|520]]
*Top: streamlines over the upper surface bend inward towards the root; over the lower surface they bend outward towards the tips. Front view: flow curls round each tip.*

- On the **top surface** there is a spanwise component **towards the root**, which bends the streamlines inward.
- On the **bottom surface** there is a spanwise component **towards the tip**.
- The flow is clearly three-dimensional, so the aerodynamic properties will differ from 2D aerofoil data.

The flow curling round each tip sets up a circulating (swirling) motion that is carried downstream: a **trailing vortex** from each wing tip.

![[Wake Vortex Visualised.jpg|520]]
*Trailing vortices made visible by an aircraft flying through smoke.*

![[Crop Duster Tip Vortices.jpg|520]]
*Crop dusting aircraft: the spray rolls up into the tip vortices.*

## Downwash
The two trailing vortices induce a small **downward** component of velocity at and around the wing. This is **downwash**, $w$.

![[Downwash from Tip Vortices.png|520]]
*The tip vortices induce a downwash w over the span, which combines with V∞ to give a local relative wind inclined downward.*

$w$ combines with $V_\infty$ to give a **local relative wind** that is tilted **downward** compared with $V_\infty$, through the **induced angle of attack** $\alpha_i$:
$$\alpha_i \approx \frac{w}{V_\infty}$$

![[Induced Angle of Attack.png|560]]
*Geometric angle α (chord to V∞), induced angle α_i, and effective angle α_eff = α − α_i (chord to the local flow).*

The wing section therefore does not "see" the geometric angle $\alpha$ between the chord and $V_\infty$. It sees a smaller **effective angle of attack**:
$$\alpha_{eff} = \alpha - \alpha_i$$

## Two consequences
Downwash has two effects, each with its own note:

1. **The lift vector tilts backwards.** Lift is perpendicular to the **local** relative wind, which is tilted down by $\alpha_i$, so the lift is tilted back by $\alpha_i$. Its component parallel to $V_\infty$ is a new drag: **induced drag**. See [[Induced Drag]].
2. **The wing generates less lift at a given $\alpha$**, because it is effectively at $\alpha_{eff}$. The lift curve slope is reduced: $a < a_0$. See [[Finite Wing Lift Slope]].

## How big is $\alpha_i$?
It depends on the downwash distribution, which depends on how lift is distributed along the span.

![[Spanwise Lift Distribution.png|520]]
*Front view: lift per unit span varies along the span, and the downwash distribution follows from it.*

For an **elliptical lift distribution** (incompressible flow), lifting-line theory gives a downwash that is **constant** along the span and
$$\boxed{\alpha_i = \frac{C_L}{\pi AR}}$$
(in radians). Higher aspect ratio means a smaller induced angle: the tips are further apart relative to the chord, so less of the wing is influenced by them. That is why sailplanes and the U-2 have very long, thin wings ([[Induced Drag]], Tutorial Q46).

## Downwash on the tail
The same downwash acts on the horizontal tail behind the wing. The tail sees a reduced angle of attack $\alpha - \epsilon$, where $\epsilon$ is the downwash angle at the tail, and $d\epsilon/d\alpha$ appears in the [[Neutral Point and Static Margin|static margin]] formula. A helicopter rotor creates an analogous downwash through its disk ([[Momentum Theory in Hover]]).

## Related
- [[Induced Drag]]
- [[Finite Wing Lift Slope]]
- [[Takeoff and Landing]] for ground effect, which weakens the tip vortices near the runway

> [!quote] Source
> [[ENG2037 L5 - Finite Wings and High Lift.pdf#page=4|L5 slides 4–13]] · Anderson, *Introduction to Flight* §5.5, §5.13
