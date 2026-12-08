---
tags: [aero2/performance, aero2/concept]
aliases: [Flight envelope, Stall speed, EAS, Equivalent airspeed, Minimum speed, Service ceiling]
lecture: Part II performance
---
# Flight Envelope and Stall Speed

Part of [[Flight Mechanics Part 2]] · the low-speed limit from [[High-Lift Devices|$C_{L,max}$]] and the high-speed limit from [[Thrust and Power Available]]

## Minimum speed: the stall
The minimum speed in steady level flight is limited by stall. From $L = W$:
$$V_{stall} = \sqrt{\frac{2W}{\rho_\infty SC_{L,max}}}$$

With true airspeed this depends on altitude through $\rho_\infty$: the stall speed **rises** at altitude.

### Equivalent airspeed
**Equivalent airspeed** (EAS) is the speed at sea-level density that gives the same dynamic pressure as the true airspeed at altitude:
$$\tfrac12\rho_0V_{EAS}^2 = \tfrac12\rho V_{TAS}^2 \quad\Rightarrow\quad V_{EAS} = V_{TAS}\sqrt{\frac{\rho}{\rho_0}} = V_{TAS}\sqrt\sigma$$
with $\rho_0 = 1.225$ kg/m³ and density ratio $\sigma = \rho/\rho_0$.

Writing the lift equation with EAS:
$$L = W = \tfrac12\rho_0V_{stall,EAS}^2SC_{L,max} \quad\Rightarrow\quad \boxed{V_{stall,EAS} = \sqrt{\frac{2W}{\rho_0SC_{L,max}}}}$$
In terms of EAS, **the stall speed does not depend on altitude**. It depends only on the current aircraft mass and $C_{L,max}$. This is why pilots fly by indicated airspeed (close to EAS at low speed): the stall happens at the same indicated speed at any altitude.

> [!example] Stall speed at altitude (2024 Q11a(ii))
> A 737 MAX stalls at 175 mph (78.75 m/s) at sea level. At 30,000 ft, $\rho = 0.375\rho_0$:
> $$V_{stall,TAS} = \frac{78.75}{\sqrt{0.375}} = 128.6 \text{ m/s}$$
> The same EAS, but a 63% higher true airspeed.

![[Stall Speed TAS vs EAS.png|500]]
*The 737 MAX example through the ISA atmosphere. The stall speed is constant in EAS but rises steadily in true airspeed, reaching about 1.6 times its sea-level value at 30,000 ft (9.1 km).*

### What changes the stall speed
$V_{stall,EAS} = \sqrt{2W/(\rho_0SC_{L,max})}$ shows the only three things that matter:
- **Weight.** $V_{stall} \propto \sqrt W$. An aircraft at the end of a long flight, light on fuel, stalls at a lower speed than at take-off. A 20% weight reduction lowers the stall speed by about 11%.
- **Wing loading $W/S$.** Combines weight and size; high wing loading means high stall and landing speeds.
- **$C_{L,max}$.** Raised by flaps and slats for take-off and landing ([[High-Lift Devices]]). Going from a clean $C_{L,max}$ of 1.5 to 2.5 with full flap lowers the stall speed by a factor $\sqrt{1.5/2.5} = 0.77$.
- **Load factor.** In a turn or pull-up the wing must make $L = nW$, so the stall speed becomes $V_{stall}\sqrt n$. This is the stall line on the [[V-n Diagram]].

## The speed-altitude envelope
Combining all the limits on a plot of altitude against speed gives the **flight envelope**.

![[Flight Envelope EAS.png|420]]
*Flight envelope in EAS: the stall limit is a vertical line; the high-speed side is limited by available power; the top is limited by the cabin pressurisation limit.*

| Boundary | Set by |
| :--- | :--- |
| Low-speed side | Stall, $V_{stall}$ |
| High-speed side | Thrust or power available ($T_A = T_R$), structural limits on dynamic pressure, flutter, or Mach number ([[Drag Divergence]]) |
| Top | **Ceiling**: where excess power, and so rate of climb, falls to zero (absolute ceiling) or to 100 ft/min (service ceiling); or cabin pressurisation limit |

At the absolute ceiling the minimum of the power-required curve just touches the power-available curve, so there is only one speed at which level flight is possible.

![[Power Available and Required Computed.png|480]]
*As altitude rises the power-available line drops and the power-required curve moves up and right. The gap between them, the excess power, shrinks towards zero at the ceiling ([[Thrust and Power Available]]).*

### Reading the envelope from left to right
1. **Bottom left**: at low altitude the minimum speed is the stall speed. In EAS this is a vertical line.
2. **Upper left**: at high altitude the true stall speed rises while the maximum speed falls, so the band of usable speeds narrows. For high-altitude jets the low-speed stall and the high-speed Mach buffet can come within a few knots of each other (the "coffin corner").
3. **Right side**: limited by thrust or power available at low altitude, and by structural and Mach limits ($V_{MO}$, $M_{MO}$) for most transport aircraft.
4. **Top**: the ceiling, from excess power or cabin pressurisation.

![[Flight Envelope Altitude Mach.png|500]]
*Representative envelopes for different classes of aircraft: altitude against Mach number.*

![[Certification Test Points.png|440]]
*During certification, the envelope of a new airliner is built up by flight testing at points across it.*

## Related
- [[V-n Diagram]], the envelope in the speed and load factor plane
- [[High-Lift Devices]] for lowering $V_{stall}$
- [[Thrust and Power Available]]

> [!quote] Source
> [[ENG2037 P2 - Thrust and Power.pdf#page=37|Thrust and power slides 37–41]] · Leishman ch. 51, Performance Envelopes ([[Reading List]])
