---
tags: [aero2/aerofoils, aero2/example, aero2/past-exam]
answer: "2025: 53.3 m/s; 2024: 6.37 kPa; 2023: 99.1 kPa"
source-problem: 2025 Q12b, 2024 Q12b, 2023 Q11c
---
# Ex - Wind Tunnel Contraction and Pressure Difference

Uses [[Bernoulli Equation]] and [[Continuity Equation]], from the fluids course · fluids example: [[Ex - Contraction with Manometer]] · links to [[Flow Similarity]]

> [!note] Not in the current lectures
> These come up in every past paper from 2023 to 2025 but use only fluids-course tools: continuity and Bernoulli. Worth five minutes in case they reappear.

## The set-up
A low-speed tunnel has a large **settling chamber** (1), a **contraction** and a smaller **test section** (2). The contraction ratio is $CR = A_1/A_2$.

**Continuity** (incompressible): $V_1 = V_2/CR$.

**Bernoulli** between the two (no losses in a well-designed contraction):
$$\Delta p = p_1 - p_2 = \tfrac12\rho\left(V_2^2 - V_1^2\right) = \tfrac12\rho V_2^2\left(1 - \frac{1}{CR^2}\right)$$
This $\Delta p$ is easy to measure with wall tappings, so tunnels use it to set the test-section speed.

## 2025 Q12b(i): speed from $\Delta p$
> [!question] Contraction ratio 4:1, $\Delta p = 1600$ Pa, $\rho = 1.2$ kg/m³. Find the test-section velocity. [6]

$$V_2 = \sqrt{\frac{2\Delta p}{\rho(1 - 1/CR^2)}} = \sqrt{\frac{2 \times 1600}{1.2 \times (1 - 1/16)}} = \sqrt{2844} = 53.3 \text{ m/s}$$
Ignoring the settling chamber velocity would give 51.6 m/s, a 3% error.

## 2024 Q12b: limit set by the balance
> [!question] Contraction 12:1. Model $C_{L,max} = 1.3$, wing area 0.6 m², balance limit 5 kN, $\rho = 1.225$ kg/m³. The model is pitched up to $C_{L,max}$. Find the maximum allowable $\Delta p$. [9]

The worst case is at $C_{L,max}$, so the balance limit sets the maximum speed:
$$V_{2,max} = \sqrt{\frac{2L_{max}}{\rho SC_{L,max}}} = \sqrt{\frac{2 \times 5000}{1.225 \times 0.6 \times 1.3}} = 102.3 \text{ m/s}$$
$$\Delta p_{max} = \tfrac12 \times 1.225 \times 102.3^2 \times \left(1 - \frac{1}{144}\right) = 6366 \text{ Pa} \approx 6.37 \text{ kPa}$$
Equivalently: $\tfrac12\rho V_2^2 = L/(SC_{L,max}) = 6410$ Pa, times $(1 - 1/144)$.

## 2023 Q11c: static pressure in the test section
> [!question] Open-circuit tunnel, contraction ratio 12, settling chamber velocity 5 m/s at sea-level atmospheric pressure. Find the test-section static pressure. [5]

$V_2 = 12 \times 5 = 60$ m/s.
$$p_2 = p_1 - \tfrac12\rho(V_2^2 - V_1^2) = 101{,}325 - \tfrac12 \times 1.225 \times (3600 - 25) = 101{,}325 - 2190 = 99{,}135 \text{ Pa}$$

## The diffuser (2025 Q12b(ii))
After the test section the flow passes through a **diffuser** to the fan. The area increases, so velocity falls and static pressure rises: an **adverse pressure gradient**. If the diffuser opens too quickly the boundary layer on its walls separates ([[Flow Separation]]), wasting energy and making the flow unsteady. So diffusers have a small included angle (a few degrees per wall) and are **much longer** than the contraction, where the favourable pressure gradient keeps the boundary layer attached even with rapid area change.

## Traps
- Contraction ratio is an **area** ratio. Velocity scales with $CR$, dynamic pressure with $CR^2$.
- Remember the $(1 - 1/CR^2)$ factor. It is small for big contractions but examiners give marks for it.
