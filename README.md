# Emerenciano Art

A static portfolio website showcasing the work and biography of artist Emerenciano.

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

The gallery pages generate their image lists with JavaScript. Gallery images use native lazy loading to help reduce initial page loading.

## Built with

- HTML, CSS, and JavaScript
- [Bootstrap 5](https://getbootstrap.com/), loaded from a CDN

## Run locally

No build step is required. Open `src/index.html` in a browser, or serve the `src` directory with a local static web server.

## Deployment

The site is deployed to Azure Static Web Apps through the GitHub Actions workflow in `.github/workflows/`. The workflow publishes the contents of `src` when changes are pushed to the `main` branch. It uses the `AZURE_STATIC_WEB_APPS_API_TOKEN_GRAY_DESERT_0E4290E03` repository secret.

## Project structure

```text
src/
  *.html       Site pages
  css/         Stylesheets
  images/      Artwork and other images
  js/          Shared JavaScript
.github/
  workflows/   Deployment workflow
```
