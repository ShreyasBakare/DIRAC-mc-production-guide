# FCC-ee MC Production Guide

Documentation for submitting Monte Carlo productions for FCC-ee using iLCDirac. Covers fast simulation (Delphes/IDEA) and full simulation (Geant4/CLD and IDEA), with a complete config reference and troubleshooting section.

**Live site:** https://shreyasbakare.github.io/DIRAC-mc-production-guide

---

## Building locally

```bash
pip install -r requirements.txt
mkdocs serve
```

Open http://127.0.0.1:8000 in a browser.

## Deploying

Pushes to `main` trigger GitHub Actions to build and deploy to GitHub Pages automatically via `.github/workflows/deploy.yml`.

Manual deploy:

```bash
mkdocs gh-deploy
```

## Contributing

Open a pull request against `main`. Documentation source is in `docs/`. The site rebuilds on merge.
