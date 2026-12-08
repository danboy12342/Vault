---
tags: [aero2/eom, aero2/derivation, aero2/memorise]
aliases: [Load factor, Banked turn, Pull-up, g-force, Turn radius, n = L/W]
lecture: Part II EoM
---
# Turns, Pull-ups and Load Factor

Part of [[Flight Mechanics Part 2]] · special cases of the general equations in [[Level Flight and Climb]] · leads to the [[V-n Diagram]]

## Pull-up
At the bottom of a pull-up manoeuvre, the aircraft is moving on a curved path of radius $R_v$ in the vertical plane. This brings in the first **inertial** force: the centripetal (or, in the aircraft's frame, centrifugal) force.

![[Pull Up Manoeuvre.png|420]]
*A pull-up: the flight path curves upward with radius R_v.*

Vertical direction:
$$L - W = \frac{W}{g}\frac{V_\infty^2}{R_v}$$
So the lift must be **greater** than the weight:
$$\boxed{L = W\left(1 + \frac{V_\infty^2}{gR_v}\right)}$$

## Level banked turn
In a level turn at bank angle $\phi$, the lift is tilted towards the centre of the turn. Its vertical component holds the aircraft up; its horizontal component provides the centripetal force.

![[Banked Turn Forces.png|500]]
*Level turn: L cos φ balances the weight, L sin φ provides the centripetal force towards the centre of the turn, radius R_h.*

**Vertical equilibrium:**
$$L\cos\phi = W$$
**Horizontal** (centripetal):
$$L\sin\phi = \frac{W}{g}\frac{V_\infty^2}{R_h}$$

Again the lift must exceed the weight:
$$\boxed{L = \frac{W}{\cos\phi}}$$

**Turn radius:** dividing the two equations,
$$\tan\phi = \frac{V_\infty^2}{gR_h} \quad\Rightarrow\quad \boxed{R_h = \frac{V_\infty^2}{g\tan\phi}}$$
(the lecture writes the equivalent $R_h = \dfrac{MV_\infty^2}{L\sin\phi}$).

## Load factor
In both cases lift is not equal to weight. Define the **load factor**:
$$\boxed{n = \frac{L}{W}}$$

| Manoeuvre | Load factor |
| :--- | :--- |
| Straight and level | $n = 1$ |
| Pull-up | $n = 1 + \dfrac{V_\infty^2}{gR_v} > 1$ |
| Level turn | $n = \dfrac{1}{\cos\phi} \ge 1$ |

![[Load Factor vs Bank Angle.png|500]]
*n = 1/cos φ: 1.15 at 30°, 1.41 at 45°, 2.0 at 60°, 3.9 at 75°. It climbs steeply beyond about 60°.*

With $n$, the turn radius can be written $R_h = \dfrac{V_\infty^2}{g\sqrt{n^2 - 1}}$, since $\tan\phi = \sqrt{n^2 - 1}$. A tight turn needs a high load factor and a low speed.

### What load factor feels like
| $n$ | Sensation |
| :--- | :--- |
| $+1$ | Normal weight |
| $0 < n < 1$ | Lighter |
| $0$ | Weightless |
| $> 1$ | Heavier ("pulling g") |
| $< 0$ | Hanging in the straps, as if upside down |

Humans have limited tolerance to sustained load factors much above 1: **grey-out and black-out** at high positive $n$ (blood drains from the head), **red-out** at negative $n$.

![[Load Factor Physiology.png|500]]
*Load factor against time with the regions of grey-out, black-out and loss of consciousness.*

### Certification limits
| Category | Limit load factors |
| :--- | :--- |
| Transport airplanes | $-1$ to $+2.5$ (up to $+3.8$ depending on take-off weight) |
| Normal and commuter | $-1.52$ to $+3.8$ |
| Utility | $-1.76$ to $+4.4$ |
| Acrobatic | $-3.0$ to $+6.0$ |
| Helicopters | $-1$ to $+3.5$ |

## Turning costs
Because $L = nW$, a turn needs a higher $C_L$ at the same speed, so **more induced drag** ($C_{D,i} \propto C_L^2 \propto n^2$), more thrust, and the [[Flight Envelope and Stall Speed|stall speed]] rises by $\sqrt n$:
$$V_{stall,\,turn} = V_{stall}\sqrt{n}$$

> [!example] Fighter in a 65° turn (lecture worked example)
> $M = 20{,}000$ kg, $\phi = 65^\circ$: $L = Mg/\cos65^\circ = 464$ kN, $n = 2.37$.
> At 250 knots (128.6 m/s): $R_h = MV^2/(L\sin\phi) = 786$ m.
> With $n_{max} = 7$: $\phi_{max} = \cos^{-1}(1/7) = 81.8^\circ$, $L_{max} = 1.37$ MN, $R_h = 243$ m.
> Full working: [[Ex - Fighter Banked Turn]].

## Related
- [[V-n Diagram]]
- [[Level Flight and Climb]]

> [!quote] Source
> [[ENG2037 P2 - Equations of Motion.pdf#page=21|EoM slides 21–31]] · [[ENG2037 Worked Examples - EoM.pdf#page=3|EoM worked examples p.3–5]]
