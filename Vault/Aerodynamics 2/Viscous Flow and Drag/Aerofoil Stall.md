---
tags: [aero2/viscous, aero2/concept, aero2/past-exam]
aliases: [Stall, Stall angle, cl max, Loss of lift]
lecture: L4
---
# Aerofoil Stall

Part of [[Aerodynamics Part 1]] · the large-scale result of [[Flow Separation]] · sets $c_{l,max}$ on the [[Lift Curve and Aerofoil Data|lift curve]]

## What stall is
**Stall** is the name for what happens when the flow separates over a large part of the aerofoil's upper surface. It has two major consequences:
1. a **drastic loss of lift**, and
2. a **major increase in drag**.

![[Stall on Lift Curve.png|460]]
*Attached flow on the linear part of the lift curve; stall caused by separation beyond c_l,max.*

## Attached vs separated: the picture
![[Attached Flow NASA LS1-0417.png|480]]
*NASA LS(1)-0417 at α = 0°: attached flow.*

![[Separated Flow NASA LS1-0417.png|480]]
*The same section at α = 18.4°: flow separated over most of the upper surface.*

## Why lift is lost
![[Pressure Arrows Attached vs Separated.png|560]]
*Pressure acting on the upper surface for attached flow (dashed) and separated flow (solid). Arrow length is proportional to p − p_min.*

Work through the pressure arrows around the section:

1. **The bottom surface is unaffected.** Separation happens on the top; the flow on the bottom stays attached and its pressure is unchanged.
2. High lift needs **high pressure underneath and low pressure on top**.
3. **Near the leading edge** of the top surface: with separated flow the pressure is **higher** than with attached flow (the suction peak collapses). That higher pressure pushes the aerofoil **down**, reducing lift.
4. Near the leading edge the top surface is almost horizontal, so the pressure there acts almost straight down, making that loss of lift especially severe.

## Why drag rises
5. **Near the trailing edge** of the top surface: with separated flow the pressure is **lower** than with attached flow (it no longer recovers).
6. The top surface near the trailing edge faces partly backwards (it slopes down towards the TE), so pressure there has a strong **horizontal** component.
7. With attached flow, that higher pressure on the rear pushes the aerofoil forward, cancelling the rearward push on the nose. With separated flow, it is lower, so it **no longer balances** the nose pressure. The net result is a large rearward force: **pressure drag**.

![[Pressure Distribution Arrows.png|520]]
*Favourable and adverse pressure gradient regions on an aerofoil. Green: pressure lower than ambient; red: higher than ambient.*

## How stall shows up in the data
- $c_l$ against $\alpha$: bends over, peaks at $c_{l,max}$ at $\alpha_{stall}$, then drops.
- $c_d$ against $c_l$: rises steeply as $c_{l,max}$ is approached.
- $c_m$: the centre of pressure moves aft as the suction peak collapses, so $c_{m,c/4}$ changes sharply (usually more nose-down).

## What changes the stall
| Factor | Effect | Why |
| :--- | :--- | :--- |
| Higher $Re$ | Higher $c_{l,max}$ and $\alpha_{stall}$ | Turbulent boundary layer resists separation better |
| Roughness on the leading edge (ice, dirt) | Lower $c_{l,max}$ | Thicker, weaker boundary layer; earlier separation |
| Thickness | Thin sections (< 9%) can stall abruptly from the leading edge; moderate thickness gives gentler trailing edge stall | Sharper leading edge suction peak on thin sections |
| [[High-Lift Devices]] | Flaps raise $c_{l,max}$ but lower $\alpha_{stall}$; slats raise both | Extra camber vs re-energised boundary layer |
| Wing planform | Root-first stall is preferred so ailerons keep working | Washout (twist) and thinner tip sections |

> [!note] Exam phrasing
> "What are the main consequences of stall on aerofoil performance?" (2025 Q11e): loss of lift, large rise in drag, and a change in pitching moment. Then explain each with the pressure distribution, as above.

## Stall speed
For the whole aircraft, $C_{L,max}$ sets the slowest steady level flight speed:
$$V_{stall} = \sqrt{\frac{2W}{\rho_\infty S C_{L,max}}}$$
See [[High-Lift Devices]] and [[Flight Envelope and Stall Speed]].

## Related
- [[Flow Separation]] for the mechanism
- [[Retreating Blade Stall and Forward Flight]] for dynamic stall on a helicopter rotor

> [!quote] Source
> [[ENG2037 L4 - Viscosity and Stall.pdf#page=35|L4 slides 35–42]] · Anderson, *Introduction to Flight* §4.20, §5.4
