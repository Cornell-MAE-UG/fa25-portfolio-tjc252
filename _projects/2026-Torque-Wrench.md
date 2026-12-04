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

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Requirement</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Target</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Load-point deflection at 600 in-lbf</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">≥ 1.0 in</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Static safety factor (yield, ductile material)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">≥ 2</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Crack growth safety factor (0.04 in edge crack)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">≥ 2</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fatigue safety factor (±600 in-lbf, 10⁵ cycles)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">≥ 1.5</td></tr>
</table></div>

I also considered cost, machinability, weight, recyclability and corrosion resistance. I treated the handle as a cantilever clamped at the drive with a tip load $P = T/L$. Combining the deflection and bending stress equations eliminates the thickness $b$ and gives:

$$\delta=\frac{2}{3}\,\frac{\sigma_{allow}}{E}\,\frac{L^{2}}{h}, \qquad \sigma_{allow}=\min\left(\frac{\sigma_y}{X_o},\ \frac{\sigma_{fat}}{X_S},\ \frac{K_{IC}}{X_K\,Y\sqrt{\pi a}}\right)$$

This drove my whole approach: the material sets $\sigma_{allow}/E$, and the geometry sets $L^2/h$. I chose the material with the best $\sigma_{allow}/E$ for its cost, then sized the geometry to use it.

---

## Baseline Design

### Hand Calculations

The provided baseline is an M42 tool steel handle with $L = 16$ in, $h = 0.45$ in and $b = 0.5$ in. I wrote a MATLAB script using cantilever beam theory and an edge crack ($Y = 1.12$) to reproduce the given baseline results:

$$P=\frac{T}{L} \qquad I=\frac{bh^{3}}{12} \qquad \delta=\frac{PL^{3}}{3EI} \qquad \sigma=\frac{Mc}{I} \qquad K_I=Y\sigma\sqrt{\pi a}$$

<details style="margin:1em 0; border:1px solid #d0d0d0; border-radius:4px; background:#fafafa; padding:8px 12px;">
<summary style="cursor:pointer;"><strong>MATLAB script: baseline_wrench.m</strong> (click to expand)</summary>
<pre style="background:#f5f5f5; border:1px solid #d0d0d0; border-radius:4px; padding:12px 14px; margin:8px 0 0 0; font-family:Consolas, 'Courier New', monospace; font-size:0.82em; line-height:1.45; overflow-x:auto; max-height:480px; overflow-y:auto; color:#000;"><span style="color:#228B22;">% MAE 3270 - Torque Wrench Design Project</span>
<span style="color:#228B22;">% Baseline design hand calculations</span>
<span style="color:#228B22;">% Trevor Crouse (tjc252)</span>

clear; clc;

<span style="color:#228B22;">%% Inputs: load, dimensions, and material properties</span>
name = <span style="color:#A020F0;">'M42 Steel'</span>;  <span style="color:#228B22;">% material name</span>
M = 600;             <span style="color:#228B22;">% max torque (in-lbf)</span>
L = 16;              <span style="color:#228B22;">% length from drive to load point (in)</span>
h = 0.45;            <span style="color:#228B22;">% width (in), bending happens in this direction</span>
b = 0.5;             <span style="color:#228B22;">% thickness (in)</span>
E = 32e6;            <span style="color:#228B22;">% Young's modulus (psi)</span>
su = 370e3;          <span style="color:#228B22;">% tensile strength (psi), using ultimate since M42 is brittle</span>
KIC = 15e3;          <span style="color:#228B22;">% fracture toughness (psi*sqrt(in))</span>
sfatigue = 150e3;    <span style="color:#228B22;">% fatigue strength at 1e5 cycles, R = -1 (psi)</span>
rho = 0.29;          <span style="color:#228B22;">% density (lb/in^3)</span>
cost = 6;            <span style="color:#228B22;">% $/lb</span>
recyclable = <span style="color:#A020F0;">'yes'</span>;                    <span style="color:#228B22;">% from Granta</span>
fresh_water_resistance = <span style="color:#A020F0;">'acceptable'</span>; <span style="color:#228B22;">% from Granta</span>
machinability = <span style="color:#A020F0;">'average'</span>;             <span style="color:#228B22;">% from Granta</span>

a = 0.04;            <span style="color:#228B22;">% assumed crack depth (in)</span>
Y = 1.12;            <span style="color:#228B22;">% geometry factor for an edge crack</span>

<span style="color:#228B22;">%% Stress and deflection</span>
P = M/L;                  <span style="color:#228B22;">% load at the end of the handle (lbf)</span>
I = b*h^3/12;             <span style="color:#228B22;">% second moment of area (in^4)</span>
delta = P*L^3/(3*E*I);    <span style="color:#228B22;">% cantilever tip deflection (in)</span>
c = h/2;                  <span style="color:#228B22;">% distance to outer fiber (in)</span>
sigma = M*c/I;            <span style="color:#228B22;">% max bending stress at the drive (psi)</span>

