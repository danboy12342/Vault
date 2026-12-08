---
tags: [aero2/finite-wings, aero2/performance, aero2/concept, aero2/memorise]
aliases: [Drag polar, CD0, Zero-lift drag, Parabolic drag polar, k factor]
lecture: L5 and Part II
---
# Drag Polar

Part of [[Aerodynamics Part 1]] and [[Flight Mechanics Part 2]] · combines [[Drag Breakdown|profile drag]] and [[Induced Drag]] · the starting point of all [[Thrust Required|performance]] calculations

## Definition
The **drag polar** is the relationship between $C_D$ and $C_L$ for a wing or a whole aircraft.

**Lecture 5 form (finite wing):**
$$C_D = c_d + \frac{C_L^2}{\pi e AR}$$
with $c_d$ the profile drag of the section (skin friction plus pressure drag due to separation).

**Part II form (whole aircraft):**
$$\boxed{C_D = C_{D,0} + kC_L^2}, \qquad k = \frac{1}{\pi e AR}$$
- $C_{D,0}$: **zero-lift drag** (parasite drag), from friction and form drag of every component: wing, fuselage, tail, nacelles, undercarriage.
- $kC_L^2 = C_{D,i}$: **lift-induced** (lift-dependent) drag. $k$ depends on the wing and overall aircraft design.

This quadratic is a model, not an exact law. It assumes the profile drag does not vary with $C_L$, which is good in the normal operating range but fails near stall.

![[Drag Polar Parabola.png|480]]
*The parabolic drag polar: C_D,0 at C_L = 0, rising as C_L² either side.*

## Reading the polar
![[Drag Polar with Tangent.png|380]]
*Plotted as C_L against C_D. A line from the origin tangent to the polar touches it at the maximum L/D point.*

- The intercept on the $C_D$ axis is $C_{D,0}$.
- Any line from the origin to a point on the polar has slope $C_L/C_D = L/D$.
- The **steepest** such line is **tangent** to the polar. The tangent point is the maximum lift-to-drag ratio, $(L/D)_{max}$, which is the minimum thrust condition ([[Thrust Required]]).

![[Drag Polars for Different Aspect Ratios.png|520]]
*Computed polars for three aspect ratios. Higher AR makes the parabola narrower, so less drag at a given C_L.*

## Key results from the polar
With $C_D = C_{D,0} + kC_L^2$, maximising three aerodynamic ratios gives three important conditions. All three come up in Part II.

| Maximise | Condition | $C_L$ | Meaning |
| :--- | :--- | :--- | :--- |
| $C_L/C_D$ | $C_{D,0} = kC_L^2$ (zero-lift = induced) | $\sqrt{C_{D,0}/k}$ | Minimum thrust; jet best endurance; prop best range |
| $C_L^{3/2}/C_D$ | $C_{D,0} = \tfrac13 kC_L^2$ | $\sqrt{3C_{D,0}/k}$ | Minimum power; prop best endurance |
| $C_L^{1/2}/C_D$ | $C_{D,0} = 3kC_L^2$ | $\sqrt{C_{D,0}/(3k)}$ | Jet best range |

And at maximum $L/D$:
$$\left(\frac{L}{D}\right)_{max} = \frac{1}{2\sqrt{kC_{D,0}}} = \frac12\sqrt{\frac{\pi e AR}{C_{D,0}}}$$

![[Aerodynamic Ratios vs CL.png|560]]
*Each ratio normalised by its own maximum, for C_D,0 = 0.025 and k = 0.054. The three optima are spread across C_L.*

> [!tip] Remembering which is which
> Induced drag is the expensive one at low speed (high $C_L$), zero-lift drag at high speed. Minimum **power** is at the **slowest** of the three ($C_{D,0}$ is only a third of the induced drag), **jet best range** is the **fastest** ($C_{D,0}$ is three times the induced drag), and **minimum thrust** sits between them where the two drags are equal.

> [!example] Numbers
> Cessna T-41A model: $C_{D,0} = 0.025$, $e = 0.8$, $AR = 7.37$, so $k = 0.054$. Then $C_L$ for $(L/D)_{max}$ is $\sqrt{0.025/0.054} = 0.68$, and $(L/D)_{max} = 1/(2\sqrt{0.054\times0.025}) = 13.6$.

## Related
- [[Thrust Required]] and [[Power Required]] for the speed form of these conditions
- [[Breguet Range and Endurance - Propeller]] and [[Breguet Range and Endurance - Jet]]
- [[Takeoff and Landing]] for the ground effect factor that reduces $k$ near the ground

> [!quote] Source
> [[ENG2037 L5 - Finite Wings and High Lift.pdf#page=18|L5 slides 18–22]] · [[ENG2037 P2 - Thrust and Power.pdf#page=9|Part II thrust and power slides 9–11]] · Anderson, *Introduction to Flight* §5.14 (drag polar, p. 367)
