---
tags: [aero2/compressible, aero2/derivation, aero2/memorise, aero2/bookwork]
aliases: [Speed of sound, Mach number, Compressible flow, Flow regimes, a = sqrt(gamma R T)]
lecture: L6
---
# Speed of Sound and Mach Number

Part of [[Aerodynamics Part 1]] · start of Lecture 6 · underlies every other [[Aerodynamics Part 1#4. Compressible flow (L6)|Compressible flow]] note

## Compressible flow
A **compressible flow** is one in which density changes. In practice that is typically above $Ma = 0.3$; below it, density changes by less than about 5% and the incompressible results (Bernoulli, $C_p = 1 - (V/V_\infty)^2$) work well. Compressibility brings new physics (shock waves, wave drag, a speed limit on information) and, at very high speed, high energies where thermodynamics becomes essential.

## Deriving the speed of sound
A sound wave is a thin region in which pressure, density and temperature change slightly. The pressure change is what our ear drums sense.

**Change frame.** If we stand still, the wave moves past at speed $a$. Jump on to the wave instead: now the wave is stationary and the gas rushes towards it at $a$. The two situations are equivalent, but the stationary wave is easier to analyse.

![[Speed of Sound Control Volume.png|420]]

Ahead of the wave: $p$, $\rho$, $T$, velocity $a$. Behind: $p + dp$, $\rho + d\rho$, $T + dT$, velocity $a + da$.

**Continuity** with equal areas ($A_1 = A_2$, one-dimensional flow):
$$\rho a = (\rho + d\rho)(a + da) = \rho a + a\,d\rho + \rho\,da + d\rho\,da$$
Neglecting the product of small quantities:
$$a = -\rho\frac{da}{d\rho}$$

**Momentum** for an inviscid fluid (Euler's equation):
$$dp = -\rho a\,da \quad\Rightarrow\quad da = -\frac{dp}{\rho a}$$

**Combine:**
$$a = -\rho\left(-\frac{dp}{\rho a\,d\rho}\right) = \frac{1}{a}\frac{dp}{d\rho} \quad\Rightarrow\quad a^2 = \frac{dp}{d\rho}$$

**Isentropic.** There is no heat addition and friction is negligible through a sound wave, so the process is isentropic:
$$a = \sqrt{\left(\frac{dp}{d\rho}\right)_{isentropic}}$$
This is the most fundamental definition, but we need a usable formula. For isentropic flow (see ENG2053), $p/\rho^\gamma = c$, so
$$\left(\frac{dp}{d\rho}\right)_{isentropic} = c\gamma\rho^{\gamma-1} = \frac{p}{\rho^\gamma}\gamma\rho^{\gamma-1} = \frac{\gamma p}{\rho}$$
$$a = \sqrt{\frac{\gamma p}{\rho}}$$
For a perfect gas $p = \rho RT$, so $p/\rho = RT$:
$$\boxed{a = \sqrt{\gamma R T}}$$

**The speed of sound in a perfect gas depends only on its temperature.**

> [!example] Sea level
> $T_s = 288.16$ K, $\gamma = 1.4$, $R = 287$ J/(kg K): $a = \sqrt{1.4 \times 287 \times 288.16} = 340.3$ m/s.
> At 11 km ($T = 216.65$ K): $a = 295.1$ m/s.

## Why temperature?
Sound is passed on by **molecular collisions**. In an explosion, energy goes into nearby molecules, which move faster, collide with neighbours and pass on the energy. So sound energy travels at roughly the **mean molecular speed**. From kinetic theory,
$$\bar V = \sqrt{\frac{8}{\pi}RT} = \sqrt{\frac{8}{\pi} \times 287 \times 288.16} = 458.9 \text{ m/s}$$
at sea level, the same order as $a$. Temperature is a measure of mean molecular kinetic energy, so this matches the formula. Like temperature, $a$ varies from point to point in a flow field.

## Mach number
$$\boxed{Ma = \frac{V}{a}}$$
the ratio of the local velocity to the local speed of sound. Civil airliners operate at about $Ma = 0.8$ to $0.85$.

| Regime | Range |
| :--- | :--- |
| Subsonic | $Ma < 1$ (incompressible for $Ma < 0.3$) |
| Sonic | $Ma = 1$ |
| Supersonic | $Ma > 1$ |
| Transonic | about $0.8 \le Ma \le 1.2$ |
| Hypersonic | $Ma > 5$ |

The transonic and hypersonic bounds are not precise. They are defined more by the flow features (mixed subsonic and supersonic regions; very strong shocks and high temperatures) than by a Mach number.

Ernst Mach (PhD physics, Vienna 1860) photographed a supersonic bullet and its shock waves in 1887. The term "Mach number" was coined in 1929, 13 years after his death.

![[Mach Bullet Photograph.png|420]]
*Mach's 1887 photograph of a bullet in supersonic flight, with its bow shock.*

## Exam pattern
Every recent paper opens Q13 with: an aircraft at a given true airspeed and ambient temperature; find $Ma$ and the Mach cone angle.
1. Convert speed to m/s ($\div 3.6$ from km/h).
2. $a = \sqrt{1.4 \times 287 \times T}$.
3. $Ma = V/a$.
4. $\mu = \sin^{-1}(1/Ma)$ ([[Mach Waves and Shock Waves]]).

See [[Ex - Mach Number and Mach Cone (Rafale)]].

## Related
- [[Prandtl-Glauert Correction]]
- [[Critical Mach Number]]
- [[Mach Waves and Shock Waves]]

> [!quote] Source
> [[ENG2037 L6 - Compressible Flows.pdf#page=4|L6 slides 4–16]] · Anderson, *Introduction to Flight* §4.9, §5.21 (history of the Mach number)
