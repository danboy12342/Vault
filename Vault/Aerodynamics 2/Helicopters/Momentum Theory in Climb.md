---
tags: [aero2/helicopters, aero2/derivation]
aliases: [Vertical climb, Climb induced velocity, vi/vh]
lecture: L7
---
# Momentum Theory in Climb

Part of [[Aerodynamics Part 1]] · extends [[Momentum Theory in Hover]] to a vertical climb at speed $v_c$

## Setting up
The rotor now climbs vertically at $v_c$. In the rotor's frame, air approaches from above at $v_c$, passes through the disk at $v_c + v_i$, and leaves far downstream at $v_c + v_\infty$ (where $v_\infty$ is now the velocity **added** to the air far downstream).

## Derivation
**Bernoulli above the disk:**
$$p_\infty + \tfrac12\rho v_c^2 = p_i + \tfrac12\rho(v_c + v_i)^2$$

**Bernoulli below the disk:**
$$p_i + \Delta p + \tfrac12\rho(v_c + v_i)^2 = p_\infty + \tfrac12\rho(v_c + v_\infty)^2$$

**Thrust** = mass flow rate × change in velocity:
$$F_T = \rho A(v_c + v_i)v_\infty$$

Combining as in the hover case again gives $v_\infty = 2v_i$, so
$$F_T = 2\rho A(v_c + v_i)v_i \quad\Rightarrow\quad \frac{F_T}{2\rho A} = (v_c + v_i)v_i$$

The left side is $v_h^2$ (the hover induced velocity for the same thrust):
$$\boxed{v_h^2 = (v_c + v_i)\,v_i}$$

## Solving for $v_i$
This is a quadratic in $v_i$: $v_i^2 + v_c v_i - v_h^2 = 0$. Take the positive root and divide by $v_h$:
$$\boxed{\frac{v_i}{v_h} = -\frac{v_c}{2v_h} + \sqrt{\left(\frac{v_c}{2v_h}\right)^2 + 1}}$$

![[Induced Velocity in Climb.png|540]]
*Induced velocity ratio and power ratio against climb ratio v_c/v_h, from the formula above.*

**The induced velocity decreases as the climb speed increases**, tending to zero for large climb rates. The lecture plot shows the same for a hover induced velocity of 10 m/s.

### Small climb rates
For slow climbs the square root can be expanded (Seddon and Newman eq. 2.29):
$$\frac{v_i}{v_h} \approx 1 - \frac12\frac{v_c}{v_h} + \frac18\left(\frac{v_c}{v_h}\right)^2$$
Keep only the first two terms for $v_c/v_h$ up to about 0.2; the three-term version is good up to about 1. Beyond that, use the exact formula.

Physically: once the rotor is climbing, more air arrives at the disk every second, so the same thrust (the same momentum per second) needs a smaller velocity change. That is why the induced velocity falls.

## Power in climb
The ideal power is the thrust times the velocity through the disk:
$$P = F_T(v_c + v_i)$$
Dividing by the hover power $F_T v_h$:
$$\frac{P}{P_h} = \frac{v_c}{v_h} + \frac{v_i}{v_h}$$
So climbing costs more power than hovering, but **less** than "hover power plus $F_T v_c$" because the induced part falls. For large climb rates, $P \to F_T v_c$: just the rate of gain of potential energy.

> [!example] Numbers
> $v_h = 10$ m/s, climb at $v_c = 5$ m/s: $v_c/(2v_h) = 0.25$, $v_i/v_h = -0.25 + \sqrt{0.0625 + 1} = 0.781$, so $v_i = 7.8$ m/s.
> Power ratio: $P/P_h = 0.5 + 0.781 = 1.28$. A 5 m/s climb needs 28% more power than hover, not 50%.

## Describing a climb (2023 Q13e)
With diagrams, describe the streamlines, pressure and velocity through the disk in a vertical climb, out of ground effect:
- **Streamlines:** the slipstream still contracts, but less than in hover, because the air already arrives at $v_c$.
- **Velocity:** $v_c$ far above, $v_c + v_i$ at the disk, $v_c + 2v_i$ far below; continuous through the disk.
- **Static pressure:** falls below $p_\infty$ approaching the disk, jumps by $\Delta p = F_T/A$ at the disk, then recovers to $p_\infty$ in the wake.

## Related
- [[Vertical Descent Vortex Ring and Autorotation]] for what happens when $v_c$ goes negative
- [[Blade Element Theory]] (the inflow factor $\lambda$ includes $v_c$)
- [[Momentum Theory in Hover]]
- [[Disk Loading Power Loading and Ground Effect]]

> [!quote] Source
> [[ENG2037 L7 - Helicopters.pdf#page=12|L7 slides 12–14]] · Seddon and Newman, *Basic Helicopter Aerodynamics*, ch. 2
