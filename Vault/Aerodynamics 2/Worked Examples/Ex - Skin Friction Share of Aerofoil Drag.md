---
tags: [aero2/viscous, aero2/example]
answer: "Q31 0% form drag; Q32 20%; Q33 6.7%; Q34 cf 0.00089 (lam), 0.0060 (turb); Q35 86% skin friction; Q36 88%"
source-problem: Tutorial Q31 to Q36
---
# Ex - Skin Friction Share of Aerofoil Drag

Uses [[Skin Friction Drag]] · [[Drag Breakdown]] · [[Laminar and Turbulent Boundary Layers]]

The idea in all six questions: an aerofoil's profile drag is **skin friction + form (pressure) drag**. Estimate skin friction from flat-plate theory, read the total $c_d$ from the aerofoil data, and the difference is form drag.

## Flat plate formulas for an aerofoil
An aerofoil has two surfaces, each roughly a flat plate of length $c$, so the section skin friction coefficient based on chord is **twice** the flat-plate value:
$$\text{laminar: } c_f = 2 \times \frac{1.328}{\sqrt{Re_c}} = \frac{2.656}{\sqrt{Re_c}}, \qquad \text{turbulent: } c_f = 2 \times \frac{0.074}{Re_c^{1/5}}$$
(Tutorial Q45 asks you to show the 2.656.)

## Q31: NACA 2412, $\alpha = 0$, $Re = 8.9\times10^6$, fully turbulent
$$c_f = \frac{2 \times 0.074}{(8.9\times10^6)^{0.2}} = \frac{0.148}{24.5} = 0.00603$$
From the NACA 2412 drag polar at $Re = 8.9\times10^6$, at the $c_l$ for $\alpha = 0$ (about 0.2): $c_d \approx 0.0060$.

![[NACA 2412 Drag Data.png|420]]
*NACA 2412 drag polars (from the course aerofoil data). Read c_d at the lift coefficient, not the angle.*

Skin friction accounts for essentially all of it, so **form drag is about 0%**. At zero angle the thin aerofoil behaves like a flat plate.

## Q32: same, at $\alpha = 6°$
$c_l \approx 0.85$, and the polar gives $c_d \approx 0.0076$. Skin friction is unchanged (it depends on $Re$, not $\alpha$):
$$\text{form drag} = \frac{0.0076 - 0.0060}{0.0076} \approx 20\%$$
The rapid rise of $c_d$ with angle of attack is **form drag**: the adverse pressure gradient on the upper surface thickens the boundary layer and moves it towards separation ([[Flow Separation]]).

## Q33: back to $\alpha = 0$ with transition at $Re_{cr} = 5\times10^5$
Laminar from the leading edge to $x_{cr}$, turbulent after. The standard approach, per surface:
1. Turbulent over the **whole** chord.
2. Subtract turbulent over the laminar part, $0$ to $x_{cr}$.
3. Add laminar over the laminar part.

$x_{cr}/c = Re_{cr}/Re_c = 5\times10^5/8.9\times10^6 = 0.056$.
$$c_f = 2\left[\frac{0.074}{Re_c^{0.2}} - \frac{x_{cr}}{c}\cdot\frac{0.074}{Re_{cr}^{0.2}} + \frac{x_{cr}}{c}\cdot\frac{1.328}{\sqrt{Re_{cr}}}\right] = 0.00564$$
So skin friction is 94% of the 0.0060 and **form drag about 6.7%**.

The small laminar region cuts skin friction by 6%. The real boundary layer is mostly turbulent at this Reynolds number.

## Q34 to Q36: NACA 2415 (thicker section)
At $Re = 9\times10^6$, $\alpha = 0$:
- laminar $c_f = 2.656/\sqrt{9\times10^6} = 0.00089$,
- turbulent $c_f = 0.148/(9\times10^6)^{0.2} = 0.0060$.

The NACA 2415 isn't in the course data sheet (it is in Anderson's Appendix D). The answer sheet's percentages imply a measured $c_d$ of about 0.0064 at this $Re$. So a fully laminar estimate would leave 86% of the drag unexplained, while fully turbulent nearly matches.

**Q35**, transition at $Re_{cr} = 6.5\times10^5$: the same three-step method gives $c_f = 0.00552$, which is about **86%** of the measured drag. A 15% thick section has more form drag (about 14%) than the 12% section.

**Q36**, the same at $Re = 3\times10^6$: $c_f = 0.0060$, about **88%** of the measured drag at that $Re$ (implying $c_d \approx 0.0068$). At the lower Reynolds number the laminar part is a larger fraction of the chord, but each part has a higher $c_f$; total drag rises.

## Summary
| Case | Skin friction | Form drag |
| :--- | :--- | :--- |
| 2412, $\alpha = 0$, turbulent | about 100% | about 0% |
| 2412, $\alpha = 6°$ | 80% | 20% |
| 2412, $\alpha = 0$, transition | 93% | 7% |
| 2415, $\alpha = 0$, transition | 86% | 14% |

**For a streamlined aerofoil at low angles, skin friction is most of the drag.** Form drag grows with thickness and, much faster, with angle of attack.
