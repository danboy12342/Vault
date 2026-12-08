---
tags: [aero2/performance, aero2/derivation, aero2/memorise]
aliases: [Breguet jet, Jet range equation, Jet endurance equation, Breguet range equation jet]
lecture: Part II performance
---
# Breguet Range and Endurance - Jet

Part of [[Flight Mechanics Part 2]] · builds on [[Range and Endurance Overview]] and [[Specific Fuel Consumption]] · propeller version in [[Breguet Range and Endurance - Propeller]]

## Starting point
A jet engine burns fuel in proportion to **thrust**, $\dot W_f = c_t T$, where $c_t$ is the thrust specific fuel consumption. In steady level flight $T = T_R = D$, so the fuel burn integrals of the [[Range and Endurance Overview]] become
$$E = \int_{W_1}^{W_0}\frac{dW}{c_t T_R}, \qquad R = \int_{W_1}^{W_0}\frac{V_\infty\,dW}{c_t T_R}$$

Level-flight relations:
$$L = W = \tfrac12\rho_\infty V_\infty^2 S C_L, \qquad T_R = D = \tfrac12\rho_\infty V_\infty^2 S C_D = \frac{W C_D}{C_L}, \qquad V_\infty = \sqrt{\frac{2W}{\rho_\infty S C_L}}$$

## Endurance
Substitute $T_R = W C_D/C_L$:
$$E = \int_{W_1}^{W_0}\frac{1}{c_t}\frac{C_L}{C_D}\frac{dW}{W}$$

With $c_t$ and $C_L/C_D$ constant:
$$\boxed{E = \frac{1}{c_t}\frac{C_L}{C_D}\ln\frac{W_0}{W_1} = \frac{1}{c_t}\frac{C_L}{C_D}\ln\frac{W_0}{W_0 - W_f}}$$

**What the equation says.** Jet endurance is maximised at **maximum $L/D$**, the [[Thrust Required|minimum thrust]] condition ($C_{D,0} = C_{D,i}$). That is natural: fuel flow is $c_t D$, so the lowest fuel flow is at the lowest drag. Altitude does **not** appear, apart from through $c_t$. Since $c_t$ improves with altitude, jets still loiter high in practice.

The lecture's three requirements for maximum jet endurance:
1. Run the engines at or near the power setting for best TSFC (for most jets this occurs at higher altitudes, by design).
2. Carry as much fuel as possible, which for a jet may be limited by weight rather than tank volume.
3. Fly at or near the best $C_L/C_D$.

## Range
Now keep $V_\infty$ inside the integral and replace it with $\sqrt{2W/(\rho_\infty S C_L)}$:
$$R = \int_{W_1}^{W_0}\frac{V_\infty}{c_t}\frac{C_L}{C_D}\frac{dW}{W} = \int_{W_1}^{W_0}\frac{1}{c_t}\sqrt{\frac{2}{\rho_\infty S}}\,\frac{C_L^{1/2}}{C_D}\,\frac{dW}{W^{1/2}}$$

With $c_t$, $\rho_\infty$ and $C_L$ constant (constant altitude and angle of attack, speed falling as weight falls):
$$\int_{W_1}^{W_0}W^{-1/2}\,dW = 2\left(W_0^{1/2} - W_1^{1/2}\right)$$
$$\boxed{R = \frac{2}{c_t}\sqrt{\frac{2}{\rho_\infty S}}\,\frac{C_L^{1/2}}{C_D}\left(\sqrt{W_0} - \sqrt{W_1}\right)}$$

**What the equation says.**
- Jet range is maximised at **maximum $C_L^{1/2}/C_D$**. With a parabolic polar this is at $C_L = \sqrt{C_{D,0}/(3k)}$, where $C_{D,0} = 3C_{D,i}$, a higher speed than minimum drag. (See [[Fuel Flow Curves and Best Speeds]].)
- Range grows as $1/\sqrt{\rho_\infty}$: **jets get more range at high altitude**, where the air is thin and the best-range speed is high.
- Range grows with $\sqrt{W_0} - \sqrt{W_1}$, so carrying more fuel helps, but the heavier start costs some of the gain.

The lecture's three requirements for maximum jet range:
1. Run the engine at or near the throttle setting for best TSFC.
2. Carry as much fuel as possible.
3. Fly at or near the best $C_L^{1/2}/C_D$.

![[Aerodynamic Ratios Jet.png|520]]
*For a jet, maximum endurance sits at max $C_L/C_D$ and maximum range at the faster max $C_L^{1/2}/C_D$.*

