---
layout: project
title: PlaneX - Aircraft Pitch Control Under Gusts
description: Modeled, controlled, and simulated an aircraft holding pitch attitude through a vertical wind gust (MAE 3260 System Dynamics)
image: /assets/images/section1_free_body_diagram.png
permalink: /projects/2026-PlaneX/
---

{% raw %}

<script>window.MathJax={tex:{inlineMath:[['\\(','\\)']],displayMath:[['\\[','\\]']]},svg:{fontCache:'global'}};</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg-full.js" defer></script>
<script type="module">import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.esm.min.mjs'; mermaid.initialize({startOnLoad:true, theme:'neutral'});</script>

<div style="background-color:#f7f8fa; border-left:4px solid #3a3f58; padding:14px 18px; border-radius:4px; margin:1.5em 0; font-size:0.97em; line-height:1.7;"><strong>MAE 3260 System Dynamics, Final Group Work.</strong> Topic of interest: autonomous aircraft holding pitch attitude under simple vertical gusts.<br><strong>Interactive simulation:</strong> <a href="https://planex-simulation-impulse.netlify.app/">planex-simulation-impulse.netlify.app</a></div>

---

## Abstract

We will study how an autonomous aircraft will hold its pitch attitude when affected by a vertical gust. We picked this as it parallels the autonomous cars studied in MAE 3260, while applying the similar tools to a system with lightly damped, oscillatory dynamics. We will linearize the longitudinal equations of motion about steady, level flight and use the short period approximation. This gives a low order model in angle of attack, pitch rate, and pitch angle. This is driven by elevator deflection using published stability derivatives for a light general aviation aircraft. A gust will be modeled as a change in angle of attack, applied either as a step or as a short sinusoid lasting a few cycles. The sinusoid's frequency will be swept near the short period natural frequency to show resonance. We will study the ODEs and TFs of the pitch dynamics, build block diagrams and a state space model, design feedback controllers, and simulate the whole system in MATLAB. We will then compare the open-loop and closed-loop responses to the same gust cases using settling time, peak pitch error and steady state error.

**MAE 3260 concepts used:** transfer functions, P control, ODE modeling for rotation, block diagram and feedback, state space, impulse response as an initial condition, controllability.

---

## 1. Systems and Assumptions

### 1.1 System Description

The system studied is an aircraft that must hold its pitch attitude after undergoing disturbance by a vertical wind gust. To keep the dynamics tractable while still ensuring accurate physics, the aircraft is modeled as a rigid uniform cylinder of mass $$m$$, length $$L$$, and radius $$R$$ that rotates about its center of gravity (CG), as shown in Figure 1. This model was chosen due to its similarity to a fuselage of a large passenger aircraft.

A gust acts as a vertical force at the nose, and the elevator produces a vertical force at the tail. As both forces act a distance $$L/2$$ from the CG, each creates a pitching moment about the CG. Pitch angle $$\theta$$ is defined as the angle between the horizontal axis and the cylinder's longitudinal axis.

<p align="center"><img src="/fa25-portfolio-tjc252/assets/images/section1_free_body_diagram.png" alt="Free-body diagram of the cylinder aircraft model" style="width:85%;"><br><em>Figure 1: Free-body diagram of cylinder aircraft model</em></p>

### 1.2 Assumptions

In order to isolate the system that is modelled, assumptions are necessary in order to properly define the dynamics. The following assumptions were made:

**Body and Mass Properties**

<ol start="1">
<li>Aircraft is a rigid, uniform solid cylinder with constant mass. The CG of this body lies at its geometric center.</li>
<li>The pitch moment of inertia about the CG is modeled as a solid cylinder about a transverse axis: \(I = m(3R^2 + L^2)/12\)</li>
</ol>

**Motion**

<ol start="3">
<li>Rotation only occurs in pitch about the fixed CG. Vertical plunge motion, changes in forward speed, as well as roll and yaw are neglected. This creates a planar problem.</li>
<li>Pitch angles remain small so the moment arm of each vertical force is \((L/2)\cos(\theta) = L/2\). This keeps a linear equation of motion.</li>
</ol>

