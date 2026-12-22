# Electric Propulsion Explorer

Third calculator in the Rocket Engine Explorer family (chemical, thermal, electric). An interactive trade-study tool for electric propulsion: pick a power plant, a thruster and a propellant, set Isp, power and mission, and every figure (thruster physics, power processing, power-plant and radiator mass, thruster wear-out, payload) is recomputed live.

## Contents
- `js/electric.js` – the model (shared by the page and the calibration scripts)
- `data/presets.json` – real thrusters and concepts, with published performance where it exists
- `data/ep_calibration.json` – fitted constants, residuals and leave-one-out errors
- `calibration/calibrate.js` – fits the ion and Hall constants; `check.js` prints every preset; `sweep.js` runs 22,680 combinations and checks the energy balance
- `web/template.html`, `web/style.css` – the page; `build.py` inlines them into `web/index.html` (site) and `dist/Electric Propulsion Explorer.html` (offline single file)

Build: `python3 build.py`. Calibrate: `node calibration/calibrate.js`.

## What is modelled
**Thrusters (17):** gridded ion (DC, RF/microwave, dual-stage four-grid), Hall (unshielded SPT, magnetically shielded, anode-layer TAL, cusped-field HEMPT), electrospray, FEEP, self-field and applied-field MPD, VASIMR, electrodeless ECR/helicon, pulsed inductive (PIT), ablative PPT, mass driver, and a propellantless plasma magnet sail (Wind Rider, calibrated to JOVE: Freeze et al., PASP 134, 023001, 2022 — 2500 ampere-turns and a 100 km bubble cap at 1 au give 300 km/s in 24 days for 21.3 kg).
**Power plants (14):** silicon, triple-junction rigid, roll-out and thin-film solar; RTG and Stirling radioisotope; fission with Stirling, thermoelectric, thermionic, Brayton and Rankine conversion; D-³He fusion (speculative); beamed laser-to-PV and microwave.
**Technology level:** near-term hardware, or futuristic (Drexler's *Nanosystems* diamondoid structure and electronics, room-temperature superconductors). Physics-limited items (shields, criticality, isotope W/g, cell and converter efficiencies, ionisation costs, vacuum breakdown) are unchanged.

## Physics in brief
- Ion: beam voltage from Isp; beam current density from Child–Langmuir (gap opens with voltage at ~3.5 kV/mm), so grid size follows; ion production cost ∝ ionisation energy × (1 + 5 cm/D). DS4G extracts at ~3 kV and accelerates separately.
- Hall: discharge voltage = ion energy + fixed coupling loss; current and mass utilization grow with channel size; channel sized by an anode mass-flux limit.
- Electrospray/FEEP: field emission, polydispersity or droplet mass losses, emitter count from current per emitter.
- MPD: Maecker self-field thrust (μ0 J²/4π)(ln ra/rc + ¾) plus applied-field swirl term; electrode falls and frozen-flow losses; onset ratio J/J* checked.
- VASIMR/ECR: ionisation cost per ion plus heating coupling; superconducting magnet energy B²V/2μ0 sets magnet mass; gyroradius vs bore checked.
- PIT/PPT: circuit coupling vs pulse energy, frozen-flow and mass-utilization losses; switch life in shots.
- Power plants: solar cell temperature from radiative balance, temperature and low-intensity derating; radioisotope decay over the burn; reactor core, shadow shield, converter and radiator (σT⁴) masses; fusion and beamed receivers.
- Mission: propellant = flow × thrusting time; start mass from the rocket equation; payload = what is left after the propulsion system; Stuhlinger-style payload-vs-Isp optimum.

## Accuracy
Ion: two constants fitted to NSTAR, NEXT-C, XIPS-25, T6, XIPS-13: within ±4% (leave-one-out ≤7%). Hall: three constants fitted to SPT-100, PPS-1350, SPT-140, BHT-200, BHT-600, AEPS: within ±9% (leave-one-out ≤13%). Everything else is checked against published figures but not fitted (VASIMR VX-200 −2%, Li AF-MPD +3%, PIT MkV −14%, HEMPT −2%; FEEP, NPT30-I2 and μ10 read high because their published power includes power processing). Masses are parametric estimates for trade studies.

## Sources (public)
Goebel & Katz, *Fundamentals of Electric Propulsion* (JPL, 2008); Jahn, *Physics of Electric Propulsion* (1968); NASA/JPL NSTAR and NEXT papers (Brophy; Soulas; Patterson); Boeing XIPS and QinetiQ T6 data sheets; Fakel SPT-100/140, Safran PPS-1350, Busek BHT-200/600 data sheets; Hofer et al. on magnetic shielding and AEPS/HERMeS; Hall et al. on the X3; Bramanti/Walker/Fearn on DS4G; Polk et al. HiPEP; Lozano/MIT on iEPS; Enpulsion IFM Nano; Polzin, *Comprehensive Review of Planar Pulsed Inductive Plasma Thruster Research* (2011); Choueiri on MPD scaling and onset; Longmier et al. VX-200 performance (2011); NASA EO-1 PPT reports; Kilopower/KRUSTY (Gibson et al. 2018); SP-100, JIMO/Prometheus and SNAP-50 studies; O'Neill mass-driver reaction engine (1979); Brophy NIAC 2017 laser-electric propulsion.

## How this was built
Model, calibration and interface written with an AI assistant (Claude) under the author's direction, using public data only; every feature tested headlessly.
