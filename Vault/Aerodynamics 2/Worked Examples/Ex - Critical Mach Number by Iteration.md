---
tags: [aero2/compressible, aero2/example, aero2/method]
answer: "Cp0 = -0.90: Mcr = 0.62; -0.65: 0.68; -0.43: 0.74"
source-problem: Tutorial Q15, Q16
---
# Ex - Critical Mach Number by Iteration

Uses [[Critical Mach Number]] · [[Prandtl-Glauert Correction]]

> [!question] Tutorial Q15 and Q16
> At low speed the minimum pressure coefficient on the upper surface of an aerofoil is $-0.90$ (Q15), and at a smaller angle of attack $-0.65$ (Q16). Find the critical Mach number in each case.

## Plan
The critical Mach number is the free-stream Mach number at which the flow at the minimum-pressure point first reaches $Ma = 1$. Two curves must meet:

**1. The actual $C_p$ at the minimum-pressure point**, scaled up with Mach number by Prandtl-Glauert:
$$C_p = \frac{C_{p,0}}{\sqrt{1 - Ma_\infty^2}}$$

**2. The $C_p$ that corresponds to sonic flow** at that point (from isentropic flow, $\gamma = 1.4$):
$$C_{p,cr} = \frac{2}{\gamma Ma_\infty^2}\left[\left(\frac{2 + (\gamma-1)Ma_\infty^2}{\gamma+1}\right)^{\gamma/(\gamma-1)} - 1\right]$$

Find $Ma_\infty$ where they are equal. There is no closed-form solution, so either plot both and read the intersection, or iterate.

![[Critical Mach Graphical Solution.png|560]]
*The graphical method: each Prandtl-Glauert curve meets the sonic curve at that aerofoil's critical Mach number.*

## Iteration for $C_{p,0} = -0.90$
Tabulate both sides:

| $Ma_\infty$ | P-G $C_p$ | $C_{p,cr}$ | |
| :--- | :--- | :--- | :--- |
| 0.60 | $-1.125$ | $-1.294$ | P-G less negative: not yet sonic |
| 0.65 | $-1.184$ | $-1.009$ | P-G more negative: already supersonic |
| 0.62 | $-1.148$ | $-1.166$ | nearly equal |
| 0.624 | $-1.151$ | $-1.151$ | equal |

So $Ma_{cr} = 0.62$.

A quick way to bracket it: below $Ma_{cr}$ the local flow is subsonic, so the actual $C_p$ is **less negative** than $C_{p,cr}$; above it, more negative. Halve the interval each time.

## $C_{p,0} = -0.65$
The same process gives $Ma_{cr} = 0.676$, about **0.68**. With $C_{p,cr} = -0.88$ there.

## A thinner or less loaded section: $C_{p,0} = -0.43$
$Ma_{cr} = 0.737$. This is Anderson's Example 5.20 (NACA 0012 at zero angle), and wind tunnel data put the real value at about 0.73 ([[Critical Mach Number#How good is the estimate?]]).

## Answers
| $C_{p,0}$ | $Ma_{cr}$ |
| :--- | :--- |
| $-0.90$ | 0.62 |
| $-0.65$ | 0.68 |
| $-0.43$ | 0.74 |

## What it shows
The **smaller the suction peak** at low speed, the **higher the critical Mach number**. Lower angle of attack, thinner sections and flatter pressure distributions all raise $Ma_{cr}$. That is the whole logic behind thin sections and supercritical aerofoils for transonic aircraft ([[Supercritical Aerofoils and Thin Sections]]).

## Traps
- Prandtl-Glauert makes $C_p$ **more negative** with Mach number: divide by $\sqrt{1 - Ma^2}$, don't multiply.
- The $C_{p,cr}$ formula uses the **free-stream** Mach number; $Ma = 1$ is the local value at the point.
- Calculator: $\gamma/(\gamma-1) = 3.5$ for air.
