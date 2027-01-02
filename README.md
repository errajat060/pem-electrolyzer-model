# PEM electrolyzer model

**Rajat Kumar** · M.Sc. student in Power Engineering, BTU Cottbus-Senftenberg
[Website](https://errajat060.github.io/energy-modelling-projects/) · [Portfolio](https://github.com/errajat060/energy-modelling-projects) · [LinkedIn](https://www.linkedin.com/in/rajat-k-914028201/) · [ResearchGate](https://www.researchgate.net/profile/Rajat-Kumar-88) · [ORCID](https://orcid.org/0009-0009-8115-8099)

<a href="https://errajat060.github.io/energy-modelling-projects/#watch-pem-electrolyzer-model"><img src="https://errajat060.github.io/energy-modelling-projects/scenes/pem-electrolyzer-model.svg" width="560" alt="Moving drawing. Water flows in on the left, where oxygen forms. Protons cross the membrane. Electrons take the wire. They meet on the right and form hydrogen: 1.04 g/s at full load."></a>

**[Watch how it works in three steps](https://errajat060.github.io/energy-modelling-projects/#watch-pem-electrolyzer-model)** · [Interactive hub with all projects and case studies](https://errajat060.github.io/energy-modelling-projects/hub/)

**Solver check:** on 31 December 2026 I solved the hourly GAMS plan again with CPLEX, HiGHS, CBC and SCIP. The optimum was the same each time. [Check report](https://github.com/errajat060/energy-modelling-projects/blob/main/CHECKS.md)

[![tests](https://github.com/errajat060/pem-electrolyzer-model/actions/workflows/tests.yml/badge.svg)](https://github.com/errajat060/pem-electrolyzer-model/actions/workflows/tests.yml)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/errajat060/pem-electrolyzer-model/blob/main/notebooks/pem_electrolyzer.ipynb)
[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=errajat060/pem-electrolyzer-model&file=matlab/run_plant.m)
[![Portfolio](https://errajat060.github.io/energy-modelling-projects/badge.svg)](https://errajat060.github.io/energy-modelling-projects/)

How much electricity does a PEM electrolyzer need per kilogram of hydrogen, and when should it run?
This repository answers both with small, tested models:

- **Cell and stack model** in Python and MATLAB: Nernst voltage, Tafel activation loss, membrane loss
- **Complete plant** in Python and MATLAB: stack, water loop with cooler and tank, hydrogen line with dryer and
  pressure valve, and three PI controllers, simulated over time
- **Kinetics fit** to your own polarization curve with SciPy
- **Least-cost hourly dispatch** as a mixed-integer linear program in Python (HiGHS through SciPy) and GAMS

![Animated solar day of the plant](docs/plant_day.svg)

New to the topic? Start with the [guide for new readers](docs/guide.md). It explains the code step by step.

**Skills shown here:** electrochemical modelling, dynamic simulation with differential equations and PI control, parameter fitting, mixed-integer optimization, a tested Python package, MATLAB and GAMS.

## Quick start

```bash
git clone https://github.com/errajat060/pem-electrolyzer-model
cd pem-electrolyzer-model
pip install -e ".[dev]"
pytest
python examples/parameter_study.py   # parameter study
python examples/plant_study.py    # complete plant
```

```python
from pemwe import Cell, Stack, fit_kinetics

cell = Cell(temperature=353.15, membrane_cm=0.0125)
cell.voltage(1.0)           # 1.612 V
cell.specific_energy(1.0)   # kWh per kg of hydrogen

stack = Stack(cells=50, area_cm2=280, cell=cell)
i = stack.current_density(35)   # A/cm2 at 35 kW
stack.hydrogen_g_s(i)

fitted = fit_kinetics(current_density, voltage, cell)   # your measured arrays
```

With Anaconda: open `notebooks/pem_electrolyzer.ipynb` in JupyterLab or Jupyter Notebook and run all cells.

In MATLAB (no toolbox needed), from the `matlab` folder:

```matlab
r = pem_cell(0:0.1:2, temperature=353.15);
plot(0:0.1:2, r.voltage)
run_study    % parameter study, writes data/matlab_results.csv
wind_day     % 24-hour wind day
run_plant    % complete plant: load steps, solar day, wind day
```

In GAMS: `python examples/export_gams.py`, then run `gams/dispatch.gms` from the `gams` folder.

## The complete plant

![Load steps, solar day and wind day](docs/plant_study.svg)

`simulate` follows the plant minute by minute. The solar and wind profiles are assumed, not measured.

| Case | Hydrogen | Electricity | Stack voltage |
|---|---|---|---|
| Full load, 2,000 A | 1.04 g/s | 243 kW, 95 kW heat | 121.8 V |
| Half load, 1,000 A | 0.52 g/s | 97 kW, 23 kW heat | 97.4 V |
| Solar day | 12.59 kg | 624 kWh | up to 97.9 V |
| Wind day | 11.73 kg | 508 kWh | 78 to 85 V |

The solar and wind days start with a cold stack.

## Parameter study

![Parameter study and wind day](docs/parameter_study.svg)

## Equations

| Part | Equation |
|---|---|
| Cell voltage | V = V_nernst + V_act + V_ohm |
| Nernst | V_nernst = 1.229 − 0.0009 (T − 298.15) + RT/(2F) · ln(p_H2 · √p_O2) |
| Activation | V_act = RT/(2αF) · ln(i / i0), zero below i0 |
| Membrane | V_ohm = i · δ / σ, σ = (0.005139 λ − 0.00326) · exp(1268 (1/303.15 − 1/T)) |

The plant model also calculates λ, the water that crosses the membrane (diffusion, electro-osmotic drag, pressure),
the heat balance, the tank level and the hydrogen pressure.

Defaults of the cell model: 80 °C, 30 bar hydrogen, 125 µm membrane, λ = 14, i0 = 10⁻⁴ A/cm², α = 0.5.
The hydrogen pressure and λ are assumptions made for this repository.

## Example: when to run

![Voltage losses and dispatch](docs/example.svg)

A 10 MW plant makes 2,200 kg of hydrogen in one day with made-up prices and on-site solar power.
Planned operation costs 1,940 EUR for electricity, constant load costs 4,509 EUR.
The saving depends entirely on the assumed price profile.

## How it is checked

- MATLAB and Python give the same voltages for seven parameter sets (relative tolerance 10⁻¹²)
- MATLAB and Python give the same complete-plant results over time (within 0.01 %)
- GAMS and Python find the same minimum cost
- The dispatch matches a brute-force search over all on/off patterns of a small case
- Energy balance, limits, fitting and invalid inputs are tested

The GAMS test is skipped where GAMS is not installed, which includes the automatic tests on GitHub.

## Limits

- **Not calibrated.** With the defaults, the cell voltage is 6 to 8 % below a published
  reference curve (Espinosa-López et al., 2018, 80 °C). Fit `i0` and `alpha` to your own data before using the numbers.
- No degradation, gas crossover or mass-transport limit. The cell model is steady state; the plant model includes warm-up.
- The plant model simplifies the fluid side: ideal gases, well-mixed volumes, no pressure drop in pipes.
- Energy use covers the cell only, not pumps, power electronics, drying or compression.

## Background

The structure of the plant and most parameters follow the MathWorks example "PEM Electrolysis System".
This repository is a separate implementation in plain MATLAB and Python. It contains no MathWorks code.

## References

[docs/references.md](docs/references.md) lists the source of every equation and number, and says openly where a source
could not be confirmed.

<!-- related -->
## Related projects

- [Does high pressure in an AEM stack make hydrogen cheaper?](https://github.com/errajat060/high-pressure-aem-stack-design)
- [How much power does an alkaline plant need at part load?](https://github.com/errajat060/alkaline-electrolysis-plant-balance)
- [What does a flexible electrolyzer save on the power market?](https://github.com/errajat060/electrolyzer-day-ahead-market-2025)
- [All my projects](https://github.com/errajat060/energy-modelling-projects)
<!-- /related -->

## Questions and thanks

- **A question or a mistake?** [Open an issue](https://github.com/errajat060/pem-electrolyzer-model/issues/new) or [write to me from my website](https://errajat060.github.io/energy-modelling-projects/#write).
- **Was it useful?** A star helps other people find it. If you use a number, a figure or code, please cite it: GitHub shows "Cite this repository" on the right.

## Use

MIT license: free to use, also commercially, as long as the copyright notice stays.
Issues and pull requests are welcome.
