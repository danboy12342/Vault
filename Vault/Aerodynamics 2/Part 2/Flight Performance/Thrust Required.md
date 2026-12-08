---
tags: [aero2/performance, aero2/derivation, aero2/memorise]
aliases: [Thrust required, TR, Minimum thrust, Maximum L/D, Required thrust curve]
lecture: Part II performance
---
# Thrust Required

Part of [[Flight Mechanics Part 2]] · uses [[Level Flight and Climb|T = D, L = W]] and the [[Drag Polar]] · followed by [[Power Required]]

## The questions of flight performance
For a mission you need to know: how much drag to expect at a given weight and speed; how much thrust or power is needed; how much is available and how fast you can go; how much fuel to carry; how long you can stay up (endurance) and how far you can go (range). **Computing drag is the key** to all of it.

![[Mission Profile.png|520]]
*A typical mission: taxi, take-off, climb, cruise, descent, landing, plus reserves for a diversion and holding.*

## Required thrust in level flight
For steady level flight (no thrust angle):
$$L = W = \tfrac12\rho_\infty V_\infty^2 S C_L, \qquad T_R = D = \tfrac12\rho_\infty V_\infty^2 S C_D = \tfrac12\rho_\infty V_\infty^2 S\left(C_{D,0} + kC_L^2\right)$$

Dividing the two:
$$\frac{T_R}{W} = \frac{C_D}{C_L} \quad\Rightarrow\quad \boxed{T_R = \frac{W}{L/D}}$$

The thrust required is the weight divided by the lift-to-drag ratio. A clean, efficient aircraft (high $L/D$) needs little thrust.

![[Four Forces Level Flight.png|460]]

## Method
1. Know the weight $W$ and choose the speed $V_\infty$.
2. Compute $C_L = \dfrac{W}{\tfrac12\rho_\infty V_\infty^2 S}$ (with $\rho_\infty$ for the altitude).
3. Compute $C_D = C_{D,0} + \dfrac{C_L^2}{\pi e AR}$.
4. Compute $L/D = C_L/C_D$.
5. $T_R = W/(L/D)$.

Repeat for a range of speeds to plot the **thrust-required curve**.

> [!example] Cessna T-41A model (lecture)
> $b = 35.8$ ft, $S = 174$ ft², $W = 2950$ lb, $C_{D,0} = 0.025$, $e = 0.8$, $V = 200$ ft/s, $\rho = 0.002377$ slug/ft³.
> $C_L = 2950/(\tfrac12 \times 0.002377 \times 200^2 \times 174) = 0.357$, $AR = 35.8^2/174 = 7.37$,
> $C_D = 0.025 + 0.357^2/(\pi \times 0.8 \times 7.37) = 0.0319$, $L/D = 11.2$, $T_R = 2950/11.2 = 263$ lb.
> See [[Ex - Thrust Required Cessna T-41A]].

## The thrust-required curve
$T_R$ varies with $V_\infty$ because $L/D$ varies with speed (through $C_L$).

![[Thrust Required Curve Computed.png|560]]
*Thrust required for the T-41A model at sea level, split into its zero-lift and induced parts.*

Split the drag into its two parts:
$$T_R = \underbrace{q_\infty S C_{D,0}}_{\text{zero-lift}} + \underbrace{q_\infty S kC_L^2}_{\text{lift-induced}}$$
- **Zero-lift** thrust grows as $V^2$ (via $q_\infty$). It dominates at **high speed** (low $\alpha$).
- **Induced** thrust: since $C_L = W/(q_\infty S)$, it equals $\dfrac{kW^2}{q_\infty S}$, which falls as $1/V^2$. It dominates at **low speed** (high $\alpha$).
- Their sum has a **minimum** between them.

![[Thrust Required Components.png|500]]
*Lecture version: total drag (red), parasite drag (orange) and induced drag (green) against airspeed, with the stall buffet boundary at low speed.*

## Minimum thrust
Since $T_R = W/(L/D)$, **minimum thrust occurs at maximum $L/D$**. When is $L/D$ maximum?

Write $T_R$ as a function of $q_\infty$:
$$T_R = q_\infty SC_{D,0} + \frac{kW^2}{q_\infty S}$$
Differentiate and set to zero:
$$\frac{dT_R}{dq_\infty} = SC_{D,0} - \frac{kW^2}{q_\infty^2 S} = 0 \quad\Rightarrow\quad C_{D,0} = \frac{kW^2}{q_\infty^2S^2} = kC_L^2 = C_{D,i}$$

$$\boxed{\text{Minimum thrust (max } L/D\text{): } C_{D,0} = C_{D,i}}$$
**Zero-lift drag equals induced drag.** (Anderson, *Introduction to Flight* §6.3.)

The corresponding conditions:
$$C_L = \sqrt{\frac{C_{D,0}}{k}}, \qquad q_\infty = \frac{W}{S}\sqrt{\frac{k}{C_{D,0}}}, \qquad V_{T_{min}} = \sqrt{\frac{2W}{\rho_\infty S}}\left(\frac{k}{C_{D,0}}\right)^{1/4}$$
$$\left(\frac{L}{D}\right)_{max} = \frac{1}{2\sqrt{kC_{D,0}}}, \qquad T_{R,min} = W\cdot2\sqrt{kC_{D,0}}$$

> [!example] T-41A at minimum thrust
> $k = 0.054$: $C_L = \sqrt{0.025/0.054} = 0.68$, $V = \sqrt{2(2950)/(0.002377 \times 174 \times 0.68)} = 145$ ft/s, $(L/D)_{max} = 13.6$, $T_{R,min} = 217$ lb. This is the minimum on the computed curve above.

## Altitude and weight
- **Weight:** $T_{R,min} = W/(L/D)_{max}$ scales directly with $W$; the minimum-thrust speed scales with $\sqrt W$.
- **Altitude:** $T_{R,min}$ does **not** depend on altitude ($L/D_{max}$ is a property of the aircraft), but the speed at which it occurs rises as $1/\sqrt\rho$. The whole curve shifts to the right at altitude.

## Related
- [[Power Required]]
- [[Thrust and Power Available]] for maximum speed
- [[Breguet Range and Endurance - Jet]]: jet endurance is maximised at the same condition

> [!quote] Source
> [[ENG2037 P2 - Thrust and Power.pdf#page=5|Thrust and power slides 5–20]] · Anderson, *Introduction to Flight* §6.2–6.3
