---
layout: page
title: Torque Wrench Design
---

# Torque Wrench Design: MAE 3270 Final Project

**Course:** MAE 3270, Mechanics of Engineering Materials, Fall 2026
**Tools:** MATLAB, Ansys Granta EduPack, SolidWorks, Ansys Mechanical 2026 R1
**Collaborators:** [name(s), or "Individual work"]

![Final design](images/torque-wrench/final_cad.png)

## Overview

Design of a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The goal is to maximize handle deflection at rated torque (sensitivity) while meeting:

| Requirement | Target |
|---|---|
| Load-point deflection at 600 in-lbf | ≥ 1.0 in |
| Static safety factor (yield) | ≥ 2 |
| Crack growth safety factor (0.04 in crack) | ≥ 2 |
| Fatigue safety factor (±600 in-lbf, 10⁵ cycles) | ≥ 1.5 |

Secondary goals: low cost, good machinability, light weight, recyclable and corrosion resistant.

## Methodology

Requirements → baseline hand calcs → baseline FEM → material selection (Granta) → handle sizing (MATLAB) → CAD → FEM → design iteration

[One or two sentences on the governing idea: combining the deflection and stress equations gives δ = (2/3)(σ_allow/E)(L²/h), so the material is chosen for the highest σ_allow/E and the geometry is sized to use it.]

---

## 1. Baseline Design

### 1.1 Hand calculations

M42 steel, L = 16 in, h = 0.45 in, b = 0.5 in. The handle is modeled as a cantilever clamped at the drive.

- Load: P = T/L = 37.5 lbf
- Second moment of area: I = bh³/12
- Load-point deflection: δ = PL³/(3EI)
- Maximum bending stress: σ = Mc/I

| Result | Value |
|---|---|
| Max normal stress | 35.56 ksi |
| Load-point deflection | 0.421 in |

[Link to or embed baseline_wrench.m]

### 1.2 FEM results

![Baseline stress contour](images/torque-wrench/baseline_stress.png)
![Baseline deformation](images/torque-wrench/baseline_deformation.png)

| Result | Hand calc | FEM | Difference |
|---|---|---|---|
| Max normal stress | 35.56 ksi | [ ] | [ ] |
| Load-point deflection | 0.421 in | [ ] | [ ] |

### 1.3 Questions

**How do the FEM and hand-calculated maximum normal stresses compare?**
[Answer: agreement along the beam; FEM max is higher at the drive/head corner because of the stress concentration and clamp singularity, which beam theory ignores.]

**How do the FEM and hand-calculated displacements compare?**
[Answer: FEM slightly larger/smaller because the head and drive are not perfectly rigid, plus shear deformation, which beam theory ignores.]

---

## 2. Material Selection

### 2.1 Screening in Granta

[Material index derivation in 2 to 3 lines; limit stage settings and why (fresh water, recyclable, price, E ≥ 3 × 10⁶ psi to remove polymers).]

![Limit stage](images/torque-wrench/granta_limits.png)
![Yield strength vs modulus](images/torque-wrench/granta_yield_E.png)
![Fracture toughness vs modulus](images/torque-wrench/granta_KIC_E.png)
![Fatigue strength vs modulus](images/torque-wrench/granta_fatigue_E.png)

[Excluded materials and why: composites, NiTi, tool steels.]

### 2.2 Shortlist comparison

| Material | σ_allow/E (×10⁻³) | Governing failure | Weight (lb) | Cost ($) | Machining speed (sfm) |
|---|---|---|---|---|---|
| Al 7068-T6511 | 1.98 | Fracture | 1.08 | 2.80 | 198 |
| **Al 7349-T76511** | **2.46** | **Fatigue** | **0.70** | **1.81** | **237** |
| MP159 | 2.37 | Fatigue | 0.64 | 5.74 | 23 |
| Elgiloy (CW) | 2.83 | Fatigue | 0.60 | 5.24 | 26 |

![Performance vs cost](images/torque-wrench/performance_vs_cost.png)

### 2.3 Selected material: Al 7349-T76511

