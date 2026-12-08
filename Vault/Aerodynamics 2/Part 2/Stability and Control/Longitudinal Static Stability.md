---
tags: [aero2/stability, aero2/derivation, aero2/memorise]
aliases: [Longitudinal stability, Pitch stability, Pitching moment about CG, Tail contribution, Downwash at the tail]
lecture: Part II stability
---
# Longitudinal Static Stability

Part of [[Flight Mechanics Part 2]] · uses [[Trimmed Flight and Stability Derivatives]] · followed by [[Neutral Point and Static Margin]]

## What decides pitch stability
Longitudinal static stability is the aircraft's initial response in pitch and angle of attack after a disturbance. From [[Trimmed Flight and Stability Derivatives]], it is stable when the pitching moment about the centre of gravity falls as angle of attack rises: $\partial M_{cg}/\partial\alpha < 0$.

Every part of the aircraft contributes to $M_{cg}$, and several of them change during a flight:
- The **centre of gravity (CG) may change**: fuel burn, passengers, cargo, stores released.
- The **centre of pressure (CP) may change**: it moves with angle of attack on a cambered wing ([[Aerofoil Centre of Pressure]]).
- **Propulsion contributes**: thrust acting below or above the CG gives a pitching moment (thrust/pitch coupling).
- **Stabilisers can be adjusted**: the trimmable tailplane or elevator resets the trim point.

![[Thrust Pitch Coupling.png|460]]
*Forces on an aircraft in level flight. Thrust from engines mounted below the CG gives a nose-up moment (thrust/pitch coupling), which must be balanced by the tail. Dashed outlines show the aircraft pitching about the CG.*

![[Component Pitching Moments.png|540]]
*Contributions of the components to $M_{cg}$ against $\alpha$. The wing alone and the fuselage alone are destabilising (positive slope). The tail alone is strongly stabilising (negative slope). The complete aircraft is statically stable because the tail wins, and it is trimmed where the total line crosses zero.*

This is the main message: **the horizontal tail provides most of the pitch stability**. A wing by itself, with its aerodynamic centre ahead of the CG, is destabilising; a fuselage is destabilising. The tail, a long way behind the CG, gives a large restoring moment for a small change in its lift.

## Deriving the pitching moment
The lecture keeps only the lift of the wing and the tail, since these are the primary contributions. Measure the CG position $x_{cg}$ **aft of the wing's lift point** (the wing leading edge or aerodynamic centre in the lecture sketch), positive towards the tail. The tail lift acts a distance $l_t$ behind the wing lift.

![[Wing and Tail Lift Moment Arms.png|520]]
*Aircraft in level flight. Wing lift $L_w$, tail lift $L_t$, the CG a distance $x_g$ behind the wing lift, and the tail arm $l_t$. $\eta$ is the elevator angle.*

Taking moments about the CG, **nose up positive**:
$$\boxed{M_{CoG} = L_w x_{cg} - L_t\,(l_t - x_{cg})}$$
- Wing lift acts **ahead** of the CG, so upward wing lift pitches the nose **up**: $+L_w x_{cg}$.
- Tail lift acts **behind** the CG at distance $l_t - x_{cg}$, so upward tail lift pitches the nose **down**: $-L_t(l_t - x_{cg})$.

In trim, all forces and moments sum to zero, so $M_{CoG} = 0$ and $L_w + L_t = W$ (neglecting thrust and drag moments).

## Wing and tail lift
**Wing lift**, linear lift curve with zero-lift angle $\alpha_0$:
$$L_w = \tfrac12\rho V_\infty^2 S_w C_{L_w} = \tfrac12\rho V_\infty^2 S_w\frac{\partial C_{L_w}}{\partial\alpha}(\alpha - \alpha_0)$$

**Tail lift.** The tail sees the angle of attack reduced by the wing's **downwash** $\epsilon$ ([[Wingtip Vortices and Downwash]]), and its lift also depends on the elevator deflection $\eta$:
$$L_t = \tfrac12\rho V_\infty^2 S_t C_{L_t} = \tfrac12\rho V_\infty^2 S_t\left[\frac{\partial C_{L_t}}{\partial\alpha}\left(\alpha - \frac{\partial\epsilon}{\partial\alpha}\alpha\right) + \frac{\partial C_{L_t}}{\partial\eta}\eta\right]$$

