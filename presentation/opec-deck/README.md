# OPEC Applied Statistics presentation deck

Open `presentation/opec-deck/` with `presentation/pmaker.html`.

## Slide order

- `00-opening/01-paper-title.html` — centered paper title and authors.
- `00-opening/02-meet-the-team.html` — three presenter profiles, revealed one by one.
- `01-introduction/01-research-question.html` — four dimensions examined in relation to GHG emissions.
- `01-introduction/02-motivation.html` — economic activity, energy use and environmental performance.
- `01-introduction/03-objectives.html` — variables and short-run / long-run objective.
- `01-introduction/04-study-scope.html` — sample, period, observations and data source.

## Portraits and IDs

Add portrait files to `00-opening/portraits/` with exact names `alberto.jpg`, `mattia.jpg`, and `ali.jpg`. The updated pmaker scans image files and inlines local image data into its slide iframes and exports. Replace `[ADD ID]` with the correct student IDs.

## Animations

Only revealable content has consecutive `data-step` values. Static titles and section labels remain visible. SVGs are static and deliberately simple; no CSS transform is applied to stepped SVG elements.