| Property | Value |
|---|---|
| Young's modulus | 10.3 × 10⁶ psi |
| Poisson's ratio | 0.33 |
| Yield strength | 84 ksi |
| Fatigue strength (10⁵ cycles, R = −1) | 38 ksi |
| Fracture toughness | 25.2 ksi√in |
| Density | 0.103 lb/in³ |
| Price | $2.59/lb |

[2 to 3 sentences on why: best performance per dollar, machinability, no critical-element supply risk; why not 7068 (low K_IC) or cobalt alloys (cost, machinability).]

---

## 3. Handle Sizing

[How optimized_wrench.m works: grid search over h and b, keep feasible designs, maximize deflection. Design choices: L = 16 in, h ≥ 0.25 in, b ≤ 1.25 in, 5% margin, head treated as rigid, Kt at transition.]

![Deflection map](images/torque-wrench/sizing_map.png)

[Note: fatigue governs; the other safety factors follow from the material's property ratios.]

---

## 4. Final Design

### 4.1 CAD model

![CAD with dimensions](images/torque-wrench/cad_dimensions.png)

| Dimension | Value |
|---|---|
| L (drive center to load point) | 16.00 in |
| Beam width h | 0.34 in |
| Thickness b | 1.25 in |
| Head | 0.75 × 0.75 in |
| Taper | 1.00 in, R 2.00 blend to beam |
| Drive | 3/8 in square, 0.5 in tall, steel insert |

### 4.2 Loads and boundary conditions

![Loads and BCs](images/torque-wrench/bcs.png)

- Fixed support: upper 0.4 in of the drive
- Force: 37.5 lbf at the end of the beam, in the bending direction
- Materials: Al 7349 handle, steel drive, bonded contact

### 4.3 FEM results

![Stress contour](images/torque-wrench/final_stress.png)
![Deformation](images/torque-wrench/final_deformation.png)

| Result | Hand calc | FEM |
|---|---|---|
| Max normal stress (anywhere) | n/a | 70.0 ksi (singularity at drive corner) |
| Peak beam stress (at blend) | 23.9 ksi | 22.8 ksi |
| Load-point deflection | 1.03 in | 1.14 in |
| Sensitivity | | 1.9 × 10⁻³ in per in-lbf |

[Mesh convergence table/plot and explanation of the 70 ksi singularity.]

### 4.4 Design iteration

[First FEM: sharp taper kink gave 29.5 ksi (Kt ≈ 1.22), fatigue SF 1.29, FAIL. Fix: R 2.00 blend and b increased to 1.25 in. Result: 22.8 ksi, fatigue SF 1.67, PASS. Show before/after contours.]

### 4.5 Requirement check

| Requirement | Target | Result | Pass? |
|---|---|---|---|
| Deflection | ≥ 1.0 in | 1.14 in | ✓ |
| Static SF | ≥ 2 | 3.68 | ✓ |
| Crack growth SF | ≥ 2 | 2.78 | ✓ |
| Fatigue SF | ≥ 1.5 | 1.67 | ✓ |

### 4.6 Weight, cost and environmental summary

| | Baseline (M42) | Final (Al 7349) |
|---|---|---|
| Weight | 1.04 lb | [from CAD] lb |
| Material cost | $6.26 | $[ ] |
| Recyclable | Yes | Yes |
| Machinability | Average | 237 sfm (good) |
| Fresh-water corrosion | Acceptable | Excellent (susceptible to stress corrosion cracking; anodize) |

---

## 5. Reflection

**1. Other environmental, economic, safety or aesthetic factors for a product to manufacture and sell?**
[A few lines]

**2. Additional information, knowledge and skills needed to fully design, cost and manufacture it?**
[A few lines]

**3. Beyond Google and AI, how would you acquire that knowledge if your job depended on it?**
[A few lines]

**4. Why is lifelong learning essential for engineers, and how will you approach it?**
[A few lines]

---

## Files

- [baseline_wrench.m](files/torque-wrench/baseline_wrench.m)
- [material_comparison.m](files/torque-wrench/material_comparison.m)
- [optimized_wrench.m](files/torque-wrench/optimized_wrench.m)
- [Granta datasheet, Al 7349](files/torque-wrench/Al7349_datasheet.pdf)
