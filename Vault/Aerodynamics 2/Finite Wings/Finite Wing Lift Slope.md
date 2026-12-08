---
tags: [aero2/finite-wings, aero2/derivation, aero2/memorise]
aliases: [Lift curve slope finite wing, a vs a0, Effective angle of attack, e1]
lecture: L5
---
# Finite Wing Lift Slope

Part of [[Aerodynamics Part 1]] · second consequence of [[Wingtip Vortices and Downwash]] · converts [[Lift Curve and Aerofoil Data|aerofoil data]] into wing data

## The effect
As well as induced drag, a finite wing has a **smaller lift curve slope** than an infinite wing (its aerofoil). Because of downwash the flow around the wing is canted downwards compared with $V_\infty$, so the wing sees an effective angle of attack $\alpha_{eff}$ rather than $\alpha$:
$$\alpha - \alpha_{eff} = \alpha_i$$

For an elliptical lift distribution $\alpha_i = C_L/(\pi AR)$. For other planforms:
$$\alpha_i = \frac{C_L}{\pi e_1 AR}\ \text{(radians)} \qquad\text{or}\qquad \alpha_i = \frac{57.3\,C_L}{\pi e_1 AR}\ \text{(degrees)}$$

> [!warning] $e_1$ is not $e$
> $e_1$ is a span efficiency factor for the **lift slope**; $e$ is the Oswald factor for **induced drag**. They are different numbers in general, though tutorials often set them equal (e.g. Q29 uses $e = e_1 = 0.9$).

## Derivation
The flow over a finite wing at $\alpha$ is the same as the flow over an infinite wing at $\alpha_{eff}$, where the lift slope is $a_0$. But we can't physically see $\alpha_{eff}$, so it makes more sense to work with $\alpha$ and define the **finite wing lift slope**
$$a = \frac{dC_L}{d\alpha}, \qquad a \ne a_0$$

![[Finite vs Infinite Lift Slope.png|420]]
*Top: infinite wing plotted against α_eff, slope a₀. Bottom: finite wing plotted against geometric α, smaller slope a.*

**Step 1.** The section responds to $\alpha_{eff}$ with slope $a_0$:
$$\frac{dC_L}{d(\alpha - \alpha_i)} = a_0$$

**Step 2.** Integrate:
$$C_L = a_0(\alpha - \alpha_i) + \text{const}$$

**Step 3.** Substitute $\alpha_i$ (degrees, with $a_0$ per degree):
$$C_L = a_0\left(\alpha - \frac{57.3\,C_L}{\pi e_1 AR}\right) + \text{const}$$

**Step 4.** Solve for $C_L$:
$$C_L\left(1 + \frac{57.3\,a_0}{\pi e_1 AR}\right) = a_0\alpha + \text{const} \quad\Rightarrow\quad C_L = \frac{a_0\alpha}{1 + \dfrac{57.3\,a_0}{\pi e_1 AR}} + \text{const}'$$

**Step 5.** Differentiate with respect to $\alpha$:
$$\boxed{a = \frac{dC_L}{d\alpha} = \frac{a_0}{1 + \dfrac{57.3\,a_0}{\pi e_1 AR}}} \qquad (a_0 \text{ per degree})$$

If $a_0$ is per radian, drop the 57.3:
$$a = \frac{a_0}{1 + \dfrac{a_0}{\pi e_1 AR}} \qquad (a_0 \text{ per radian})$$

With this you can get the lift slope of a wing of any aspect ratio from infinite wing data.

## What does not change
- **$\alpha_{L=0}$ is the same** for the finite and infinite wing. At zero lift there is no downwash, so no correction.
- Only the slope changes. So for a finite wing in the linear range:
$$C_L = a(\alpha - \alpha_{L=0})$$

![[Lift Slope Ratio vs Aspect Ratio.png|520]]
*a/a₀ against aspect ratio for a thin aerofoil (a₀ = 2π per radian). At AR = 6 the wing achieves about 75% of the aerofoil slope.*

![[Prandtl Lift Curves Rectangular Wings.png|440]]
*Prandtl's measured lift curves for rectangular wings of different aspect ratio: all pass through the same zero-lift angle, with lower slopes for lower AR.*

## Method
**Forward (aerofoil data to wing $C_L$), e.g. Tutorial Q23:**
1. From the aerofoil data: $a_0$ and $\alpha_{L=0}$.
2. $a = a_0/\left(1 + 57.3a_0/(\pi e_1 AR)\right)$.
3. $C_L = a(\alpha - \alpha_{L=0})$.
4. Drag: $C_D = c_d + C_L^2/(\pi e AR)$, with $c_d$ the profile drag.

**Backward (wing test to aerofoil $a_0$), e.g. Tutorial Q24, Q25:**
1. From two test points, $a = \Delta C_L/\Delta\alpha$.
2. Rearrange: $a_0 = \dfrac{a}{1 - \dfrac{57.3\,a}{\pi e_1 AR}}$.
3. If $e$ is unknown but drag is measured at two lifts: $\Delta C_D = \Delta(C_L^2)/(\pi e AR)$ gives $e$ (the profile drag cancels if it is the same at both points).

> [!example] Aspect ratio extension (Tutorial Q29)
> Symmetric section, $a_0 = 0.11$/deg, $AR = 7$, $e = e_1 = 0.9$: $a = 0.0834$/deg. At $C_L = 0.35$, $\alpha = 4.20^\circ$, and $L/D = 29$ gives $C_D = 0.01207$, so $c_d = 0.01207 - 0.35^2/(\pi \times 0.9 \times 7) = 0.0059$.
> Extend to $AR = 10$ at the same $\alpha$: $a = 0.0900$/deg, $C_L = 0.378$, $C_{D,i} = 0.0050$, $C_D = 0.0109$, $L/D \approx 34.6$ (answer sheet 34.36). The higher aspect ratio gives both more lift and less induced drag at the same angle.
> See [[Ex - Aspect Ratio and Lift to Drag]].

## Related
- [[Induced Drag]]
- [[Ex - Aerofoil Lift Slope from Finite Wing Test]]
- [[Ex - Span Efficiency from Wind Tunnel Data]]

> [!quote] Source
> [[ENG2037 L5 - Finite Wings and High Lift.pdf#page=23|L5 slides 23–29]] · Anderson, *Introduction to Flight* §5.15 pp. 373–382
