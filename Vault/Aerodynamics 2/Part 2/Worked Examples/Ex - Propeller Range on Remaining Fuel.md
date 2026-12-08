---
tags: [aero2/performance, aero2/example]
answer: "R ≈ 984,000 ft ≈ 162 nm, so the 120 nm flight home is possible"
source-problem: Range and endurance worked example 1 (propeller aircraft)
---
# Ex - Propeller Range on Remaining Fuel

Uses [[Breguet Range and Endurance - Propeller]] · [[Specific Fuel Consumption]] · [[Drag Polar]]

> [!question] Lecture worked example
> A small propeller-driven aircraft is flying at an estimated in-flight weight of 2,100 lb and an airspeed of 120 knots at 2,000 ft, where the air density is 0.00216 slug/ft³. It has only 8 gallons of usable fuel (excluding reserves), and the pilot must fly 120 nautical miles to the home airport. Is there enough fuel? Assume no wind. Wing span $b = 36$ ft, wing area $S = 174$ ft², $C_{D,0} = 0.02$, propeller efficiency $\eta_p = 0.85$, Oswald factor $e = 0.81$, BSFC $c_b = 0.45$ lb/(bhp·hr).

## Plan
1. Fuel weight from the volume.
2. $C_L$, then $C_D$ from the drag polar, then $L/D$ at the current flight condition.
3. Breguet range equation for a propeller aircraft, with $c_b$ converted to consistent units.

## Working
**Fuel.** AVGAS weighs about 6.0 lb per US gallon, so
$$W_f = 8 \times 6.0 = 48\ \text{lb}, \qquad W_1 = 2100 - 48 = 2052\ \text{lb}$$

**Airspeed.** $V_\infty = 120 \times 1.688 = 202.54$ ft/s.

**Lift coefficient.**
$$C_L = \frac{2W}{\rho V_\infty^2 S} = \frac{2 \times 2100}{0.00216 \times 202.54^2 \times 174.0} = 0.272$$

**Drag.**
$$AR = \frac{b^2}{S} = \frac{36.0^2}{174.0} = 7.45, \qquad C_{D_i} = \frac{C_L^2}{\pi AR\,e} = \frac{0.272^2}{\pi \times 7.45 \times 0.81} = 0.0039$$
$$C_D = C_{D,0} + C_{D_i} = 0.02 + 0.0039 = 0.0239, \qquad \frac{L}{D} = \frac{0.272}{0.0239} = 11.38$$

**Range.** Converting $c_b$ to ft⁻¹ means multiplying $\eta_p/c_b$ by $550 \times 3600$:
$$R = \frac{\eta_p}{c_b}\left(\frac{C_L}{C_D}\right)\ln\frac{W_0}{W_0 - W_f} = \frac{0.85 \times 550 \times 3600}{0.45}(11.38)\ln\left(\frac{2100}{2100 - 48}\right)$$
$$R = 3.74 \times 10^6 \times 11.38 \times 0.02312 = 984{,}000\ \text{ft}$$
$$R = \frac{984{,}000}{6076} \approx 162\ \text{nm}$$

![[Prop Fuel Flow Computed.png|520]]
*Fuel flow for this aircraft at 2,000 ft. At 120 kt it burns about 36 lb/hr, or 0.30 lb per nautical mile. At the best-range speed from the tangent, about 80 kt, it would burn about 0.22 lb per nautical mile.*

## Answer
About 162 nm, which is more than the 120 nm needed. The aircraft has enough fuel, with a margin of roughly 40 nm.

## Notes
- **Slide slip.** The printed line puts 0.81 (the Oswald factor) in the numerator where $\eta_p = 0.85$ belongs. The printed answer, 984,118 ft, is the one you get with 0.85; with 0.81 you would get 938,000 ft.
- $L/D = 11.38$ at 120 kt is well below this aircraft's $(L/D)_{max} = 15.4$. Slowing to the best-range speed (about 80 kt, see [[Fuel Flow Curves and Best Speeds]]) would stretch the range to about 219 nm.
- The fuel fraction is only 2.3%, so the constant-weight estimate $R \approx (\eta_p/c_b)(L/D)(W_f/W_0)$ gives almost the same answer, 973,000 ft.
- The Breguet range for a propeller aircraft does not depend on altitude; the 2,000 ft density only enters through $C_L$ at the chosen airspeed.

> [!quote] Source
> [[ENG2037 P2 - Range and Endurance.pdf#page=37|Range and endurance slides 37–39]] · [[ENG2037 Worked Examples - Range and Endurance.pdf#page=1|worked examples p.1–3]]