**Forces and Moments**

<ol start="5">
<li>Gravity acts at the CG and creates no pitching moment. In cruise flight as modelled, lift balances weight so there is no net vertical acceleration.</li>
<li>Gust is modeled as an impulse force at the nose, \(F_g = J\,\delta(t)\) with \(J\) as the gust impulse in N·s.</li>
<li>Control Input is the elevator force \(F_e\) at the tail. It is defined positive downward and may take either sign. Its baseline controller is proportional: \(F_e = -K_p\theta\).</li>
<li>The elevator is an ideal actuator that delivers force instantaneously.</li>
<li>The aircraft has a natural pitch damping proportional to pitch rate. This produces a moment \(-c\,(d\theta/dt)\), with \(c = -M_q I\) and \(M_q &lt; 0\).</li>
<li>No aerodynamic restoring moment is included. Without control, the aircraft settles at a new pitch angle after a gust, so complete restoring stiffness comes from the controller.</li>
</ol>

**Initial Conditions**

<ol start="11">
<li>Aircraft begins in steady, trimmed cruise at zero angle of attack with \(\theta(0) = 0\) and \((d\theta/dt)(0) = 0\). Integration of the equation of motion across \(t = 0\) will show that the impulse gust is equivalent to a sudden change in pitch rate: \((d\theta/dt)(0) = JL/(2I)\)</li>
</ol>

---

## 2. Equations of Motion

By extension of Newton's Second Law, the external torques applied to an object are equal to its rotational moment of inertia (in this case, the moment of inertia of a solid cylinder about its center) multiplied by the external moments applied to the body. So, the general form of our governing equation is $$I\ddot{\theta} = \sum \tau_{ext}$$. We modeled our system with three $$\tau_{ext}$$ terms: the first is a damping term, meant to act as a simple drag model and represented by $$\tau = -c\dot{\theta}$$ where $$c$$ is the damping constant. The second external moment is the force of the upward wind gust: the model assumes that this force is applied directly upward at the nose of the aircraft (the leading edge), perpendicular to the (initially) horizontal plane, resulting in $$(L/2)F_g(t) = (L/2)J\,\delta(t)$$. And the final moment is the controlled elevator force, applied at the tail of the elevator. The force is $$-(L/2)F_e(t)$$, corresponding to a downward vertical force of variable magnitude. Summing all of those forces provides the governing ODE:

$$
I\ddot{\theta} = -c\dot{\theta} - \frac{L}{2}F_e(t) + \frac{L}{2}J\,\delta(t)
$$

---

## 3. Transfer Functions and Natural Response

**Governing ODE:**

$$
I\ddot{\theta} = -c\dot{\theta} - \frac{L}{2}F_e(t) + \frac{L}{2}F_g(t)
$$

where the elevator upward force and the wind upward impulse force are

$$
F_e(t) = K_p\big(R(t) - E(t)\big) = -K_p\,\theta(t), \qquad F_g(t) = J\,\delta(t)
$$

**Laplace transform** of $$I\ddot{\theta} + c\dot{\theta} = -\tfrac{L}{2}F_e(t) + \tfrac{L}{2}F_g(t)$$ with zero initial conditions:

$$
\begin{aligned}
I s^2\,\Theta(s) + c s\,\Theta(s) &= -\frac{L}{2}F_e(s) + \frac{L}{2}F_g(s) \\
I s^2\,\Theta(s) + c s\,\Theta(s) &= -\frac{L}{2}K_p\,\Theta(s) + \frac{L}{2}F_g(s) \\
\Theta(s)\left[I s^2 + c s + \frac{L}{2}K_p\right] &= \frac{L}{2}F_g(s) \\
\frac{\Theta(s)}{F_g(s)} = G(s) &= \frac{L/2}{I s^2 + c s + \frac{L}{2}K_p}
\end{aligned}
$$

