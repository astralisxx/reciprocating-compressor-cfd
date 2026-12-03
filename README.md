# Reciprocating compressor CFD

Transient 3-D CFD of the first-stage cylinder of a high-pressure reciprocating nitrogen booster,
run as a single stage from 40 to 140 bar at 75 rpm. This is the numerical part of my MSc thesis at
the Middle East Technical University (2026), done in collaboration with Logos Kimya, whose YB690
booster is the machine studied.

## Introduction

https://github.com/user-attachments/assets/8161fb83-d31f-487a-8c43-41e7d62bef4b

<p align="center"><em>One compression cycle: the dynamic mesh, then pressure and velocity on the cut plane.</em></p>

## The problem

Spring-loaded ball check valves on the suction and discharge ports open and close on the pressure
difference across them. At these pressures the gas is far from ideal, heat exchange with the
cylinder wall matters, and the delivered flow depends on how the valves move. The CFD resolves the
in-cylinder flow and pressure fields that a 0-D model can only average.

## What I did

- Dynamic mesh that follows the piston motion through the full cycle.
- Transient pressure-based PISO solver in ANSYS Fluent, with k-omega SST turbulence.
- Peng-Robinson real-gas nitrogen.
- Check-valve dynamics and wall heat transfer coupled through C user-defined functions.
- Validation by the cycle-averaged inlet-versus-outlet mass balance, with the P-V diagram
  cross-checked against the 0-D model.

<p align="center">
  <img src="media/cfd-mesh.gif" alt="Dynamic mesh of the cylinder as the piston moves" width="80%">
  <br><em>The dynamic mesh over one crank revolution, following the piston.</em>
</p>

<p align="center">
  <img src="media/cfd-domain-mesh.png" alt="Computational domain and mesh" width="100%">
  <br><em>Computational domain and mesh.</em>
</p>

## Results

<p align="center">
  <img src="media/cfd-velocity.gif" alt="Velocity magnitude on the cut plane over the cycle" width="100%">
  <br><em>Velocity magnitude on the cut plane over one crank revolution (blue low, red high).</em>
</p>

<p align="center">
  <img src="media/cfd-fig8-pressure.png" alt="Pressure contours at selected crank angles" width="100%"><br>
  <img src="media/cfd-fig10-velocity.png" alt="Velocity contours at selected crank angles" width="100%">
  <br><em>Pressure and velocity on the cut plane at selected crank angles.</em>
</p>

## Conclusions

- In every phase of the cycle the in-cylinder pressure varies by less than 1 % across the domain, which supports the uniform-pressure assumption of the 0-D model.
- The CFD closes the cycle-averaged suction-versus-discharge mass balance to within 1.2 %.
- CFD and 0-D model agree on peak pressure within 0.2 bar and on both valve-opening angles within 5° of crank angle, so the shared valve sub-models are implemented consistently.
- The CFD delivers about 37 % more gas than the 0-D model, mainly because heat exchange stays in the wall boundary layer and the residual gas re-expands more steeply.
- Delivered mass flow is the output most sensitive to how the sub-models are implemented; the CFD adds value mainly for local features, such as jets in the valve passages, that a 0-D model cannot resolve.

## Two-stage extension

The case was later rebuilt in OpenFOAM and extended to the whole two-stage machine, from 40 to 690 bar,
with the four check-valve bodies and the interstage pipe resolved in 3-D. It is compared cycle by cycle
with the two-stage digital twin of the same machine, which makes the same modelling choices, so the
differences come from what the 3-D model resolves.

<p align="center">
  <img src="media/twostage-pressure.gif" alt="Pressure in the whole two-stage machine over one cycle" width="100%">
  <br><em>Pressure over one cycle: stage 1, the interstage pipe and stage 2.</em>
</p>

<p align="center">
  <img src="media/twostage-temperature.gif" alt="Temperature in the whole two-stage machine over one cycle" width="100%">
  <br><em>Temperature over the same cycle: the hot gas delivered by stage 1 moves along the pipe as a plug and cools.</em>
</p>

<p align="center">
  <img src="media/twostage-velocity-stage1.gif" alt="Velocity magnitude on the stage-1 mid-plane" width="49%">
  <img src="media/twostage-velocity-stage2.gif" alt="Velocity magnitude on the stage-2 mid-plane" width="49%">
  <br><em>Velocity magnitude on the mid-plane of stage 1 (left) and stage 2 (right): the suction and discharge jets through the riser.</em>
</p>

- The zone pressures follow the digital twin to about a bar, and the pressure is uniform along the
  interstage pipe except for a short wave after each delivery; the temperature along the pipe is not uniform.
- Resolving the gas film near the cylinder wall lowers the effective heat loss of the first stage, so its
  gas runs hotter and it draws about 16 % more gas than the lumped model predicts.
- The results shown are from the second cycle after the twin's state; the first stage is close to
  periodic, while the second stage is still settling.

## Related work

The valve and wall heat-transfer inputs are characterised in [High-pressure check valves](https://github.com/astralisxx/check-valve-cfd)
and [Compressor heat transfer](https://github.com/astralisxx/compressor-heat-transfer); the 0-D model runs inside the
[LOGOS-YB690 Booster](https://github.com/astralisxx/logos-yb690-booster) simulator. Earlier 2-D CFD model:
[ICCHMT 2025 paper](https://doi.org/10.1007/978-3-032-16138-3_36).

<details>
<summary>Publications</summary>

- A. B. Şimşek, B. Erdoğan, N. B. Üner, "Computational Design of a High-Pressure Compressor and Its
  Experimental Validation", ICCHMT 2025, Lecture Notes in Mechanical Engineering, Springer,
  pp. 390-399, 2026. https://doi.org/10.1007/978-3-032-16138-3_36 (the earlier 2-D CFD model).
- F. Turgut, A. B. Şimşek, N. B. Üner, B. Erdoğan, "Analysis of a High-Pressure Reciprocating
  Compressor Piston's 2D Simulation Utilizing Computational Fluid Dynamics", ICBASET 2024, The
  Eurasia Proceedings of Science, Technology, Engineering and Mathematics, vol. 28, pp. 352-359,
  2024. https://doi.org/10.55549/epstem.1523562
- MSc thesis: "Experimental and Numerical Design of a High-Pressure Reciprocating Compressor",
  METU, 2026.
- A journal manuscript on the 0-D and 3-D models is in preparation.

</details>

## Source and copyright

This repository holds only this page and its figures. The Fluent and OpenFOAM cases, the user-defined
functions and the MATLAB models are private.

Copyright (c) 2026 Ahmet Berkay Şimşek. All rights reserved. The figures and animations may not be
reused without permission.
