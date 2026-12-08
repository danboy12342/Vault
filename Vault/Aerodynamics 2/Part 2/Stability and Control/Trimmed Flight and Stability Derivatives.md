---
tags: [aero2/stability, aero2/concept, aero2/memorise]
aliases: [Trimmed flight, Trim equilibrium, Trim equations, Stability derivatives, Cm alpha, Pitch stiffness]
lecture: Part II stability
---
# Trimmed Flight and Stability Derivatives

Part of [[Flight Mechanics Part 2]] · uses [[Aircraft Axes and Motion]] and [[Static and Dynamic Stability]] · leads to [[Longitudinal Static Stability]]

## Trim equilibrium
An aircraft is **trimmed** when it is in steady, unaccelerated flight with every force and every moment about the centre of gravity in balance. The lecture writes the trim conditions in the body axes:

$$\sum\mathbf F = 0, \quad\text{i.e. } X = Y = Z = 0 \qquad\qquad \dot U = \dot V = \dot W = 0$$
$$\sum\mathbf M = 0, \quad\text{i.e. } L' = M = N = 0 \qquad\qquad p = q = r = 0$$
$$V = W = 0 \quad (\text{no sideslip or vertical velocity in body axes})$$

![[Trim Equilibrium Forces.png|520]]
*In trim the sum of the forces and the sum of the moments about the aircraft centre of gravity are both zero. Lift acts at the centre of pressure, the tail carries a small load and moment, and the thrust from each engine is split.*

These are the [[Aircraft Axes and Motion|six-degree-of-freedom equations of motion]] with all accelerations and rotation rates set to zero. For straight and level flight they reduce to the familiar $L = W$, $T = D$ ([[Level Flight and Climb]]) **plus the pitching moment condition $M = 0$**, which the force-only analysis in the performance lectures ignores. The pitching moment balance is what fixes the elevator or stabiliser setting.

## Pitching moment about the centre of gravity
The non-dimensional pitching moment about the centre of gravity is
$$C_{M,cg} = \frac{M_{cg}}{\tfrac12\rho_\infty V_\infty^2 S\bar c}$$

If you plot $C_{M,cg}$ against the absolute angle of attack $\alpha_a$ (measured from the zero-lift line), it is approximately a straight line. Two numbers describe it:
- $C_{M,0}$, the value at zero lift ($\alpha_a = 0$).
- The slope $\partial C_{M,cg}/\partial\alpha_a$.

The aircraft is trimmed at the angle $\alpha_e$ where the line crosses zero, $C_{M,cg} = 0$.

![[Pitching Moment Cases.png|440]]
*(a) Trimmed at $\alpha_e$: $C_{M,cg} = 0$. (b) Disturbed nose up ($\alpha_a > \alpha_e$): for a stable aircraft $C_{M,cg}$ becomes negative and pitches the nose back down. (c) Disturbed nose down ($\alpha_a < \alpha_e$): $C_{M,cg}$ becomes positive and pitches the nose back up.*

## Stability derivatives
The aerodynamic forces and moments depend on the angle of attack, the sideslip angle, the translational velocities and the rotation rates. It is useful to know how **sensitive** each force or moment is to a small change in each variable. This sensitivity is expressed through **stability derivatives**: the partial derivative of a particular force or moment with respect to a particular disturbance variable.

Examples:
- $\partial C_M/\partial\alpha$ (written $C_{M_\alpha}$): pitching moment per unit angle of attack. The pitch stiffness, and the key longitudinal derivative.
- $\partial C_L/\partial\alpha$ ($C_{L_\alpha}$): the lift curve slope.
- $\partial C_N/\partial\beta$ ($C_{N_\beta}$): yawing moment per unit sideslip, the directional (weathercock) stiffness.
- $\partial C_{L'}/\partial\beta$ ($C_{l_\beta}$): rolling moment per unit sideslip, the dihedral effect.
- $\partial C_M/\partial q$ ($C_{M_q}$): pitching moment per unit pitch rate, the pitch damping that decides dynamic stability.
- $\partial C_{L_t}/\partial\eta$: tail lift per unit elevator deflection, the control power of the elevator.

In a linearised analysis the moment after a small disturbance is approximated by the first term of a Taylor series, for example $\delta C_M \approx C_{M_\alpha}\,\delta\alpha$. So the **sign** of the derivative tells you immediately whether the moment restores or reinforces the disturbance.

## The longitudinal stability criterion
Take the aircraft trimmed at $\alpha_e$ and disturb it by $\delta\alpha$.

**If $\partial C_M/\partial\alpha < 0$:**
- $\delta\alpha > 0$: $\alpha$ increases, so $C_M$ decreases (nose-down moment), so $\alpha$ decreases. Stabilised.
- $\delta\alpha < 0$: $\alpha$ decreases, so $C_M$ increases (nose-up moment), so $\alpha$ increases. Stabilised.

![[Cm Alpha Stable.png|440]]
*Statically stable: negative slope with positive $C_{M,0}$, trimmed at a positive $\alpha_e$.*

**If $\partial C_M/\partial\alpha > 0$:**
- $\delta\alpha > 0$: $C_M$ increases (nose up), so $\alpha$ increases further. Unstable.
- $\delta\alpha < 0$: $C_M$ decreases (nose down), so $\alpha$ decreases further. Unstable.

![[Cm Alpha Unstable.png|440]]
*Statically unstable: positive slope. Here $C_{M,0}$ is negative so the aircraft can still be trimmed at a positive $\alpha_e$, but any disturbance grows.*

So for positive static longitudinal stability the aircraft needs **both**:
$$\boxed{C_{M,0} > 0 \qquad\text{and}\qquad \frac{\partial C_{M,cg}}{\partial\alpha_a} < 0}$$

The slope condition makes the aircraft stable. The $C_{M,0} > 0$ condition makes it **trimmable at a positive angle of attack**, i.e. at positive lift. A line with negative slope and negative $C_{M,0}$ would only trim at a negative $\alpha_a$, which is inverted flight.

![[Pitching Moment Curves Computed.png|520]]
*Three aircraft trimmed at the same $\alpha_e = 6°$: stable (negative slope, positive $C_{M,0}$), neutral (centre of gravity at the neutral point, zero slope), and unstable (positive slope).*

> [!tip] Why a flying wing needs reflex
> A conventional cambered wing on its own has a negative $C_{M,ac}$, so on its own it cannot satisfy $C_{M,0} > 0$. That is why a conventional aircraft needs a tail (see [[Longitudinal Static Stability]]), and why tailless aircraft use reflexed aerofoils or sweep and twist to get a positive $C_{M,0}$. See [[Aerodynamic Centre]].

## Related
- [[Static and Dynamic Stability]]
- [[Longitudinal Static Stability]]: building $\partial M/\partial\alpha$ from the wing and tail
- [[Neutral Point and Static Margin]]
- [[Control Surfaces]]: elevator and trimmable stabiliser set the trim point

> [!quote] Source
> [[ENG2037 P2 - Control and Stability.pdf#page=12|Control and stability slides 12–17]] · Leishman, *Introduction to Aerospace Flight Vehicles*, stability chapter · Anderson, *Introduction to Flight* §7.5–7.7 ([[Reading List]])
