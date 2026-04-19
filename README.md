# lung-transplant-complications

An interactive reference tool visualizing the temporal distribution of infectious and non-infectious complications following solid lung transplantation.

check it out [here](https://nickmmark.github.io/lung-transplant-complications/)


## Overview

This is a single-file HTML application (`transplant_timeline.html`) with no external dependencies beyond Google Fonts. It renders a compressed, non-linear timeline from Day 0 to Year 2+, covering:
- **17 infectious complications** across four categories (Viral, Bacterial, Fungal, Parasitic)
- **5 allograft complications** including hyperacute rejection, PGD, acute cellular rejection, BOS, and RAS

## Data

### Allograft complications

| Name | Onset | Window | Notes |
|---|---|---|---|
| Hyperacute rejection | D0 | D0 – H24 | Preformed DSA; prevented by crossmatch |
| PGD | D0 | D0 – W1 | Ischemia-reperfusion; graded 0–3 (ISHLT) |
| Acute cellular rejection | M1 | M1 – M6 | T-cell mediated; treat with pulse steroids |
| BOS | Y1 | Y1 → | Obstructive CLAD; FEV₁ decline ≥20% |
| RAS | Y1 | Y1 – Y2+ | Restrictive CLAD; worse prognosis than BOS |

### Infections

Timing derived from the classic Fishman (2007) / NEJM transplant infection timeline framework, updated to reflect current prophylaxis practice.

| Category | Organisms |
|---|---|
| Viral | HSV, CMV, EBV, VZV, HBV/HCV, Papillomavirus/PTLD, RSV, influenza, adenovirus |
| Bacterial | Wound/catheter/pneumonia, *Nocardia*, *Listeria*, tuberculosis |
| Fungal | *Pneumocystis*, *Aspergillus*, *Cryptococcus*, *Candida*, endemic fungi |
| Parasitic | *Strongyloides*, *Toxoplasma*, *Leishmania*, *Trypanosoma cruzi* |

> **Note:** Timing reflects immunocompetent-to-net-state-of-immunosuppression transitions and assumes standard prophylaxis protocols. Individual patient risk varies substantially based on donor/recipient serostatus, immunosuppression intensity, and geographic exposure history.

---

## Structure

```
transplant_timeline.html
├── <style>          CSS variables, layout, bar/arrow styles, detail panel
├── HTML             Controls, slider, chart wrapper, detail panel overlay
└── <script>
    ├── TICKS        Time axis breakpoints (D0, H24, W1, M1, M6, Y1, Y2)
    ├── SEGMENTS     Non-linear axis segment definitions + weights
    ├── ITEMS[]      All pathogen and complication data
    ├── daysToX()    Maps days → pixel position via compressed scale
    ├── renderChart() Builds DOM rows, bars, arrows
    ├── renderXAxis() Draws tick labels
    └── Event listeners (filters, slider, detail panel, resize)
```


## License
Available under an MIT License
For educational and clinical reference use. Not a substitute for clinical judgment or current institutional guidelines.

## References
