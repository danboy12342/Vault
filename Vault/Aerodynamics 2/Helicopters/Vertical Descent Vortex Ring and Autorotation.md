---
tags: [aero2/helicopters, aero2/bookwork, aero2/concept]
aliases: [Vortex ring state, VRS, Autorotation, Windmill brake state, Turbulent wake state, Descent, Settling with power]
lecture: L7 Helicopters (extension from Seddon and Newman ch. 2.7 to 2.9)
---
# Vertical Descent, Vortex Ring and Autorotation

Part of [[Aerodynamics Part 1]] · extends [[Momentum Theory in Climb]] to negative climb rates

> [!note] Beyond the lectures
> The lectures stop at hover and climb. Seddon and Newman ch. 2 carries the same momentum analysis into descent, where it breaks down, and that breakdown explains two things every helicopter pilot is trained on: the vortex ring state and autorotation. Good context, unlikely to be examined in detail.

## Momentum theory in descent
In a descent at speed $v_d$, the air approaches the rotor **from below**. It slows by $v_i$ at the disk and by $2v_i$ far above, where the wake now forms. Slowing down upward-moving air is the same as giving it downward momentum, so the rotor still produces upward thrust.

The same Bernoulli-above, Bernoulli-below, momentum argument as in climb gives again $v_\infty = 2v_i$ and
$$F_T = 2\rho A(v_d - v_i)v_i$$
Compare climb: $F_T = 2\rho A(v_c + v_i)v_i$.

Dividing by the hover result $F_T = 2\rho Av_h^2$ and writing climb as positive, $\bar V_C = v_c/v_h$ and $\bar V_i = v_i/v_h$:
$$\text{climb: }(\bar V_C + \bar V_i)\bar V_i = 1, \qquad \text{descent: }(\bar V_C + \bar V_i)\bar V_i = -1$$

## Where it breaks
Momentum theory needs a single, well-defined streamtube with the flow going **one way** all along it: down through the disk in climb, up through it in fast descent. The descent equation can't be continued back to hover: put $v_d = 0$ and it gives $F_T = -2\rho Av_i^2$, a negative thrust.

Requiring the flow direction to be the same far upstream, at the disk and far downstream restricts the valid solutions to
- climb and hover: $v_c/v_h \ge 0$,
- fast descent: $v_c/v_h \le -2$.

**In between, $-2 < v_c/v_h < 0$, there is no streamtube and momentum theory gives no answer.**

![[Induced Velocity Climb and Descent.png|580]]
*Induced velocity across the whole range of vertical flight. Momentum theory covers climb (right) and the windmill brake state (far left). The shaded region needs measured data; the dashed curve is an empirical fit.*

## The four flow states
Going from a fast climb to a fast descent, the flow through the rotor passes through four states:

| State | $v_c/v_h$ | What the flow does |
| :--- | :--- | :--- |
| **Normal working** | $\ge 0$ | Hover and climb. Clean downward streamtube; momentum theory works. |
| **Vortex ring** | about $0$ to $-1.5$ | Descent speed similar to the downwash. The wake can't get away from the rotor, so the tip vortices pile up into a ring around the disk. Air recirculates down through the middle and back up outside. |
| **Turbulent wake** | about $-1.5$ to $-2$ | Mean flow through the disk is roughly zero, then upward. Flow behind the rotor is like the wake of a flat plate. |
| **Windmill brake** | $\le -2$ | Clean upward streamtube. The rotor slows the air down and extracts energy from it, like a windmill. Momentum theory works again. |

## The vortex ring state
In slow vertical descent, the downwash the rotor induces is matched by the upward flow from the descent. The vorticity in the wake stays close to the disk instead of being carried away. It collects around the rotor, then periodically breaks away, and the process restarts. That gives:
- high-frequency vibration from the blades passing through the vortices, plus low-frequency shaking from the periodic release,
- poor control response,
- **a rise in power required** in the vortex ring region, the opposite of the general trend that descent needs less power. Seddon puts this down to blade sections stalling during the violent vortex shedding.

The induced velocity rises to about **twice the hover value** in the vortex ring state, then drops steeply towards the hover value as the descent rate increases.

> [!warning] Why it matters
> A near-vertical, slow approach to land, at high weight and on a hot day (so with little power margin), can put the rotor into the vortex ring state just when the pilot is asking for more thrust. Adding collective makes it worse because it strengthens the ring. The cure is to fly out of it with forward speed so the wake is swept away. This is why approaches are flown with forward speed and a moderate descent rate.

## Autorotation
Add profile power to the induced and climb power. In descent the climb term is negative:
$$P = F_T(v_i - v_d) + P_P$$
This can reach **zero**: the rotor needs no engine power at all. Setting $P = 0$:
$$v_d = v_i + \frac{P_P}{F_T}$$
This is **autorotation**. The upward flow through the rotor drives it round, the way air drives a windmill, while the rotor still produces enough thrust to support the helicopter. If the engine fails, the pilot lowers the collective to keep rotor speed up and the helicopter descends steadily under a spinning rotor, then uses the stored rotor energy to flare and cushion the landing.

The descent rate in autorotation scales with $v_i$, and so with the **disk loading** ([[Disk Loading Power Loading and Ground Effect]]). A safe autorotation needs a low enough descent rate, so this sets a **minimum rotor size** for a given weight.

**Ideal autorotation** is where $v_c + v_i = 0$: no net flow through the disk, so no induced power at all. On the measured curve this is at about $v_c/v_h \approx -1.7$; real autorotation, which also has to supply the profile power, is at about $-1.8$.

## The rotor as a parachute
In the turbulent wake state the rotor behaves like a solid disk. Treat it as a flat plate with drag $D = \tfrac12\rho v_c^2AC_D$ and set this equal to the hover thrust $2\rho Av_h^2$:
$$C_D = \frac{4}{(v_c/v_h)^2}$$
- At ideal autorotation, $v_c/v_h = 1.7$: $C_D = 1.38$, close to a solid flat plate.
- At real autorotation, $v_c/v_h = 1.8$: $C_D = 1.23$, close to a **parachute**.

So in vertical autorotation the rotor acts like a parachute of the same diameter.

> [!example] Autorotation descent rate for the Alouette
> From [[Ex - Alouette Hover (2025 Q13e)]], $v_h = 9.39$ m/s. Vertical autorotation at $v_d \approx 1.8v_h$ gives about **17 m/s**, around 3,300 ft/min. That is why real autorotations are flown with forward speed, which cuts the descent rate by a factor of two or more.

## Related
- [[Momentum Theory in Climb]] for the positive branch
- [[Rotor Coefficients and Figure of Merit]] for profile power
- [[Disk Loading Power Loading and Ground Effect]]
- [[Wingtip Vortices and Downwash]] for the fixed-wing vortex system

> [!quote] Source
> Seddon and Newman, *Basic Helicopter Aerodynamics* (3rd ed., 2011), ch. 2.7 to 2.10 ([[Reading List]])
