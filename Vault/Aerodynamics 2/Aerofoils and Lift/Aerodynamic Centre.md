---
tags: [aero2/aerofoils, aero2/concept, aero2/derivation, aero2/memorise]
aliases: [AC, Aerodynamic center, x_ac, cm_ac, Quarter chord moment]
lecture: L3
---
# Aerodynamic Centre

Part of [[Aerodynamics Part 1]] · fixes the problem with the [[Aerofoil Centre of Pressure]] · the aircraft-level version is the [[Neutral Point and Static Margin|neutral point]]

## Definition
In general the moment about a point on an aerofoil changes with $\alpha$. But there is **one point** about which the moment is **independent of $\alpha$**. That point is the **aerodynamic centre** (AC):
$$\frac{dc_{m,ac}}{d\alpha} = 0$$

For a **symmetric** aerofoil, thin aerofoil theory puts the AC exactly at the **quarter chord**, and the moment there is zero: $c_{m,c/4} = 0$. For a cambered aerofoil thin aerofoil theory still puts the AC at $c/4$, with a constant, negative $c_{m,ac}$. (The derivation needs thin aerofoil theory, which is 3rd year, so it is not examinable here.)

![[NACA 2412 Lift and Moment Data.png|480]]
*In the data, c_m,c/4 is close to flat in the linear range, and c_m,ac is plotted as a constant on the drag chart.*

For a **real** aerofoil, the AC is close to, but not exactly at, the quarter chord. The lecture derives where it is from measured data.

## Locating the AC from data
Let $\bar x_{ac}$ be the AC position as a fraction of chord. Work with the lift and moment system around the quarter chord, which is what the data sheets give.

![[Aerodynamic Centre Moments.png|460]]
*Lift and moment represented at the quarter chord (left) and at the aerodynamic centre, distance c·x̄_ac from the LE.*

**Step 1: moments about the AC.** The lift at the quarter chord acts at a distance $c(\bar x_{ac} - 0.25)$ ahead of the AC, giving a nose-up moment:
$$M'_{ac} = L'c\left(\bar x_{ac} - 0.25\right) + M'_{c/4}$$

**Step 2: non-dimensionalise** (divide by $q_\infty c^2$):
$$c_{m,ac} = c_l\left(\bar x_{ac} - 0.25\right) + c_{m,c/4}$$

**Step 3: differentiate with respect to $\alpha$.**
$$\frac{dc_{m,ac}}{d\alpha} = \frac{dc_l}{d\alpha}\left(\bar x_{ac} - 0.25\right) + \frac{dc_{m,c/4}}{d\alpha}$$

**Step 4: apply the definition.** The left side is zero by definition of the AC. Below the stall both slopes are constant, so call them
$$\frac{dc_l}{d\alpha} \equiv a_0, \qquad \frac{dc_{m,c/4}}{d\alpha} \equiv m_0$$
$$0 = a_0\left(\bar x_{ac} - 0.25\right) + m_0$$

$$\boxed{\bar x_{ac} = -\frac{m_0}{a_0} + 0.25}$$

Since $a_0$ and $m_0$ are constants in the linear range, $\bar x_{ac}$ is a **fixed point** on the aerofoil. That is the whole point: unlike $x_{cp}$, it does not move.

> [!example] Using the formula
> Suppose data give $c_{m,c/4} = -0.040$ at $\alpha = 0^\circ$ and $-0.035$ at $\alpha = 10^\circ$, and $c_l = 0.25$ and $1.30$ at those angles.
> $m_0 = (-0.035 + 0.040)/10 = 5\times10^{-4}$ per degree, $a_0 = (1.30 - 0.25)/10 = 0.105$ per degree.
> $\bar x_{ac} = -5\times10^{-4}/0.105 + 0.25 = 0.245$. The AC is $0.5\%$ of the chord ahead of the quarter chord.
>
> Watch the sign: if $c_{m,c/4}$ becomes **more negative** with $\alpha$ ($m_0 < 0$), then $\bar x_{ac} > 0.25$ and the AC is **behind** the quarter chord.

## Why the AC matters
- It lets you describe the aerodynamic load with **a force that changes with $\alpha$** plus **a moment that does not**. That is much easier to use than a moving centre of pressure.
- Structural and stability analysis place the wing lift at the AC. In [[Longitudinal Static Stability]] the wing lift $L_w$ acts at the wing AC, and the moment about the CG then depends only on the CG–AC distance.
- The **neutral point** is the aerodynamic centre of the whole aircraft, see [[Neutral Point and Static Margin]].

## Comparing the three points

| Point | Moment about it | Moves with $\alpha$? |
| :--- | :--- | :--- |
| Leading edge | $M'_{LE}$, changes strongly with $\alpha$ | Fixed point, moment varies |
| [[Aerofoil Centre of Pressure|Centre of pressure]] | Zero by definition | Yes, and $\to\infty$ as $L\to0$ |
| Aerodynamic centre | $M'_{ac}$, constant | No |
| Quarter chord | $M'_{c/4}$, nearly constant | Fixed point; equals the AC in thin aerofoil theory |

## Related
- [[Lift Curve and Aerofoil Data]] for reading $a_0$ and $m_0$
- [[Aerofoil Centre of Pressure]] for $x_{cp}/c = 1/4 - c_{m,c/4}/c_l$

> [!quote] Source
> [[ENG2037 L3 - Aerodynamic Principles.pdf#page=31|L3 slides 31–36]] · Anderson, *Introduction to Flight* §5.3 to 5.4, Examples 5.8 and 5.9 (moment transfer)
