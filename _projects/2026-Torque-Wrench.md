---
layout: project
title: MAE 3270 Torque Wrench Design
description: Designed a 3/8 in drive indicating torque wrench using material selection, MATLAB optimization and FEA
image: /assets/images/wrench_final_cad.png
permalink: /projects/2026-Torque-Wrench/
---

<div style="background-color:#f7f8fa; border-left:4px solid #3a3f58; padding:14px 18px; border-radius:4px; margin:1.5em 0; font-size:0.97em; line-height:1.7;">For my MAE 3270 final design project, I designed a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. I selected the material in Granta, sized the handle with a MATLAB optimization script, modeled it in SOLIDWORKS and verified it with FEA in ANSYS Mechanical. [Collaborators: name(s), or individual work]</div>

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_cad.png" alt="Final torque wrench CAD" style="max-width:70%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Final torque wrench design</em></p></div>

---

## Design Problem

A beam-type torque wrench measures torque through the bending of its handle, so the more the handle deflects at the rated torque, the more sensitive and readable the wrench is. The goal was to maximize the load-point deflection at 600 in-lbf while meeting the following requirements:

| Requirement | Target |
|---|---|
| Load-point deflection at 600 in-lbf | ≥ 1.0 in |
| Static safety factor (yield, ductile material) | ≥ 2 |
| Crack growth safety factor (0.04 in edge crack) | ≥ 2 |
| Fatigue safety factor (±600 in-lbf, 10⁵ cycles) | ≥ 1.5 |

I also considered cost, machinability, weight, recyclability and corrosion resistance. I treated the handle as a cantilever clamped at the drive with a tip load $P = T/L$. Combining the deflection and bending stress equations eliminates the thickness $b$ and gives:

$$\delta=\frac{2}{3}\,\frac{\sigma_{allow}}{E}\,\frac{L^{2}}{h}, \qquad \sigma_{allow}=\min\left(\frac{\sigma_y}{X_o},\ \frac{\sigma_{fat}}{X_S},\ \frac{K_{IC}}{X_K\,Y\sqrt{\pi a}}\right)$$

This drove my whole approach: the material sets $\sigma_{allow}/E$, and the geometry sets $L^2/h$. I chose the material with the best $\sigma_{allow}/E$ for its cost, then sized the geometry to use it.

---

## Baseline Design

### Hand Calculations

The provided baseline is an M42 tool steel handle with $L = 16$ in, $h = 0.45$ in and $b = 0.5$ in. I wrote a MATLAB script using cantilever beam theory and an edge crack ($Y = 1.12$) to reproduce the given baseline results:

$$P=\frac{T}{L} \qquad I=\frac{bh^{3}}{12} \qquad \delta=\frac{PL^{3}}{3EI} \qquad \sigma=\frac{Mc}{I} \qquad K_I=Y\sigma\sqrt{\pi a}$$

<details markdown="1">
<summary><strong>MATLAB script: baseline_wrench.m</strong> (click to expand)</summary>

```matlab
% MAE 3270 - Torque Wrench Design Project
% Baseline design hand calculations
% Trevor Crouse (tjc252)

clear; clc;

%% Inputs: load, dimensions, and material properties
name = 'M42 Steel';  % material name
M = 600;             % max torque (in-lbf)
L = 16;              % length from drive to load point (in)
h = 0.45;            % width (in), bending happens in this direction
b = 0.5;             % thickness (in)
E = 32e6;            % Young's modulus (psi)
su = 370e3;          % tensile strength (psi), using ultimate since M42 is brittle
KIC = 15e3;          % fracture toughness (psi*sqrt(in))
sfatigue = 150e3;    % fatigue strength at 1e5 cycles, R = -1 (psi)
rho = 0.29;          % density (lb/in^3)
cost = 6;            % $/lb
recyclable = 'yes';                    % from Granta
fresh_water_resistance = 'acceptable'; % from Granta
machinability = 'average';             % from Granta

a = 0.04;            % assumed crack depth (in)
Y = 1.12;            % geometry factor for an edge crack

%% Stress and deflection
P = M/L;                  % load at the end of the handle (lbf)
I = b*h^3/12;             % second moment of area (in^4)
delta = P*L^3/(3*E*I);    % cantilever tip deflection (in)
c = h/2;                  % distance to outer fiber (in)
sigma = M*c/I;            % max bending stress at the drive (psi)

%% Safety factors
SF_strength = su/sigma;
K = Y*sigma*sqrt(pi*a);   % stress intensity factor (psi*sqrt(in))
SF_crack = KIC/K;
SF_fatigue = sfatigue/sigma;  % fully reversed, so amplitude = max stress

%% Weight and cost
weight = rho*b*h*L;       % lb
matcost = weight*cost;    % $

%% Print results
fprintf('Baseline design: %s\n\n', name);
fprintf('Stress and deflection analysis\n');
fprintf('  load point deflection = %.3f in\n', delta);
fprintf('  max normal stress = %.2f ksi\n\n', sigma/1000);
fprintf('Safety factor results\n');
fprintf('  safety factor for strength = %.2f\n', SF_strength);
fprintf('  safety factor for crack growth = %.2f\n', SF_crack);
fprintf('  safety factor for fatigue = %.2f\n\n', SF_fatigue);
fprintf('Environmental and economic factors\n');
fprintf('  weight = %.2f lb\n', weight);
fprintf('  material cost = $%.2f\n', matcost);
fprintf('  recyclable: %s\n', recyclable);
fprintf('  resistance to fresh water corrosion: %s\n', fresh_water_resistance);
fprintf('  machinability rating: %s\n', machinability);
```
</details>

