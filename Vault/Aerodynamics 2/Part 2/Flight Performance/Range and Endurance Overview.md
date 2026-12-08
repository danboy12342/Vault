---
tags: [aero2/performance, aero2/concept, aero2/memorise]
aliases: [Range and endurance, Range, Endurance, Fuel burn, Payload-range chart, Mission profile]
lecture: Part II performance
---
# Range and Endurance Overview

Part of [[Flight Mechanics Part 2]] · builds on [[Thrust Required]] and [[Power Required]] · uses [[Specific Fuel Consumption]] · leads to [[Breguet Range and Endurance - Propeller]] and [[Breguet Range and Endurance - Jet]]

## Definitions
Two numbers describe how far and how long an aircraft can fly on a tank of fuel:

- **Range** $R$ is the total distance, measured relative to the ground, that the aircraft covers on a given load of fuel.
- **Endurance** $E$ is the total time the aircraft stays in the air on a given load of fuel.

They sound similar but they are optimised by different flight conditions. Maximum endurance asks for the slowest possible rate of fuel burn per unit **time**. Maximum range asks for the slowest possible rate of fuel burn per unit **distance**. Because distance is time multiplied by speed, the best-range condition is always at a higher speed than the best-endurance condition. The optimum conditions also differ between propeller (power-producing) and jet (thrust-producing) aircraft, which is why the course derives two sets of Breguet equations.

Which one matters depends on the mission. An airliner or a ferry flight cares about range. A maritime patrol aircraft, an air-to-air refuelling tanker on station, a surveillance drone, or an aircraft in a holding pattern waiting to land cares about endurance.

## What range and endurance depend on
The lecture groups the parameters for level cruising flight into four families:

| Family | Parameters |
| :--- | :--- |
| Mission scope | Payload, fuel weight, and so the ratio $W_0/W_1$ |
| Aerodynamic performance | $C_L$, $C_D$, $L/D$ and the related ratios $C_L^{3/2}/C_D$ and $C_L^{1/2}/C_D$ |
| Flight condition | Required thrust and power, altitude (through $\rho_\infty$) |
| Engine type | Piston-propeller, jet, or electric; measured by its [[Specific Fuel Consumption]] |

![[Mission Profile.png|560]]
*A typical mission profile. The cruise segment (5) is where the Breguet equations apply; the reserves (8 to 13) cover a diversion and a holding pattern, which is an endurance problem.*

## From fuel flow to endurance and range
The starting point is the rate at which the aircraft gets lighter. If $\dot W_f$ is the fuel weight flow rate (fuel weight burned per unit time), the aircraft weight falls at the same rate:
$$\frac{dW}{dt} = -\dot W_f$$

Over a time interval $t_0$ to $t_1$ the fuel burned is
$$W_f = \int_{t_0}^{t_1}\dot W_f\,dt \;\approx\; \dot W_f\,(t_1 - t_0)\quad\text{if } \dot W_f \text{ is constant}$$

![[Fuel Burn Profile.png|560]]
*Fuel flow rate through a flight. The shaded area under the curve is the total fuel burned; the blue strip is the fuel burned between $t_1$ and $t_2$ in the cruise.*

**Endurance.** Rearranging $dt = -dW/\dot W_f$ and integrating from the initial weight $W_0$ (full fuel) to the final weight $W_1 = W_0 - W_f$:
$$E = \int_{t_0}^{t_1}dt = -\int_{W_0}^{W_1}\frac{dW}{\dot W_f} = \int_{W_1}^{W_0}\frac{dW}{\dot W_f}$$

**Range.** Distance gained in time $dt$ is $V_\infty\,dt$, so
$$R = \int_{t_0}^{t_1}V_\infty\,dt = \int_{W_1}^{W_0}\frac{V_\infty}{\dot W_f}\,dW$$

For a propeller aircraft the lecture writes $\dot W_f = c_b P_{br}$, with $c_b$ the brake specific fuel consumption and $P_{br}$ the shaft (brake) power. If everything is held constant, the integrals collapse to
$$E \approx \frac{W_f}{c_b P_{br}}, \qquad R \approx \frac{V_\infty W_f}{c_b P_{br}}$$

These "constant weight" estimates are only good for short legs. Over a long cruise the aircraft gets lighter, needs less lift, less drag, less power, and so burns fuel more slowly. Putting the aerodynamics inside the integral is what produces the **Breguet equations**.

