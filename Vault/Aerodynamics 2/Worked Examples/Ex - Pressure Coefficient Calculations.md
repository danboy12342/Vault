---
tags: [aero2/aerofoils, aero2/compressible, aero2/example, aero2/past-exam]
answer: "Q7 -3.91 to -4.13; Q8 -0.27; Q9 -0.485; Q10 -0.626; Q11 -0.183; Q12 -0.129"
source-problem: Tutorial Q7 to Q12, 2025 Q11b
---
# Ex - Pressure Coefficient Calculations

Uses [[Pressure Coefficient]] · [[Prandtl-Glauert Correction]] · [[Bernoulli Equation]]

Six short tutorial questions that cover every way of getting $C_p$: from a pressure, from a velocity, with a compressibility correction, and the full compressible definition.

## Q7: from a pressure
> [!question] An aerofoil in 50 m/s at standard sea level. At a point the pressure is $9.5\times10^4$ Pa. Find $C_p$.

$$C_p = \frac{p - p_\infty}{\tfrac12\rho_\infty V_\infty^2} = \frac{95{,}000 - 101{,}325}{\tfrac12 \times 1.225 \times 50^2} = \frac{-6325}{1531} = -4.13$$
The answer sheet's $-3.91$ uses $p_\infty = 1.01\times10^5$ Pa. Both are "right"; state the value you use. Note how sensitive $C_p$ is: a 0.3% change in $p_\infty$ changes $C_p$ by 5%, because it is a small difference of two big numbers.

## Q8: from a velocity (incompressible)
> [!question] Aircraft at 55 m/s; the velocity at a point on the fuselage is 62 m/s.

Low speed, so Bernoulli holds and
$$C_p = 1 - \left(\frac{V}{V_\infty}\right)^2 = 1 - \left(\frac{62}{55}\right)^2 = -0.27$$
No density or pressure needed.

## Q9: the same, in imperial
> [!question] Tunnel at 160 ft/s; 195 ft/s at a point on the wing.

$$C_p = 1 - (195/160)^2 = -0.485$$
Units cancel, so no conversion is needed.

## Q10: same point, higher speed
> [!question] Same wing, test section at 510 °R, flow increased to 700 ft/s. Find $C_p$ at the same point.

The flow is now compressible, so $1 - (V/V_\infty)^2$ is no longer valid. Use Prandtl-Glauert on the low-speed value from Q9.
- $T = 510/1.8 = 283.3$ K, $a = \sqrt{1.4 \times 287 \times 283.3} = 337.4$ m/s
- $V_\infty = 700 \times 0.3048 = 213.4$ m/s, so $Ma_\infty = 0.632$
$$C_p = \frac{C_{p,0}}{\sqrt{1 - Ma_\infty^2}} = \frac{-0.485}{\sqrt{1 - 0.632^2}} = -0.626$$

## Q11: the compressible definition
> [!question] High-speed tunnel: 259.1 m/s at a point, free stream 237.74 m/s at 1 atm and 7.4 °C.

Bernoulli is not valid here. Use the energy equation (adiabatic flow, $c_p T + V^2/2$ constant) and isentropic relations.
1. $T_\infty = 280.55$ K, $a_\infty = 335.8$ m/s, $Ma_\infty = 0.708$.
2. Temperature at the point: $T = T_\infty + \dfrac{V_\infty^2 - V^2}{2c_p} = 280.55 + \dfrac{237.74^2 - 259.1^2}{2 \times 1005} = 275.3$ K.
3. Isentropic pressure ratio: $p/p_\infty = (T/T_\infty)^{\gamma/(\gamma-1)} = (275.3/280.55)^{3.5} = 0.9357$.
4. Compressible form of $C_p$, using $q_\infty = \tfrac{\gamma}{2}p_\infty Ma_\infty^2$:
$$C_p = \frac{2}{\gamma Ma_\infty^2}\left(\frac{p}{p_\infty} - 1\right) = \frac{0.9357 - 1}{0.7 \times 0.708^2} = -0.183$$

## Q12: back to low speed
> [!question] Same point, tunnel slowed to 30.48 m/s. Find $C_p$.

At the same point on the same wing the low-speed $C_p$ is the "incompressible" value, which Prandtl-Glauert links to the Q11 value:
$$C_{p,0} = C_p\sqrt{1 - Ma_\infty^2} = -0.183 \times \sqrt{1 - 0.708^2} = -0.129$$
You can't use $1 - (V/V_\infty)^2$ here because you don't know the local velocity at the new speed. $C_p$ is what stays (nearly) fixed for a given shape and angle, not $V/V_\infty$.

## 2025 Q11b: maximum speed from a $C_p$ plot
> [!question] Using the $C_p$ plot for a symmetric aerofoil at 4°, find the maximum speed on the aerofoil at $U_\infty = 80$ m/s.

Maximum speed is at **minimum** $C_p$ (most negative). Rearranging Bernoulli's form:
$$V_{max} = U_\infty\sqrt{1 - C_{p,min}}$$
Read $C_{p,min}$ off the suction peak near the leading edge. For example, with $C_{p,min} = -2$: $V_{max} = 80\sqrt3 = 139$ m/s. Part (a) of the same question: at the stagnation point $V = 0$, so $C_p = 1$ in incompressible flow.

## Summary
| Situation | Use |
| :--- | :--- |
| Pressures given | Definition $C_p = (p - p_\infty)/q_\infty$ |
| Velocities, $Ma < 0.3$ | $C_p = 1 - (V/V_\infty)^2$ |
| Known low-speed $C_p$, new $Ma$ below critical | Prandtl-Glauert |
| Velocities at high speed | Energy equation, isentropic $p/p_\infty$, compressible $C_p$ |