**Standardize** to the second-order form:

$$
G(s) = \frac{\dfrac{L}{2I}}{s^2 + \dfrac{c}{I}s + \dfrac{L K_p}{2I}} = \frac{K\,\omega_n^2}{s^2 + 2\zeta\omega_n s + \omega_n^2}
$$

where

$$
\omega_n = \sqrt{\frac{L K_p}{2I}}, \qquad \zeta = \frac{c\sqrt{2}}{2\sqrt{I L K_p}}, \qquad K = \frac{1}{K_p}
$$

---

## 4. Controller Design

We designed and tested three different controllers: P, PD, and PID.

**P:**

$$
\begin{aligned}
F_e(t) &= K_p\, e(t) \\
\tau_{control}(t) &= \frac{L}{2} K_p\, e(t) \\
T_{control}(s) &= \frac{L}{2} K_p\, E(s) \\
K(s) &= \frac{T_{control}(s)}{E(s)} = \frac{L}{2} K_p
\end{aligned}
$$

This was the simplest to implement. As the gust was modeled as an impulse, we did not have to worry about steady state error. The only drawback with this controller is its inability to actively prevent oscillations. For there to be little to no oscillations for any given proportional gain, the magnitude of the gust would have to be in a certain range for the damping ratio to be close to one.

**PD:**

$$
\begin{aligned}
F_e(t) &= K_p\, e(t) + K_d \frac{de(t)}{dt} \\
\tau_{control}(t) &= \frac{L}{2}\left(K_p\, e(t) + K_d \frac{de(t)}{dt}\right) \\
T_{control}(s) &= \frac{L}{2}\left(K_p + K_d s\right) E(s) \\
K(s) &= \frac{T_{control}(s)}{E(s)} = \frac{L}{2}\left(K_p + K_d s\right)
\end{aligned}
$$

We found this to be the most suitable of the three controllers as the derivative term dampens the response and actively reduces oscillations. This effectively reduces the time to a non-oscillatory steady state and increases the range of impulses that the controller would have near non-oscillatory responses to.

**PID:**

$$
\begin{aligned}
F_e(t) &= K_p\, e(t) + K_d \frac{de(t)}{dt} + K_i \int e(t)\,dt \\
\tau_{control}(t) &= \frac{L}{2}\left(K_p\, e(t) + K_d \frac{de(t)}{dt} + K_i \int e(t)\,dt\right) \\
T_{control}(s) &= \frac{L}{2}\left(K_p + K_d s + \frac{K_i}{s}\right) E(s) \\
K(s) &= \frac{T_{control}(s)}{E(s)} = \frac{L}{2}\left(K_p + K_d s + \frac{K_i}{s}\right)
\end{aligned}
$$

We found that the added complexity of this controller was unnecessary. As the gust is only modeled as an impulse, there is no steady state error and thus not much need for an integral term. This also adds a potential danger of windup.

---

## 5. Block Diagram and State Space

### Control Input Only

To establish the baseline pitch dynamics of the aircraft, the system is first modeled strictly under the influence of the elevator control force ($$F_e$$). This isolates the relationship between the controller and the aircraft's pitch response, serving as the foundation for the feedback loop before environmental factors are introduced.

**State-space model** with $$x = \begin{bmatrix} \theta \\ \dot{\theta} \end{bmatrix}$$, $$u = F_e$$, $$y = \theta$$:

$$
\dot{x} = A x + B u, \qquad y = C x + D u
$$

$$
A = \begin{bmatrix} 0 & 1 \\ 0 & \dfrac{M_q}{I} \end{bmatrix}, \qquad
B = \begin{bmatrix} 0 \\ \dfrac{L}{2I} \end{bmatrix}, \qquad
C = \begin{bmatrix} 1 & 0 \end{bmatrix}, \qquad
D = \begin{bmatrix} 0 \end{bmatrix}
$$

