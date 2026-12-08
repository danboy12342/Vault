---
tags: [aero2/performance, aero2/derivation, aero2/memorise]
aliases: [Breguet propeller, Propeller range equation, Propeller endurance equation, Breguet range equation propeller]
lecture: Part II performance
---
# Breguet Range and Endurance - Propeller

Part of [[Flight Mechanics Part 2]] · builds on [[Range and Endurance Overview]] and [[Specific Fuel Consumption]] · jet version in [[Breguet Range and Endurance - Jet]]

## Purpose
The Breguet equations give range and endurance in closed form from the aircraft's aerodynamics ($C_L$, $C_D$), its engine ($c_b$, $\eta_p$), the air density, and the start and end weights. They come from putting the level-flight relations inside the fuel burn integrals of the [[Range and Endurance Overview]]:
$$E = \int_{W_1}^{W_0}\frac{dW}{c_b P_{br}}, \qquad R = \int_{W_1}^{W_0}\frac{V_\infty\,dW}{c_b P_{br}}$$
where $W_0$ is the weight at the start (full fuel), $W_1 = W_0 - W_f$ the weight at the end, and $P_{br}$ the shaft (brake) power from the engine.

## Setting up
The propeller turns engine power into thrust power with efficiency $\eta_p$, so
$$P_{br} = \frac{P_R}{\eta_p}$$

In steady level flight:
$$L = W = \tfrac12\rho_\infty V_\infty^2 S C_L, \qquad T_R = D = \tfrac12\rho_\infty V_\infty^2 S C_D$$
$$V_\infty = \sqrt{\frac{2W}{\rho_\infty S C_L}}, \qquad P_R = T_R V_\infty = \frac{W}{C_L/C_D}V_\infty = \sqrt{\frac{2W^3 C_D^2}{\rho_\infty S C_L^3}}$$

The two forms of $P_R$ are used for the two results: $P_R = (W\,C_D/C_L)\,V_\infty$ for range, and the $W^{3/2}$ form for endurance.

## Endurance
Substitute $P_{br} = P_R/\eta_p$ with the $W^{3/2}$ form:
$$E = \int_{W_1}^{W_0}\frac{\eta_p}{c_b}\frac{C_L^{3/2}}{C_D}\sqrt{\frac{\rho_\infty S}{2}}\;W^{-3/2}\,dW$$

Assume $\eta_p$, $c_b$, $C_L$, $C_D$ and $\rho_\infty$ are constant along the flight (constant altitude and constant angle of attack, so the speed falls slowly as weight falls). Then
$$\int_{W_1}^{W_0}W^{-3/2}\,dW = 2\left(W_1^{-1/2} - W_0^{-1/2}\right)$$
$$\boxed{E = \frac{\eta_p}{c_b}\frac{C_L^{3/2}}{C_D}\sqrt{2\rho_\infty S}\left(\frac{1}{\sqrt{W_1}} - \frac{1}{\sqrt{W_0}}\right)}$$

With $W_1 = W_0 - W_f$ this is the form on the slides:
$$E = \frac{\eta_p}{c_b}\frac{C_L^{3/2}}{C_D}\sqrt{2\rho_\infty S}\left(\frac{1}{\sqrt{W_0 - W_f}} - \frac{1}{\sqrt{W_0}}\right)$$

**What the equation says.** For a given engine and fuel load, endurance is maximised by flying at **maximum $C_L^{3/2}/C_D$**, which is the [[Power Required|minimum power required]] condition, $C_{D,0} = \tfrac13 C_{D,i}$. Endurance also grows with $\sqrt{\rho_\infty}$, so a propeller aircraft stays up longest at **sea level**.

The lecture lists four requirements for maximum endurance:
1. The propeller runs at or near its best propulsive efficiency, which in practice means a constant-speed (variable-pitch) propeller.
2. The engine runs at or near the power setting for its best BSFC (not always possible at the low power settings endurance needs, and altitude dependent).
3. The aircraft carries as much fuel as possible, balanced against payload.
4. The aircraft flies at or close to the best $C_L^{3/2}/C_D$.

## Range
Now use $P_{br} = (W/\eta_p)(C_D/C_L)V_\infty$:
$$R = \int_{W_1}^{W_0}\frac{V_\infty\,dW}{c_b\,\dfrac{W}{\eta_p}\dfrac{C_D}{C_L}V_\infty} = \int_{W_1}^{W_0}\frac{\eta_p}{c_b}\frac{C_L}{C_D}\frac{dW}{W}$$

The speed cancels. With $\eta_p$, $c_b$ and $C_L/C_D$ constant:
$$\boxed{R = \frac{\eta_p}{c_b}\frac{C_L}{C_D}\ln\frac{W_0}{W_1}}$$

