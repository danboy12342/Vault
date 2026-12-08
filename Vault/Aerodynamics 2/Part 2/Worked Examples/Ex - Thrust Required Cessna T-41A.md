---
tags: [aero2/performance, aero2/example]
answer: "T_R = 263 lb at 200 ft/s; minimum T_R = 217 lb at 145 ft/s, (L/D)max = 13.6"
source-problem: Thrust and power lecture worked example 1
---
# Ex - Thrust Required Cessna T-41A

Uses [[Thrust Required]] · [[Drag Polar]]

> [!question] Lecture worked example
> A modified Cessna T-41A has wingspan $b = 35.8$ ft, wing area $S = 174$ ft², normal gross weight $W = 2950$ lb, $C_{D,0} = 0.025$ and Oswald efficiency $e = 0.8$. It flies at $V_\infty = 200$ ft/s (136.4 mi/h) at sea level, $\rho_\infty = 0.002377$ slug/ft³. What is the thrust required? Then find the minimum thrust required and the speed at which it occurs.

## Plan
Follow the five-step method of [[Thrust Required]]: $C_L$ from $L = W$, then $C_D$ from the drag polar, then $L/D$, then $T_R = W/(L/D)$.

## Working
Lift coefficient:
$$C_L = \frac{W}{\tfrac12\rho_\infty V_\infty^2 S} = \frac{2950}{\tfrac12(0.002377)(200)^2(174)} = \frac{2950}{8272} = 0.357$$

Aspect ratio and induced drag factor:
$$AR = \frac{b^2}{S} = \frac{35.8^2}{174} = 7.37, \qquad k = \frac{1}{\pi e AR} = \frac{1}{\pi(0.8)(7.37)} = 0.054$$

Drag coefficient:
$$C_D = C_{D,0} + \frac{C_L^2}{\pi e AR} = 0.025 + \frac{0.357^2}{\pi(0.8)(7.37)} = 0.025 + 0.0069 = 0.0319$$

Lift-to-drag ratio and thrust required:
$$\frac{L}{D} = \frac{0.357}{0.0319} = 11.2, \qquad T_R = \frac{W}{L/D} = \frac{2950}{11.2} = 263\ \text{lb}$$

Repeating at other speeds builds the thrust-required curve (lecture table):

| $V_\infty$ (ft/s) | $C_L$ | $C_D$ | $L/D$ | $T_R$ (lb) |
| :--- | :--- | :--- | :--- | :--- |
| 100 | 1.43 | 0.135 | 10.6 | 279 |
| 150 | 0.634 | 0.047 | 13.6 | 217 |
| 200 | 0.357 | 0.032 | 11.2 | 264 |
| 250 | 0.228 | 0.028 | 8.2 | 359 |
| 300 | 0.159 | 0.026 | 6.0 | 491 |
| 350 | 0.116 | 0.026 | 4.5 | 652 |

**Minimum thrust.** This happens at maximum $L/D$, where $C_{D,0} = C_{D,i}$:
$$C_L = \sqrt{\frac{C_{D,0}}{k}} = \sqrt{\frac{0.025}{0.054}} = 0.68, \qquad V = \sqrt{\frac{2W}{\rho_\infty S C_L}} = \sqrt{\frac{2(2950)}{0.002377(174)(0.68)}} = 145\ \text{ft/s}$$
$$\left(\frac{L}{D}\right)_{max} = \frac{1}{2\sqrt{kC_{D,0}}} = 13.6, \qquad T_{R,min} = \frac{2950}{13.6} = 217\ \text{lb}$$

![[Thrust Required Curve Computed.png|520]]
*The computed thrust-required curve for this aircraft, with its minimum at about 145 ft/s.*

## Answer
$T_R = 263$ lb at 200 ft/s. The minimum thrust required is 217 lb at about 145 ft/s ($C_L = 0.68$, $L/D = 13.6$).

## Notes
- At 200 ft/s the aircraft is faster than the minimum-thrust speed, so it sits on the right-hand branch where zero-lift drag dominates ($C_{D,0} = 0.025$ against $C_{D,i} = 0.007$).
- The lecture writes the density unit as lb/ft³; it is slug/ft³.
- The minimum thrust does not depend on altitude, but the speed does.

> [!quote] Source
> [[ENG2037 P2 - Thrust and Power.pdf#page=17|Thrust and power slides 17–20]] · [[ENG2037 Worked Examples - Thrust and Power.pdf#page=1|worked examples p.1–3]]