or, if $$u = \tau_{control} = \tfrac{L}{2}F_e$$, then $$B = \begin{bmatrix} 0 \\ 1/I \end{bmatrix}$$.

<pre class="mermaid">
flowchart LR
    R(["R(s) reference input"]) -->|"+"| S1(("Σ"))
    S1 -->|"error e"| K["K(s) = L·Kp / 2"]
    K -->|"U(s)"| S2(("Σ"))
    D["D(s) = L·J / 2"] -->|"+"| S2
    S2 -->|"τ (control input)"| G["G(s) = 1 / (I s² + Mq s)"]
    G --> Y(["y (output)"])
    Y -->|"−"| S1
</pre>
<p align="center"><em>Figure 2: Closed-loop block diagram with control input only</em></p>

### With Gust Disturbance

Because the primary objective is to evaluate the aircraft's ability to maintain a level pitch attitude when subjected to environmental disturbances, the baseline model is expanded to incorporate a vertical wind gust ($$F_g$$). This models the gust as a secondary disturbance input, allowing us to analyze how effectively the closed-loop system rejects external forces.

**State-space model** with $$x = \begin{bmatrix} \theta \\ \dot{\theta} \end{bmatrix}$$, $$u = F_e$$, $$w = F_g$$, $$y = \theta$$:

$$
\dot{x} = A x + B_u u + B_w w, \qquad y = C x + D u
$$

$$
A = \begin{bmatrix} 0 & 1 \\ 0 & -\dfrac{c}{I} \end{bmatrix}, \qquad
B_u = \begin{bmatrix} 0 \\ -\dfrac{L}{2I} \end{bmatrix}, \qquad
B_w = \begin{bmatrix} 0 \\ \dfrac{L}{2I} \end{bmatrix}, \qquad
C = \begin{bmatrix} 1 & 0 \end{bmatrix}, \qquad
D = \begin{bmatrix} 0 \end{bmatrix}
$$

**Controllability:**

$$
\mathcal{C} = \begin{bmatrix} B_u & A B_u \end{bmatrix}, \qquad
A B_u = \begin{bmatrix} 0 & 1 \\ 0 & -\dfrac{c}{I} \end{bmatrix} \begin{bmatrix} 0 \\ -\dfrac{L}{2I} \end{bmatrix} = \begin{bmatrix} -\dfrac{L}{2I} \\ \dfrac{cL}{2I^2} \end{bmatrix}
$$

$$
\mathcal{C} = \begin{bmatrix} 0 & -\dfrac{L}{2I} \\ -\dfrac{L}{2I} & \dfrac{cL}{2I^2} \end{bmatrix}, \qquad
\det(\mathcal{C}) = 0\left(\frac{cL}{2I^2}\right) - \left(-\frac{L}{2I}\right)\left(-\frac{L}{2I}\right) = -\frac{L^2}{4I^2}
$$

$$\text{rank}(\mathcal{C}) = 2$$ and $$\det(\mathcal{C}) \neq 0$$, so the system is **fully controllable**.

<pre class="mermaid">
flowchart LR
    R(["R(s) reference input"]) -->|"+"| S1(("Σ"))
    S1 -->|"error e"| Cs["C(s)"]
    Cs -->|"Fe(s)"| Ne["−L/2"]
    Ne -->|"τe  +"| S2(("Σ"))
    Fg(["Fg(s)"]) --> Ng["L/2"]
    Ng -->|"τg  +"| S2
    S2 --> G["G(s) = 1 / (I s² + c s)"]
    G --> Y(["y (output)"])
    Y -->|"−"| S1
</pre>
<p align="center"><em>Figure 3: Closed-loop block diagram with gust disturbance</em></p>

---

## 6. Simulation Results

### 6.1 Simulation Methods

