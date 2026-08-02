# Personal Portfolio

A simple static portfolio built with HTML, Tailwind CSS, and vanilla
JavaScript. There is no frontend framework or runtime dependency.

## Run locally

```bash
npm install
npm run dev
```

The local server prints its URL in the terminal.

## Customize

- Update text, links, experience, and projects in `public/index.html`.
- Update the printable résumé in `public/resume.html`.
- Update contact form behavior in `public/script.js`.
- Adjust design tokens and reusable styles in `src/input.css`.

## Commands

```bash
npm run dev
npm run build
npm run check
```

## Deploy to GitHub Pages

Push the `main` branch to GitHub. The included GitHub Actions workflow builds
Tailwind and deploys the generated static site from `public/` to GitHub Pages.

In the repository's **Settings → Pages**, set **Source** to **GitHub Actions**.
