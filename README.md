# Michele Vittorio

Applied machine learning and geospatial analytics for national security, criminal justice, energy and the environment.

I direct a university applied-analytics center and teach data analytics, visualization, and AI for criminal justice and national security. This account holds my personal open-source work. Views and code are my own and are not endorsed by my employer.

Most of what is here turns free satellite, sensor and administrative data into something a decision-maker can use. All of it is MIT-licensed, so feel free to use it in an agency, a classroom, a newsroom or an NGO.

---

## Remote sensing and Earth observation

| Repository | What it does |
|---|---|
| [venice-lagoon-boats](https://github.com/mvittorio-dev/venice-lagoon-boats) | Small boats in the Venice lagoon from Sentinel-2, moving or standing, and what Sentinel-1 sees on the same days: the code for our *Remote Sensing* (2026) paper, plus an improved detector that finds 81% of the authors' annotated boats against 64% for the published rule |
| [eo-change-detection](https://github.com/mvittorio-dev/eo-change-detection) | Sentinel-2/Landsat change detection: IR-MAD, CVA, burn severity and ML classifiers for disasters, construction, floods and deforestation |
| [s1s2-small-objects](https://github.com/mvittorio-dev/s1s2-small-objects) | CFAR ship detection on Sentinel-1, RX detection on Sentinel-2, object features and SAR↔AIS fusion to find dark vessels |
| [climate-data-fusion](https://github.com/mvittorio-dev/climate-data-fusion) | Download, QC, bias-correct and merge ERA5/CHIRPS/station data; triple collocation without ground truth |

## GeoAI and foundation models

| Repository | What it does |
|---|---|
| [geofm-italy](https://github.com/mvittorio-dev/geofm-italy) | Tests Earth-observation foundation models (AlphaEarth, Prithvi-EO-2.0, TerraMind) against raw Sentinel-2 on Italian soil carbon, landslides, land cover, solar farms and land take, scoring each in regions it never saw and with few labels |

First results: AlphaEarth explains about a third of topsoil carbon variation in a part of Italy it was not trained on, where location alone fails, and it flags the May 2023 Emilia-Romagna landslides with an AUC of 0.98, but already 0.93 from the year *before* the rain. Short GeoAI sections in the other repos will reuse its evaluation code.

## National security and defence

| Repository | What it does |
|---|---|
| [maritime-domain-awareness](https://github.com/mvittorio-dev/maritime-domain-awareness) | AIS analytics: going dark, spoofing, ship-to-ship transfers, slow transits over undersea cables |
| [conflict-early-warning](https://github.com/mvittorio-dev/conflict-early-warning) | PRIO-GRID conflict forecasting with leakage-free validation compared against a persistence baseline |
| [influence-ops-analytics](https://github.com/mvittorio-dev/influence-ops-analytics) | Propaganda narratives and coordinated inauthentic behaviour, with an X/Twitter API v2 module |
| [wargame-analytics](https://github.com/mvittorio-dev/wargame-analytics) | Lanchester, stochastic and salvo models, Monte Carlo, ML surrogates and Sobol sensitivity, for teaching and analysis |

## Criminal justice

| Repository | What it does |
|---|---|
| [justice-ml-audit](https://github.com/mvittorio-dev/justice-ml-audit) | Hotspot forecasting (PAI/PEI), the predictive-policing feedback loop and a fix, risk-tool fairness audits |
| [ambient-population-citations](https://github.com/mvittorio-dev/ambient-population-citations) | Traffic citations → resident vs. transit population → the right denominator for crime rates |
| [trafficking-ads-to-crypto](https://github.com/mvittorio-dev/trafficking-ads-to-crypto) | From dark-web ads to crypto payments: a counter-trafficking pipeline (text-only crawl, ad indicators, linked ads, wallet clustering and tracing to exchanges), shown on synthetic data |

## Oil and gas

| Repository | What it does |
|---|---|
| [licensing-rounds-tracker](https://github.com/mvittorio-dev/licensing-rounds-tracker) | Worldwide licensing rounds and lease sales, onshore and offshore: deadlines, awards, competition, with a link to the official source for every entry |
| [oil-gas-leak-watch](https://github.com/mvittorio-dev/oil-gas-leak-watch) | Leak monitoring from satellites: Sentinel-2 methane plumes and emission rates, TROPOMI hotspots, Sentinel-1 oil slicks, open and commercial detections |
| [prospect-hub](https://github.com/mvittorio-dev/prospect-hub) | Self-hosted app for teams to share and version prospects: Monte Carlo volumes, chance of success, EMV, portfolio, audit trail |
| [well-log-toolkit](https://github.com/mvittorio-dev/well-log-toolkit) | Read LAS files, QC, petrophysics (Vsh, porosity, Archie Sw, Pickett, net pay) and blind-well ML facies prediction |
| [flaring-methane-watch](https://github.com/mvittorio-dev/flaring-methane-watch) | VIIRS Nightfire flare catalogue, volume, CO₂ and methane slip, routine-flaring compliance |
| [subsurface-prospectivity](https://github.com/mvittorio-dev/subsurface-prospectivity) | Oil, gas, geothermal and mineral prospectivity with spatial block cross-validation |

Each has a TECHNICAL_NOTES.md with the method details, assumptions, worked examples and known limits. The first four connect to ArcGIS Pro, QGIS and GeoLibre through an OGC API feature service, plug-ins and GIS file exports.

## Energy, environment and population

| Repository | What it does |
|---|---|
| [solar-siting](https://github.com/mvittorio-dev/solar-siting) | Ground-mount siting (DEM, irradiation, LCOE, AHP, ML) and rooftop potential from LiDAR |
| [dasymetric-mapping](https://github.com/mvittorio-dev/dasymetric-mapping) | Population, energy and water from areal totals to grid cells; Degree of Urbanisation and population dynamics |

---

### For students

Most repositories outside the oil and gas section have a LEARNING.md: the questions and exercises I use when teaching with it, with pointers to the code, hands-on exercises whose results you can reproduce, and answer sketches to open after trying. They were written for my students, but anyone learning these methods is welcome to use them, and corrections or better answers are always welcome. A good place to start is [eo-change-detection](https://github.com/mvittorio-dev/eo-change-detection/blob/main/LEARNING.md) for remote sensing, [justice-ml-audit](https://github.com/mvittorio-dev/justice-ml-audit/blob/main/LEARNING.md) for machine learning and fairness, or [wargame-analytics](https://github.com/mvittorio-dev/wargame-analytics/blob/main/LEARNING.md) for modelling and simulation.

### How the repos are built

Each one runs right after install: it ships with data (synthetic data with a known right answer, unless real data can be included), a demo script, and tests that run on every push. Loaders point to free sources such as Copernicus, NASA, NOAA, USGS, ACLED and open government data. Validation uses spatial or temporal splits and simple baselines, because random splits flatter most models in these fields. Every README says what the method can and cannot support.

I write this code with the help of AI tools.
