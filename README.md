# PM Case Studies

Product management case studies with detailed model solutions, alternates, follow-ups, traps and rubrics. Company numbers are hypothetical teaching data.

Live site (once GitHub Pages is enabled): https://atharvagondkar.github.io/pm-case-studies/

## Build locally

```bash
python3 build_site.py --clean
python3 -m http.server -d _site 8080
```

No dependencies. Content lives in `content/*.md` (front matter: title, group, order).

## Publishing

`.github/workflows/pages.yml` builds and deploys on push to `main`.
One-time setup: **Settings → Pages → Source: GitHub Actions**, then re-run the workflow.
