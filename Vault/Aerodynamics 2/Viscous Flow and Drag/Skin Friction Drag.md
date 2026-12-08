---
tags: [aero2/viscous, aero2/concept, aero2/derivation, aero2/memorise]
aliases: [Skin friction coefficient, cf, Cf, Flat plate drag, Friction drag]
lecture: L4
---
# Skin Friction Drag

Part of [[Aerodynamics Part 1]] · caused by wall shear in [[Boundary Layers]] · one part of [[Drag Breakdown|profile drag]]

## From shear stress to drag coefficient
Lecture 4 repeats the strip integration of [[Lift from Pressure Distribution]] but with the shear stress $\tau$ instead of $p$. On a strip of length $ds$, the friction force is $\tau(1)\,ds$, acting **tangential** to the surface. Pressure is normal to the surface at angle $\theta$ from the vertical; shear is tangential at the same angle $\theta$ from the horizontal.

**Axial component.** On the upper surface the contribution to $A$ is $\tau_u\cos\theta\,ds_u$; with $\cos\theta\,ds = dx$:
$$A = \int_0^c (\tau_l + \tau_u)\,dx \quad\Rightarrow\quad c_a = \frac1c\int_0^c \left(c_{f,l} + c_{f,u}\right)dx$$
with the skin friction coefficients $c_{f,u} = \tau_u/q_\infty$ and $c_{f,l} = \tau_l/q_\infty$.

**Normal component** (small, from the surface slope):
$$c_n = \frac1c\int_0^c\left(c_{f,l}\frac{dy_l}{dx} + c_{f,u}\frac{dy_u}{dx}\right)dx$$

**To drag.** $c_d = c_n\sin\alpha + c_a\cos\alpha$, and at small $\alpha$:
$$\boxed{c_d \approx c_a \approx \frac1c\int_0^c\left(c_{f,l} + c_{f,u}\right)dx}$$
So if you know $\tau$ over both surfaces you can get the friction drag the same way you get lift from $C_p$.

## The flat-plate model
We can **approximate** friction on an aerofoil by that on a **flat plate at zero angle of attack**. The approximation is better for thinner sections at lower $\alpha$. This lets us use boundary layer theory for the incompressible flow over a plate.

### Laminar
Local values at distance $x$ from the leading edge:
$$\delta = \frac{5.0\,x}{\sqrt{Re_x}}, \qquad c_{f_x} = \frac{\tau_w}{q_\infty} = \frac{0.664}{\sqrt{Re_x}}$$
Since $Re_x \propto x$: $\delta \propto x^{1/2}$ (the layer grows parabolically) and $\tau_w \propto x^{-1/2}$ (shear **decreases** along the plate, highest at the leading edge where the layer is thinnest).

The total drag on one side of a plate of length $L$ and unit span is
$$D_f = \int_0^L \tau_w\,dx$$
Define the **total skin friction drag coefficient** (note: capital $C_f$, based on the whole area $S = L \times 1$):
$$C_f = \frac{D_f}{q_\infty S}$$
Integrating $c_{f_x}$ (Tutorial Q45, bookwork):
$$C_f = \frac1L\int_0^L \frac{0.664}{\sqrt{\rho V x/\mu}}\,dx = \frac{0.664}{L}\sqrt{\frac{\mu}{\rho V}}\left[2x^{1/2}\right]_0^L = \boxed{\frac{1.328}{\sqrt{Re_L}}}$$
with $Re_L = \rho_\infty V_\infty L/\mu_\infty$ based on the **plate length**.

> [!warning] Do not confuse $C_f$ with $c_{f_x}$
> $c_{f_x}$ is local (uses $Re_x$); $C_f$ is the plate average (uses $Re_L$). The average is exactly twice the local value at the trailing edge.

### Turbulent (empirical)
$$\delta = \frac{0.37\,x}{Re_x^{1/5}}, \qquad c_{f_x} = \frac{0.0592}{Re_x^{1/5}}, \qquad \boxed{C_f = \frac{0.074}{Re_L^{1/5}}}$$
Now $\delta \propto x^{4/5}$ and $C_f \propto L^{-1/5}$ (against $L^{-1/2}$ laminar). These results come from experiment, because turbulence has no exact theory.

![[Flat Plate Skin Friction Laminar vs Turbulent.png|560]]
*C_f against Re_L, plotted from the two formulas. Real plates follow the laminar line up to transition, then move across towards the turbulent line.*

![[Skin Friction vs Reynolds Number.png|480]]
*Lecture version of the same plot, with the transition path.*

Typical numbers: $Re_L$ for real flight is $10^5$ to $10^8$, and $C_f$ is of order $10^{-2}$ to $10^{-3}$. All results here are for **low-speed incompressible** flow; at supersonic speed $C_f$ falls (Tutorial Q20 tells you to reduce it by 20% at Mach 2.2).

## Applying it to an aerofoil
1. An aerofoil has **two** wetted surfaces, so $D_f = D_{f,top} + D_{f,bottom} = 2D_{f,top}$.
2. Base $Re$ on the chord: $Re_c = \rho V c/\mu$.
3. Laminar: $c_{d,f} = 2 \times \dfrac{1.328}{\sqrt{Re_c}} = \dfrac{2.656}{\sqrt{Re_c}}$ (the result Tutorial Q45 asks you to show). Turbulent: $c_{d,f} = 2 \times 0.074/Re_c^{1/5}$.
4. Compare with the measured $c_d$ from the data sheet. The difference is the **pressure (form) drag** from separation. See [[Drag Breakdown]].

## Mixed laminar and turbulent flow
A real boundary layer is laminar from the leading edge to $x_{cr}$, then turbulent. The standard estimate (Tutorial Q33, Q35, Q43):
1. Find $x_{cr}$ from $Re_{cr} = \rho V x_{cr}/\mu$.
2. Take the **turbulent** drag over the whole length $L$.
3. **Subtract** the turbulent drag over $0$ to $x_{cr}$ (which isn't really turbulent).
4. **Add** the laminar drag over $0$ to $x_{cr}$.

$$D_f = q_\infty b\left[L\,\frac{0.074}{Re_L^{1/5}} - x_{cr}\frac{0.074}{Re_{cr}^{1/5}} + x_{cr}\frac{1.328}{\sqrt{Re_{cr}}}\right]$$
per side, for span $b$.

> [!example] A-10 wing as a flat plate (Tutorial Q41 to Q43)
> Chord 3 m, span 17.5 m, 200 m/s at sea level: $Re_c = 4.1\times10^7$.
> - All laminar: $\delta_{TE} = 2.3$ mm, $D_f \approx 533$ N.
> - All turbulent: $\delta_{TE} = 33$ mm, $D_f \approx 5710$ N, more than ten times larger.
> - Transition at $Re_{cr} = 10^6$: $x_{cr} = 7.3$ cm only, so the result ($\approx 5500$ N) is close to fully turbulent.
> Full working in [[Ex - Skin Friction on A-10 Wing]].

## Related
- [[Laminar and Turbulent Boundary Layers]] for why the two formulas differ
- [[Drag Breakdown]] for how much of $c_d$ is friction
- [[Ex - Skin Friction Share of Aerofoil Drag]] for the Q31 to Q36 style

> [!quote] Source
> [[ENG2037 L4 - Viscosity and Stall.pdf#page=13|L4 slides 13–26]] · [[ENG2037 L4 - Viscosity and Stall.pdf#page=49|L4 slides 49–58]] · Anderson, *Introduction to Flight* §4.15–4.17
