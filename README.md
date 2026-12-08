# Emerenciano Art

A static Astro portfolio website showcasing the work and biography of artist Emerenciano.

Visit the live site: [emerenciano-art.com](https://emerenciano-art.com)

## Site sections

- Home
- Biography
- Paintings
- Drawings
- Symbols
- Atelier
- Contact
- Links

Astro generates the navigation and gallery markup at build time. Gallery images use native lazy loading to help reduce initial page loading.

## Built with

- Astro, HTML, and CSS
- [Bootstrap 5](https://getbootstrap.com/), loaded from a CDN

## Run locally

Install dependencies and start Astro's local development server:

```bash
npm install
npm run dev
```

Build the static production site with `npm run build`. The generated files are written to `dist/`.

## Deployment

The site is deployed to Azure Static Web Apps through the GitHub Actions workflow in `.github/workflows/`. The workflow builds the site and publishes `dist/` when changes are pushed to the `main` branch. It uses the `AZURE_STATIC_WEB_APPS_API_TOKEN_GRAY_DESERT_0E4290E03` repository secret.

## Project structure

```text
src/
  components/  Shared Astro components
  pages/       Generated site pages
  css/          Stylesheets
public/
  images/      Artwork and other images
.github/
  workflows/   Deployment workflow
```
