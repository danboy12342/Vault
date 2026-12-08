---
tags: [aero2/aerofoils, aero2/derivation, aero2/bookwork]
aliases: [Integrating Cp, Normal force coefficient, cn from Cp, Axial force from pressure]
lecture: L3
---
# Lift from Pressure Distribution

Part of [[Aerodynamics Part 1]] · integrates the [[Pressure Coefficient]] · the method used in the [[Pressure Distribution Lab]]

## The idea
Lift is mainly the result of an imbalance between the pressure on the lower surface and the pressure on the upper surface (shear stress is secondary and is ignored at small $\alpha$). If you know $C_p$ over both surfaces, you can add up the pressure force on every small strip of surface to get $c_n$, and from that $c_l$.

## Setting up
A wing at angle of attack $\alpha$. Let $x$ be measured along the chord, and $s$ the distance measured along the surface from the leading edge.

![[Surface Element on Wing.png|480]]
*A thin strip of surface of length ds and unit span. ab is perpendicular to the chord; ac is normal to the strip; θ is the angle between them.*

Take a strip of length $ds$ and unit span (area $1\,ds$).
- The pressure force on it is $p(1)\,ds$, acting along $ac$, normal to the surface.
- Its component normal to the chord is $p\cos\theta\,ds$.

![[Surface Pressure Element Angle.png|420]]

## Normal force
**Upper surface.** The pressure pushes the strip downward, so with a minus sign the contribution to $N$ is $-p_u\cos\theta\,ds_u$. Summing all strips and letting $ds_u \to 0$:
$$N_u = -\int_{LE}^{TE} p_u\cos\theta\,ds_u$$

**Lower surface.** Pressure pushes upward:
$$N_l = \int_{LE}^{TE} p_l\cos\theta\,ds_l$$

**Change variable.** Geometrically $\cos\theta\,ds = dx$ on both surfaces, so integrate along the chord from $0$ to $c$:
$$N = \int_0^c p_l\,dx - \int_0^c p_u\,dx$$

Subtracting $p_\infty$ from both integrals changes nothing (a uniform pressure all round produces no net force), and makes coefficients appear:
$$N = \int_0^c (p_l - p_\infty)\,dx - \int_0^c (p_u - p_\infty)\,dx$$

**Non-dimensionalise.** $c_n = N/(q_\infty c)$, and $(p - p_\infty)/q_\infty = C_p$:
$$\boxed{c_n = \frac{1}{c}\int_0^c \left(C_{p,l} - C_{p,u}\right)dx}$$

## From normal force to lift
From [[Aerodynamic Forces and Moments]], $c_l = c_n\cos\alpha - c_a\sin\alpha$. At small $\alpha$ (around $5^\circ$), $\cos\alpha \approx 1$ and $\sin\alpha \approx 0$:
$$\boxed{c_l \approx c_n \approx \frac{1}{c}\int_0^c \left(C_{p,l} - C_{p,u}\right)dx}$$

![[Area Between Cp Curves Equals cl.png|520]]
*The lift coefficient is the area enclosed between the lower-surface and upper-surface Cp curves (with x/c from 0 to 1).*

Since $C_{p,u}$ is negative and $C_{p,l}$ is near zero or positive, the difference is positive almost everywhere, and the **area between the two curves** on a $C_p$ vs $x/c$ plot is $c_l$. This is the single most useful picture in Lecture 3.

## Axial force from pressure
The same strip has an axial component $p\sin\theta\,ds$.

![[Pressure Inclination on Surface.png|520]]
*Near the LE the pressure is inclined to push rearward (positive A); towards the TE it pushes forward (negative A). Clockwise θ gives a positive sin θ.*

$$A = \int_{LE}^{TE} p_l\sin\theta\,ds_l - \int_{LE}^{TE} p_u\sin\theta\,ds_u$$

Using $\sin\theta\,ds_u = -dy_u$ and $\sin\theta\,ds_l = -dy_l$, and converting to $x$:
$$c_a = \frac{1}{c}\int_0^c\left(C_{p,u}\frac{dy_u}{dx} - C_{p,l}\frac{dy_l}{dx}\right)dx$$

For an aerofoil with attached flow this pressure contribution to drag is **negligible**: the forward-pushing pressure on the rear of the section almost cancels the rearward-pushing pressure on the front. When the flow separates, that cancellation fails and pressure drag appears ([[Flow Separation]]).

## Adding shear stress
Lecture 4 repeats the derivation with $\tau$ instead of $p$. Putting both together gives the complete set:
$$c_n = \frac1c\int_0^c (C_{p,l} - C_{p,u})\,dx + \frac1c\int_0^c\left(c_{f,u}\frac{dy_u}{dx} + c_{f,l}\frac{dy_l}{dx}\right)dx$$
$$c_a = \frac1c\int_0^c\left(C_{p,u}\frac{dy_u}{dx} - C_{p,l}\frac{dy_l}{dx}\right)dx + \frac1c\int_0^c (c_{f,u} + c_{f,l})\,dx$$
At small $\alpha$ with attached flow, the useful approximations are
$$c_l \approx \frac1c\int_0^c (C_{p,l} - C_{p,u})\,dx, \qquad c_d \approx \frac1c\int_0^c (c_{f,l} + c_{f,u})\,dx$$
i.e. lift comes from pressure and drag comes from friction. See [[Skin Friction Drag]].

## Doing it numerically
In the lab you only have $C_p$ at a set of tapping positions, so use the trapezium rule on the difference:
$$c_n \approx \sum_i \tfrac12\left[\Delta C_p(x_i) + \Delta C_p(x_{i+1})\right]\frac{x_{i+1} - x_i}{c}, \qquad \Delta C_p = C_{p,l} - C_{p,u}$$
Include $x/c = 0$ (where $\Delta C_p = 0$ at the stagnation point to first approximation) and $x/c = 1$ (where $\Delta C_p = 0$ by the Kutta condition) if there are no tappings there.

## Related
- [[Aerofoil Centre of Pressure]] uses the same integral weighted by $x$ to locate the force
- [[How Lift Is Produced]] for why $C_{p,u}$ is so negative in the first place
- [[Prandtl-Glauert Correction]], where every $C_p$ in the integral is scaled by $1/\sqrt{1-Ma^2}$, so $c_l$ scales the same way

> [!quote] Source
> [[ENG2037 L3 - Aerodynamic Principles.pdf#page=17|L3 slides 17–26]] · [[ENG2037 L4 - Viscosity and Stall.pdf#page=13|L4 slides 13–26]] · Anderson, *Introduction to Flight* §5.7 pp. 322–327, *Fundamentals of Aerodynamics* §1.5
