---
tags: [aero2/hub]
aliases: [Part 2, Part II, Flight mechanics, Flight performance and stability, Part 2 hub]
course: ENG2037 Aerodynamics 2
lecturer: Dr Tao Zhang
---
# Flight Mechanics Part 2

Part of [[Aero 2 MOC]] · Part II: equations of motion, flight performance, control and stability · Dr Tao Zhang · follows [[Aerodynamics Part 1]]

## How Part II fits together
Part I asked how a wing makes lift and drag. Part II takes those forces as given, through the [[Drag Polar]] $C_D = C_{D,0} + kC_L^2$, and asks what the whole aircraft does with them.

| Block | Length | Question | Hub notes |
| :--- | :--- | :--- | :--- |
| Airplane equations of motion | 1 week | How do we describe aircraft motion? | [[Aircraft Axes and Motion]] |
| Elements of flight performance | 2 weeks | How do we compute speed, power, range and endurance? | [[Thrust Required]], [[Range and Endurance Overview]] |
| Control and stability | 1 week | How do we operate the aircraft? | [[Static and Dynamic Stability]] |

```mermaid
graph LR
  A[Aircraft axes and EoM] --> B[Level flight: L = W, T = D]
  A --> C[Turns and pull-ups: load factor]
  C --> D[V-n diagram]
  B --> E[Drag polar]
  E --> F[Thrust and power required]
  F --> G[Max speed and flight envelope]
  F --> H[Fuel flow and best speeds]
  H --> I[Breguet range and endurance]
  A --> J[Trim: forces and moments zero]
  J --> K[Longitudinal static stability]
  K --> L[Neutral point and static margin]
```

## Notes
**Equations of motion** (Week 1)
- [[Aircraft Axes and Motion]]: centre of gravity, body, wind and ground axes, $U, V, W$, $P, Q, R$, the six equations
- [[Level Flight and Climb]]: $T = D$, $L = W$; climb angle and rate of climb
- [[Turns Pull-ups and Load Factor]]: $n = L/W$, banked turns, pull-ups
- [[V-n Diagram]]: the manoeuvring envelope

**Flight performance** (Weeks 2 and 3)
- [[Thrust Required]]: $T_R = W/(L/D)$, minimum thrust at $C_{D,0} = C_{D,i}$
- [[Power Required]]: $P_R = T_RV$, minimum power at $C_{D,0} = \tfrac13 C_{D,i}$
- [[Thrust and Power Available]]: propeller and jet, maximum speed
- [[Flight Envelope and Stall Speed]]: stall in EAS, the speed-altitude envelope
- [[Takeoff and Landing]]: ground roll, ground effect
- [[Range and Endurance Overview]]: definitions, fuel burn integrals, summary of optima, payload-range
- [[Specific Fuel Consumption]]: BSFC and TSFC, units
- [[Fuel Flow Curves and Best Speeds]]: $V_E$, $V_R$ and the tangent from the origin
- [[Breguet Range and Endurance - Propeller]]
- [[Breguet Range and Endurance - Jet]]

**Control and stability** (Week 4)
- [[Static and Dynamic Stability]]: definitions; longitudinal, lateral, directional
- [[Control Surfaces]]: elevator, ailerons, rudder, trim tabs, fly-by-wire
- [[Trimmed Flight and Stability Derivatives]]: trim equations, $C_{M,0} > 0$ and $\partial C_M/\partial\alpha < 0$
- [[Longitudinal Static Stability]]: wing and tail pitching moments
- [[Neutral Point and Static Margin]]: $h_n$, $h = h_n - x_{cg}$, tail volume coefficient

## Worked examples
| Example | Topic | Answer |
| :--- | :--- | :--- |
| [[Ex - Level Flight Trim with Tail Load]] | Trim of forces and moments | $L_W = W/(1 - a)$, $l_1/l_2 = a$ |
| [[Ex - Fighter Banked Turn]] | Load factor, turn radius | $n = 2.37$, $R = 786$ m; at $n = 7$, $R = 243$ m |
| [[Ex - Thrust Required Cessna T-41A]] | Thrust required | $T_R = 263$ lb; $T_{R,min} = 217$ lb |
| [[Ex - Thrust and Power Required Citation X]] | Thrust and power required | $T_R = 1304$ lb, $P_R = 1185$ hp |
| [[Ex - Propeller Range on Remaining Fuel]] | Breguet range, propeller | 162 nm |
| [[Ex - Jet Best Range at Altitude]] | Breguet range, jet | 596 nm at 456 ft/s |
| [[Ex - Static Margin with Conventional Tail]] | Static margin | $h/\bar c = 0.18$, stable |

