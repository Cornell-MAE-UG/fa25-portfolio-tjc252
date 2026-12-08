---
layout: project
title: Fluid-Mechanical Dissection
description: Venturi carburetor analysis of a Honda 4-stroke string trimmer (Fall 2026)
image: /assets/images/fmd-venturi-pic-animation.png
permalink: /projects/2026-Fluid-Mechanical-Dissection/
---

{% raw %}

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js" async></script>

<div style="background-color:#f7f8fa; border-left:4px solid #3a3f58; padding:14px 18px; border-radius:4px; margin:1.5em 0; font-size:0.97em; line-height:1.7;">
<strong>Course:</strong> MAE 3230 Fluid Mechanics, Cornell University (Fall 2026)<br>
<strong>Team Magic:</strong> Hayden Bergschneider, Bennett Wehibe, Joaquin Perez, Trevor Crouse, Ethan Moger<br>
<strong>My role:</strong> Venturi animation (MATLAB), venturi theory and modeling assumptions, fuel-speed derivation, choke/throttle and primer-system analysis
</div>

---

## Overview

Our team took apart a Honda four-stroke string trimmer and explained the fluid mechanics that make it run. Of the many flow components in the engine, we focused our analysis on the **venturi in the carburetor**, the part that meters fuel into the incoming air without any moving parts.

Starting only from caliper measurements of the engine and an assumed operating speed of 7000 RPM, we worked along two streamlines (one for air, one for fuel) to predict the air speed at the venturi throat, the suction pressure it creates, the speed at which fuel is drawn into the airstream, and finally the engine's air-fuel ratio (AFR). We then checked every modeling assumption against Mach and Reynolds numbers and compared the predicted AFR to the typical value for gasoline engines.

<p align="center">
  <img src="/fa25-portfolio-tjc252/assets/images/fmd-trimmer.jpg" alt="Honda four-stroke trimmer before dissection" style="max-width:45%; border-radius:6px;">
</p>
<p align="center"><em>The Honda four-stroke trimmer we dissected.</em></p>

---

## How the Trimmer Works

1. **Carburetor:** air is pulled through the venturi, where it picks up fuel and mixes with it.
2. **Cylinder:** the air-fuel mixture enters the cylinder, where a spark ignites it and drives the piston.
3. **Crankshaft and flywheel:** the piston turns the crankshaft and the flywheel. Magnets on the flywheel pass the ignition coil to fire the next spark, its impeller blades and volute blow cooling air over the engine, and its rotational inertia smooths out the motion between power strokes.
4. **Cutting head:** the crankshaft drives the head that cuts the grass, while the exhaust gases leave through the top of the cylinder.

---

## Dissection Video

The video below documents our teardown of the trimmer into its major components: the carburetor, piston, crankshaft, flywheel and cutting head.

<video controls preload="metadata" style="width:100%; border-radius:6px; margin:1em 0;">
  <source src="/fa25-portfolio-tjc252/assets/images/fmd-dissection.mp4" type="video/mp4">
  Your browser does not support embedded video.
</video>
<p align="center"><a href="https://www.youtube.com/watch?v=_yzMNhmpTUE" target="_blank">▶ Watch the dissection video on YouTube</a></p>

---

## How a Venturi Works

A venturi is a tube that narrows to a **throat** and then widens again. Because the same mass of air must pass every cross section each second, the air has to **speed up** where the tube is narrow (continuity). By conservation of mechanical energy, that faster air has a **lower static pressure** (Bernoulli). In a carburetor, the fuel jet opens into the throat. The low throat pressure, compared with the atmospheric pressure on the fuel bowl, pushes fuel up into the airstream.

This approach is simple, cheap to manufacture and has no moving parts, which is why it is used in small engines like this one.

<p align="center">
      <video autoplay loop muted playsinline preload="auto" style="max-width:85%; width:100%; border-radius:6px;">
    <source src="/fa25-portfolio-tjc252/assets/images/fmd-venturi-animation.mp4" type="video/mp4">
  </video>
</p>
<p align="center"><em>MATLAB animation I wrote for the video: wavefronts bunch together and speed up through the throat, then spread out again in the diffuser.</em></p>

