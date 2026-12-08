---
tags: [aero2/hub, aero2/memorise]
aliases: [Formula sheet, Aero formulas, Equations to remember]
---
# Aero Formula Sheet

Part of [[Aero 2 MOC]] · every equation worth memorising, with a link to where it comes from · traps in [[Aero Exam Traps]]

Usual notation. $q_\infty = \tfrac12\rho_\infty V_\infty^2$. Sea level ISA: $\rho_0 = 1.225$ kg/m³, $p_0 = 101{,}325$ Pa, $T_0 = 288.15$ K, $\mu_0 = 1.789\times10^{-5}$ Pa·s. Air: $\gamma = 1.4$, $R = 287$ J/kg K, $c_p = 1005$ J/kg K.

## Part I: aerofoils and coefficients
| | Formula | Note |
| :--- | :--- | :--- |
| Lift, drag, moment (wing) | $L = q_\infty SC_L$, $D = q_\infty SC_D$, $M = q_\infty ScC_M$ | [[Force and Moment Coefficients]] |
| Per unit span (section) | $L' = q_\infty c\,c_l$, $M' = q_\infty c^2c_m$ | |
| Normal/axial to lift/drag | $L = N\cos\alpha - A\sin\alpha$, $D = N\sin\alpha + A\cos\alpha$ | [[Aerodynamic Forces and Moments]] |
| Reynolds, Mach | $Re = \rho Vc/\mu$, $Ma = V/a$ | [[Flow Similarity]] |
| Pressure coefficient | $C_p = \dfrac{p - p_\infty}{q_\infty}$; low speed $C_p = 1 - (V/V_\infty)^2$ | [[Pressure Coefficient]] |
| Compressible $C_p$ | $C_p = \dfrac{2}{\gamma Ma_\infty^2}\left(\dfrac{p}{p_\infty} - 1\right)$ | |
| Lift from pressure | $c_n = \displaystyle\int_0^1(C_{p,l} - C_{p,u})\,d(x/c)$, $c_l \approx c_n$ | [[Lift from Pressure Distribution]] |
| Moment about LE | $c_{m,LE} = -\displaystyle\int_0^1(C_{p,l} - C_{p,u})\frac{x}{c}\,d(x/c)$ | |
| Centre of pressure | $x_{cp} = -M'_{LE}/N' \approx -c_{m,LE}c/c_l$ | [[Aerofoil Centre of Pressure]] |
| Moment transfer | $c_{m,c/4} = c_{m,LE} + c_l/4$ | [[Aerodynamic Centre]] |
| Thin aerofoil lift slope | $a_0 = 2\pi$ per rad $\approx 0.11$ per degree | [[Lift Curve and Aerofoil Data]] |

## Part I: viscous flow
| | Laminar | Turbulent |
| :--- | :--- | :--- |
| Thickness | $\delta = \dfrac{5.0x}{\sqrt{Re_x}}$ | $\delta = \dfrac{0.37x}{Re_x^{1/5}}$ |
| Local skin friction | $c_{f_x} = \dfrac{0.664}{\sqrt{Re_x}}$ | $c_{f_x} = \dfrac{0.0592}{Re_x^{1/5}}$ |
| Average (one side) | $C_f = \dfrac{1.328}{\sqrt{Re_L}}$ | $C_f = \dfrac{0.074}{Re_L^{1/5}}$ |

$D_f = q_\infty SC_f$ per side. Transition at $Re_{cr} \approx 5\times10^5$ (flat plate). Notes: [[Boundary Layers]], [[Skin Friction Drag]].

## Part I: finite wings
| | Formula | Note |
| :--- | :--- | :--- |
| Aspect ratio | $AR = b^2/S$ | [[Wingtip Vortices and Downwash]] |
| Induced drag | $C_{D,i} = \dfrac{C_L^2}{\pi eAR}$; elliptic $e = 1$ | [[Induced Drag]] |
| Minimum induced drag | $D_{i,min} = \dfrac{W^2}{\pi q_\infty b^2}$ | |
| Induced angle (elliptic) | $\alpha_i = \dfrac{C_L}{\pi AR}$ | |
| Finite wing lift slope | $a = \dfrac{a_0}{1 + \dfrac{57.3a_0}{\pi e_1AR}}$ (per degree) | [[Finite Wing Lift Slope]] |
| Drag polar | $C_D = C_{D,0} + kC_L^2$, $k = \dfrac{1}{\pi eAR}$ | [[Drag Polar]] |
| Stall speed | $V_{stall} = \sqrt{\dfrac{2W}{\rho SC_{L,max}}}$ | [[High-Lift Devices]] |

