---
tags: [aero2/eom, aero2/stability, aero2/example]
answer: "L_W = W/(1 − a), l1/l2 = a; thrust below the CG adds a nose-up moment and reduces the tail download needed"
source-problem: EoM worked example (level flight force and moment balance)
---
# Ex - Level Flight Trim with Tail Load

Uses [[Level Flight and Climb]] · [[Trimmed Flight and Stability Derivatives]] · [[Longitudinal Static Stability]]

> [!question] Worked example
> The aircraft's weight acts at its centre of gravity. The wing lift $L_W$ acts at the aerodynamic centre, a distance $l_1$ behind the CG. The tail carries a download $L_T$ at a distance $l_2$ behind the CG. Thrust $T$ acts a distance $l_3$ below the CG. First assume the thrust/pitch coupling is zero ($l_3 = 0$). What must the balance of forces and moments be in straight, level, unaccelerated flight at constant airspeed? If $L_T = aL_W$ where $a$ is a constant, what is $L_W$? Find the relationship between $l_2$ and $l_1$. If the thrust/pitch coupling is now included, how does this affect the moment trim?

![[Thrust Pitch Coupling.png|460]]
*The aircraft in the example. The wing lift acts just behind the CG; the tail pushes down; the thrust line is below the CG.*

## Plan
Write the three trim equations for the longitudinal plane: horizontal force, vertical force, and pitching moment about the CG, all equal to zero.

## Working
**Horizontal:** $T = D$.

**Vertical.** Wing lift up, tail load down, weight down:
$$L_W - L_T - W = 0 \quad\Rightarrow\quad L_W - aL_W = W \quad\Rightarrow\quad \boxed{L_W = \frac{W}{1 - a}}$$
The wing has to carry **more than the weight**, because it also has to carry the tail download.

**Pitching moment about the CG** (nose up positive). Wing lift behind the CG pitches the nose down; the tail download behind the CG pitches the nose up:
$$-L_W l_1 + L_T l_2 = 0 \quad\Rightarrow\quad L_W l_1 = L_T l_2 = aL_W l_2 \quad\Rightarrow\quad \boxed{\frac{l_1}{l_2} = a}$$

**With thrust/pitch coupling.** Thrust acting forward along a line $l_3$ below the CG produces a nose-up moment $Tl_3$. The moment balance becomes
$$-L_W l_1 + L_T l_2 + T l_3 = 0 \quad\Rightarrow\quad L_T = \frac{L_W l_1 - T l_3}{l_2}$$
The thrust supplies part of the nose-up moment, so **less tail download** is needed for trim, and the wing lift needed falls slightly too. But since $T = D$ changes with speed and throttle, the trim now changes whenever the power setting changes.

## Answer
- $T = D$, $L_W - L_T = W$, $L_W l_1 = L_T l_2$.
- $L_W = W/(1 - a)$ and $l_1/l_2 = a$.
- With thrust below the CG, $L_T = (L_W l_1 - T l_3)/l_2$: the tail load needed for trim decreases, and adding power pitches the nose up, which must be retrimmed.

## Notes
- The tail download is a penalty: it adds to the lift the wing must make, and so adds induced drag (trim drag). Moving the CG aft reduces it, at the cost of static margin ([[Neutral Point and Static Margin]]).
- Underwing-engined airliners pitch nose up when power is added, for exactly this reason. Pilots learn to expect it on a go-around.

> [!quote] Source
> [[ENG2037 P2 - Equations of Motion.pdf#page=20|EoM slides 20–21]] (level flight) · [[ENG2037 Worked Examples - EoM.pdf#page=1|worked examples p.1–2]]
