---
tags: [aero2/hub]
aliases: [ENG2037, Aerodynamics 2, Aero 2, Aero MOC]
course: ENG2037 Aerodynamics 2
---
# Aero 2 MOC

ENG2037 Aerodynamics 2 · University of Glasgow, James Watt School of Engineering · Level 2, 10 credits

## The course
| | |
| :--- | :--- |
| Part I | Dr Craig White: aerofoils, viscous flow and drag, finite wings, compressible flow, helicopters. Hub: [[Aerodynamics Part 1]] |
| Part II | Dr Tao Zhang: equations of motion, flight performance, control and stability. Hub: [[Flight Mechanics Part 2]] |
| Teaching | 20 lectures and one wind tunnel lab |
| Assessment | 1-hour exam, **2 compulsory questions, 90%** (sat alongside another module's paper as one 2-hour sitting) · lab report **10%** ([[Pressure Distribution Lab]]) |
| Study time | 100 hours in total |

## Start here
- **Learning it**: work through [[Aerodynamics Part 1]] then [[Flight Mechanics Part 2]] in order. Each hub has a map of how its notes connect.
- **Practising**: [[Aero Worked Examples Index]] (every example with its answer) and [[Past Papers]] (by year and topic).
- **Revising**: [[Aero Formula Sheet]] and [[Aero Exam Traps]].
- **Reading**: [[Reading List]], with chapter pointers for each note and summaries of the book chapters supplied.

```mermaid
flowchart LR
  subgraph P1[Part I: aerodynamics]
    A[Aerofoils and lift] --> B[Viscous flow and drag]
    B --> C[Finite wings]
    C --> D[Compressible flow]
    C --> E[Helicopters]
  end
  subgraph P2[Part II: flight mechanics]
    F[Equations of motion] --> G[Flight performance]
    F --> H[Stability and control]
  end
  C -->|drag polar| G
```

## The core equations
The ten relations most of the course hangs on. Everything else is on the [[Aero Formula Sheet]].

| | |
| :--- | :--- |
| Coefficients | $L = \tfrac12\rho V^2SC_L$, $D = \tfrac12\rho V^2SC_D$ |
| Pressure coefficient | $C_p = \dfrac{p - p_\infty}{\tfrac12\rho V_\infty^2}$ |
| Lift from pressure | $c_l \approx \displaystyle\int_0^1(C_{p,l} - C_{p,u})\,d(x/c)$ |
| Drag polar | $C_D = C_{D,0} + \dfrac{C_L^2}{\pi eAR}$ |
| Finite wing lift slope | $a = \dfrac{a_0}{1 + 57.3a_0/(\pi e_1AR)}$ |
| Prandtl-Glauert | $C_p = C_{p,0}/\sqrt{1 - Ma_\infty^2}$ |
| Rotor in hover | $v_h = \sqrt{F_T/2\rho A}$, $P = F_Tv_h$ |
| Level flight and turns | $L = W$, $T = D$; $n = L/W = 1/\cos\phi$ |
| Breguet (jet range) | $R = \dfrac{2}{c_t}\sqrt{\dfrac{2}{\rho S}}\dfrac{C_L^{1/2}}{C_D}(\sqrt{W_0} - \sqrt{W_1})$ |
| Static margin | $h/\bar c = -x_{cg}/\bar c + (1 - \partial\epsilon/\partial\alpha)(a_t/a_w)V_H$ |

## Tags
Every note has one topic tag and one or more type tags, so the graph view and search can filter by either.

| Topic tags | Type tags |
| :--- | :--- |
| `aero2/aerofoils` · `aero2/viscous` · `aero2/finite-wings` · `aero2/compressible` · `aero2/helicopters` · `aero2/eom` · `aero2/performance` · `aero2/stability` | `aero2/concept` · `aero2/derivation` · `aero2/memorise` · `aero2/bookwork` · `aero2/method` · `aero2/example` · `aero2/past-exam` · `aero2/hub` |

Useful searches: `tag:#aero2/memorise` for everything to learn by heart, `tag:#aero2/past-exam` for past-paper material, `tag:#aero2/bookwork` for describe-and-explain answers.

For the graph view, add colour groups for `tag:#aero2/aerofoils`, `tag:#aero2/viscous`, and so on, and filter with `path:"Aerodynamics 2"` to hide the fluids notes.

## Links to the fluids notes
Part I leans on the fluids course for [[Bernoulli Equation]], [[Bernoulli Limitations]], [[Ideal vs Real Fluids]] and [[Laminar vs Turbulent Flow]].

## Sources
All lecture slides, tutorials, worked examples, past papers, the aerofoil data, the reading list and the lab report guide are in the Sources folder, and the notes link to the slide pages they come from.