```text
Baseline design: M42 Steel

Stress and deflection analysis
  load point deflection = 0.421 in
  max normal stress = 35.56 ksi

Safety factor results
  safety factor for strength = 10.41
  safety factor for crack growth = 1.06
  safety factor for fatigue = 4.22

Environmental and economic factors
  weight = 1.04 lb
  material cost = $6.26
  recyclable: yes
  resistance to fresh water corrosion: acceptable
  machinability rating: average
```

The script matches the handout exactly. The baseline fails two requirements: it only deflects 0.421 in, and its crack growth safety factor is 1.06 because M42 is a strong but brittle tool steel.

### FEM Results

I imported the baseline model into ANSYS, fixed the upper 0.4 in of the drive and applied $P = 37.5$ lbf at the end of the handle.

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_baseline_deformation.png" alt="Baseline total deformation" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Baseline total deformation</em></p></div>

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_baseline_stress_top.png" alt="Baseline normal stress, top view" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Baseline normal stress, top view</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_baseline_stress_side.png" alt="Baseline normal stress, side view" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Baseline normal stress, side view</em></figcaption></figure></div>

| Result | Hand calculation | FEM | Difference |
|---|---|---|---|
| Max normal stress (anywhere) | 35.56 ksi | 63.4 ksi tension / −69.6 ksi compression | +78% to +96% |
| Load-point deflection | 0.421 in | 0.467 in | +11% |

### Hand Calculations vs. FEM

**How do the FEM and hand calculated maximum normal stresses compare?**

The FEM maximum normal stress is almost double the hand calculation. Beam theory only gives the nominal bending stress at the root of the handle, and it treats the drive as a perfect clamp. In the FEM, the peak stress sits right at the sharp corner where the drive meets the handle, next to the fixed support. That corner is a stress concentration, and with a perfectly rigid boundary condition it is actually a stress singularity, so the peak value keeps rising as the mesh is refined and is not a physical number. Away from the drive, the stress along the handle follows the linear $M(x)c/I$ distribution that beam theory predicts (I confirmed this with probes on my own design, where the FEM matched beam theory within 1 to 3%).

**How do the FEM and hand calculated displacements compare?**

The FEM deflection is about 11% larger. The beam equation assumes the handle is perfectly fixed right at the drive, but in the FEM only the top 0.4 in of the drive is fixed. The short exposed part of the drive and the joint region of the handle around it can bend and twist, which lets the whole handle rotate slightly at the root. That rotation is amplified over the 16 in length, so the tip deflects more. Shear deformation also adds a small amount that the Euler-Bernoulli beam equation ignores.

---

## My Design

### CAD Model and Dimensions

Using the material I selected (Al 7349-T76511, see the next section), I wrote an optimization script that checks every combination of handle width $h$ (0.01 in steps) and thickness $b$ (0.05 in steps, matching standard bar stock), keeps only the designs that pass every requirement, and picks the one with the most deflection. I added a few refinements to the simple beam model:

