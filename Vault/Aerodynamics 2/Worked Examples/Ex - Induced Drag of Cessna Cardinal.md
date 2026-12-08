---
tags: [aero2/finite-wings, aero2/example]
answer: "251 km/h: Di = 140 N; 85.5 km/h: Di = 1205 N"
source-problem: Tutorial Q21, Q22
---
# Ex - Induced Drag of Cessna Cardinal

Uses [[Induced Drag]]

> [!question] Tutorial Q21 and Q22
> The Cessna Cardinal has a wing area of 16.2 m², aspect ratio 7.31 and span efficiency 0.62. At standard sea level, weight 9800 N, find the induced drag at (Q21) 251 km/h and (Q22) 85.5 km/h, the flaps-down stall speed.

## Plan
Level flight, so $L = W$ gives $C_L$; then
$$C_{D,i} = \frac{C_L^2}{\pi eAR}, \qquad D_i = q_\infty SC_{D,i}$$

$\pi eAR = \pi \times 0.62 \times 7.31 = 14.24$.

## Q21: cruise
- $V = 251/3.6 = 69.72$ m/s, $q_\infty = \tfrac12 \times 1.225 \times 69.72^2 = 2977$ Pa
- $C_L = 9800/(2977 \times 16.2) = 0.203$
- $C_{D,i} = 0.203^2/14.24 = 0.00290$
- $D_i = 2977 \times 16.2 \times 0.00290 = 140$ N

## Q22: at the stall
- $V = 85.5/3.6 = 23.75$ m/s, $q_\infty = 345.5$ Pa
- $C_L = 9800/(345.5 \times 16.2) = 1.751$
- $C_{D,i} = 1.751^2/14.24 = 0.215$
- $D_i = 345.5 \times 16.2 \times 0.215 = 1205$ N

## Answer
140 N at cruise and 1205 N at the stall (answer sheet 139.6 N and 1203 N).

## What it shows
Slowing down by a factor of 2.94 increases induced drag by a factor of 8.6, which is $2.94^2$. Substituting $C_L = W/(qS)$:
$$D_i = \frac{W^2}{q_\infty S\pi eAR} = \frac{2W^2}{\rho V^2S\pi eAR} \propto \frac{1}{V^2}$$
**Induced drag is greatest at low speed**, which is why it dominates take-off, landing and climb, and why the thrust-required curve turns up at low speed ([[Thrust Required]]).

The low $e = 0.62$ is a whole-aircraft value (fuselage, interference), not just the wing.
