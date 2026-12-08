---
tags: [aero2/aerofoils, aero2/concept, aero2/memorise]
aliases: [Lift and drag definitions, Normal and axial force, Pitching moment sign convention, L D N A]
lecture: L2
---
# Aerodynamic Forces and Moments

Part of [[Aerodynamics Part 1]] · builds on [[Aerofoil Geometry and NACA Series]] · leads to [[Force and Moment Coefficients]]

## The only two sources of aerodynamic force
However complicated the body, nature has only two ways of transmitting an aerodynamic force to it:

1. The **pressure distribution** $p(s)$ over the surface, which acts **normal** to the surface.
2. The **shear stress distribution** $\tau(s)$ over the surface, which acts **tangential** to the surface and is caused by friction (viscosity).

Both have units of force per unit area, N m$^{-2}$.

![[Pressure and Shear on Surface.png|420]]
*At each point on the surface, p acts normal to the surface and τ acts tangentially.*

Integrating $p$ and $\tau$ over the whole surface gives one **resultant aerodynamic force** $R$ and one **moment** $M$. Every force in the course (lift, drag, normal force, axial force, skin friction drag, pressure drag, induced drag, wave drag) is a component or a part of this resultant. Keeping that in mind makes later topics much easier: induced drag, for example, is just a change in the pressure distribution that tilts $R$ backwards ([[Induced Drag]]).

![[Resultant Force and Moment.png|440]]
*The integrated effect of p and τ is a resultant force R and a moment M.*

## Two ways to split R
The free stream velocity far ahead of the body, $V_\infty$, is called the **relative wind**. The **angle of attack** $\alpha$ is the angle between the chord line $c$ and $V_\infty$.

| System | Component | Definition |
| :--- | :--- | :--- |
| Wind axes | Lift $L$ | Component of $R$ **perpendicular to $V_\infty$** |
| | Drag $D$ | Component of $R$ **parallel to $V_\infty$** |
| Body (chord) axes | Normal force $N$ | Component of $R$ **perpendicular to the chord** |
| | Axial force $A$ | Component of $R$ **parallel to the chord** |

![[Lift Drag Normal Axial Geometry.png|520]]
*The LD and NA systems are rotated relative to each other by the angle of attack α.*

### Converting between them
From the geometry above, rotating by $\alpha$:
$$\boxed{L = N\cos\alpha - A\sin\alpha} \qquad \boxed{D = N\sin\alpha + A\cos\alpha}$$

Why bother with $N$ and $A$? Because they are what you can actually **measure from surface pressures**. In the lab you measure $p$ on the upper and lower surfaces; integrating along the chord gives $N$ (and in principle $A$), and you then convert to $L$ with the formula above. See [[Lift from Pressure Distribution]] and [[Pressure Distribution Lab]].

> [!tip] Small-angle shortcut
> For $\alpha \lesssim 5^\circ$, $\cos\alpha \approx 1$ and $\sin\alpha \approx 0$, so $L \approx N$. For an aerofoil with attached flow, $A$ is also small. This is why the lab and the exam treat $c_l \approx c_n$ at small $\alpha$.

> [!warning] Do not drop the $\sin\alpha$ term at large angles
> Tutorial Q28: $C_N = 0.8$, $C_A = 0.06$ at $\alpha = 6^\circ$ gives $C_L = 0.789$ but $C_D = 0.143$. The drag is more than double $C_A$ because $N\sin\alpha$ contributes $0.084$. At small $\alpha$ the normal force barely changes lift but makes a big difference to drag. See [[Ex - Normal and Axial to Lift and Drag]].

## Pitching moment and its sign
The moment depends on the point you take moments about. The course usually takes moments about the **leading edge** or the **quarter chord**.

**Convention:** a moment that tends to **increase $\alpha$ (nose up) is positive**; one that decreases $\alpha$ (nose down) is negative.

![[Positive Pitching Moment.png|380]]
*Positive (nose-up) pitching moment.*

![[Negative Pitching Moment.png|380]]
*Negative (nose-down) pitching moment.*

The lift on a cambered aerofoil usually produces a nose-down moment about the leading edge, so $M'_{LE}$ is normally negative. That sign appears again in the [[Aerofoil Centre of Pressure]] definition, $x_{cp} = -M'_{LE}/N'$, where the minus sign turns a negative moment into a positive distance.

## Putting it together
For a 2D aerofoil (per unit span, marked with primes, $L'$, $D'$, $M'$), the full description of the aerodynamic load is:
- $L'$ and $D'$ (or $N'$ and $A'$), and
- $M'$ about a stated point.

Where you put the force changes the moment you need to quote with it. The three equivalent systems are covered in [[Aerofoil Centre of Pressure]].

## Related
- [[Force and Moment Coefficients]] for the non-dimensional versions
- [[Lift from Pressure Distribution]] for the integrals that give $N$ and $A$ from $p$
- [[Skin Friction Drag]] for the shear stress contribution

> [!quote] Source
> [[ENG2037 L2 - Aerofoils.pdf#page=21|L2 slides 21–26]] · Anderson, *Introduction to Flight* §5.2 to 5.3, Example 5.6, *Fundamentals of Aerodynamics* §1.5