<span style="color:#228B22;">%% Safety factors</span>
SF_strength = su/sigma;
K = Y*sigma*sqrt(pi*a);   <span style="color:#228B22;">% stress intensity factor (psi*sqrt(in))</span>
SF_crack = KIC/K;
SF_fatigue = sfatigue/sigma;  <span style="color:#228B22;">% fully reversed, so amplitude = max stress</span>

<span style="color:#228B22;">%% Weight and cost</span>
weight = rho*b*h*L;       <span style="color:#228B22;">% lb</span>
matcost = weight*cost;    <span style="color:#228B22;">% $</span>

<span style="color:#228B22;">%% Print results</span>
fprintf(<span style="color:#A020F0;">'Baseline design: %s\n\n'</span>, name);
fprintf(<span style="color:#A020F0;">'Stress and deflection analysis\n'</span>);
fprintf(<span style="color:#A020F0;">'  load point deflection = %.3f in\n'</span>, delta);
fprintf(<span style="color:#A020F0;">'  max normal stress = %.2f ksi\n\n'</span>, sigma/1000);
fprintf(<span style="color:#A020F0;">'Safety factor results\n'</span>);
fprintf(<span style="color:#A020F0;">'  safety factor for strength = %.2f\n'</span>, SF_strength);
fprintf(<span style="color:#A020F0;">'  safety factor for crack growth = %.2f\n'</span>, SF_crack);
fprintf(<span style="color:#A020F0;">'  safety factor for fatigue = %.2f\n\n'</span>, SF_fatigue);
fprintf(<span style="color:#A020F0;">'Environmental and economic factors\n'</span>);
fprintf(<span style="color:#A020F0;">'  weight = %.2f lb\n'</span>, weight);
fprintf(<span style="color:#A020F0;">'  material cost = $%.2f\n'</span>, matcost);
fprintf(<span style="color:#A020F0;">'  recyclable: %s\n'</span>, recyclable);
fprintf(<span style="color:#A020F0;">'  resistance to fresh water corrosion: %s\n'</span>, fresh_water_resistance);
fprintf(<span style="color:#A020F0;">'  machinability rating: %s\n'</span>, machinability);</pre>
</details>

<pre style="background:#ffffff; border:1px solid #d0d0d0; border-left:4px solid #3a3f58; border-radius:4px; padding:12px 14px; margin:1em 0; font-family:Consolas, 'Courier New', monospace; font-size:0.85em; line-height:1.45; overflow-x:auto; color:#000;">Baseline design: M42 Steel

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
  machinability rating: average</pre>

The script matches the handout exactly. The baseline fails two requirements: it only deflects 0.421 in, and its crack growth safety factor is 1.06 because M42 is a strong but brittle tool steel.

### FEM Results

I imported the baseline model into ANSYS, fixed the upper 0.4 in of the drive and applied $P = 37.5$ lbf at the end of the handle.

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_baseline_deformation.png" alt="Baseline total deformation" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Baseline total deformation</em></p></div>

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_baseline_stress_top.png" alt="Baseline normal stress, top view" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Baseline normal stress, top view</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_baseline_stress_side.png" alt="Baseline normal stress, side view" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Baseline normal stress, side view</em></figcaption></figure></div>

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Result</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Hand calculation</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">FEM</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Difference</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Max normal stress (anywhere)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">35.56 ksi</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">63.4 ksi tension / −69.6 ksi compression</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">+78% to +96%</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Load-point deflection</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.421 in</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.467 in</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">+11%</td></tr>
</table></div>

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

<details style="margin:1em 0; border:1px solid #d0d0d0; border-radius:4px; background:#fafafa; padding:8px 12px;">
<summary style="cursor:pointer;"><strong>MATLAB script: optimized_wrench.m</strong> (click to expand)</summary>
<pre style="background:#f5f5f5; border:1px solid #d0d0d0; border-radius:4px; padding:12px 14px; margin:8px 0 0 0; font-family:Consolas, 'Courier New', monospace; font-size:0.82em; line-height:1.45; overflow-x:auto; max-height:480px; overflow-y:auto; color:#000;"><span style="color:#228B22;">% MAE 3270 - Torque Wrench Design Project</span>
<span style="color:#228B22;">% Optimized design: sizes the handle, then prints the final design</span>
<span style="color:#228B22;">% Trevor Crouse (tjc252)</span>
<span style="color:#228B22;">%</span>
<span style="color:#228B22;">% Checks every combination of width h (0.01 in steps) and thickness</span>
<span style="color:#228B22;">% b (0.05 in steps, practical stock sizes), keeps the designs that meet</span>
<span style="color:#228B22;">% all requirements with a design margin, and picks the one with the</span>
<span style="color:#228B22;">% largest load point deflection.</span>

