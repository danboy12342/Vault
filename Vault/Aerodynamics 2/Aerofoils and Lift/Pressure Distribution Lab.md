---
tags: [aero2/aerofoils, aero2/method]
aliases: [Lab, Wind tunnel lab, Lab report, Aerofoil pressure lab]
lecture: L1 (lab), L3 (method)
---
# Pressure Distribution Lab

Part of [[Aerodynamics Part 1]] · applies [[Pressure Coefficient]] and [[Lift from Pressure Distribution]] · worth **10%** of the course

## What the lab is
From the L1 slides: a wind tunnel lab in JWS731 (the Duncan lab). A **digital manometer** measures the pressure at tappings on the top and bottom surfaces of an aerofoil. You integrate those pressure distributions to get the **lift at a range of angles of attack**.

Admin points from L1:
- Attend the session you are timetabled for. Missed labs can only be rearranged with an accepted extenuating circumstances claim.
- Attendance is recorded, and **you can't submit the report unless your attendance was recorded**.

![[Wind Tunnel Model.png|440]]
*An aerofoil model spanning a wind tunnel test section, so the flow is close to two-dimensional.*

## From readings to lift coefficient
### 1. Free-stream conditions
Density from the lab's pressure and temperature, $\rho = p/RT$. Dynamic pressure $q_\infty$ from the tunnel's reference reading (a pitot-static probe, or the settling chamber to test section difference, [[Ex - Wind Tunnel Contraction and Pressure Difference]]).

The lab report guide is pointed about this step: **don't spend half a page explaining how you got density**. One line and the equation is enough.

### 2. Pressure coefficient at every tapping
The manometer gives $p - p_\infty$ (or $p - p_{ref}$) directly, so
$$C_{p,i} = \frac{p_i - p_\infty}{q_\infty}$$
Plot $C_p$ against $x/c$ for both surfaces with the **$C_p$ axis inverted** (negative up), so the upper surface sits on top. This is the standard convention, and the course figures use it ([[Pressure Coefficient]]).

### 3. Normal force coefficient by numerical integration
$$c_n = \int_0^1\left(C_{p,l} - C_{p,u}\right)d\!\left(\frac{x}{c}\right) \approx \sum_i \frac{\Delta C_{p,i} + \Delta C_{p,i+1}}{2}\left(\frac{x_{i+1} - x_i}{c}\right)$$
where $\Delta C_p = C_{p,l} - C_{p,u}$ at each chordwise station. This is the **trapezoidal rule**: the area between the two curves.

![[Lab Tappings and Trapezoidal Integration.png|600]]
*Illustration with made-up data: 12 tappings per surface miss the sharp suction peak at the leading edge, so the trapezoidal c_n comes out about 6% low.*

The guide's own words: "numerical integration is just adding numbers up", and "relatively few students carried out the integrations correctly". Getting this step right is where most of the technical marks are.

> [!tip] Doing it in Python
> ```python
> import numpy as np
> # x: tapping positions x/c, same stations on both surfaces (add 0 and 1 if needed)
> cn = np.trapezoid(cp_lower - cp_upper, x)   # np.trapz on older NumPy
> cl = cn*np.cos(np.radians(alpha))           # axial force neglected
> ```
> If upper and lower tappings are at different $x/c$, integrate each surface separately: $c_n = \int C_{p,l}\,dx - \int C_{p,u}\,dx$.

### 4. Lift coefficient
With the axial force not measured (it needs the surface slope and is small), $c_l \approx c_n\cos\alpha$. At the small angles in the lab, $c_l \approx c_n$.

### 5. Lift curve and comparison
Plot $c_l$ against $\alpha$. Fit a straight line through the linear part to get the **lift slope** and the **zero-lift angle**, then compare with:
- thin aerofoil theory, $2\pi$ per radian = 0.110 per degree,
- published NACA data for the section ([[Lift Curve and Aerofoil Data]]).

If the aerofoil is symmetric, the line should pass through the origin.