The equation of motion derived in Section 2 was solved in MATLAB with a fixed-step 4th order Runge-Kutta method [1]. The impulse gust is applied as an instant pitch-rate jump of $$JL/(2I) = 21.1°/\text{s}$$ at $$t_0$$. The same model powers an interactive website, [https://planex-simulation-impulse.netlify.app/](https://planex-simulation-impulse.netlify.app/), where the model can change through the gust force, aircraft properties and controller gains to visualize the response. Both tools use the parameters in Table 1 and give identical results.

<p align="center"><em>Table 1: Simulation parameters</em></p>

| Parameter | Symbol | Value |
|---|---|---|
| Mass | $$m$$ | 1000 kg |
| Length | $$L$$ | 8 m |
| Radius | $$R$$ | 0.6 m |
| Pitch moment of inertia | $$I = m(3R^2+L^2)/12$$ | 5423 kg·m² |
| Pitch damping derivative | $$M_q$$ | −2 s⁻¹ |
| Damping coefficient | $$c = -M_q I$$ | 10847 N·m·s/rad |
| Gust impulse | $$J$$ | 500 N·s |
| Gust time | $$t_0$$ | 1 s |
| Proportional gain | $$K_p$$ | 12000 N/rad |

### 6.2 Results

<p align="center"><img src="/fa25-portfolio-tjc252/assets/images/figure2_results_2x2.png" alt="Simulation results: pitch angle, pitch rate, elevator force and controller comparison" style="width:100%;"><br><em>Figure 4: Response to a 500 N·s impulse gust: (a) pitch angle, (b) pitch rate, (c) elevator force under P control, (d) comparison of P, PD and PID control.</em></p>

**Uncontrolled vs. Proportional Control**

Without control, the aircraft settles at a new pitch angle of 10.6°, as the model has no aerodynamic restoring moment (Fig. 4a). Pitch damping can only slow the rotation. With P control, $$\theta$$ will peak at 4.58° at $$t = 1.44$$ s (Figure 5), undershoots to −1.49° and lastly settles within 2% in 4.17 s. The gust raises the pitch up to 21.1°/s in both cases (Fig. 4b). The elevator mirrors $$\theta$$, with a max peak of 960 N in the upwards direction at the exact moment of maximum pitch (Fig. 4c). P control then moves the poles from 0 and −2 to $$-1.00 \pm 2.80j$$ (Fig. 5b).

<p align="center"><img src="/fa25-portfolio-tjc252/assets/images/figure3_snapshot_poles.png" alt="Cylinder at maximum pitch angle and pole locations" style="width:90%;"><br><em>Figure 5: (a) cylinder at maximum pitch angle; (b) open and closed loop pole locations</em></p>

**Controller Comparison**

In simulation, PD control ($$K_d = 2980$$ N·s/rad) performs the best as it cuts the peak from 4.58° to 3.23°, nearly eliminates the undershoot to −0.15°, and settles in 2.37 s instead of 4.17 s. This does have the tradeoff of a higher elevator force at the moment the gust hits (Fig. 4d). Integral action adds no benefit as an impulse leaves no lasting disturbance to correct. However, integral control would matter if there was a sustained disturbance, such as a constant updraft.

---

## 7. Discussion and Conclusion

Our model presents the traditional second order impulse response that we have seen in class before. The pitch damping provides an exponentially-decaying envelope in which the airplane oscillates sinusoidally until approaching a steady state value of zero. There, of course, is overshoot due to the nature of a proportional controller, but it overall is effective in quickly removing the impact of disturbance. The uncontrolled aircraft cannot recover from a gust, thus elevator feedback works to restore stiffness the model lacks. P control recovers in approximately 4 seconds, and PD is the most ideal choice for impulse gusts. A motivating continuation of this work would be optimizing conditions to find the fastest settling time and comparing its relative success to the performance of, say, an integral controller that removes overshoot and oscillations.

---

## References

[1] S. C. Chapra and R. P. Canale, *Numerical Methods for Engineers*, 8th ed. New York, NY, USA: McGraw-Hill Education, 2021, ch. 25.

{% endraw %}
