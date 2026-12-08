---
tags: [aero2/helicopters, aero2/concept]
aliases: [Helicopter aerodynamics, Rotor blade, Blade twist, Coning, Tail rotor, Torque reaction, NOTAR]
lecture: L7
---
# Rotor Basics and Torque

Part of [[Aerodynamics Part 1]] · introduction to Lecture 7 · leads to [[Momentum Theory in Hover]]

## Same physics, harder conditions
A helicopter flies for the same reason a fixed-wing aircraft does: **aerofoils creating lift**. The rotating blades meet the air at an angle of attack, the lift pulls the rotor up. But the blade aerofoils work in far more complex conditions:
- the speed of each section depends on its **radius** (zero at the hub, highest at the tip),
- in forward flight the speed also depends on **where the blade is** in its rotation ([[Retreating Blade Stall and Forward Flight]]),
- the blades flap, lead-lag and change pitch every revolution.

## The blade
A rotor blade has a chord and a span, just like a fixed wing. Blades may be free to move independently about **hinge pins**, or to teeter about **bearings** (a semi-rigid, two-bladed rotor).

![[Semirigid Rotor Hub.gif|500]]
*A semi-rigid rotor hub: the blades teeter together about the trunnion.*

**Twist.** The blades are twisted so that the pitch (and angle of attack) is **greater at the root**, where the blade speed is lower, and smaller at the tip, where it is highest. Lift per unit span scales roughly as $V^2\alpha$; with twist, the higher $\alpha$ at the slow root compensates for the lower speed, which helps to distribute the lift more evenly along the blade.

## Creating downwash
Imagine a three-bladed rotor in hover (no horizontal or vertical motion). All blades follow the same path in rapid succession. The effect is to push the air inside the rotor disk downward: a column of descending air.

![[Rotor Downwash Column.png|560]]
*Air is drawn in above the disk and driven down through it as a column of descending air.*

This is similar to the way a wing's downwash reduces the angle of attack on a tailplane ([[Wingtip Vortices and Downwash]]). The momentum given to this column is what supports the helicopter, which is the basis of [[Momentum Theory in Hover]].

## Coning
When the blades spin, the lift tends to move them **upward**. They can only pivot about the hub, while centrifugal force pulls them outward. The balance between lift and centrifugal force makes the blades rise into a shallow cone: **coning**.

![[Rotor Coning.jpg|440]]
*A disc rotating flat has a greater effective area than a coned disc (degree of coning exaggerated).*

Coning reduces the effective disk area slightly, which (from momentum theory) increases the induced velocity and the power needed.

## Torque counteraction
A large rotor turns one way with a body hanging beneath it. By **Newton's third law**, the torque driving the rotor produces an equal and opposite torque on the fuselage, which would spin the other way (more slowly, because it is much heavier). Something must counteract this.

![[Tail Rotor Torque.jpg|440]]
*The fuselage tends to turn opposite to the rotor; the tail rotor thrust counteracts the drift.*

| Solution | How it works | Example |
| :--- | :--- | :--- |
| **Tail rotor** | Small rotor at the end of the tail boom, mounted perpendicular to the main rotor plane, produces a sideways thrust. The long moment arm means it can be small; it takes around **10% of the engine power** | Most helicopters |
| **Tandem rotors** | Two counter-rotating rotors on separate shafts, front and back | CH-47 Chinook |
| **Coaxial contra-rotating** | Two rotors on the same axis turning opposite ways, run off a single shaft | Kamov Ka-50 |
| **Intermeshing** | Two rotors on separate, angled shafts turning opposite ways, timed so they never touch. Very stable, high lifting capability | Kaman K-MAX |
| **NOTAR** (no tail rotor) | A fan in the tail boom blows low-pressure air out of slots along the boom; with the rotor downwash this creates a sideways force (Coanda effect) | MD 520N |

![[Chinook Tandem Rotors.jpg|420]]
*Tandem rotors on the Chinook.*

![[Ka-50 Coaxial Rotors.jpg|420]]
*Coaxial contra-rotating rotors on the Ka-50.*

![[Kaman Intermeshing Rotors.jpg|420]]
*Intermeshing rotors.*

![[NOTAR Helicopter.jpg|420]]
*A NOTAR helicopter: no tail rotor.*

## Related
- [[Momentum Theory in Hover]]
- [[Disk Loading Power Loading and Ground Effect]]
- [[Retreating Blade Stall and Forward Flight]]
- Seddon and Newman, *Basic Helicopter Aerodynamics*, in the [[Reading List]]

> [!quote] Source
> [[ENG2037 L7 - Helicopters.pdf#page=4|L7 slides 4–7]] · [[ENG2037 L7 - Helicopters.pdf#page=21|slide 21]] · [[ENG2037 L7 - Helicopters.pdf#page=26|slides 26–30]]
