# Michele Vittorio

**Applied machine learning & geospatial analytics for national security, criminal justice and environmental policy**

I direct a university applied-analytics center and teach data analytics, visualization, and AI for criminal justice and national security. This account holds my personal open-source work. Views and code are my own and are not endorsed by my employer.

I build open, tested and reusable tools that turn free satellite, sensor and administrative data into evidence for decisions. Everything here is MIT-licensed: use it in your agency, classroom, newsroom or NGO.

---

## 🛰️ Remote sensing and Earth observation

| Repository | What it does |
|---|---|
| [**eo-change-detection**](https://github.com/mvittorio-dev/eo-change-detection) | Sentinel-2/Landsat change detection: IR-MAD, CVA, burn severity and ML classifiers for disasters, construction, floods and deforestation |
| [**s1s2-small-objects**](https://github.com/mvittorio-dev/s1s2-small-objects) | CFAR ship detection on Sentinel-1, RX detection on Sentinel-2, object features and SAR↔AIS fusion to find dark vessels |
| [**climate-data-fusion**](https://github.com/mvittorio-dev/climate-data-fusion) | Download, QC, bias-correct and merge ERA5/CHIRPS/station data; triple collocation without ground truth |

## 🛡️ National security and defence

| Repository | What it does |
|---|---|
| [**maritime-domain-awareness**](https://github.com/mvittorio-dev/maritime-domain-awareness) | AIS analytics: going dark, spoofing, ship-to-ship transfers, **slow transits over undersea cables** |
| [**conflict-early-warning**](https://github.com/mvittorio-dev/conflict-early-warning) | PRIO-GRID conflict forecasting with leakage-free validation and an honest persistence baseline |
| [**influence-ops-analytics**](https://github.com/mvittorio-dev/influence-ops-analytics) | Propaganda narratives and coordinated inauthentic behaviour, with an X/Twitter API v2 module |
| [**wargame-analytics**](https://github.com/mvittorio-dev/wargame-analytics) | Lanchester, stochastic and salvo models, Monte Carlo, ML surrogates and Sobol sensitivity, for teaching and analysis |

## ⚖️ Criminal justice

| Repository | What it does |
|---|---|
| [**justice-ml-audit**](https://github.com/mvittorio-dev/justice-ml-audit) | Hotspot forecasting (PAI/PEI), the predictive-policing feedback loop and a fix, risk-tool fairness audits |
| [**ambient-population-citations**](https://github.com/mvittorio-dev/ambient-population-citations) | Traffic citations → resident vs. transit population → the right denominator for crime rates |

## 🛢️ Oil and gas

| Repository | What it does |
|---|---|
| [**licensing-rounds-tracker**](https://github.com/mvittorio-dev/licensing-rounds-tracker) | Worldwide licensing rounds and lease sales, onshore and offshore: deadlines, awards, competition, with a link to the official source for every entry |
| [**oil-gas-leak-watch**](https://github.com/mvittorio-dev/oil-gas-leak-watch) | Leak monitoring from satellites: Sentinel-2 methane plumes and emission rates, TROPOMI hotspots, Sentinel-1 oil slicks, open and commercial detections |
| [**prospect-hub**](https://github.com/mvittorio-dev/prospect-hub) | Self-hosted app for teams to share and version prospects: Monte Carlo volumes, chance of success, EMV, portfolio, audit trail |
| [**well-log-toolkit**](https://github.com/mvittorio-dev/well-log-toolkit) | Read LAS files, QC, petrophysics (Vsh, porosity, Archie Sw, Pickett, net pay) and **blind-well** ML facies prediction |
| [**flaring-methane-watch**](https://github.com/mvittorio-dev/flaring-methane-watch) | VIIRS Nightfire flare catalogue, volume, CO₂ and methane slip, routine-flaring compliance |
| [**subsurface-prospectivity**](https://github.com/mvittorio-dev/subsurface-prospectivity) | Oil, gas, geothermal and mineral prospectivity with **spatial block cross-validation** |

The first four connect to **ArcGIS Pro, QGIS and GeoLibre** through an OGC API feature service, plug-ins and GIS file exports.

## 🌍 Energy, environment and population

| Repository | What it does |
|---|---|
| [**solar-siting**](https://github.com/mvittorio-dev/solar-siting) | Ground-mount siting (DEM, irradiation, LCOE, AHP, ML) and **rooftop potential** from LiDAR |
| [**dasymetric-mapping**](https://github.com/mvittorio-dev/dasymetric-mapping) | Population, energy and water from areal totals to grid cells; Degree of Urbanisation and population dynamics |

---

### Principles shared by every repo

- ✅ **Runs out of the box.** Each repo ships a synthetic dataset with known ground truth, a demo and a test suite in CI.
- 🔓 **Free data first.** Loaders and links point to Copernicus, NASA, NOAA, USGS, ACLED and open government data.
- 📏 **Honest validation.** Spatial and temporal cross-validation, calibration, and comparison against simple baselines.
- 🧭 **Responsible use.** Each README states what the method can and cannot support.
- 🤖 **AI-assisted, openly.** Built with modern AI-assisted development tools; contributions are disclosed in each repository's commit history.

📫 Reach me at [mvittorio.dev@proton.me](mailto:mvittorio.dev@proton.me)
