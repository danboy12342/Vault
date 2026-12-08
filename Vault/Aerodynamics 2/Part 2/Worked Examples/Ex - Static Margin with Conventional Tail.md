---
tags: [aero2/stability, aero2/example]
answer: "h/c̄ = −0.36 + 0.54 = 0.18; positive, so statically stable"
source-problem: Control and stability lecture worked example
---
# Ex - Static Margin with Conventional Tail

Uses [[Neutral Point and Static Margin]] · [[Longitudinal Static Stability]]

> [!question] Lecture worked example
> Consider an airplane with a conventional tail, trimmed for straight, level, unaccelerated flight. The main wing has a lift curve slope of 0.08 per degree. The tail has a lift curve slope of 0.06 per degree and an estimated downwash of 0.1 degrees per degree. The horizontal tail volume coefficient is 0.8. The CG is at $0.36\bar c$ aft of the datum. Estimate the static margin relative to the position of the CG. Will the aircraft be statically stable?

## Plan
Use the non-dimensional static margin with **different** wing and tail lift slopes:
$$\frac{h}{\bar c} = -\frac{x_{cg}}{\bar c} + \left(1 - \frac{\partial\epsilon}{\partial\alpha}\right)\frac{\partial C_{L_t}/\partial\alpha}{\partial C_{L_w}/\partial\alpha}V_H$$
(If the slopes were equal the ratio would be 1.)

## Working
**Downwash gradient.** A ratio of angles, so the units cancel:
$$\frac{\partial\epsilon}{\partial\alpha} = 0.1\ \text{deg/deg} = 0.1\ \text{rad/rad}$$

**Lift slopes in per radian.**
$$a_w = \frac{\partial C_{L_w}}{\partial\alpha} = 0.08 \times \frac{180}{\pi} = 4.57\ \text{rad}^{-1}, \qquad a_t = \frac{\partial C_{L_t}}{\partial\alpha} = 0.06 \times \frac{180}{\pi} = 3.44\ \text{rad}^{-1}$$
(Only the ratio $a_t/a_w = 0.75$ matters, so leaving both in per degree gives the same answer.)

**Static margin.**
$$\frac{h}{\bar c} = -0.36 + (1 - 0.1)\left(\frac{3.44}{4.57}\right)(0.8) = -0.36 + 0.54 = 0.18$$

**Neutral point.** The tail term is $h_n/\bar c = 0.54$, so the neutral point is $0.54\bar c$ aft of the datum, and the CG is $0.18\bar c$ ahead of it.

![[Static Margin vs CG Position.png|500]]
*Static margin against CG position for this aircraft. The worked example point sits at 0.18 in the stable region.*

## Answer
$h/\bar c = 0.18$. The static margin is positive, so the aircraft is statically stable.

## Notes
- **Sign of $x_{cg}$.** The lecture notes "we assume $x_{cg}$ is negative by default, hence ignoring the negative signs", writes the formula with $+x_{cg}/\bar c$, and substitutes $-0.36$. The derivation in [[Neutral Point and Static Margin]] gives $h = h_n - x_{cg}$ with $x_{cg}$ positive aft. Either way the CG term **subtracts** 0.36.
- The tail volume coefficient strongly controls the margin. At this CG, the aircraft would become neutrally stable at $V_H = 0.36/(0.9 \times 0.753) = 0.53$ and unstable below that.
- Moving the CG aft by more than $0.18\bar c$ (to beyond $0.54\bar c$) would make it unstable; this sets the aft CG limit.

![[Static Margin vs Tail Volume.png|500]]

> [!quote] Source
> [[ENG2037 P2 - Control and Stability.pdf#page=31|Control and stability slides 31–34]]