clear; clc;

<span style="color:#228B22;">%% Inputs: load and material properties</span>
name = <span style="color:#A020F0;">'Al 7349-T76511'</span>;
M = 600;             <span style="color:#228B22;">% max torque (in-lbf)</span>
L = 16;              <span style="color:#228B22;">% length from drive center to load point (in)</span>
E = 10.3e6;          <span style="color:#228B22;">% Young's modulus (psi)</span>
sy = 84e3;           <span style="color:#228B22;">% yield strength (psi), ductile so yield is used</span>
KIC = 25.2e3;        <span style="color:#228B22;">% fracture toughness (psi*sqrt(in))</span>
sfatigue = 38e3;     <span style="color:#228B22;">% fatigue strength at 1e5 cycles, R = -1 (psi)</span>
rho = 0.103;         <span style="color:#228B22;">% density (lb/in^3)</span>
cost = 2.59;         <span style="color:#228B22;">% $/lb</span>

a = 0.04;            <span style="color:#228B22;">% assumed crack depth (in)</span>
Y = 1.12;            <span style="color:#228B22;">% geometry factor for an edge crack</span>

<span style="color:#228B22;">%% Head and transition geometry</span>
head = 0.75;         <span style="color:#228B22;">% square head around drive (in)</span>
taper = 1.0;         <span style="color:#228B22;">% taper from head to beam (in), R 2.00 blend into beam</span>
Kt = 1.05;           <span style="color:#228B22;">% stress concentration at blended transition (update from FEM)</span>
x_beam = head/2 + taper;       <span style="color:#228B22;">% beam starts here, from drive center (in)</span>
a_rigid = head/2 + taper/2;    <span style="color:#228B22;">% head and half of taper treated as rigid (in)</span>

<span style="color:#228B22;">%% Requirements and design margin</span>
delta_req = 1.0;     <span style="color:#228B22;">% min deflection (in)</span>
Xo = 2;              <span style="color:#228B22;">% yield</span>
XK = 2;              <span style="color:#228B22;">% crack growth</span>
XS = 1.5;            <span style="color:#228B22;">% fatigue</span>
margin = 1.05;       <span style="color:#228B22;">% 5% extra on safety factors for Kt / FEM uncertainty</span>

<span style="color:#228B22;">%% Practical size limits</span>
h_vals = 0.25:0.01:1.00;     <span style="color:#228B22;">% width (in)</span>
b_vals = 0.25:0.05:1.25;     <span style="color:#228B22;">% thickness (in), max 1.25 for grip</span>
[H, B] = meshgrid(h_vals, b_vals);

<span style="color:#228B22;">%% Stress and deflection for every design</span>
P = M/L;
I = B.*H.^3/12;
delta = P*(L - a_rigid)^3./(3*E*I);
sigma = Kt*P*(L - x_beam)*(H/2)./I;

SF_strength = sy./sigma;
SF_crack = KIC./(Y*sigma*sqrt(pi*a));
SF_fatigue = sfatigue./sigma;

<span style="color:#228B22;">%% Pick the design with the most deflection that meets everything</span>
ok = (SF_strength &gt;= margin*Xo) &amp; (SF_crack &gt;= margin*XK) &amp; ...
     (SF_fatigue &gt;= margin*XS) &amp; (delta &gt;= delta_req);
delta(~ok) = NaN;
[~, k] = max(delta(:));

h = H(k);  b = B(k);
d = delta(k);  sig = sigma(k);
weight = rho*b*h*L;      <span style="color:#228B22;">% beam only, see CAD for full part</span>

<span style="color:#228B22;">%% Check each requirement</span>
SF_s = sy/sig;
SF_k = KIC/(Y*sig*sqrt(pi*a));
SF_f = sfatigue/sig;
result = [<span style="color:#A020F0;">"FAIL"</span>, <span style="color:#A020F0;">"PASS"</span>];

