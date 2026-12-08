---
tags: [aero2/hub, aero2/memorise]
aliases: [Exam traps, Common mistakes, Aero traps]
---
# Aero Exam Traps

Part of [[Aero 2 MOC]] · the mistakes that cost marks, collected from the notes, tutorials and past papers · see also [[Aero Formula Sheet]]

## Units and conversions
- **km/h to m/s: divide by 3.6.** The Mach cone question ([[Ex - Mach Number and Mach Cone (Rafale)]]) gives speed in km/h every year.
- **mph to m/s**: the 2024 paper gives the conversion as 0.45; use the number the paper gives.
- **Absolute temperature** in $a = \sqrt{\gamma RT}$, $\rho = p/RT$ and similarity ratios. −50 °C is 223.15 K.
- **Angles in radians** in thin aerofoil and supersonic formulas: $2\pi\alpha$, $4\alpha/\sqrt{Ma^2-1}$, $4\alpha^2/\sqrt{Ma^2-1}$ (Tutorial Q54). Lift slopes per degree need the 57.3 in $a = a_0/(1 + 57.3a_0/\pi eAR)$.
- **Diameter vs radius** for rotors: $A = \pi D^2/4$ ([[Ex - Alouette Hover (2025 Q13e)]]).
- **$g$**: use what the paper says (2023 Q12a uses $g = 10$).
- **Imperial**: slug, ft, lb; SFC per **hour** but calculations per second.

## Aerofoils and coefficients
- **Section vs wing coefficients.** Lower case $c_l$, $c_d$, $c_m$ for 2D (per unit span, reference area $c \times 1$); capitals for the 3D wing.
- **The moment needs $c^2$**: $M' = q_\infty c^2c_m$ ([[Ex - Infinite Wing Lift Drag and Moment]]).
- **Read $c_d$ at the lift coefficient**, not at the angle. The drag polar's x-axis is $c_l$.
- **Measure angles from zero lift** when finding a lift slope: a cambered aerofoil has lift at $\alpha = 0$ ([[Ex - Aerofoil Lift Slope from Finite Wing Test]]).
- **Drag is not the axial force.** $C_D = C_N\sin\alpha + C_A\cos\alpha$; the $C_N\sin\alpha$ term dominates ([[Ex - Normal and Axial to Lift and Drag]]).
- **Centre of pressure vs aerodynamic centre.** The centre of pressure moves with angle of attack (and is undefined at zero lift); the aerodynamic centre is fixed, near $c/4$, where $c_m$ doesn't change with $\alpha$. For a symmetric aerofoil they coincide.
- **$C_p$ near $p_\infty$**: a small difference of big numbers. State the $p_\infty$ you used ([[Ex - Pressure Coefficient Calculations]]).
- **$C_p = 1 - (V/V_\infty)^2$ only at low speed.** At high speed use the energy equation and the compressible $C_p$.
- **The $C_p$ axis is plotted upside down**: negative up.

## Similarity
- **Check both $Ma$ and $Re$.** Matching one is not similarity ([[Ex - Wind Tunnel Similarity (2023 Q12b and 2024 Q12a)]]).
- **Keep the temperature dependence of $\mu$** (the paper says $\mu \propto \sqrt T$) and of $\rho$ (through $p/RT$).
- **Model lift isn't full-scale lift divided by scale²** when tunnel pressure differs ([[Ex - Cryogenic Tunnel Similarity (2025 Q12c)]]).

## Viscous flow
- **Both surfaces.** Skin friction on a plate or wing is twice the one-side value ([[Ex - Skin Friction on A-10 Wing]]).
- **Local vs average** skin friction: $c_{f_x}$ uses $Re_x$; $C_f$ uses $Re_L$ and is twice the local value at the trailing edge.
- **Laminar $\delta$ constant**: 5.0 or 5.2 (books differ). Say which.
- **Transition**: the course method is turbulent over the whole length, minus turbulent over the laminar part, plus laminar over the laminar part. Use the critical Reynolds number the question gives.
- **Turbulent boundary layers have more skin friction but less form drag**: they resist separation (2024 Q11b). The golf ball dimples.

