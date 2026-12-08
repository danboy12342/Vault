---
tags: [aero2/viscous, aero2/concept]
aliases: [Boundary layer, No-slip condition, Wall shear stress, BL thickness]
lecture: L4
---
# Boundary Layers

Part of [[Aerodynamics Part 1]] · start of Lecture 4 · leads to [[Laminar and Turbulent Boundary Layers]], [[Skin Friction Drag]] and [[Flow Separation]]

## Why viscosity has to come in
Everything up to Lecture 3 could be explained with an inviscid (frictionless) flow. But an incompressible, inviscid flow round a closed body gives **zero drag**. This is d'Alembert's paradox (more on it in ENG3001). Real aircraft obviously have drag, so friction must be included to understand drag and real aerofoil behaviour such as stall.

## The no-slip condition
Friction between the gas and a solid surface makes the flow stick to it. Right at the surface, **flow velocity = surface velocity**, so on a stationary wing $V = 0$ at the wall. This is the **no-slip condition**.

Away from the wall the flow quickly recovers to the local "outer" velocity. The thin region of retarded flow between the wall and the outer flow is the **boundary layer**.

![[Boundary Layer on Aerofoil.png|520]]
*A thin viscous boundary layer wraps the aerofoil; outside it the flow behaves as if inviscid.*

## Thin but mighty
At infinite $Re$ the flow would be inviscid everywhere. At high but finite $Re$ (every aircraft) the effect of friction is confined to this very thin layer near the surface. Outside it, inviscid theory works well. This split is what makes aerodynamics tractable.

Even though it is thin, the boundary layer is responsible for:
- **skin friction drag**, via the shear stress at the wall, and
- **flow separation**, which causes pressure drag and stall.

## The velocity profile
![[Velocity Profile in Boundary Layer.png|460]]
*Velocity rises from zero at the wall (a) to V_b at the outer edge of the boundary layer (b).*

- At point $a$ on the surface, $V = 0$.
- Moving away from the wall, $V$ increases through the boundary layer to $V_b$ at the edge $b$.
- The **boundary layer thickness** $\delta$ is the distance from the wall to the edge.
- $\delta$ is very small, so the velocity gradient $dV/dy$ in the layer is **large**.
- **Pressure does not change through a thin, attached boundary layer**: $p_a = p_b$. The outer inviscid flow imposes its pressure straight down to the wall. That is why a surface pressure tapping measures the inviscid pressure distribution, and why the [[Pressure Coefficient]] from inviscid theory matches the lab.

## Wall shear stress
Think of pushing a book across a table: there is a friction force opposing the relative motion. The same happens between a fluid and a surface. The surface feels a tug in the direction of the flow, tangential to it; per unit area, that is the **wall shear stress** $\tau_w$. As the equal and opposite reaction, the fluid is retarded, which is what creates $V = 0$ at the surface.

For a Newtonian fluid the shear stress is set by the slope of the velocity profile at the wall:
$$\boxed{\tau_w = \mu\left(\frac{dV}{dy}\right)_{y=0}}$$

So the shape of the profile near the wall decides the friction. A steeper profile at the wall means more friction. This is why turbulent boundary layers have more skin friction than laminar ones ([[Laminar and Turbulent Boundary Layers]]).

## Growth along the surface
![[Boundary Layer Growth on Plate.png|520]]
*The boundary layer starts at the leading edge and thickens with distance x downstream.*

Boundary layers **develop** along a surface and get thicker downstream as $x$ increases, because more and more fluid has been slowed by friction. The natural parameter is the **local Reynolds number**, based on distance from the leading edge:
$$Re_x = \frac{\rho_\infty V_\infty x}{\mu_\infty}$$

The local values of $\tau_w$ and $\delta$ are functions of $Re_x$. For a flat plate at zero incidence (the standard model, used to estimate aerofoil friction):

| | Laminar | Turbulent |
| :--- | :--- | :--- |
| Thickness | $\delta = \dfrac{5.0x}{\sqrt{Re_x}}$ | $\delta = \dfrac{0.37x}{Re_x^{1/5}}$ |
| Growth | $\delta \propto x^{1/2}$ | $\delta \propto x^{4/5}$ |

![[Boundary Layer Thickness Growth.png|560]]
*Computed δ along a 3 m plate at 100 m/s, sea level. The turbulent layer is roughly ten times thicker at the trailing edge.*

The laminar result comes from laminar boundary layer theory and is verified by experiment; turbulence is one of the major unsolved problems of physics, so the turbulent result is empirical. Both appear in [[Skin Friction Drag]].

## Related
- Fluids background: [[Ideal vs Real Fluids]] and [[Laminar vs Turbulent Flow]] in the ENG2085 notes
- [[Skin Friction Drag]] for $c_f$ and $C_f$
- [[Flow Separation]] for what an adverse pressure gradient does to the profile

> [!quote] Source
> [[ENG2037 L4 - Viscosity and Stall.pdf#page=4|L4 slides 4–9]] · Anderson, *Introduction to Flight* §4.15–4.17
