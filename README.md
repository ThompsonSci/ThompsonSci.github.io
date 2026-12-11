# ThompsonSci
Interactive GCSE science simulations. Static HTML, CSS and JavaScript; no installation or build step.

## Publish on GitHub Pages
1. Create a public repository called `ThompsonSci.github.io` under the `ThompsonSci` account (assuming that is your username).
2. Upload the contents of this folder, including `index.html` and the `simulations` folder. Commit to `main`.
3. Open Settings → Pages. Under Build and deployment choose Deploy from a branch, `main`, `/(root)`, then Save.
4. Once GitHub reports a successful deployment, visit https://thompsonsci.github.io/.

## Run locally
Extract the ZIP and open `index.html` in a browser. All simulations are local and do not require external libraries.

## Add a simulation
Put its standalone HTML file in `simulations/`. Copy an existing `<article class="sim-card">` in `index.html`, change its subject, keywords, title, description, illustration and launch link. The filters and result count automatically include it. Biology and Physics categories are ready but currently empty.

The two included simulations are the existing chromatography v15 and atmosphere v5, unchanged. Topic references C8 and C9 are shorthand for the relevant GCSE Chemistry topic areas; not official AQA resources.
