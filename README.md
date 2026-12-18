
# Amir Isaac Theodile

Applied Physics at Binghamton University · Class of 2028

I study dark matter and the early universe. My independent projects explore scalar fields, stochastic processes and how to tell structure from noise in financial data.

[Portfolio](https://amirtheodile07.github.io/) · [Physics simulations](https://github.com/amirtheodile07/cosmological-field-dynamics) · [Quantitative experiments](https://amirtheodile07.github.io/lab/) · [LinkedIn](https://www.linkedin.com/in/amirtheodile/) · [Email](mailto:atheodile@binghamton.edu)

---

## Computational Physics in Motion

<p align="center">
  <a href="https://github.com/amirtheodile07/cosmological-field-dynamics">
    <img src="https://raw.githubusercontent.com/amirtheodile07/cosmological-field-dynamics/main/animations/01_kink_antikink_collision.gif" width="90%" alt="Numerical simulation of kink-antikink interactions">
  </a>
</p>

<p align="center">
  <i>Nonlinear relativistic soliton interactions in classical scalar field theory.</i>
</p>

## Quantitative experiments

| Experiment | Question |
|---|---|
| [Random matrices](https://amirtheodile07.github.io/lab/#spectrum) | How far does a shared factor push the largest eigenvalue beyond a Marchenko–Pastur noise band? |
| [Persistent homology](https://amirtheodile07.github.io/lab/#topology) | Which loops persist as the threshold changes in seven stocks’ correlation networks? |
| [Volatility and pricing](https://amirtheodile07.github.io/lab/#options) | Can a two-state model produce a volatility smile and reproduce analytical prices by Monte Carlo? |
| [Walk-forward validation](https://amirtheodile07.github.io/lab/#validation) | Does spectral filtering beat simple shrinkage on ten annual covariance forecasts? |

[Reproducible calculations, data sources and limitations](https://github.com/amirtheodile07/amirtheodile07.github.io/tree/main/lab)

### When correlations jump

How much noise would you accept to detect a change sooner? I simulated eight assets with a known jump in return correlation and compared five rolling windows across 100 random seeds.

[![Rolling estimates of synthetic return correlation for seed 42, comparing 10 and 90 days](./correlation-windows.svg)](https://amirtheodile07.github.io/quant/)

The 90-day estimate was steadier before the jump. In the first 20 days afterward, its root mean squared error was 0.578, compared with 0.286 for the 10-day estimate.

[Run the interactive simulation](https://amirtheodile07.github.io/quant/) · [Explore the model and tests](https://github.com/amirtheodile07/amirtheodile07.github.io/tree/main/quant)

---

## Featured Project — Cosmological Field Dynamics

[![Release](https://img.shields.io/badge/Release-v0.1.0-blue?style=flat-square)](https://github.com/amirtheodile07/cosmological-field-dynamics/releases/tag/v0.1.0)
[![Tests](https://img.shields.io/badge/Tests-128%20Passing-success?style=flat-square)](https://github.com/amirtheodile07/cosmological-field-dynamics/actions)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)](https://github.com/amirtheodile07/cosmological-field-dynamics/blob/main/LICENSE)

An independent computational investigation of nonlinear scalar fields, spontaneous symmetry breaking, topological solitons, and defect formation in prescribed cosmological backgrounds.

The governing field equation is

$$
\ddot{\phi}+3H\dot{\phi}
-\frac{\nabla^2\phi}{a^2}
+\lambda(\phi^2-v^2)\phi=0.
$$

<p align="center">
  <a href="https://github.com/amirtheodile07/cosmological-field-dynamics/blob/main/animations/03_cosmological_domain_evolution.gif">
    <img src="https://raw.githubusercontent.com/amirtheodile07/cosmological-field-dynamics/main/animations/03_cosmological_domain_evolution.gif" width="85%" alt="Scalar field evolution in four cosmological backgrounds">
  </a>
</p>

<p align="center">
  <i>Comparative scalar field evolution in Minkowski, radiation-dominated, matter-dominated, and de Sitter backgrounds.</i>
</p>

| Scientific Notebooks | Figure Sets | Automated Tests | Ensemble Runs |
|:---:|:---:|:---:|:---:|
| 12 | 56 | 128 | 50 |

**[Source Code](https://github.com/amirtheodile07/cosmological-field-dynamics)** · **[Manuscript](https://github.com/amirtheodile07/cosmological-field-dynamics/blob/main/manuscript/cosmological_field_dynamics_manuscript.pdf)** · **[Software Release](https://github.com/amirtheodile07/cosmological-field-dynamics/releases/tag/v0.1.0)** · **[Numerical Results](https://github.com/amirtheodile07/cosmological-field-dynamics/tree/main/results)**

Independent research software and technical manuscript. Not peer reviewed.

---

## Selected Scientific Visualizations

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/amirtheodile07/cosmological-field-dynamics/blob/main/figures/44_cosmological_domain_networks.png">
        <img src="https://raw.githubusercontent.com/amirtheodile07/cosmological-field-dynamics/main/figures/44_cosmological_domain_networks.png" width="100%" alt="Cosmological domain networks">
      </a>
      <b>Cosmological Domain Networks</b>
      <br>
      Comparative evolution across expansion histories.
    </td>
    <td width="50%">
      <a href="https://github.com/amirtheodile07/cosmological-field-dynamics/blob/main/figures/29_quench_domain_comparison.png">
        <img src="https://raw.githubusercontent.com/amirtheodile07/cosmological-field-dynamics/main/figures/29_quench_domain_comparison.png" width="100%" alt="Non-equilibrium phase transitions">
      </a>
      <b>Non-Equilibrium Phase Transitions</b>
      <br>
      Domain formation under different quench rates.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/amirtheodile07/cosmological-field-dynamics/blob/main/figures/19_scattering_outcome_map.png">
        <img src="https://raw.githubusercontent.com/amirtheodile07/cosmological-field-dynamics/main/figures/19_scattering_outcome_map.png" width="100%" alt="Soliton scattering">
      </a>
      <b>Nonlinear Soliton Scattering</b>
      <br>
      Numerical investigation of collision outcomes.
    </td>
    <td width="50%">
      <a href="https://github.com/amirtheodile07/cosmological-field-dynamics/blob/main/figures/12_kink_antikink_spacetime.png">
        <img src="https://raw.githubusercontent.com/amirtheodile07/cosmological-field-dynamics/main/figures/12_kink_antikink_spacetime.png" width="100%" alt="Soliton spacetime evolution">
      </a>
      <b>Relativistic Field Evolution</b>
      <br>
      Spacetime visualization of kink-antikink interactions.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/amirtheodile07/cosmological-field-dynamics/blob/main/figures/53_ensemble_parameter_sensitivity.png">
        <img src="https://raw.githubusercontent.com/amirtheodile07/cosmological-field-dynamics/main/figures/53_ensemble_parameter_sensitivity.png" width="100%" alt="Statistical ensemble sensitivity">
      </a>
      <b>Statistical Ensemble Analysis</b>
      <br>
      Parameter sensitivity across stochastic simulations.
    </td>
    <td width="50%">
      <a href="https://github.com/amirtheodile07/cosmological-field-dynamics/blob/main/figures/54_full_solver_convergence.png">
        <img src="https://raw.githubusercontent.com/amirtheodile07/cosmological-field-dynamics/main/figures/54_full_solver_convergence.png" width="100%" alt="Numerical solver convergence">
      </a>
      <b>Numerical Solver Verification</b>
      <br>
      Spatial and temporal convergence benchmarks.
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/amirtheodile07/cosmological-field-dynamics/tree/main/figures">
    Explore the complete scientific figure gallery
  </a>
</p>

---

## Research Experience

| Institution | Research Area |
|:---|:---|
| Brown University | Theoretical Cosmology and Dark Matter Phenomenology |
| Vanderbilt University | Numerical Cosmology and Primordial Element Diffusion |
| Princeton University | Computational Relativistic Astrophysics |
| Pennsylvania State University | Gravitational-Wave Physics |
| Binghamton University | Quantum Machine Learning and Geometric Data Analysis |

Additional research experience includes non-Hermitian photonics, optical systems, and semiconductor nanomaterials.

---

## Selected Research Repositories

| Project | Focus |
|:---|:---|
| [Cosmological Field Dynamics](https://github.com/amirtheodile07/cosmological-field-dynamics) | Nonlinear PDEs, scalar fields, solitons and topological defects |
| [Primordial Element Diffusion](https://github.com/amirtheodile07/primordial-element-diffusion) | Cosmological transport, thermal histories and numerical diffusion |
| [Quantum Manifold Visualization](https://github.com/amirtheodile07/quantum-manifold-visualization) | Quantum machine learning, classical shadows and geometric methods |
| [Neutron Star Mergers](https://github.com/amirtheodile07/neutron-star-merger) | Relativistic astrophysics and dense-matter physics |

Collaborative research repositories may contain public scientific overviews rather than unpublished research code or data.

---

## Research Interests

**Theoretical Physics**

- Early-universe cosmology
- Dark matter phenomenology
- Primordial black holes
- Inflationary cosmology
- General relativity
- Quantum field theory
- Statistical mechanics

**Computational and Mathematical Physics**

- Nonlinear differential equations
- Numerical analysis
- Dynamical systems
- Computational topology
- Scientific machine learning
- Statistical inference
- High-performance scientific computing

**Applied and Engineering Interests**

- Computational fluid dynamics
- Aerospace propulsion
- Turbomachinery
- Numerical optimization
- Stochastic processes
- Quantitative modeling

---

## Technical Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Scientific%20Visualization-444444?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-Numerical%20Computing-0076A8?style=flat-square)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Numba](https://img.shields.io/badge/Numba-JIT%20Compilation-00A3E0?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

<p align="center">
  <i>Exploring physical systems through mathematics, computation, and scientific inquiry.</i>
</p>

<p align="center">
  Amir Isaac Theodile
  <br>
  Applied Physics | Binghamton University, SUNY
</p>
