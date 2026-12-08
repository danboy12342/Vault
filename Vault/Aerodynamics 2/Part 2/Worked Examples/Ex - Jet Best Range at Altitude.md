---
tags: [aero2/performance, aero2/example]
answer: "R ≈ 3.62 × 10⁶ ft ≈ 596 nm at C_L = 0.251, flying at about 456 ft/s"
source-problem: Range and endurance worked example 2 (jet aircraft)
---
# Ex - Jet Best Range at Altitude

Uses [[Breguet Range and Endurance - Jet]] · [[Fuel Flow Curves and Best Speeds]] · [[Drag Polar]]

> [!question] Lecture worked example
> A small single-engine jet has an initial in-flight weight of 5,000 lb and carries 1,000 lb of usable fuel. It is at 25,000 ft ISA. Its drag polar is $C_D = 0.018 + 0.095C_L^2$ and its wing area is 180 ft². The TSFC is $c_t = 1.0$ lb/(lb·hr). What is the best range in these conditions, and at what airspeed should the pilot fly to reach it?

## Plan
1. Best range for a jet is at maximum $C_L^{1/2}/C_D$. Find the $C_L$ that gives it.
2. Put the numbers into the jet Breguet range equation (constant altitude, constant $C_L$).
3. Best-range speed from $L = W$ at that $C_L$.

## Working
**Best $C_L$.** Write the quantity to be minimised, $C_D/C_L^{1/2}$:
$$\frac{C_D}{C_L^{1/2}} = \frac{C_{D,0} + kC_L^2}{C_L^{1/2}} = \frac{C_{D,0}}{C_L^{1/2}} + kC_L^{3/2}$$
$$\frac{d(C_D/C_L^{1/2})}{dC_L} = -\frac12\frac{C_{D,0}}{C_L^{3/2}} + \frac32 kC_L^{1/2} = 0 \quad\Rightarrow\quad C_L = \sqrt{\frac{C_{D,0}}{3k}}$$
$$C_L = \sqrt{\frac{0.018}{3 \times 0.095}} = 0.251, \qquad C_D = 0.018 + 0.095(0.251)^2 = 0.024$$
$$\left(\frac{C_L^{1/2}}{C_D}\right)_{br} = \frac{0.251^{1/2}}{0.024} = 20.9$$

Note $C_{D,i} = 0.006 = \tfrac13 C_{D,0}$, as expected for jet best range.

**Density.** At 25,000 ft ISA, $\rho = \rho_0\sigma = 0.001066$ slug/ft³.

**Range.** $W_0 = 5000$ lb, $W_1 = 4000$ lb. $c_t$ is per hour, so multiply by 3600 to get consistent units:
$$R = \frac{2}{c_t}\sqrt{\frac{2}{\rho S}}\left(\frac{C_L^{1/2}}{C_D}\right)_{br}\left(W_0^{1/2} - W_1^{1/2}\right) = \frac{2 \times 3600}{1.0}\sqrt{\frac{2}{0.001066 \times 180}}\,(20.9)\left(5000^{1/2} - 4000^{1/2}\right)$$
$$R = 7200 \times 3.229 \times 20.9 \times 7.46 = 3.62 \times 10^6\ \text{ft} \approx 596\ \text{nm}$$

**Best-range airspeed** (at the start of the cruise):
$$V_{br} = \sqrt{\frac{2W}{\rho S C_{L,br}}} = \sqrt{\frac{2 \times 5000}{0.001066 \times 180 \times 0.251}} = 455.7\ \text{ft/s} \approx 270\ \text{kt}$$

![[Jet Fuel Flow Computed.png|520]]
*Fuel flow for this aircraft at the start of the cruise. The tangent from the origin touches the curve at 455 ft/s, the best-range speed.*

## Answer
Best range about 596 nm, flown at $C_L = 0.251$, starting at about 456 ft/s (270 kt) and slowing as fuel burns to hold $C_L$ constant at constant altitude.

## Notes
- **Slide slip.** The slide writes "$C_L = \sqrt{C_{D,0}/K}$" but the number it uses, 0.251, is $\sqrt{C_{D,0}/(3K)}$. The factor of 3 is correct. $\sqrt{C_{D,0}/K} = 0.435$ is the best-**endurance** (maximum $L/D$) lift coefficient.
- For comparison (my own extension): maximum endurance is at $(L/D)_{max} = 1/(2\sqrt{kC_{D,0}}) = 12.1$, giving $E = (1/c_t)(L/D)\ln(5000/4000) = 2.7$ hr at about 346 ft/s.
- At the end of the cruise ($W = 4000$ lb) the best-range speed has fallen to $455.7\sqrt{4000/5000} = 408$ ft/s.

> [!quote] Source
> [[ENG2037 P2 - Range and Endurance.pdf#page=46|Range and endurance slides 46–48]] · [[ENG2037 Worked Examples - Range and Endurance.pdf#page=4|worked examples p.4–6]]
