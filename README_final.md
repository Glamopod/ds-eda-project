# King County Housing EDA – A Waterfront Home for Larry Sanders

Group 7 (Tahsin & Tim): an exploratory data analysis (EDA) of the King County housing dataset (home sales in and around Seattle, USA, 2014–2015). We look at what drives house prices and turn the results into insights and recommendations for our client, **Larry Sanders**, a buyer looking for a central, private waterfront home on a limited budget.

## Project Goals

In this project we:

- Connected to a PostgreSQL database from Python and loaded the joined `eda` tables into a pandas DataFrame.
- Translated the client's wishes into measurable criteria and four testable hypotheses.
- Cleaned the dataset: repeat sales, missing values, a data-entry error and a reconstructed `waterfront` column.
- Explored how price, living area, bedrooms and lot size relate to waterfront status and distance to downtown Seattle.
- Narrowed 21,419 homes down to three concrete candidates for Larry.
- Presented three insights and three recommendations to a non-technical audience.

## Repository Navigation

Start with the slides for the results. Read the final notebook for the analysis behind them.

> [!TIP]
> To reproduce the results, run [**03 - Fetching the Data**](03_fetching_the_data_eda.ipynb) first (it creates `data/eda.csv`), then [**05 - Final EDA**](05_eda_final.ipynb) from top to bottom.

| File / Folder                                                | Description                                                                                                       |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| [**Project Slides (PDF)**](Project_Slides.pdf)               | The 10-minute client presentation: assumptions, hypotheses, insights, the top 3 homes and our recommendations.    |
| [**Project Slides with Comments (PDF)**](Project_Slides_w_Comments.pdf) | The same presentation with speaker notes / comments on each slide.                                     |
| [**05 - Final EDA**](05_eda_final.ipynb)                     | **Main notebook:** cleaning, hypothesis tests H1–H4, candidate filter and ranking, map of the top 3 homes.        |
| [**05 - Final EDA (HTML)**](05_eda_final.html)               | HTML export of the final notebook, viewable in any browser without Python.                                        |
| [**03 - Fetching the Data**](03_fetching_the_data_eda.ipynb) | Connects to PostgreSQL (schema `eda`, two tables joined) and saves the data to `data/eda.csv`.                    |
| [**01 - Assignment**](01_assignment.md)                      | The project brief: dataset, tasks, deliverables and the list of clients.                                          |
| [**02 - Workflow**](02_workflow.md)                          | The recommended EDA workflow we followed.                                                                         |
| [**Column Names**](column_names.md)                          | Data dictionary describing each column of the dataset.                                                            |

### Working Notebooks and Additional Files

| File / Folder                                                   | Description                                                                                                                       |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| [**04 - EDA (Tahsin)**](04_eda_Tahsin.ipynb)                    | Tahsin's working notebook, including an alternative waterfront correction based on OpenStreetMap shorelines.                     |
| [**04 - EDA research (Tahsin)**](04_eda_tahsin_research.ipynb)  | Scratch / research notebook. Not part of the final submission.                                                                    |
| [**04 - EDA (Tim)**](04_eda_tim.ipynb)                          | Tim's working notebook. The final notebook was built from it.                                                                     |
| [**shore_points_by_water.csv**](shore_points_by_water.csv)      | Shoreline points from OpenStreetMap (every 20 m), tagged by water body. Used only by the shoreline method in Tahsin's notebook.   |
| [**shore_points_Depricated.csv**](shore_points_Depricated.csv)  | Earlier version of the shoreline points (`x`, `y` only, without water-body tag). Deprecated, kept for reference.                  |
| [**Project_Slides.key**](Project_Slides.key)                    | Keynote source file of the presentation.                                                                                          |
| [**Data**](data/)                                               | `eda.csv` (raw export) and `eda_clean.csv` (cleaned output). The folder is tracked (via `.gitkeep`), but its data files are kept out of git. |
| [**README.md**](README.md)                                      | The original project template README from the course.                                                                             |
| [**claude.md**](claude.md)                                      | Placeholder for AI-assistant instructions (currently empty).                                                                      |
| [**LICENSE**](LICENSE)                                          | License of this repository.                                                                                                       |
| [**.env.example**](.env.example)                                | Template for the database credentials. Copy it to `.env` and fill in your values.                                                |
| [**.gitignore**](.gitignore)                                    | Files and folders excluded from git (e.g. `.env`, `.venv/`, data files).                                                          |
| [**.python-version**](.python-version)                          | Python version used by uv.                                                                                                        |
| [**pyproject.toml**](pyproject.toml)                            | Project configuration and dependencies.                                                                                           |
| [**uv.lock**](uv.lock)                                          | Dependency lock file.                                                                                                             |

