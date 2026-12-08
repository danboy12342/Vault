---
tags: [aero2/viscous, aero2/concept, aero2/bookwork]
aliases: [Bluff bodies, Sphere drag, Drag crisis, d'Alembert's paradox, Golf ball, Streamlining]
lecture: L4 (extension from Anderson, Introduction to Flight §5.18)
---
# Cylinders and Spheres

Part of [[Aerodynamics Part 1]] · applies [[Flow Separation]] and [[Laminar and Turbulent Boundary Layers]] · the bluff-body end of [[Drag Breakdown]]

> [!note] From the reading
> The lectures make the point about bluff bodies with the streamlined-body comparison and the golf ball (Tutorial Q56 asks about the figure). Anderson's *Introduction to Flight* §5.18, which daniel supplied, works it through properly. It is the clearest example in the course of the claim that a turbulent boundary layer can **reduce** drag.

## d'Alembert's paradox
Take the flow over a cylinder (axis across the flow) or a sphere, and first pretend the air has no viscosity. The streamlines are symmetric front to back, and so is the pressure. For a cylinder, potential flow gives
$$C_p = 1 - 4\sin^2\theta$$
where $\theta$ is measured from the front stagnation point: $C_p = 1$ at the front ($\theta = 0$), $-3$ at the shoulders ($\theta = 90°$), and back to $1$ at the rear ($\theta = 180°$).

![[Cylinder Pressure Inviscid vs Real.png|560]]
*Pressure around a cylinder. Inviscid theory is symmetric, so the front and rear forces cancel. In real flow the boundary layer separates, the rear pressure stays low, and there is a large net drag.*

Because the rear half has exactly the same pressure as the front half, the forces cancel: **inviscid theory predicts zero drag**. Everyday experience says otherwise. This contradiction, known by the end of the 19th century, is **d'Alembert's paradox**.

## The resolution: friction causes separation
On the rear half the inviscid pressure **rises** in the flow direction, an [[Flow Separation|adverse pressure gradient]]. A real boundary layer, slowed by friction, can't push far into it and separates. Behind the separation point the pressure stays roughly constant and low (the base pressure), instead of recovering to $C_p = 1$.

So the front face sees high pressure and the rear face low pressure: a large net **pressure drag**. The paradox goes away once viscosity is included, even though the drag itself is almost entirely pressure, not shear. Friction's role is indirect: it causes the separation that wrecks the pressure recovery.

## The drag crisis
Define the Reynolds number on the diameter, $Re = \rho_\infty V_\infty d/\mu_\infty$, and the drag coefficient on the frontal area $\pi d^2/4$. Increase $Re$ from $10^5$ to $10^6$ and something strange happens: at about **$Re = 3\times10^5$**, $C_D$ drops suddenly, from about 0.45 to about 0.1. This is the **critical Reynolds number** for a sphere.

![[Sphere Drag Crisis.png|560]]
*Sphere drag coefficient against Reynolds number (schematic). The sudden drop is the drag crisis. Roughness or dimples move it to a lower Reynolds number.*

![[Golf Ball Dimples.jpg|300]]
*Golf ball dimples trip the boundary layer to turbulent below the natural critical Reynolds number.*

The explanation is the difference between laminar and turbulent boundary layers:
- **Below** $Re_{cr}$ the boundary layer is **laminar**. It separates early, around the shoulder, leaving a wide wake and high pressure drag.
- **Above** $Re_{cr}$ transition happens on the front face. The **turbulent** boundary layer has a fuller velocity profile, more momentum near the wall, and stays attached further into the adverse gradient. Separation moves rearward, the wake narrows, and pressure drag falls.

Turbulence raises skin friction, but on a bluff body skin friction is a small part of the drag. The fall in pressure drag wins by a wide margin.

## Tripping the boundary layer
To get low drag below the natural $Re_{cr}$, force transition early with roughness, a trip wire, or dimples. This is called **tripping** the boundary layer.

> [!example] Golf ball (Anderson Examples 5.36 and 5.37)
> Diameter 1.68 in (0.14 ft), launch speed 148 mi/h (217.1 ft/s), standard sea level ($\rho = 0.002377$ slug/ft³, $\mu = 3.737\times10^{-7}$ slug/ft s).
> $$Re = \frac{0.002377 \times 217.1 \times 0.14}{3.737\times10^{-7}} = 1.93\times10^5$$
> Just **below** the critical value. Frontal area $\pi(0.14)^2/4 = 0.0154$ ft², $q_\infty = \tfrac12 \times 0.002377 \times 217.1^2 = 56.0$ lb/ft².
> - Smooth ball, laminar, $C_D \approx 0.4$: $D = 56.0 \times 0.0154 \times 0.4 = 0.34$ lb
> - Dimpled ball, tripped to turbulent, $C_D \approx 0.1$: $D = 0.086$ lb
>
> The dimples cut the drag by a factor of 4, which is why a dimpled ball goes so much further. Table tennis balls are smooth and have more drag for their size.

## Streamlining
The fix for bluff-body drag on an aircraft is to avoid bluff bodies. Add a long, gently tapered afterbody behind a cylinder to make a teardrop. The adverse pressure gradient on the back becomes mild, separation moves almost to the trailing edge, and the wake is tiny. Anderson's comparison: a streamlined body of the same thickness as a cylinder has **about one-tenth of the total drag**, even though its larger surface area gives it more skin friction.

![[Drag of Different Bodies.png|480]]
*Bodies of very different shape: a streamlined body keeps the flow attached and leaves a small wake, a cylinder leaves a wide one.*

Streamlining wasn't fully appreciated by designers until the late 1920s. Compare a strut-and-wire First World War biplane with the DC-3 of the mid-1930s.

## How this connects to aerofoils
- An aerofoil at low angle of attack is a streamlined body: drag is mostly skin friction ([[Ex - Skin Friction Share of Aerofoil Drag]]).
- At high angle of attack the upper surface becomes "bluff": separation moves forward, pressure drag grows and the aerofoil stalls ([[Aerofoil Stall]]).
- The same laminar vs turbulent argument explains why vortex generators, which make the boundary layer more turbulent, delay stall.
- Tutorial Q30: a flat plate normal to the flow, with stagnation pressure on the front and free-stream pressure on the back, has $C_D = 1$. The real value is about 2, because the base pressure is **below** free stream.

## Related
- [[Flow Separation]], [[Laminar and Turbulent Boundary Layers]], [[Drag Breakdown]]
- [[Ideal vs Real Fluids]] from the fluids course

> [!quote] Source
> Anderson, *Introduction to Flight*, §5.18 Aerodynamics of Cylinders and Spheres, pp. 401–406, and Examples 5.36 to 5.37 ([[Reading List]]) · [[ENG2037 L4 - Viscosity and Stall.pdf#page=27|L4 slides 27–34]]