## Finite wings
- **$e$ and $e_1$ are different factors**, though tutorials often set them equal.
- **Induced drag is largest at low speed**: $D_i \propto 1/V^2$ at fixed weight ([[Ex - Induced Drag of Cessna Cardinal]]).
- **Minimum induced drag means elliptic loading, $e = 1$**, and then $D_i = W^2/(\pi q b^2)$: span, not aspect ratio by itself ([[Ex - Minimum Induced Drag (2023 Q12a)]]).
- **Fixed $\alpha$ vs fixed $C_L$.** When aspect ratio changes at the same angle, $C_L$ changes too ([[Ex - Aspect Ratio and Lift to Drag]]).

## Compressible flow
- **Prandtl-Glauert divides** by $\sqrt{1 - Ma^2}$: $C_p$ and $c_l$ get **bigger** in magnitude. It fails near and above $Ma_{cr}$.
- **Critical Mach needs an iteration or graph**; there is no closed form ([[Ex - Critical Mach Number by Iteration]]).
- **Critical Mach is not drag divergence.** $Ma_{cr}$: first sonic point. $Ma_{dd}$: where drag rises sharply, a little higher.
- **Mach angle from the flight direction**, half-angle of the cone.
- **Normal shock tables**: "nearest value" and "interpolate" are different instructions ([[Ex - Normal Shock in Carbon Dioxide (2025 Q13c)]]). Use the table for the **right $\gamma$**.
- **After a normal shock the flow is always subsonic.**

## Helicopters
- **$v_\infty = 2v_i$**: half the velocity is gained above the disk, half below.
- **Bernoulli can't be applied through the disk**, only above and below it separately.
- **Total pressure jumps at the disk**; static pressure jumps too, velocity doesn't.
- **Power loading is N/W**, and ideal power loading is $1/v_h$.
- **$C_T$ has two definitions** (with and without $\tfrac12$): check the source ([[Rotor Coefficients and Figure of Merit]]).
- **Climb lowers the induced velocity**, so climb power is less than hover power plus $F_Tv_c$.

## Part II
Slide slips found while writing the Part II notes. Each is explained in the linked note.
- **Jet best-range $C_L$**: the worked example writes $C_L = \sqrt{C_{D,0}/K}$ but uses $0.251 = \sqrt{C_{D,0}/3K}$. The 3 is correct for maximum $C_L^{1/2}/C_D$ ([[Ex - Jet Best Range at Altitude]]).
- **Jet range slide title**: it is headed "Breguet Endurance Equations for Propeller Aircraft" and says "maximum endurance depends on $C_L^{1/2}/C_D$". It is the **jet range** equation ([[Breguet Range and Endurance - Jet]]).
- **Propeller range example** prints 0.81 (the span efficiency) where $\eta_p = 0.85$ belongs; the printed answer uses 0.85 ([[Ex - Propeller Range on Remaining Fuel]]).
- **Tail lift** in the stability slides: the second form uses $S_w$ where it should be $S_t$ ([[Longitudinal Static Stability]]).
- **Static margin example** takes $x_{cg}$ "negative by default" and drops the minus sign ([[Ex - Static Margin with Conventional Tail]], [[Neutral Point and Static Margin]]).
- **Density units**: some performance slides give density in lb/ft³ where slug/ft³ is meant.

General Part II traps:
- **Minimum power is at $C_{D,0} = \tfrac13C_{D,i}$**, minimum thrust (max $L/D$) at $C_{D,0} = C_{D,i}$. The lecture slides have this right ([[Power Required]]).
- **Which ratio for which aircraft**: prop endurance $C_L^{3/2}/C_D$, prop range $C_L/C_D$, jet endurance $C_L/C_D$, jet range $C_L^{1/2}/C_D$. Best range speed is $3^{1/4} = 1.32$ times best endurance speed for both.
- **SFC per hour**, calculations per second ([[Specific Fuel Consumption]]).
- **The tangent for best range starts at the origin** ([[Fuel Flow Curves and Best Speeds]]).
- **Stall speed in EAS doesn't change with altitude**; in TAS it does ([[Flight Envelope and Stall Speed]]).
- Hub: [[Flight Mechanics Part 2]].

## Exam technique
- The current exam: **1 hour, 2 compulsory questions, 90%**. The 2022 to 2025 papers are from the older "Introduction to Aerodynamics 2" format (3 long questions plus a quiz), so treat them as practice questions, not a template ([[Past Papers]]).
- Show intermediate steps. Most marks are for method.
- Descriptive questions ("with the aid of a diagram...") reward a labelled sketch plus 3 or 4 precise points.