- **Fixed length:** I kept $L = 16$ in, which is long enough to get high deflection but still a usable size for most applications. Stress does not depend on $L$, so a longer wrench would deflect more, but it would also be harder to use in tight spaces.
- **Head and taper:** a 3/8 in drive cannot sit on a 0.34 in wide beam, so I added a 0.75 in square head around the drive and a 1.00 in taper into the beam. The head is about 10 times stiffer than the beam, so I treated it and half of the taper as rigid when calculating deflection.
- **Stress concentration:** I checked the stress where the beam starts and applied $K_t = 1.05$ for the blended transition, which the FEM later confirmed.
- **Grip limit and margin:** I capped $b$ at 1.25 in so the handle is still comfortable to hold, and required each safety factor to be 5% above its target to cover the uncertainty in $K_t$.

<details markdown="1">
<summary><strong>MATLAB script: optimized_wrench.m</strong> (click to expand)</summary>

```matlab
% MAE 3270 - Torque Wrench Design Project
% Optimized design: sizes the handle, then prints the final design
% Trevor Crouse (tjc252)
%
% Checks every combination of width h (0.01 in steps) and thickness
% b (0.05 in steps, practical stock sizes), keeps the designs that meet
% all requirements with a design margin, and picks the one with the
% largest load point deflection.

clear; clc;

%% Inputs: load and material properties
name = 'Al 7349-T76511';
M = 600;             % max torque (in-lbf)
L = 16;              % length from drive center to load point (in)
E = 10.3e6;          % Young's modulus (psi)
sy = 84e3;           % yield strength (psi), ductile so yield is used
KIC = 25.2e3;        % fracture toughness (psi*sqrt(in))
sfatigue = 38e3;     % fatigue strength at 1e5 cycles, R = -1 (psi)
rho = 0.103;         % density (lb/in^3)
cost = 2.59;         % $/lb

a = 0.04;            % assumed crack depth (in)
Y = 1.12;            % geometry factor for an edge crack

%% Head and transition geometry
head = 0.75;         % square head around drive (in)
taper = 1.0;         % taper from head to beam (in), R 2.00 blend into beam
Kt = 1.05;           % stress concentration at blended transition (update from FEM)
x_beam = head/2 + taper;       % beam starts here, from drive center (in)
a_rigid = head/2 + taper/2;    % head and half of taper treated as rigid (in)

%% Requirements and design margin
delta_req = 1.0;     % min deflection (in)
Xo = 2;              % yield
XK = 2;              % crack growth
XS = 1.5;            % fatigue
margin = 1.05;       % 5% extra on safety factors for Kt / FEM uncertainty

%% Practical size limits
h_vals = 0.25:0.01:1.00;     % width (in)
b_vals = 0.25:0.05:1.25;     % thickness (in), max 1.25 for grip
[H, B] = meshgrid(h_vals, b_vals);

%% Stress and deflection for every design
P = M/L;
I = B.*H.^3/12;
delta = P*(L - a_rigid)^3./(3*E*I);
sigma = Kt*P*(L - x_beam)*(H/2)./I;

SF_strength = sy./sigma;
SF_crack = KIC./(Y*sigma*sqrt(pi*a));
SF_fatigue = sfatigue./sigma;

%% Pick the design with the most deflection that meets everything
ok = (SF_strength >= margin*Xo) & (SF_crack >= margin*XK) & ...
     (SF_fatigue >= margin*XS) & (delta >= delta_req);
delta(~ok) = NaN;
[~, k] = max(delta(:));

h = H(k);  b = B(k);
d = delta(k);  sig = sigma(k);
weight = rho*b*h*L;      % beam only, see CAD for full part

%% Print final design
pf = {'FAIL', 'PASS'};
fprintf('Optimized design: %s\n\n', name);
fprintf('Dimensions\n');
fprintf('  L = %.2f in, h = %.2f in, b = %.2f in\n', L, h, b);
fprintf('  head = %.2f in square, taper = %.2f in, R 2.00 blend\n\n', head, taper);
fprintf('Requirement checks\n');
fprintf('  deflection = %.3f in       (need >= %.1f)   %s\n', d, delta_req, pf{(d >= delta_req)+1});
fprintf('  SF strength = %.2f         (need >= %.1f)   %s\n', sy/sig, Xo, pf{(sy/sig >= Xo)+1});
fprintf('  SF crack growth = %.2f     (need >= %.1f)   %s\n', KIC/(Y*sig*sqrt(pi*a)), XK, ...
    pf{(KIC/(Y*sig*sqrt(pi*a)) >= XK)+1});
fprintf('  SF fatigue = %.2f          (need >= %.1f)   %s\n\n', sfatigue/sig, XS, pf{(sfatigue/sig >= XS)+1});
fprintf('  max normal stress = %.2f ksi\n', sig/1000);
fprintf('  weight = %.2f lb, material cost = $%.2f\n', weight, weight*cost);
```
</details>