**What the equation says.** Range is maximised by flying at **maximum $L/D$**, which is the [[Thrust Required|minimum thrust required]] condition, $C_{D,0} = C_{D,i}$. Neither $\rho_\infty$ nor $V_\infty$ appears, so **range of a propeller aircraft does not depend on altitude** directly. (Altitude still matters through $c_b$, $\eta_p$, and the available power, and through winds in real flight.)

The four requirements for maximum range are the same as for endurance except the last: fly at or near the **best $C_L/C_D$** instead of the best $C_L^{3/2}/C_D$.

![[Aerodynamic Ratios Prop.png|520]]
*For a propeller aircraft, maximum endurance sits at max $C_L^{3/2}/C_D$ (lower speed) and maximum range at max $C_L/C_D$ (higher speed).*

> [!note] The ln term
> The $\ln(W_0/W_1)$ factor is the payoff for including the weight change. For small fuel fractions it reduces to $W_f/W_0$, and the result is the same as the simple constant-weight estimate. For large fuel fractions it gives noticeably more range, because the aircraft gets cheaper to fly as it burns off fuel.

![[Breguet Weight Factor vs Fuel Fraction.png|520]]
*The weight factors in the Breguet equations against fuel fraction. Below about 10% fuel the constant-weight estimate is close; above it the Breguet result is clearly larger.*

## Consistent units
Both equations need $c_b$ in units consistent with power in the same system:
- **SI**: $c_b$ in $\text{N}/(\text{W}\cdot\text{s})$, i.e. $\text{m}^{-1}$. Weights in N, $\rho$ in kg/m³, $S$ in m². $R$ comes out in m and $E$ in s.
- **Imperial**: convert $c_b$ from $\text{lb}/(\text{bhp}\cdot\text{hr})$ using $1\ \text{bhp} = 550\ \text{ft}\cdot\text{lb/s}$ and $1\ \text{hr} = 3600\ \text{s}$:
$$c_b\,[\text{ft}^{-1}] = \frac{c_b\,[\text{lb/(bhp hr)}]}{550 \times 3600}$$
so $\eta_p/c_b$ becomes $\eta_p \times 550 \times 3600/c_b$ and $R$ comes out in ft.

## Worked example
> [!example] Small propeller aircraft on 8 gallons (lecture)
> $W_0 = 2100$ lb, $V_\infty = 120$ kt $= 202.5$ ft/s at 2,000 ft ($\rho = 0.00216$ slug/ft³), $b = 36$ ft, $S = 174$ ft², $C_{D,0} = 0.02$, $e = 0.81$, $\eta_p = 0.85$, $c_b = 0.45$ lb/(bhp·hr). 8 US gallons at 6 lb/gal gives $W_f = 48$ lb.
>
> $C_L = 0.272$, $AR = 7.45$, $C_{D,i} = 0.0039$, $C_D = 0.0239$, $L/D = 11.38$
> $$R = \frac{0.85 \times 550 \times 3600}{0.45}(11.38)\ln\frac{2100}{2052} = 984{,}000\ \text{ft} \approx 162\ \text{nm}$$
> Enough to cover 120 nm. Full working in [[Ex - Propeller Range on Remaining Fuel]].

> [!example] Going further with the same aircraft (my own extension, not on the slides)
> - $k = 1/(\pi e AR) = 0.0528$, so $(L/D)_{max} = 1/(2\sqrt{kC_{D,0}}) = 15.4$. Flying at the best range condition instead of 120 kt would stretch the 48 lb of fuel to about **219 nm**.
> - Endurance at the 120 kt condition: $C_L^{3/2}/C_D = 0.272^{1.5}/0.0239 = 5.94$, giving $E \approx 4880$ s $= 1.36$ hr.
> - Endurance at max $C_L^{3/2}/C_D$ ($C_L = \sqrt{3C_{D,0}/k} = 1.07$, $C_D = 4C_{D,0} = 0.08$, ratio 13.8) is about **3.1 hr**, but at $C_L = 1.07$ the aircraft is close to the stall, so this is an upper bound.

## Related
- [[Breguet Range and Endurance - Jet]]
- [[Fuel Flow Curves and Best Speeds]]: the same optima found from the fuel flow curve
- [[Power Required]] and [[Thrust Required]]: the conditions $C_{D,0} = \tfrac13 C_{D,i}$ and $C_{D,0} = C_{D,i}$

> [!quote] Source
> [[ENG2037 P2 - Range and Endurance.pdf#page=29|Range and endurance slides 29–39]] · [[ENG2037 Worked Examples - Range and Endurance.pdf#page=1|worked examples p.1–3]] · Leishman, *Introduction to Aerospace Flight Vehicles*, range and endurance chapter · Anderson, *Introduction to Flight* §6.12 ([[Reading List]])
