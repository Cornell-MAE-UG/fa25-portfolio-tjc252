---
layout: project
title: MAE 3270 Torque Wrench Design
description: Designed and optimized a 3/8 in drive torque wrench using material selection, hand calculations and FEA
image: /assets/images/wrench_final_cad.png
permalink: /projects/2026-Torque-Wrench/
---

<div style="background-color:#f7f8fa; border-left:4px solid #3a3f58; padding:14px 18px; border-radius:4px; margin:1.5em 0; font-size:0.97em; line-height:1.7;">For my MAE 3270 final project, I designed a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. I selected the material in Granta, sized the handle with a MATLAB optimization script, modeled it in SOLIDWORKS and verified it with FEA in ANSYS. [Worked with: name(s), or individual work.]</div>

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_cad.png" alt="Final torque wrench CAD" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Final torque wrench design</em></p></div>

---

## Design Requirements

The goal was to maximize handle deflection at rated torque, which sets the sensitivity of the wrench, while meeting the following requirements:

| Requirement | Target |
|---|---|
| Load-point deflection at 600 in-lbf | ≥ 1.0 in |
| Static safety factor (yield) | ≥ 2 |
| Crack growth safety factor (0.04 in crack) | ≥ 2 |
| Fatigue safety factor (±600 in-lbf, 10⁵ cycles) | ≥ 1.5 |

I also considered cost, machinability, weight, recyclability and corrosion resistance. [One or two sentences on your overall approach.]

Combining the cantilever deflection and bending stress equations eliminates the thickness and gives:

$$\delta=\frac{2}{3}\,\frac{\sigma_{allow}}{E}\,\frac{L^{2}}{h}$$

so I selected the material with the highest $\sigma_{allow}/E$ and then sized the geometry to use it.

---

## Baseline Design

### Hand Calculations

[Short description: M42 steel baseline, L = 16 in, h = 0.45 in, b = 0.5 in, handle modeled as a cantilever clamped at the drive.]

$$\delta=\frac{PL^{3}}{3EI} \qquad \sigma=\frac{Mc}{I} \qquad I=\frac{bh^{3}}{12}$$

| Result | Hand calculation |
|---|---|
| Max normal stress | 35.56 ksi |
| Load-point deflection | 0.421 in |

### FEM Results

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_baseline_stress.png" alt="Baseline normal stress contour" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Baseline normal stress</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_baseline_deformation.png" alt="Baseline deformation" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Baseline deformation</em></figcaption></figure></div>

| Result | Hand calculation | FEM | Difference |
|---|---|---|---|
| Max normal stress | 35.56 ksi | [ ] | [ ] |
| Load-point deflection | 0.421 in | [ ] | [ ] |

### Hand Calculation vs. FEM

**How do the FEM and hand calculated maximum normal stresses compare?**
[Your answer]

**How do the FEM and hand calculated displacements compare?**
[Your answer]

---

## Material Selection

[Granta screening: limit stage (fresh water, recyclable, price, E ≥ 3 × 10⁶ psi) and the three selection charts with slope-1 lines. Which materials were excluded and why.]

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_charts.png" alt="Granta selection charts" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Granta screening: yield strength, fracture toughness and fatigue strength vs. Young's modulus</em></p></div>

I compared the four finalists in MATLAB by sizing each for the target deflection:

| Material | σ<sub>allow</sub>/E (×10⁻³) | Governing failure | Weight (lb) | Cost ($) | Machining speed (sfm) |
|---|---|---|---|---|---|
| Al 7068-T6511 | 1.98 | Fracture | 1.08 | 2.80 | 198 |
| **Al 7349-T76511** | **2.46** | **Fatigue** | **0.70** | **1.81** | **237** |
| MP159 | 2.37 | Fatigue | 0.64 | 5.74 | 23 |
| Elgiloy (CW) | 2.83 | Fatigue | 0.60 | 5.24 | 26 |

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_performance_cost.png" alt="Material index vs cost" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Material index vs. handle cost for the four finalists</em></p></div>

I selected **Al 7349-T76511**. [2 to 3 sentences on why, and why not 7068 or the cobalt alloys.]

