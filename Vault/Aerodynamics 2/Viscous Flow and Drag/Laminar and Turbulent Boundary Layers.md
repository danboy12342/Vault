---
tags: [aero2/viscous, aero2/concept, aero2/past-exam]
aliases: [Laminar boundary layer, Turbulent boundary layer, Transition, Critical Reynolds number, Re_cr]
lecture: L4
---
# Laminar and Turbulent Boundary Layers

Part of [[Aerodynamics Part 1]] · type of [[Boundary Layers]] · decides [[Skin Friction Drag]] and resistance to [[Flow Separation]]

## Two kinds of viscous flow
- **Laminar**: streamlines are smooth and regular; fluid elements move smoothly along them in layers.
- **Turbulent**: streamlines break up; fluid elements move in an erratic, random way, mixing across the layer.

Osborne Reynolds showed this in 1883 with dye injected into pipe flow: at low speed the dye stays a neat thread, at higher speed it breaks up and fills the pipe.

![[Reynolds Pipe Experiment.png|360]]
*Reynolds' apparatus (1883).*

![[Reynolds Dye Laminar.png|520]]
*Laminar: the dye filament stays intact.*

![[Reynolds Dye Turbulent.png|520]]
*Turbulent: the dye breaks up and mixes.*

## The velocity profiles
This is asked as a 9-mark sketch-and-describe question (2023 Q11b, 2024 Q11c). Learn the picture.

![[Laminar vs Turbulent Profiles.png|380]]
*Laminar and turbulent velocity profiles at the same location. The turbulent profile is fuller and its boundary layer is thicker.*

Points to make in an answer:
1. Both profiles go from $u = 0$ at the wall (no slip) to $u = V_\infty$ at the edge $y = \delta$.
2. The **turbulent profile is fuller**: velocity stays close to $V_\infty$ until very near the wall, then drops sharply. The laminar profile rises more gradually, close to parabolic.
3. So the **slope at the wall is steeper** for turbulent flow: $(du/dy)_{y=0,\,turb} > (du/dy)_{y=0,\,lam}$, and since $\tau_w = \mu(du/dy)_{y=0}$,
$$\tau_{w,\,laminar} < \tau_{w,\,turbulent}$$
4. The **turbulent boundary layer is thicker**: $\delta_{turb} > \delta_{lam}$ at the same $x$ (label both $\delta$s on the sketch).
5. **Particle motion**: laminar, particles follow smooth parallel paths; turbulent, particles follow random paths with eddies that carry high-momentum fluid from the outer flow down towards the wall. That mixing is what makes the profile fuller.

(On the lecture figure, the slopes shown are $dy/du$, the reciprocal, which is why the laminar curve looks steeper in that plot.)

## Consequence 1: friction
Since $\tau_w$ is larger for turbulent flow, **skin friction drag is smaller with a laminar boundary layer**. Numerically, for a flat plate at $Re_L = 10^7$, $C_f$ is about 0.00042 laminar against 0.0030 turbulent, a factor of seven. See [[Skin Friction Drag]].

## Consequence 2: separation
A turbulent boundary layer has higher-energy fluid close to the surface (brought down by mixing). It can push further against an adverse pressure gradient before it stops, so it is **more resistant to separation**. A body with a turbulent boundary layer has a smaller separated region, and so **lower pressure drag** $D_p$. See [[Flow Separation]].

## The great compromise
So which do we want? It depends on what dominates the drag:

![[Slender vs Blunt Body Drag.png|560]]
*For a slender body skin friction dominates, so laminar flow is desirable. For a blunt body pressure drag dominates, so turbulent flow is desirable.*

| Body | Dominant drag | Preferred boundary layer |
| :--- | :--- | :--- |
| Streamlined (aerofoil at low $\alpha$) | Skin friction $D_f$ | Laminar |
| Bluff (sphere, cylinder) | Pressure drag $D_p$ | Turbulent |

This is the question in 2024 Q11b: "how do turbulent boundary layers help reduce form drag?" Answer with mixing, higher near-wall momentum, delayed separation, smaller wake, higher base pressure.

## Transition
In practice we have little control over whether the boundary layer is laminar or turbulent. Nature tends towards turbulence (a turbulent layer has greater entropy). A boundary layer starts laminar at the leading edge, then **transitions** to turbulent at some distance $x_{cr}$.

![[Transition Region on Plate.png|540]]
*Laminar boundary layer, transition region and turbulent boundary layer on a flat plate.*

The **critical Reynolds number** marks transition:
$$Re_{cr} = \frac{\rho_\infty V_\infty x_{cr}}{\mu_\infty}$$
As a general rule, take $Re_{cr} \approx 500{,}000$ for a flat plate in a wind tunnel at sea level unless told otherwise.

> [!example] Transition moves forward as speed rises
> $x_{cr}$ is measured at 0.05 m with $V_\infty = 120$ m/s: $Re_{cr} = \dfrac{1.227 \times 120 \times 0.05}{1.79\times10^{-5}} = 412{,}000$.
> Double the speed to 240 m/s and, for the same $Re_{cr}$, $x_{cr}$ halves to 0.025 m. At flight Reynolds numbers almost the whole wing is turbulent.

### Encouraging earlier transition
You can decrease $x_{cr}$ by:
1. **Surface roughness**, e.g. golf ball dimples. A dimpled ball flies further than a smooth one because its turbulent boundary layer separates later and the wake is smaller.
2. **Free-stream turbulence**, which matters a lot for wind tunnel tests (hence "low-turbulence" tunnels for laminar aerofoil testing).
3. **Adverse pressure gradients**, which promote transition.
4. **Heating** the flow from the surface (heat transfer from solid to fluid amplifies instabilities).

![[Golf Ball Dimples.jpg|420]]
*Dimples trip the boundary layer to turbulent, delaying separation and shrinking the wake.*

![[Vortex Generators on Wing.jpg|420]]
*Vortex generators on a wing do a similar job: they mix high-energy air into the boundary layer to delay separation.*

## Related
- [[Cylinders and Spheres]] for d'Alembert's paradox, the drag crisis and the golf ball
- [[Skin Friction Drag]] for the mixed laminar/turbulent calculation
- [[Aerofoil Stall]] for how turbulence delays stall and raises $c_{l,max}$ with $Re$
- Fluids version: [[Laminar vs Turbulent Flow]]

> [!quote] Source
> [[ENG2037 L4 - Viscosity and Stall.pdf#page=10|L4 slides 10–12]] · [[ENG2037 L4 - Viscosity and Stall.pdf#page=43|L4 slides 43–48]] · Anderson, *Introduction to Flight* §4.15–4.17
