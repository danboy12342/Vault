---
tags: [aero2/eom, aero2/derivation, aero2/memorise]
aliases: [Straight and level flight, Steady climb, Rate of climb, Thrust angle, Flight path angle, Trim forces]
lecture: Part II EoM
---
# Level Flight and Climb

Part of [[Flight Mechanics Part 2]] · applies Newton's second law with the [[Aircraft Axes and Motion|point-mass assumptions]] · the basis of [[Thrust Required]]

## Straight and level flight
In **trimmed** level flight, all forces and moments are in perfect balance:
$$\sum X = \sum Y = \sum Z = 0, \qquad \sum L' = \sum M = \sum N = 0$$

Simplify to 2D and put all forces at the CG (moments are dealt with later in [[Longitudinal Static Stability]]).

![[Level Flight Forces.png|520]]
*Lift, weight, drag and net thrust in level flight, with the thrust line inclined at ε to the flight path.*

The thrust line is generally **not** exactly along the flight path (engine installation, incidence of the nacelles), so let it make an angle $\epsilon$ with the flight path.

**Horizontal** (along the flight path):
$$T\cos\epsilon - D = 0$$
**Vertical:**
$$L + T\sin\epsilon - W = 0$$

If $\epsilon = 0$:
$$\boxed{T = D, \qquad L = W}$$

These two simple equations are the starting point of all of [[Thrust Required]] and [[Power Required]].

The moments still need handling: $\sum L' = \sum M = \sum N = 0$. The lecture's worked example shows how wing and tail lift must be arranged so that the pitching moment about the CG is zero, see [[Ex - Level Flight Trim with Tail Load]].

## Steady climb
Now the aircraft climbs in a straight line at constant speed, with **flight path angle** $\gamma$ above the horizontal.

![[Climb Forces.png|520]]
*Forces in a steady climb. Weight now has a component along the flight path. The angle between W and the normal to the flight path is also γ.*

Should we resolve in earth axes or along and perpendicular to the flight path? The flight path is simpler, because lift and drag are defined relative to it.

**Parallel to the flight path:**
$$\boxed{T\cos\epsilon - D - W\sin\gamma = 0}$$
**Perpendicular to the flight path:**
$$\boxed{L + T\sin\epsilon - W\cos\gamma = 0}$$

**Rate of climb** (vertical speed):
$$\boxed{V_c = V_\infty\sin\gamma}$$

### What the climb equations tell you
With $\epsilon = 0$: $T - D = W\sin\gamma$, so
$$\sin\gamma = \frac{T - D}{W}, \qquad V_c = V_\infty\frac{T - D}{W} = \frac{TV_\infty - DV_\infty}{W} = \frac{P_A - P_R}{W}$$
The rate of climb is the **excess power** divided by the weight. That links directly to the power curves in [[Power Required]] and [[Thrust and Power Available]]: maximum rate of climb occurs where $P_A - P_R$ is greatest.

![[Power Available and Required Computed.png|500]]
*Excess power (vertical arrows) for the T-41A at sea level and 10,000 ft. At sea level the maximum is about 134 hp, giving a best rate of climb of about 25 ft/s (1,500 ft/min) at around 110 ft/s.*

Note also $L = W\cos\gamma < W$ in a climb: the wing carries slightly **less** than the weight, because the thrust is supporting part of it.

## The general case
For a general curved flight path in the vertical plane:

**Along the flight path** (tangential acceleration):
$$\frac{W}{g}\frac{dV_\infty}{dt} = T\cos\epsilon - D - W\sin\gamma$$

**Perpendicular to the flight path** (centripetal acceleration, path radius $R_v$):
$$\frac{W}{g}\frac{V_\infty^2}{R_v} = L + T\sin\epsilon - W\cos\gamma$$
With a bank angle $\phi$ the perpendicular force becomes $L\cos\phi + T\sin\epsilon\cos\phi - W\cos\gamma$.

Every case in the course is a special case of these two:

| Case | Conditions | Result |
| :--- | :--- | :--- |
| Level flight | $\gamma = 0$, $dV/dt = 0$, $R_v \to \infty$ | $T = D$, $L = W$ |
| Steady climb | $dV/dt = 0$, $R_v \to \infty$ | $T = D + W\sin\gamma$, $L = W\cos\gamma$ |
| Pull-up | $\gamma = 0$ at the bottom of the loop | $L - W = \dfrac{W}{g}\dfrac{V^2}{R_v}$ |
| Level turn | see [[Turns Pull-ups and Load Factor]] | $L\cos\phi = W$ |

## Related
- [[Turns Pull-ups and Load Factor]]
- [[Thrust Required]]
- [[Ex - Level Flight Trim with Tail Load]]

> [!quote] Source
> [[ENG2037 P2 - Equations of Motion.pdf#page=16|EoM slides 16–26]]