| Property | Value |
|---|---|
| Young's modulus | 10.3 × 10⁶ psi |
| Poisson's ratio | 0.33 |
| Yield strength | 84 ksi |
| Fatigue strength (10⁵ cycles, R = −1) | 38 ksi |
| Fracture toughness | 25.2 ksi√in |
| Density | 0.103 lb/in³ |
| Price | $2.59/lb |

---

## Handle Sizing

[How the optimization script works: grid search over h and b, keep designs that pass every check with a 5% margin, maximize deflection. Design choices: L = 16 in, b ≤ 1.25 in, head treated as rigid, Kt at the transition. Note that fatigue governs.]

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_sizing_map.png" alt="Deflection map over handle width and thickness" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Deflection map with feasible region and optimum</em></p></div>

---

## Final Design

### CAD Model

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_cad_dimensions.png" alt="Dimensioned CAD of the final wrench" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Final design with key dimensions</em></p></div>

| Dimension | Value |
|---|---|
| Drive center to load point, L | 16.00 in |
| Beam width, h | 0.34 in |
| Thickness, b | 1.25 in |
| Head | 0.75 × 0.75 in |
| Taper | 1.00 in, R 2.00 blend into beam |
| Drive | 3/8 in square, 0.5 in tall, steel insert |

### Material

[Short description of Al 7349-T76511 and its relevant properties (see table above), plus the steel drive insert and why it was needed.]

### Loads and Boundary Conditions

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_bcs.png" alt="FEM loads and boundary conditions" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Fixed support on the upper 0.4 in of the drive and 37.5 lbf at the load point</em></p></div>

### FEM Results

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_stress.png" alt="Final design normal stress contour" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Maximum normal stress contour</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_deformation.png" alt="Final design deformation" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Load-point deflection</em></figcaption></figure></div>

| Result | Hand calculation | FEM |
|---|---|---|
| Max normal stress (anywhere) | n/a | 70.0 ksi (singularity at drive corner) |
| Peak beam stress (at blend) | 23.9 ksi | 22.8 ksi |
| Load-point deflection | 1.03 in | 1.14 in |
| Sensitivity | | 1.9 × 10⁻³ in per in-lbf |

[Explain the 70 ksi singularity and the mesh convergence check.]

### Design Iteration

[First FEM: sharp taper kink, 29.5 ksi (Kt ≈ 1.22), fatigue SF 1.29, failed. Fix: R 2.00 blend and b increased to 1.25 in. Result: 22.8 ksi, fatigue SF 1.67.]

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_iteration_before.png" alt="Stress at sharp taper" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Before: sharp taper</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_iteration_after.png" alt="Stress at blended taper" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>After: R 2.00 blend</em></figcaption></figure></div>

| Requirement | Target | Result | Pass |
|---|---|---|---|
| Deflection | ≥ 1.0 in | 1.14 in | ✓ |
| Static safety factor | ≥ 2 | 3.68 | ✓ |
| Crack growth safety factor | ≥ 2 | 2.78 | ✓ |
| Fatigue safety factor | ≥ 1.5 | 1.67 | ✓ |

### Weight, Cost and Environmental Factors

| | Baseline (M42 steel) | Final (Al 7349) |
|---|---|---|
| Weight | 1.04 lb | [from CAD] lb |
| Material cost | $6.26 | $[ ] |
| Recyclable | Yes | Yes |
| Machinability | Average | 237 sfm (good) |
| Fresh water corrosion | Acceptable | Excellent [note stress corrosion cracking] |

---

## Reflection

**What other environmental, economic, safety or aesthetic factors would I consider for a product to manufacture and sell?**
[Your answer]

**What additional information, knowledge and skills would I need to fully design, cost and manufacture this torque wrench?**
[Your answer]

**Beyond Google and AI, how would I acquire that knowledge if my job depended on it?**
[Your answer]

**Why is lifelong learning essential for engineers, and how will I approach it?**
[Your answer]

---

<div style="background-color:#f7f8fa; border-left:4px solid #3a3f58; padding:12px 16px; border-radius:4px; margin:1em 0; font-size:0.93em;"><strong>Technologies used:</strong> MATLAB &nbsp;·&nbsp; Ansys Granta EduPack &nbsp;·&nbsp; SOLIDWORKS &nbsp;·&nbsp; ANSYS Mechanical</div>
