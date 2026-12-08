---
tags: [aero2/aerofoils, aero2/concept, aero2/memorise]
aliases: [Aerofoil nomenclature, NACA 4-digit, NACA 6-digit, Airfoil geometry, Camber line, Chord line]
lecture: L2
---
# Aerofoil Geometry and NACA Series

Part of [[Aerodynamics Part 1]] · first topic of Lecture 2 · feeds into [[Aerodynamic Forces and Moments]] and [[Lift Curve and Aerofoil Data]]

## What an aerofoil is
Take a wing and slice it with a plane perpendicular to the span. The cross-sectional shape you get is the **aerofoil** (American spelling: airfoil). Everything in the first half of the course is about how this 2D shape turns a moving stream of air into a force, and then (in [[Wingtip Vortices and Downwash|finite wings]]) how the 3D wing differs from the 2D section.

![[Wing Section Defines Aerofoil.png|520]]
*The aerofoil is the section cut by a plane perpendicular to the wing span.*

Aerofoils are not just for wings. The same shapes are used for propeller blades, helicopter rotor blades (see [[Rotor Basics and Torque]]), compressor and turbine blades, hydrofoils and wind turbine blades. The physics in this course applies to all of them.

## Nomenclature
These definitions come up every year as a short "define with a diagram" question (2023 Q12c, 2024 Q12c), so learn them with the sketch.

![[Aerofoil Nomenclature.png|620]]
*Standard aerofoil nomenclature (Anderson, Introduction to Flight, Fig. 5.2).*

| Term | Definition |
| :--- | :--- |
| Leading edge (LE) | The most forward point of the aerofoil |
| Trailing edge (TE) | The most rearward point of the aerofoil |
| Mean camber line | The locus of points exactly halfway between the upper and lower surfaces, measured perpendicular to the camber line itself |
| Chord line | The straight line joining the leading edge and the trailing edge |
| Chord, $c$ | The length of the chord line, i.e. the distance from LE to TE |
| Camber | The maximum distance between the mean camber line and the chord line, measured perpendicular to the chord line |
| Thickness | The distance between upper and lower surfaces, measured perpendicular to the chord line; quoted as the maximum value |

A **symmetric** aerofoil has zero camber: the mean camber line and the chord line lie on top of each other. A **cambered** aerofoil has a mean camber line that curves above the chord line (positive camber). This one geometric difference controls whether the aerofoil produces lift at zero angle of attack, see [[Lift Curve and Aerofoil Data]].

Thickness and camber are always quoted as **fractions of the chord**, e.g. "12% thick" means $t_{max} = 0.12c$. This is what makes the NACA numbering work.

## NACA 4-digit series
In the 1930s NACA (the forerunner of NASA) designed and tested a large family of aerofoils and gave them a logical numbering system. The first was the 4-digit series, NACA $MPXX$:

| Digit | Meaning | Units |
| :--- | :--- | :--- |
| 1st, $M$ | Maximum camber | hundredths of chord |
| 2nd, $P$ | Position of maximum camber from the LE | tenths of chord |
| Last two, $XX$ | Maximum thickness | hundredths of chord |

**NACA 2412**: maximum camber $0.02c$ located $0.4c$ from the leading edge, maximum thickness $0.12c$.

![[NACA 2412 Profile.png|560]]
*NACA 2412: upper and lower surfaces, mean camber line and chord line plotted against x/c.*

**NACA 0012**: zero camber (first two digits zero), so it is symmetric, and 12% thick. The camber line and chord line coincide.

![[NACA 0012 Profile.png|560]]
*NACA 0012: symmetric, so the camber line sits on the chord line.*

> [!tip] Reading a NACA number quickly
> If the first two digits are `00`, the section is symmetric. That tells you immediately that $\alpha_{L=0} = 0$ and $c_{m,c/4} \approx 0$, see [[Aerodynamic Centre]].

The 4-digit sections were tested in the NACA Variable Density Tunnel (NACA Report 460 describes the series, NACA Report 416 the tunnel). Because that tunnel had a circular cross-section, the models were really finite wings, and lifting-line theory was used to correct the data back to aerofoil values. That correction is exactly the reverse of the calculation in [[Finite Wing Lift Slope]] and is set as Tutorial Q24 ([[Ex - Aerofoil Lift Slope from Finite Wing Test]]).

## NACA 6-digit series
For the 6-series, more accuracy was wanted, so a new facility was built: the Langley Two-Dimensional Low-Turbulence Tunnel. The models spanned the full width of the test section wall to wall, so the flow saw a wing with no tips, an "infinite wing", which reproduces true 2D aerofoil behaviour (NACA TN 1283).

![[Langley Low Turbulence Tunnel.png|520]]
*The Langley two-dimensional low-turbulence tunnel used to test the 6-series sections.*

The 6-series are **laminar flow aerofoils**, developed during WW2. They are shaped to keep the pressure falling over a longer part of the chord so the boundary layer stays laminar for longer, which reduces skin friction drag (see [[Laminar and Turbulent Boundary Layers]]).

Example, **NACA 65-218**:

| Digit | Meaning | Value here |
| :--- | :--- | :--- |
| `6` | Series identifier | 6-series |
| `5` | Position of minimum pressure, tenths of chord from LE, at zero lift for the basic symmetric thickness distribution | $0.5c$ |
| `2` | Design lift coefficient, in tenths | $c_{l,design} = 0.2$ |
| `18` | Maximum thickness, hundredths of chord | 18% |

![[NACA 65-218 Profile.png|560]]
*NACA 65-218 profile.*

The tutorial data sheets use 6-series sections such as the 64-210 and 65-210 (Tutorial Q23, Q38). The tell-tale feature of their drag data is the **drag bucket**: a low-drag region over a small range of $c_l$ where the boundary layer stays laminar.

## Why section shape changes along a span
Tutorial Q53 asks why a designer might vary the section along the span (the Spitfire used 13% at the root and 7% at the tip):
1. **Structure and volume.** A thick root gives depth for the spar and space for fuel and undercarriage, where bending moments are largest.
2. **Aerodynamics at the tip.** A thinner tip section has a higher [[Critical Mach Number]] and can be chosen to stall later than the root, so the ailerons keep working as the wing approaches the stall (root-first stall).

## Related
- [[Aerodynamic Forces and Moments]] for what the shape does to the flow
- [[Lift Curve and Aerofoil Data]] for how camber and thickness show up in $c_l$, $c_d$, $c_m$ data
- [[Supercritical Aerofoils and Thin Sections]] for transonic section design

> [!quote] Source
> [[ENG2037 L2 - Aerofoils.pdf#page=4|L2 slides 4–20]] · Anderson, *Introduction to Flight* §5.2 pp. 290–294, §5.20 (history of NACA aerofoils) · Abbott and von Doenhoff, *Theory of Wing Sections* (see [[Reading List]])
