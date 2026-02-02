# WeAfrica Innov Static Site

This repository hosts the static HTML export for the WeAfrica Innov website. It is configured to deploy to GitHub Pages via the existing workflow in `.github/workflows/static.yml`.

## Local preview

Open `index.html` directly in your browser, or use a simple static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

Pushes to the `main` branch trigger the GitHub Pages workflow. Once the workflow completes, the site will be available at the GitHub Pages URL for this repository.
