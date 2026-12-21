# Dinner Picker Web App

Small static web app for choosing a dinner option with random selection, restaurant map links and a responsive interface.

**Repository:** `dinner-picker-web`  
**Technology:** HTML, CSS, JavaScript; optional local static server  
**Visibility:** Public  

Personal browser utility.

[Original detailed guide](README.vi.md)

## Key features

- Browse a list of food choices and choose a random option.
- Interactive confirmation and celebration effects.
- Responsive static interface and map links; notification option is documented.

## Project workflow

Browse choices → random selection → confirmation/celebration → optional map link.

## Repository structure

| Path | Purpose |
| --- | --- |
| [`index.html`](index.html) | Entry page |
| [`style.css`](style.css) | Responsive styling |
| [`app.js`](app.js) | Selection logic and configuration |

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

From the repository root, use an isolated development environment and the commands appropriate for your platform.

```bash
# Open index.html in a modern browser.
# Or serve the repository using a local static web server.
python -m http.server 8000
```

Review notification destinations and remove personal contact details before publishing. Static hosting via GitHub Pages is described in the original guide.

## Verification checklist

Open the page at desktop and mobile widths; check random choice, repeat action and map links. Avoid invoking external notification integrations during local testing.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
