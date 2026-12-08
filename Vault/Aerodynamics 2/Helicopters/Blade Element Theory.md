---
tags: [aero2/helicopters, aero2/bookwork, aero2/derivation]
aliases: [BET, Blade element theory, Inflow angle, Ideal twist, Tip loss, Collective pitch, Three-quarter radius]
lecture: L7 Helicopters (extension from Seddon and Newman ch. 3)
---
# Blade Element Theory

Part of [[Aerodynamics Part 1]] · uses [[Lift Curve and Aerofoil Data|aerofoil data]] and [[Rotor Coefficients and Figure of Merit|rotor coefficients]] · complements [[Momentum Theory in Hover]]

> [!note] Beyond the lectures
> Momentum theory treats the rotor as a disk and says nothing about the blades. Blade element theory (BET) is the step that connects the rotor to the aerofoil work from L2 to L4: pitch angle, angle of attack, $c_l$ and $c_d$. The lectures show the blade and its pitch control qualitatively ([[Rotor Basics and Torque]]); this note follows Seddon and Newman ch. 3, which daniel supplied.

## The idea
Cut the blade into thin spanwise strips. Treat each strip as a 2D aerofoil section working in the local flow, find its lift and drag from section data, resolve into thrust and torque, and **integrate along the span**. This is strip theory, the same idea as building a wing from 2D sections.

The blade is treated as **rigid**. In reality it is flexible, but at normal rotor speeds centrifugal force is by far the largest force on it and holds it nearly straight.

## Flow at a blade section
A section at radius $r$ (chord $c$, width $dr$) sees two velocity components:
- $\Omega r$ in the disk plane, from rotation,
- $v_c + v_i$ perpendicular to it, from climb plus induced flow.

![[Blade Element Velocities and Forces.png|600]]
*Velocities and forces at a blade element in vertical flight. Lift is normal to the resultant velocity, so it tilts back by the inflow angle.*

The resultant velocity and the **inflow angle** are
$$U = \sqrt{(v_c + v_i)^2 + (\Omega r)^2}, \qquad \phi = \tan^{-1}\frac{v_c + v_i}{\Omega r} \approx \frac{v_c + v_i}{\Omega r}$$

The pilot sets the **pitch angle** $\theta$ with the collective lever. The angle of attack the section actually sees is
$$\boxed{\alpha = \theta - \phi}$$
This is the rotor version of the [[Wingtip Vortices and Downwash|induced angle of attack]]: downwash reduces the effective angle.

## Thrust and torque on an element
$$dL = \tfrac12\rho U^2c\,dr\,C_L, \qquad dD = \tfrac12\rho U^2c\,dr\,C_D$$

Resolving normal and parallel to the disk:
$$dT = dL\cos\phi - dD\sin\phi, \qquad dQ = (dL\sin\phi + dD\cos\phi)\,r$$

Since $\phi$ is small and the section has a high lift to drag ratio:
$$U \approx \Omega r, \qquad dT \approx dL, \qquad dQ \approx (\phi\,dL + dD)\,r$$

The $\phi\,dL$ term in the torque is the **induced** part (lift tilted back), and $dD$ is the **profile** part. These are the same two power components as in [[Rotor Coefficients and Figure of Merit]].

## Non-dimensional form
Write $x = r/R$ and the **inflow factor** $\lambda = (v_c + v_i)/\Omega R = x\phi$. For $N$ blades, and using the solidity $\sigma = Nc/\pi R$:
$$dC_T = \sigma C_L x^2\,dx \quad\Rightarrow\quad C_T = \sigma\int_0^1 C_Lx^2\,dx$$
$$C_Q = C_P = \sigma\int_0^1\left(\lambda C_Lx^2 + C_Dx^3\right)dx$$

$C_P = C_Q$ because $P = \Omega Q$ and the extra $\Omega$ cancels with the extra $R$ in the denominators.

The $x^2$ weighting is important: the outer part of the blade, which moves fastest, does most of the lifting. Half the thrust comes from outboard of about 80% radius.

## Linear lift: the thrust formula
Below stall and ignoring compressibility, $C_L = a\alpha = a(\theta - \phi)$, with $a \approx 5.7$ per radian. That is a little under $2\pi$ to allow for viscous losses, and conveniently equal to 0.1 per degree. Then
$$C_T = \sigma a\int_0^1\left(\theta x^2 - \lambda x\right)dx$$

For an **untwisted** blade (constant $\theta$) with **uniform** inflow (constant $\lambda$):
$$\boxed{C_T = \sigma a\left(\frac{\theta}{3} - \frac{\lambda}{2}\right)}$$

### Twist and the three-quarter radius rule
Real blades are twisted nose-down towards the tip, $\theta = \theta_0 - kx$, to even out the loading. Integrating gives
$$C_T = \sigma a\left(\frac{\theta_0}{3} - \frac{k}{4} - \frac{\lambda}{2}\right) = \sigma a\left(\frac{\theta_{0.75}}{3} - \frac{\lambda}{2}\right), \qquad \theta_{0.75} = \theta_0 - \tfrac34k$$
So **a linearly twisted blade gives the same thrust as an untwisted blade set at its 75% radius pitch.** This is why collective pitch is usually quoted at three-quarter radius.