```text
Optimized design: Al 7349-T76511

Dimensions
  L = 16.00 in, h = 0.34 in, b = 1.25 in
  head = 0.75 in square, taper = 1.00 in, R 2.00 blend

Requirement checks
  deflection = 1.026 in       (need >= 1.0)   PASS
  SF strength = 3.51         (need >= 2.0)   PASS
  SF crack growth = 2.65     (need >= 2.0)   PASS
  SF fatigue = 1.59          (need >= 1.5)   PASS

  max normal stress = 23.91 ksi
  weight = 0.70 lb, material cost = $1.81
```

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_sizing_map.png" alt="Deflection map over handle width and thickness" style="max-width:80%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Load-point deflection over every h and b combination. Only the thin black region meets every requirement, and the star marks the optimum.</em></p></div>

Fatigue is the governing requirement. All three safety factors divide a material property by the same bending stress, so once the stress is pushed up to the fatigue limit, the strength and crack growth safety factors (3.51 and 2.65) are automatically higher. They are set by the property ratios of 7349, not by extra material.

I modeled the final design in SOLIDWORKS. I used R 2.00 in blends where the taper meets the beam so the width changes smoothly instead of at a sharp corner, which would create a stress concentration right where the bending stress is highest. The drive is modeled as a separate steel body (see the material section).

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_cad_sketch.png" alt="Dimensioned top-view sketch" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Dimensioned top-view sketch (in)</em></p></div>

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_cad_top.png" alt="Top view of CAD" style="width:100%; height:120px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Top view</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_cad_side.png" alt="Side view of CAD" style="width:100%; height:120px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Side view</em></figcaption></figure></div>

| Dimension | Value |
|---|---|
| Drive center to load point, $L$ | 16.00 in |
| Beam width, $h$ | 0.34 in |
| Thickness, $b$ | 1.25 in |
| Head | 0.75 × 0.75 in, R 0.06 corners |
| Taper | 1.00 in long, 0.75 to 0.34 in wide, R 0.10 at head, R 2.00 into beam |
| Drive | 0.375 in square, 0.5 in tall |

### Material Selection

I selected the material in Ansys Granta EduPack (Level 3). The deflection equation shows that the best material has the highest $\sigma_{allow}/E$, not the highest strength. Using my target deflection of 1.25 in (1.0 in required plus margin), $L = 16$ in and a minimum practical width of $h = 0.25$ in, the material has to satisfy:

$$\frac{\sigma_{allow}}{E}\ \ge\ \frac{1.5\,\delta\,h_{min}}{L^{2}} = 1.83\times10^{-3}$$

Because $\sigma_{allow}$ comes from three failure modes, I split this into three slope-1 selection lines, one per Granta chart:

| Failure mode | Index condition | Line passes through |
|---|---|---|
| Static (X<sub>o</sub> = 2) | σ<sub>y</sub>/E ≥ 3.7 × 10⁻³ | E = 10 × 10⁶ psi, σ<sub>y</sub> = 37 ksi |
| Crack growth (X<sub>K</sub> = 2) | K<sub>IC</sub>/E ≥ 1.45 × 10⁻³ √in | E = 10 × 10⁶ psi, K<sub>IC</sub> = 14.5 ksi√in |
| Fatigue (X<sub>S</sub> = 1.5) | σ<sub>fat</sub>/E ≥ 2.7 × 10⁻³ | E = 10 × 10⁶ psi, σ<sub>fat</sub> = 27.5 ksi |

**Stage 1, limits:** I required the material to be recyclable, have acceptable or excellent fresh water corrosion resistance and cost under $10/lb. I also set $E \ge 3 \times 10^6$ psi to remove plain polymers and foams, since their stiffness changes with temperature and humidity and they creep under load, so the wrench would lose its calibration.

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_limits.png" alt="Granta limit stage" style="max-width:50%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Limit stage: 1960 of 3904 materials pass</em></p></div>

