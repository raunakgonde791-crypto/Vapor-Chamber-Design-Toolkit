# 💨 Vapor Chamber Design Toolkit

Python tools for designing, analyzing, and optimizing ultra‑thin vapor chambers used in smartphones, tablets, and other mobile devices.

---

## 📁 What's inside

### 🧪 Jupyter Notebooks (interactive)

| # | Notebook | What it does |
|---|----------|--------------|
| 1 | `01_fluid_selector.ipynb` | Compare water, methanol, ethanol – real‑time sliders & bar charts |
| 2 | `02_wettability_pattern.ipynb` | Generate checkerboard/stripe/radial patterns, compute effective capillary pressure |
| 3 | `03_parametric_sweep.ipynb` | 2D/3D sweep of pore radius vs porosity – find optimum |
| 4 | `04_transient_simulator.ipynb` | Step, pulse, ramp heat loads – see temperature response |
| 5 | `05_experimental_validation.ipynb` | Upload your CSV, fit model, get R² and error |
| 6 | `06_report_generator.ipynb` | Bundle all inputs + plots into an HTML report |
| 7 | `07_multiwick_optimizer.ipynb` | Optimize two‑layer wicks (mesh + sintered) – brute force |

### 🐍 Standalone Python Scripts (run from terminal)

| # | Script | What it does |
|---|--------|--------------|
| 8 | `vapor_chamber_basic.py` | Fluid database, boiling point, capillary pressure, permeability, dryout limit, 2D heat map, design optimizer |
| 9 | `vapor_chamber_advanced.py` | Compares hydrophilic, hydrophobic, biphilic surfaces + standard/composite wicks – prints table + bar chart + recommendation |

---

## 🚀 Quick start

```bash
# Install dependencies
pip install numpy matplotlib ipywidgets pandas

# Run a script
python vapor_chamber_basic.py

# Or launch notebooks
jupyter notebook