### Collective pitch for a given thrust (hover)
Momentum theory gives $\lambda = \tfrac12\sqrt{C_T}$ in hover. Substitute it in to remove $\lambda$:
$$\theta_{0.75} = \frac{3C_T}{\sigma a} + \frac34\sqrt{C_T}$$
The first term is the pitch needed to make the lift; the second is the extra pitch needed to make up for the downwash.

> [!example] Collective for the Alouette
> With the assumed values from [[Rotor Coefficients and Figure of Merit]] ($C_T = 0.0080$, $\sigma = 0.061$, $a = 5.7$):
> $$\theta_{0.75} = \frac{3 \times 0.0080}{0.061 \times 5.7} + \tfrac34\sqrt{0.0080} = 0.0690 + 0.0671 = 0.136 \text{ rad} = 7.8°$$
> Almost half the collective goes into overcoming the inflow.

## Is uniform inflow a good assumption?
Apply BET and momentum theory to each **annulus** of the disk separately (radius $r$, width $dr$) instead of the whole disk. Momentum on the annulus gives $dT = 4\pi\rho r\,v_i^2\,dr$; BET gives the same $dT$ from the blade strips. Equating gives a quadratic for the local inflow:
$$\lambda_i(x) = \frac{\sigma a}{16}\left[\sqrt{1 + \frac{32\,\theta x}{\sigma a}} - 1\right]$$

![[Blade Element Non-uniform Inflow.png|540]]
*Seddon's example: σ = 0.08, a = 5.7, twist from 12° at the root to 6° at the tip (7.5° at 75% radius). The local inflow varies strongly along the blade, but the thrust integrand changes much less.*

Seddon's numbers, which I re-ran: uniform inflow gives $C_T = 0.0091$; integrating the non-uniform inflow gives $C_T = 0.0092$. **A 1.7% difference.** The inflow distribution looks very different, but the thrust hardly changes. So uniform inflow is fine for most performance estimates. It is less good for power: a linear inflow variation raises induced power by about 13%, which is what $k_i$ covers.

## Ideal twist
The local inflow is constant along the blade when $\theta x$ is constant, that is
$$\theta = \frac{\theta_{tip}}{x}$$
This is **ideal twist**. Uniform inflow is the minimum induced power case, so it is the rotor equivalent of elliptic loading. Then
$$C_T = \frac{\sigma a}{2}(\theta_{tip} - \lambda)$$
It can't actually be built (the pitch goes to infinity at the root), but a strong linear twist approximates it over the outer blade where the lift is. Large rotors like the Chinook's have visibly twisted blades.

## Power and mean lift coefficient
With uniform inflow and constant profile drag $C_{D0}$, the torque integral gives
$$C_P = \lambda C_T + \frac{\sigma C_{D0}}{4} \quad\xrightarrow{\text{hover}}\quad C_P = k_i\cdot\tfrac12C_T^{3/2} + \frac{\sigma C_{D0}}{4}$$
which is the momentum theory result plus the profile power, now derived from the blades. In climb, $\lambda$ includes $v_c$, so the climb power $T v_c$ appears automatically.

The **blade mean lift coefficient**, the uniform $C_L$ that gives the same thrust, follows from $C_T = \sigma\bar C_L\int_0^1x^2\,dx$:
$$\bar C_L = \frac{3C_T}{\sigma}$$

**Design trade-off.** For a high figure of merit you want low $\sigma C_{D0}$. Low solidity seems the obvious route, but less blade area means higher angles of attack for the same thrust, which brings the blades closer to stall and to compressibility drag rise at the tips. The answer is the lowest solidity that still leaves a good stall margin, especially for forward flight, where the retreating blade is the limit ([[Retreating Blade Stall and Forward Flight]]).

## Tip loss
Actuator disk theory assumes lift right out to the edge of the disk. Real blades are separate, so air escapes round the tips, pulled by the tip vortices, and lift falls off sharply over the last few percent of span. The simple fix: assume the blade lifts only out to $x = B$ (with $B \approx 0.97$ to $0.98$) and has drag beyond that.
- Thrust at a given pitch is 5 to 10% lower.
- The effective disk area shrinks by $B^2$, so the induced velocity rises by $1/B$ and induced power by about 2 to 3%. This is usually absorbed into $k_i$.

## Related
- [[Momentum Theory in Hover]] and [[Momentum Theory in Climb]]
- [[Rotor Coefficients and Figure of Merit]]
- [[Lift Curve and Aerofoil Data]], [[Aerofoil Stall]]
- [[Finite Wing Lift Slope]] for the fixed-wing analogue (downwash reduces effective angle)

> [!quote] Source
> Seddon and Newman, *Basic Helicopter Aerodynamics* (3rd ed., 2011), ch. 3, Rotor in Vertical Flight: Blade Element Theory ([[Reading List]]) · [[ENG2037 L7 - Helicopters.pdf#page=4|L7 slides 4–7]] for blade pitch and coning