**Stage 2, yield strength vs. modulus:** the slope-1 line keeps materials that can bend farther before yielding.

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_yield_all.png" alt="Yield strength vs modulus, all materials" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Selection line over the full database</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_yield.png" alt="Yield strength vs modulus with candidates" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Leading candidates after the E limit</em></figcaption></figure></div>

From this chart I kept the best two materials in each metal family: two 7xxx aluminum alloys, two tool steels and two cobalt superalloys. I excluded the glass fiber composites and glass-filled polymers even though they passed. The polymer matrix still creeps and changes stiffness with temperature and humidity, the unidirectional lay-ups are strongly anisotropic so the isotropic beam theory and crack formula do not apply, and they are hard to recycle and machine. Titanium alloys did not appear, most likely because of the price limit.

**Stages 3 and 4, fracture toughness and fatigue strength vs. modulus:**

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_kic.png" alt="Fracture toughness vs modulus" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Fracture toughness vs. modulus</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_fatigue.png" alt="Fatigue strength vs modulus" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Fatigue strength at 10⁷ cycles vs. modulus</em></figcaption></figure></div>

The tool steels were eliminated by the fracture toughness criterion, which is the same reason the M42 baseline failed crack growth. The fatigue chart uses Granta's 10⁷ cycle values, which is stricter than the 10⁵ cycle requirement, so I kept the aluminum alloys even though they sit near the line and checked them properly at 10⁵ cycles using Granta's fatigue strength model (R = −1). For each of the four finalists I took the conservative (lower) end of every property range and sized each one for the same 1.25 in deflection in MATLAB:

<details markdown="1">
<summary><strong>MATLAB script: material_comparison.m</strong> (click to expand)</summary>

```matlab
% MAE 3270 - Torque Wrench Design Project
% Material comparison of Granta shortlist
% Trevor Crouse (tjc252)
%
% Uses the lower (conservative) Granta value for each property.
% For each material, finds the allowable stress from the three failure
% criteria, sizes the handle for the target deflection, and compares.

clear; clc; close all;

%% Design requirements
M = 600;          % rated torque (in-lbf)
L = 16;           % length from drive to load point (in)
delta = 1.25;     % target deflection (in), 1.0 required + margin
a = 0.04;         % assumed crack depth (in)
Y = 1.12;         % edge crack geometry factor
Xo = 2;           % safety factor, yield
XK = 2;           % safety factor, crack growth
XS = 1.5;         % safety factor, fatigue
h_min = 0.25;     % minimum practical width (in)

%% Material data from Granta (Level 3)
names = {'Al 7068-T6511', 'Al 7349-T6511', 'MP159', 'Elgiloy (CW)'};
E     = [10.3   10.3   35.2   26.4]*1e6;   % Young's modulus (psi)
sy    = [94     84     205    176 ]*1e3;   % yield strength (psi)
sfat  = [39.9   38.0   125    112 ]*1e3;   % fatigue strength, 1e5 cycles, R=-1 (psi)
KIC   = [16.2   25.2   109    109 ]*1e3;   % fracture toughness (psi*sqrt(in))
rho   = [0.103  0.103  0.30   0.30];       % density (lb/in^3)
cost  = [2.60   2.59   8.94   8.75];       % price ($/lb)
speed = [198    237    23     26  ];       % machining speed (sfm)

%% Allowable stress for each failure mode
s_strength = sy/Xo;
s_fatigue  = sfat/XS;
s_fracture = KIC/(XK*Y*sqrt(pi*a));

s_allow = min([s_strength; s_fatigue; s_fracture]);  % lowest one governs
index = s_allow./E;                                  % material index

%% Size the handle for each material
h = (2/3)*index*L^2/delta;      % width needed for target deflection (in)
b = 6*M./(s_allow.*h.^2);       % thickness that brings stress to s_allow (in)
weight = rho.*b.*h*L;           % lb
matcost = weight.*cost;         % $

index_req = 1.5*delta*h_min/L^2;   % minimum index needed with h >= h_min

%% Print results table
modes = {'strength', 'fatigue', 'fracture'};
fprintf('%-15s %8s %8s %8s %10s %9s %7s %7s %8s %7s %6s\n', 'Material', ...
    'Str ksi', 'Fat ksi', 'Frac ksi', 'governs', 'index e3', 'h in', ...
    'b in', 'W lb', 'cost $', 'sfm');
for i = 1:length(names)
    [~, k] = min([s_strength(i), s_fatigue(i), s_fracture(i)]);
    fprintf('%-15s %8.1f %8.1f %8.1f %10s %9.2f %7.3f %7.3f %8.3f %7.2f %6d\n', ...
        names{i}, s_strength(i)/1e3, s_fatigue(i)/1e3, s_fracture(i)/1e3, ...
        modes{k}, index(i)*1e3, h(i), b(i), weight(i), matcost(i), speed(i));
end
fprintf('\nRequired index (h >= %.2f in): %.2f e-3\n', h_min, index_req*1e3);

%% Plot 1: allowable stress from each failure mode
figure;
bar([s_strength; s_fatigue; s_fracture]'/1e3);
set(gca, 'XTickLabel', names);
ylabel('Allowable stress (ksi)');
legend('Strength / X_o', 'Fatigue / X_S', 'Fracture / X_K', 'Location', 'northwest');
title('Allowable Stress by Failure Mode (lowest bar governs)');
grid on;

%% Plot 2: material index vs. required value
figure;
bar(index*1e3);
hold on;
yline(index_req*1e3, 'r--', 'Required', 'LineWidth', 1.5);
set(gca, 'XTickLabel', names);
ylabel('\sigma_{allow} / E  (\times 10^{-3})');
title('Material Index (higher = more deflection)');
grid on;

%% Plot 3: performance vs. cost (top left is best)
figure;
scatter(matcost, index*1e3, 80, 'filled');
hold on;
for i = 1:length(names)
    text(matcost(i)+0.1, index(i)*1e3, names{i});
end
yline(index_req*1e3, 'r--', 'Required', 'LineWidth', 1.5);
xlabel('Material cost of handle ($)');
ylabel('\sigma_{allow} / E  (\times 10^{-3})');
title('Performance vs. Cost (top left = best)');
grid on;
```
</details>

