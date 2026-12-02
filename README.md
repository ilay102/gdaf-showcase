# GDAF — Generative Design for Engineered Structures

GDAF is a research framework for turning mechanical requirements into candidate geometries, screening them analytically, and verifying selected designs with finite element analysis. The work spans topology optimization, lattice and gyroid structures, and flexible 3D printed materials such as TPU and PolyJet systems.

## Architecture

```mermaid
flowchart LR
  A[Design specification and load cases] --> B[Validated units and constraints]
  B --> C[Generate and optimize candidates]
  C --> D[Analytical screening]
  D --> E[Mesh and CalculiX FEA]
  E --> F[Manufacturability and geometry checks]
  F --> G[CAD exports and traceable report]
  E --> H[Material calibration and experimental comparison]
  H --> C
```

The v0.4 workflow validates the specification, records candidate decisions in a replayable ledger, uses a fast analytical screen, and escalates promising candidates to a higher fidelity CalculiX solve. A design is gated by simulation and manufacturing checks before release. Flexible material work adds constitutive calibration and finite strain response analysis.

## FEA and validation pipeline

1. Define geometry, material card, supports, loads, and engineering limits with explicit units.
2. Generate candidate shapes and screen them against analytical bounds.
3. Mesh selected designs and solve with CalculiX; compare the FEA response with the analytical screen.
4. Record mesh and fixture assumptions, stress exclusions, design history, and exported geometry.
5. Record the material, print process, fixture, and measurement provenance used for comparison.

## Results and evidence

| Case | Reported numerical result | Scope |
| --- | --- | --- |
| Optimized wall bracket | 29.82 g mass; 0.4601 mm deflection; 14.13 MPa peak stress outside the excluded clamp zone | Archived simulation for a 400 N downward shelf load and its stated fixture |
| Flexible material response | Constitutive calibration and finite strain reaction workflow | Synthetic examples in the project validation suite |

The wall bracket figures come from its archived simulation with the stated fixture and load.

## Sanitized workflow example

```text
Input: a generic bracket envelope, material card, support faces, and load case
Generate: candidate topology and printable geometry
Screen: mass, displacement, stress, and analytical bounds
Verify: independent mesh and CalculiX solve
Report: assumptions, results, CAD exports, and unresolved validation items
```

Research continues on nonlinear flexible materials and experimental comparison toward publication.

Public showcase repository. Source code is maintained privately.

