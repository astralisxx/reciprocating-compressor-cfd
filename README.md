# Reciprocating compressor CFD

Transient 3-D CFD of a two-stage high-pressure reciprocating nitrogen booster, from 40 to 690 bar at
75 rpm, with both cylinders, the four check-valve bodies and the interstage pipe resolved in one domain.
It grew out of the numerical part of my MSc thesis at the Middle East Technical University (2026), done
in collaboration with Logos Kimya, whose YB690 booster is the machine studied.

## Introduction

<p align="center">
  <img src="media/twostage-pressure.gif" alt="Pressure in the whole two-stage machine over one crank revolution" width="100%">
  <br><em>Pressure over one crank revolution: stage 1, the interstage pipe and stage 2.</em>
</p>

## The problem

Spring-loaded ball check valves on the suction and discharge ports open and close on the pressure
difference across them. At these pressures the gas is far from ideal, heat exchange with the cylinder
walls matters, and the delivered flow depends on how the valves move and on the gas held between the
two stages. A 0-D model lumps each cylinder and the interstage volume into single states; the CFD
resolves the fields it averages and shows where that lumping holds.

## What I did

- Single-stage CFD of the first-stage cylinder in ANSYS Fluent for the thesis: dynamic mesh,
  Peng-Robinson real-gas nitrogen, check-valve dynamics and wall heat transfer through user-defined functions.
- Rebuilt the case in OpenFOAM, reproduced the Fluent results, and extended it to the whole two-stage
  machine: two moving pistons, four valve bodies and the interstage pipe.
- Real-gas nitrogen up to 690 bar, with the check-valve dynamics and the wall heat transfer as
  boundary conditions.
- Compared cycle by cycle with the two-stage digital twin of the same machine, which makes the same
  modelling choices, so the differences come from what the 3-D model resolves.
- Checked mass conservation zone by zone over every cycle.

## Results

<p align="center">
  <img src="media/twostage-temperature.gif" alt="Temperature in the whole two-stage machine over one crank revolution" width="100%">
  <br><em>Temperature over the same cycle: the hot gas delivered by stage 1 moves along the pipe as a plug and cools.</em>
</p>

<p align="center">
  <img src="media/twostage-velocity-stage1.gif" alt="Velocity magnitude on the stage-1 mid-plane" width="49%">
  <img src="media/twostage-velocity-stage2.gif" alt="Velocity magnitude on the stage-2 mid-plane" width="49%">
  <br><em>Velocity magnitude on the mid-plane of stage 1 (left) and stage 2 (right): the suction and discharge jets through the riser.</em>
</p>

## Conclusions

- The zone pressures follow the digital twin to about a bar, and the pressure is uniform along the
  interstage pipe except for a short wave after each delivery; the temperature along the pipe is not uniform.
- Resolving the gas film near the cylinder wall lowers the effective heat loss of the first stage, so its
  gas runs hotter and it draws about 16 % more gas than the lumped model predicts.
- The single-stage thesis CFD pointed the same way: the in-cylinder pressure varied by less than 1 %
  across the domain, and the CFD delivered more gas than the 0-D model because heat exchange stays in the
  wall boundary layer.
- The OpenFOAM copy reproduces the Fluent pressure history, valve timing and indicated work to within
  about 1 %.
- The two-stage results shown are from the second cycle after the twin's state; the first stage is
  close to periodic, while the second stage is still settling.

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
