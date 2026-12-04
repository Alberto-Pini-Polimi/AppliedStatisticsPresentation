# OPEC Applied Statistics presentation deck

Open `presentation/opec-deck/` with `presentation/pmaker.html`.

## Slide order

### Opening

- `00-opening/01-paper-title.html` — centered paper title and authors.
- `00-opening/02-meet-the-team.html` — three presenter profiles, revealed one by one.

### 1. Introduction — Ali

- `01-introduction/01-research-question.html` — four dimensions examined in relation to GHG emissions.
- `01-introduction/02-objectives.html` — three objectives: assess, distinguish, inform.
- `01-introduction/03-study-scope.html` — sample, period, observations and data source.

### 3. Literature review and research gap — Mattia

- `03-literature/01-literature-landscape.html` — single-country, regional and OPEC-focused evidence, with a gas-flaring photograph.
- `03-literature/02-where-evidence-splits.html` — which signs are settled and which are contested.
- `03-literature/03-closest-evidence.html` — Ostic et al. (2022), Yusuf et al. (2020), Kahia et al. (2019).
- `03-literature/04-research-gap.html` — four gaps and the design that answers them.

### 6. Concluding remarks — Mattia

- `06-conclusions/01-long-run-findings.html` — long-run coefficients, short-run dynamics, adjustment.
- `06-conclusions/02-contribution-takeaway.html` — contribution, limits of the claims, central message.

The remaining sections (02, 04, 05, 07, 08) follow the same convention: a two-digit folder prefix and slides numbered from `01` inside each folder.

## Portraits and IDs

`00-opening/portraits/` already contains `alberto.jpg` and `mattia.jpg`; add `ali.jpg` to complete the team slide. The pmaker scans image files and inlines local image data into its slide iframes and exports.

## Image credits

The literature opener uses a CC BY 4.0 photograph. Full attribution and the source link are in `03-literature/assets/CREDITS.md`.

## Motion and icons

- Titles, rows and cards enter with a short staggered fade-and-rise.
- Dots, signs and key icons pop in; the photograph has a slow zoom.
- The panel metrics and the long-run coefficients count up once, then settle.
- The takeaway is the only build on each slide: it rises in and its accent bar grows.
- Icons are inline line SVGs, 16–26 px, in the deck's teal/coral palette.

Only revealable content has consecutive `data-step` values. Static titles and section labels remain visible. Reduced-motion preferences disable the entrance, count-up and bar animations.
