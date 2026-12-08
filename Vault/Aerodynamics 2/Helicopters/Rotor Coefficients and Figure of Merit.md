---
tags: [aero2/helicopters, aero2/bookwork, aero2/concept]
aliases: [Thrust coefficient, C_T, Figure of merit, Solidity, Profile power, Induced power factor, Inflow ratio]
lecture: L7 Helicopters (extension from Seddon and Newman ch. 2)
---
# Rotor Coefficients and Figure of Merit

Part of [[Aerodynamics Part 1]] · builds on [[Momentum Theory in Hover]] · leads into [[Blade Element Theory]]

> [!note] Beyond the lectures
> The lectures give the dimensional momentum theory results ($v_h$, ideal power, disk and power loading) and mention the figure of merit in passing. This note follows Seddon and Newman, *Basic Helicopter Aerodynamics*, ch. 2.2 to 2.3, which daniel supplied. It is the standard way rotors are compared, and it makes the "ideal power vs engine power" gap in the [[Ex - Alouette Hover (2025 Q13e)|Alouette question]] make sense.

## Notation
The book and the lectures use different symbols for the same things.

| Quantity | Lectures | Seddon and Newman |
| :--- | :--- | :--- |
| Rotor thrust | $F_T$ | $T$ |
| Induced velocity at the disk | $v_i$ | $V_i$ |
| Hover induced velocity | $v_h$ | $V_0$ |
| Climb velocity | $v_c$ | $V_C$ |
| Tip speed | $\Omega R$ | $V_T = \Omega R$ |

## Why non-dimensionalise
On a fixed wing the whole span sees roughly the same speed, so $V_\infty$ is the obvious reference velocity. On a rotor the speed varies from zero at the hub to $\Omega R$ at the tip, so the **tip speed** is used as the reference. The area is the **disk area** $A = \pi R^2$, because momentum theory knows nothing about the blades. This mirrors $C_L = L/(\tfrac12\rho V^2 S)$ exactly.

**Thrust coefficient**
$$C_T = \frac{T}{\tfrac12\rho V_T^2A}$$

**Inflow ratio** (induced velocity divided by tip speed)
$$\lambda_i = \frac{v_i}{V_T}$$

**Induced power coefficient** (one more velocity in the denominator to balance the units)
$$C_{P_i} = \frac{P_i}{\tfrac12\rho V_T^3A}$$

Substituting $v_h = \sqrt{T/(2\rho A)}$ from momentum theory gives the non-dimensional hover results:
$$\boxed{\lambda_i = \tfrac12\sqrt{C_T}} \qquad \boxed{C_{P_i} = C_T\lambda_i = \tfrac12 C_T^{3/2}}$$
The second is the coefficient form of $P = F_T^{3/2}/\sqrt{2\rho A}$.