| Material | Strength/X<sub>o</sub> (ksi) | Fatigue/X<sub>S</sub> (ksi) | Fracture (ksi) | Governs | σ<sub>allow</sub>/E (×10⁻³) | h (in) | b (in) | Weight (lb) | Cost ($) | Machining (sfm) |
|---|---|---|---|---|---|---|---|---|---|---|
| Al 7068-T6511 | 47.0 | 26.6 | 20.4 | Fracture | 1.98 | 0.270 | 2.413 | 1.08 | 2.80 | 198 |
| **Al 7349-T76511** | **42.0** | **25.3** | **31.7** | **Fatigue** | **2.46** | **0.336** | **1.260** | **0.70** | **1.81** | **237** |
| MP159 | 102.5 | 83.3 | 137.3 | Fatigue | 2.37 | 0.323 | 0.413 | 0.64 | 5.74 | 23 |
| Elgiloy (cold worked) | 88.0 | 74.7 | 137.3 | Fatigue | 2.83 | 0.386 | 0.323 | 0.60 | 5.24 | 26 |

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_allowable_stress.png" alt="Allowable stress by failure mode" style="width:100%; height:280px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Allowable stress by failure mode (lowest bar governs)</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_material_index.png" alt="Material index vs required" style="width:100%; height:280px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Material index vs. the required value</em></figcaption></figure></div>

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_performance_cost.png" alt="Performance vs cost" style="max-width:75%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Material index vs. handle material cost. All four pass, and Al 7349 meets the requirement at the lowest cost.</em></p></div>

I selected **Al 7349-T76511**. It meets every requirement at the lowest cost, machines about 9 times faster than the cobalt alloys and avoids their dependence on cobalt, which Granta flags as a critical material. Elgiloy has the highest index, but it costs almost 3 times as much for about 15% more performance. 7068 is actually the strongest aluminum alloy, but its low fracture toughness makes crack growth govern, which forces a 2.4 in wide handle that is heavier and more expensive. This was a good reminder that the strongest material is not always the best one. The T76 temper is overaged, which trades a little strength for better toughness and stress corrosion resistance.

| Property (Al 7349-T76511, conservative values) | Value |
|---|---|
| Young's modulus | 10.3 × 10⁶ psi |
| Poisson's ratio | 0.33 |
| Yield strength | 84 ksi |
| Tensile strength | 90.9 ksi |
| Fatigue strength (10⁵ cycles, R = −1) | 38.0 ksi |
| Fracture toughness | 25.2 ksi√in |
| Density | 0.103 lb/in³ |
| Price | $2.59/lb |

