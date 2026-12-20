# ECO346 – Assignment 4 (Fall 2026, Section A)
**Food insecurity across Pakistan's districts, PSLM 2019–20**

- Registration number: **FA24-BED-020**
- Language: **Python** (pandas, geopandas, mapclassify, matplotlib)
- Focus district: N = 20 → k = ((20 − 1) mod 126) + 1 = **20** → 20th row of `pslm2019_district_codes.csv` = **Mardan** (dist_code 120)
- All data are read straight from `https://raw.githubusercontent.com/rafi-amiruddin/DVTE/main/data/` (no local copies).

## How to reproduce
```
pip install -r requirements.txt
jupyter notebook code/analysis.ipynb      # then Kernel -> Restart & Run All
```
The notebook `code/analysis.ipynb` prints every number below and writes the SVG files in `figures/` (plus `results.json` and `district_shares.csv`). The first code cell installs any missing packages. Its outputs are already saved, so you can read it on GitHub without running it.

**Definitions.** Food insecure = `fies_raw >= 4`. Households with missing `fies_raw` (617 of 19,556) are excluded from every share. Shares are weighted by `hhweight`. Projection used for all maps: WGS 84 / UTM zone 42N (EPSG:32642).

---
## Question 1 – District shares and the join
| Item | Result |
|---|---|
| Districts with a share computed | 126 |
| Map units in the district map | 133 |
| **Map units that receive a value** | **126** (the other 7 are gray: Gilgit-Baltistan, Azad Jammu and Kashmir, five unsurveyed Balochistan districts) |
| **Districts with fewer than 50 households** | **7** – Awaran (46), Duki (37), Gwadar (49), Kohlu (44), Lasbela (43), Shaheed Sikandar Abad (37), Sherani (26) |

(The same 7 districts have fewer than 50 households whether you count all rows or only rows with a valid `fies_raw`.)

## Question 2 – Two classifications, two stories
Figure: `figures/fig2_quantile_vs_jenks.svg` (same five-color palette; gray = "not surveyed"; black dot = fewer than 50 households).

| Class | Quantile (upper break, %) | Districts | Fisher–Jenks (upper break, %) | Districts |
|---|---|---|---|---|
| 1 | 6.37 | 26 | 7.49 | 34 |
| 2 | 9.72 | 25 | 14.80 | 44 |
| 3 | 14.33 | 25 | 23.03 | 31 |
| 4 | 21.06 | 25 | 31.97 | 12 |
| 5 | 58.78 | 25 | 58.78 | 5 |

Lowest district share = 0.66%, highest = 58.78% (Awaran).

**Why the maps differ / which to publish** (72 words)

Quantile breaks force 25 or 26 districts into every class, so the darkest class (21.1–58.8%) lumps moderately high districts together with extreme ones such as Awaran (58.8%). Fisher–Jenks breaks follow natural gaps in the data: 34 and 44 districts fall into the two lowest classes, and only 17 reach the top two. I would publish Fisher–Jenks, because it shows where food insecurity is truly severe: pockets in Balochistan, southern Punjab and Sindh.

## Question 3 – Province against district
Weighted provincial shares (Islamabad grouped with Punjab, using `pslm_prov`):

| Province | Share of food-insecure households |
|---|---|
| Khyber Pakhtunkhwa | **9.0%** |
| Punjab (incl. Islamabad) | **12.7%** |
| Sindh | **13.8%** |
| Balochistan | **20.9%** |

Figure: `figures/fig3_province_vs_district.svg` (district map beside province map, one common continuous color scale).

**What the province map hides** (62 words)

A province gets one color, which hides how unequal districts are inside it. Punjab averages 12.7%, yet Layyah is at 41.0% while Gujrat, Okara and Pakpattan sit near 2%. Balochistan's 20.9% mixes Barkhan (49.9%) with Qilla Saifullah (3.2%). A reader of the province map would wrongly treat all of Punjab as moderate and miss Layyah, and would misjudge where help is needed.

## Question 4 – Focus district: Mardan (dist_code 120)
| Item | Result |
|---|---|
| Weighted share food insecure | **10.4%** |
| Households in the file | **176** (172 with a valid `fies_raw`) |
| Class under quantile breaks (1 = lowest) | **3** (9.7–14.3%) |
| Class under Fisher–Jenks breaks (1 = lowest) | **2** (7.5–14.8%) |

**Is the estimate reliable?** (72 words)

Yes, mostly. Mardan has 176 households (172 with a valid FIES score) from 50 sampling clusters, above the 50-household cutoff, so it is colored like other districts. But its approximate 95% interval is 5.7–15.2%, wide enough to touch several classes, so its class is uncertain. Readers should be told the sample size and interval, and that the estimate is a survey estimate with a few points of error, not an exact count.

## Question 5 – Critique and redesign
Three weaknesses of my quantile map (`figures/fig2a_quantile_map.svg`):
1. **Classification:** equal-count classes ignore the shape of the data. The top class spans 21.1–58.8%, while Hafizabad (6.37%) and Abbottabad (6.40%) are put in different classes.
2. **Sample sizes ignored:** 49 districts have fewer than 100 households and 7 fewer than 50; the dots do not stop the reader from reading the darkest color (Awaran, 46 households) as fact.
3. **No uncertainty and area bias:** large, thinly populated Balochistan districts dominate the visual weight, while small populous districts are hard to see, and no estimate carries an error range.

Redesign: `figures/fig5_redesign_ranked_intervals.svg` – all 126 districts ranked, each with an approximate 95% interval (orange = fewer than 50 households; Mardan in bold blue).

**What the redesign shows and gives up** (112 words)

The ranked dot plot shows every district's estimate with its approximate 95% interval, sorted from lowest to highest. It reveals what the quantile map hides: how uncertain each value is. The intervals of the top eight districts overlap a lot, so their ranking is not firm, and Awaran's very high 58.8% rests on only 46 households (interval 39–79%). The map also made class edges (6.4%, 9.7%) look sharper than the data justify. The redesign gives up geography: you cannot see which districts are neighbors or where regional clusters lie. It also drops the simple colored-class story. The intervals are approximate, based on the effective sample size from the weights, and ignore clustering.

---
## Repository contents
```
ECO346-A4-FA24-BED-020/
├── README.md              <- this file (numbers + written answers)
├── requirements.txt
├── results.json           <- key numbers
├── district_shares.csv    <- 126 district shares, household counts, intervals
├── code/analysis.ipynb    <- Jupyter notebook with all code and outputs
└── figures/
    ├── fig2_quantile_vs_jenks.svg
    ├── fig2a_quantile_map.svg
    ├── fig3_province_vs_district.svg
    └── fig5_redesign_ranked_intervals.svg
```
