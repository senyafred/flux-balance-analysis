# Equation-Based Integration of Flux Balance Analysis

Code and analysis exploring **Flux Balance Analysis (FBA)** and its integration
into equation-based / spatial simulations of microbial metabolism and microbial
community dynamics. Based on reproducing and documenting published paper code.

## Contents (`Paper Code/`)

| Notebook | Focus |
|----------|-------|
| `3_1_Models_Media.ipynb` | Metabolic models and growth media setup (glucose-limited conditions). |
| `3_2_1_Individual.ipynb` | Individual-species metabolic simulations. |
| `3_2_2_CoCulture.ipynb` | Two-species co-culture interactions. |
| `3_2_3_Butyrate.ipynb` | Butyrate production analysis. |
| `3_3_1_Spatial.ipynb`, `3_3_2_Spatial.ipynb` | Spatially resolved community simulations. |

Also includes generated figures (PNG), animated GIFs of spatial biomass and
metabolite fields, figure archives (`Figures_TIFF.zip`, `Figures_EPS.zip`),
media/composition data (`final_medium.csv`), and `rs-notes.txt` — review notes
documenting how each model and simulation works.

## Topics

Constraint-based metabolic modeling, flux balance analysis, microbial community
metabolism, co-culture cross-feeding, and spatial (dynamic FBA) simulation.

## Running

Open the notebooks in Jupyter. Note: reproducing the FBA results requires a
constraint-based modeling toolbox (e.g. COBRApy) and a solver.
