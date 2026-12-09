# King County Housing EDA – Group 7 (Tahsin & Tim)

An exploratory data analysis (EDA) of the King County housing dataset (house sales in and around Seattle, USA, 2014–2015). We look at what drives house prices and turn the results into insights and recommendations for our client, **Larry Sanders**.

---

## Repository Contents

| File / Folder | Description |
| --- | --- |
| [**01 - Assignment**](01_assignment.md) | Project brief: dataset, tasks, deliverables, client list. |
| [**02 - Workflow**](02_workflow.md) | Recommended EDA workflow (understand → clean → relationships → present). |
| [**03 - Fetching the Data**](03_fetching_the_data_eda.ipynb) | Connects to PostgreSQL (schema `eda`, two tables joined) and saves the data to `data/eda.csv`. |
| [**04 - EDA (Tahsin)**](04_eda_tahsin.ipynb) | **Main notebook:** cleaning, waterfront correction, analysis for Larry Sanders. |
| [04 - EDA research (Tahsin)](04_eda_tahsin_research.ipynb) | Scratch / research notebook (not part of the final submission). |
| [EDA (Tim)](eda_tim.ipynb) | Tim's notebook. |
| [**Column Names**](column_names.md) | Data dictionary for all columns. |
| [shore_points_by_water.csv](shore_points_by_water.csv) | Shoreline points from OpenStreetMap (every 20 m), each tagged with its water body. Created once by the notebook; used to compute the distance from each house to the water. |
| [data/](data/) | `eda.csv` (raw export) and `eda_clean.csv` (cleaned output). The data files are not tracked by git. |
| `.env.example` | Template for the database credentials. |
| `pyproject.toml` / `uv.lock` | Project dependencies. |

---

## Setup

