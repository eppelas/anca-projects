# Anca Projects

Standalone project index extracted from the Creative Taste Bot projects page.

## Preview

Use `! Open Anca Projects Preview.command` or `! Open Anca Projects Preview.app` from this folder.

The project is static HTML/CSS/JS. Project cards are driven by:

- `projects-manifest.json`
- `projects-manifest.js`
- `projects/assets/`

## GitHub Pages

The repository is configured for GitHub Pages through `.github/workflows/pages.yml`.
It publishes the static project root directly, with no build step.

## Add Projects

Add new cards to both manifest files until a generator script is added. Keep `projects-manifest.json` as the readable source, then mirror the same object in `projects-manifest.js` under `window.PROJECTS_MANIFEST`.

Project entries can include an optional `gallery` array for real screenshots. Keep gallery images in `projects/assets/`, and use `actionLabel` when the CTA should be more specific than `Open Project`.

## Rollback

To roll back this extraction, move the `Anca Projects` folder to Trash. The source files in `evalv : Creative Taste Bot/generated-animations/` were left unchanged.
