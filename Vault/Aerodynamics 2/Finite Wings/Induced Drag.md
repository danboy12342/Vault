---
tags: [aero2/finite-wings, aero2/concept, aero2/derivation, aero2/memorise]
aliases: [Lift-induced drag, CDi, Oswald efficiency, Span efficiency factor, Elliptical lift distribution]
lecture: L5
---
# Induced Drag

Part of [[Aerodynamics Part 1]] · caused by [[Wingtip Vortices and Downwash]] · the $kC_L^2$ term of the [[Drag Polar]]

## Physical picture
Compare two resultant forces on the same wing:
- $\mathbf R_1$: the force there **would be** if there were no tip vortices. Its flow-wise component $D_1$ is due purely to skin friction and separation (the profile drag).
- $\mathbf R$: the **real** force, including the effect of the tip vortices. Its flow-wise component $D$ includes the effect of the vortices too.

![[Induced Drag Force Tilt.png|420]]
*The tip vortices change the pressure distribution so that R is tilted backwards relative to R₁. The difference in drag is the induced drag.*

The tip vortices change the pressure distribution so that $\mathbf R$ is tilted **backwards** relative to $\mathbf R_1$. So $D > D_1$, and the **induced drag** is the difference:
$$D_i = D - D_1$$

Induced drag is a **pressure drag** (it comes from the altered pressure distribution), but it has nothing to do with separation. It exists even in an inviscid flow. It is the price of making lift with a wing of finite span.

## Deriving $C_{D,i}$
Consider the lift vector to be normal to the **local** relative wind, so it is tilted back through $\alpha_i$. Drag is still defined parallel to $V_\infty$. The tilted lift therefore has a component in the drag direction:

![[Induced Angle of Attack.png|560]]

$$D_i = L\sin\alpha_i \approx L\alpha_i \qquad (\alpha_i \text{ small})$$

For an **elliptical** lift distribution, $\alpha_i = C_L/(\pi AR)$ ([[Wingtip Vortices and Downwash]]):
$$D_i = L\frac{C_L}{\pi AR} = q_\infty S C_L\frac{C_L}{\pi AR} = q_\infty S\frac{C_L^2}{\pi AR}$$
Dividing by $q_\infty S$:
$$\boxed{C_{D,i} = \frac{C_L^2}{\pi AR}} \qquad \text{(elliptical lift distribution)}$$

## The elliptical wing
An elliptical lift distribution is produced by a wing with the same aerofoil along the span, no twist, and a chord that varies **elliptically** along the span, i.e. an elliptical planform. It gives the **minimum possible induced drag** for a given span and lift.

![[Spitfire Elliptical Wing.jpg|460]]
*The Spitfire's elliptical wing.*

Elliptical wings are expensive to manufacture. Rectangular wings perform too poorly. The usual compromise is a **tapered** wing, which with the right taper ratio has a lift distribution very close to elliptical.

## Other planforms: span efficiency
For any other planform, introduce the **span efficiency factor** $e$ (Oswald efficiency factor):
$$\boxed{C_{D,i} = \frac{C_L^2}{\pi e AR}}$$
- $e = 1$ for an elliptical planform, $e < 1$ for everything else.
- Typically $0.85 < e < 0.95$ for subsonic aircraft (Part II uses 0.8 to 0.81 in the worked examples).

![[Induced Drag Factor vs Taper Ratio.png|460]]
*Induced drag factor δ = (1 − e)/e against taper ratio for several aspect ratios. The minimum, close to δ = 0 (e = 1), is near c_t/c_r ≈ 0.3.*

In this plot $\delta = (1 - e)/e$, so $\delta_{min} = 0$ for the elliptical wing with $e = 1$. A tapered wing with a taper ratio around 0.3 gets close to the minimum.

## What the formula tells you
$$C_{D,i} = \frac{C_L^2}{\pi e AR}$$

1. **$C_{D,i} \propto C_L^2$.** Induced drag is largest in high-lift situations: low speed, take-off, landing, near $C_{L,max}$, and in tight turns. In cruise, at low $C_L$, it is a much smaller share of the total.
2. **$C_{D,i} \propto 1/AR$.** Increasing aspect ratio reduces induced drag. This is the answer to Tutorial Q46: the U-2 flies at very high altitude where $\rho$ is tiny, so it must fly at a high $C_L$; to keep the induced drag down at that high $C_L$, it needs a very high aspect ratio.
3. In terms of forces, $D_i = \dfrac{C_L^2}{\pi e AR}q_\infty S$. With $C_L = W/(q_\infty S)$:
$$D_i = \frac{W^2}{\pi e AR\, q_\infty S} = \frac{W^2}{\pi e\, q_\infty b^2}$$
So $D_i \propto 1/V^2$: induced drag **falls** as speed rises. It depends on the **span loading** $W/b$, not the wing area.

![[U-2 High Aspect Ratio.jpg|460]]
*The U-2 reconnaissance aircraft: very high aspect ratio for flight at high C_L in thin air.*

## Total drag of a finite wing
$$C_D = c_d + \frac{C_L^2}{\pi e AR}$$
where $c_d$ is the profile drag ($c_{d,f}$ skin friction plus $c_{d,p}$ pressure drag due to separation). This is the **drag polar**, see [[Drag Polar]]. For an infinite wing $C_{D,i} = 0$.

![[Prandtl Drag Polars Rectangular Wings.png|440]]
*Prandtl's measured drag polars for rectangular wings of different aspect ratio (coefficients ×100).*

> [!example] Cessna Cardinal (Tutorial Q21 and Q22)
> $S = 16.2$ m², $AR = 7.31$, $e = 0.62$, $W = 9800$ N, sea level.
> At 251 km/h: $C_L = 0.203$ and $D_i = 140$ N.
> At 85.5 km/h (flaps-down stall speed): $C_L = 1.75$ and $D_i = 1205$ N, almost nine times larger.
> Full working: [[Ex - Induced Drag of Cessna Cardinal]].

## Related
- [[Finite Wing Lift Slope]] for the other effect of downwash
- [[Thrust Required]] for the speed at which induced and zero-lift drag are equal
- [[Ex - Minimum Induced Drag (2023 Q12a)]]

> [!quote] Source
> [[ENG2037 L5 - Finite Wings and High Lift.pdf#page=10|L5 slides 10–22]] · Anderson, *Introduction to Flight* §5.13 to 5.14 pp. 360–373