You need [uv](https://docs.astral.sh/uv/getting-started/installation/) 0.13.5 or newer and Python 3.13 (see `.python-version`).

```bash
git clone <copied-ssh-url>
cd <repo-name>
uv sync                    # creates .venv/ and installs all dependencies
cp .env.example .env       # then fill in the database credentials
code .                     # open VS Code from the project root
```

1. Run [03_fetching_the_data_eda.ipynb](03_fetching_the_data_eda.ipynb) to create `data/eda.csv`.
2. Run [04_eda_tahsin.ipynb](04_eda_tahsin.ipynb) from top to bottom. Select the `.venv` kernel.
3. Add new libraries with `uv add <package>`, and commit `pyproject.toml` and `uv.lock`.

> [!CAUTION]
> `.env` contains secrets and must never be committed. It is already listed in `.gitignore`.

> [!NOTE]
> The first run without `shore_points_by_water.csv` downloads the shorelines from the OpenStreetMap Overpass API (needs internet access and takes a few minutes). Later runs load the CSV.

---

## Deliverables

- [ ] **Well-documented Jupyter notebook** with only the relevant analysis
- [ ] **Updated README.md** (this file) that explains how to navigate the repository
- [ ] **10-minute presentation** for a non-technical client (plus 5 minutes of discussion), exported as a **PDF to GitHub**. Do not present from the notebook.

---

## 1. Chosen Client: Larry Sanders (Buyer)

> Waterfront, limited budget, nice & isolated but central neighborhood without kids (has kids of his own, but doesn't want them to play with other kids because of germs).

### Client Requirements → Variables

| Requirement | Operationalization (variable) |
| --- | --- |
| Waterfront | `waterfront == 1` (corrected; see section 3) |
| Limited budget | `price` < King County median (≈ $450K) |
| Nice neighborhood | high `grade` / `condition`; `sqft_living15` as a proxy |
| Isolated | large `sqft_lot` / `sqft_lot15` |
| Central | `dist_to_center_km` (distance to downtown Seattle, 47.6062 / -122.3321) |
| No kids nearby (proxy) | few bedrooms in the area (≤ 2) |
| Buyer | can only buy houses that are for sale (each house is counted once, at its latest sale) |

---

## 2. Hypotheses

- **H1:** Waterfront houses are more expensive than non-waterfront houses.
- **H2:** Within the client's budget, waterfront houses have a smaller living area (`sqft_living`) than non-waterfront houses.
- **H3:** A large lot and a central location conflict: central houses have smaller lots.
- **H4:** Only a small share of homes below the median price meet all of the client's criteria at once.
- (extra) **H5:** Central neighborhoods have fewer bedrooms per house on average (fewer families with kids).
- (extra) **H6:** Houses with a water view (`view` > 0) are more expensive.

---

## 3. Progress: What We Did So Far

### Data understanding ✅
- Loaded `data/eda.csv`: **21,597 rows × 21 columns**, one row = one sale.
- Checked dtypes, `describe()`, unique values and missing values:
  - `waterfront` 2,391 NaN · `view` 63 · `sqft_basement` 452 · `yr_renovated` 3,848
- No fully duplicated rows.

### Cleaning ✅
- `date` converted to datetime.
- **Repeat sales:** 175 houses were sold twice and 1 house three times. We kept only the **latest sale** per `id` (21,597 → **21,420 rows**).
- `sqft_basement` NaN filled with `sqft_living - sqft_above`.
- `view` and `yr_renovated` NaN filled with 0.
- Removed the bedroom typo (33 bedrooms; `bedrooms < 15`).
- New feature `dist_to_center_km` (distance to downtown Seattle).
- Saved the cleaned data to `data/eda_clean.csv`.

### Waterfront correction (shoreline method) ✅
The `waterfront` column has NaNs, and some houses on the shore are marked 0. We rebuilt it from geodata:
1. Downloaded the shorelines (sea coast + lakes larger than 300 m) from OpenStreetMap and stored a point every 20 m → `shore_points_by_water.csv` (134,883 points, 438 water bodies).
2. Computed each house's distance to the nearest shore point and which water body that point belongs to.
3. **Limit = 170 m** (hardcoded): 145 of the 146 originally waterfront houses (99.3 %) lie within it.
4. Only water bodies that already have original waterfront houses count: **Puget Sound (60), Lake Washington (58), Lake Sammamish (28)**. This leaves out rivers and small ponds.
5. A house is waterfront = 1 if it was originally 1 **or** it lies within 170 m of a valid water body.

| before | count | → 0 | → 1 |
| --- | ---: | ---: | ---: |
| NaN | 2,360 | 2,298 | 62 |
| 0 | 18,914 | 18,563 | 351 |
| 1 | 146 | 0 | 146 |
| **total** | **21,420** | **20,861** | **559** |

### First analysis (H1 / H2) ✅ (partly)
- Interactive map of waterfront vs. non-waterfront houses (plotly).
- Price comparison (violin plot / box plot, log scale, median line = budget):
  - **Median price:** waterfront **$949,950** vs. non-waterfront **$449,000** (≈ **2.1×**)
  - **Mean price:** $1,232,732 vs. $523,343
- "Affordable waterfront" = the cheapest 25 % of waterfront houses (≤ **$635,000**), compared with the other waterfront houses by living area.

---

## 4. Assumptions (also needed in the notebook and slides)

- **Budget** = King County median price.
- **Repeat sales:** only the latest sale per house counts.
- **Waterfront** = originally 1, or ≤ 170 m from Puget Sound, Lake Washington or Lake Sammamish. With this rule, 351 houses go from 0 to 1 and 62 from NaN to 1.
- **Central** = short distance to downtown Seattle (straight-line distance, flat-earth approximation).
- **No kids** = few bedrooms (≤ 2) as a proxy, because the dataset has no data on children.

---

## 5. What Is Left To Do

### Notebook cleanup
- [ ] Remove or merge the **old NaN-recovery logic** in the cleaning cell (`dist_to_wf_m`, `view == 4`). Since the shoreline method fills every NaN, that logic no longer changes anything.
- [ ] Fix the hardcoded labels in the box plot (`n=19,060` / `n=146` → use the computed counts, 20,860 / 559).
- [ ] Remove the empty **"Unknown (NaN)"** group from the summary bar chart (it is always 0 now).
- [ ] Delete the duplicate map cell, the empty cells and the unused `df_unique`.
- [ ] Fix the typo `sqrft_living` → `sqft_living` in the column list.
- [ ] "Remaining nulls: 39,872" comes from the new helper columns (`dist_shore_m`, `water_body`, `waterfront_org`). Check them and drop them, or explain them.
- [ ] Add markdown text (question → chart → finding) to every section.

### Analysis
- [ ] **H2:** compare `sqft_living` for waterfront vs. non-waterfront houses **below the budget**.
- [ ] **H3:** `sqft_lot` against `dist_to_center_km` (scatter plot + correlation, or distance bins).
- [ ] **H4:** apply all client filters at once (waterfront, ≤ budget, distance, lot, grade, bedrooms) and count how many houses are left. Show them on a map.
- [ ] **H5 / H6:** bedrooms by distance to the center; price by `view`.
- [ ] Choose concrete **zip codes / neighborhoods** to recommend to Larry.
- [ ] Optional: **timing**, i.e. price by sale month.

### Findings and presentation
- [ ] Fill in the findings table below with real numbers (at least **3 insights + 3 recommendations**).
- [ ] Build the 10-minute slide deck for a non-technical audience and put the **PDF** on GitHub.
- [ ] Final cleanup: push only the relevant notebooks and make this README the main `README.md`.

---

## 6. Findings | Insight | Evidence | Recommendation

| # | Insight | Evidence | Recommendation |
| --- | --- | --- | --- |
| 1 | Waterfront houses cost about twice as much | Median $949,950 vs. $449,000 (559 vs. 20,860 houses) | A waterfront house within the median budget is rare: Larry must raise his budget or compromise |
| 2 | *(H2) Waterfront houses in budget are smaller* | *TODO: median sqft_living, waterfront vs. non-waterfront below the median price* | *TODO* |
| 3 | *(H3) Central and isolated rarely go together* | *TODO: median sqft_lot, central vs. outer zip codes* | *TODO* |
| 4 | *(H4) Few houses meet all criteria* | *TODO: number of houses left after all filters* | *TODO* |
