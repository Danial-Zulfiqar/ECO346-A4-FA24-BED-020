# ECO346 – Assignment 4 (Fall 2026, Section A)
## Food insecurity across Pakistan's districts, PSLM 2019–20

| | |
|---|---|
| Registration number | **FA24-BED-020** |
| Name  | **Danial Zulfiqar** |
| Language | **Python** (Jupyter notebook) |
| Focus district | **Mardan** (dist_code 120). N = 20, so k = ((20 − 1) mod 126) + 1 = 20, the 20th row of `pslm2019_district_codes.csv` |
| Data | Read directly from `https://raw.githubusercontent.com/rafi-amiruddin/DVTE/main/data/` (no local copies) |

**How I defined things.** A household is food insecure if `fies_raw >= 4`. Households with a missing `fies_raw` (617 of 19,556) are left out of every share. All shares use the survey weight `hhweight`. All maps use the projection **WGS 84 / UTM zone 42N (EPSG:32642)**.

**How to re-run.** Open [`code/analysis.ipynb`](code/analysis.ipynb) and choose *Run All* (needs internet; the first cell installs missing packages). It prints every number below and saves the SVG figures in `Figures/` (click any figure below to open its SVG file). Dependencies are in `requirements.txt`.

---

## Question 1 – District shares and the join

| Item | Result |
|---|---|
| Districts with a share computed | 126 |
| Map units in the district map | 133 |
| **Map units that receive a value** | **126** (the other 7 are gray: Gilgit-Baltistan, Azad Jammu and Kashmir, and the five unsurveyed Balochistan districts) |
| **Districts with fewer than 50 households** | **7**: Awaran (46), Duki (37), Gwadar (49), Kohlu (44), Lasbela (43), Shaheed Sikandar Abad (37), Sherani (26) |

The same 7 districts have fewer than 50 households whether I count all rows or only rows with a valid `fies_raw`.

---

## Question 2 – Two classifications, two stories

<p align="center">
  <a href="Figures/fig2_quantile_vs_jenks.svg"><img src="Figures/fig2_quantile_vs_jenks.svg" alt="Figure 2: quantile vs Fisher-Jenks maps of food-insecure household shares by district, Pakistan, PSLM 2019-20" width="100%"></a>
</p>

*Figure 2. Same five-color palette on both maps. Gray = "not surveyed". Black dot = fewer than 50 households. Source: PSLM 2019–20. Projection: WGS 84 / UTM zone 42N.*

**Break values** (upper limit of each class, in % of households; lowest value in the data = 0.66%)

| Class | Quantile break | Districts | Fisher–Jenks break | Districts |
|---|---|---|---|---|
| 1 | 6.37 | 26 | 7.49 | 34 |
| 2 | 9.72 | 25 | 14.80 | 44 |
| 3 | 14.33 | 25 | 23.03 | 31 |
| 4 | 21.06 | 25 | 31.97 | 12 |
| 5 | 58.78 | 25 | 58.78 | 5 |

**Why do the two maps look so different, and which one would I publish?** (76 words)

Quantile breaks put the same number of districts in every class, so the darkest class (21.1–58.8%) mixes fairly high districts with extreme ones like Awaran. Fisher–Jenks draws the lines where the data naturally jump, so most districts stay pale and only 17 reach the top two classes. For a reader asking where food insecurity is severe, I would publish the Fisher–Jenks map, because it highlights the few really bad areas in Balochistan, southern Punjab and Sindh.

---

## Question 3 – Province against district

**Provincial shares** (weighted, Islamabad grouped with Punjab, using `pslm_prov`)

| Province | Share of food-insecure households |
|---|---|
| Khyber Pakhtunkhwa | **9.0%** |
| Punjab (incl. Islamabad) | **12.7%** |
| Sindh | **13.8%** |
| Balochistan | **20.9%** |

<p align="center">
  <a href="Figures/fig3_province_vs_district.svg"><img src="Figures/fig3_province_vs_district.svg" alt="Figure 3: district map beside province map on one common color scale" width="100%"></a>
