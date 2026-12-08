---
tags: [aero2/performance, aero2/example]
answer: "T_R ≈ 1304 lb, P_R ≈ 651,800 ft·lb/s (about 1185 hp)"
source-problem: Thrust and power lecture worked example 2
---
# Ex - Thrust and Power Required Citation X

Uses [[Thrust Required]] · [[Power Required]] · [[Drag Polar]]

> [!question] Lecture worked example
> A modified Cessna Citation X has wingspan $b = 53.3$ ft, wing area $S = 318$ ft², normal gross weight $W = 19{,}815$ lb, $C_{D,0} = 0.02$ and Oswald efficiency $e = 0.81$. It flies at $V_\infty = 500$ ft/s (341 mi/h) with $\rho_\infty = 0.001184$ slug/ft³ (about 22,000 ft). What are the thrust and power required?

## Plan
Same steps as [[Ex - Thrust Required Cessna T-41A]], then $P_R = T_R V_\infty$.

## Working
Dynamic pressure times area:
$$\tfrac12\rho_\infty V_\infty^2 S = \tfrac12(0.001184)(500)^2(318) = 47{,}064\ \text{lb}$$
$$C_L = \frac{19{,}815}{47{,}064} = 0.421$$

Drag polar:
$$AR = \frac{53.3^2}{318} = 8.93, \qquad C_D = 0.02 + \frac{0.421^2}{\pi(0.81)(8.93)} = 0.02 + 0.0078 = 0.0278$$

$$\frac{L}{D} = \frac{0.421}{0.0278} = 15.2$$

Thrust and power required:
$$T_R = \frac{W}{L/D} = \frac{19{,}815}{15.2} = 1303.6\ \text{lb}$$
$$P_R = T_R V_\infty = 1303.6 \times 500 = 651{,}800\ \text{ft·lb/s} = \frac{651{,}800}{550} = 1185\ \text{hp}$$

Repeating at other speeds gives the thrust and power curves:

| $V_\infty$ (ft/s) | $C_L$ | $C_D$ | $L/D$ | $T_R$ (lb) | $P_R$ (ft·lb/s) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 300 | 1.17 | 0.080 | 14.6 | 1358 | 0.41 × 10⁶ |
| 500 | 0.421 | 0.028 | 15.2 | 1304 | 0.65 × 10⁶ |
| 600 | 0.292 | 0.024 | 12.3 | 1610 | 0.97 × 10⁶ |
| 800 | 0.164 | 0.021 | 7.8 | 2553 | 2.04 × 10⁶ |
| 1000 | 0.105 | 0.021 | 5.1 | 3857 | 3.86 × 10⁶ |

![[Power Required Curve Computed.png|520]]
*Computed power-required curve; the tangent from the origin marks the minimum-thrust point.*

## Answer
$T_R \approx 1304$ lb and $P_R \approx 6.52 \times 10^5$ ft·lb/s, about 1185 hp.

## Notes
- Carrying more figures, $L/D = 15.15$ and $T_R = 1308$ lb; the lecture rounds $L/D$ to 15.2 first.
- 500 ft/s is faster than the minimum-thrust speed for this aircraft (about 395 ft/s at this density, $C_L = 0.67$), so $L/D = 15.2$ is a little below its maximum of 16.9. Minimum power is at about 300 ft/s, where $C_{D,0} = \tfrac13 C_{D,i}$.
- The lecture labels this density lb/ft³ on one slide and slug/ft³ on another; slug/ft³ is correct.

> [!quote] Source
> [[ENG2037 P2 - Thrust and Power.pdf#page=25|Thrust and power slides 25–28]] · [[ENG2037 Worked Examples - Thrust and Power.pdf#page=4|worked examples p.4–6]]