> [!warning] Check the definition of $C_T$
> Seddon and Newman put the $\tfrac12$ in the denominator, like $C_L$. Much of the American literature (and Leishman's helicopter book) leaves it out: $C_T = T/(\rho A V_T^2)$, which gives $\lambda_i = \sqrt{C_T/2}$ and $C_P = C_T^{3/2}/\sqrt2$. The two differ by a factor of 2. Always check which one a source uses before copying a number or formula.

## Profile power and solidity
The ideal (induced) power is only part of what the rotor needs. The blades also have **profile drag** from skin friction and pressure drag, just like a wing has $C_{D,0}$. Integrating the drag of each blade strip from root to tip (the local speed is $\Omega r$) gives
$$P_P = \tfrac18\rho V_T^3\,NcR\,C_{D0}$$
for $N$ blades of chord $c$. The $NcR$ term is the **total blade area**.

In coefficient form:
$$C_{P_P} = \frac{\sigma C_{D0}}{4}, \qquad \sigma = \frac{NcR}{\pi R^2} = \frac{Nc}{\pi R}$$

$\sigma$ is the **solidity**: the fraction of the disk area filled by blades. Typical values are around 0.05 to 0.1.

## Figure of merit
Only the induced power does the useful job of producing thrust, so the efficiency of a hovering rotor is
$$M = \frac{\text{ideal induced power}}{\text{actual power}} = \frac{P_i}{k_iP_i + P_P}$$

$k_i$ is the **induced power factor**. Momentum theory assumes uniform induced velocity, which is the minimum-power case. That is the rotor equivalent of the elliptic lift distribution on a wing ([[Induced Drag]]). A real rotor has non-uniform inflow and tip losses, so its induced power is higher; $k_i \approx 1.1$ to $1.15$ covers this, in the same way the span efficiency $e$ covers a non-elliptic wing.

In coefficients:
$$\boxed{M = \frac{C_T^{3/2}}{k_iC_T^{3/2} + \dfrac{\sigma C_{D0}}{2}}}$$

![[Figure of Merit vs Thrust Coefficient.png|540]]
*Figure of merit against thrust coefficient for k_i = 1.1. M rises with C_T and tends to 1/k_i. Lower solidity or lower blade drag raises it.*

What the curve shows:
- **M rises with $C_T$.** Profile power hardly changes with thrust (as long as the blades don't stall), while induced power grows as $C_T^{3/2}$. So a rotor looks more efficient the harder it works.
- **Only compare rotors at the same $C_T$.** A designer can inflate $M$ by shrinking the blade area so the blades run near stall, but then there is no margin left for manoeuvres or forward flight ([[Retreating Blade Stall and Forward Flight]]).
- A **good figure of merit is about 0.75**, with profile power about a quarter of rotor power.

For the whole helicopter, the tail rotor, transmission losses and accessories also take power, so the main rotor's induced power is only about **60 to 65%** of engine power in hover.

## Example: Alouette III, continued
> [!example] Putting coefficients on the 2025 Q13e numbers
> From [[Ex - Alouette Hover (2025 Q13e)]]: $T = 20.6$ kN, $A = 95.4$ m², sea level. The question doesn't give blade data, so **assume** tip speed $V_T = 210$ m/s, 3 blades of chord 0.35 m, $C_{D0} = 0.011$, $k_i = 1.15$.
> - $\tfrac12\rho V_T^2A = 0.5 \times 1.225 \times 210^2 \times 95.4 = 2.577$ MN, so $C_T = 20{,}601/2.577\times10^6 = 0.0080$.
> - $\lambda_i = \tfrac12\sqrt{0.0080} = 0.0447$, so $v_h = 0.0447 \times 210 = 9.39$ m/s. This matches the dimensional answer, as it must.
> - $\sigma = 3 \times 0.35/(\pi \times 5.51) = 0.061$.
> - $C_{P_i} = \tfrac12(0.0080)^{1.5} = 3.57\times10^{-4}$ (ideal); with $k_i$: $4.11\times10^{-4}$.
> - $C_{P_P} = 0.061 \times 0.011/4 = 1.67\times10^{-4}$.
> - $C_P = 5.78\times10^{-4}$, so $P = C_P \times \tfrac12\rho V_T^3A = 313$ kW.
> - $M = 3.57/5.78 = 0.62$.
>
> The engine is rated at 400 kW, so roughly 87 kW goes to the tail rotor, gearbox and accessories, and the induced power (193 kW ideal) is 48% of engine power. That is a bit below Seddon's 60 to 65%, which is reasonable for an old design at this weight.

## Blade mean lift coefficient
A quick check on how hard the blades are working: the uniform $C_L$ that would give the same thrust (derived in [[Blade Element Theory]]) is
$$\bar C_L = \frac{3C_T}{\sigma}$$
Blades usually run at $\bar C_L \approx 0.3$ to $0.6$, so $C_T/\sigma \approx 0.1$ to $0.2$. For the Alouette numbers above, $\bar C_L = 3 \times 0.0080/0.061 = 0.40$.

## Related
- [[Momentum Theory in Hover]], [[Momentum Theory in Climb]]
- [[Blade Element Theory]]
- [[Disk Loading Power Loading and Ground Effect]]
- [[Induced Drag]] for the fixed-wing equivalent of $k_i$

> [!quote] Source
> Seddon and Newman, *Basic Helicopter Aerodynamics* (3rd ed., 2011), ch. 2.2 to 2.3 and 3.5 to 3.6 ([[Reading List]]) · [[ENG2037 L7 - Helicopters.pdf#page=8|L7 slides 8–11]] for the dimensional version
