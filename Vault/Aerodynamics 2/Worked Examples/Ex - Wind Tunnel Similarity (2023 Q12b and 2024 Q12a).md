---
tags: [aero2/aerofoils, aero2/example, aero2/past-exam]
answer: "2023: similar (Ma and Re both equal); 2024: V = 257 m/s, p = 1.14 MPa (11.3 atm)"
source-problem: 2023 Q12b, 2024 Q12a
---
# Ex - Wind Tunnel Similarity (2023 Q12b and 2024 Q12a)

Uses [[Flow Similarity]] · same method as [[Ex - Cryogenic Tunnel Similarity (2025 Q12c)]]

## 2023 Q12b: are the flows similar?
> [!question]
> Two geometrically similar aerofoils, one twice the size of the other. Small one: $T = 200$ K, $\rho = 1.23$ kg/m³, $V = 100$ m/s. Large one: $T = 800$ K, $\rho = 0.615$ kg/m³, $V = 200$ m/s. Assume $\mu \propto T^{1/2}$. Are the two flows dynamically similar? [9]

Check both parameters as ratios (large over small).

**Mach number**, $a \propto \sqrt T$:
$$\frac{Ma_2}{Ma_1} = \frac{200}{100}\sqrt{\frac{200}{800}} = 2 \times 0.5 = 1$$
Equal Mach numbers ($Ma = 0.353$ in both).

**Reynolds number**, with $\mu \propto \sqrt T$:
$$\frac{Re_2}{Re_1} = \frac{0.615}{1.23}\cdot\frac{200}{100}\cdot\frac{2}{1}\cdot\sqrt{\frac{200}{800}} = 0.5 \times 2 \times 2 \times 0.5 = 1$$

The Reynolds numbers are equal too, so **the flows are dynamically similar**, even though every individual quantity (size, speed, density, temperature) is different. That is the point of the question: similarity depends on the dimensionless groups, not on the raw numbers. You must check **both** $Ma$ and $Re$ to earn the marks.

## 2024 Q12a: what tunnel conditions?
> [!question]
> A Boeing 777X cruises at 880 km/h at 11.4 km ($p = 20.7$ kPa, $T = 217$ K). A 1/50 scale model is tested in a tunnel at −34 °C. Find the tunnel pressure and velocity so that $C_L$ and $C_D$ match free flight. Assume $\mu$ and $a$ both proportional to $T^{1/2}$. [12]

Matching coefficients needs matching $Ma$ and $Re$.

**Mach**: $T_{wt} = 239.15$ K.
$$V_{wt} = V_f\sqrt{\frac{T_{wt}}{T_f}} = 244.4 \times \sqrt{\frac{239.15}{217}} = 256.6 \text{ m/s}$$

**Reynolds**: $\rho = p/RT$ and $\mu \propto \sqrt T$, so $Re \propto pVc/T^{3/2}$:
$$p_{wt} = p_f\cdot\frac{V_f}{V_{wt}}\cdot\frac{c_f}{c_{wt}}\cdot\left(\frac{T_{wt}}{T_f}\right)^{3/2} = 20.7 \times 0.9525 \times 50 \times 1.157 = 1141 \text{ kPa}$$

**Answer**: $V_{wt} \approx 257$ m/s and $p_{wt} \approx 1.14$ MPa, about 11.3 atm.

The 50 times smaller model needs about 55 times the free-flight pressure. That is why big pressurised (and cryogenic) tunnels exist.

## Traps
- Convert km/h to m/s: $880/3.6 = 244.4$ m/s.
- The $T^{3/2}$ comes from $T$ in the density and $\sqrt T$ in the viscosity. Easy to get the power wrong.
