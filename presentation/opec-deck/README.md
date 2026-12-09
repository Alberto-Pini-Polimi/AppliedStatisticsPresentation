# OPEC Applied Statistics presentation deck

Open `presentation/pmaker.html` in Chrome/Edge/Brave, choose **Open folder** and select this
`opec-deck/` folder, then use **Present**/**Export**.

`STYLE_GUIDE.md` is the binding design/content contract for every slide in this folder: copy its
head skeleton and canvas budget when adding a slide. `../paper-text.txt` is a plain-text extract of
the published PDF used to check every number on the slides.

## Slide order (35 slides; re-time the plan's 47:30 target)

### Opening

| # | File | On screen | Speaker |
|---:|---|---|---|
| 1 | `00-opening/01-paper-title.html` | Paper title, authors, journal | Ali |
| 2 | `00-opening/02-meet-the-team.html` | Three presenter cards (photo, ID, sections) | all |

### 1. Introduction — Ali

| # | File | On screen | Speaker |
|---:|---|---|---|
| 3 | `01-introduction/01-research-question.html` | Four drivers around GHG emissions | Ali |
| 4 | `01-introduction/02-main-objective.html` | The general objective in one sentence: outcome, three drivers, panel ARDL | Ali |
| 5 | `01-introduction/03-specific-objectives.html` | The four specific objectives of §1.1.1 | Ali |
| 6 | `01-introduction/04-study-scope.html` | A 40-year panel of OPEC economies | Ali |

### 2. Why OPEC member states? — Alberto

| # | File | On screen | Speaker |
|---:|---|---|---|
| 7 | `02-why-opec/01-opec-in-energy-system.html` | Thirteen states, one shared tension (energy / development / environment) | Alberto |
| 8 | `02-why-opec/02-why-this-case.html` | A unique case, for five reasons | Alberto |
| 9 | `02-why-opec/03-opec-specific-perspective.html` | A long panel on one group, not a snapshot of many | Alberto |

### 3. Literature review and research gap — Mattia

| # | File | On screen | Speaker |
|---:|---|---|---|
| 10 | `03-literature/01-literature-landscape.html` | One question, many settings (country / region / OPEC) | Mattia |
| 11 | `03-literature/02-where-evidence-splits.html` | Energy and growth agree; FDI and trade do not | Mattia |
| 12 | `03-literature/04-research-gap.html` | Four gaps, each struck out and closed by a design choice (build animation) | Mattia |

### 4. Methodology — Ali

| # | File | On screen | Speaker |
|---:|---|---|---|
| 13 | `04-methodology/01-data-sample.html` | Why Equatorial Guinea is excluded: 13 − 1 → 12 countries × 40 years = 480 (build) | Ali |
| 14 | `04-methodology/02-variables.html` | Table 1: dependent + four independent variables (blue group, Trade included) | Ali |
| 15 | `04-methodology/03-model.html` | The estimating equation, term by term | Ali |
| 16 | `04-methodology/04-what-is-ardl.html` | What ARDL is: the definition plus the AR/DL terms as two cards (build) | Ali |
| 17 | `04-methodology/05-why-panel-ardl.html` | Why panel ARDL fits here: mixed I(0)/I(1), small sample, short + long run | Ali |
| 18 | `04-methodology/06-preliminary-tests.html` | Four checks before the model | Ali |
| 19 | `04-methodology/07-error-correction.html` | Levels for the long run, changes for the short run | Ali |

### 5. Results and discussion — Ali

| # | File | On screen | Speaker |
|---:|---|---|---|
| 20 | `05-results-discussion/01-descriptive-statistics.html` | Levels differ widely across member states (Table 2) | Ali |
| 21 | `05-results-discussion/02-correlations.html` | Energy is the strongest correlation (Table 3) | Ali |
| 22 | `05-results-discussion/03-unit-root.html` | FDI is stationary, the rest are not (Table 4) | Ali |
| 23 | `05-results-discussion/04-cointegration.html` | One long-run relationship exists (Table 5) | Ali |
| 24 | `05-results-discussion/05-short-run.html` | In the short run, little moves (Table 6) | Ali |
| 25 | `05-results-discussion/06-long-run.html` | Three coefficients speak, FDI does not (Table 7) | Ali |
| 26 | `05-results-discussion/07-short-vs-long-run.html` | Impulse now, structure later | Ali |
| 27 | `05-results-discussion/08-interpretation.html` | What the authors take from it: interdependence, inertia, coordination | Ali |

### 6. Concluding remarks — Mattia

| # | File | On screen | Speaker |
|---:|---|---|---|
| 28 | `06-conclusions/01-long-run-findings.html` | What the long run says; the policy balance | Mattia |
| 29 | `06-conclusions/02-contribution-takeaway.html` | What this adds — and what it does not | Mattia |

### 7. Policy recommendations — Alberto

| # | File | On screen | Speaker |
|---:|---|---|---|
| 30 | `07-policy-recommendations/01-energy-efficiency.html` | Squeeze emissions out of energy use | Alberto |
| 31 | `07-policy-recommendations/02-clean-growth.html` | Decouple growth from emissions | Alberto |
| 32 | `07-policy-recommendations/03-fdi-trade-renewables.html` | Investment, trade and renewables (FDI caveat on the slide) | Alberto |

### 8. Limitations and summary — Ali

| # | File | On screen | Speaker |
|---:|---|---|---|
| 33 | `08-limitations-summary/01-limitations.html` | What the design cannot settle + causality caveat | Ali |
| 34 | `08-limitations-summary/02-future-research.html` | Where the next study starts | Ali |
| 35 | `08-limitations-summary/03-final-recap.html` | The whole study in one slide (30-second close) | Ali |

## Design system

- One self-contained file per slide on a fixed **1280 × 720** canvas; Inter; teal `#16786e`
  (positive / main), coral `#b8563c` (negative / counter), gold `#bd8b36`, blue-grey `#557b91`;
  paper-white background, `--card` panels, 1 px `--line` rules.
- Every slide: uppercase kicker with the chapter number, a claim headline, one muted lead line,
  a purpose-built visual (table, coefficient rows, stat row, equation strip, flow, matrix, Venn,
  threshold chart), a takeaway and a `.source` credit that cites the paper section/table.
- Builds: `data-step` reveals are announced by the shared runtime; the highest step is declared in
  `data-steps` on the section. The editor preview and **Export** show all steps; **Present** reveals
  them with the arrow keys / click.
- **Slide counter**: `slideui.js` draws the current/total number in the bottom-right of the canvas in
  Present and in the exported file (big current number, small muted total), like the reference deck.
  The editor preview does not draw it. `.source` lines stop at `right:118px` to clear it.
- Icons are inline 24×24 line SVGs (stroke 1.8); no external images, fonts or scripts on the
  slides. The only local images are the team portraits and the CC BY 4.0 gas-flaring photograph.
- **LaTeX formulas** (slide 15) are typed as math and typeset by MathJax (tex-svg) loaded from
  jsdelivr the first time a slide contains `\[`/`\(`: rendering needs a network connection,
  otherwise the raw TeX remains visible. Display math is hidden until typeset, so nothing
  flashes as source text.
- Reduced-motion preferences disable the entrance animations, counters and build transitions.

## Assets and credits

- `00-opening/portraits/` has `alberto.jpg`, `mattia.jpg`; **`ali.jpg` is still missing** and the team
  slide shows an empty circle and an `[ADD ID]` placeholder for Alieu Gibba.
- `03-literature/assets/nkossa-flare.jpg` — gas flaring, N'Kossa platform, Congo; attribution and
  license text in `03-literature/assets/CREDITS.md`.

## Verification history and current visual refresh

- The earlier deck baseline was rendered headless at 1280 × 720 (Chromium): no content below the 666 px content
  line except the source credit, no horizontal overflow, no clipped text, no JS errors.
- Every number on the new slides was checked against `../paper-text.txt` (Tables 2–7, §4.1–§4.5.2):
  means/SD/min/max, correlations, unit-root orders, bounds-test F and critical values, short-run
  and long-run coefficients with stars and standard errors.
- Accuracy rules kept on the slides: FDI −0.4191 is shown as **negative but not significant**; the
  correlation matrix is labelled as pairwise description, not ARDL; the short run qualifies that the
  differenced regressors are insignificant at 10% while D(GHG)(−1) and the ECT are significant;
  trade is a single `TRADE (% of GDP)` regressor; `lnGDPG` is logged GDP per capita; the EKC is
  explicitly the authors' interpretation, not an estimated inverted U.
- **Current visual refresh:** all 35 HTML slides were reviewed and restyled toward the figure-led level of slides 3, 6 and 7, with takeaway sentence bars removed from every slide at the presenter's request (each slide closes with its source credit only) and data-steps recomputed. The results chapter now runs on distinct visual worlds: 01-descriptive-statistics (20) is an energy road dotted with readings, with the group average standing on it as a dashed ghost - the average member that does not exist, 03-unit-root (22) five stationarity journeys with a Δ detour, 05-short-run (24) a gear machine whose driver gears spin but never grip, 06-long-run (25) a filling-and-draining tank with a dead FDI meter, and 07-short-vs-long-run (26) a one-year magnifier over the long-run curves. HTML structure and build-step ranges passed checks; the refreshed slides have not yet been rendered after these edits. Review them in pmaker Present/Export before using the exported deck.

## Still to do before the talk

- [ ] Add `00-opening/portraits/ali.jpg` and Alieu's student ID on slide 2.
- [ ] Open `pmaker.html`, walk the deck in **Present** (arrow keys through every build), then
      **Export** and re-open `presentation.html` in a fresh tab.
- [ ] Rehearse each block with the timings in `PRESENTATION_PLAN.md` (speaker handovers at the
      chapter changes: 1→2 Alberto, 3→4 Ali, 5→6 Mattia, 6→7 Alberto, 7→8 Ali).
