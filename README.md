## Salut, Matei here, 👋 <!-- optionally: Hi, I'm <your name> -->

<!-- One or two lines about you: your role or field (e.g. control / mechatronics / aerospace engineer), what you're looking for, and how to reach you (LinkedIn link). -->

I build cool engineering tools in my spare time for **vehicle dynamics, control and system identification**: physics models, controller design and the verification that the numbers are right.

---

### 🛩️ Current project: Dynamics Workbench

**From physical parameters to a verified controller, in the browser.** Pick a vehicle (aircraft, multirotor drone, road vehicle, inverted pendulum/crane or electric drivetrain), enter its physical data, and the workbench derives the linear state-space model. From there it designs and tests controllers, identifies the plant from noisy experiments, and analyses what actuator nonlinearities do to the loop. A shaded 3D model flies the response.

![Dynamics Workbench: parameter sheet and 3D model](img/hero.png)

<table>
<tr>
<td width="50%"><img src="img/nonlinear.png" alt="Nonlinear analysis: describing function, circle and Popov criteria"><br><sub><b>Nonlinear analysis.</b> An inverted pendulum with a saturating motor: the describing function predicts an unstable limit cycle (a stability threshold), and the circle/Popov criteria explain why global stability is impossible.</sub></td>
<td width="50%"><img src="img/region-of-attraction.png" alt="Region of attraction: Lyapunov estimate over a grid of nonlinear simulations"><br><sub><b>Region of attraction.</b> A guaranteed Lyapunov ellipsoid drawn over 169 simulations of the exact nonlinear cart-pole.</sub></td>
</tr>
<tr>
<td width="50%"><img src="img/identification.png" alt="System identification: ARX and output-error models, spectral estimate, residual tests"><br><sub><b>System identification.</b> PRBS experiment on a two-mass drivetrain; ARX vs output-error models against the spectral estimate, with residual whiteness and cross-correlation tests (93.5 % validation fit).</sub></td>
<td width="50%"><img src="img/robust-control.png" alt="LQR, LQG and H-infinity controllers flown in turbulence"><br><sub><b>Robust control.</b> LQR, LQG, LQG/LTR and H∞ controllers flown in Dryden turbulence with sensor noise, input limits and a sampled controller.</sub></td>
</tr>
</table>

**What's inside**

| Area | Methods |
|---|---|
| Modelling | Linearised rigid-body dynamics for 5 vehicle classes, 20 presets; aircraft aerodynamics from geometry (VLM / DATCOM-style); exact Lagrangian cart-pole |
| Control design | LQR with Bryson scaling, LQG, LQG/LTR, H∞ state and output feedback; gain, phase and delay margins |
| Robustness | Dryden turbulence, gusts, sensor noise, input limits, sampling and delay; Monte Carlo over parameter uncertainty |
| System identification | PRBS / multisine / chirp experiments, open and closed loop; Welch spectral estimate with coherence; ARX (QR), output error (multi-start Levenberg–Marquardt), two-stage method for closed-loop data; residual tests |
| PID autotuning | Maximum integral gain subject to a sensitivity-peak limit, restricted to the band where the model matches the data, then verified on the true plant |
| Nonlinear analysis | Lur'e systems; describing functions for saturation, dead zone, backlash and quantiser, with Loeb stability; circle and Popov criteria; Lyapunov regions of attraction; exact piecewise-affine simulation with sliding-mode handling for stiff loops |

**How it's engineered**
- **Verified numerics:** 27 automated tests against closed-form results, for example LQR gain 1 + √2, the describing function of a known limit cycle, circle/Popov sectors, energy conservation of the nonlinear crane, and linearisation matching the model.
- **Run as releases:** each release has a written plan with acceptance criteria, a test report, defects found and fixed, and a changelog.
- **Two implementations:** a dependency-free JavaScript web app, and a Python package (numpy/scipy/matplotlib) that mirrors the modelling and control core, checked number for number against the web app on all 20 presets.

**Stack:** JavaScript (no frameworks, single-page app with a custom 3D renderer and plotting), Python (numpy, scipy, matplotlib).

*The source code is private; a demo and the code are available on request.*

---

<!-- Optional: add more projects here as they come, e.g.
### 🔧 Next project
One-line pitch, one screenshot, three bullets.
-->

<!-- Contact line, e.g.: 📫 [LinkedIn](https://www.linkedin.com/in/<you>) -->