**Drive insert:** I checked the drive separately. A 3/8 in square drive carrying 600 in-lbf sees about $\tau = T/(0.208a^3) \approx 55$ ksi of shear, which is above the shear yield of 7349 (about 48 ksi). Like commercial wrenches, the drive is a hardened steel insert pressed into the aluminum head, so I modeled it as a separate steel body ($E = 29.7 \times 10^6$ psi, $\nu = 0.29$) with bonded contact. This also protects the drive from wear and galling against sockets.

### Loads and Boundary Conditions

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_bcs.png" alt="Loads and boundary conditions" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Fixed support on all four sides of the upper 0.4 in of the drive, and P = 37.5 lbf at the load point</em></p></div>

- **Fixed support:** zero displacement on all four side faces of the upper 0.4 in of the drive, which represents the socket gripping the drive.
- **Force:** $P = T/L = 600/16 = 37.5$ lbf applied to the end face of the beam in the +z direction, which bends the beam in the plane of its width $h$. In the CAD coordinate system, x runs along the handle, y is the thickness $b$ and z is the width $h$, which is different from the handout figure.
- **Everywhere else:** traction free.
- **Materials:** Al 7349-T76511 for the handle and steel for the drive.

### Normal Stress Contours

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_stress_top.png" alt="Normal stress, top view" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Normal stress along the handle, top view</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_stress_side.png" alt="Normal stress, side view" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Normal stress, side view (tension face)</em></figcaption></figure></div>

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_stress_maxmin.png" alt="Location of maximum and minimum normal stress" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Global max and min are at the drive</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_stress_drive.png" alt="Close up of max and min at drive corners" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Close up of the drive to head corners</em></figcaption></figure></div>

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_beam_probe.png" alt="Peak beam stress probe" style="max-width:85%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Peak stress in the beam is 22.8 ksi, just past the R 2.00 blend</em></p></div>

### FEM Results Summary

| Result | Hand calculation | FEM |
|---|---|---|
| Max normal stress (anywhere) | n/a | 70.0 ksi tension / −70.2 ksi compression, at the drive corners |
| Peak stress in the beam | 23.9 ksi | 22.8 ksi |
| Load-point deflection | 1.03 in | 1.14 in |
| Sensitivity (δ/T) | 1.71 × 10⁻³ in per in-lbf | 1.90 × 10⁻³ in per in-lbf |

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_deformation.png" alt="Final design total deformation" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Final design total deformation, 1.14 in at the load point</em></p></div>

The ±70 ksi maximum sits at the sharp corners where the fixed steel drive is bonded to the aluminum head, right next to the clamp. Like the baseline, this is a stress singularity from the idealized fixed boundary and the sharp, bonded corner between two materials, so it does not represent the real stress. In the actual wrench the steel drive sits in a bore and spreads the load over its depth, and that joint would need its own detailed analysis. The stress that controls the handle design is the 22.8 ksi peak in the beam, which matches the hand calculation within 5%. The FEM deflection is 11% higher than my hand calculation because the hand model treats the head as perfectly rigid, which makes the hand calculation conservative.

Using the FEM beam stress, the final design meets every requirement:

| Requirement | Target | FEM result | Pass |
|---|---|---|---|
| Load-point deflection | ≥ 1.0 in | 1.14 in | ✓ |
| Static safety factor, 84 / 22.8 | ≥ 2 | 3.68 | ✓ |
| Crack growth safety factor, 25.2 / (1.12 × 22.8 × √(π·0.04)) | ≥ 2 | 2.78 | ✓ |
| Fatigue safety factor, 38.0 / 22.8 | ≥ 1.5 | 1.67 | ✓ |

Compared to the baseline, the final design deflects about 2.4 times more (1.14 in vs. 0.467 in in FEM), so the wrench is much more sensitive and easier to read.

### Weight, Cost and Environmental Factors

| | Baseline (M42 steel) | Final (Al 7349 handle, steel drive) |
|---|---|---|
| Weight | 1.04 lb | 0.80 lb |
| Material cost | $6.26 | $2.05 |
| Recyclable | Yes | Yes (Granta lists 34% recycled content in current supply) |
| Machinability | Average | Good (237 sfm machining speed) |
| Fresh water corrosion | Acceptable | Excellent |
| Salt water corrosion | n/a | Acceptable |

