---
tags: [aero2/helicopters, aero2/derivation, aero2/memorise, aero2/past-exam]
aliases: [Actuator disk, Hover induced velocity, Momentum theory, Rankine-Froude, vh]
lecture: L7
---
# Momentum Theory in Hover

Part of [[Aerodynamics Part 1]] · the core derivation of Lecture 7 · extended in [[Momentum Theory in Climb]]

## Background
Momentum theory was developed for marine propellers by **Rankine** (1865) and **Froude** (1885), and extended to include swirl in the slipstream by Betz (1920). It predicts rotor performance in hover and climb. Rankine was Regius Professor of Civil Engineering and Mechanics at the University of Glasgow from 1855 until his death in 1872.

![[W J M Rankine.jpg|220]]
*W. J. M. Rankine.*

## The actuator disk
The rotor's downwash creates an upward thrust. The relationship between thrust and air velocity comes from Newtonian mechanics. To make that tractable, replace the rotor by an **actuator disk**: an infinitely thin disk of area $A$ that adds momentum and energy to the air passing through it uniformly, with no swirl and no losses.

![[Actuator Disk Velocity and Pressure.png|620]]
*Slipstream, velocity and static pressure through an actuator disk in hover (schematic, flow from top to bottom).*

Follow the air from far above to far below:
1. Far above, the air is at rest at atmospheric pressure $p_\infty$.
2. As it is **sucked towards the disk**, it speeds up and its static pressure **falls** below $p_\infty$. At the disk it reaches the induced velocity $v_i$ and pressure $p_i$.
3. **At the disk** there is a sudden **jump** in pressure, $\Delta p$. The velocity is continuous through the disk (continuity: same area just above and below).
4. Below the disk the pressure **decreases back to atmospheric**, and the air keeps accelerating, reaching $v_\infty$ far downstream in the wake.
5. Because the velocity increases continuously from zero, the slipstream **contracts**.

This description is exactly what 2025 Q13d(i) and 2023 Q13e ask for.

## Derivation
Bernoulli can't be applied **through** the disk (energy is added there), but it can be applied separately **above** and **below** it.

**Above the disk** (far upstream to just above):
$$p_\infty = p_i + \tfrac12\rho v_i^2$$

**Below the disk** (just below to far downstream):
$$p_i + \Delta p + \tfrac12\rho v_i^2 = p_\infty + \tfrac12\rho v_\infty^2$$

**Subtract** to eliminate $p_i$:
$$\Delta p = \tfrac12\rho v_\infty^2$$

**Momentum.** The thrust equals the rate of change of momentum of the air, which starts at rest and leaves at $v_\infty$:
$$F_T = \dot m\,v_\infty, \qquad \dot m = \rho A v_i$$
$$F_T = \rho A v_i v_\infty \quad\Rightarrow\quad \frac{F_T}{A} = \Delta p = \rho v_i v_\infty$$

**Combine** the two expressions for $\Delta p$:
$$\tfrac12\rho v_\infty^2 = \rho v_i v_\infty \quad\Rightarrow\quad \boxed{v_\infty = 2v_i}$$

Half of the velocity given to the air is added **above** the disk and half **below** it.

**Thrust and induced velocity:**
$$\boxed{F_T = 2\rho A v_i^2} \qquad\Longleftrightarrow\qquad \boxed{v_i = \sqrt{\frac{F_T}{2\rho A}}}$$

In hover the induced velocity is given its own symbol, $v_i = v_h$:
$$v_h = \sqrt{\frac{F_T}{2\rho A}}$$

## Power
The ideal power is the thrust times the velocity at the disk:
$$P = F_T v_i = F_T v_h = \frac{F_T^{3/2}}{\sqrt{2\rho A}}$$
This is the **ideal** (induced) power. A real rotor also needs profile power to overcome blade drag; the ratio of ideal to actual power is the **figure of merit** (typically 0.6 to 0.8). See [[Rotor Coefficients and Figure of Merit]] for the coefficient form, profile power and solidity, and [[Blade Element Theory]] for how the blades produce the thrust.

## Total pressure through the disk (2025 Q13d(ii))
Total pressure $p_0 = p + \tfrac12\rho v^2$ is constant along a streamline where no energy is added:
- **above** the disk, $p_0 = p_\infty$ (the air started at rest at atmospheric pressure),
- **across** the disk, it jumps by exactly $\Delta p$ (the velocity is continuous, the static pressure jumps),
- **below**, it stays at $p_\infty + \Delta p$ all the way to the wake, where $p = p_\infty$ and $\tfrac12\rho v_\infty^2 = \Delta p$.

So the total pressure plot is a **step**: flat at $p_\infty$ above, a jump of $\Delta p$ at the disk, flat below.

## Example
> [!example] Alouette III in hover (2025 Q13e)
> Rotor diameter 11.02 m, mass 2100 kg, engine at 400 kW, sea level ISA.
> - $A = \pi(11.02)^2/4 = 95.4$ m², $F_T = W = 2100 \times 9.81 = 20.6$ kN.
> - $v_h = \sqrt{20{,}601/(2 \times 1.225 \times 95.4)} = 9.39$ m/s.
> - Disk loading $DL = F_T/A = 216$ N/m².
> - Power loading $PL = F_T/P = 20{,}601/400{,}000 = 0.0515$ N/W.
> - Ideal power $F_T v_h = 193$ kW, so the figure of merit is about $193/400 = 0.48$.
> Full working: [[Ex - Alouette Hover (2025 Q13e)]].

## Where the momentum equation comes from
Leishman (ch. 23, Momentum Equations) derives the general integral momentum equation for a fixed (Eulerian) control volume:

$$\sum\mathbf F = \underbrace{\iiint_{CV}\rho\mathbf f\,d\mathcal V}_{\text{body}} \underbrace{- \oiint_{CS}p\,d\mathbf A}_{\text{pressure}} + \underbrace{\mathbf F_{viscous}}_{\text{shear}} = \underbrace{\frac{\partial}{\partial t}\iiint_{CV}\rho\mathbf V\,d\mathcal V}_{\text{unsteady}} + \underbrace{\oiint_{CS}(\rho\mathbf V\cdot d\mathbf A)\mathbf V}_{\text{net momentum outflow}}$$

The actuator disk analysis above is this equation with every simplification switched on: steady (no unsteady term), inviscid, no body forces, and a control volume drawn round the whole slipstream so that the pressure on its boundary is $p_\infty$ everywhere and the pressure integral vanishes. What is left is the one-dimensional form "force on the fluid = mass flow × change in velocity", i.e. $F_T = \dot m v_\infty$. Leishman's point (ch. 21) is that this is an **integral** model: it gives the total thrust without needing to know the flow at every point on the blades, which would need a differential (blade element) model.

## Related
- [[Rotor Coefficients and Figure of Merit]], [[Blade Element Theory]]
- [[Vertical Descent Vortex Ring and Autorotation]]
- [[Momentum Theory in Climb]]
- [[Disk Loading Power Loading and Ground Effect]]
- Fluids background: [[Bernoulli Equation]] and its limitations, [[Bernoulli Limitations]]

> [!quote] Source
> [[ENG2037 L7 - Helicopters.pdf#page=8|L7 slides 8–11]] · Seddon and Newman, *Basic Helicopter Aerodynamics*, ch. 2
