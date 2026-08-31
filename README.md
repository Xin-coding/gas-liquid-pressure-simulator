# Gas–Liquid Pressure Difference Simulator

An interactive, responsive demonstration of the pressure difference between a liquid line and a gas line, visualized with a U-tube and a massless, frictionless foam stopper.

## Model

- Working liquid: water, density 998 kg/m³
- Liquid and gas pressure range: 0–50 mbar
- Static relation: `Δh = [P_liq − P(g)] / (ρg)`
- Zero-displacement reference: centreline elevation of the T connection
- Pressure unit: mbar
- Displacement unit: cm

The transient animation includes damping of the bulk liquid response. Foam mass and stopper–wall friction are neglected.

## Run locally

Open `index.html` in a modern browser. The simulator is self-contained and has no external runtime dependencies.

Query parameters can set reproducible states, for example:

`?pliq=50&pg=0&instant=1`

## License

This repository is provided for scientific demonstration and educational use.
