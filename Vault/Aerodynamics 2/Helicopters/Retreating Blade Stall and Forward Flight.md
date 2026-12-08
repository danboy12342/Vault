---
tags: [aero2/helicopters, aero2/concept]
aliases: [Advance ratio, Dissymmetry of lift, Dynamic stall, Retreating blade stall, Advancing blade, Blade flapping]
lecture: L7
---
# Retreating Blade Stall and Forward Flight

Part of [[Aerodynamics Part 1]] · forward-flight part of Lecture 7 · links rotor limits to [[Aerofoil Stall]] and [[Critical Mach Number]]

## Advance ratio
The **advance ratio** is the ratio of the helicopter's true forward airspeed to the linear speed of its rotor blade tips relative to the aircraft:
$$\boxed{\mu = \frac{V}{\Omega R}}$$
where $V$ is the true airspeed, $\Omega$ the rotational speed of the rotor (rad/s) and $R$ the rotor radius.

A value of $\mu \approx 0.4$ gives the maximum $L/D$ for conventional helicopters, where compressibility effects are not important.

> [!example] Numbers
> Rotor radius 5.5 m at 350 rpm: $\Omega = 36.7$ rad/s, tip speed $\Omega R = 202$ m/s. At 60 m/s forward speed, $\mu = 0.30$.

## Dissymmetry of lift
Unlike a fixed wing, the velocity over a rotor blade varies with radius (which blade twist handles in hover, see [[Rotor Basics and Torque]]). In forward flight the helicopter's own speed adds a constant velocity component on top of the rotation:
- on the **advancing** side the blade moves **into** the airflow: section speed is $\Omega r + V$,
- on the **retreating** side it moves **away** from it: section speed is $\Omega r - V$.

![[Dissymmetry of Lift Velocities.jpg|440]]
*Blade section speeds at different azimuths in forward flight: higher on the advancing side than the retreating side.*

With the same pitch on both sides, the faster advancing blade would produce much more lift than the slower retreating one: **dissymmetry of lift**. The helicopter would roll, veering up and towards the retreating-blade side.

## Compensation by flapping
Dissymmetry of lift is compensated by allowing the blades to **flap**:
- the advancing blade, with more lift, flaps **up**; the upward velocity reduces its angle of attack,
- the retreating blade flaps **down**; the downward velocity increases its angle of attack.

So the angle of attack changes through each rotation, roughly equalising lift on the two sides. (Cyclic pitch control does the same job deliberately.)

## Dynamic stall
The compensation has a limit. Flapping **increases the angle of attack on the retreating blade**. If airspeed keeps increasing:
- the **outer** part of the retreating blade reaches a **high $\alpha$** at a **relatively low velocity**: it stalls,
- a region near the disk centre on the retreating side has a lower $\alpha$ but a **very low** (possibly **negative**, reversed) relative velocity,
- the blades **stall and unstall** as they pass through these regions every revolution. This is **dynamic stall** (retreating blade stall).

![[Retreating Blade Stall Region.jpg|440]]
*Retreating blade stall region: the outer retreating blade at high angle of attack. Angles of attack on the advancing side are low.*

![[Reduced Lift Areas Forward Flight.jpg|440]]
*Areas of reduced lift in forward flight, including the reverse-flow region near the hub on the retreating side.*

The pilot feels this as **vibration**, which warns of the stall and of possible damage to the blades if not corrected (by slowing down or reducing collective pitch).

## The advancing blade: compressibility
The advancing blade is working at a much higher Mach number and lower angle of attack, so it is not at risk of stall. But its tip speed is $\Omega R + V$, and it can reach the **[[Critical Mach Number]]**, bringing shock waves, [[Drag Divergence]], noise and vibration.

![[Advancing Blade Transonic Flow.gif|500]]
*Computed Mach number around the advancing blade tip section: local supersonic flow and a shock.*

## Why helicopters are slow
Forward speed is squeezed from both sides:
- **retreating side**: too slow, too high $\alpha$, dynamic stall,
- **advancing side**: too fast, compressibility.
Raising rotor speed helps the retreating side but hurts the advancing side, and vice versa. This is one of the limiting factors on **rotor size** and on the **maximum forward speed** of conventional helicopters (typically around 300 km/h).

## Related
- [[Aerofoil Stall]]
- [[Critical Mach Number]]
- [[Rotor Basics and Torque]]

> [!quote] Source
> [[ENG2037 L7 - Helicopters.pdf#page=20|L7 slides 20–25]] · Seddon and Newman, *Basic Helicopter Aerodynamics*, ch. 3–4
