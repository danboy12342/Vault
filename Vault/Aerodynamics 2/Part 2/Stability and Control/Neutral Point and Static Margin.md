---
tags: [aero2/stability, aero2/derivation, aero2/memorise]
aliases: [Neutral point, Static margin, h_n, Tail volume coefficient, Tail volume ratio, V_H, CG limits]
lecture: Part II stability
---
# Neutral Point and Static Margin

Part of [[Flight Mechanics Part 2]] · follows [[Longitudinal Static Stability]] · applied in [[Ex - Static Margin with Conventional Tail]]

## Recap
From [[Longitudinal Static Stability]], with $x_{cg}$ measured aft of the wing lift and $l_t$ the distance from the wing lift to the tail lift:
$$\frac{\partial M_{CoG}}{\partial\alpha} = x_{cg}\frac{\partial L_w}{\partial\alpha} - (l_t - x_{cg})\frac{\partial L_t}{\partial\alpha}$$
The aircraft is statically stable when this is negative. The first term (wing) grows as the CG moves aft, and the second term (tail) shrinks, so there is a CG position where they cancel.

## The neutral point
Look for the "sweet spot": the CG position $h_n$ at which the derivative is **zero**, whatever the angle of attack. Set $x_{cg} = h_n$:
$$\frac{\partial M_{CoG}}{\partial\alpha} = h_n\frac{\partial L_w}{\partial\alpha} - (l_t - h_n)\frac{\partial L_t}{\partial\alpha} = 0$$
$$\boxed{h_n = \frac{\dfrac{\partial L_t}{\partial\alpha}}{\dfrac{\partial L_w}{\partial\alpha} + \dfrac{\partial L_t}{\partial\alpha}}\;l_t}$$

The neutral point lies **between the wing's aerodynamic centre and the tail**, at a fraction of $l_t$ equal to the tail's share of the total lift slope.

![[Neutral Point Location.png|600]]
*Left: the neutral point $h_n$ behind the wing lift. Right: $C_{M,cg}$ against $\alpha$ for CG positions $h$ ahead of, at, and behind the neutral point. Only $h < h_n$ gives the negative, stable slope.*

**Physical meaning.** Changes of lift due to a change of angle of attack act through the neutral point. So the neutral point is the **aerodynamic centre of the whole aircraft**: the point about which the total pitching moment does not change with $\alpha$. Compare the [[Aerodynamic Centre]] of an aerofoil, the same idea for one lifting surface.

| CG position | $\partial M/\partial\alpha$ | Result |
| :--- | :--- | :--- |
| Ahead of the neutral point | Negative | Statically stable |
| At the neutral point | Zero | Neutrally stable |
| Behind the neutral point | Positive | Statically unstable |

## The static margin
Another way to see this: imagine both $L_w$ and $L_t$ acting at a single virtual aerodynamic centre (the neutral point), a distance $h$ behind the CG. Then a change in total lift acts at arm $h$ and
$$M_{CoG} = -(L_w + L_t)\,h \quad\Rightarrow\quad \boxed{\frac{\partial M_{CoG}}{\partial\alpha} = -h\left(\frac{\partial L_w}{\partial\alpha} + \frac{\partial L_t}{\partial\alpha}\right)}$$

$h$ is the **static margin**. Equating this with the derivative from the moment balance and solving:
$$h = -x_{cg}\frac{\dfrac{\partial L_w}{\partial\alpha} + \dfrac{\partial L_t}{\partial\alpha}}{\dfrac{\partial L_w}{\partial\alpha} + \dfrac{\partial L_t}{\partial\alpha}} + l_t\frac{\dfrac{\partial L_t}{\partial\alpha}}{\dfrac{\partial L_w}{\partial\alpha} + \dfrac{\partial L_t}{\partial\alpha}} \quad\Rightarrow\quad \boxed{h = h_n - x_{cg}}$$

The static margin is simply **the distance from the CG forward of the neutral point**.
- $h$ must be **positive** for static stability.
- The **larger** $h$, the stronger the static longitudinal stability (and the heavier the aircraft feels in pitch).
- $h = 0$ is neutral stability; $h < 0$ is unstable.

![[Static Margin Stable and Unstable Regions.png|520]]
*CG anywhere in the green region (ahead of the neutral point) is stable; in the red region (behind it) the aircraft is unstable.*

