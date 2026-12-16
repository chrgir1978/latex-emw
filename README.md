# EMW — Localized Electromagnetic Waves

**Analytical solutions of the Ampère–Maxwell and Faraday equations with finite electromagnetic energy, and an experimental proof of concept.**

## Overview

This research project investigates a class of analytical solutions to the electromagnetic field equations with a prescribed current density. The aim is to construct spatially localized electromagnetic fields and to explore whether the corresponding field and current configurations can be realized experimentally.

The project brings together three aspects:

- **Mathematics:** exact analytical solutions and the conditions under which their electromagnetic energy is finite.
- **Physics:** the interpretation of these solutions, their boundary conditions and the physical mechanisms that could sustain the associated current density.
- **Experiment:** the design of a proof of concept (POC) to investigate the feasibility of generating and measuring the predicted field configuration.

## Mathematical approach

The starting point is the Ampère–Maxwell and Faraday equations:

$$
\frac{\partial \mathbf{B}}{\partial t}=-\nabla\times\mathbf{E},
\qquad
\frac{\partial \mathbf{E}}{\partial t}
+\frac{\mathbf{j}}{\varepsilon_0}
=c^2\nabla\times\mathbf{B}.
$$

Using separation of variables in cylindrical coordinates, the construction combines an axial–temporal function with a radial dependence involving Bessel functions. In particular, the radial factor takes the form

$$
X(r)=J_{\hat l/m}(\hat\kappa r)\,
\operatorname{Re}\left[Y_{i\check l/m}(i\check\kappa r)\right].
$$

The second radial factor provides exponential decay at large radial distances. Together with the appropriate behaviour near the axis and a bounded axial interval, this allows the electromagnetic energy integral

$$
\operatorname{Energy}(t)=\frac{1}{2\mu_0}
\int_{z_{\min}}^{z_{\max}}\int_0^{2\pi}\int_0^\infty
\left(\frac{|\mathbf E|^2}{c^2}+|\mathbf B|^2\right)r\,dr\,d\theta\,dz
$$

to converge over the entire radial domain.

This is an important distinction from ideal, non-localized Bessel-based solutions whose energy integral diverges over an unbounded radial domain.

The analytical work also explores extensions to higher values of $m$, including constraints of the form $l=m-n$. These raise the question of whether a double integer indexing of admissible configurations can emerge from the differential equations and the finite-energy conditions themselves, rather than from Bessel zeros alone.

Any possible connection with photon models or discrete atomic energy levels remains a hypothesis, not an established physical result.

## Experimental proof of concept

The proposed experiment aims to reproduce the analytical boundary conditions in a controlled microwave setup.

The current design is based on:

- A cylindrical glass specimen, approximately **80 mm in diameter and 30 mm in height**.
- An operating frequency of **2.45 GHz**.
- Two electrode boards, each carrying **12 concentric copper rings** of constant width (0.20 mm).
- A coherent radio-frequency (RF) distribution network controlling the relative amplitudes and phases of the electrodes.
- A mechanically adjustable, 3D-printed support for the glass, electrode boards and connectors.
- Calibrated measurements of forward and reflected RF power, together with measurements of the electromagnetic response.

The amplitudes of the individual branches are derived from the analytical radial profile. Corresponding electrodes on the two faces are intended to be excited with equal amplitudes and opposite phases.

The objective is to compare the measured response with the analytical predictions, taking into account the dielectric properties of the glass, the actual boundary conditions, RF losses and coupling between electrodes.

## Research status

This is an ongoing and exploratory research project.

The analytical construction specifies the electric field, magnetic field and current density within its mathematical assumptions. Whether the required current density can actually be established in a dielectric material is a central open experimental question. Finite electromagnetic energy alone does not establish physical realizability, stability or a source-free solution.

The experimental hardware is a design proposal. Electromagnetic simulation, PCB verification, calibration and low-power measurements are required before higher-power tests can be considered. No experimental validation is claimed here.

## Contributions and discussion

Feedback, critical analysis and independent verification are welcome, especially in the following areas:

- Verification and generalization of the analytical solutions.
- Physical interpretation of the associated current density in dielectric media.
- Electromagnetic simulation and microwave engineering.
- Design of the RF distribution network and electrode feeding.
- Experimental methods for evaluating the predicted fields and measuring the energy balance.

Mathematicians, physicists and engineers interested in these questions are invited to explore the project and open an issue to discuss their observations.

The purpose of this repository is to make the work accessible, reproducible and open to constructive scientific discussion.