<details style="margin:1em 0; border:1px solid #d0d0d0; border-radius:4px; background:#fafafa; padding:8px 12px;">
<summary style="cursor:pointer;"><strong>MATLAB code:</strong> venturi flow animation (venturi.m)</summary>
<pre style="background:#f5f5f5; border:1px solid #d0d0d0; border-radius:4px; padding:12px 14px; margin:8px 0 0 0; font-family:Consolas, 'Courier New', monospace; font-size:0.82em; line-height:1.45; overflow-x:auto; max-height:480px; overflow-y:auto; color:#000;"><span style="color:#228B22;">% AI Used to help animate and record video and make code visually appealing</span>
<span style="color:#228B22;">%</span>
<span style="color:#228B22;">% Basic venturi flow animation: lines of tracer particles enter on the left,</span>
<span style="color:#228B22;">% get squeezed through the throat, and bend into arcs because the flow is</span>
<span style="color:#228B22;">% faster in the middle of the channel than near the walls.</span>
<span style="color:#228B22;">% Colour = local speed (green slow -&gt; red fast).</span>
<span style="color:#228B22;">%</span>
<span style="color:#228B22;">% 2D channel, continuity:  U(x) = Q / (2*h(x))</span>
<span style="color:#228B22;">% velocity profile:        u = U(x)*(n+1)/n*(1 - |eta|^n),  eta = y/h(x)</span>
<span style="color:#228B22;">% particles follow streamlines, so each keeps its eta as it moves.</span>
clear; close all; clc;
<span style="color:#228B22;">%% settings</span>
L      = 5;        <span style="color:#228B22;">% channel length</span>
H      = 1;        <span style="color:#228B22;">% inlet half-height</span>
xc     = 2.2;      <span style="color:#228B22;">% throat location</span>
D      = 0.6;      <span style="color:#228B22;">% bump depth -&gt; throat half-height = H - D</span>
W      = 1.1;      <span style="color:#228B22;">% half-length of the contraction</span>
Q      = 2;        <span style="color:#228B22;">% flow rate (per unit depth)</span>
nPer   = 110;       <span style="color:#228B22;">% particles per line</span>
nBurst = 5;        <span style="color:#228B22;">% lines per burst</span>
gapIn  = 0.06;     <span style="color:#228B22;">% time between lines in a burst</span>
gapOut = 0.55;     <span style="color:#228B22;">% time between bursts</span>
dt     = 0.02;     <span style="color:#228B22;">% time step per frame</span>
nProf  = 3;        <span style="color:#228B22;">% velocity profile exponent (2 = parabolic, higher = flatter)</span>
saveVideo = <span style="color:#0000FF;">true</span>; <span style="color:#228B22;">% true -&gt; writes venturi.mp4</span>
<span style="color:#228B22;">%% geometry</span>
h = @(x) H - D*(1 + cos(pi*(x - xc)/W))/2 .* (abs(x - xc) &lt; W);   <span style="color:#228B22;">% smooth bump on both walls</span>
xw = linspace(0, L, 600);
hw = h(xw);
<span style="color:#228B22;">%% figure</span>
fig = figure(<span style="color:#A020F0;">'Color'</span>,<span style="color:#A020F0;">'w'</span>,<span style="color:#A020F0;">'Position'</span>,[100 200 1074 438]);
ax = axes(<span style="color:#A020F0;">'Parent'</span>,fig,<span style="color:#A020F0;">'Position'</span>,[0.01 0.02 0.98 0.96]); hold(ax,<span style="color:#A020F0;">'on'</span>);
plot(ax, xw,  hw, <span style="color:#A020F0;">'Color'</span>,[0.35 0.35 0.35], <span style="color:#A020F0;">'LineWidth'</span>,1);
plot(ax, xw, -hw, <span style="color:#A020F0;">'Color'</span>,[0.35 0.35 0.35], <span style="color:#A020F0;">'LineWidth'</span>,1);
plot(ax, [0 0 L L], [-H H H -H], <span style="color:#A020F0;">'Color'</span>,[0.35 0.35 0.35]);   <span style="color:#228B22;">% box ends</span>
axis(ax,<span style="color:#A020F0;">'equal'</span>); axis(ax,<span style="color:#A020F0;">'off'</span>);
xlim(ax,[0 L]); ylim(ax,[-H H]);
<span style="color:#228B22;">% green -&gt; yellow -&gt; red</span>
cmap = [linspace(0.2,1,64)' linspace(0.85,0.9,64)' 0.1*ones(64,1);
        ones(64,1) linspace(0.9,0.1,64)' 0.05*ones(64,1)];
colormap(ax, cmap);
pk   = (nProf+1)/nProf;            <span style="color:#228B22;">% centreline / mean velocity</span>
Umax = pk*Q/(2*min(hw));          <span style="color:#228B22;">% fastest speed (throat centreline)</span>
caxis(ax, [0.2 0.9]*Umax);
hp = scatter(ax, nan, nan, 5, nan, <span style="color:#A020F0;">'filled'</span>);
<span style="color:#228B22;">%% particles</span>
px  = [];  eta = [];
etaLine = linspace(-0.94, 0.94, nPer);
tNext = 0;  k = 0;  t = 0;
<span style="color:#0000FF;">if</span> saveVideo
    vw = VideoWriter(<span style="color:#A020F0;">'venturi.mp4'</span>,<span style="color:#A020F0;">'MPEG-4'</span>); vw.FrameRate = 30; open(vw);
<span style="color:#0000FF;">end</span>
<span style="color:#0000FF;">while</span> ishandle(fig)
    <span style="color:#228B22;">% release a new line of particles</span>
    <span style="color:#0000FF;">if</span> t &gt;= tNext
        px  = [px,  zeros(1,nPer)];
        eta = [eta, etaLine];
        k = k + 1;
        <span style="color:#0000FF;">if</span> mod(k, nBurst) == 0, tNext = t + gapOut; <span style="color:#0000FF;">else</span>, tNext = t + gapIn; <span style="color:#0000FF;">end</span>
    <span style="color:#0000FF;">end</span>
    <span style="color:#228B22;">% move: u from continuity + parabolic profile</span>
    hx = h(px);
    U  = Q ./ (2*hx);
    u  = pk*U.*(1 - abs(eta).^nProf);
    px = px + u*dt;
    <span style="color:#228B22;">% drop particles that left the channel</span>
    keep = px &lt; L;
    px = px(keep);  eta = eta(keep);
    <span style="color:#228B22;">% y follows the streamline; speed includes the vertical component</span>
    hx  = h(px);
    py  = eta.*hx;
    dhdx = (h(px + 1e-3) - h(px - 1e-3))/2e-3;
    u   = pk*Q./(2*hx).*(1 - abs(eta).^nProf);
    spd = u.*sqrt(1 + (eta.*dhdx).^2);
    set(hp, <span style="color:#A020F0;">'XData'</span>,px, <span style="color:#A020F0;">'YData'</span>,py, <span style="color:#A020F0;">'CData'</span>,spd);
    drawnow;
    pause(1/60);
    <span style="color:#0000FF;">if</span> saveVideo, writeVideo(vw, getframe(fig)); <span style="color:#0000FF;">end</span>
    t = t + dt;
    <span style="color:#0000FF;">if</span> saveVideo &amp;&amp; t &gt; 6, <span style="color:#0000FF;">break</span>; <span style="color:#0000FF;">end</span>
<span style="color:#0000FF;">end</span>
<span style="color:#0000FF;">if</span> saveVideo, close(vw); <span style="color:#0000FF;">end</span></pre>
</details>

### Modeling Assumptions and What They Mean

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Assumption</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Why it is reasonable here</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Where it breaks down</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>Incompressible</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Mach number is below 0.3, so the density changes by less than about 5%</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Would fail at much higher engine speeds or flow rates</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>Inviscid</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;">At high Reynolds number, inertial forces dominate viscous forces in the core flow</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fails inside the thin boundary layer at the walls, and in the very small fuel jet</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>Steady (Reynolds-averaged)</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Turbulent flow fluctuates, but its time-averaged velocity can be treated as steady</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Ignores the turbulent fluctuations themselves</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>Quasi-steady</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Intake is pulsed (every other revolution), but steady equations are applied using the average flow rate</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">Loses the peaks and dips within each intake stroke</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;"><strong>Horizontal venturi</strong></td><td style="border:1px solid #c8ccd4; padding:6px 12px;">The height change across the carburetor is negligible, so the gravity terms cancel</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">–</td></tr>
</table></div>

These assumptions introduce small errors, but they do not significantly change the pressure difference that the venturi relies on, which is the quantity that controls fueling.

### Measured Dimensions

<p align="center">
  <img src="/fa25-portfolio-tjc252/assets/images/fmd-venturi-dimensions.png" alt="Venturi sketch with streamlines and measured dimensions" style="max-width:55%; border-radius:6px;">
</p>

<div style="overflow-x:auto; margin:1em 0;"><table style="border-collapse:collapse; font-size:0.93em;">
<tr><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Quantity</th><th style="border:1px solid #c8ccd4; padding:6px 12px; background:#eef0f4; text-align:left;">Value</th></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Throat diameter \(D^*\)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">9.64 mm</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Exit diameter \(D_{exit}\)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">12.08 mm</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Cylinder bore \(D_{cyl}\)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">34.86 mm</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Cylinder length</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">54.43 mm</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fuel injector diameter \(D_{inj}\)</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">0.45 mm</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Air density / viscosity</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">1.204 kg/m³ / 1.81×10⁻⁵ Pa·s</td></tr>
<tr><td style="border:1px solid #c8ccd4; padding:6px 12px;">Fuel density / viscosity</td><td style="border:1px solid #c8ccd4; padding:6px 12px;">750 kg/m³ / 5.3×10⁻⁴ Pa·s</td></tr>
</table></div>

We followed two streamlines through the carburetor: **air** from the venturi inlet, through the throat and out the exit, and **fuel** from the float bowl, up the fuel line, and out of the jet at the throat.

---

## Venturi Analysis

### 1. Air Speed at the Venturi Exit

The engine is a four-stroke, so it takes in one cylinder volume every **two** revolutions. Combining the swept volume with the intake rate gives the volume flow rate, and dividing by the exit area gives the exit speed:

$$
Q = \Delta V \cdot \frac{\omega}{4\pi}, \qquad \Delta V = \frac{\pi D_{cyl}^2}{4}L \qquad\Longrightarrow\qquad \bar{U}_{exit} = \frac{Q}{A_{exit}} = \frac{\omega\, D_{cyl}^2\, L}{4\pi\, D_{exit}^2}
$$

With $$\omega = 7000$$ RPM $$= 733$$ rad/s and the stroke $$L$$ approximated as half the cylinder length:

$$
\bar{U}_{exit} = \frac{(733)(0.03486)^2(0.05443/2)}{4\pi\,(0.01208)^2} = \boxed{13.22 \text{ m/s}}
$$

<p align="center">
  <img src="/fa25-portfolio-tjc252/assets/images/fmd-exit-speed.png" alt="Exit-speed calculation and caliper measurements" style="max-width:90%; border-radius:6px;">
</p>
<p align="center"><em>Exit-speed calculation with caliper measurements of the carburetor and cylinder.</em></p>

### 2. Checking Incompressibility

The flow can be treated as incompressible if the density changes by less than 5%. The isentropic relation shows that this holds for $$M \lesssim 0.3$$:

$$
a = \sqrt{\gamma R T} = \sqrt{(1.4)(287)(293)} = 343 \text{ m/s}, \qquad M_{exit} = \frac{13.22}{343} = 0.039, \qquad M^* = 0.06
$$

Both are well below 0.3, so the incompressible assumption holds.

### 3. Air Speed at the Throat

With constant density, continuity between the throat and the exit gives:

$$
\rho U^* A^* = \rho\, \bar{U}_{exit} A_{exit} \quad\Longrightarrow\quad U^* = \bar{U}_{exit}\left(\frac{D_{exit}}{D^*}\right)^2 = 13.22\left(\frac{12.08}{9.64}\right)^2 = \boxed{20.76 \text{ m/s}}
$$

### 4. Pressure at the Throat

We applied Bernoulli along the air streamline from the inlet, where the air starts at rest ($$U_{in} \approx 0$$) and atmospheric pressure, to the throat. The gravity terms cancel because the venturi is horizontal:

$$
P^* = P_{atm} - \tfrac{1}{2}\rho_{air}\,{U^*}^2 = 101{,}325 - \tfrac{1}{2}(1.204)(20.76)^2 = \boxed{101{,}066 \text{ Pa}}
$$

The suction is only about **259 Pa** (0.26% of an atmosphere), but that is enough to drive the fuel.

### 5. Fuel Speed into the Throat

<p align="center">
  <img src="/fa25-portfolio-tjc252/assets/images/fmd-trevor-fuel-speed.jpg" alt="Trevor presenting the fuel-speed derivation at the chalkboard" style="max-width:85%; border-radius:6px;">
</p>
<p align="center"><em>Presenting the fuel-speed derivation at the chalkboard.</em></p>

The second streamline starts at the free surface of the fuel in the float bowl and ends at the jet exit in the throat. I made two assumptions:

- The fuel in the bowl is essentially at rest ($$U_f \approx 0$$), and the bowl is vented, so it sits at $$P_{atm}$$.
- The height difference between the fuel surface and the jet is small enough that the gravity terms can be dropped.

Applying Bernoulli along this streamline:

$$
P_{atm} + \tfrac{1}{2}\rho_{fuel}\,U_f^{\,2} = P^* + \tfrac{1}{2}\rho_{fuel}\,{U_f^*}^2
\quad\Longrightarrow\quad
U_f^* = \sqrt{\frac{2\,(P_{atm} - P^*)}{\rho_{fuel}}} = \sqrt{\frac{2\,(101{,}325 - 101{,}066)}{750}} = \boxed{0.831 \text{ m/s}}
$$

Because the pressure difference driving the fuel is exactly the dynamic pressure of the air at the throat, the two results combine into one useful relation:

$$
U_f^* = U^*\sqrt{\frac{\rho_{air}}{\rho_{fuel}}} \approx 0.04\,U^*
$$

The fuel moves about 25 times slower than the air because it is about 600 times denser. This relation also explains how the throttle behaves (see below).

### 6. Air-Fuel Ratio

The AFR is the air mass flow divided by the fuel mass flow:

$$
\text{AFR} = \frac{\dot m_{air}}{\dot m_{fuel}} = \frac{\rho_{air}\,U^*\,A^*}{\rho_{fuel}\,U_f^*\,A_{inj}} = \frac{(1.204)(20.76)\,(0.00964)^2}{(750)(0.832)\,(0.00045)^2} = \boxed{18.39}
$$

Typical gasoline engines run at about 14.7. Our estimate is in a reasonable range but somewhat lean. The likeliest cause is the injector diameter: at 0.45 mm it was the hardest dimension to measure, and the AFR scales with $$1/D_{inj}^2$$, so a small measurement error has a large effect.

### 7. Reynolds Number

Because the mixture is mostly air, we took its viscosity as that of air and its density as:

$$
\rho_{mix} = \rho_{air}\left(1 + \frac{1}{\text{AFR}}\right) = 1.27 \text{ kg/m}^3, \qquad
Re_D = \frac{\rho_{mix}\,\bar U_{exit}\,D_{exit}}{\mu_{air}} = \frac{(1.27)(13.22)(0.01208)}{1.81\times10^{-5}} = \boxed{11{,}205}
$$

This is far above the turbulent threshold of about 4000. Inertial forces therefore dominate viscous forces, which supports the inviscid assumption in the core flow. Turbulence is also desirable in this case, because it breaks the fuel into small droplets and mixes it evenly with the air.

---

## Choke, Throttle and Primer System

These analyses were also completed but are not covered in the video.

**Throttle.** The throttle plate sets how much air flows, which sets the throat velocity $$U^*$$. Opening it raises $$U^*$$, deepens the throat suction and pulls more fuel through the jet. Because $$U_f^* \propto U^*$$, the AFR reduces to:

$$
\text{AFR} = \sqrt{\frac{\rho_{air}}{\rho_{fuel}}}\left(\frac{D^*}{D_{inj}}\right)^2
$$

This depends only on geometry and densities, not on throttle position. Air and fuel flow rise together, so the mixture stays proportional across the throttle range.

**Choke.** The choke restricts the inlet itself, so the engine's suction creates a strong vacuum across the whole venturi. In this case the pressure drop comes from the restriction, not from the flow speeding up, so the steady inviscid Bernoulli model no longer applies. The result is a lot of fuel relative to air, the rich mixture needed for a cold start. The choke is what actually changes the AFR.

**Primer bulb.** The primer purges air from the fuel system before a start:

- **Squeeze:** air in the bulb is pushed out through the outlet check valve and the return line into the tank.
- **Release:** the bulb springs back and pulls fuel from the metering chamber through the inlet check valve. That draws fresh fuel from the tank through the supply line, pump and inlet needle to refill the chamber.

<p align="center">
  <img src="/fa25-portfolio-tjc252/assets/images/fmd-primer-system.png" alt="Primer bulb fuel system diagram" style="max-width:70%; border-radius:6px;">
</p>
<p align="center"><em>Primer-system flow paths: supply line, pump, metering chamber, check valves and return line.</em></p>

---

## Design Takeaways

- **Turbulence helps mixing.** If the venturi flow were laminar ($$Re_D < 2300$$), the fuel would not break into fine droplets, the mixture would be uneven, and the laminar boundary layer would separate earlier, causing a larger separation bubble and more losses.
- **The fuel jet is tiny for a reason.** Fuel is about 600 times denser than air, so only a very small area is needed to meter the right mass of fuel. A larger jet would run the engine rich.
- **The smallest passage is the least ideal.** The flow in the 0.45 mm fuel line is laminar ($$Re \approx 530$$), and a pipe-friction estimate gives viscous losses that are not negligible compared with the ~260 Pa venturi suction. This is the weakest assumption in our model, and it means the true fuel speed is lower than the inviscid prediction. Making the jet smaller would increase these losses further, so the jet size has to balance fuel metering against line losses.

---

## Analysis Video

<video controls preload="metadata" style="width:100%; border-radius:6px; margin:1em 0;">
  <source src="/fa25-portfolio-tjc252/assets/images/fmd-video.mp4" type="video/mp4">
  Your browser does not support embedded video.
</video>
<p align="center"><a href="https://www.youtube.com/watch?v=FpWZRgsAMmM" target="_blank">▶ Watch the analysis video on YouTube</a></p>

---

## My Contributions vs. the Team

This was a five-person project. Here is the work I did myself:

- **Venturi animation:** wrote the MATLAB script that generates the venturi flow animation used in the video and on this page.
- **Venturi theory and assumptions:** wrote and presented the venturi overview, explaining how continuity and conservation of mechanical energy produce the throat pressure drop, and what each modeling assumption means and where it fails.
- **Fuel-speed derivation:** set up the fuel streamline from the float bowl to the throat, applied Bernoulli, and derived the 0.831 m/s fuel speed, which I presented at the chalkboard in the video.
- **Choke, throttle and primer analysis:** analyzed how the choke and throttle affect venturi suction and AFR, and mapped the primer bulb's flow paths. This work is in the slide deck but not in the video.

My teammates led the teardown and the flywheel and vibration sections, the exit-speed and Mach-number analysis, the throat speed and pressure calculations, and the AFR, Reynolds number and design-alternatives discussion. I reviewed the full analysis chain so that my fuel-speed result fit into it, but those calculations were not mine.

---

## What I Learned

- **Small pressure differences do real work.** A 259 Pa suction, about only a quarter of a percent of atmospheric pressure, is enough to meter fuel into a running engine. Seeing that throughout this dissection made the idea of Bernoulli concrete for me in a way homework problems had not.
- **Assumptions must be checked, not just stated.** We did not simply assume incompressible, inviscid flow. Like true engineers would do, we checked the Mach and Reynolds numbers to justify it, and we identified the fuel jet as the place where the inviscid model breaks down.
- **Simple models can be used to explain design choices.** Combining the two Bernoulli streamlines showed why a carburetor holds its AFR across the throttle range and why it needs a separate choke for cold starts. A few lines of algebra explained a design decision. This may not be the entire system, but this model allows us to analyze it extremely closely regardless.
- **Measurement uncertainty matters.** Our lean AFR result traced back to the smallest, difficult to measure dimension. That is a similar error propagation I use as a part of my project team to watch for flight charactistic errors.

{% endraw %}