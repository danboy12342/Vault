---
tags: [aero2/helicopters, aero2/example, aero2/past-exam]
answer: "vh = 9.39 m/s, DL = 216 N/m², PL = 0.0515 N/W"
source-problem: 2025 Q13e, 2024 Q13e, 2023 Q13f
---
# Ex - Alouette Hover (2025 Q13e)

Uses [[Momentum Theory in Hover]] · [[Disk Loading Power Loading and Ground Effect]]

> [!question] 2025 Q13e [4]
> An SA 316B Alouette III, rotor diameter 11.02 m, mass 2100 kg, hovers with its Turbomeca Artouste IIIB turboshaft at 400 kW. Sea level ISA.
> (i) hover induced velocity, (ii) disk loading, (iii) power loading.

## Working
**Disk area and thrust.** In hover, thrust equals weight.
$$A = \frac{\pi D^2}{4} = \frac{\pi \times 11.02^2}{4} = 95.38 \text{ m}^2, \qquad F_T = 2100 \times 9.81 = 20{,}601 \text{ N}$$

**(i) Induced velocity**
$$v_h = \sqrt{\frac{F_T}{2\rho A}} = \sqrt{\frac{20{,}601}{2 \times 1.225 \times 95.38}} = \sqrt{88.16} = 9.39 \text{ m/s}$$

**(ii) Disk loading**
$$DL = \frac{F_T}{A} = \frac{20{,}601}{95.38} = 216 \text{ N/m}^2$$

**(iii) Power loading**
$$PL = \frac{F_T}{P} = \frac{20{,}601}{400{,}000} = 0.0515 \text{ N/W}$$

## Answers
$v_h = 9.39$ m/s, $DL = 216$ N/m², $PL = 0.0515$ N/W.

## Going further
- Ideal power $= F_Tv_h = 20{,}601 \times 9.39 = 193$ kW, under half the 400 kW used. The rest goes to blade profile drag, the tail rotor, transmission and accessories. [[Rotor Coefficients and Figure of Merit]] puts numbers on each part.
- Ideal power loading would be $1/v_h = 0.106$ N/W, about twice the actual.
- In vertical autorotation it would come down at about $1.8v_h \approx 17$ m/s ([[Vertical Descent Vortex Ring and Autorotation]]).

## Same question, other years
| Paper | Helicopter | $D$ (m) | Mass (kg) | Power (kW) | $v_h$ (m/s) | $DL$ (N/m²) | $PL$ (N/W) | Ideal / actual power |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2025 | Alouette III | 11.02 | 2100 | 400 | 9.39 | 216 | 0.0515 | 0.48 |
| 2024 | H125 | 10.69 | 2100 | 625 | 9.68 | 230 | 0.0330 | 0.32 |
| 2023 | Bell UH-1 | 14.63 | 3900 | 800 | 9.64 | 228 | 0.0478 | 0.46 |

## Traps
- **Diameter**, not radius, is given. $A = \pi D^2/4$.
- Use $\rho = 1.225$ kg/m³ (sea level ISA).
- Power loading in N/W comes out as a small number; don't convert to kW unless asked, and state the units.
