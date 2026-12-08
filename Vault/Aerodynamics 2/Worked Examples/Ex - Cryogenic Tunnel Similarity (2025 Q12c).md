---
tags: [aero2/aerofoils, aero2/example, aero2/past-exam]
answer: "T_wt = 144 K, V_wt = 106 m/s, L_full/L_model = 16"
source-problem: 2025 Q12c
---
# Ex - Cryogenic Tunnel Similarity (2025 Q12c)

Uses [[Flow Similarity]]

> [!question] 2025 Q12c
> An aircraft cruises at 150 m/s at standard sea level ($T = 15$ °C, $p = 1$ atm, $\mu = 1.8\times10^{-5}$ Pa·s). A pressurised cryogenic tunnel ($p_{wt} = 4$ atm) uses a 1:8 scale model, with air as the working fluid.
> (i) Find the test-section velocity and temperature for dynamic similarity, assuming $\mu \propto \sqrt T$. [7]
> (ii) At the same angle of attack, find the ratio of full-scale lift to model lift. [3]

## Plan
Dynamic similarity for geometrically similar bodies means **both** Mach number and Reynolds number must match. Two conditions, two unknowns ($V_{wt}$ and $T_{wt}$). Write everything as ratios so the constants cancel.

## Working
**Mach number.** $a \propto \sqrt T$, so
$$\frac{V_{wt}}{\sqrt{T_{wt}}} = \frac{V_f}{\sqrt{T_f}} \quad\Rightarrow\quad V_{wt} = V_f\sqrt{\frac{T_{wt}}{T_f}}$$

**Reynolds number.** $Re = \rho Vc/\mu$ with $\rho = p/RT$ and $\mu \propto \sqrt T$:
$$\frac{Re_{wt}}{Re_f} = \frac{p_{wt}}{p_f}\cdot\frac{T_f}{T_{wt}}\cdot\frac{V_{wt}}{V_f}\cdot\frac{c_{wt}}{c_f}\cdot\sqrt{\frac{T_f}{T_{wt}}}$$
Substitute the Mach condition, $V_{wt}/V_f = \sqrt{T_{wt}/T_f}$, which cancels the last square root:
$$\frac{Re_{wt}}{Re_f} = 4 \times \frac{T_f}{T_{wt}} \times \frac18 = \frac{T_f}{2T_{wt}}$$
Setting this equal to 1:
$$T_{wt} = \frac{T_f}{2} = \frac{288.15}{2} = 144 \text{ K} \;(-129\text{ °C})$$
$$V_{wt} = 150\sqrt{0.5} = 106 \text{ m/s}$$

**Lift ratio.** Same $Ma$, $Re$ and $\alpha$, so the **same $C_L$**. Then $L \propto \rho V^2S$, and $\rho V^2 \propto pMa^2$ (since $\rho V^2 = \gamma p\,Ma^2$). With equal Mach numbers:
$$\frac{L_f}{L_{wt}} = \frac{p_f}{p_{wt}}\cdot\frac{S_f}{S_{wt}} = \frac14 \times 8^2 = 16$$

## Answer
$T_{wt} = 144$ K, $V_{wt} = 106$ m/s, and full-scale lift is 16 times the model lift.

## Why cryogenic
A 1:8 model at the same Reynolds number needs 8 times more $\rho V/\mu$. Speed can't go up (that breaks Mach matching), so the tunnel raises density by pressurising and cooling. Cooling also lowers $\mu$ and the speed of sound, so the same Mach number is reached at lower speed. Facilities like the European Transonic Windtunnel work this way, using nitrogen.

## Traps
- Don't forget the Mach condition. Matching Reynolds number alone has infinitely many solutions.
- Use **absolute** temperatures. 15 °C is 288.15 K.
- In (ii), the model lift isn't 1/64 of full scale: the higher tunnel pressure makes up a factor of 4.
