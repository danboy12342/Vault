---
tags: [aero2/viscous, aero2/concept, aero2/memorise]
aliases: [Types of drag, Profile drag, Parasite drag, Form drag, Total drag]
lecture: L4
---
# Drag Breakdown

Part of [[Aerodynamics Part 1]] · gathers drag from [[Skin Friction Drag]], [[Flow Separation]], [[Induced Drag]] and [[Supersonic Aerofoils and Wave Drag|wave drag]]

## The family tree
Every drag on an aircraft is still just the flow-wise component of the integrated pressure and shear stress ([[Aerodynamic Forces and Moments]]). It is useful to name the parts by their physical cause:

| Drag | Cause | Coefficient | Covered in |
| :--- | :--- | :--- | :--- |
| Skin friction $D_f$ | Wall shear stress in the boundary layer | $c_{d,f}$ | [[Skin Friction Drag]] |
| Pressure (form) $D_p$ | Pressure imbalance due to separation | $c_{d,p}$ | [[Flow Separation]] |
| **Profile** $= D_f + D_p$ | All viscous drag on a 2D section | $c_d$ (from data sheets) | [[Lift Curve and Aerofoil Data]] |
| **Parasite** | Same as profile, but for a 3D body | $C_{D,0}$ (zero-lift drag) | [[Drag Polar]] |
| Induced $D_i$ | Tilt of the force by downwash from tip vortices (a pressure drag) | $C_{D,i} = C_L^2/(\pi e AR)$ | [[Induced Drag]] |
| Wave $D_w$ | Pressure rise through shock waves | $c_{d,w}$ | [[Supersonic Aerofoils and Wave Drag]] |

![[Drag Breakdown Tree.png|560]]
*Part II breakdown of total aircraft drag into the main wing and everything else, each split into its sources.*

## How the parts add up
**Aerofoil, subsonic:**
$$c_d = c_{d,f} + c_{d,p}$$

**Finite wing, subsonic:**
$$C_D = c_d + \frac{C_L^2}{\pi e AR}$$
(The induced drag of an infinite wing is zero.)

**Aerofoil, transonic or supersonic:**
$$c_d = c_{d,f} + c_{d,p} + c_{d,w}$$
The profile part $c_{d,f} + c_{d,p}$ stays fairly constant with Mach number; the wave part takes over above the drag divergence Mach number ([[Drag Divergence]]).

**Whole aircraft (Part II):**
$$C_D = C_{D,0} + kC_L^2, \qquad k = \frac{1}{\pi e AR}$$
where $C_{D,0}$ collects all the zero-lift (parasite) drag of wing, fuselage, tail, nacelles, etc.

## How big is each part?
For a streamlined aerofoil at low $\alpha$ with attached flow, nearly all the profile drag is **skin friction**. As $\alpha$ increases, separation starts at the trailing edge and the **pressure drag share grows**.

The tutorials quantify this by comparing a flat-plate friction estimate with the measured $c_d$:

| Case | Friction share of $c_d$ | Tutorial |
| :--- | :--- | :--- |
| NACA 2412, $\alpha = 0$, fully turbulent | about 100% (no pressure drag) | Q31 |
| NACA 2412, $\alpha = 6^\circ$, fully turbulent | about 80%, so 20% is pressure drag | Q32 |
| NACA 2412, $\alpha = 0$, transition at $Re_{cr} = 5\times10^5$ | about 93% | Q33 |
| NACA 2415, $Re = 9\times10^6$, mixed | about 86% | Q35 |
| NACA 64-210 laminar section, all laminar | about 22% | Q40 |

The lesson from Q32: the rapid rise of $c_d$ with $\alpha$ is **pressure drag** from growing separation, not friction. The lesson from Q40: a fully laminar flat-plate estimate badly underestimates real drag, because the layer does not stay laminar.

## Bluff vs streamlined
For a bluff body (cylinder, sphere, flat plate normal to the flow), almost all the drag is pressure drag. Tutorial Q30 shows the simplest model: a flat plate normal to the flow, with stagnation pressure on the front and free-stream pressure on the back, gives
$$D = (p_0 - p_\infty)S = q_\infty S \quad\Rightarrow\quad C_D = 1$$

## Related
- [[Cylinders and Spheres]] for d'Alembert's paradox, the drag crisis and the golf ball
- [[Drag Polar]] for how Part II models total drag
- [[Thrust Required]] for why $C_{D,0}$ dominates at high speed and $C_{D,i}$ at low speed

> [!quote] Source
> [[ENG2037 L4 - Viscosity and Stall.pdf#page=33|L4 slide 33]] · [[ENG2037 L6 - Compressible Flows.pdf#page=48|L6 slide 48]] · [[ENG2037 P2 - Thrust and Power.pdf#page=8|Part II thrust and power slide 8]] · Anderson, *Introduction to Flight* §5.12 Summary of Airfoil Drag
