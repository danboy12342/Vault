---
tags: [aero2/aerofoils, aero2/concept, aero2/derivation]
aliases: [Centre of pressure (aerofoil), xcp, CP, Centre of pressure location]
lecture: L3
---
# Aerofoil Centre of Pressure

Part of [[Aerodynamics Part 1]] · follows from [[Lift from Pressure Distribution]] · compared with the [[Aerodynamic Centre]]

## The question
The pressure and shear distributions are spread over the whole surface. We have collapsed them into a single resultant $R$ (components $N$ and $A$). But where along the chord should that resultant be placed so that it has the same effect as the real distributed load?

It must be placed so that it produces the **same moment** as the distributed load. So take moments about the leading edge.

## Definition
Place $A$ along the chord line (so it has no moment arm about the LE), and put $N$ at distance $x_{cp}$ from the leading edge.

![[Centre of Pressure Location.png|460]]
*The resultant placed at the centre of pressure reproduces the leading edge moment.*

$$M'_{LE} = -x_{cp}N' \quad\Rightarrow\quad \boxed{x_{cp} = -\frac{M'_{LE}}{N'}}$$

The minus sign is because of the sign convention ([[Aerodynamic Forces and Moments]]): nose-up moments are positive, and an upward normal force acting behind the leading edge clearly gives a **nose-down** (negative) moment. So $M'_{LE} < 0$ and $x_{cp} > 0$.

At small angles $N' \approx L'$, so
$$x_{cp} \approx -\frac{M'_{LE}}{L'}$$

**Property:** if you take moments about the centre of pressure, the integrated effect of the distributed load is zero, $M'_{cp} = 0$. It is the point where the aerofoil can be "balanced" by the resultant force alone.

## The trouble with the centre of pressure
As $L' \to 0$, $x_{cp} \to \infty$. On a cambered aerofoil at the zero-lift angle there is still a nose-down moment (a pure couple), so no finite position for a zero force can reproduce it. More generally $x_{cp}$ moves as $\alpha$ changes: it moves forward as $\alpha$ increases on a typical cambered section.

That makes the centre of pressure a poor reference for stability and structural work. Hence the [[Aerodynamic Centre]].

## Equivalent force systems
The resultant can be placed **anywhere**, as long as you quote the moment about that same point.

![[Equivalent Force Systems.png|600]]
*Three equivalent ways to represent the same aerodynamic load: at the leading edge with M'_LE, at the quarter chord with M'_c/4, and at the centre of pressure with zero moment.*

Relating the three (taking $L' \approx N'$):
$$M'_{LE} = -\frac{c}{4}L' + M'_{c/4} = -x_{cp}L'$$
So
$$x_{cp} = \frac{c}{4} - \frac{M'_{c/4}}{L'}$$
and in coefficient form
$$\frac{x_{cp}}{c} = \frac14 - \frac{c_{m,c/4}}{c_l}$$

> [!example] Numbers
> NACA 2412 at $\alpha = 4^\circ$: $c_l \approx 0.65$, $c_{m,c/4} \approx -0.045$. Then $x_{cp}/c = 0.25 + 0.045/0.65 = 0.319$. At $\alpha = 8^\circ$, $c_l \approx 1.05$ and $x_{cp}/c = 0.25 + 0.045/1.05 = 0.293$. The centre of pressure moves forward as $\alpha$ increases, towards $c/4$.
>
> For a symmetric section, $c_{m,c/4} = 0$ and $x_{cp} = c/4$ at every angle in the linear range.

## Getting $x_{cp}$ from a $C_p$ distribution
Taking moments of each strip about the leading edge (lower minus upper, with the normal-force arm $x$):
$$c_{m,LE} = \frac{1}{c^2}\int_0^c (C_{p,u} - C_{p,l})\,x\,dx$$
(axial terms and shear are neglected). Then $x_{cp}/c = -c_{m,LE}/c_n$. This is a natural extension of the [[Pressure Distribution Lab]] analysis.

## Comparison with the fluids version
In [[Fluid Dynamics Block 2/Fluid Statics/Centre of Pressure|hydrostatics]] (ENG2085) the centre of pressure on a submerged plane is fixed by geometry and depth. Here it depends on the flow and moves with $\alpha$, which is exactly why aerodynamicists prefer the aerodynamic centre.

## Related
- [[Aerodynamic Centre]] for the point where the moment does not change with $\alpha$
- [[Neutral Point and Static Margin]], where the same idea is applied to the whole aircraft

> [!quote] Source
> [[ENG2037 L3 - Aerodynamic Principles.pdf#page=27|L3 slides 27–30]] · Anderson, *Introduction to Flight* §5.2 to 5.4
