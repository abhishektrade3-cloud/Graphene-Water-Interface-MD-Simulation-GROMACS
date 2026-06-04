# Graphene–Water Interface MD Simulation (GROMACS + Google Colab)

> Atomistic molecular dynamics of a water slab on a graphene surface — built, simulated, and analysed entirely in a single Colab notebook, no local HPC required.

---

## Overview

Understanding how water behaves near a hydrophobic carbon surface is fundamental to **nanofluidics, membrane filtration, supercapacitors, and carbon-based electrocatalysis**. At the graphene–water interface, molecules don't distribute randomly — they form distinct adsorption layers whose structure governs wetting, ion transport, and interfacial reactivity.

This notebook captures that physics from scratch: it constructs a graphene + TIP3P water simulation box purely in Python, runs a full 1 ns GROMACS MD trajectory in Colab, and extracts thermodynamic and structural observables using GROMACS tools and MDAnalysis — all without any external structure files or local software installation.

---


## Key Steps

**1. Environment setup** — Installs GROMACS and Python packages (NumPy, SciPy, matplotlib, pandas, MDAnalysis) directly in the Colab runtime.

**2. System construction** — The graphene sheet is built atom-by-atom from hexagonal lattice vectors; bonds and angles are enumerated for force-field compatibility. TIP3P water molecules are placed on a 3D grid with random orientations above the graphene plane. All GROMACS input files (`start.gro`, `topol.top`, `index.ndx`, `em.mdp`, `nvt.mdp`, `prod.mdp`) are written by Python — no external files needed.

**3. GROMACS pipeline** — Three sequential runs: steepest-descent energy minimisation to remove clashes, short NVT equilibration to thermalise at 300 K, and a 1 ns production run with the graphene sheet held fixed via position restraints.

**4. Thermodynamic analysis** — Extracts temperature and potential energy time series to confirm stable equilibration; computes the axial water density profile (Z-direction) revealing interfacial layering.

**5. RDF & hydrogen bonding** — MDAnalysis computes the carbon–oxygen radial distribution function (hydration shell structure) and tracks hydrogen bond network statistics throughout the trajectory.

**6. Z-density profile** — Frame-averaged water oxygen density along the surface-normal axis, directly visualising the discrete adsorption layers characteristic of graphene–water interfaces.

**7. Output packaging** — All simulation files, figures, and analysis CSVs are archived into a single `.tar.gz` for download.

---

## Requirements

No local installation needed — runs entirely on Google Colab's free CPU runtime.

| Package | Role |
|---------|------|
| GROMACS (apt) | MD engine |
| NumPy / SciPy | Structure generation, numerics |
| matplotlib / pandas | Plotting, data handling |
| MDAnalysis | Trajectory analysis |

---

## Output Files

| File / Directory | Description |
|-----------------|-------------|
| `prod.xtc` | Full production trajectory |
| `prod.edr` | Energy data (temperature, potential) |
| `temperature.xvg`, `potential.xvg` | Time-series observables |
| `density_z_gmx.xvg` | Axial water density profile |
| `figures/` | All plots (RDF, density, energy) |
| `analysis_csv/` | Numerical data as CSV |
| `prod_for_vmd.gro/.xtc` | VMD-ready trajectory |
| `prod_for_ovito.xyz` | OVITO-ready trajectory |

---

## Force Field

- **Graphene** — custom `CGR` atom type, AMBER-compatible LJ parameters (σ = 0.355 nm, ε = 0.293 kJ/mol), bonded with harmonic bonds and angles
- **Water** — TIP3P from AMBER99sb-ILDN (`/usr/share/gromacs/top/`)
- **Graphene–water cross terms** — Lorentz–Berthelot combining rules via GROMACS nonbond_params

---

## References

- Jorgensen et al., *J. Chem. Phys.* 1983 — TIP3P water model
- Lindahl et al. — GROMACS 2023 documentation
- Michaud-Agrawal et al., *J. Comput. Chem.* 2011 — MDAnalysis
- Gordillo & Martí, *Chem. Phys. Lett.* 2000 — water layering at graphene

---

*Part of a computational materials science portfolio exploring carbon–water interfaces for electrochemical and filtration applications.*