## Part I: compressible flow
| | Formula | Note |
| :--- | :--- | :--- |
| Speed of sound | $a = \sqrt{\gamma RT}$ | [[Speed of Sound and Mach Number]] |
| Mach angle | $\mu = \sin^{-1}(1/Ma)$ | [[Mach Waves and Shock Waves]] |
| Prandtl-Glauert | $C_p = \dfrac{C_{p,0}}{\sqrt{1 - Ma_\infty^2}}$, same for $c_l$ | [[Prandtl-Glauert Correction]] |
| Critical $C_p$ | $C_{p,cr} = \dfrac{2}{\gamma Ma_{cr}^2}\left[\left(\dfrac{2 + (\gamma-1)Ma_{cr}^2}{\gamma+1}\right)^{\gamma/(\gamma-1)} - 1\right]$ | [[Critical Mach Number]] |
| Supersonic flat plate | $c_l = \dfrac{4\alpha}{\sqrt{Ma_\infty^2 - 1}}$, $c_{d,w} = \dfrac{4\alpha^2}{\sqrt{Ma_\infty^2 - 1}}$ | [[Supersonic Aerofoils and Wave Drag]] |
| Dynamic pressure (high speed) | $q_\infty = \tfrac{\gamma}{2}p_\infty Ma_\infty^2$ | |
| Isentropic | $\dfrac{p_0}{p} = \left(1 + \dfrac{\gamma-1}{2}Ma^2\right)^{\gamma/(\gamma-1)}$, $\dfrac{T_0}{T} = 1 + \dfrac{\gamma-1}{2}Ma^2$ | |
| Normal shock (given in exams) | $Ma_2^2 = \dfrac{1 + \frac{\gamma-1}{2}Ma_1^2}{\gamma Ma_1^2 - \frac{\gamma-1}{2}}$ | [[Ex - Normal Shock in Carbon Dioxide (2025 Q13c)]] |

## Part I: helicopters
| | Formula | Note |
| :--- | :--- | :--- |
| Wake velocity | $v_\infty = 2v_i$ | [[Momentum Theory in Hover]] |
| Hover | $F_T = 2\rho Av_h^2$, $v_h = \sqrt{\dfrac{F_T}{2\rho A}}$ | |
| Ideal hover power | $P = F_Tv_h = \dfrac{F_T^{3/2}}{\sqrt{2\rho A}}$ | |
| Disk and power loading | $DL = F_T/A$, $PL = F_T/P$; ideal $PL = 1/v_h$ | [[Disk Loading Power Loading and Ground Effect]] |
| Climb | $v_h^2 = (v_c + v_i)v_i$; $\dfrac{v_i}{v_h} = -\dfrac{v_c}{2v_h} + \sqrt{\left(\dfrac{v_c}{2v_h}\right)^2 + 1}$ | [[Momentum Theory in Climb]] |
| Climb power | $P = F_T(v_c + v_i)$ | |
| Advance ratio | $\mu = \dfrac{V_\infty\cos\alpha}{\Omega R}$ | [[Retreating Blade Stall and Forward Flight]] |
| Coefficients (Seddon) | $C_T = \dfrac{T}{\frac12\rho V_T^2A}$, $\lambda_i = \tfrac12\sqrt{C_T}$, $C_{P_i} = \tfrac12C_T^{3/2}$ | [[Rotor Coefficients and Figure of Merit]] |
| Figure of merit | $M = \dfrac{C_T^{3/2}}{k_iC_T^{3/2} + \sigma C_{D0}/2}$, $\sigma = \dfrac{Nc}{\pi R}$ | |
| Blade element thrust | $C_T = \sigma a\left(\dfrac{\theta_{0.75}}{3} - \dfrac{\lambda}{2}\right)$ | [[Blade Element Theory]] |

