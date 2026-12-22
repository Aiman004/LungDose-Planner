# LungDose Planner

**Educational thermal ablation-zone simulator for lung tissue** — estimate ablation radius, zone volume and safety margin from applied power, treatment time, tissue state and blood perfusion, using a simplified bioheat physics model side-by-side with a k-nearest-neighbour ML surrogate.

Built by **Aiman Naveed** (BS Physics, University of Gujrat) for GenHacks 2026 (Healthcare & Environmental track).

> **Not medical advice.** Educational simulation only. Real ablation planning requires imaging, clinician judgement and validated treatment-planning systems.

## Run it

No build step, no dependencies. Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What it does

- Inputs: tissue state (inflated / deflated / tumour), applied power, treatment time, blood perfusion, distance to a critical structure
- Outputs: ablation radius from the physics model and from the ML surrogate, zone volume, delivered energy, safety margin, and a SAFE / CAUTION / DANGER risk flag
- Radius-growth chart over time (physics vs ML vs critical-structure distance)
- CSV export of the time sweep

## Models

- **Physics:** Pennes-style bioheat reasoning reduced to a calibrated power-law radius model, `r ∝ P^0.38 · t^0.27`, with a tissue-state factor and a perfusion heat-sink correction.
- **ML surrogate:** k-NN regression (k = 7, distance-weighted) over 300 simulated samples generated in-browser from the physics model with seeded noise. It demonstrates an ML surrogate workflow; it is **not** trained on patient or clinical data, and no clinical accuracy is claimed.

All code is original, written for this hackathon; no copyrighted assets, datasets or earlier project code are reused.

## Tech

Single self-contained HTML file: vanilla JavaScript, canvas charts, zero external assets or libraries. Core functions are pure and unit-testable in Node.

## License

MIT — see `LICENSE` if included in the repository, otherwise all code is original work by the author.