<span style="color:#228B22;">%% Print final design</span>
fprintf(<span style="color:#A020F0;">'Optimized design: %s\n\n'</span>, name);
fprintf(<span style="color:#A020F0;">'Dimensions\n'</span>);
fprintf(<span style="color:#A020F0;">'  L = %.2f in, h = %.2f in, b = %.2f in\n'</span>, L, h, b);
fprintf(<span style="color:#A020F0;">'  head = %.2f in square, taper = %.2f in, R 2.00 blend\n\n'</span>, head, taper);
fprintf(<span style="color:#A020F0;">'Requirement checks\n'</span>);
fprintf(<span style="color:#A020F0;">'  deflection = %.3f in       (need &gt;= %.1f)   %s\n'</span>, d, delta_req, result((d &gt;= delta_req) + 1));
fprintf(<span style="color:#A020F0;">'  SF strength = %.2f         (need &gt;= %.1f)   %s\n'</span>, SF_s, Xo, result((SF_s &gt;= Xo) + 1));
fprintf(<span style="color:#A020F0;">'  SF crack growth = %.2f     (need &gt;= %.1f)   %s\n'</span>, SF_k, XK, result((SF_k &gt;= XK) + 1));
fprintf(<span style="color:#A020F0;">'  SF fatigue = %.2f          (need &gt;= %.1f)   %s\n\n'</span>, SF_f, XS, result((SF_f &gt;= XS) + 1));
fprintf(<span style="color:#A020F0;">'  max normal stress = %.2f ksi\n'</span>, sig/1000);
fprintf(<span style="color:#A020F0;">'  weight = %.2f lb, material cost = $%.2f\n'</span>, weight, weight*cost);</pre>
</details>

<pre style="background:#ffffff; border:1px solid #d0d0d0; border-left:4px solid #3a3f58; border-radius:4px; padding:12px 14px; margin:1em 0; font-family:Consolas, 'Courier New', monospace; font-size:0.85em; line-height:1.45; overflow-x:auto; color:#000;">Optimized design: Al 7349-T76511

Dimensions
  L = 16.00 in, h = 0.34 in, b = 1.25 in
  head = 0.75 in square, taper = 1.00 in, R 2.00 blend

Requirement checks
  deflection = 1.026 in       (need &gt;= 1.0)   PASS
  SF strength = 3.51         (need &gt;= 2.0)   PASS
  SF crack growth = 2.65     (need &gt;= 2.0)   PASS
  SF fatigue = 1.59          (need &gt;= 1.5)   PASS

  max normal stress = 23.91 ksi
  weight = 0.70 lb, material cost = $1.81</pre>

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_sizing_map.png" alt="Deflection map over handle width and thickness" style="max-width:80%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Load-point deflection over every h and b combination. Only the thin black region meets every requirement, and the star marks the optimum.</em></p></div>

Fatigue is the governing requirement. All three safety factors divide a material property by the same bending stress, so once the stress is pushed up to the fatigue limit, the strength and crack growth safety factors (3.51 and 2.65) are automatically higher. They are set by the property ratios of 7349, not by extra material.

I modeled the final design in SOLIDWORKS. I used R 2.00 in blends where the taper meets the beam so the width changes smoothly instead of at a sharp corner, which would create a stress concentration right where the bending stress is highest.

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_cad_sketch.png" alt="Dimensioned top-view sketch" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Dimensioned top-view sketch (in)</em></p></div>

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_cad_top.png" alt="Top view of CAD" style="width:100%; height:120px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Top view</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_cad_side.png" alt="Side view of CAD" style="width:100%; height:120px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Side view</em></figcaption></figure></div>

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Dimension</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Value</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Drive center to load point, $L$</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">16.00 in</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Beam width, $h$</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.34 in</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Thickness, $b$</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.25 in</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Head</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.75 × 0.75 in, R 0.06 corners</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Taper</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.00 in long, 0.75 to 0.34 in wide, R 0.10 at head, R 2.00 into beam</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Drive</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.375 in square, 0.5 in tall</td></tr>
</table></div>

### Material Selection

I selected the material in Ansys Granta EduPack (Level 3). The deflection equation shows that the best material has the highest $\sigma_{allow}/E$, not the highest strength. Using my target deflection of 1.25 in (1.0 in required plus margin), $L = 16$ in and a minimum practical width of $h = 0.25$ in, the material has to satisfy:

$$\frac{\sigma_{allow}}{E}\ \ge\ \frac{1.5\,\delta\,h_{min}}{L^{2}} = 1.83\times10^{-3}$$

Because $\sigma_{allow}$ comes from three failure modes, I split this into three slope-1 selection lines, one per Granta chart:

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Failure mode</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Index condition</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Line passes through</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Static (X<sub>o</sub> = 2)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">σ<sub>y</sub>/E ≥ 3.7 × 10⁻³</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">E = 10 × 10⁶ psi, σ<sub>y</sub> = 37 ksi</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Crack growth (X<sub>K</sub> = 2)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">K<sub>IC</sub>/E ≥ 1.45 × 10⁻³ √in</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">E = 10 × 10⁶ psi, K<sub>IC</sub> = 14.5 ksi√in</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fatigue (X<sub>S</sub> = 1.5)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">σ<sub>fat</sub>/E ≥ 2.7 × 10⁻³</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">E = 10 × 10⁶ psi, σ<sub>fat</sub> = 27.5 ksi</td></tr>
</table></div>