## Part II: equations of motion
| | Formula | Note |
| :--- | :--- | :--- |
| Steady level | $T = D$, $L = W$ | [[Level Flight and Climb]] |
| Climb | $T\cos\epsilon - D - W\sin\gamma = 0$, $L + T\sin\epsilon - W\cos\gamma = 0$, $V_c = V_\infty\sin\gamma$ | |
| Load factor | $n = L/W$ | [[Turns Pull-ups and Load Factor]] |
| Level turn | $L = W/\cos\phi$, $R = \dfrac{V_\infty^2}{g\tan\phi}$ | |
| Pull-up | $L = W\left(1 + \dfrac{V_\infty^2}{gR}\right)$ | [[V-n Diagram]] |

## Part II: performance
| | Formula | Note |
| :--- | :--- | :--- |
| Thrust required | $T_R = \dfrac{W}{L/D}$; minimum at $C_{D,0} = C_{D,i}$ | [[Thrust Required]] |
| Power required | $P_R = T_RV_\infty \propto \dfrac{1}{C_L^{3/2}/C_D}$; minimum at $C_{D,0} = \tfrac13C_{D,i}$ | [[Power Required]] |
| Equivalent airspeed | $V_{EAS} = V_{TAS}\sqrt{\rho/\rho_0}$; $V_{stall,EAS} = \sqrt{\dfrac{2W}{\rho_0SC_{L,max}}}$ | [[Flight Envelope and Stall Speed]] |
| Ground effect | $\phi = \dfrac{(16h/b)^2}{1 + (16h/b)^2}$ | [[Takeoff and Landing]] |
| Ground roll | $F = T - \mu_r(W - L) - D$ | |
| Fuel flow | prop $\dot W_f = \dfrac{c_bDV_\infty}{\eta_p}$; jet $\dot W_f = c_tD$ | [[Specific Fuel Consumption]] |
| Prop range | $R = \dfrac{\eta_p}{c_b}\dfrac{C_L}{C_D}\ln\dfrac{W_0}{W_1}$ | [[Breguet Range and Endurance - Propeller]] |
| Prop endurance | $E = \dfrac{\eta_p}{c_b}\dfrac{C_L^{3/2}}{C_D}\sqrt{2\rho_\infty S}\left(\dfrac{1}{\sqrt{W_1}} - \dfrac{1}{\sqrt{W_0}}\right)$ | |
| Jet endurance | $E = \dfrac{1}{c_t}\dfrac{C_L}{C_D}\ln\dfrac{W_0}{W_1}$ | [[Breguet Range and Endurance - Jet]] |
| Jet range | $R = \dfrac{2}{c_t}\sqrt{\dfrac{2}{\rho_\infty S}}\dfrac{C_L^{1/2}}{C_D}\left(\sqrt{W_0} - \sqrt{W_1}\right)$ | |
| Best-speed lift coefficients | max $L/D$: $C_L = \sqrt{C_{D,0}/k}$; max $C_L^{3/2}/C_D$: $\sqrt{3C_{D,0}/k}$; max $C_L^{1/2}/C_D$: $\sqrt{C_{D,0}/3k}$ | [[Fuel Flow Curves and Best Speeds]] |
| Best speeds | $V = \sqrt{\dfrac{2W}{\rho_\infty SC_L}}$ at the $C_L$ above; $V_R/V_E = 3^{1/4}$ for prop and jet | |

## Part II: stability
| | Formula | Note |
| :--- | :--- | :--- |
| Static stability conditions | $C_{M,0} > 0$ and $\dfrac{\partial C_{M,cg}}{\partial\alpha} < 0$ | [[Longitudinal Static Stability]] |
| Moment about CG | $M_{CoG} = L_wx_{cg} - L_t(l_t - x_{cg})$ | [[Neutral Point and Static Margin]] |
| Neutral point | $h_n = \dfrac{\partial L_t/\partial\alpha}{\partial L_w/\partial\alpha + \partial L_t/\partial\alpha}\,l_t$ | |
| Static margin | $h = h_n - x_{cg}$; $\dfrac{h}{\bar c} = -\dfrac{x_{cg}}{\bar c} + \left(1 - \dfrac{\partial\epsilon}{\partial\alpha}\right)\dfrac{a_t}{a_w}V_H$ | |
| Tail volume coefficient | $V_H = \dfrac{S_tl_t}{S_w\bar c}$ | |