- $\partial\epsilon/\partial\alpha$ is the **downwash gradient**: how much the downwash angle at the tail grows per unit wing angle of attack. Typical values are 0.1 to 0.5. It reduces the tail's effective lift curve slope by the factor $(1 - \partial\epsilon/\partial\alpha)$.
- $\partial C_{L_t}/\partial\eta$ is the elevator effectiveness. At a fixed elevator setting (stick fixed) the $\eta$ term does not change with $\alpha$, so it sets the trim point but not the stability.

> [!warning] Slide slip
> On the slides the second form of $L_t$ is written with $S_w$. It should be the **tail** area $S_t$, as in the first form. The $S_t/S_w$ ratio is what produces the tail volume coefficient later.

## The stability derivative
Differentiate $M_{CoG}$ with respect to $\alpha$, with the CG and $l_t$ fixed:
$$\boxed{\frac{\partial M_{CoG}}{\partial\alpha} = x_{cg}\frac{\partial L_w}{\partial\alpha} - (l_t - x_{cg})\frac{\partial L_t}{\partial\alpha}}$$
with
$$\frac{\partial L_w}{\partial\alpha} = \tfrac12\rho V_\infty^2 S_w a_w, \qquad \frac{\partial L_t}{\partial\alpha} = \tfrac12\rho V_\infty^2 S_t a_t\left(1 - \frac{\partial\epsilon}{\partial\alpha}\right)$$
where $a_w = \partial C_{L_w}/\partial\alpha$ and $a_t = \partial C_{L_t}/\partial\alpha$.

For stability we need this to be **negative**:
$$x_{cg}\frac{\partial L_w}{\partial\alpha} < (l_t - x_{cg})\frac{\partial L_t}{\partial\alpha}$$

Reading the terms:
- The **wing term** is destabilising when the CG is behind the wing lift ($x_{cg} > 0$), and it grows as the CG moves aft.
- The **tail term** is stabilising, and it grows with tail area $S_t$, tail arm $l_t$, tail lift slope $a_t$, and with less downwash.
- Moving the **CG forward** shrinks the destabilising term and lengthens the tail arm, so it always makes the aircraft more stable.

There is one CG position where the two terms balance and the derivative is exactly zero. That is the **neutral point**, derived in [[Neutral Point and Static Margin]].

## Tail placement
![[Aft Tail Configuration.png|480]]
*Conventional aft tail. Set at a negative incidence, it makes a small download when the wing makes zero lift, giving a positive $C_{M,0}$ so the aircraft trims at positive lift, while its lift slope makes $\partial C_M/\partial\alpha$ negative.*

The conventional aft tail gives both conditions of [[Trimmed Flight and Stability Derivatives|the stability criterion]] at once: positive $C_{M,0}$ from its negative setting angle, and negative slope from its position behind the CG. A canard can do the same from in front of the wing, with the CG placed further forward, but it is less common (see [[Control Surfaces]]).

## Related
- [[Neutral Point and Static Margin]]: where the CG must be
- [[Trimmed Flight and Stability Derivatives]]: the criterion $C_{M,0} > 0$, $\partial C_M/\partial\alpha < 0$
- [[Wingtip Vortices and Downwash]]: the source of $\partial\epsilon/\partial\alpha$
- [[Aerodynamic Centre]]: the wing's own moment
- Example: [[Ex - Level Flight Trim with Tail Load]] · [[Ex - Static Margin with Conventional Tail]]

> [!quote] Source
> [[ENG2037 P2 - Control and Stability.pdf#page=18|Control and stability slides 18–23]] · Leishman, *Introduction to Aerospace Flight Vehicles*, longitudinal stability chapter · Anderson, *Introduction to Flight* §7.6–7.8 ([[Reading List]])