## Core formulas
| | |
| :--- | :--- |
| Level flight | $L = W = \tfrac12\rho V^2SC_L$, $\;T = D$ |
| Climb | $T - D - W\sin\gamma = 0$, $\;L - W\cos\gamma = 0$, $\;V_c = V\sin\gamma$ |
| Load factor | $n = L/W$; level turn $n = 1/\cos\phi$; pull-up $n = 1 + V^2/(gR)$ |
| Drag polar | $C_D = C_{D,0} + kC_L^2$, $\;k = 1/(\pi eAR)$ |
| Thrust required | $T_R = W/(L/D)$; min at $C_{D,0} = C_{D,i}$, $(L/D)_{max} = 1/(2\sqrt{kC_{D,0}})$ |
| Power required | $P_R = T_RV = \sqrt{2W^3C_D^2/(\rho SC_L^3)}$; min at $C_{D,0} = \tfrac13 C_{D,i}$ |
| Jet max speed | $V_{max} \approx \sqrt{T_A/(\tfrac12\rho SC_{D,0})}$ |
| Stall speed | $V_s = \sqrt{2W/(\rho SC_{L,max})}$ |
| SFC | $\dot W_f = c_bP$ (piston), $\;\dot W_f = c_tT$ (jet) |
| Prop endurance | $E = \dfrac{\eta_p}{c_b}\dfrac{C_L^{3/2}}{C_D}\sqrt{2\rho S}\left(W_1^{-1/2} - W_0^{-1/2}\right)$ |
| Prop range | $R = \dfrac{\eta_p}{c_b}\dfrac{C_L}{C_D}\ln\dfrac{W_0}{W_1}$ |
| Jet endurance | $E = \dfrac{1}{c_t}\dfrac{C_L}{C_D}\ln\dfrac{W_0}{W_1}$ |
| Jet range | $R = \dfrac{2}{c_t}\sqrt{\dfrac{2}{\rho S}}\dfrac{C_L^{1/2}}{C_D}\left(W_0^{1/2} - W_1^{1/2}\right)$ |
| Stability criterion | $C_{M,0} > 0$, $\;\partial C_{M,cg}/\partial\alpha < 0$ |
| Pitching moment | $M_{cg} = L_wx_{cg} - L_t(l_t - x_{cg})$ |
| Neutral point | $h_n = l_t\,\dfrac{\partial L_t/\partial\alpha}{\partial L_w/\partial\alpha + \partial L_t/\partial\alpha}$ |
| Static margin | $\dfrac{h}{\bar c} = -\dfrac{x_{cg}}{\bar c} + \left(1 - \dfrac{\partial\epsilon}{\partial\alpha}\right)\dfrac{a_t}{a_w}V_H$, $\;V_H = \dfrac{S_tl_t}{S_w\bar c}$ |

## Which condition maximises what
| Goal | Propeller | Jet | Condition |
| :--- | :--- | :--- | :--- |
| Min thrust | | | max $C_L/C_D$, $C_{D,0} = C_{D,i}$ |
| Min power | | | max $C_L^{3/2}/C_D$, $C_{D,0} = \tfrac13 C_{D,i}$ |
| Max endurance | max $C_L^{3/2}/C_D$ | max $C_L/C_D$ | |
| Max range | max $C_L/C_D$ | max $C_L^{1/2}/C_D$, $C_{D,0} = 3C_{D,i}$ | |

## Slips found in the Part II slides
- Jet range worked example: writes $C_L = \sqrt{C_{D,0}/K}$ but uses $\sqrt{C_{D,0}/(3K)} = 0.251$. The 3 is correct. ([[Ex - Jet Best Range at Altitude]])
- Jet range result slide is headed "Breguet Endurance Equations for Propeller Aircraft" and says "maximum endurance depends on $C_L^{1/2}/C_D$"; it is the jet **range** equation. ([[Breguet Range and Endurance - Jet]])
- Propeller range worked example prints 0.81 ($e$) where $\eta_p = 0.85$ belongs; the printed answer uses 0.85. ([[Ex - Propeller Range on Remaining Fuel]])
- Tail lift on the stability slides is written with $S_w$ in its second form; it should be $S_t$. ([[Longitudinal Static Stability]])
- Static margin worked example takes $x_{cg}$ as "negative by default" and drops the minus sign. ([[Ex - Static Margin with Conventional Tail]])
- Density units appear as lb/ft³ on some performance slides; they are slug/ft³.

## Reading
The Part II slides name Anderson, *Introduction to Flight*, and Leishman, *Introduction to Aerospace Flight Vehicles* (free online at eaglepubs.erau.edu). The range and endurance and stability lectures follow Leishman closely. See [[Reading List]].

> [!quote] Source
> [[ENG2037 P2 - Equations of Motion.pdf|Equations of motion slides]] · [[ENG2037 P2 - Thrust and Power.pdf|Thrust and power slides]] · [[ENG2037 P2 - Range and Endurance.pdf|Range and endurance slides]] · [[ENG2037 P2 - Control and Stability.pdf|Control and stability slides]]
