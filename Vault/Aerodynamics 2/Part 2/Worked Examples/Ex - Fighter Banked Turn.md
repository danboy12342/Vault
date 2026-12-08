---
tags: [aero2/eom, aero2/example]
answer: "L = 464 kN, n = 2.37, R = 786 m at 250 kt; at n = 7, φ = 81.8°, L = 1.38 MN, R = 243 m"
source-problem: EoM lecture worked example (fighter in a level turn)
---
# Ex - Fighter Banked Turn

Uses [[Turns Pull-ups and Load Factor]] · [[V-n Diagram]]

> [!question] Lecture worked example
> A fighter of mass $M = 20{,}000$ kg is in a steady banked turn at $\phi = 65°$ at constant altitude.
> 1. Find the total lift needed on the wing and the corresponding load factor $n$.
> 2. Find an expression for the centripetal force needed for the turn in terms of airspeed and turn radius.
> 3. If the airspeed is 250 knots, what is the radius of the turn?
> 4. If the maximum allowable load factor is $n = 7$, what are the maximum permissible bank angle and the new turn radius at this airspeed?

![[Banked Turn Forces.png|480]]
*Forces in a level banked turn. The vertical component of lift balances the weight; the horizontal component provides the centripetal force.*

## Plan
In a level turn the lift vector is tilted by the bank angle. Resolve it vertically (balances weight) and horizontally (provides the centripetal force $MV^2/R_h$).

## Working
**1. Lift and load factor.** Vertical equilibrium, $L\cos\phi = W$:
$$L = \frac{W}{\cos\phi} = \frac{Mg}{\cos\phi} = \frac{20{,}000 \times 9.81}{\cos 65°} = 464.25\ \text{kN}$$
$$n = \frac{L}{W} = \frac{1}{\cos\phi} = \frac{1}{\cos 65°} = 2.37$$

**2. Centripetal force.** Horizontal equation of motion, with $R_h$ the horizontal radius of the turn:
$$CF = L\sin\phi = \frac{MV_\infty^2}{R_h}$$

**3. Radius at 250 kt.** $250\ \text{kt} = 250 \times 0.5144 = 128.6$ m/s.
$$R_h = \frac{MV_\infty^2}{L\sin\phi} = \frac{20{,}000 \times 128.6^2}{464{,}249 \times \sin 65°} = 786.2\ \text{m}$$

Equivalently, dividing the two equilibrium equations, $\tan\phi = V^2/(gR_h)$, so $R_h = V^2/(g\tan\phi) = 128.6^2/(9.81\tan 65°) = 786$ m.

**4. At the load limit, $n_{max} = 7$.**
$$\phi_{max} = \cos^{-1}\!\left(\frac{1}{n_{max}}\right) = \cos^{-1}\!\left(\frac{1}{7}\right) = 81.8°$$
$$L_{max} = \frac{Mg}{\cos\phi_{max}} = \frac{20{,}000 \times 9.81}{\cos 81.8°} = 1.376 \times 10^6\ \text{N}$$
$$R_h = \frac{MV_\infty^2}{L_{max}\sin\phi_{max}} = \frac{20{,}000 \times 128.6^2}{1.376 \times 10^6 \times \sin 81.8°} = 242.9\ \text{m}$$

![[Load Factor vs Bank Angle.png|460]]
*Load factor $n = 1/\cos\phi$ rises steeply beyond about 60° of bank.*

## Answer
1. $L = 464$ kN, $n = 2.37$.
2. $CF = L\sin\phi = MV_\infty^2/R_h$.
3. $R_h = 786$ m.
4. $\phi_{max} = 81.8°$, $L_{max} = 1.38$ MN, $R_h = 243$ m, a very tight turn.

## Notes
- The turn radius depends only on speed and bank angle, $R_h = V^2/(g\tan\phi)$, not on mass. Going from 65° to 81.8° of bank cuts the radius by a factor of $\tan 81.8°/\tan 65° = 3.2$.
- The wing must be able to make $1.38$ MN of lift at 128.6 m/s without stalling, so the turn is also limited by $C_{L,max}$. On the [[V-n Diagram]] this corner is where the stall line meets the $n = 7$ limit.
- Physiologically 7 g is about the limit a pilot can sustain with a g-suit before grey-out ([[Turns Pull-ups and Load Factor]]).

> [!quote] Source
> [[ENG2037 P2 - Equations of Motion.pdf#page=35|EoM slides 35–37]] · [[ENG2037 Worked Examples - EoM.pdf#page=3|worked examples p.3–5]]
