---
tags: [aero2/compressible, aero2/concept, aero2/past-exam]
aliases: [Supercritical aerofoil, Whitcomb aerofoil, Thin aerofoils, Increasing critical Mach number]
lecture: L6
---
# Supercritical Aerofoils and Thin Sections

Part of [[Aerodynamics Part 1]] · two of the answers to [[Drag Divergence]] · the other two are in [[Swept Wings and the Area Rule]]

Tutorial Q48 asks for "two options a designer has when selecting an aerofoil to get closer to Mach 1 without the large transonic drag rise". The answer is the two approaches in this note.

## Option 1: thin aerofoil sections
All things being equal, the **thinner** the section, the **higher** its critical Mach number ([[Critical Mach Number]]). A thinner section disturbs the flow less, so the suction peak is smaller and the surface reaches sonic speed at a higher free-stream Mach number.

This has been known since about 1918. The **Bell X-1**, the first aircraft to exceed Mach 1 in level flight (1947), was designed with it in mind. It had two sets of wings, 10% and 8% thick (NACA 65-110 and 65-108), against a standard of about 15% for the time.

![[Bell X-1.jpg|440]]
*The Bell X-1.*

The use of thin aerofoils on high-speed aircraft is standard practice today.

**The catch:** airliners store fuel in their wings, and a wing must be deep enough to carry its bending loads. So they cannot make the wings very thin. That is what the supercritical aerofoil solves.

## Option 2: the supercritical aerofoil
It is not always practical to make the section thinner (structure, fuel volume). A **supercritical aerofoil** does **not** try to increase $Ma_{cr}$. Instead it tries to **increase the gap** between $Ma_{cr}$ and the drag divergence Mach number.

![[Supercritical Aerofoil Cp.png|500]]
*Supercritical aerofoil shape (top) and upper surface C_p above the critical Mach number: a long, flat region slightly beyond C_p,cr ending in a weak shock.*

### Shape and how it works
- **Relatively flat upper surface.** This is the defining feature.
- Because the top is flat, the flow over it accelerates less sharply. Above $Ma_{cr}$ the supersonic region on top has **lower local Mach numbers** than on a conventional section of the same thickness.
- The supersonic pocket therefore ends in a **weaker shock**, with a smaller pressure jump, less wave drag and less shock-induced separation.
- The section can fly much **closer to Mach 1** before drag divergence.
- **Strong camber near the trailing edge** (the "aft loading" visible underneath) recovers the lift lost by flattening the top.

The name comes from the fact that they are designed to **cruise above the critical Mach number**, i.e. in the "supercritical" regime. The concept is due to Richard Whitcomb at NASA (NASA report 19720066117).

![[Supercritical Drag Rise Comparison.png|440]]
*Drag rise of a conventional NACA 64-series section against a supercritical section of the same thickness: the supercritical drag rise is delayed.*

### Reading the $C_p$ plot (Tutorial Q50)
On the supercritical section above $Ma_{cr}$:
- the upper surface $C_p$ is **flat** over much of the chord and only slightly more negative than $C_{p,cr}$: a large region of **mildly** supersonic flow,
- it ends in a **weak** shock (small pressure jump),
- so wave drag and shock-induced separation are small, and drag divergence is delayed.

### Two design objectives (Tutorial Q51)
A designer can use a supercritical section to:
1. **fly faster** for the same thickness: a higher drag divergence Mach number, or
2. **use a thicker wing** at the same cruise Mach number: more structural depth and fuel volume, lighter structure, or a higher aspect ratio for the same weight.

Most modern airliners take a combination of the two.

## Related
- [[Swept Wings and the Area Rule]] for planform and fuselage solutions
- [[Drag Divergence]]
- [[Aerofoil Geometry and NACA Series]]

> [!quote] Source
> [[ENG2037 L6 - Compressible Flows.pdf#page=31|L6 slides 31–38]] · Anderson, *Introduction to Flight* §5.10 pp. 344–347 (supercritical aerofoils)