**Stage 1, limits:** I required the material to be recyclable, have acceptable or excellent fresh water corrosion resistance and price under 10 USD/lb. I also set $E \ge 3 \times 10^6$ psi to remove plain polymers and foams, since their stiffness changes with temperature and humidity and they creep under load, so the wrench would lose its calibration.

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_limits.png" alt="Granta limit stage" style="max-width:50%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Limit stage: 1960 of 3904 materials pass</em></p></div>

**Stage 2, yield strength vs. modulus:** the slope-1 line keeps materials that can bend farther before yielding.

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_yield_all.png" alt="Yield strength vs modulus, all materials" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Selection line over the full database</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_yield.png" alt="Yield strength vs modulus with candidates" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Leading candidates after the E limit</em></figcaption></figure></div>

From this chart I kept the best two materials in each metal family: two 7xxx aluminum alloys, two tool steels and two cobalt superalloys. I excluded the glass fiber composites and glass-filled polymers even though they passed. The polymer matrix still creeps and changes stiffness with temperature and humidity, the unidirectional lay-ups are strongly anisotropic so the isotropic beam theory and crack formula do not apply, and they are hard to recycle and machine. Titanium alloys did not appear, most likely because of the price limit.

**Stages 3 and 4, fracture toughness and fatigue strength vs. modulus:**

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_kic.png" alt="Fracture toughness vs modulus" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Fracture toughness vs. modulus</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_granta_fatigue.png" alt="Fatigue strength vs modulus" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Fatigue strength at 10⁷ cycles vs. modulus</em></figcaption></figure></div>

The tool steels were eliminated by the fracture toughness criterion, which is the same reason the M42 baseline failed crack growth. The fatigue chart uses Granta's 10⁷ cycle values, which is stricter than the 10⁵ cycle requirement, so I kept the aluminum alloys even though they sit near the line and checked them properly at 10⁵ cycles using Granta's fatigue strength model (R = −1). For each of the four finalists I took the conservative (lower) end of every property range and sized each one for the same 1.25 in deflection in MATLAB:

<details style="margin:1em 0; border:1px solid #d0d0d0; border-radius:4px; background:#fafafa; padding:8px 12px;">
<summary style="cursor:pointer;"><strong>MATLAB script: material_comparison.m</strong> (click to expand)</summary>
<pre style="background:#f5f5f5; border:1px solid #d0d0d0; border-radius:4px; padding:12px 14px; margin:8px 0 0 0; font-family:Consolas, 'Courier New', monospace; font-size:0.82em; line-height:1.45; overflow-x:auto; max-height:480px; overflow-y:auto; color:#000;"><span style="color:#228B22;">% MAE 3270 - Torque Wrench Design Project</span>
<span style="color:#228B22;">% Material comparison of Granta shortlist</span>
<span style="color:#228B22;">% Trevor Crouse (tjc252)</span>
<span style="color:#228B22;">%</span>
<span style="color:#228B22;">% Uses the lower (conservative) Granta value for each property.</span>
<span style="color:#228B22;">% For each material, finds the allowable stress from the three failure</span>
<span style="color:#228B22;">% criteria, sizes the handle for the target deflection, and compares.</span>

clear; clc; close all;

<span style="color:#228B22;">%% Design requirements</span>
M = 600;          <span style="color:#228B22;">% rated torque (in-lbf)</span>
L = 16;           <span style="color:#228B22;">% length from drive to load point (in)</span>
delta = 1.25;     <span style="color:#228B22;">% target deflection (in), 1.0 required + margin</span>
a = 0.04;         <span style="color:#228B22;">% assumed crack depth (in)</span>
Y = 1.12;         <span style="color:#228B22;">% edge crack geometry factor</span>
Xo = 2;           <span style="color:#228B22;">% safety factor, yield</span>
XK = 2;           <span style="color:#228B22;">% safety factor, crack growth</span>
XS = 1.5;         <span style="color:#228B22;">% safety factor, fatigue</span>
h_min = 0.25;     <span style="color:#228B22;">% minimum practical width (in)</span>

<span style="color:#228B22;">%% Material data from Granta (Level 3)</span>
names = {<span style="color:#A020F0;">'Al 7068-T6511'</span>, <span style="color:#A020F0;">'Al 7349-T6511'</span>, <span style="color:#A020F0;">'MP159'</span>, <span style="color:#A020F0;">'Elgiloy (CW)'</span>};
E     = [10.3   10.3   35.2   26.4]*1e6;   <span style="color:#228B22;">% Young's modulus (psi)</span>
sy    = [94     84     205    176 ]*1e3;   <span style="color:#228B22;">% yield strength (psi)</span>
sfat  = [39.9   38.0   125    112 ]*1e3;   <span style="color:#228B22;">% fatigue strength, 1e5 cycles, R=-1 (psi)</span>
KIC   = [16.2   25.2   109    109 ]*1e3;   <span style="color:#228B22;">% fracture toughness (psi*sqrt(in))</span>
rho   = [0.103  0.103  0.30   0.30];       <span style="color:#228B22;">% density (lb/in^3)</span>
cost  = [2.60   2.59   8.94   8.75];       <span style="color:#228B22;">% price ($/lb)</span>
speed = [198    237    23     26  ];       <span style="color:#228B22;">% machining speed (sfm)</span>

