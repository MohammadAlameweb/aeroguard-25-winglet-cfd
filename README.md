# AeroGuard-25 Blended Winglet 3D RANS CFD Optimization

Steady-state 3D incompressible **k-ω SST RANS** aerodynamic optimization comparing the **Baseline** vs. **75°-cant Blended Winglet** half-wing configurations of the **AeroGuard-25** (25 kg hybrid VTOL maritime surveillance UAV) in **SimScale Cloud CFD** (OpenFOAM SIMPLE), using watertight BREP Solid STEP geometries exported from **NASA OpenVSP 3.57.1**.

- **Live Public SimScale Project:** [Open in SimScale Workbench](https://www.simscale.com/workbench/?pid=3703107023684687282)
- **Full Technical Report:** `AeroGuard25_Winglet_CFD_Report.pdf`

## Key Converged Results (`α = 6.0°`, `V = 24.0 m/s`, `k-ω SST`)

| Metric (`Aref,half = 0.4985 m²`, Iteration 1000) | Baseline Wing | Blended Winglet | Delta |
| :--- | :---: | :---: | :---: |
| **Lift Coefficient (`CL`)** | `0.652` | **`0.690`** | **`+5.83%`** |
| **Drag Coefficient (`CD`)** | `0.0417` | `0.0429` | `+2.88%` |
| **Aerodynamic Efficiency (`L/D`)** | `15.64` | **`16.08`** | **`+2.87%`** |
| **Pitching Moment (`Cm`, `Xcg = 0.62 m`)** | `-0.137` | `-0.151` | `-0.014` |
| **Full-Wing Lift (`Sref = 0.997 m²`)** | `218.5 N` | **`231.2 N`** | **`+12.7 N (+1.30 kg)`** |

## 3D CFD Visualizations

### Blended Winglet Surface Pressure Contour (`-610.9 Pa` to `+328.1 Pa`)
<img src="winglet_pressure_contour.png" alt="Blended Winglet Pressure Contour" width="760">

### Wingtip Vortex Streamlines: Baseline vs. Blended Winglet
| Baseline Wingtip Vortex | Blended Winglet Vortex |
| :---: | :---: |
| <img src="baseline_vortex_streamlines.png" alt="Baseline Wingtip Vortex" width="420"> | <img src="winglet_vortex_streamlines.png" alt="Blended Winglet Vortex" width="420"> |

## Multi-Fidelity Cross-Validation (VLM vs. 3D RANS)
- **NASA OpenVSP VSPAERO (Inviscid VLM):** `CL ≈ 0.732`, `L/D ≈ 19.7` at cruise (`α ≈ 5.9°`).
- **SimScale 3D Viscous RANS (`k-ω SST`):** `CL = 0.690`, `L/D = 16.08` at `α = 6.0°`—capturing the expected ~5.7% viscous boundary-layer decambering plus 3D skin-friction and winglet-junction interference drag.

## Repository Contents
- `AeroGuard25_Winglet_CFD_Report.pdf` / `.html` — Full executive CFD technical report
- `Wing_Baseline.stp` & `Wing_With_Winglet.stp` — Watertight BREP Solid STEP half-wing CAD models
- `Wing_Baseline_coeffs.csv` & `Wing_With_Winglet_coeffs.csv` — Converged 1,000-iteration force & moment coefficient histories
- `winglet_pressure_contour.png`, `baseline_vortex_streamlines.png`, `winglet_vortex_streamlines.png` — High-resolution SimScale post-processing renders
