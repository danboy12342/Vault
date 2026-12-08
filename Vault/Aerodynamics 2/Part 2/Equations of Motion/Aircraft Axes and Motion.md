---
tags: [aero2/eom, aero2/concept]
aliases: [Body axes, Pitch roll yaw, Centre of gravity, Six degrees of freedom, Wind axes, Stability axes]
lecture: Part II EoM
---
# Aircraft Axes and Motion

Part of [[Flight Mechanics Part 2]] · start of the Equations of Motion lectures (Dr Tao Zhang) · used in [[Level Flight and Climb]] and [[Control Surfaces]]

## Centre of gravity
The **centre of gravity** (CoG, CG) is the centre of mass of the whole aircraft. It is a **location**: the mass-weighted average of the component positions. For components $i = 1 \dots n$ with masses $m_i$ at position vectors $\mathbf r_i$:
$$\mathbf r_{CG} = \frac{\sum_{i=1}^n m_i\mathbf r_i}{\sum_{i=1}^n m_i}$$

It is convenient (and equivalent) to treat all forces and moments as acting at, or about, the CG. The CG moves as fuel burns and payload changes, which matters a lot for [[Neutral Point and Static Margin|stability]].

## Body axes
A right-handed, orthogonal $xyz$ system is attached to and fixed relative to the aircraft, with its **origin at the CG**:
- $x$: along the fuselage, pointing **forward** towards the cockpit,
- $y$: along the wing, perpendicular to $x$, pointing to **starboard** (right),
- $z$: pointing **downward**, perpendicular to the $xy$ plane.

![[Body Axes.png|480]]
*Body axes with origin at the CG: x forward, y to starboard, z down.*

## Translations and forces

| Axis | Force | Linear velocity | Description |
| :--- | :--- | :--- | :--- |
| $x$ | $X$ | $U$ | Fore and aft |
| $y$ | $Y$ | $V$ | Sideways |
| $z$ | $Z$ | $W$ | Heave (plunge) |

If the air is more or less at rest, the relative free-stream velocity is $\mathbf V_\infty = (U, V, W)$ in body axes. (Here $W$ is a velocity component, not weight; context makes it clear.)

## Rotations and moments

| Axis | Moment | Angular velocity | Motion | Control |
| :--- | :--- | :--- | :--- | :--- |
| $x$ (longitudinal) | $L'$ | $P$ | **Roll** | Ailerons |
| $y$ (lateral) | $M$ | $Q$ | **Pitch** | Elevator |
| $z$ (directional / normal) | $N$ | $R$ | **Yaw** | Rudder |

The rolling moment is written $L'$ to distinguish it from lift $L$.

![[Pitch Roll Yaw.png|560]]
*Pitching about the lateral axis, rolling about the longitudinal axis, yawing about the directional (normal) axis.*

> [!warning] Naming the axes
> The **longitudinal** axis is the $x$ axis, but **longitudinal motion** (and longitudinal stability) means motion in the vertical plane of symmetry: pitch, and changes in $U$ and $W$. Pitch is a rotation **about** the lateral ($y$) axis. Don't mix up "about the axis" and "along the axis".

## Other axis systems
![[Body and Wind Axes.png|440]]
*Body axes (x_b, z_b) and wind (stability) axes (x_s, z_s). The angle between them in the plane of symmetry is the angle of attack α.*

- **Body axes**: attached to and rotate with the aircraft. Not necessarily an inertial frame.
- **Wind (stability) axes**: defined by the direction of the relative wind. Lift and drag are naturally defined in this frame.
- **Ground (earth) axes**: fixed to the earth; treated as inertial if the earth's rotation is ignored.

## Six degrees of freedom
In general an aircraft can translate along and rotate about all three axes: **six degrees of freedom**. The general equations are just Newton's second law: three force equations (translation) and three moment equations (rotation).

![[Six DoF Forces and Moments.png|540]]
*All forces and moments on an aircraft in general flight.*

The forces and moments depend on the motion itself, e.g. $X = f_X(u, \dot u, v, \dot v, w, \dot w, p, \dot p, q, \dot q, r, \dot r)$, which is why the full problem is hard and why later modules spend a lot of time on it.

## Simplifying assumptions for this course
1. **Point mass**: the distributed weight is replaced by the whole weight acting at the CG.
2. **Aerodynamic coefficients**: the aerodynamics is represented by integrated $C_L$ and $C_D$, related through a [[Drag Polar]].
3. **Simplified propulsion**: the engine is described by its thrust (or power) and its [[Range and Endurance Overview|specific fuel consumption]].
4. **The earth is flat** (and non-rotating). Valid for the short ranges and low speeds considered, where curvature and Coriolis effects are tiny compared with aerodynamic forces.

## Related
- [[Level Flight and Climb]]
- [[Turns Pull-ups and Load Factor]]
- [[Control Surfaces]]
- Leishman, *Introduction to Aerospace Flight Vehicles*, chapter on airplane equations of motion ([[Reading List]])

> [!quote] Source
> [[ENG2037 P2 - Equations of Motion.pdf#page=7|EoM slides 7–15]]
