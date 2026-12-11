# ThompsonSci

**Interactive GCSE science resources** — designed for classroom demonstrations and independent exploration.

Live website: https://thompsonsci.github.io/

## Library

The homepage contains 21 resources: 20 interactive science simulations and one customisable classroom anagram game. The current collection focuses on AQA GCSE Chemistry. Biology and Physics filters are ready for future additions.

## Publishing

GitHub Pages is configured to deploy automatically using `.github/workflows/pages.yml`. Every commit to `main` triggers a new deployment.

## Add a simulation

1. Add the standalone HTML file to `simulations/`.
2. Add a matching card in `index.html` inside the `#cards` element.
3. Set the card's `data-subject`, searchable `data-keywords`, subject/topic labels and launch link.
4. Commit to `main`; GitHub Actions publishes the update automatically.

The simulations are standalone HTML files and do not require a build step or external libraries. The collection is an independent educational resource and is not affiliated with AQA.
