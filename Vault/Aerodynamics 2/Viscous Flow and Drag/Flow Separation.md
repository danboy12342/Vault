---
tags: [aero2/viscous, aero2/concept, aero2/past-exam]
aliases: [Separation, Adverse pressure gradient, Pressure drag, Form drag]
lecture: L4
---
# Flow Separation

Part of [[Aerodynamics Part 1]] · happens in [[Boundary Layers]] under an adverse pressure gradient · causes [[Aerofoil Stall]] and pressure drag

## Adverse pressure gradient
Consider flow along a curved surface where the pressure **increases** in the flow direction: $p_3 > p_2 > p_1$. This is an **adverse pressure gradient**, $dp/ds > 0$.

![[Adverse Pressure Gradient Profiles.png|560]]
*Velocity profiles at s₁, s₂ and s₃ in a region of increasing pressure. Near the wall the flow slows, stops and reverses.*

Follow a fluid element close to the surface:
1. It is already slowed by **friction**, and now it is also **working against an increasing pressure**.
2. At $s_2$ the velocity near the surface, $V_2$, is smaller than it was at $s_1$.
3. As it continues, it eventually **comes to a stop** and then **reverses direction** under the pressure gradient, moving backwards upstream: at $s_3$, $V_3$ points upstream. This is **reversed flow**.

This describes the flow very close to the surface at the start. Looking at the wider picture over a longer time, the reversed flow pushes the boundary layer away from the wall: the flow **separates** from the surface.

The separation point is where the velocity gradient at the wall falls to zero:
$$\left(\frac{dV}{dn}\right)_{wall} = 0 \qquad\Rightarrow\qquad \tau_w = 0$$

![[Separated Flow Region.png|520]]
*Separation point, the separated region with recirculating flow, and the detached shear layer.*

A **favourable** pressure gradient (pressure falling in the flow direction, as on the front of an aerofoil) does the opposite: it accelerates the near-wall flow and keeps the layer attached.

## Where it happens on an aerofoil
From the [[Pressure Coefficient]] distribution: the pressure is lowest at the suction peak near the leading edge of the upper surface, then rises towards the trailing edge. That rising region, **behind the suction peak on the upper surface**, is the adverse gradient. As $\alpha$ increases the suction peak gets taller, so the recovery the flow must make gets steeper, and separation moves forward from the trailing edge.

In 2025 Q11e you are asked to read this off a $C_p$ plot: the adverse region on the upper surface is from the suction peak to the trailing edge; on the lower surface, where $C_p$ falls back towards zero at the rear, there is a mild adverse gradient too.

## Why separation creates drag
![[Attached vs Separated Pressure.png|520]]
*Surface pressure along s for attached flow (solid) and separated flow (dashed). After separation the pressure stays low instead of recovering.*

- With **attached** flow, the forward-facing pressure components (on the rear surfaces) cancel the rearward-facing ones (on the front surfaces) when you integrate. Net pressure drag is close to zero; this is the inviscid d'Alembert result.
- When the flow **separates**, pressure in the separated region stays low instead of recovering. The forward-pushing pressure on the rear is lost, the cancellation fails, and the integrated pressure gives a net force in the flow direction. This is **pressure drag due to separation**, $D_p$, also called **form drag**.

![[Drag of Different Bodies.png|560]]
*Drag of bodies of very different shape. A streamlined body keeps the flow attached and has a tiny wake; a cylinder of the same frontal height has a huge wake and far more drag.*

## The two viscous drags
Viscosity produces two types of drag:
- **Skin friction drag** $D_f$, from the wall shear stress ([[Skin Friction Drag]]),
- **Pressure drag** $D_p$, from separation.

$$D_f + D_p = \text{profile drag (2D body)} = \text{parasite drag (3D body)}$$
See [[Drag Breakdown]] for how this fits with induced and wave drag.

## Delaying separation
- A **turbulent** boundary layer resists separation better than a laminar one, because mixing brings high-momentum fluid down to the wall ([[Laminar and Turbulent Boundary Layers]]).
- **Vortex generators** and **slats** re-energise the boundary layer ([[High-Lift Devices]]).
- **Gentle pressure recovery**: keeping the rear of the section smooth and gently tapered. This is the main job of the back of an aerofoil ([[How Lift Is Produced]]).
- In transonic flow, a **shock wave** imposes a very sharp adverse gradient and can trigger separation by itself ([[Drag Divergence]]).

## Related
- [[Cylinders and Spheres]] for d'Alembert's paradox, the drag crisis and the golf ball
- [[Aerofoil Stall]] for separation over the whole upper surface
- [[Ex - Skin Friction Share of Aerofoil Drag]] for estimating $D_p$ as total minus friction

> [!quote] Source
> [[ENG2037 L4 - Viscosity and Stall.pdf#page=27|L4 slides 27–34]] · Anderson, *Introduction to Flight* §4.20 to 4.21, §5.18
