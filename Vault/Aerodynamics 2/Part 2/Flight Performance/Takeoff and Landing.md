---
tags: [aero2/performance, aero2/concept]
aliases: [Take-off, Takeoff distance, Landing distance, Ground roll, Rolling resistance, Ground effect phi]
lecture: Part II performance
---
# Takeoff and Landing

Part of [[Flight Mechanics Part 2]] · applies the general equation of motion along the runway · uses [[High-Lift Devices]] and ground effect

## Forces in the ground roll
![[Takeoff Forces.png|500]]
*During the take-off run: thrust forward, drag and rolling friction backward, lift up, weight down.*

The net force forward and the acceleration are
$$F = T - R - D, \qquad a = \frac{F}{W/g}$$

The **rolling resistance** of the wheels on the runway is modelled as a friction coefficient $\mu_r$ times the net force on the wheels:
$$R = \mu_r(W - L)$$
As the aircraft speeds up, lift increases, the wheels carry less load and rolling resistance falls.

Lift and drag as usual:
$$L = \tfrac12\rho_\infty V_\infty^2SC_L, \qquad D = \tfrac12\rho_\infty V_\infty^2S\left(C_{D,0} + \phi\frac{C_L^2}{\pi e AR}\right)$$

## Ground effect
![[Ground Effect Vortices.png|480]]
*Away from the ground the wingtip vortices and downwash are fully developed. Close to the ground, the ground blocks the downwash and weakens the vortices.*

Near the ground, the wake and tip vortices cannot fully develop (the same physics as for a hovering helicopter, [[Disk Loading Power Loading and Ground Effect]]). Downwash is reduced, so **induced drag is reduced**. This is modelled by a factor $\phi < 1$ on the induced drag:
$$\phi = \frac{(16h/b)^2}{1 + (16h/b)^2}$$
where $h$ is the height of the wing above the ground and $b$ the span.

> [!example] Numbers
> A wing at $h = 3$ m with span $b = 30$ m: $16h/b = 1.6$, $\phi = 2.56/3.56 = 0.72$. Induced drag is cut by 28% on the runway.
> At $h = b$ (one span up): $\phi = 256/257 = 0.996$, essentially no effect.

## Take-off: speed, distance and time
The full equation of motion along the runway:
$$F = T - \mu_r(W - L) - D, \qquad a = \frac{F}{W/g}$$

Integrate once for the velocity:
$$V_\infty(t) = \int_0^t \frac{T - \mu_r(W - L) - D}{W/g}\,dt$$
and again for the lift-off distance:
$$s_{LO} = \int_0^{t_{LO}} V_\infty\,dt = \int_0^{t_{LO}}\left(\int_0^t \frac{T - \mu_r(W - L) - D}{W/g}\,dt\right)dt$$

These are **not easy** to solve:
- lift and drag change with velocity (and with height above the ground, through $\phi$),
- the rolling resistance changes with lift,
- thrust changes with velocity and depends on the propulsion type.

In general there is **no closed-form** solution for the speed, distance and time. Approximate and numerical solutions are used. A common approximation evaluates the forces at $0.7V_{LO}$ and assumes constant acceleration, giving
$$s_{LO} \approx \frac{1.44\,W^2}{g\rho_\infty SC_{L,max}\left[T - D - \mu_r(W - L)\right]_{0.7V_{LO}}}$$
with lift-off speed $V_{LO} \approx 1.2V_{stall}$. It shows the main trends: take-off distance grows with $W^2$, falls with higher $C_{L,max}$ (flaps), and grows at high altitude or high temperature (lower $\rho$, lower thrust).

![[Takeoff Force History.png|500]]
*Forces during the take-off run against time: thrust falls slightly, drag grows as V², rolling friction falls as lift builds.*

## Landing
After touchdown the thrust may be set to idle (or reversed). With no thrust:
$$F = -R - D = -\mu_r(W - L) - D, \qquad a = \frac{F}{W/g}$$
$$V_\infty = V_{TD} + \int_0^t \frac{-\mu_r(W - L) - D}{W/g}\,dt, \qquad s_L = \int_0^{t_{stop}} V_\infty\,dt$$
For landing, $\mu_r$ is the **braking** coefficient (much larger than the rolling coefficient), and spoilers are used to dump lift so the brakes work better. Reverse thrust adds a further retarding force.

![[Landing Forces.png|500]]
*Forces after touchdown: drag, braking friction and reverse thrust all decelerate the aircraft.*

## Configurations
![[Lift Curves Takeoff Landing Configs.png|500]]
*Lift curves for cruise, take-off and landing configurations: more flap gives more C_L,max for landing.*

- **Take-off**: moderate flap for a lower lift-off speed without too much drag.
- **Landing**: full flap and slats for the lowest approach speed; the extra drag helps to slow down and steepen the approach ([[High-Lift Devices]]).

Manufacturers publish take-off and landing charts, from which the required runway length is read for given weight, altitude, temperature and wind.

## Related
- [[Level Flight and Climb]] for the general equation along the flight path
- [[High-Lift Devices]]
- Leishman ch. 52, Takeoff and Landing Performance ([[Reading List]])

> [!quote] Source
> [[ENG2037 P2 - Thrust and Power.pdf#page=43|Thrust and power slides 43–52]]
