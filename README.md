# GDAF — Generative Design for Engineered Structures

> **An independent research framework combining computational mechanics, generative design, and material characterization with a structured laboratory validation program.**

GDAF aims to transform mechanical requirements into manufacturable geometries and predict their physical behavior through analytical modeling, finite element analysis, and experimentally informed material models.

The project spans rigid structures, topology optimization, architected lattices, TPMS geometries, and nonlinear flexible materials.

![GDAF Studio view of the wall bracket baseline](assets/gdaf-studio-wall-bracket-v2.png)

*GDAF Studio baseline run: 30.8 g, 42% lighter than the conventional design, with both load cases verified. A separate refined mesh run reaches 29.82 g.*

---

## Core Engineering Capabilities

- **Generative design & topology optimization** — requirement-driven geometry generation, structural screening, and CAD reconstruction.
- **Computational mechanics** — linear and nonlinear finite element analysis, finite-strain mechanics, and mixed displacement–pressure formulations.
- **Material characterization** — constitutive calibration, hyperelasticity, tension–compression asymmetry, and investigation of manufacturing-induced anisotropy.
- **Complex geometry modeling** — lattice and gyroid structures, thin-wall discretization, geometry reconstruction, and mesh convergence.
- **Virtual laboratory** — numerical representation of tensile, compression, and three-point bending experiments, including fixtures, contact, and measurement conditions.
- **Scientific verification** — analytical benchmarks, independent numerical comparisons, regression testing, uncertainty assessment, and controlled experimental prediction.

## System Architecture

The framework connects engineering requirements, geometry generation, material models, numerical mechanics, and experimental evidence into a unified research workflow.

```mermaid
flowchart TD
    A["Engineering Requirements"] --> B["Material & Manufacturing Characterization"]
    B --> C["Geometry Generation / Reconstruction"]
    C --> D["Analytical Screening & Numerical Mechanics"]
    D --> E["Finite Element Analysis"]
    E --> F["Verification & Experimental Comparison"]
    F --> G["Engineering Assessment & CAD Output"]
```

The rigid-material workflow combines analytical screening with higher-fidelity CalculiX simulations.

Ongoing flexible-material research extends the framework through custom nonlinear mechanics, constitutive calibration, and advanced geometry discretization.

## Selected Results and Verification

| Case | Numerical evidence | Scope |
| :--- | :--- | :--- |
| Optimized wall bracket | **29.82 g** mass; **0.4601 mm** displacement; **14.13 MPa** peak stress | Archived simulation under a specified 400 N load and fixture, excluding the designated clamp stress region |
| Nonlinear tensile analysis | **0.016%** force variation between tested mesh resolutions | Synthetic numerical verification |
| Three-point bending | Mesh agreement within **0.6%** | Selected synthetic nonlinear contact benchmark |
| Automated regression suite | **52/52** test files passed | Verified integration snapshot |
| Flexible material characterization | Multi-mode calibration and finite-strain response | Ongoing numerical and experimental research |

> These results describe the listed simulation and regression cases; laboratory validation is tracked separately.

## Current Research

The current research focuses on improving physical prediction of additively manufactured flexible structures, particularly TPU.

Key research questions include:

- Transferability of bulk material characterization to thin printed features.
- Interaction between internal geometry and nonlinear constitutive behavior.
- Manufacturing-induced anisotropy and geometric imperfections.
- Reliable simulation of thin-walled and nearly incompressible structures.
- Experimental measurement, fixture effects, and uncertainty.
- Progressive prediction improvement through controlled laboratory experiments.

The project is progressing toward university laboratory validation using material characterization and structured TPU specimens under multiple loading conditions.

The validation methodology separates calibration data from independent prediction targets and preserves frozen predictions before experimental outcomes are revealed.

## Project Status

**Active independent research and development.**

This repository is a public technical showcase. Research implementations and experimental datasets are maintained privately.

Development continues toward experimental validation and potential scientific publication.