The final weight comes from the CAD volume (7.67 in³) with the 7349 density for the handle and steel density for the drive, and the cost is raw material only. The final design is about 23% lighter and 67% cheaper in material than the baseline while being more than twice as sensitive. The one durability concern is that Granta rates 7349 as susceptible to stress corrosion cracking in chloride environments. A torque wrench is not under sustained load, so the risk is low, but I would anodize the handle to protect it.

---

## Reflection

**1. What other environmental, economic, safety or aesthetic factors would I consider in a design that I was going to manufacture and sell?**

- **Grip and usability:** the 0.34 in beam is too thin to hold comfortably, so a real wrench would need a rubber or polymer grip on a pivot at the load point so the force is always applied at $L$.
- **Interchangeable drive:** a removable, hardened steel socket head would let one handle work with different drive sizes and would be replaceable when it wears.
- **Corrosion and rust:** anodizing the aluminum, a corrosion-resistant finish on the steel drive and preventing galvanic corrosion where the two metals touch, since the wrench will see water, oils and solvents in a shop.
- **Tolerancing:** the drive has to fit standard 3/8 in sockets, and since the reading depends on $h^3$, small machining variations in the beam width change the calibration.
- **Safety:** the wrench has to fail safely if it is overloaded or misused (cheater bars, side loading, dropping) instead of cracking suddenly.
- **Aesthetics:** a clear and durable scale, and an anodized finish that looks like a quality tool.

**2. What additional information, knowledge and skills would I need to acquire to fully design, cost and manufacture such a torque wrench?**

- **Market demand:** whether there is demand for the product and what specific selling points customers want, such as certain lengths or torque ranges.
- **Manufacturing location and cost:** which countries it could be manufactured in, and the going prices of materials and labor there.
- **Manufacturing processes:** the cost of different cross-section shapes (extrusion vs. machining from bar stock), the cost of the press-fit drive and the cost of anodizing.
- **Extreme load cases:** stress calculations for misuse such as overloading, impact or side loads, and a detailed analysis of the drive to head joint.
- **Calibration and standards:** how torque wrenches are calibrated and certified, such as the ISO 6789 standard.
- **Better material data:** several of the Granta values I used are estimates, so I would want test data or supplier certificates for the fatigue strength and fracture toughness, since those govern the design.

**3. Beyond Google searching and AI queries, and if my job depended on it, how would I go about acquiring the requisite knowledge and skills and where might I find needed information?**

I would start with people. Reaching out to engineers at other firms, especially tool manufacturers, and to researchers or experts in fracture and fatigue would get me information that is hard to find online. Material suppliers and machine shops can give real quotes, lead times and material certifications. I would also use engineering handbooks and standards (ASM Handbooks, ISO and ASTM standards) and look at how existing torque wrenches are built. Finally, I would test my own theories through trial and error, building and testing prototypes, since testing is the only way to confirm the calibration and the fatigue life.

**4. Why do I think that lifelong learning is essential for engineers? How do I envision myself approaching continuous learning throughout my career?**

Continuous, iterative design is what builds an engineer's toolset and allows for innovation. Even this project showed that: the material selection and the optimization only got me a first cut, and the FEM still found things the hand calculations could not capture, which I learned from and used to improve the design. Materials, software and manufacturing methods keep changing, so the knowledge I have now will not be enough on its own.

I want to go into aerospace and find new, applicable ways to use aerodynamics concepts. Aerodynamics is a well-researched field, but I want to think outside the box in ways that make aircraft even more efficient. To do that, I plan to keep learning through hands-on projects like Design Build Fly, graduate coursework, reading current research and learning from the experienced engineers I work with, and then testing those ideas in my own designs.

---

## References

1. MAE 3270 Fall 2026, *Last HW, Design Project*, Cornell University.
2. Ansys Granta EduPack 2026 R1, Level 3 database, including the *Aluminum, 7349, T6511* datasheet. ANSYS, Inc.
3. ANSYS Mechanical 2026 R1 (Student). ANSYS, Inc.
4. SOLIDWORKS. Dassault Systèmes.

---

<div style="background-color:#f7f8fa; border-left:4px solid #3a3f58; padding:12px 16px; border-radius:4px; margin:1em 0; font-size:0.93em;"><strong>Technologies used:</strong> MATLAB &nbsp;·&nbsp; Ansys Granta EduPack &nbsp;·&nbsp; SOLIDWORKS &nbsp;·&nbsp; ANSYS Mechanical</div>
