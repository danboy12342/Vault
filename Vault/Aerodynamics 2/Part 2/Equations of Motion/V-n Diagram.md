---
tags: [aero2/eom, aero2/concept]
aliases: [V-n diagram, Manoeuvring envelope, Corner speed, Manoeuvre speed, Flight envelope load factor]
lecture: Part II EoM
---
# V-n Diagram

Part of [[Flight Mechanics Part 2]] · combines [[Turns Pull-ups and Load Factor|load factor]] with the [[Flight Envelope and Stall Speed|stall limit]]

## What it is
A **V-n diagram** (velocity against load factor) is a graphical summary of an aircraft's structural strength and operating limits. It plots airspeed $V$ on the horizontal axis against load factor $n$ on the vertical axis, and defines the **safe manoeuvring envelope**: the combinations of speed and load factor that can be flown without stalling or causing structural failure.

![[V-n Diagram.png|560]]
*Representative V-n diagram: normal flight region, the stall boundaries, structural limits and the caution and damage regions.*

## The boundaries
![[V-n Diagram Computed.png|580]]
*V-n diagram computed for a 60 t aircraft with S = 120 m², C_L,max = 1.5, C_L,min = −0.8 and limits +2.5 / −1.0.*

**1. Stall lines (curved, left side).** At low speed the load factor is limited by how much lift the wing can produce. With $L = nW$ and $L_{max} = \tfrac12\rho V^2 S C_{L,max}$:
$$n_{max} = \frac{\rho V^2 S C_{L,max}}{2W}$$
a parabola in $V$. Above it, the wing stalls. There is a matching negative curve using the most negative $C_L$ (inverted flight).

**2. Positive and negative limit load factors (horizontal lines).** Set by the structure and certification category: e.g. $+2.5$ and $-1$ for transport aircraft ([[Turns Pull-ups and Load Factor]]). Beyond these, permanent structural deformation may occur.

**3. Maximum (dive) speed $V_D$ (vertical line, right side).** The never-exceed limit, set by dynamic pressure loads, flutter or compressibility.

## Key speeds
- **$V_s$**: the stall speed at $n = 1$, where the stall line crosses $n = 1$:
$$V_s = \sqrt{\frac{2W}{\rho S C_{L,max}}}$$
- **$V_A$ (corner speed, manoeuvring speed)**: where the stall line meets the positive limit load factor $n_1$:
$$V_A = V_s\sqrt{n_1}$$
Below $V_A$, the aircraft will **stall before it can be overstressed**: a full control deflection is safe structurally. Above $V_A$, it is possible to exceed the limit load factor. $V_A$ also gives the **tightest, fastest turn**: maximum load factor at the lowest speed, so the minimum turn radius and maximum turn rate.

> [!example] From the computed diagram
> $W = 60{,}000 \times 9.81 = 589$ kN, $S = 120$ m², $C_{L,max} = 1.5$, sea level:
> $V_s = \sqrt{2(589{,}000)/(1.225 \times 120 \times 1.5)} = 73$ m/s.
> With $n_1 = 2.5$: $V_A = 73\sqrt{2.5} = 116$ m/s.

## Why the corner speed gives the best turn
For a level turn at load factor $n$, the bank angle is $\cos\phi = 1/n$ and
$$R = \frac{V^2}{g\sqrt{n^2 - 1}}, \qquad \omega = \frac{V}{R} = \frac{g\sqrt{n^2 - 1}}{V}$$
(see [[Turns Pull-ups and Load Factor]]). A small radius and a high turn rate both want **high $n$ at low $V$**. On the V-n diagram, the highest $n$ available at the lowest speed is exactly the corner point $(V_A, n_1)$. Slower than $V_A$ the wing stalls before reaching $n_1$; faster than $V_A$ the structure limits $n$ to $n_1$ while $V$ keeps growing, so the radius grows as $V^2$.

> [!example] Turning at the corner of the computed diagram
> At $V_A = 116$ m/s and $n_1 = 2.5$: $\phi = \cos^{-1}(1/2.5) = 66.4°$,
> $$R = \frac{116^2}{9.81\sqrt{2.5^2 - 1}} = 599\ \text{m}, \qquad \omega = \frac{116}{599} = 0.194\ \text{rad/s} = 11.1°/\text{s}$$
> At 150 m/s, still at $n = 2.5$, the radius grows to 1,000 m and the turn rate falls to 8.6°/s.

## How the diagram moves
- **Weight.** The stall line is $n = \rho V^2SC_{L,max}/(2W)$, so a heavier aircraft reaches a given $n$ only at a higher speed: the stall line moves right and $V_A = V_s\sqrt{n_1}$ rises with $\sqrt W$. Published manoeuvring speeds are therefore quoted for maximum weight, and are lower when the aircraft is light.
- **Flaps.** Raising $C_{L,max}$ moves the stall line left. Transport aircraft have a separate, lower positive limit (typically $n = 2$) with flaps extended, because the flap structure is weaker.
- **Altitude.** Drawn in equivalent airspeed the diagram does not change with altitude. Drawn in true airspeed the stall line moves right by $1/\sqrt\sigma$.
- **Gusts.** Certification also requires the structure to survive vertical gusts, which change the angle of attack suddenly and so the load factor. Gust lines are drawn on a combined V-n diagram, and at high speed and light weight they can exceed the manoeuvre limits.

## Reading it
- Points **inside** the envelope can be flown safely.
- Above the stall line: stalled, the aircraft cannot generate that load factor at that speed.
- Above $n_1$ or below $n_2$ at speeds above $V_A$: structural damage.
- Right of $V_D$: excessive dynamic pressure, flutter risk.

The same idea of a boundary in a parameter space appears in the speed-altitude [[Flight Envelope and Stall Speed|flight envelope]].

## Related
- [[Turns Pull-ups and Load Factor]]
- [[Flight Envelope and Stall Speed]]
- [[High-Lift Devices]] (flaps raise $C_{L,max}$, which moves the stall line left)

> [!quote] Source
> [[ENG2037 P2 - Equations of Motion.pdf#page=27|EoM slides 27–33]]