![[Aerodynamic Ratios vs CL.png|480]]
*The same three ratios against $C_L$ for a parabolic polar. The jet range optimum is the lowest $C_L$ of the three.*

> [!note] Cruise climb, an alternative path
> The equation above assumes constant altitude and constant $C_L$, so the pilot slows down as fuel burns. Airliners usually do something closer to holding $V_\infty$ and $C_L$ constant and letting the aircraft drift upward as it gets lighter (a cruise climb, or stepped climbs in practice). Then $V_\infty$ comes out of the integral and
> $$R = \frac{V_\infty}{c_t}\frac{C_L}{C_D}\ln\frac{W_0}{W_1}$$
> which looks like the propeller result with $\eta_p/c_b$ replaced by $V_\infty/c_t$. This form is in Anderson and Leishman; the lecture uses the constant-altitude form.

## Units
$c_t$ is usually quoted per hour. With weights in lb, $\rho$ in slug/ft³ and $S$ in ft², $\sqrt{2/(\rho S)}\,\sqrt W$ is in ft/s, so convert $c_t$ to s⁻¹ by dividing by 3600, or equivalently multiply the whole expression by 3600. The answer is in ft; divide by 6076 for nautical miles.

## Worked example
> [!example] Small jet at 25,000 ft (lecture)
> $W_0 = 5000$ lb with 1000 lb of usable fuel, so $W_1 = 4000$ lb. $C_D = 0.018 + 0.095C_L^2$, $S = 180$ ft², $c_t = 1.0\ \text{hr}^{-1}$, $\rho_\infty = 0.001066$ slug/ft³.
>
> Best range: $C_L = \sqrt{0.018/(3 \times 0.095)} = 0.251$, $C_D = 0.024$, $C_L^{1/2}/C_D = 20.9$
> $$R = \frac{2 \times 3600}{1.0}\sqrt{\frac{2}{0.001066 \times 180}}\,(20.9)\left(\sqrt{5000} - \sqrt{4000}\right) = 3.62 \times 10^6\ \text{ft} \approx 596\ \text{nm}$$
> Fly at $V = \sqrt{2W/(\rho S C_L)} = 455.7$ ft/s at the start of the cruise. Full working in [[Ex - Jet Best Range at Altitude]].

> [!warning] Slips on the jet slides
> - The worked example writes the best-range lift coefficient as $C_L = \sqrt{C_{D,0}/K}$ but the number it uses, 0.251, is $\sqrt{C_{D,0}/(3K)}$. The $3$ is correct for maximum $C_L^{1/2}/C_D$.
> - The jet range result slide is headed "Breguet Endurance Equations for Propeller Aircraft", and its bullet says "the maximum endurance depends on $C_L^{1/2}/C_D$". It is the **jet range** equation, and $C_L^{1/2}/C_D$ governs **range**.

## Propeller and jet side by side
| | Propeller | Jet |
| :--- | :--- | :--- |
| Endurance | $\dfrac{\eta_p}{c_b}\dfrac{C_L^{3/2}}{C_D}\sqrt{2\rho_\infty S}\left(W_1^{-1/2} - W_0^{-1/2}\right)$ | $\dfrac{1}{c_t}\dfrac{C_L}{C_D}\ln\dfrac{W_0}{W_1}$ |
| Range | $\dfrac{\eta_p}{c_b}\dfrac{C_L}{C_D}\ln\dfrac{W_0}{W_1}$ | $\dfrac{2}{c_t}\sqrt{\dfrac{2}{\rho_\infty S}}\dfrac{C_L^{1/2}}{C_D}\left(W_0^{1/2} - W_1^{1/2}\right)$ |
| Best altitude | sea level for endurance; range independent | endurance independent; high for range |

A useful memory hook: the **propeller range** and **jet endurance** equations have the same form (both $L/D$ times a log), because both are "fuel per unit thrust-like quantity".

## Related
- [[Breguet Range and Endurance - Propeller]]
- [[Fuel Flow Curves and Best Speeds]]
- [[Thrust Required]]: max $L/D$ and the minimum-thrust speed
- [[Range and Endurance Overview]]: payload-range chart

> [!quote] Source
> [[ENG2037 P2 - Range and Endurance.pdf#page=40|Range and endurance slides 40–48]] · [[ENG2037 Worked Examples - Range and Endurance.pdf#page=4|worked examples p.4–6]] · Leishman, *Introduction to Aerospace Flight Vehicles*, range and endurance chapter · Anderson, *Introduction to Flight* §6.13 ([[Reading List]])