<span style="color:#228B22;">%% Allowable stress for each failure mode</span>
s_strength = sy/Xo;
s_fatigue  = sfat/XS;
s_fracture = KIC/(XK*Y*sqrt(pi*a));

s_allow = min([s_strength; s_fatigue; s_fracture]);  <span style="color:#228B22;">% lowest one governs</span>
index = s_allow./E;                                  <span style="color:#228B22;">% material index</span>

<span style="color:#228B22;">%% Size the handle for each material</span>
h = (2/3)*index*L^2/delta;      <span style="color:#228B22;">% width needed for target deflection (in)</span>
b = 6*M./(s_allow.*h.^2);       <span style="color:#228B22;">% thickness that brings stress to s_allow (in)</span>
weight = rho.*b.*h*L;           <span style="color:#228B22;">% lb</span>
matcost = weight.*cost;         <span style="color:#228B22;">% $</span>

index_req = 1.5*delta*h_min/L^2;   <span style="color:#228B22;">% minimum index needed with h &gt;= h_min</span>

<span style="color:#228B22;">%% Print results table</span>
modes = {<span style="color:#A020F0;">'strength'</span>, <span style="color:#A020F0;">'fatigue'</span>, <span style="color:#A020F0;">'fracture'</span>};
fprintf(<span style="color:#A020F0;">'%-15s %8s %8s %8s %10s %9s %7s %7s %8s %7s %6s\n'</span>, <span style="color:#A020F0;">'Material'</span>, ...
    <span style="color:#A020F0;">'Str ksi'</span>, <span style="color:#A020F0;">'Fat ksi'</span>, <span style="color:#A020F0;">'Frac ksi'</span>, <span style="color:#A020F0;">'governs'</span>, <span style="color:#A020F0;">'index e3'</span>, <span style="color:#A020F0;">'h in'</span>, ...
    <span style="color:#A020F0;">'b in'</span>, <span style="color:#A020F0;">'W lb'</span>, <span style="color:#A020F0;">'cost $'</span>, <span style="color:#A020F0;">'sfm'</span>);
<span style="color:#0000FF;">for</span> i = 1:length(names)
    [~, k] = min([s_strength(i), s_fatigue(i), s_fracture(i)]);
    fprintf(<span style="color:#A020F0;">'%-15s %8.1f %8.1f %8.1f %10s %9.2f %7.3f %7.3f %8.3f %7.2f %6d\n'</span>, ...
        names{i}, s_strength(i)/1e3, s_fatigue(i)/1e3, s_fracture(i)/1e3, ...
        modes{k}, index(i)*1e3, h(i), b(i), weight(i), matcost(i), speed(i));
<span style="color:#0000FF;">end</span>
fprintf(<span style="color:#A020F0;">'\nRequired index (h &gt;= %.2f in): %.2f e-3\n'</span>, h_min, index_req*1e3);

