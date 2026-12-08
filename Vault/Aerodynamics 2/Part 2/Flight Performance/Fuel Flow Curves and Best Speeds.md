---
tags: [aero2/performance, aero2/derivation, aero2/memorise]
aliases: [Fuel flow curve, Best endurance speed, Best range speed, V_E, V_R, Tangent from origin]
lecture: Part II performance
---
# Fuel Flow Curves and Best Speeds

Part of [[Flight Mechanics Part 2]] · uses [[Specific Fuel Consumption]] and the [[Drag Polar]] · same shapes as [[Thrust Required]] and [[Power Required]] · feeds [[Breguet Range and Endurance - Propeller]] and [[Breguet Range and Endurance - Jet]]

## The fuel flow curve
For a given weight and altitude, plot the fuel flow rate $\dot W_f$ against true airspeed. Because $\dot W_f$ is just the engine SFC multiplied by the power (propeller) or thrust (jet) required, the fuel flow curve has the same U shape as the [[Power Required|power required]] or [[Thrust Required|thrust required]] curve.

![[Fuel Flow Curve Prop.png|540]]
*Fuel flow curve for a propeller aircraft. The lowest point gives the best endurance speed; the tangent from the origin touches the curve at the best range speed.*

Given a fixed amount of fuel:
- **Best endurance** happens when the fuel flow rate is lowest, $\min(\dot W_f)$. This is the bottom of the curve.
- **Best range** happens when the fuel flow per unit speed is lowest, $\min(\dot W_f/V_\infty)$. Since
$$\frac{\dot W_f}{V_\infty} = \frac{dW_f/dt}{dx/dt} = \frac{dW_f}{dx}$$
this is the fuel burned per unit distance. On the plot, $\dot W_f/V_\infty$ is the slope of a line from the origin to a point on the curve, and it is smallest where that line is **tangent** to the curve.

> [!warning] The tangent must start at (0, 0)
> The lecture figures all carry the note "tangent line MUST start at (0,0)". A tangent from anywhere else does not measure $\dot W_f/V$. This is the same construction used on the [[Power Required]] curve to find the minimum-thrust speed.

Because the tangent point is always to the right of the minimum, **the best range speed is always faster than the best endurance speed**.

## Propeller aircraft: derivation
With $\dot W_f = c_b P_R/\eta_p$ and $P_R = DV_\infty$, and using $C_L = 2W/(\rho_\infty V_\infty^2 S)$ in the drag polar:
$$\dot W_f = \frac{c_b}{\eta_p}\left[\tfrac12\rho_\infty V_\infty^3 S C_{D,0} + \frac{2kW^2}{\rho_\infty S V_\infty}\right]$$
The first term (zero-lift) grows as $V^3$, the second (induced) falls as $1/V$.

**Best endurance**, $d\dot W_f/dV_\infty = 0$:
$$\frac{d\dot W_f}{dV_\infty} = \frac{c_b}{\eta_p}\left[\tfrac32\rho_\infty V_\infty^2 S C_{D,0} - \frac{2kW^2}{\rho_\infty S V_\infty^2}\right] = 0 \quad\Rightarrow\quad V_\infty^4 = \frac{4kW^2}{3C_{D,0}\rho_\infty^2 S^2}$$
$$\boxed{V_E = \sqrt{\frac{2W}{\rho_\infty S}}\left(\frac{k}{3C_{D,0}}\right)^{1/4}, \qquad C_{L,E} = \sqrt{\frac{3C_{D,0}}{k}}}$$
This is the [[Power Required|minimum power]] condition, $C_{D,0} = \tfrac13 C_{D,i}$.

**Best range**, $d(\dot W_f/V_\infty)/dV_\infty = 0$:
$$\frac{\dot W_f}{V_\infty} = \frac{c_b}{\eta_p}\left[\tfrac12\rho_\infty V_\infty^2 S C_{D,0} + \frac{2kW^2}{\rho_\infty S V_\infty^2}\right]$$
$$\frac{d}{dV_\infty}\left(\frac{\dot W_f}{V_\infty}\right) = \frac{c_b}{\eta_p}\left[\rho_\infty V_\infty S C_{D,0} - \frac{4kW^2}{\rho_\infty S V_\infty^3}\right] = 0 \quad\Rightarrow\quad V_\infty^4 = \frac{4kW^2}{C_{D,0}\rho_\infty^2 S^2}$$
$$\boxed{V_R = \sqrt{\frac{2W}{\rho_\infty S}}\left(\frac{k}{C_{D,0}}\right)^{1/4}, \qquad C_{L,R} = \sqrt{\frac{C_{D,0}}{k}}}$$
This is the [[Thrust Required|minimum thrust]] (maximum $L/D$) condition, $C_{D,0} = C_{D,i}$.

![[Prop Fuel Flow Computed.png|560]]
*Fuel flow computed for the propeller aircraft in [[Ex - Propeller Range on Remaining Fuel]] (2,100 lb, $S$ = 174 ft², $C_{D,0}$ = 0.02, $e$ = 0.81, $\eta_p$ = 0.85, $c_b$ = 0.45). The ideal best-endurance speed is about 61 kt and the best-range speed about 80 kt.*

