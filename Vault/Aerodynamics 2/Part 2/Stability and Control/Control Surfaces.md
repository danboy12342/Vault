---
tags: [aero2/stability, aero2/concept, aero2/bookwork]
aliases: [Control surfaces, Elevator, Ailerons, Rudder, Trim tab, Trimmable stabiliser, Fly-by-wire, Canard]
lecture: Part II stability
---
# Control Surfaces

Part of [[Flight Mechanics Part 2]] · uses [[Aircraft Axes and Motion]] · needed for [[Trimmed Flight and Stability Derivatives]] and [[Longitudinal Static Stability]]

## Why control surfaces exist
An aircraft needs two things from its moving surfaces:
1. **Trim**: forces and moments that balance the aircraft in a chosen steady flight condition, so that all moments about the centre of gravity are zero.
2. **Control**: forces and moments that move the aircraft from one condition to another when the pilot asks.

Both are achieved the same way. Deflecting a hinged surface at the trailing edge of a wing or tail changes its **camber**, which shifts its lift curve (the zero-lift angle moves) and changes the lift it makes at a given angle of attack. Because each surface sits a long way from the centre of gravity, a small change of lift produces a large **moment**. That is the same physics as a [[High-Lift Devices|flap]], used on a smaller surface with a long moment arm.

![[Control Surfaces Trim.png|560]]
*The flight controls: elevators, ailerons and rudder, with their trim tabs. Together they provide the forces and moments to create a trimmed flight condition.*

## The primary flight controls
| Surface | Location | Deflection | Moment | Motion | Axis |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Elevator** | Trailing edge of the horizontal tail | Both up or both down | Pitching moment $M$ | Pitch, $q$ | $y$ |
| **Ailerons** | Outboard trailing edge of each wing | Differential: one up, one down | Rolling moment $L'$ | Roll, $p$ | $x$ |
| **Rudder** | Trailing edge of the vertical fin | Left or right | Yawing moment $N$ | Yaw, $r$ | $z$ |

![[Primary Control Surfaces.png|520]]
*Primary control surfaces on a conventional transport aircraft.*

**Elevator.** Pulling the stick back raises the elevator (trailing edge up). That reduces the tail's camber and gives a **downward** change in tail lift. Since the tail is behind the centre of gravity, a downward tail force produces a **nose-up** pitching moment. Pushing the stick forward does the opposite.

![[Elevator Pitch.png|440]]
*Elevator up gives a downward tail force and a nose-up pitch.*

**Ailerons.** Moving the stick right raises the right aileron and lowers the left. The left wing gains lift and the right wing loses it, so the aircraft rolls right. The down-going aileron also makes more induced drag, which yaws the nose the wrong way (adverse yaw); this is corrected with rudder.

![[Aileron Roll.png|440]]
*Differential aileron deflection rolls the aircraft.*

**Rudder.** Pushing the right pedal moves the rudder trailing edge right. The fin then makes a side force to the left, which acts behind the centre of gravity and yaws the nose to the right.

![[Rudder Yaw.png|440]]
*Rudder deflection yaws the aircraft.*

## Sign conventions
The course uses the standard notation for moments and rotations, in the [[Aircraft Axes and Motion|body axes]]:

![[Sign Convention Table.png|520]]
*Moments, coefficients, angles and rates about each axis. $L$ (written $L'$ in the EoM lecture to avoid confusion with lift) is roll, $M$ is pitch, $N$ is yaw. Positive pitch is nose up.*

The elevator deflection is usually written $\eta$ in the stability lecture (and $\delta_e$ in many textbooks). Its effect on tail lift is measured by the derivative $\partial C_{L_t}/\partial\eta$, which appears in the tail-lift expression of [[Longitudinal Static Stability]].

## Trimming devices
Holding a control surface away from neutral for a whole cruise would be tiring, so aircraft have ways to remove the stick force:

- **Trim tabs.** Small hinged tabs on the trailing edge of the elevator, aileron or rudder. Deflecting the tab one way pushes the main surface the other way and holds it there aerodynamically, so the pilot can let go of the controls.
- **Trimmable horizontal stabiliser.** On most airliners the whole horizontal tailplane can be rotated by a jackscrew to change its incidence. This is far more powerful than a tab, and is needed because the centre of gravity moves a long way as fuel is burned and passengers move. The elevator is then left near neutral for manoeuvring.

![[Trimmable Stabiliser.png|440]]
*The root of the trimmable horizontal stabiliser on an Embraer ERJ-170. The whole surface pivots to retrim the aircraft as the centre of gravity and speed change.*

## Tail configurations
The horizontal stabilising surface can be behind the wing (conventional, aft tail) or ahead of it (canard). Both can make an aircraft statically stable, provided the centre of gravity is in the right place.

![[Aft Tail Configuration.png|500]]
*Aft tail: the tailplane sits behind the wing at a negative incidence and makes a small download, giving a positive $C_{M,0}$. If it is large enough to overcome the wing's negative $C_{M,ac}$, the aircraft can be trimmed at positive lift and is statically stable.*

![[Canard Configuration.png|500]]
*Canard: the surface sits ahead of the wing and carries positive lift. It gives a positive moment in a similar way, but it stalls first, interferes with the flow over the main wing, and is less common on transport aircraft.*

## Other surfaces and fly-by-wire
Beyond the three primary controls, modern aircraft have **secondary** surfaces: flaps and slats for low-speed lift ([[High-Lift Devices]]), spoilers that dump lift to assist roll or to slow down after landing, and on some fighters all-moving canards and leading-edge devices.

![[Fly By Wire System.png|560]]
*A fly-by-wire system for a fighter. Pilot inputs from the stick and pedals go to a flight control computer, which combines them with rate gyros, accelerometers and air data, and commands hydraulic actuators on the canards, elevons, leading-edge devices and rudder.*

In a **fly-by-wire** aircraft there is no mechanical link between stick and surface. The computer decides how to move the surfaces to give the motion the pilot asks for. This has two big consequences:
1. The computer can **stabilise an aircraft that is statically unstable** by making small corrective deflections many times a second. Deliberately unstable designs (relaxed static stability) are more manoeuvrable and need a smaller, lower-drag tail.
2. It can enforce **envelope protection**, refusing commands that would exceed the [[V-n Diagram|load limits]] or stall the aircraft.

## Related
- [[Trimmed Flight and Stability Derivatives]]
- [[Longitudinal Static Stability]]: the tailplane as the main source of pitch stability
- [[Aircraft Axes and Motion]]: axes, rates and moments
- [[High-Lift Devices]]: the same camber-change mechanism

> [!quote] Source
> [[ENG2037 P2 - Control and Stability.pdf#page=10|Control and stability slides 10–11, 18–19]] · [[ENG2037 P2 - Equations of Motion.pdf#page=12|EoM slide 12]] (first look at control surfaces) · Leishman, *Introduction to Aerospace Flight Vehicles*, chapters on flight controls and stability ([[Reading List]])
