---
tags: [aero2/performance, aero2/derivation, aero2/memorise]
aliases: [Power required, PR, Minimum power, CL^3/2/CD, Required power curve]
lecture: Part II performance
---
# Power Required

Part of [[Flight Mechanics Part 2]] · follows [[Thrust Required]] · compared with the engine in [[Thrust and Power Available]]

## Definition
For a given speed $V_\infty$ and weight $W$, the power required is simply
$$\boxed{P_R = T_R V_\infty}$$

Expanding with $T_R = W/(C_L/C_D)$ and, from $L = W$, $V_\infty = \sqrt{2W/(\rho_\infty SC_L)}$:
$$P_R = \frac{W}{C_L/C_D}\sqrt{\frac{2W}{\rho_\infty SC_L}} = \sqrt{\frac{2W^3}{\rho_\infty S}}\;\frac{1}{C_L^{3/2}/C_D}$$
$$\boxed{P_R \propto \frac{1}{C_L^{3/2}/C_D}}$$
So minimum power occurs at the maximum of $C_L^{3/2}/C_D$, which is a different point from maximum $L/D$.

> [!example] Cessna Citation X model (lecture)
> $b = 53.3$ ft, $S = 318$ ft², $W = 19{,}815$ lb, $C_{D,0} = 0.02$, $e = 0.81$, $V = 500$ ft/s, $\rho = 0.001184$ slug/ft³.
> $C_L = 0.421$, $AR = 8.93$, $C_D = 0.02 + 0.421^2/(\pi \times 0.81 \times 8.93) = 0.0278$, $L/D = 15.2$.
> $T_R = 19{,}815/15.2 = 1304$ lb, $P_R = T_RV = 651{,}800$ ft·lb/s $= 1185$ hp.
> See [[Ex - Thrust and Power Required Citation X]].

## The power-required curve
$$P_R = \underbrace{q_\infty SC_{D,0}V_\infty}_{\propto V^3} + \underbrace{\frac{kW^2}{q_\infty S}V_\infty}_{\propto 1/V}$$
- the zero-lift part grows as $V^3$,
- the induced part falls as $1/V$.

![[Power Required Curve Computed.png|560]]
*Power required for the T-41A model at sea level. The black dot is minimum power; the green dot, where a line from the origin is tangent to the curve, is minimum thrust.*

![[Power Required Components.png|480]]
*Lecture version: net, zero-lift and lift-induced power.*

## Minimum power
Write everything in terms of $V_\infty$ (including $C_L = 2W/(\rho V^2 S)$):
$$P_R = \tfrac12\rho_\infty V_\infty^3 SC_{D,0} + \frac{2kW^2}{\rho_\infty V_\infty S}$$
Differentiate:
$$\frac{dP_R}{dV_\infty} = \tfrac32\rho_\infty V_\infty^2SC_{D,0} - \frac{2kW^2}{\rho_\infty V_\infty^2S} = 0$$
Multiply through by $\dfrac{2}{3\rho V^2 S}$ and recognise $kC_L^2 = \dfrac{4kW^2}{\rho^2V^4S^2}$:
$$C_{D,0} = \tfrac13 kC_L^2 = \tfrac13 C_{D,i}$$

$$\boxed{\text{Minimum power: } C_{D,0} = \tfrac13 C_{D,i}, \text{ i.e. } C_{D,i} = 3C_{D,0}}$$

> [!tip] Remember the one-third
> Minimum **thrust** is $C_{D,0} = C_{D,i}$; minimum **power** is $C_{D,0} = \tfrac13 C_{D,i}$. Mixing the two up is the most common slip in this topic.

The corresponding conditions:
$$C_L = \sqrt{\frac{3C_{D,0}}{k}}, \qquad V_{P_{min}} = \sqrt{\frac{2W}{\rho_\infty S}}\left(\frac{k}{3C_{D,0}}\right)^{1/4}$$
Comparing with the minimum-thrust speed: $V_{P_{min}} = V_{T_{min}}/3^{1/4} = 0.76\,V_{T_{min}}$.

## Relation between the two minima
- The **minimum-power speed** is **lower** than the minimum-thrust speed.
- On the power curve, the **minimum-thrust point** is where a straight line **from the origin** is **tangent** to the curve. Why: $T_R = P_R/V_\infty$, which is the slope of a line from the origin to a point on the curve. As $V$ increases from low speed that slope first falls, reaches a minimum, then grows again; the minimum slope is the line that just touches (is tangent to) the curve.

![[Power Curve Tangent Minimum Thrust.png|460]]
*The tangent from the origin touches the power-required curve at the minimum-thrust (max L/D) speed.*

| Condition | $C_{D,i}$ vs $C_{D,0}$ | Maximise | Speed |
| :--- | :--- | :--- | :--- |
| Minimum power | $C_{D,i} = 3C_{D,0}$ | $C_L^{3/2}/C_D$ | $0.76\,V_{T_{min}}$ |
| Minimum thrust | $C_{D,i} = C_{D,0}$ | $C_L/C_D$ | $V_{T_{min}}$ |

## Why it matters
- **Propeller aircraft** produce roughly constant power, so their performance is governed by the power curve: maximum speed where $P_A = P_R$, best **endurance** at minimum power ([[Breguet Range and Endurance - Propeller]]).
- **Rate of climb** = (power available − power required)/W ([[Level Flight and Climb]]), so the power curves also give climb performance.

## Altitude
$P_{R,min} \propto \sqrt{W^3/\rho}$: at altitude the power required **increases** (by $1/\sqrt\sigma$) and the curve shifts up and to the right.

## Related
- [[Thrust Required]]
- [[Thrust and Power Available]]
- [[Drag Polar]] for all three optimum $C_L$ values

> [!quote] Source
> [[ENG2037 P2 - Thrust and Power.pdf#page=21|Thrust and power slides 21–30]] · Anderson, *Introduction to Flight* §6.4–6.5
