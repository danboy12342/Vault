---
tags: [aero2/compressible, aero2/example, aero2/past-exam]
answer: "2025: Ma 1.31, μ 49.6°; 2024: Ma 1.40, μ 45.6°; 2023: Ma 1.46, μ 43.2°"
source-problem: 2025 Q13a, 2024 Q13a, 2023 Q13a, 2022 Q13a, Tutorial Q17, Q18
---
# Ex - Mach Number and Mach Cone (Rafale)

Uses [[Speed of Sound and Mach Number]] · [[Mach Waves and Shock Waves]]

This 3-mark question appears in **every** paper from 2022 to 2025, with different numbers. Free marks if you remember two formulas:
$$a = \sqrt{\gamma RT}, \qquad \mu = \sin^{-1}\frac{1}{Ma}$$

## 2025 Q13a
> [!question] A Dassault Rafale cruises at 1400 km/h true airspeed where $T = 218.3$ K. Find $Ma_1$ and the Mach cone angle. $R = 287$ J/kg K, $\gamma = 1.4$.

$$V = \frac{1400}{3.6} = 388.9 \text{ m/s}$$
$$a = \sqrt{1.4 \times 287 \times 218.3} = 296.2 \text{ m/s}$$
$$Ma_1 = \frac{388.9}{296.2} = 1.313$$
$$\mu = \sin^{-1}\frac{1}{1.313} = 49.6°$$

## The other years
| Paper | Aircraft | $V$ (km/h) | $T$ (K) | $a$ (m/s) | $Ma$ | $\mu$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2025 | Rafale | 1400 | 218.3 | 296.2 | 1.31 | 49.6° |
| 2024 | Rafale | 1500 | 220.5 | 297.7 | 1.40 | 45.6° |
| 2023 and 2022 | Typhoon | 1552 | 216.5 | 294.9 | 1.46 | 43.2° |

![[Mach Angle vs Mach Number.png|460]]
*Mach angle against Mach number: the cone narrows quickly as Mach number rises.*

## Tutorial Q17 and Q18
- **Q17**, Mach 2: $\mu = \sin^{-1}(1/2) = 30°$.
- **Q18**, Mach 2.5 at 10 km altitude, treating the nose shock as a Mach wave: $\mu = \sin^{-1}(0.4) = 23.6°$. The wave reaches the ground a horizontal distance behind the nose of
$$d = \frac{h}{\tan\mu} = \frac{10}{\tan 23.6°} = 22.9 \text{ km}$$
This is why you hear a supersonic aircraft's boom well after it has passed overhead.

## Traps
- **Convert km/h to m/s** (divide by 3.6). This is the most common slip.
- Use the **local** temperature for the speed of sound, not sea level.
- $\mu$ is measured from the **flight direction**, and is the half-angle of the cone.