</p>

*Figure 3. District map (left) beside province map (right), one common color scale. Gray = not surveyed. Source: PSLM 2019–20. Projection: WGS 84 / UTM zone 42N.*

**What does the province map hide?** (58 words)

A province map paints a whole province one color, so it hides big differences inside it. Punjab averages 12.7%, but Layyah is at 41.0% while Gujrat is only about 2%. Balochistan averages 20.9%, but Barkhan is at 49.9% and Qilla Saifullah just 3.2%. Someone reading only the province map would miss the problem in Layyah and Barkhan completely.

---

## Question 4 – My focus district: Mardan (dist_code 120)

| Item | Result |
|---|---|
| Share of food-insecure households | **10.4%** |
| Households in the file | **176** (172 of them have a valid `fies_raw`) |
| Class under quantile breaks (1 = lowest) | **3** (9.7–14.3%) |
| Class under Fisher–Jenks breaks (1 = lowest) | **2** (7.5–14.8%) |

**Is the estimate reliable enough to be colored like every other district?** (60 words)

Mostly yes. Mardan has 176 households from 50 survey clusters, above the 50-household cutoff, so coloring it like other districts is fair. But the 10.4% estimate has a rough range of 5.7% to 15.2%, so its class could easily change. Readers should be told the sample size, and that this is an estimate with some error, not an exact figure.

---

## Question 5 – Critique and redesign

**Original: my quantile map**

<p align="center">
  <a href="Figures/fig2a_quantile_map.svg"><img src="Figures/fig2a_quantile_map.svg" alt="Original quantile map of food-insecure household shares by district" width="60%"></a>
</p>

*Figure 5a. My original quantile map from Question 2.*

**Three weaknesses** (checked against the Chapter 7 checklist)
1. **Classification.** Equal-count classes ignore the shape of the data. The top class stretches from 21.1% to 58.8%, while Hafizabad (6.37%) and Abbottabad (6.40%) land in different classes.
2. **Sample sizes ignored.** 49 districts have fewer than 100 households and 7 have fewer than 50. A small dot does not stop readers from trusting the darkest color, such as Awaran (46 households).
3. **No uncertainty, and area bias.** No estimate shows an error range, and large, thinly populated Balochistan districts dominate the picture.

**Redesign: all 126 districts ranked, with approximate 95% intervals** (orange = fewer than 50 households; Mardan in bold blue)

<p align="center">
  <a href="Figures/fig5_redesign_ranked_intervals.svg"><img src="Figures/fig5_redesign_ranked_intervals.svg" alt="Redesign: 126 districts ranked with approximate 95% intervals" width="60%"></a>
</p>

*Figure 5b. Redesign: ranked districts with approximate 95% intervals.*

**What does the redesign show, and what does it give up?** (119 words)

The redesign ranks all 126 districts and gives each one an error bar. This shows what the map hid: how uncertain each number is. The bars of the top eight districts overlap a lot, so their order is not firm, and Awaran's 58.8% rests on only 46 households (range about 39% to 79%). The map also made the class edges (6.4%, 9.7%) look like sharp dividing lines, which the data do not support. The redesign gives up geography: you can no longer see which districts are neighbors or where regional clusters are. It is also less eye-catching than a colored map. The error bars are approximate, because they use the effective sample size from the weights and ignore clustering.

---

## Repository contents
```
ECO346-A4-FA24-BED-020/
├── README.md                  <- this file (numbers and written answers)
├── requirements.txt
├── results.json               <- key numbers
├── district_shares.csv        <- 126 district shares, household counts, intervals
├── code/
│   └── analysis.ipynb         <- Jupyter notebook with all code and outputs
└── Figures/
    ├── fig2_quantile_vs_jenks.svg
    ├── fig2a_quantile_map.svg
    ├── fig3_province_vs_district.svg
    └── fig5_redesign_ranked_intervals.svg
```

