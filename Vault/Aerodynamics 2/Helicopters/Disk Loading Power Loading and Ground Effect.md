---
tags: [aero2/helicopters, aero2/concept, aero2/memorise]
aliases: [Disk loading, Power loading, Ground effect, IGE, OGE, Hover efficiency]
lecture: L7
---
# Disk Loading, Power Loading and Ground Effect

Part of [[Aerodynamics Part 1]] · design parameters that follow from [[Momentum Theory in Hover]]

## Disk loading
$$\boxed{DL = \frac{F_T}{A}}$$
Thrust per unit disk area. Usually in N/m², sometimes given directly in kgf/m².

From momentum theory, $v_h = \sqrt{DL/(2\rho)}$ and the ideal hover power is
$$P = F_T v_h = F_T\sqrt{\frac{DL}{2\rho}}$$
So for a given weight, **higher disk loading needs more power to hover**. High disk loading is less efficient. A large, lightly loaded rotor moves a lot of air slowly, which is cheaper than moving a little air quickly (the same reason high-bypass turbofans are efficient).

| Helicopter | Disk loading |
| :--- | :--- |
| Robinson R22 (light, two-seat) | 137.3 N/m² |
| Alouette III | about 216 N/m² |
| CH-47 Chinook (heavy lift) | 421.8 N/m² |

Disk loading is also the reason downwash under a heavy helicopter is so violent: $v_\infty = 2v_h$ grows with $\sqrt{DL}$.

## Power loading
$$\boxed{PL = \frac{F_T}{P}}$$
Thrust per unit power from the engine(s), in N/W or kN/kW. It is a measure of **hover efficiency**: a more efficient helicopter needs less power to generate the hover thrust, so has a higher power loading.

Combining with the ideal power: $PL_{ideal} = F_T/(F_T v_h) = 1/v_h$. Lower disk loading means lower $v_h$ and higher power loading, so the two are linked: **low disk loading gives high power loading**.

## Ground effect
When hovering near the ground, the wake below the rotor cannot fully develop because the surface is in the way.

![[Ground Effect Wake.png|360]]
*Rotor wake in ground effect: the downwash is turned outward by the ground.*

![[In and Out of Ground Effect.gif|560]]
*Out of ground effect (left): large tip vortices, high induced flow, higher blade pitch needed. In ground effect (right): reduced induced flow and smaller tip vortices.*

The effect is transmitted back up to the rotor disk:
1. The **induced velocity at the disk is reduced**: less downwash.
2. The blade sections see a **reduced induced angle**, so for the same pitch the effective angle of attack is higher, and the **lift vector becomes more vertical** (less of it is tilted back as induced drag).

![[Ground Effect Blade Forces.gif|560]]
*Blade forces out of and in ground effect.*

Remember for hover: $F_T = 2\rho A v_i^2$ and $P = F_T v_i$. If ground effect lowers $v_i$ for a given thrust, the power falls. So:
- **less power is needed to hover**, or equivalently **more weight can be lifted** for the same power,
- landings are **cushioned**.

The effect is significant within about one rotor diameter of the ground and fades above that. Fixed-wing aircraft feel the same thing on take-off and landing as a reduction in induced drag, which Part II models with the factor $\phi$ ([[Takeoff and Landing]]).

### How big is the effect?
Seddon and Newman model the ground with an **image** wake: a mirror-image vortex system below the ground with opposite rotation, which makes the vertical velocity zero at the surface (the same trick as the method of images in potential flow).
- At a rotor height of about $0.4R$ (typical at lift-off), the **induced power falls to about half** of its out-of-ground-effect value. Induced power is about two-thirds of total, so total power falls by about a third.
- By a height of $2R$ (one diameter) the effect has almost gone.

Cheeseman and Bennett's simple formula for the thrust available **at the same power**:
$$\frac{T_{IGE}}{T_{OGE}} = \frac{1}{1 - \left(\dfrac{R}{4Z}\right)^2}$$
where $Z$ is the rotor height above the ground.

![[Ground Effect Thrust Ratio.png|500]]
*Cheeseman and Bennett: thrust in ground effect relative to out of ground effect at the same power. A third more thrust at Z/R = 0.5, under 2% at Z/R = 2.*

This is why helicopter performance charts quote two hover ceilings, **IGE** (in ground effect) and **OGE**, and why some early under-powered helicopters could only hover close to the ground.

> [!note] Brownout
> Near the ground the spreading wake can lift dust, sand or snow, which gets sucked back through the rotor and engulfs the aircraft. The pilot loses sight of the ground just before touching down. Seddon and Newman show a V-22 descending into its own dust cloud.

## Related
- [[Momentum Theory in Hover]]
- [[Rotor Basics and Torque]]
- [[Ex - Alouette Hover (2025 Q13e)]]
- [[Vertical Descent Vortex Ring and Autorotation]] (disk loading sets the autorotation descent rate)

> [!quote] Source
> [[ENG2037 L7 - Helicopters.pdf#page=15|L7 slides 15–19]] · Seddon and Newman ch. 2.13 to 2.14 ([[Reading List]])
