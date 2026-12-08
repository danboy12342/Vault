---
tags: [aero2/performance, aero2/concept]
aliases: [Thrust available, Power available, Maximum speed, Propeller vs jet, Vmax]
lecture: Part II performance
---
# Thrust and Power Available

Part of [[Flight Mechanics Part 2]] · the engine side of the balance against [[Thrust Required]] and [[Power Required]]

## Available vs required
To fly faster you increase the propulsive thrust and match it to $T_R$ at a higher speed. The **maximum speed** depends on how much thrust or power is **available** from the propulsion system. That depends on the type of propulsion and on altitude.

![[Available Thrust Prop vs Jet.png|540]]
*Thrust available against airspeed: (a) reciprocating engine with propeller, (b) turbojet.*

![[Power Available Prop vs Jet.png|440]]
*Power available: (a) piston-propeller, roughly constant with speed; (b) jet, roughly proportional to speed.*

| Propulsion | Thrust available $T_A$ | Power available $P_A = T_AV$ |
| :--- | :--- | :--- |
| Piston engine + propeller | Falls with speed | Roughly **constant** with speed (shaft power × propeller efficiency $\eta_p$) |
| Jet (turbojet, turbofan) | Roughly **constant** with speed | Grows roughly **linearly** with speed |

That is why propeller aircraft are analysed with **power** and jets with **thrust**.

Both fall with **altitude**, roughly in proportion to density: a jet's thrust and a piston engine's power both drop as the air thins (unless supercharged or turbocharged).

## Maximum speed
If the propulsion system is the limiting factor:
- **Propeller aircraft**: find $V_{max}$ where the **power available** curve meets the **power required** curve.
- **Jet aircraft**: find $V_{max}$ where the **thrust available** meets the **drag** (thrust required) curve.

![[Maximum Speed Thrust Curves.png|460]]
*Thrust required curve with the maximum thrust available line: V_max is the high-speed intersection.*

At the high-speed intersection, induced drag is small, so a quick estimate is to neglect it: $T_A \approx \tfrac12\rho V_{max}^2SC_{D,0}$, so $V_{max} \approx \sqrt{2T_A/(\rho SC_{D,0})}$.

![[Power Available and Required Computed.png|560]]
*Power available and required for the T-41A of [[Ex - Thrust Required Cessna T-41A]] with a 230 hp engine and $\eta_p = 0.8$ (Anderson's CP-1). $V_{max}$ is about 261 ft/s at sea level. At 10,000 ft the power available has fallen with density, the power-required curve has moved right and up, and $V_{max}$ drops slightly. The vertical arrows show the maximum excess power at each altitude.*

![[Thrust Available and Required Jet Computed.png|560]]
*Thrust available and required for the Citation of [[Ex - Thrust and Power Required Citation X]] with 7,300 lb of sea-level static thrust, scaled with density. The drag curve keeps the same minimum value at altitude (it depends only on $(L/D)_{max}$) but moves to higher speed, while the thrust available falls, so $V_{max}$ changes little up to about 22,000 ft.*

> [!example] Checking the zero-lift approximation
> For the Citation at sea level, the full drag polar gives $V_{max} = 978$ ft/s. Neglecting induced drag:
> $$V_{max} \approx \sqrt{\frac{T_A}{\tfrac12\rho SC_{D,0}}} = \sqrt{\frac{7300}{\tfrac12(0.002377)(318)(0.02)}} = 983\ \text{ft/s}$$
> Only 0.5% high, because at 978 ft/s $C_L = 0.06$ and induced drag is under 1% of the total. The approximation is good for jets at full throttle; it is poorer for slower propeller aircraft, where induced drag is a larger share at $V_{max}$.

The two curves usually cross twice. The lower intersection is a theoretical minimum speed, but in practice the stall speed is higher and sets the lower limit ([[Flight Envelope and Stall Speed]]).

## Other limits on maximum speed
Often the engine is not the limit. Maximum speed can also be set by:
- **flutter**: a dynamic aeroelastic instability where aerodynamic forces and structural vibration feed each other,
- **structural limits** on dynamic pressure,
- **compressibility**: [[Drag Divergence]] near $Ma = 1$ for subsonic designs.

![[Flutter Model 747.png|460]]
*A finite element and aerodynamic model of a Boeing 747, used to predict flutter.*

## Excess power and climb
The difference between available and required power is the **excess power**. It sets the maximum rate of climb:
$$V_{c,max} = \frac{(P_A - P_R)_{max}}{W}$$
See [[Level Flight and Climb]].

> [!example] Maximum rate of climb of the T-41A
> From the computed curves above, the largest gap between $P_A$ and $P_R$ at sea level is about 134 hp at about 110 ft/s:
> $$V_{c,max} = \frac{134 \times 550}{2950} = 25\ \text{ft/s} \approx 1500\ \text{ft/min}$$
> At 10,000 ft the excess power has shrunk to about 78 hp, giving about 870 ft/min. As altitude increases the gap keeps closing until $P_A$ just touches the bottom of the $P_R$ curve: that is the **absolute ceiling** ([[Flight Envelope and Stall Speed]]).

## Why the two engine types behave differently
- A **piston engine** delivers roughly constant shaft power at a given throttle setting and altitude, and a constant-speed propeller converts it to thrust power with a roughly constant efficiency over the cruise range. So $P_A = \eta_pP_{shaft}$ is a horizontal line and $T_A = P_A/V$ falls as $1/V$. At very low speed the propeller efficiency drops and the static thrust is finite.
- A **jet engine** produces thrust by accelerating a mass of air, $T = \dot m(V_j - V_\infty)$. As flight speed rises, the mass flow rises (ram effect) roughly enough to offset the smaller velocity increment, so $T_A$ is roughly constant and $P_A = T_AV$ rises linearly.
- This is why performance for propeller aircraft is analysed with **power** curves and for jets with **thrust** curves, and why the range and endurance optima differ between the two ([[Range and Endurance Overview]]).

![[Thrust Available Prop vs Jet.png|460]]
*Lecture version: thrust and power available against airspeed for propeller and jet propulsion.*

## Related
- [[Flight Envelope and Stall Speed]]
- [[Range and Endurance Overview]] for how fuel consumption differs between the two engine types

> [!quote] Source
> [[ENG2037 P2 - Thrust and Power.pdf#page=31|Thrust and power slides 31–36]] · [[ENG2037 P2 - Range and Endurance.pdf#page=7|Range and endurance slide 7]] · Anderson, *Introduction to Flight* §6.6