> [!note] Ideal speeds can sit below the stall
> The parabolic-polar optimum for endurance needs a high $C_L$ ($\sqrt{3C_{D,0}/k} = 1.07$ in the figure above), which can be close to $C_{L,max}$. In practice the pilot flies a little faster than the computed $V_E$ to keep a margin from the stall and buffet boundary, shaded on the lecture plots.

## Jet aircraft: derivation
With $\dot W_f = c_t T_R = c_t D$:
$$\dot W_f = c_t\left[\tfrac12\rho_\infty V_\infty^2 S C_{D,0} + \frac{2kW^2}{\rho_\infty S V_\infty^2}\right]$$
This is the thrust required curve scaled by $c_t$.

**Best endurance** is minimum drag, which is the [[Thrust Required|minimum thrust]] result:
$$\boxed{V_E = \sqrt{\frac{2W}{\rho_\infty S}}\left(\frac{k}{C_{D,0}}\right)^{1/4}, \qquad C_{L,E} = \sqrt{\frac{C_{D,0}}{k}}}$$

**Best range** minimises $D/V_\infty$:
$$\frac{D}{V_\infty} = \tfrac12\rho_\infty V_\infty S C_{D,0} + \frac{2kW^2}{\rho_\infty S V_\infty^3} \quad\Rightarrow\quad \tfrac12\rho_\infty S C_{D,0} - \frac{6kW^2}{\rho_\infty S V_\infty^4} = 0$$
$$\boxed{V_R = \sqrt{\frac{2W}{\rho_\infty S}}\left(\frac{3k}{C_{D,0}}\right)^{1/4}, \qquad C_{L,R} = \sqrt{\frac{C_{D,0}}{3k}}}$$
At this point $C_{D,0} = 3C_{D,i}$, which is the maximum of $C_L^{1/2}/C_D$.

![[Jet Fuel Flow Computed.png|560]]
*Fuel flow computed for the jet in [[Ex - Jet Best Range at Altitude]] (5,000 lb at 25,000 ft, $C_D = 0.018 + 0.095C_L^2$, $c_t = 1.0\ \text{hr}^{-1}$). $V_E$ = 346 ft/s and $V_R$ = 455 ft/s, matching the 455.7 ft/s in the lecture example.*

> [!tip] A neat check
> In both cases $V_R/V_E = 3^{1/4} \approx 1.32$. The best-range speed is about 32% faster than the best-endurance speed, for propellers and jets alike, as long as the drag polar is parabolic. The jet's speeds are both a step faster than the propeller's: the jet's $V_E$ equals the propeller's $V_R$.

## Effect of weight and altitude
![[Fuel Flow Weight Effect.png|500]]
*Propeller aircraft at constant altitude: as the aircraft gets heavier, the whole curve moves up and to the right, and both best speeds increase (they scale with $\sqrt W$).*

![[Fuel Flow Altitude Effect.png|500]]
*Propeller aircraft at constant weight: climbing moves the curve to the right (speeds scale with $1/\sqrt{\rho_\infty}$) and upward, so the minimum fuel flow rises with altitude. This is why propeller endurance is best near sea level.*

![[Jet Fuel Flow Weight Effect.png|500]]
*Jet aircraft at constant density altitude: the same shift with weight. For a jet the minimum fuel flow (minimum drag times $c_t$) does not depend on altitude, but the speed at which it occurs does.*

Because the aircraft burns fuel and gets lighter, the best speeds fall during a long cruise. Holding the best $C_L$ as weight falls means either slowing down or climbing slowly into thinner air (the "cruise climb"), which leads into the different integration paths in the Breguet equations.

## Summary
| | Endurance (min $\dot W_f$) | Range (min $\dot W_f/V$) |
| :--- | :--- | :--- |
| Propeller | $C_L = \sqrt{3C_{D,0}/k}$, max $C_L^{3/2}/C_D$ | $C_L = \sqrt{C_{D,0}/k}$, max $C_L/C_D$ |
| Jet | $C_L = \sqrt{C_{D,0}/k}$, max $C_L/C_D$ | $C_L = \sqrt{C_{D,0}/(3k)}$, max $C_L^{1/2}/C_D$ |

![[Aerodynamic Ratios Prop.png|440]]
![[Aerodynamic Ratios Jet.png|440]]
*Lecture versions: the ratio that governs each optimum, plotted against airspeed, for the propeller (top) and the jet (bottom).*

## Related
- [[Range and Endurance Overview]]
- [[Breguet Range and Endurance - Propeller]] · [[Breguet Range and Endurance - Jet]]
- [[Power Required]]: same tangent-from-origin construction

> [!quote] Source
> [[ENG2037 P2 - Range and Endurance.pdf#page=15|Range and endurance slides 15–24]] · Leishman, *Introduction to Aerospace Flight Vehicles*, flight range and endurance chapter ([[Reading List]])
