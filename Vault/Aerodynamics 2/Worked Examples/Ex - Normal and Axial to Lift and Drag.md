---
tags: [aero2/aerofoils, aero2/example]
answer: "CL = 0.789, CD = 0.143"
source-problem: Tutorial Q28
---
# Ex - Normal and Axial to Lift and Drag

Uses [[Aerodynamic Forces and Moments]]

> [!question] Tutorial Q28
> A finite wing at 6° angle of attack has normal and axial force coefficients of 0.8 and 0.06. Find the lift and drag coefficients. How do the lift and normal force coefficients compare?

## Plan
$N$ and $A$ are measured relative to the chord; $L$ and $D$ relative to the free stream. Rotate by $\alpha$:
$$C_L = C_N\cos\alpha - C_A\sin\alpha, \qquad C_D = C_N\sin\alpha + C_A\cos\alpha$$

![[Resultant Force and Moment.png|420]]
*The same resultant force split two ways: N and A along body axes, L and D along wind axes.*

## Working
$\cos 6° = 0.9945$, $\sin 6° = 0.1045$.
$$C_L = 0.8 \times 0.9945 - 0.06 \times 0.1045 = 0.7956 - 0.0063 = 0.789$$
$$C_D = 0.8 \times 0.1045 + 0.06 \times 0.9945 = 0.0836 + 0.0597 = 0.143$$

## Answer
$C_L = 0.789$ and $C_D = 0.143$.

## Comment
$C_L$ is within 1.4% of $C_N$. At small angles $\cos\alpha \approx 1$ and $C_A\sin\alpha$ is tiny, so **lift is almost the normal force**. Drag is different: $C_D$ (0.143) is more than twice $C_A$ (0.06), because a small tilt of a large normal force adds a big component in the drag direction. You can't approximate drag by the axial force.

## Traps
- Get the signs right: lift **subtracts** $A\sin\alpha$, drag **adds** $N\sin\alpha$. Check with a sketch: tilting the wing nose-up tips $N$ backwards, which adds to drag.
- Calculators in radian mode give nonsense for $\sin 6$.
