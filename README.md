# MACHINING//SIM — Virtual Machining Simulator

A static, browser-based prototype for comparing illustrative machining responses across turning/milling configurations, materials and machining atmospheres.

## Run locally
Open `index.html` in a modern browser. No server, package manager, API key or installation is required.

## Publish publicly with GitHub Pages
1. Create a GitHub account (if you do not already have one).
2. Create a new **public** repository, e.g. `machining-sim`.
3. Upload `index.html` and this `README.md` to the repository root.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. Wait for GitHub Pages to publish. Your public link will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/machining-sim/`

## Features
- Turning and milling interface (drilling listed as comparison-only)
- Ti-6Al-4V, IN718, SS316L, Inconel 625 and generic alloy selection
- Dry, flood, MQL, cryogenic, hybrid MQL, vegetable-oil MQL, HF-IL MQL and nanofluid MQL comparison
- Illustrative flank wear, rake crater depth, temperature and Ra outputs
- CSV export of atmosphere comparison

## Scientific limitations
This is a **demonstration prototype**, not a validated machining model. The current equations and relative material/atmosphere factors are illustrative. The ML selector is a placeholder and does not train or load an ML model. No experimental dataset from Google Scholar or any publication is embedded in this application. Do not use the numerical outputs for process planning, safety decisions or scientific conclusions.

For research deployment, replace the demo equations with calibrated process-specific models, retain the experimental source and measurement metadata, and validate against independent experimental runs. Keep separate models for turning, milling and drilling and for each relevant material/tool/coating combination.

## Privacy
The application runs entirely in the user's browser. It does not transmit or collect input data.