![[Static Margin vs CG Position.png|520]]
*Static margin against CG position for the worked example aircraft. It falls linearly as the CG moves aft and reaches zero at the neutral point (about 0.54 $\bar c$ aft of the datum).*

## Non-dimensional form and the tail volume coefficient
It is usual to normalise $h$ by the wing mean chord $\bar c$. Substituting the lift derivatives from [[Longitudinal Static Stability]],
$$\frac{\partial L_w}{\partial\alpha} = \tfrac12\rho V^2 S_w a_w, \qquad \frac{\partial L_t}{\partial\alpha} = \tfrac12\rho V^2 S_t a_t\left(1 - \frac{\partial\epsilon}{\partial\alpha}\right)$$
and taking the wing term as dominant in the denominator ($\partial L_t/\partial\alpha \ll \partial L_w/\partial\alpha$, since the tail is small):
$$\boxed{\frac{h}{\bar c} = -\frac{x_{cg}}{\bar c} + \left(1 - \frac{\partial\epsilon}{\partial\alpha}\right)\frac{a_t}{a_w}V_H}$$
with the **horizontal tail volume coefficient** (tail volume ratio)
$$\boxed{V_H = \frac{S_t\,l_t}{S_w\,\bar c}}$$

If the wing and tail have the same lift curve slope, $a_t/a_w = 1$ and $h/\bar c = -x_{cg}/\bar c + (1 - \partial\epsilon/\partial\alpha)V_H$.

**What sets the static margin:**
| Parameter | Effect on stability |
| :--- | :--- |
| CG further forward | More stable (the $-x_{cg}$ term) |
| Bigger tail area $S_t$ or longer tail arm $l_t$ | More stable (larger $V_H$) |
| Tail lift slope $a_t$ higher (higher aspect ratio tail) | More stable |
| More downwash at the tail, $\partial\epsilon/\partial\alpha$ | Less stable |
| Wing lift slope $a_w$ higher | Less stable (the wing's destabilising effect is stronger) |

![[Static Margin vs Tail Volume.png|520]]
*Static margin against tail volume coefficient for the worked example ($x_{cg} = 0.36\bar c$, $a_t/a_w = 0.75$, $\partial\epsilon/\partial\alpha = 0.1$). Below $V_H \approx 0.53$ the aircraft would be unstable at this CG position.*

> [!warning] Sign of $x_{cg}$ in the worked example
> The derivation measures $x_{cg}$ positive aft of the wing lift and gives $h = -x_{cg} + h_n$. The lecture's worked example says "here we assume $x_{cg}$ is negative by default, hence ignoring the negative signs" and then writes $h/\bar c = x_{cg}/\bar c + \dots$ but substitutes $-0.36$. Both routes give the same number: the CG term **reduces** the static margin when the CG is aft of the datum. Keep the minus sign explicit in your own working.

> [!example] Lecture worked example
> Wing $a_w = 0.08$ /deg $= 4.57$ /rad, tail $a_t = 0.06$ /deg $= 3.44$ /rad, $\partial\epsilon/\partial\alpha = 0.1$, $V_H = 0.8$, CG at $0.36\bar c$ aft of the datum.
> $$\frac{h}{\bar c} = -0.36 + (1 - 0.1)\left(\frac{3.44}{4.57}\right)(0.8) = -0.36 + 0.54 = 0.18$$
> Positive, so the aircraft is statically stable. If the tail volume coefficient were made too small, the static margin would fall to unacceptable levels. Full working in [[Ex - Static Margin with Conventional Tail]].

## In practice
- The CG moves during a flight as fuel is burned and loads change, so every aircraft has a certified **aft CG limit**, set to keep a minimum positive static margin, and a **forward CG limit**, set by the elevator's ability to trim and to raise the nose for take-off and landing.
- Too large a static margin makes the aircraft hard to rotate and needs large trim loads on the tail, which cost drag.
- Fly-by-wire fighters are often flown with a small or negative static margin (relaxed static stability) and rely on the flight control computer for stability ([[Control Surfaces]]).

## Related
- [[Longitudinal Static Stability]]
- [[Trimmed Flight and Stability Derivatives]]
- [[Aerodynamic Centre]]: the single-aerofoil version of the neutral point

> [!quote] Source
> [[ENG2037 P2 - Control and Stability.pdf#page=24|Control and stability slides 24–34]] · Leishman, *Introduction to Aerospace Flight Vehicles*, longitudinal stability chapter · Anderson, *Introduction to Flight* §7.8–7.10 ([[Reading List]])
