# bio-optimals

**Optimal biomarker ranges for longevity — as machine-readable JSON.**

A single `optimal-ranges.json` file containing **57 biomarkers**, **27 derived calculations**, and **7 multi-marker interpreters** — with optimal, borderline, and abnormal thresholds tuned for **healthspan**, not just "within lab reference range."

> The 'normal' range on your lab result indicates what's common, not what's healthy.

---

## Why this exists

Standard lab reference ranges tell you whether you're sick. They don't tell you whether you're aging well.

If you want to track biomarkers for **longevity**, you need *optimal* ranges — the values associated with the lowest all-cause mortality and best healthspan, not the values that 95% of a (mostly unhealthy) population falls within.

Those ranges exist, scattered across papers and clinician sites. This repo collects them in one structured JSON file you can drop straight into a dashboard, app, or analysis.

## Source

All data was scraped from [**longevity-tools.com**](https://www.longevity-tools.com) — a free, evidence-based platform built for clinicians and longevity-focused individuals. They deserve the credit; please visit the site, read their interpreters, and support their work.

This repo just makes their published ranges available as JSON for downstream use. If you're a human looking to *understand* your blood work, go to longevity-tools.com. If you're a developer building tools, this file saves you a scrape.

## What's in the file

```
optimal-ranges.json
├── _meta              — source, scrape date, counts
├── biomarkers (57)    — glucose, lipids, kidney, liver, CBC, iron,
│                        vitamins, thyroid, sex hormones, inflammation
├── calculations (27)  — HOMA-IR, QUICKI, TyG, eGFR (4 variants),
│                        FIB-3, FLI, PTFQI, SPINA-GD/GT, TAG/HDL, etc.
├── interpreters (7)   — kidney (KDIGO), thyroid HPT axis, male hormones,
│                        glucose metabolism, liver, iron, grip strength
├── phenoage           — Levine PhenoAge formula + all 10 coefficients
├── bortz_blood_age    — Humanity's Bortz inputs (formula proprietary)
└── recommended_panel  — full longevity blood panel by category
```

### Biomarker entry shape

```json
{
  "S-glucose": {
    "name": "Glucose (Serum, fasting)",
    "units": ["mg/dL", "mmol/L"],
    "optimal":     { "min": 75,  "max": 88,  "unit": "mg/dL" },
    "borderline":  { "min": 100, "max": 125, "unit": "mg/dL" },
    "abnormal_high": 126,
    "abnormal_low":  null,
    "lab_reference": { "min": 72, "max": 100, "unit": "mg/dL" },
    "direction": "in_range",
    "note": "Fasting blood sugar reflecting carbohydrate metabolism.",
    "sex_specific": null,
    "optimal_alternatives": {
      "optimaldx":     { "min": 75, "max": 86 },
      "low_mortality": { "min": 80, "max": 94 }
    }
  }
}
```

- `direction`: `"in_range"` | `"higher_better"` | `"lower_better"`
- `optimal_alternatives`: included when sources (Attia, OptimalDX, ACC/AHA, low-mortality cohort studies, etc.) disagree
- `sex_specific`: `{ male: {...}, female: {...} }` when published; `null` otherwise

## Coverage by category

| Category | Markers |
|---|---|
| Glucose & insulin | glucose, insulin, HbA1c, C-peptide |
| Lipids | ApoA1, ApoB, HDL, LDL, Lp(a), triglycerides, VLDL |
| Kidney | creatinine, cystatin C, uric acid |
| Liver | albumin, ALP, ALT, AST, GGT, total/direct bilirubin, LDH |
| CBC | HCT, HGB, MCH, MCHC, MCV, PLT, RBC, RDW, WBC, lymphocytes, monocytes, neutrophils |
| Iron / vitamins | ferritin, TSAT, folate, B12, holoTC, homocysteine, vitamin D |
| Thyroid | TSH, fT3, fT4, rT3, TPO-Ab, TRAb |
| Sex hormones | total / free testosterone, SHBG, DHEAS, estradiol, FSH, LH, prolactin |
| Inflammation / other | hsCRP, tPSA |

## Usage

```bash
curl -O https://raw.githubusercontent.com/SeanZoR/bio-optimals/main/optimal-ranges.json
```

```js
import ranges from './optimal-ranges.json' assert { type: 'json' };

const glucose = ranges.biomarkers['S-glucose'];
if (myGlucose > glucose.optimal.max) console.warn('above optimal');
```

```python
import json
data = json.load(open('optimal-ranges.json'))
print(data['calculations']['HOMA-IR']['formula'])
```

## Caveats — read this before you trust the numbers

1. **Not medical advice.** This is a developer dataset. Talk to a doctor about your blood work.
2. **Some pages on the source site are work-in-progress.** Where the source didn't publish borderline/abnormal tiers, those fields are `null` — not zero, not a guess.
3. **Sex-specific ranges are sparse.** Many markers list male ranges only; female ranges are referenced in the source literature but not numerically published yet.
4. **Sources sometimes disagree.** Where they do, the most-commonly-cited optimal goes in `optimal` and alternatives go in `optimal_alternatives`. Look at both.
5. **Some calculation formulas were filled in from primary literature** (CKD-EPI 2021, Bedogni FLI, Levine PhenoAge, Jostel TSHI, Dietrich SPINA) where the source site didn't publish the math. These are noted in the entry's `formula_source` field.
6. **Snapshot data.** Scraped on `2026-05-20`. Source site evolves — open a PR if you spot drift.

## Contributing

**Pull requests very welcome.** This dataset gets better with eyes on it.

Good PR ideas:
- **Add missing ranges.** Female-specific ranges, pediatric ranges, age-stratified ranges — anywhere you see `null`, there may be a published number worth adding. Cite the source in the PR.
- **Fix errors.** If a threshold looks wrong, open an issue with the citation and we'll fix it.
- **Add new biomarkers.** ApoE genotype, omega-3 index, oxidized LDL, glycoprotein acetylation (GlycA), etc. — markers that matter for longevity but aren't yet here.
- **Add new calculations.** AIP, Lp(a) corrected ApoB, allostatic load index, anything peer-reviewed.
- **Re-scrape.** If longevity-tools.com publishes updates, re-scrape and PR the diff.

**Every entry should cite its source.** A citation in the `note` field or a `source` key is enough. PRs without sources will be asked for them.

For data corrections, please include:
- The biomarker code (e.g. `S-ApoB`)
- The current value and the proposed value
- The published source (paper, guideline, or clinician site) with link

## License

**MIT.** Use it however you want — commercial, personal, dashboards, research, training data, whatever.

The underlying ranges come from published clinical literature and from longevity-tools.com's editorial choices. Please credit the source when you use this in a public-facing product.

## Related projects

- [longevity-tools.com](https://www.longevity-tools.com) — the interactive interpreters this data was sourced from. Use these for understanding, not just numbers.
- [Levine PhenoAge paper (2018)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5940111/) — biological age algorithm
- [Humanity Bortz Blood Age (Nature 2024)](https://www.nature.com/articles/s41598-024-78930-1) — newer bio-age model
- [Longevity Ranges](https://github.com/Biokub/longevity-ranges): open dataset of biomarker ranges with a cited source and verbatim quote per range

---

*If this saves you a scrape, drop a ⭐. If it saves you a misdiagnosis, see a doctor.*
