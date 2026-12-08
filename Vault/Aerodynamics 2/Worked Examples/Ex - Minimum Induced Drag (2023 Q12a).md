---
tags: [aero2/finite-wings, aero2/example, aero2/past-exam]
answer: "S = 91.1 m², AR = 3.17, Di = 4.01 kN"
source-problem: 2023 Q12a
---
# Ex - Minimum Induced Drag (2023 Q12a)

Uses [[Induced Drag]]

> [!question] 2023 Q12a [10]
> An aeroplane with a 17 m span and total mass 20,000 kg flies at 250 m/s at 36,000 ft, where $p = 22{,}500$ Pa and $T = -50$ °C. The lift coefficient is 0.2. Find the wing area and the minimum induced drag. Assume an elliptic lift distribution, $R = 287$ J/kg K and $g = 10$ m/s².

## Plan
"Minimum induced drag" plus "elliptic distribution" means $e = 1$. Density from the gas law, area from $L = W$, then the induced drag formula.

## Working
**Density**
$$\rho = \frac{p}{RT} = \frac{22{,}500}{287 \times 223.15} = 0.3513 \text{ kg/m}^3$$

**Dynamic pressure**
$$q_\infty = \tfrac12 \times 0.3513 \times 250^2 = 10{,}979 \text{ Pa}$$

**Wing area** from $L = W = 20{,}000 \times 10 = 200$ kN:
$$S = \frac{W}{q_\infty C_L} = \frac{200{,}000}{10{,}979 \times 0.2} = 91.1 \text{ m}^2$$

**Aspect ratio**
$$AR = \frac{b^2}{S} = \frac{17^2}{91.1} = 3.17$$

**Induced drag** ($e = 1$)
$$C_{D,i} = \frac{C_L^2}{\pi AR} = \frac{0.04}{\pi \times 3.17} = 0.00401$$
$$D_i = q_\infty SC_{D,i} = 10{,}979 \times 91.1 \times 0.00401 = 4013 \text{ N}$$

## Answer
$S = 91.1$ m², and the minimum induced drag is about **4.0 kN**.

## Shortcut
With $e = 1$, substituting $C_L$ and $AR$ gives a formula with only weight, span and dynamic pressure:
$$D_{i,min} = \frac{W^2}{\pi q_\infty b^2} = \frac{(200{,}000)^2}{\pi \times 10{,}979 \times 17^2} = 4013 \text{ N}$$
It shows that, for a given weight and speed, **span** (not area or aspect ratio by itself) controls induced drag. A good check on the long method.

## Traps
- Convert −50 °C to 223.15 K.
- Use $g = 10$ as the question says, not 9.81.
- AR of 3.17 is low (a fighter-like planform), so this aircraft pays heavily for lift. Compare $L/D_i = 200{,}000/4013 = 50$ from induced drag alone.
