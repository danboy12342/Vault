---
tags: [aero2/finite-wings, aero2/concept, aero2/past-exam]
aliases: [Flaps, Slats, High lift, Stall speed, CLmax, Fowler flap, Slotted flap]
lecture: L5
---
# High-Lift Devices

Part of [[Aerodynamics Part 1]] · end of Lecture 5 · moves the [[Lift Curve and Aerofoil Data|lift curve]] and sets [[Flight Envelope and Stall Speed|stall speed]]

## Why we need them
Aircraft fly slowest at **take-off and landing**. The slowest speed at which an aircraft can fly in straight and level flight is the **stalling speed**, $V_{stall}$.

In level flight $L = W$:
$$L = q_\infty S C_L = \tfrac12\rho_\infty V_\infty^2 S C_L \quad\Rightarrow\quad V_\infty = \sqrt{\frac{2W}{\rho_\infty S C_L}}$$
The minimum speed occurs at the maximum lift coefficient:
$$\boxed{V_{stall} = \sqrt{\frac{2W}{\rho_\infty S C_{L,max}}}}$$

To land and take off slowly (short runways, lower loads on the undercarriage, safer approaches), we want to **maximise $C_{L,max}$**. For a given aerofoil shape $C_{L,max}$ is fixed by physics and geometry. As engineers we can assist nature with "artificial" **high-lift devices** that change the geometry when needed and are retracted in cruise, where they would add drag.

> [!example] Piper Super Cub (Tutorial Q26)
> $W = 7780$ N, $S = 16.6$ m², $C_{L,max} = 2.1$ with flaps down, sea level:
> $V_{stall} = \sqrt{2(7780)/(1.225 \times 16.6 \times 2.1)} = 19.1$ m/s (about 37 knots).

## Trailing edge flaps
A **flap** is a hinged portion of the trailing edge.

![[Flap Increases Camber.png|440]]
*(a) Flap retracted. (b) Flap deflected through δ. (c) The effective camber line is more curved. (d) The virtual chord line AB is at a larger angle to the flow than the real chord.*

Two equivalent ways to see what a deflected flap does:
1. **More camber.** Deflecting the flap down increases the camber of the section. For a fixed $\alpha$, more camber means more lift.
2. **Bigger virtual angle of attack.** The chord is the line from leading edge to trailing edge. With the flap down, the trailing edge has moved, so the new "virtual" chord line $AB$ is at a larger angle to the flow than the original chord. The angle of attack has been virtually increased.

### Effect on the lift curve
![[Lift Curve with Flap Deflection.png|560]]
*Plotted example: deflecting the flap shifts the curve up and left.*

![[Lift Curves with Flaps.png|420]]
*Lecture data: lift curves without flap, with plain flap, and with split flap.*

With the flap deflected:
- $C_{L,max}$ **increases**,
- $\alpha_{L=0}$ becomes **more negative**,
- $\alpha_{stall}$ **decreases**,
- the lift slope $dC_L/d\alpha$ is **unchanged**.

These four points are the expected answer whenever flaps are mentioned.

## Types of high-lift device
![[High Lift Device Comparison.png|440]]
*Typical section c_l,max for: (1) aerofoil only, (2) plain flap, (3) split flap, (4) leading-edge slat, (5) single-slotted flap, (6) double-slotted flap, (7) double-slotted flap with slat, (8) plus boundary layer suction (Anderson Fig. 5.69).*

| Device | How it works | Effect on $c_{l,max}$ and $\alpha_{stall}$ |
| :--- | :--- | :--- |
| Plain flap | Hinged trailing edge; adds camber | $c_{l,max}$ up, $\alpha_{stall}$ down |
| Split flap | Only the lower surface hinges down | Similar to plain flap, more drag |
| Slotted flap | Gap lets high-pressure air from below blow over the flap's upper surface, keeping its boundary layer attached | Larger rise in $c_{l,max}$ |
| Fowler flap | Slides back as well as down; adds camber **and wing area** | Large rise in lift |
| Double-slotted flap | Two slots, more blowing | Higher still |
| Leading-edge slat | A small aerofoil ahead of the LE; the slot feeds high-energy air over the upper surface, delaying separation | $c_{l,max}$ up **and** $\alpha_{stall}$ **up** (stall delayed to higher $\alpha$) |
| Boundary layer suction or blowing | Removes or re-energises the boundary layer | Highest $c_{l,max}$, but complex |

The past paper version (2023 Q11a(ii)): a modified aerofoil shows both a **higher $c_{l,max}$** and a **higher stall angle**. Flaps alone lower the stall angle, so the answer is a **leading-edge device (slat or slot)**, possibly combined with flaps.

## The trade-off
Flaps increase drag as well as lift. Small deflections (around 10° to 20°) give a good lift increase for little extra drag, so they are used for take-off. Large deflections (40° or more) add a lot of drag, which is useful for landing because it steepens the approach and slows the aircraft. The take-off and landing lift curves are compared in [[Takeoff and Landing]].

![[Lift Curves Takeoff Landing Configs.png|500]]
*Wing lift curves for cruise, take-off and landing configurations.*

## Related
- [[Flight Envelope and Stall Speed]] for $V_{stall}$ as the low-speed edge of the envelope
- [[V-n Diagram]] for the stall line $n = \rho V^2 S C_{L,max}/(2W)$
- [[Aerofoil Stall]] for the separation that limits $c_{l,max}$

> [!quote] Source
> [[ENG2037 L5 - Finite Wings and High Lift.pdf#page=30|L5 slides 30–35]] · Anderson, *Introduction to Flight* §5.17 pp. 395–401
