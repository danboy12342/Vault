---
tags: [aero2/stability, aero2/concept, aero2/bookwork]
aliases: [Stability, Static stability, Dynamic stability, Longitudinal stability, Lateral stability, Directional stability, Trim]
lecture: Part II stability
---
# Static and Dynamic Stability

Part of [[Flight Mechanics Part 2]] · uses [[Aircraft Axes and Motion]] · followed by [[Control Surfaces]], [[Trimmed Flight and Stability Derivatives]] and [[Longitudinal Static Stability]]

## What stability means for an aircraft
**Stability** is the aircraft's tendency to **remain in, or return to, a prescribed trimmed flight condition after it is disturbed**. The disturbance may be a gust, turbulence, or a brief control input.

**Trim** (trimmed flight) is the equilibrium state: all forces and all moments on the aircraft sum to zero, so it flies steadily without the pilot holding the controls. Stability is a question about what happens **after** the aircraft is knocked away from trim.

- An aircraft is **stable** if it keeps, or returns to, the flight condition the pilot intended, even with gusts or other disturbances.
- It is **unstable** if it diverges from that condition when disturbed.

Most aircraft are designed to be inherently stable, so an average pilot can fly them safely with modest control effort. Two related words come up:
- **Workload**: how easy or difficult the aircraft is to fly.
- **Control**: the pilot's (or autopilot's) ability to command changes in attitude or flight path.

Stability and controllability are closely linked and pull in opposite directions. A very stable aircraft resists disturbances but also resists the pilot, so it feels heavy and sluggish. A marginally stable aircraft is agile but tiring to fly. Fighter aircraft are often deliberately unstable and rely on a computer to stabilise them (see [[Control Surfaces]]).

![[Aircraft Axes and Controls.png|520]]
*The body axes, the three rotations, and the control surfaces that produce them. Stability is assessed separately about each axis.*

## Static stability
**Static stability** asks only about the **initial tendency** immediately after a disturbance: do the forces and moments created by the disturbance push the aircraft back towards trim, away from it, or neither?

The classic analogy is a ball on a surface:

![[Ball Stability Analogy.png|420]]
*(a) Ball in a bowl: displaced, gravity pushes it back, so it is statically stable. (b) Ball on a hill: displaced, gravity pushes it further away, so it is statically unstable. (c) Ball on a flat surface: displaced, no force acts, so it is neutrally stable and stays wherever it is put.*

| Case | Restoring moment after a disturbance | Example in pitch |
| :--- | :--- | :--- |
| Statically stable | Opposes the disturbance, back towards trim | Nose pitched up by a gust produces a nose-down moment |
| Statically unstable | Reinforces the disturbance | Nose pitched up produces a further nose-up moment |
| Neutrally stable | Zero | Nose pitched up, stays pitched up |

For pitch, this is decided by the sign of the slope $\partial C_M/\partial\alpha$ of the pitching moment curve about the centre of gravity. Stable needs $\partial C_M/\partial\alpha < 0$. See [[Longitudinal Static Stability]].

## Dynamic stability
**Dynamic stability** asks about the **whole time history** of the motion after a disturbance: as the aircraft tries to return, does the motion die away, keep going, or grow?

![[Oscillation Types.png|560]]
*Lecture figure: three possible histories for a statically stable aircraft. Positive dynamic stability (oscillation dies out), negative dynamic stability (oscillation grows), and neutral dynamic stability (oscillation continues at constant amplitude).*

![[Static vs Dynamic Responses.png|560]]
*The same idea with aircraft sketches: (a) statically and dynamically stable, (b) statically stable but dynamically unstable, (c) statically stable and dynamically neutral.*

The key relationships between the two:
- A system can be **statically stable and dynamically stable**, or **statically stable and dynamically unstable**. Static stability gives a restoring moment, but if there is too little damping the aircraft overshoots by more each time.
- If a system is **statically unstable**, it must also be **dynamically unstable**. There is no restoring moment at all, so the motion can only grow.

So static stability is **necessary but not sufficient** for dynamic stability.

![[Stability Response Types Computed.png|620]]
*Idealised responses of a disturbance (for example $\delta\alpha$) against time for the possible combinations. The top row are oscillatory responses of statically stable aircraft with positive, negative and zero damping. The bottom row shows a heavily damped return, divergence when statically unstable, and the neutral case that stays displaced.*

> [!tip] Exam phrasing
> Static stability: "the initial tendency to return to equilibrium after a disturbance."
> Dynamic stability: "the time history of the motion after a disturbance; whether the motion eventually returns to equilibrium."
> Then give the one-line link: statically unstable implies dynamically unstable, but not the other way round.

## Longitudinal, lateral and directional stability
Stability is split by the axis of the disturbed motion, using the [[Aircraft Axes and Motion|body axes]]:

| Type | Motion | Axis of rotation | Main stabilising surface |
| :--- | :--- | :--- | :--- |
| **Longitudinal** | Pitch and angle of attack | $y$ (lateral) axis | Horizontal tailplane |
| **Lateral** | Roll and sideways (lateral) motion | $x$ (longitudinal) axis | Wing dihedral, wing sweep |
| **Directional** | Yaw and sideslip | $z$ (vertical) axis | Vertical fin |

The naming catches people out: **longitudinal** stability is about rotation **about the lateral axis** (pitch), and **lateral** stability is about rotation about the longitudinal axis (roll). The name refers to the plane of the motion, not the axis.

The course concentrates on **static longitudinal stability**, worked through in [[Longitudinal Static Stability]] and [[Neutral Point and Static Margin]].

## Related
- [[Control Surfaces]]: how the pilot trims and controls the aircraft
- [[Trimmed Flight and Stability Derivatives]]: equilibrium equations and the sensitivity derivatives
- [[Longitudinal Static Stability]]
- [[Aircraft Axes and Motion]]

> [!quote] Source
> [[ENG2037 P2 - Control and Stability.pdf#page=4|Control and stability slides 4–9]] · Leishman, *Introduction to Aerospace Flight Vehicles*, chapter on aircraft stability ([[Reading List]])
