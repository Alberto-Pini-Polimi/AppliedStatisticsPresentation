# Applied Statistics — Presentation Plan

**Reference paper:** Alieu Gibba, Lamin Jammeh, and Mamadou Alieu Jallow (2024), “Effect of energy consumption, foreign direct investment, and economic growth on greenhouse gas emissions in OPEC member states: evidence from panel data analysis”, *Frontiers in Environmental Economics*, 3:1428754. DOI: [10.3389/frevc.2024.1428754](https://doi.org/10.3389/frevc.2024.1428754).

**Purpose of this file:** turn the paper into a presentation plan that can be implemented with `presentation/pmaker.html`. The content below is restricted to what the paper states. Where the article's wording or reporting needs care, this file flags it rather than silently correcting or extending it.

---

## 1. Presentation target and narrative

- **Target speaking time:** approximately **47 minutes 30 seconds** (excluding questions).
- **Expected deck size:** **34 slides**. This is a planning target, not a requirement to put one paragraph on every slide.
- **Order:** follow the paper's main progression: motivation and research question → OPEC context → literature and gap → methodology → results → discussion → conclusions → policy recommendations.
- **Speakers:** preserve the allocation in `AliSeparation.jpg`:
  - **Ali:** Introduction; Methodology; Results and Discussion; Limitations and Summary.
  - **Alberto:** Why OPEC Member States?; Policy Recommendations.
  - **Mattia:** Research Gap in the Literature; Concluding Remarks.

The published paper places its limitations subsection inside the Introduction (§1.4), while the group's handwritten allocation places “Limitations of the Study and Summary” at the end. For the oral presentation, treat limitations in the final assigned block so that the agreed ownership is preserved. The rest of the narrative follows the paper's main section order.

### Timing by speaker and chapter

| Presentation block | Speaker | Time |
|---|---:|---:|
| 1. Introduction and objectives | Ali | 4:00 |
| 2. Why OPEC member states? | Alberto | 3:30 |
| 3. Literature review and research gap | Mattia | 7:00 |
| 4. Methodology | Ali | 8:00 |
| 5. Results and discussion | Ali | 15:00 |
| 6. Concluding remarks | Mattia | 3:00 |
| 7. Policy recommendations | Alberto | 3:30 |
| 8. Limitations and summary | Ali | 3:30 |
| **Total** |  | **47:30** |

This duration gives enough room to explain the data, model, tests, and estimates rather than merely reading coefficient values. Rehearsal should determine the final pacing.

---

## 2. Slide-by-slide content plan

The timings below sum to 47:30. The “what to say” column is a speaking guide, not text to copy verbatim onto slides. Keep slide text short and explain the details orally.

### Block 1 — Introduction and objectives (Ali, 4:00)

| # | Time | Slide | Concepts to explain from the paper |
|---:|---:|---|---|
| 1 | 0:30 | Title and paper | State the full title, authors, journal, and year. Set the scope: the relationship between energy consumption, FDI, economic growth, trade, and GHG emissions in OPEC member states. |
| 2 | 0:50 | The central research question | Frame the question exactly around the variables studied: how are FDI, energy use, economic growth, and trade associated with GHG emissions in OPEC economies? Avoid turning the question into a causal claim. |
| 3 | 1:15 | Motivation and background | The paper connects economic development and industrialization with energy use; it notes that countries seek growth and higher living standards and attract FDI, while these processes may coincide with higher GHG emissions. Explain why the environmental dimension matters to the authors. |
| 4 | 1:25 | Research objectives | Present the general objective and the specific aims: examine fossil-fuel/energy consumption, FDI and possible technology/efficiency effects, economic growth, and the role of trade flows; introduce the intended policy implications. |

**Transition:** the authors focus on OPEC because its members occupy a distinctive position at the intersection of oil and gas, economic development, and environmental sustainability.

### Block 2 — Why OPEC member states? (Alberto, 3:30)

| # | Time | Slide | Concepts to explain from the paper |
|---:|---:|---|---|
| 5 | 1:00 | OPEC in the global energy system | The paper describes OPEC as a group of 13 member states with an important role in the global oil industry. Explain why the group's energy role makes its environmental outcomes relevant. |
| 6 | 1:30 | Why this group is a distinctive case | Cover the reasons given in §1.2: dependence on oil and gas production; large fossil-fuel consumption associated with energy-intensive industry and available energy resources; significant FDI, especially in the energy sector; international environmental commitments; and the need to consider a transition towards a low-carbon economy. |
| 7 | 1:00 | The study's OPEC-specific perspective | Explain the paper's stated aim to provide evidence specific to OPEC rather than relying only on broad country groups. Link this context to the paper's focus on FDI, energy use, economic growth, trade, and GHG emissions. Do not add a country-by-country profile: the paper does not provide one in this discussion. |

**Transition:** after motivating the OPEC context, the paper positions its question against previous empirical findings and identifies what remains underexplored.

### Block 3 — Literature review and research gap (Mattia, 7:00)

| # | Time | Slide | Concepts to explain from the paper |
|---:|---:|---|---|
| 8 | 1:40 | What previous studies investigate | Summarize the literature themes covered in §2.1: relationships among FDI, energy consumption, economic growth, renewable energy, trade, and CO₂/GHG emissions. The paper reviews studies across individual countries, developing/emerging economies, regional groups, and OPEC-related contexts. |
| 9 | 1:40 | Why previous findings are not uniform | Explain that the reviewed studies report different signs and effects for FDI and trade, while energy consumption and economic growth are often associated with higher emissions. Use only a few examples actually cited in the paper rather than listing every reference. The paper discusses the pollution-haven hypothesis as part of this debate. |
| 10 | 1:40 | The evidence closest to OPEC | Mention the OPEC-related studies discussed by the authors. For example, the paper reports that Ostic et al. (2022) found positive associations for oil/gas exports and GDP with CO₂ emissions and a negative association for FDI; Yusuf et al. (2020), studying African OPEC economies, found positive influences of GDP growth and energy use on GHG emissions. |
| 11 | 2:00 | Research gap addressed by this paper | Organize §2.2 into four points: (1) few studies focus exclusively on OPEC; (2) many studies use cross-sectional or shorter time windows rather than long-run panel evidence; (3) the ARDL approach is less used in this specific OPEC context; (4) the role of trade flows and empirical, OPEC-relevant policy recommendations is underexplored. End with how this paper responds to those gaps. |

**Transition:** the paper addresses the gap using a panel dataset and a Panel ARDL framework intended to distinguish short-run from long-run relationships.

### Block 4 — Methodology (Ali, 8:00)

| # | Time | Slide | Concepts to explain from the paper |
|---:|---:|---|---|
| 12 | 1:15 | Dataset and sample | 12 of the 13 OPEC countries; annual data from 1983 to 2022; source: World Development Indicators (World Bank). Equatorial Guinea is excluded because GHG-emissions and energy-consumption data are missing. The panel contains 480 observations in the reported tables. |
| 13 | 1:30 | Variables and measurement | Dependent variable: GHG emissions, proxied by CO₂ as a percentage of total fuel combustion. Explanatory variables: FDI net inflows (% of GDP), fossil-fuel energy use (% of total energy use), and GDP per capita in current US dollars (entered in logarithmic form in the model). Control variable in Table 1/model: trade (% of GDP). Explain that these are the paper's operational definitions, not generic definitions. |
| 14 | 1:30 | Model specification | Show the paper's baseline relationship: GHG is a function of FDI, energy consumption, GDP per capita, and trade. Then show the reported equation with the country-specific effect and disturbance term: `GHG_it = β0 + β1 FDI_it + β2 EC_it + β3 lnGDPG_it + β4 TRADE_it + α_i + ε_it`. Explain the country index `i` and time index `t`. |
| 15 | 1:30 | Why panel ARDL? | The authors choose the Pesaran et al. (2001) ARDL bounds approach to examine both short-run and long-run relationships. The paper motivates the choice by the mixed orders of integration among variables and the small-sample setting. Explain the goal of distinguishing immediate dynamics from long-run coefficients; do not teach unreported estimator variants. |
| 16 | 1:15 | Preliminary statistical checks | Describe the sequence used: descriptive statistics; correlation matrix; panel unit-root tests (Levin–Lin–Chu, Im–Pesaran–Shin, and Hadri LM); and the ARDL bounds cointegration test. Explain why stationarity is checked before estimating the dynamic model. |
| 17 | 1:00 | ARDL and error-correction logic | Introduce the reported ARDL(3,1,1,1) specification. Explain at a high level that differenced terms represent short-run dynamics, while the levels relationship captures the long-run association. The error-correction term describes adjustment back towards the long-run relationship. |

**Transition:** with the sample, variables, and estimation strategy established, the next part walks through the evidence in the same order as the Results section.

### Block 5 — Results and discussion (Ali, 15:00)

| # | Time | Slide | Concepts and reported results |
|---:|---:|---|---|
| 18 | 1:30 | Descriptive statistics | Present the main descriptive picture from Table 2 (480 observations): mean GHG = 47.477 (SD 12.456); mean energy consumption = 73.942 (SD 32.895); mean FDI = 1.674 (SD 4.85); mean `lnGDPG` = 8.428 (SD 1.282); mean trade = 76.347 (SD 38.963). The paper emphasizes variation across member states, especially for energy use and trade. Do not imply these means are causal effects. |
| 19 | 1:30 | Correlation matrix | Show the correlations with GHG: FDI −0.157; energy consumption +0.613; `lnGDPG` +0.376; trade −0.244. The authors also note that most correlations among explanatory variables are below 0.8 and regard multicollinearity as not a major concern. Explicitly label these as pairwise correlations, not ARDL estimates. |
| 20 | 2:00 | Panel unit-root results | Explain the reported integration orders: GHG, energy consumption, `lnGDPG`, and trade are I(1); FDI is I(0). Name the three tests used. The article explains that the variables have different orders of integration, which motivates the following bounds test and ARDL approach. |
| 21 | 1:00 | Cointegration: bounds test | Report the F-statistic of 4.1876. The paper compares it with the 1% upper-bound critical value of 3.99 and concludes that the variables have a long-run cointegrating relationship over the study period. |
| 22 | 2:00 | Short-run ARDL estimates | Explain that, at the conventional 10% level, the lagged differences of FDI, energy consumption, `lnGDPG`, and trade are statistically insignificant. The previous year's change in GHG is negative and significant (coefficient −0.095). The error-correction term is −0.0307 and significant; the authors interpret it as roughly 3% of the previous period's disequilibrium being corrected per year. |
| 23 | 2:30 | Long-run ARDL estimates | Present Table 7: FDI −0.4191 (not statistically significant); energy consumption +0.1105 (significant at 5%); `lnGDPG` +7.467 (significant at 1%); trade −0.3667 (significant at 1%). The paper describes these as approximately +0.11, +7.47, and −0.37 percent changes in GHG emissions for a 1% increase in the respective variables, while the FDI estimate is negative but insignificant. |
| 24 | 1:30 | Short run versus long run | Make the contrast explicit: the explanatory variables do not show statistically significant short-run effects in the reported model, whereas energy consumption and economic growth have positive significant long-run estimates and trade has a negative significant long-run estimate. FDI remains statistically insignificant in the long-run results. |
| 25 | 1:30 | Discussion: relation to previous literature | Explain the authors' comparison: the positive energy-consumption and economic-growth relationships are described as consistent with studies in OPEC and other contexts; the negative FDI/trade relationships are presented as noteworthy in the OPEC context and discussed in relation to the pollution-haven debate. |
| 26 | 1:30 | Discussion: interpretation and implications | The authors discuss the long-run interdependence of the variables, the inertia in emissions implied by the short-run result, and the need to coordinate energy, economic, and environmental policies. The paper also says the positive GDP-growth/emissions relationship supports the Environmental Kuznets Curve (EKC) hypothesis. Present this specifically as the authors' interpretation, not as a separate result established by this presentation. |

**Transition:** the authors' conclusion restates the central empirical message and then turns it into policy recommendations.

### Block 6 — Concluding remarks (Mattia, 3:00)

| # | Time | Slide | Concepts to explain from the paper |
|---:|---:|---|---|
| 27 | 1:30 | Main findings in one view | Restate the conclusion: energy consumption and economic growth are positively associated with GHG emissions in the long run; trade has a negative long-run relationship; the FDI estimate is negative but statistically insignificant. Distinguish the paper's correlation results from its long-run ARDL estimates. |
| 28 | 1:30 | Contribution and central takeaway | Return to the paper's stated contribution: focused long-panel evidence for OPEC economies, considering FDI, energy consumption, economic growth, and trade together, with short-run and long-run dynamics. State the authors' overall message about balancing economic development and environmental sustainability. |

### Block 7 — Policy recommendations (Alberto, 3:30)

| # | Time | Slide | Policy recommendations stated by the authors |
|---:|---:|---|---|
| 29 | 1:10 | Energy efficiency | Energy-efficiency standards; energy-efficiency technologies; energy-saving practices in businesses and households; reduce energy use without compromising economic activity. |
| 30 | 1:10 | Cleaner and more sustainable growth | Invest in clean technologies; promote circular-economy practices; adopt more sustainable production and consumption models; include environmental considerations in economic planning. |
| 31 | 1:10 | Sustainable FDI, trade, and renewables | Encourage green investment and green technology; include environmental criteria in investment selection; promote climate-friendly trade agreements, clean technologies in trade, and exchange of best practices; support solar, wind, hydro, and other renewable energy sources. Note that the authors propose sustainable-FDI policies despite the estimated FDI coefficient being statistically insignificant. |

### Block 8 — Limitations and summary (Ali, 3:30)

| # | Time | Slide | Concepts to explain from the paper |
|---:|---:|---|---|
| 32 | 1:30 | Data and model limitations | The authors note possible measurement errors in GHG, energy use, and FDI across countries; possible omitted variables and model-specification limitations; and uncertainty that remains even when robust methods are used. |
| 33 | 1:30 | Causality, generalizability, and future work | The authors caution that observational data make causality difficult to establish and that ARDL cannot completely remove endogeneity/reverse-causality concerns. Findings are specific to OPEC and may not generalize to other groups. Implementation of policy recommendations may face political, economic, and social constraints. Then briefly list the future research directions: temporal, country-specific and sectoral analyses; evaluation of policy interventions; dynamic/non-linear models; qualitative interviews; and effects of global climate policies and agreements. |
| 34 | 0:30 | Final recap | Close with the research question, the sample/method in one line, and the core long-run result pattern. Do not add a new claim in the final slide. |

---

## 3. Facts and figures to keep consistent

### Sample and measurement

| Item | What the paper reports |
|---|---|
| Countries | 12 of 13 OPEC member states |
| Period | 1983–2022 |
| Observations | 480 |
| Data source | World Development Indicators, World Bank |
| Excluded country | Equatorial Guinea, due to missing GHG-emissions and energy-consumption data |
| Dependent variable | GHG emissions, proxied by CO₂ as a percentage of total fuel combustion |
| FDI | Net inflows as a percentage of GDP |
| Energy consumption | Fossil-fuel energy use as a percentage of total energy use |
| Economic growth | GDP per capita in current US dollars; entered in logarithmic form in the model |
| Trade | Trade as a percentage of GDP in Table 1 and the model |
| Model | Panel ARDL(3,1,1,1), with an error-correction representation |

### Main estimates

| Result | Estimate | Significance / interpretation in the paper |
|---|---:|---|
| Short-run lagged change in GHG, D(GHG)(−1) | −0.095 | Significant at 5% |
| Short-run FDI, energy, `lnGDPG`, trade | — | Not significant at the conventional 10% level |
| Error-correction term | −0.0307 | Significant; authors describe adjustment of about 3% per year |
| Long-run FDI | −0.4191 | Not statistically significant |
| Long-run energy consumption | +0.1105 | Significant at 5% |
| Long-run `lnGDPG` | +7.467 | Significant at 1% |
| Long-run trade | −0.3667 | Significant at 1% |
| ARDL bounds F-statistic | 4.1876 | Above the reported 1% upper bound of 3.99; authors conclude cointegration |

**Important distinction for the presentation:** the correlation matrix and the ARDL estimates answer different questions. Do not describe the correlation coefficients as causal effects, and do not say the FDI result is statistically significant. The short-run and long-run results must be shown separately.

---

## 4. Notes for accuracy: points to handle carefully

1. **FDI:** the long-run coefficient is negative, but statistically insignificant. The paper's policy section nevertheless recommends encouraging environmentally sustainable FDI. Explain these as two different things: an empirical estimate that is not significant, and a policy recommendation the authors still propose.
2. **Trade:** the paper reports a negative and statistically significant long-run coefficient. The correlation with GHG is also negative, but these are separate statistics and should not be merged.
3. **Short run:** do not say that all variables are insignificant without qualification. The paper reports a significant negative coefficient for the previous year's change in GHG and a significant negative error-correction term; the differenced explanatory variables are insignificant at the conventional 10% level.
4. **Causality:** the paper sometimes uses causal language when describing panel data/ARDL. Its own limitations section explicitly warns that causal interpretation should be cautious because endogeneity and reverse causality cannot be completely ruled out. Use “association”, “relationship”, or “estimated effect” carefully, and mention the authors' caveat.
5. **EKC:** the Discussion states that the positive relationship between economic growth and GHG emissions supports the Environmental Kuznets Curve hypothesis. Attribute this interpretation to the authors; do not expand it into a new claim that the model has demonstrated an inverted-U relationship.
6. **Trade variable wording:** the methodology paragraph mentions exports of goods and services as a share of GDP and total trade as a share of GDP, while Table 1 and the displayed model list a single `TRADE` variable measured as Trade (% of GDP). For the slides, follow Table 1/model and avoid inventing a second trade regressor.
7. **GDP wording:** Table 1 calls the variable GDP per capita (current US$), while the equation uses `lnGDPG`; explain this as GDP per capita entered in logarithmic form, not as a separate growth-rate series.
8. **Limitations placement:** the paper's §1.4 is in the Introduction, but the group allocation places the limitations presentation at the end. This is a presentation-order choice, not the paper's original section placement.

---

## 5. How to implement the deck with pmaker

### What the tool does

- `pmaker.html` is a browser-based editor. Open it directly in a Chromium-based browser with File System Access support (the tool itself suggests Chrome or Edge if folder selection is unavailable).
- Choose a local **deck root folder** with **Open folder**. The editor scans it recursively for `.html` slide files.
- Each HTML file is one slide. Files are sorted numerically/naturally by folder and filename; use prefixes such as `01-`, `02-`, etc. for deterministic order.
- Folders act as chapters. The editor displays one global slide count while numbering inside each folder can restart at `01`.
- The editor uses Ace for HTML editing, shows a preview, and saves changed slide files automatically after a short delay. Preview refresh is also delayed slightly after edits.
- Each folder can have its own `slideui.css` and `slideui.js`; when a child folder has none, the tool searches its parent folders and then uses the default framework. A single shared `slideui.css` and `slideui.js` in the deck root is therefore sufficient for a consistent deck.
- **Present** runs the deck; **Export** creates one self-contained `presentation.html` by inlining the CSS and JavaScript framework files.

### Built-in presentation behavior

- The slide canvas is fixed at **1280 × 720 px (16:9)** and is scaled to fit the window. Content outside the canvas is clipped.
- `data-step="1"`, `data-step="2"`, etc. progressively reveal elements. Elements with the same step number appear together.
- In presentation mode, Right Arrow / Space / Page Down / Enter advances the current reveal step; after the last step it advances to the next slide. Left Arrow / Page Up moves backwards. Escape exits the presentation. `F` toggles fullscreen.
- MathJax is loaded when the slide contains supported math delimiters.
- The **Copy AI Prompt** button contains a detailed slide skeleton and layout constraints. It advises using the built-in framework and avoiding images, external resources, and custom JavaScript in generated slide files. For this deck, favor step-based reveals and simple CSS transitions rather than fragile custom interactions.

### Recommended deck structure

Create a new folder so the existing `sample-presentation` is left untouched:

```text
presentation/
└── opec-deck/                     # choose this folder in pmaker
    ├── slideui.css                # shared design system
    ├── slideui.js                 # shared step/MathJax runtime
    ├── 01-introduction/
    │   ├── 01-title.html
    │   ├── 02-research-question.html
    │   ├── 03-motivation.html
    │   └── 04-objectives.html
    ├── 02-why-opec/
    │   ├── 01-opec-context.html
    │   ├── 02-why-this-case.html
    │   └── 03-research-focus.html
    ├── 03-literature-gap/
    │   ├── 01-literature-map.html
    │   ├── 02-mixed-findings.html
    │   ├── 03-opec-evidence.html
    │   └── 04-research-gap.html
    ├── 04-methodology/
    │   ├── 01-data-sample.html
    │   ├── 02-variables.html
    │   ├── 03-model.html
    │   ├── 04-why-ardl.html
    │   ├── 05-preliminary-tests.html
    │   └── 06-error-correction.html
    ├── 05-results-discussion/
    │   ├── 01-descriptive-statistics.html
    │   ├── 02-correlations.html
    │   ├── 03-unit-root.html
    │   ├── 04-cointegration.html
    │   ├── 05-short-run.html
    │   ├── 06-long-run.html
    │   ├── 07-short-vs-long-run.html
    │   ├── 08-literature-comparison.html
    │   └── 09-interpretation.html
    ├── 06-conclusion/
    │   ├── 01-main-findings.html
    │   └── 02-contribution.html
    ├── 07-policy-recommendations/
    │   ├── 01-energy-efficiency.html
    │   ├── 02-clean-growth.html
    │   └── 03-fdi-trade-renewables.html
    └── 08-limitations-summary/
        ├── 01-limitations.html
        ├── 02-future-research.html
        └── 03-takeaway.html
```

The filenames above are an implementation scaffold and can be renamed, but keep the numeric prefixes. The tool reads all HTML files under the selected root, so do not put unrelated HTML files in `opec-deck/`.

### Visual and animation rules

- Use one consistent visual language across the whole deck: same typography, spacing, recurring colors, and chart/table styles.
- Use one main idea per slide. Put detailed explanations in speaker notes or in rehearsal material, not as paragraphs on the canvas.
- Respect the tool's bottom **60 px reserved zone** for the slide counter. The AI prompt's recommended root layout is `padding: 32px 48px 60px; justify-content: flex-start;`.
- Use the supplied classes: `title`, `subtitle`, `text-xl`, `text-lg`, `text-primary`, `text-accent`, `text-muted`, `grid-2`, `flex-col`, `flex-center`, `panel`, `panel-primary`, `panel-accent`, `math-block`, and `quote-block`. Use inline styles for specific sizing rather than assuming Tailwind utility classes exist inside the slide framework.
- Reveal complex tables and equations progressively with `data-step`. For example: show the variables first, reveal the equation next, then reveal the explanation of each term.
- Use tables/plots only for values explicitly reported in the paper. Do not fabricate country rankings, time-series shapes, missing observations, confidence intervals, or significance levels.
- Keep formulas readable. The methodology should explain what each term represents, not display a dense equation without narration.
- Prefer simple static diagrams or native HTML/CSS panels. The built-in Copy AI Prompt discourages external image assets and custom JavaScript; reserve custom behavior for cases that are genuinely needed and test it separately.

---

## 6. Production TODO checklist

### A. Content freeze

- [ ] All three contributors confirm the 34-slide outline and speaking allocation.
- [ ] Check every numerical value against Tables 2–7 before placing it on a slide.
- [ ] Select only a small number of literature examples actually cited in §2.1; do not attempt to present the whole bibliography.
- [ ] Agree on the precise wording for the FDI result, the short-run result, the EKC interpretation, and the causality caveat.
- [ ] Confirm how the group wants to explain the trade-variable wording noted in Section 4 above.

### B. Set up pmaker

- [ ] Open `presentation/pmaker.html` directly in a supported Chromium browser.
- [ ] Create `presentation/opec-deck/` and select it using **Open folder**.
- [ ] Add the eight numbered chapter folders shown above.
- [ ] Create one shared `slideui.css` and one shared `slideui.js` at the deck root; avoid chapter-specific framework variants unless there is a clear reason.
- [ ] Create the 34 numbered HTML slide files in the proposed order.
- [ ] Confirm that the global slide order in pmaker matches the intended presentation order.

### C. Build the slides

- [ ] Create and approve a small set of reusable slide layouts: title, section divider, two-column explanation, equation, statistical table, coefficient comparison, and final takeaway.
- [ ] Build the Introduction and OPEC-context slides first; check that terminology is consistent before duplicating layouts.
- [ ] Build the literature slides using only studies already cited in the paper.
- [ ] Build the methodology slides, checking every variable definition and equation against §3 and Table 1.
- [ ] Build results slides from Tables 2–7; separate descriptive correlations, unit-root outcomes, cointegration, short-run coefficients, and long-run coefficients.
- [ ] Build the discussion, conclusion, recommendations, limitations, and future-research slides from §§5–6 and §1.4.
- [ ] Add `data-step` reveals only where they help the audience follow a sequence; avoid animating every bullet.
- [ ] Check slide overflow, text size, equation readability, and the empty 60 px footer area in the 1280 × 720 canvas.

### D. Rehearsal and export

- [ ] Each speaker rehearses their own section with a timer.
- [ ] Rehearse speaker handovers and transitions between chapters.
- [ ] Ensure total speaking time is at least 40 minutes; target 47:30 and trim only after a complete timed rehearsal.
- [ ] Run through the deck in **Present** mode using both reveal-step navigation and slide navigation.
- [ ] Check fullscreen (`F`) and exit (`Esc`).
- [ ] Use **Export** and test the generated standalone `presentation.html` in a fresh browser tab.
- [ ] Keep a copy of the source deck folder as well as the exported presentation.

---

## 7. Paper sections used for this plan

| Paper section | Used in the presentation |
|---|---|
| Abstract and §1 Introduction | Blocks 1–2 |
| §1.1 Research objectives | Block 1 |
| §1.2 Why OPEC member states | Block 2 |
| §1.3 Background of the study | Block 1 |
| §1.4 Limitations of the study | Block 8 (moved from its original paper position) |
| §2.1 Theoretical and conceptual framework | Block 3 |
| §2.2 Research gap in the literature | Block 3 |
| §3 Methodology and Tables 1–2 | Block 4; Table 2 also in Block 5 |
| §4 Results and Tables 2–7 | Block 5 |
| §5 Discussions | Block 5 |
| §6.1 Concluding remarks | Block 6 |
| §6.2 Policy recommendation | Block 7 |
| §6.3 Suggestions for further studies | Block 8 |

**Source rule:** every factual statement, table value, named study, and policy proposal in the deck should be traceable to the reference paper. If a desired explanation is not in the paper, either leave it out or label it explicitly as a question for the group to verify before adding it.