> [!tip] The two quantities to minimise
> - Best endurance: minimum $\dot W_f$ (fuel per unit time).
> - Best range: minimum $\dot W_f / V_\infty$ (fuel per unit distance).
>
> Both are read off the fuel flow curve: the bottom of the curve for endurance, and the tangent from the origin for range. See [[Fuel Flow Curves and Best Speeds]].

## Summary of the optimum conditions
This table is the main thing to remember from the range and endurance lectures. Each entry is derived in the linked notes.

| | Propeller aircraft | Jet aircraft |
| :--- | :--- | :--- |
| Fuel flow is proportional to | power, $\dot W_f = c_b P_R/\eta_p$ | thrust, $\dot W_f = c_t T_R$ |
| Maximum **endurance** | max $C_L^{3/2}/C_D$, i.e. minimum [[Power Required\|power]], $C_{D,0} = \tfrac13 C_{D,i}$ | max $C_L/C_D$, i.e. minimum [[Thrust Required\|thrust]], $C_{D,0} = C_{D,i}$ |
| Maximum **range** | max $C_L/C_D$, i.e. minimum thrust, $C_{D,0} = C_{D,i}$ | max $C_L^{1/2}/C_D$, $C_{D,0} = 3C_{D,i}$ |
| Endurance depends on altitude? | Yes, best at sea level ($\sqrt{\rho_\infty}$ in numerator) | No (only through $c_t$) |
| Range depends on altitude? | No (only through $c_b$, $\eta_p$) | Yes, better at altitude ($1/\sqrt{\rho_\infty}$) |

![[Aerodynamic Ratios vs CL.png|520]]
*The three aerodynamic ratios against $C_L$ for a parabolic drag polar. Each peaks at a different lift coefficient: $C_L^{1/2}/C_D$ at the lowest $C_L$ (fastest), $C_L/C_D$ in the middle, $C_L^{3/2}/C_D$ at the highest $C_L$ (slowest).*

> [!note] Why the propeller and jet answers swap
> A propeller engine burns fuel in proportion to **power** ($TV$), while a jet burns fuel in proportion to **thrust**. Multiplying by $V$ moves every optimum one step: what is the endurance condition for a jet (min thrust) becomes the range condition for a propeller, because the propeller's fuel per unit distance $\propto P/V = T$.

## Payload-range chart
In practice range is traded against payload. The payload-range chart summarises this for a transport aircraft flown at a constant cruise altitude and Mach number.

![[Payload Range Diagram.png|540]]
*Representative payload-range chart. A to B: maximum payload, fuel added until the maximum take-off weight is reached. B to C: payload is traded for fuel at constant take-off weight. C to D: tanks full, payload removed, so take-off weight falls and range still grows a little (ferry range at D).*

- **Point B**: maximum range with maximum payload.
- **Point C**: maximum range with full fuel tanks.
- **Point D**: ferry range, no payload, the longest distance the aircraft can fly.

This is the practical consequence of the $\ln(W_0/W_1)$ term in the Breguet equations: removing payload reduces $W_1$ at fixed fuel and so increases the weight ratio.

## Related
- [[Specific Fuel Consumption]]: BSFC and TSFC, units and conversion
- [[Fuel Flow Curves and Best Speeds]]: the graphical and calculus routes to $V_E$ and $V_R$
- [[Breguet Range and Endurance - Propeller]]
- [[Breguet Range and Endurance - Jet]]
- [[Drag Polar]]: the $C_D = C_{D,0} + kC_L^2$ model behind every optimum
- Examples: [[Ex - Propeller Range on Remaining Fuel]] · [[Ex - Jet Best Range at Altitude]]

> [!quote] Source
> [[ENG2037 P2 - Range and Endurance.pdf#page=5|Range and endurance slides 5–7]] (definitions and parameters) · [[ENG2037 P2 - Range and Endurance.pdf#page=25|slides 25–28]] (total fuel burn) · [[ENG2037 P2 - Range and Endurance.pdf#page=49|slide 49]] (payload-range) · Leishman, *Introduction to Aerospace Flight Vehicles*, chapter on range and endurance · Anderson, *Introduction to Flight* §6.12–6.13 ([[Reading List]])