## Client: Larry Sanders (Buyer)

> Waterfront, limited budget, nice & isolated but central neighborhood without kids (has kids of his own, but doesn't want them to play with other kids because of germs).

### Assumptions: From Wishes to Criteria

| Wish                   | Criterion used in the analysis                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------ |
| On the water           | `waterfront == 1` (after our correction, see [Data Cleaning](#data-cleaning))                          |
| Limited budget         | `price` ≤ **$820,000** (the cheapest 25 % of waterfront homes)                                         |
| Central                | ≤ **15 km** from downtown Seattle (lat 47.6062, long -122.3321), computed from `lat` / `long`          |
| Isolated               | own lot (`sqft_lot`) **and** average lot of the 15 nearest neighbors (`sqft_lot15`) ≥ 10,000 sqft     |
| Room for his family    | at least **3 bedrooms**                                                                                |
| Few neighborhood kids  | proxy: a high share of 1–2 bedroom homes means more singles and couples, fewer children               |

> [!NOTE]
> The dataset has no data on residents or children, so "no kids nearby" can only be measured indirectly through the number of bedrooms.

### Data Cleaning

- **Repeat sales:** kept only the latest sale per house `id` (21,597 → 21,420 rows), because Larry can only buy a house that is for sale.
- **`sqft_basement`:** missing values filled with `sqft_living - sqft_above`.
- **`waterfront`:** missing values recovered for houses with a top view (`view == 4`), or with `view >= 3` and within 150 m of a known waterfront house (max. 500 m). The rest set to 0. Result: 158 waterfront homes.
- **`view` / `yr_renovated`:** missing values set to 0.
- **Typo:** removed the house with 33 bedrooms → **21,419 homes**.
- **New feature:** `dist_to_center_km`, the straight-line distance to downtown Seattle.

## Results

### Hypotheses

| #  | Hypothesis                                                                                          | Result                                                                        |
| -- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| H1 | Waterfront houses are more expensive than non-waterfront houses.                                    | ✅ Confirmed: median $1,405K vs. $450K (> 3×)                                |
| H2 | Among waterfront houses, the lower the price, the smaller the living area.                          | ✅ Confirmed: cheapest 25 % median 1,955 sqft vs. 3,305 sqft for the rest    |
| H3 | The closer a neighborhood is to the center, the fewer bedrooms its houses have on average.         | ✅ Confirmed: 3.26 vs. 3.46 bedrooms; 21.6 % vs. 7.5 % small (1–2 bed) homes |
| H4 | The closer a house is to the center, the smaller its lot and its neighbors' lots.                   | ◐ Partly: true inland (5,750 vs. 8,800 sqft), but waterfront is the exception |

### Insights

1. **Waterfront triples the price.** The median waterfront home costs $1.4M, compared with $450K inland. Larry's $820K budget only reaches the cheapest quarter of waterfront homes, and those are smaller.
2. **The more central, the smaller lots and homes.** Central areas have almost 3× more single/couple homes (fewer neighborhood kids), but regular lots shrink by 35 %.
3. **Central waterfronts are secluded oases.** The median central waterfront lot is 15,929 sqft, almost 3× a central inland lot. Central **and** secluded is possible, but only on the water.

### From the Whole Market to Larry's Top 3

21,419 homes → waterfront → central (≤ 15 km) → 46 with ≥ 3 bedrooms and large lots → **3 within budget**. We ranked them by lot size, neighbors' lot size, distance to the center and price per sqft.

| Option | Price    | Distance to center | Lot (sqft) | Avg. 15 neighbors (sqft) | Living area (sqft) | Beds / baths | Grade | Zip code | Water           |
| ------ | -------- | ------------------ | ---------- | ------------------------ | ------------------ | ------------ | ----- | -------- | --------------- |
| 1      | $540,000 | 12.3 km            | 23,361     | 14,700                   | 2,600              | 3 / 2.5      | 8     | 98146    | Puget Sound     |
| 2      | $750,000 | 14.1 km            | 13,290     | 11,942                   | 2,640              | 5 / 1.75     | 8     | 98178    | Lake Washington |
| 3      | $790,000 | 12.8 km            | 10,061     | 10,061                   | 2,460              | 4 / 1.75     | 7     | 98178    | Lake Washington |

### Recommendations

1. **View Option 1 first:** $540K, the largest lot and large neighboring lots. It is $280K under budget, which leaves room for a hedge, fence or renovation.
2. **Focus the search on the south:** zip codes 98146 and 98178 hold all affordable central waterfront homes. Watch new listings there closely.
3. **Act fast and prepare a plan B:** only 3 of 21,419 homes fit. Decide in advance how flexible the budget is, or which criterion (e.g. neighbors' lot size) can be relaxed.

**Bottom line:** central, private and on the water is possible on Larry's budget, but the market is very small.

## Setup

Use [uv](https://docs.astral.sh/uv/getting-started/installation/) 0.13.5 or newer
and Python 3.13.17 or a newer 3.13 patch release, as defined in
[`.python-version`](.python-version).

> [!NOTE]
> Text in angle brackets like `<repo-name>` is a **placeholder**. Replace it, including the `< >` brackets, with your own value.

### 1. Clone the Repository

Copy the SSH URL from the **Code** button on GitHub, then run:

```bash
git clone <copied-ssh-url>
```

---

### 2. Move into the Project Folder and Install Dependencies

This installs all dependencies and creates a virtual environment in `.venv/`.

```bash
cd <repo-name>
uv sync
```

> [!TIP]
> Need another library? Add it with `uv add <package-name>` and commit both `pyproject.toml` and `uv.lock`.

---

### 3. Set up your Database Credentials

The data-fetching notebook reads the connection details from a `.env` file. Copy the template and fill in your own values:

```bash
cp .env.example .env
```

> [!CAUTION]
> `.env` holds secrets and must never be committed. It is already listed in `.gitignore`.

---

### 4. Run the Notebooks

Launch VS Code in the project root folder so it detects the environment created by `uv sync`:

```bash
code .
```

Select the `.venv` kernel, then run:

1. [**03 - Fetching the Data**](03_fetching_the_data_eda.ipynb) to create `data/eda.csv`.
2. [**05 - Final EDA**](05_eda_final.ipynb) from top to bottom. It writes `data/eda_clean.csv` and reproduces all numbers above.

## References & Further Reading

- [**House Sales in King County dataset**](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction): The source dataset, with column descriptions and community notebooks.
- [**Pandas user guide**](https://pandas.pydata.org/docs/user_guide/index.html): The official guide to data manipulation with pandas.
- [**Seaborn tutorial**](https://seaborn.pydata.org/tutorial.html): Statistical data visualization in Python.
- [**Plotly map traces**](https://plotly.com/python/tile-scatter-maps/): Used for the interactive map of the top 3 homes.
- [**SQLAlchemy documentation**](https://docs.sqlalchemy.org/en/20/): The database toolkit used to query PostgreSQL from Python.
- [**OpenStreetMap Overpass API**](https://wiki.openstreetmap.org/wiki/Overpass_API): Source of the shoreline data in Tahsin's working notebook.