### 6. Moment and centre of pressure (optional extension)
The same data give the moment about the leading edge, $c_{m,LE} = -\int_0^1 \Delta C_p\,\frac{x}{c}\,d\frac{x}{c}$, and the centre of pressure $x_{cp}/c = -c_{m,LE}/c_n$ ([[Aerofoil Centre of Pressure]]). For a symmetric aerofoil it should sit near the quarter chord at all angles ([[Aerodynamic Centre]]).

## Sources of error to discuss
The guide notes that very few students recognised experimental error, for example in **setting the zero angle of attack**. Things worth discussing:

| Error | Effect | How to spot it |
| :--- | :--- | :--- |
| Zero-angle offset | Whole lift curve shifted sideways | Symmetric aerofoil gives $c_l \ne 0$ at $\alpha = 0$ |
| Too few tappings near the leading edge | Suction peak under-resolved, $c_n$ too low | Large jump between first two upper tappings |
| No tappings at the trailing edge | Last bit of area guessed | Need to extrapolate both curves to a common value at $x/c = 1$ |
| Ignoring axial force | Small error in $c_l$ at higher $\alpha$ | Grows as $\sin\alpha$ |
| Tunnel blockage and wall effects | Speed at the model higher than measured | Compare with published data |
| Low Reynolds number | Lower slope and earlier stall than NACA data at $Re \sim 10^6$ | See [[Flow Similarity]] |
| Manometer fluctuations | Scatter | Average several readings |

Near stall, the upper surface $C_p$ goes flat behind the separation point (the "plateau"), and the suction peak collapses ([[Aerofoil Stall]]). If you went past stall, show it.

## Writing the report
The "How to Write a Laboratory Report" guide is itself written as an example report. Its main points:

**Structure:** abstract, introduction, method, results, discussion, conclusions, references, then tables and figures if not in the text. Appendices are optional, and the guide's rule is: **never put important results in an appendix**. Something in an appendix should be removable with no effect on the report.

| Section | What goes in |
| :--- | :--- |
| Abstract | Method, key numbers (lift slope, zero-lift angle, stall angle), main conclusion. The reader decides from this whether to read on. |
| Introduction | Why pressure distributions matter, the theory you compare against, referenced. |
| Method | The tunnel, model, tappings, manometer, the angles tested. Itemise the key equipment. Keep routine processing short. |
| Results | $C_p$ plots, the lift curve, a table of $c_l$ against $\alpha$. |
| Discussion | **The most important section.** Compare with theory and NACA data, explain differences, discuss errors. |
| Conclusions | Short, numerical, answering the aims. |
| References | Harvard or Vancouver, but consistent, and cited in the text. |

**Figures**
- Numbered, with a descriptive caption.
- Axes labelled, units stated. "The reader should not be left guessing."
- Non-dimensional data where possible ($C_p$, $x/c$, $c_l$).

**Style**
- Define every symbol you use. Unexplained notation suggests theory "copied off a website".
- Write for a technically able reader who isn't an expert.
- Don't narrate every step in order ("I measured... and then I did..."), and avoid the first person singular.
- Be concise: "why use ten words when you can use three?"
- Equations numbered on the right.

**Marking** follows the 22-point scale. The guide's grade descriptors: A, technically complete and correct in every aspect; B, in most aspects; C, about half the technical work done; D, only a mild impression that anything was achieved. Reports that just plot raw data with no processing or comment are marked down, as are good results that are hard to find.

## Related
- [[Lift from Pressure Distribution]] for the derivation of the integral
- [[Pressure Coefficient]], [[Cp Distribution NACA 0012.png|NACA 0012 Cp]]
- [[Lift Curve and Aerofoil Data]]

> [!quote] Source
> [[ENG2037 L1 - Introduction.pdf#page=7|L1 slides 7–9]] · [[ENG2037 Lab Report Guide.pdf|Lab report guide]] · [[ENG2037 L3 - Aerodynamic Principles.pdf#page=13|L3 slides 13–17]]
