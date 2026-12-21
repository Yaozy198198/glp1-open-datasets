# Open GLP-1 Clinical Label Adverse Reactions & Companion Supplement Audit Datasets (2026)

Structured, machine-readable **CSV** and **JSON** datasets compiled by [LighterPace](https://lighterpace.com/) from primary U.S. FDA Prescribing Information (via DailyMed / OpenFDA SPL) and verbatim public Supplement Facts panels.

- **Interactive Web Explorer & Live Filters:** [https://lighterpace.com/data/](https://lighterpace.com/data/)
- **FDA Side-Effect Dataset Page:** [https://lighterpace.com/data/glp-1-fda-side-effects-dataset/](https://lighterpace.com/data/glp-1-fda-side-effects-dataset/)
- **Supplement Labels Database Page:** [https://lighterpace.com/data/glp-1-supplement-labels-database/](https://lighterpace.com/data/glp-1-supplement-labels-database/)
- **License:** [CC BY 4.0](./LICENSE) (free to use, remix, and cite with attribution)

---

## Included Datasets

### 1. `data/glp1-fda-adverse-reactions-2026.csv` & `.json`
**173 dose-stratified adverse reaction rows** extracted directly from official U.S. FDA Prescribing Information tables across **6 FDA-approved GLP-1 and dual GIP/GLP-1 medications** (including Wegovy®, Ozempic®, Rybelsus®, Zepbound®, Mounjaro®, and Saxenda®).

Each row links back to its exact DailyMed `setid` URL and includes:
- `medication`, `generic_name`, `nda_number`, `fda_effective_time`, `openfda_set_id`
- `half_life_short` (pharmacokinetic half-life & washout summary from Section 12.3)
- `adverse_reaction` (nausea, diarrhea, vomiting, constipation, fatigue, abdominal pain, etc.)
- `dose_arm` (placebo vs. exact clinical trial dose arm and sample size `N`)
- `incidence_pct` (exact label incidence percentage)
- `official_source_url` (direct DailyMed SPL link)

### 2. `data/glp1-companion-supplement-labels-2026.csv` & `.json`
**Neutral public Supplement Facts audit of 8 marketed GLP-1 companion supplements** (GLP-1 SOS, GLPrelief®, YourHealthier, Replenza™ Daily Multivitamin, Replenza™ Daily Replenisher, SoWell Electrolytes, SoWell Fiber, and SoWell Protein).

Tracks objective, verifiable label disclosures—zero affiliate hype or fabricated taste-test ratings:
- Cost per serving (one-time & subscription)
- Label transparency (`Full HTML Table`, `Image-Only Panel`, etc.)
- Key micronutrient flags: `ironMg` / `ironFree`, `biotinMcg` / `highBiotinFlag` (relevant to FDA lab-interference warnings), `vitaminB6`, `vitaminB12`, `magnesium`, `caffeine`
- `proprietaryBlend` / `hasProprietaryBlend` disclosure audit
- `thirdPartyDisclosure` / `hasThirdPartyClaim` (NSF, USP, Light Labs, COA status)
- `sourceUrl` & `verifiedDate`

---

## Companion Open Browser Tools (No Login Required)

All calculators run 100% client-side in the browser and draw directly from the same FDA Section 12.3 pharmacokinetic parameters and clinical nutrition benchmarks:

- [GLP-1 Half-Life & Concentration Plotter](https://lighterpace.com/tools/glp-1-half-life-calculator/)
- [GLP-1 Protein & Hydration Calculator](https://lighterpace.com/tools/protein-calculator/)
- [GLP-1 Weight-Loss Pace & Lean-Mass Risk Calculator](https://lighterpace.com/tools/weight-loss-pace-calculator/)
- [GLP-1 Side-Effect Checker](https://lighterpace.com/tools/side-effect-checker/)

---

## Quick Python Example

```python
import pandas as pd

fda = pd.read_csv("data/glp1-fda-adverse-reactions-2026.csv")
print(fda[fda["adverse_reaction"] == "Constipation"][["medication", "dose_arm", "incidence_pct"]])

supps = pd.read_csv("data/glp1-companion-supplement-labels-2026.csv")
print(supps[["brand", "productName", "costPerServingOneTime", "ironFree", "highBiotinFlag"]])
```

---

## Citation

If you use these datasets in research, dashboards, journalism, or AI evaluation workflows, please cite:

> LighterPace Research Team (2026). *Open GLP-1 Clinical Label Adverse Reactions & Companion Supplement Label Audit Datasets (2026)*. LighterPace. https://lighterpace.com/data/

See [`CITATION.cff`](./CITATION.cff) for machine-readable citation metadata.

---

## Disclaimer

These datasets are compiled strictly for educational, informational, and data-analysis purposes from publicly available U.S. FDA prescribing labels and manufacturer disclosures. They do not constitute medical advice, diagnosis, or treatment recommendations.
