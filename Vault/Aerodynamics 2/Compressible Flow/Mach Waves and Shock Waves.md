---
tags: [aero2/compressible, aero2/concept, aero2/past-exam]
aliases: [Mach wave, Mach angle, Mach cone, Normal shock, Oblique shock, Shock relations]
lecture: L6
---
# Mach Waves and Shock Waves

Part of [[Aerodynamics Part 1]] · supersonic part of Lecture 6 · leads to [[Supersonic Aerofoils and Wave Drag]]

## The beeper picture
Pressure waves spread out from a source as spheres at the speed of sound. Picture a beeper releasing a signal at equal time intervals. Each circle in the diagrams is the cross-section of one pressure wave.

**Subsonic ($V < a$).** The beeps always move outward ahead of the beeper. The air ahead "hears" it coming and can start moving out of the way before it arrives.

![[Subsonic Source Wavefronts.gif|380]]
*Subsonic source: wavefronts bunch up ahead but always stay ahead of the source.*

**Sonic ($V = a$).** Each wave is emitted at the point the previous wave front has just reached. The waves pile up into a single front, tangent to all of them, at $90^\circ$ to the direction of motion: a **normal shock wave**.

**Supersonic ($V > a$).** Each new wave is released **ahead** of where the previous wave front has got to. The fronts pile up along a cone at an angle less than $90^\circ$ to the direction of motion: an **oblique shock wave**.

![[Supersonic Source Wavefronts.gif|380]]
*Supersonic source: the envelope of the wavefronts is the Mach cone.*

![[Mach Cone Wavefronts.png|380]]

## Mach angle
The tangent line along which the pressure waves stack up is a **Mach wave**. Air communicates by pressure waves, so the air ahead of the Mach wave has **no warning** that the aircraft is coming.

In time $t$, the source moves $Vt$ while a wave spreads $at$. From the right-angled triangle:
$$\sin\mu = \frac{at}{Vt} = \frac{a}{V} = \frac{1}{Ma} \quad\Rightarrow\quad \boxed{\mu = \sin^{-1}\left(\frac{1}{Ma}\right)}$$
$\mu$ is the **Mach angle**, the half-angle of the **Mach cone**.

![[Mach Angle vs Mach Number.png|500]]
*Mach angle against Mach number: 90° at Ma = 1, 41.8° at 1.5, 30° at 2, 19.5° at 3.*

![[Mach Wave Angle.png|420]]
*A Mach wave at angle μ from a very thin object.*

> [!example] Shock reaching the ground (Tutorial Q18)
> Mach 2.5 at 10 km: $\mu = \sin^{-1}(1/2.5) = 23.6^\circ$. The Mach wave from the nose reaches the ground a horizontal distance $d = h/\tan\mu = 10/\tan 23.6^\circ = 22.9$ km behind the aircraft.

## Mach waves vs shock waves
In reality a Mach wave only forms on a **very thin** object, like a needle. A **thicker** object, like a wedge, creates a stronger disturbance: an **oblique shock wave** at angle $\beta$ to the free stream, with
$$\beta > \mu$$
A Mach wave is the limiting case: an **infinitely weak** oblique shock.

![[Oblique Shock on Wedge.png|460]]
*Supersonic flow over a wedge creates an oblique shock at β > μ.*

![[Shock Schlieren.png|440]]
*Schlieren image showing shock waves on a supersonic model.*

## Normal shock relations (past papers)
Recent past papers (2023, 2024, 2025 Q13c or Q13d) give the normal shock relations and a table, and ask for the downstream Mach number and temperature. The formulas are provided in the paper, but you need to be able to use them. Upstream state 1, downstream state 2:
$$Ma_2^2 = \frac{1 + \frac{\gamma - 1}{2}Ma_1^2}{\gamma Ma_1^2 - \frac{\gamma - 1}{2}}$$
$$\frac{T_2}{T_1} = \left[1 + \frac{2\gamma}{\gamma + 1}\left(Ma_1^2 - 1\right)\right]\frac{2 + (\gamma - 1)Ma_1^2}{(\gamma + 1)Ma_1^2}$$

Facts to know:
- Upstream of a normal shock the flow is **supersonic**; downstream it is always **subsonic**: $Ma_2 < 1$.
- Pressure, density and temperature **rise** across the shock; velocity falls.
- Total pressure **falls** ($p_{02}/p_{01} < 1$): the shock is not isentropic, and that loss is the origin of wave drag.
- The gas matters through $\gamma$: the papers use CO₂ ($\gamma = 1.2996$) and helium ($\gamma = 1.667$) as well as air.

**Table interpolation part:** find the two rows either side of $Ma_1$ and linearly interpolate, e.g. for $Ma_1 = 1.56$ between 1.5 and 1.6: $Ma_2 = 0.694 + 0.6(0.660 - 0.694) = 0.674$.

See [[Ex - Normal Shock in Carbon Dioxide (2025 Q13c)]].

## Related
- [[Supersonic Aerofoils and Wave Drag]] for the force a shock produces on a body
- [[Swept Wings and the Area Rule]] for keeping wings inside the Mach cone
- [[Speed of Sound and Mach Number]]

> [!quote] Source
> [[ENG2037 L6 - Compressible Flows.pdf#page=39|L6 slides 39–46]] · Anderson, *Introduction to Flight* §5.11, §4.11 (normal shock)
