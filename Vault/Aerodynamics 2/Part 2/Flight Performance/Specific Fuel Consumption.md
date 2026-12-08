---
tags: [aero2/performance, aero2/concept, aero2/memorise]
aliases: [SFC, BSFC, TSFC, PSFC, Brake specific fuel consumption, Thrust specific fuel consumption, Fuel flow rate]
lecture: Part II performance
---
# Specific Fuel Consumption

Part of [[Flight Mechanics Part 2]] · input to [[Range and Endurance Overview]] · used in [[Breguet Range and Endurance - Propeller]] and [[Breguet Range and Endurance - Jet]]

## Why it matters
The aerodynamics decide how much thrust or power the aircraft **needs** ([[Thrust Required]], [[Power Required]]). The engine decides how much fuel it costs to supply it. The engine's fuel economy is summarised by a single number, the **specific fuel consumption** (SFC). It is a property of the engine, not the airframe, and it appears directly in the denominator of every range and endurance equation: halve the SFC and you double the range.

The definition depends on what the engine produces.

## Piston engines: brake specific fuel consumption
A piston (reciprocating) engine delivers **shaft power** to a propeller. Its fuel economy is measured per unit power:
$$\text{BSFC} = c_b = \frac{\text{weight of fuel burned per unit time}}{\text{unit shaft power}} = \frac{\dot W_f}{P}$$

It is also called power specific fuel consumption (PSFC). "Brake" refers to brake horsepower (bhp), the shaft power measured on a dynamometer brake.

Typical units are $\text{lb}/(\text{bhp}\cdot\text{hr})$ or $\text{N}/(\text{W}\cdot\text{s})$. A good piston engine has $c_b \approx 0.4$ to $0.5\ \text{lb}/(\text{bhp}\cdot\text{hr})$.

![[Piston BSFC Curves.png|520]]
*BSFC against engine speed for a 300 bhp six-cylinder engine at sea level. Piston engines are designed to reach their best BSFC at or near wide-open throttle and rated power.*

**Fuel burned at constant power.** If the engine delivers power $P$ from $t_0$ to $t_1$:
$$\dot W_f = c_b P \quad\Rightarrow\quad W_f = \int_{t_0}^{t_1}c_b P\,dt$$

**Connecting to the aircraft.** The engine power is not the power that pushes the aircraft along. The propeller converts shaft power $P$ to thrust power $TV_\infty$ with propulsive efficiency $\eta_p$:
$$P_R = T_R V_\infty = \eta_p P \quad\Rightarrow\quad P = \frac{P_R}{\eta_p} = \frac{D V_\infty}{\eta_p}$$
so the fuel flow in level flight is
$$\boxed{\dot W_f = \frac{c_b D V_\infty}{\eta_p}}$$

## Jet engines: thrust specific fuel consumption
A jet engine delivers **thrust** directly, so fuel economy is measured per unit thrust:
$$\text{TSFC} = c_t = \frac{\text{weight of fuel burned per unit time}}{\text{unit thrust}} = \frac{\dot W_f}{T}$$

Units are $\text{lb}/(\text{lb}\cdot\text{hr})$, which reduces to $1/\text{hr}$, or $\text{N}/(\text{N}\cdot\text{s}) = 1/\text{s}$. Modern turbofans in cruise have $c_t \approx 0.5$ to $0.6\ \text{hr}^{-1}$; older turbojets are closer to $1.0\ \text{hr}^{-1}$.

![[Turbofan TSFC Curves.png|520]]
*TSFC against thrust for a 50,000 lb class turbofan at different altitudes and Mach numbers. Thrust and TSFC change together with throttle setting, and the best TSFC is found at the high-altitude cruise points (5 and 6), which is by design.*

**Fuel burned at constant thrust.**
$$\dot W_f = c_t T \quad\Rightarrow\quad W_f = \int_{t_0}^{t_1}c_t T\,dt$$
and in level flight, with $T = D$:
$$\boxed{\dot W_f = c_t D}$$

## Mass-based and weight-based definitions
The lecture points out that two versions of SFC are in use:
- **Mass-based**: fuel mass flow per unit power or thrust, e.g. $\text{kg}/(\text{W}\cdot\text{s})$ or $\text{kg}/(\text{N}\cdot\text{s})$.
- **Weight-based**: fuel weight flow per unit power or thrust, e.g. $\text{N}/(\text{W}\cdot\text{s})$ or $\text{lb}/(\text{lb}\cdot\text{hr})$.

They are related by $g$:
$$c_{b,\text{mass-based}}\;g = c_{b,\text{weight-based}}$$
The course uses the **weight-based** definition throughout, which is why the Breguet equations are written in terms of weights $W_0$ and $W_1$ rather than masses.

> [!warning] Units trap
> SFC is almost always quoted per **hour**, while the rest of the calculation is in seconds. In imperial units:
> - $c_t$ in $\text{hr}^{-1}$: divide by 3600 to get $\text{s}^{-1}$. (The jet example writes this as a factor of 3600 in the numerator.)
> - $c_b$ in $\text{lb}/(\text{bhp}\cdot\text{hr})$: divide by $550 \times 3600$ to get $\text{lb}/(\text{ft}\cdot\text{lb/s}\cdot\text{s}) = \text{ft}^{-1}$, since $1\ \text{bhp} = 550\ \text{ft}\cdot\text{lb/s}$.
>
> So in the propeller Breguet equation, $\eta_p/c_b$ becomes $\eta_p \times 550 \times 3600/c_b$ in feet. Forgetting either factor is the most common error in these questions.

> [!example] Quick check
> A piston aircraft needs $P_R = 60\ \text{hp}$ of thrust power at cruise, with $\eta_p = 0.85$ and $c_b = 0.45\ \text{lb}/(\text{bhp}\cdot\text{hr})$.
> Shaft power $P = 60/0.85 = 70.6\ \text{bhp}$, so $\dot W_f = 0.45 \times 70.6 = 31.8\ \text{lb/hr}$.
> At 6 lb per US gallon of AVGAS this is about 5.3 gallons per hour.

## Effect of altitude
Altitude affects SFC as well as the airframe:
- **Piston**: power available falls with density (no supercharger), and BSFC is roughly constant. Range and endurance gains with altitude come mainly from the airframe side.
- **Jet**: TSFC generally **improves** as altitude increases up to the tropopause, because the colder intake air raises the cycle efficiency. This is one reason jets cruise high, alongside the $1/\sqrt{\rho_\infty}$ gain in the jet range equation.

## Related
- [[Range and Endurance Overview]]
- [[Fuel Flow Curves and Best Speeds]]
- [[Thrust and Power Available]]: why piston-props deliver roughly constant power and jets roughly constant thrust

> [!quote] Source
> [[ENG2037 P2 - Range and Endurance.pdf#page=8|Range and endurance slides 8–14]] · Leishman, *Introduction to Aerospace Flight Vehicles*, chapter on range and endurance ([[Reading List]])