<span style="color:#228B22;">%% Plot 1: allowable stress from each failure mode</span>
figure;
bar([s_strength; s_fatigue; s_fracture]'/1e3);
set(gca, <span style="color:#A020F0;">'XTickLabel'</span>, names);
ylabel(<span style="color:#A020F0;">'Allowable stress (ksi)'</span>);
legend(<span style="color:#A020F0;">'Strength / X_o'</span>, <span style="color:#A020F0;">'Fatigue / X_S'</span>, <span style="color:#A020F0;">'Fracture / X_K'</span>, <span style="color:#A020F0;">'Location'</span>, <span style="color:#A020F0;">'northwest'</span>);
title(<span style="color:#A020F0;">'Allowable Stress by Failure Mode (lowest bar governs)'</span>);
grid on;

<span style="color:#228B22;">%% Plot 2: material index vs. required value</span>
figure;
bar(index*1e3);
hold on;
yline(index_req*1e3, <span style="color:#A020F0;">'r--'</span>, <span style="color:#A020F0;">'Required'</span>, <span style="color:#A020F0;">'LineWidth'</span>, 1.5);
set(gca, <span style="color:#A020F0;">'XTickLabel'</span>, names);
ylabel(<span style="color:#A020F0;">'\sigma_{allow} / E  (\times 10^{-3})'</span>);
title(<span style="color:#A020F0;">'Material Index (higher = more deflection)'</span>);
grid on;

<span style="color:#228B22;">%% Plot 3: performance vs. cost (top left is best)</span>
figure;
scatter(matcost, index*1e3, 80, <span style="color:#A020F0;">'filled'</span>);
hold on;
<span style="color:#0000FF;">for</span> i = 1:length(names)
    text(matcost(i)+0.1, index(i)*1e3, names{i});
<span style="color:#0000FF;">end</span>
yline(index_req*1e3, <span style="color:#A020F0;">'r--'</span>, <span style="color:#A020F0;">'Required'</span>, <span style="color:#A020F0;">'LineWidth'</span>, 1.5);
xlabel(<span style="color:#A020F0;">'Material cost of handle ($)'</span>);
ylabel(<span style="color:#A020F0;">'\sigma_{allow} / E  (\times 10^{-3})'</span>);
title(<span style="color:#A020F0;">'Performance vs. Cost (top left = best)'</span>);
grid on;</pre>
</details>

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Material</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Strength/X<sub>o</sub> (ksi)</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Fatigue/X<sub>S</sub> (ksi)</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Fracture (ksi)</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Governs</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">σ<sub>allow</sub>/E (×10⁻³)</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">h (in)</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">b (in)</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Weight (lb)</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Cost (USD)</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Machining (sfm)</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Al 7068-T6511</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">47.0</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">26.6</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">20.4</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fracture</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.98</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.270</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">2.413</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.08</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">2.80</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">198</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>Al 7349-T76511</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>42.0</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>25.3</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>31.7</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>Fatigue</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>2.46</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>0.336</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>1.260</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>0.70</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>1.81</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>237</strong></td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">MP159</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">102.5</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">83.3</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">137.3</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fatigue</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">2.37</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.323</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.413</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.64</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">5.74</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">23</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Elgiloy (cold worked)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">88.0</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">74.7</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">137.3</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fatigue</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">2.83</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.386</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.323</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.60</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">5.24</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">26</td></tr>
</table></div>

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_allowable_stress.png" alt="Allowable stress by failure mode" style="width:100%; height:280px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Allowable stress by failure mode (lowest bar governs)</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_material_index.png" alt="Material index vs required" style="width:100%; height:280px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Material index vs. the required value</em></figcaption></figure></div>

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_performance_cost.png" alt="Performance vs cost" style="max-width:75%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Material index vs. handle material cost. All four pass, and Al 7349 meets the requirement at the lowest cost.</em></p></div>

I selected **Al 7349-T76511**. It meets every requirement at the lowest cost, machines about 9 times faster than the cobalt alloys and avoids their dependence on cobalt, which Granta flags as a critical material. Elgiloy has the highest index, but it costs almost 3 times as much for about 15% more performance. 7068 is actually the strongest aluminum alloy, but its low fracture toughness makes crack growth govern, which forces a 2.4 in wide handle that is heavier and more expensive. This was a good reminder that the strongest material is not always the best one. The T76 temper is overaged, which trades a little strength for better toughness and stress corrosion resistance.

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Property (Al 7349-T76511, conservative values)</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Value</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Young's modulus</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">10.3 × 10⁶ psi</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Poisson's ratio</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.33</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Yield strength</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">84 ksi</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Tensile strength</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">90.9 ksi</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fatigue strength (10⁵ cycles, R = −1)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">38.0 ksi</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fracture toughness</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">25.2 ksi√in</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Density</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.103 lb/in³</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Price</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">2.59 USD/lb</td></tr>
</table></div>

### Loads and Boundary Conditions

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_bcs.png" alt="Loads and boundary conditions" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Fixed support on all four sides of the upper 0.4 in of the drive, and P = 37.5 lbf at the load point</em></p></div>

- **Fixed support:** zero displacement on all four side faces of the upper 0.4 in of the drive, which represents the socket gripping the drive.
- **Force:** $P = T/L = 600/16 = 37.5$ lbf applied to the end face of the beam in the +z direction, which bends the beam in the plane of its width $h$. In the CAD coordinate system, x runs along the handle, y is the thickness $b$ and z is the width $h$, which is different from the handout figure.
- **Everywhere else:** traction free.
- **Material:** Al 7349-T76511 for the whole part.

### Normal Stress Contours

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_stress_top.png" alt="Normal stress, top view" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Normal stress along the handle, top view</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_stress_side.png" alt="Normal stress, side view" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Normal stress, side view (tension face)</em></figcaption></figure></div>

<div style="display:flex; gap:16px; flex-wrap:wrap; margin:1.5em 0;"><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_stress_maxmin.png" alt="Location of maximum and minimum normal stress" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Global max and min are at the drive</em></figcaption></figure><figure style="flex:1; min-width:220px; margin:0; text-align:center;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_stress_drive.png" alt="Close up of max and min at drive corners" style="width:100%; height:260px; object-fit:contain;"><figcaption style="margin-top:6px; font-size:0.9em;"><em>Close up of the drive to head corners</em></figcaption></figure></div>

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_beam_probe.png" alt="Peak beam stress probe" style="max-width:85%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Peak stress in the beam is 22.8 ksi, just past the R 2.00 blend</em></p></div>

### FEM Results Summary

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Result</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Hand calculation</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">FEM</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Max normal stress (anywhere)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">n/a</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">70.0 ksi tension / −70.2 ksi compression, at the drive corners</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Peak stress in the beam</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">23.9 ksi</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">22.8 ksi</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Load-point deflection</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.03 in</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.14 in</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Sensitivity (δ/T)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.71 × 10⁻³ in per in-lbf</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.90 × 10⁻³ in per in-lbf</td></tr>
</table></div>

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-tjc252/assets/images/wrench_final_deformation.png" alt="Final design total deformation" style="max-width:100%; height:auto;"><p style="margin-top:6px; font-size:0.9em;"><em>Final design total deformation, 1.14 in at the load point</em></p></div>

The ±70 ksi maximum sits at the sharp corners where the drive meets the head, right next to the fixed support. Like the baseline, this is a stress singularity from the idealized fixed boundary and the sharp re-entrant corner, so it does not represent the real stress, and that joint would need its own detailed analysis in a real design. The stress that controls the handle design is the 22.8 ksi peak in the beam, which matches the hand calculation within 5%. The FEM deflection is 11% higher than my hand calculation because the hand model treats the head as perfectly rigid, which makes the hand calculation conservative.

Using the FEM beam stress, the final design meets every requirement:

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Requirement</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Target</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">FEM result</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Pass</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Load-point deflection</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">≥ 1.0 in</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.14 in</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">✓</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Static safety factor, 84 / 22.8</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">≥ 2</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">3.68</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">✓</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Crack growth safety factor, 25.2 / (1.12 × 22.8 × √(π·0.04))</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">≥ 2</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">2.78</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">✓</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fatigue safety factor, 38.0 / 22.8</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">≥ 1.5</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.67</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">✓</td></tr>
</table></div>

Compared to the baseline, the final design deflects about 2.4 times more (1.14 in vs. 0.467 in in FEM), so the wrench is much more sensitive and easier to read.

### Weight, Cost and Environmental Factors

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;"></th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Baseline (M42 steel)</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Final (Al 7349-T76511)</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Weight</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.04 lb</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.79 lb</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Material cost</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">6.26 USD</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">2.05 USD</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Recyclable</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Yes</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Yes (Granta lists 34% recycled content in current supply)</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Machinability</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Average</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Good (237 sfm machining speed)</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fresh water corrosion</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Acceptable</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Excellent</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Salt water corrosion</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">n/a</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Acceptable</td></tr>
</table></div>

The final weight comes from the CAD volume (7.67 in³) and the 7349 density, and the cost is raw material only. The final design is about 24% lighter and 67% cheaper in material than the baseline while being more than twice as sensitive. The one durability concern is that Granta rates 7349 as susceptible to stress corrosion cracking in chloride environments. A torque wrench is not under sustained load, so the risk is low, but I would anodize the handle to protect it.

---

## Reflection

**1. What other environmental, economic, safety or aesthetic factors would I consider in a design that I was going to manufacture and sell?**

- **Grip and usability:** the 0.34 in beam is too thin to hold comfortably, so a real wrench would need a rubber or polymer grip on a pivot at the load point so the force is always applied at $L$.
- **Interchangeable drive:** a removable, hardened steel socket head would let one handle work with different drive sizes and would be replaceable when it wears.
- **Corrosion and rust:** anodizing the aluminum and, if a steel socket head is used, preventing galvanic corrosion where the two metals touch, since the wrench will see water, oils and solvents in a shop.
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
2. MAE 3270 Fall 2026 lecture notes on fracture, fatigue and finite element analysis, Cornell University.
3. Ansys Granta EduPack 2026 R1, Level 3 database, including the *Aluminum, 7349, T6511* datasheet. ANSYS, Inc.
4. M. F. Ashby, *Materials Selection in Mechanical Design*, 5th ed., Butterworth-Heinemann, 2017.
5. F. P. Beer, E. R. Johnston, J. T. DeWolf and D. F. Mazurek, *Mechanics of Materials*, McGraw-Hill.
6. ANSYS Mechanical 2026 R1 (Student). ANSYS, Inc.
7. SOLIDWORKS. Dassault Systèmes.

---

<div style="background-color:#f7f8fa; border-left:4px solid #3a3f58; padding:12px 16px; border-radius:4px; margin:1em 0; font-size:0.93em;"><strong>Technologies used:</strong> MATLAB &nbsp;·&nbsp; Ansys Granta EduPack &nbsp;·&nbsp; SOLIDWORKS &nbsp;·&nbsp; ANSYS Mechanical</div>