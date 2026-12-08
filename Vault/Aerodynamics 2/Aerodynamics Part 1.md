---
tags: [aero2/hub]
aliases: [Part 1, Part I, Aerodynamics Part I, Dr White's part]
---
# Aerodynamics Part 1

Part of [[Aero 2 MOC]] · Dr Craig White, lectures L1 to L7 · followed by [[Flight Mechanics Part 2]]

Part I builds aerodynamics from the aerofoil outwards: the 2D section, then what viscosity does to it, then the 3D wing, then what happens as speed approaches and passes Mach 1, and finally the rotor as a rotating wing.

```mermaid
flowchart LR
  A[Aerofoils and lift] --> B[Viscous flow and drag]
  B --> C[Finite wings]
  A --> D[Compressible flow]
  C --> D
  A --> E[Helicopters]
  C --> E
  C --> P2[Part 2: performance]
```

## 1. Aerofoils and lift (L2, L3)
Geometry, forces and how to describe them without units.

```mermaid
flowchart LR
  G[Geometry and NACA series] --> F[Forces and moments]
  F --> CO[Coefficients]
  CO --> S[Flow similarity]
  CO --> LC[Lift curve and data]
  CP[Pressure coefficient] --> LP[Lift from pressure]
  LP --> XCP[Centre of pressure]
  XCP --> AC[Aerodynamic centre]
```

1. [[Aerofoil Geometry and NACA Series]]
2. [[Aerodynamic Forces and Moments]]
3. [[Force and Moment Coefficients]]
4. [[Flow Similarity]]
5. [[Lift Curve and Aerofoil Data]]
6. [[Pressure Coefficient]]
7. [[Lift from Pressure Distribution]]
8. [[Aerofoil Centre of Pressure]]
9. [[Aerodynamic Centre]]
10. [[How Lift Is Produced]]
11. [[Pressure Distribution Lab]] (10% of the course)

## 2. Viscous flow and drag (L4)
Where drag comes from, and why aerofoils stall.

```mermaid
flowchart LR
  BL[Boundary layers] --> LT[Laminar vs turbulent]
  LT --> SF[Skin friction drag]
  BL --> SEP[Flow separation]
  SEP --> ST[Aerofoil stall]
  SF --> DB[Drag breakdown]
  SEP --> DB
  SEP --> CS[Cylinders and spheres]
```

1. [[Boundary Layers]]
2. [[Laminar and Turbulent Boundary Layers]]
3. [[Skin Friction Drag]]
4. [[Flow Separation]]
5. [[Aerofoil Stall]]
6. [[Drag Breakdown]]
7. [[Cylinders and Spheres]] (from Anderson §5.18)

## 3. Finite wings and high lift (L5)
The tips change everything: downwash, induced drag, a lower lift slope.

```mermaid
flowchart LR
  V[Wingtip vortices and downwash] --> ID[Induced drag]
  V --> LS[Finite wing lift slope]
  ID --> DP[Drag polar]
  LS --> HL[High-lift devices]
```

1. [[Wingtip Vortices and Downwash]]
2. [[Induced Drag]]
3. [[Finite Wing Lift Slope]]
4. [[Drag Polar]]
5. [[High-Lift Devices]]

## 4. Compressible flow (L6)
From Prandtl-Glauert up to Mach 1 and beyond.

```mermaid
flowchart LR
  M[Speed of sound and Mach] --> PG[Prandtl-Glauert]
  PG --> MCR[Critical Mach number]
  MCR --> DD[Drag divergence]
  M --> SW[Mach waves and shocks]
  SW --> WD[Supersonic aerofoils, wave drag]
  DD --> SC[Supercritical and thin sections]
  DD --> SWEEP[Sweep and area rule]
```

1. [[Speed of Sound and Mach Number]]
2. [[Prandtl-Glauert Correction]]
3. [[Critical Mach Number]]
4. [[Drag Divergence]]
5. [[Mach Waves and Shock Waves]]
6. [[Supersonic Aerofoils and Wave Drag]]
7. [[Supercritical Aerofoils and Thin Sections]]
8. [[Swept Wings and the Area Rule]]

## 5. Helicopters (L7)
The rotor as a rotating wing, analysed first as a disk.

```mermaid
flowchart LR
  RB[Rotor basics and torque] --> MH[Momentum theory: hover]
  MH --> MC[Climb]
  MC --> VD[Descent, vortex ring, autorotation]
  MH --> DL[Disk loading, ground effect]
  MH --> RC[Coefficients, figure of merit]
  RC --> BET[Blade element theory]
  RB --> FF[Forward flight, retreating blade stall]
```

1. [[Rotor Basics and Torque]]
2. [[Momentum Theory in Hover]]
3. [[Momentum Theory in Climb]]
4. [[Disk Loading Power Loading and Ground Effect]]
5. [[Retreating Blade Stall and Forward Flight]]

From Seddon and Newman, beyond the lectures:
6. [[Rotor Coefficients and Figure of Merit]]
7. [[Blade Element Theory]]
8. [[Vertical Descent Vortex Ring and Autorotation]]

## Worked examples
All Part I examples are listed by topic in [[Aero Worked Examples Index]].

## Revision
- [[Aero Formula Sheet]]
- [[Aero Exam Traps]]
- [[Past Papers]]
- [[Reading List]]

> [!quote] Source
> [[ENG2037 L1 - Introduction.pdf|L1]] · [[ENG2037 L2 - Aerofoils.pdf|L2]] · [[ENG2037 L3 - Aerodynamic Principles.pdf|L3]] · [[ENG2037 L4 - Viscosity and Stall.pdf|L4]] · [[ENG2037 L5 - Finite Wings and High Lift.pdf|L5]] · [[ENG2037 L6 - Compressible Flows.pdf|L6]] · [[ENG2037 L7 - Helicopters.pdf|L7]]
