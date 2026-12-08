---
tags: [aero2/viscous, aero2/example]
answer: "Laminar: δ = 2.34 mm, Df = 533 N; turbulent: δ = 33.3 mm, Df = 5.71 kN; with transition at Re 10^6: Df ≈ 5.50 kN"
source-problem: Tutorial Q41 to Q43
---
# Ex - Skin Friction on A-10 Wing

Uses [[Boundary Layers]] · [[Laminar and Turbulent Boundary Layers]] · [[Skin Friction Drag]]

> [!question] Tutorial Q41 to Q43
> The A-10A wing is roughly rectangular: span 17.5 m, chord 3 m. It flies at 200 m/s at standard sea level. Treat the wing as a flat plate in incompressible flow.
> - Q41: completely laminar. Find the boundary layer thickness at the trailing edge and the total skin friction drag.
> - Q42: completely turbulent. Same quantities; compare.
> - Q43: transition at $Re_{cr} = 10^6$. Find the skin friction drag.

## Reynolds number
$$Re_c = \frac{\rho Vc}{\mu} = \frac{1.225 \times 200 \times 3}{1.789\times10^{-5}} = 4.11\times10^7$$
$$q_\infty = \tfrac12 \times 1.225 \times 200^2 = 24{,}500 \text{ Pa}, \qquad S = 17.5 \times 3 = 52.5 \text{ m}^2$$

## Q41: laminar
$$\delta = \frac{5.0\,c}{\sqrt{Re_c}} = \frac{5.0 \times 3}{\sqrt{4.11\times10^7}} = 2.34 \text{ mm}$$
$$C_f = \frac{1.328}{\sqrt{Re_c}} = 2.07\times10^{-4}$$
Two surfaces (top and bottom):
$$D_f = 2 \times q_\infty SC_f = 2 \times 24{,}500 \times 52.5 \times 2.07\times10^{-4} = 533 \text{ N}$$

## Q42: turbulent
$$\delta = \frac{0.37\,c}{Re_c^{0.2}} = \frac{0.37 \times 3}{(4.11\times10^7)^{0.2}} = 33.3 \text{ mm}$$
$$C_f = \frac{0.074}{Re_c^{0.2}} = 2.22\times10^{-3}$$
$$D_f = 2 \times 24{,}500 \times 52.5 \times 2.22\times10^{-3} = 5713 \text{ N}$$

**Comparison:** the turbulent boundary layer is **14 times thicker** and the skin friction drag is **11 times larger**. The turbulent velocity profile is fuller, with a much steeper gradient at the wall, so the wall shear stress is far higher ([[Laminar and Turbulent Boundary Layers]]).

## Q43: transition at $Re_{cr} = 10^6$
$$x_{cr} = \frac{Re_{cr}\,\mu}{\rho V} = \frac{10^6 \times 1.789\times10^{-5}}{1.225 \times 200} = 0.073 \text{ m}$$
Only the first 73 mm of a 3 m chord is laminar. Per surface, per unit span:
$$\frac{D_f'}{q_\infty} = \underbrace{\frac{0.074\,c}{Re_c^{0.2}}}_{\text{turbulent, whole chord}} - \underbrace{\frac{0.074\,x_{cr}}{Re_{cr}^{0.2}}}_{\text{remove turbulent, laminar part}} + \underbrace{\frac{1.328\,x_{cr}}{\sqrt{Re_{cr}}}}_{\text{add laminar part}}$$
$$= 0.006662 - 0.000341 + 0.000097 = 0.006418 \text{ m}$$
Total for both surfaces over the span:
$$D_f = 2 \times 24{,}500 \times 17.5 \times 0.006418 = 5504 \text{ N}$$

## Answers
| | $\delta_{TE}$ | $D_f$ |
| :--- | :--- | :--- |
| Laminar | 2.34 mm | 533 N |
| Turbulent | 33.3 mm | 5.71 kN |
| Transition at $10^6$ | | 5.50 kN |

The answer sheet gives 2.43 mm and 540 N for the laminar case. That uses $\delta = 5.2x/\sqrt{Re_x}$, the other common constant. Turbulent and mixed answers: 33.2 mm, 5.66 kN and 5.45 kN on the sheet, which differ from these by rounding.

## What it shows
At flight Reynolds numbers the boundary layer is turbulent over nearly the whole wing, so **the fully turbulent estimate is the realistic one**. The transition case is only 4% lower. This is why laminar-flow aerofoils, which delay transition with a favourable pressure gradient over a long forward section, are attractive ([[Laminar and Turbulent Boundary Layers]]).
