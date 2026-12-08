## The Deliverables

0. **New repository** from [template](https://github.com/neuefische/ds-eda-project-template)
1. A **well documented Jupyter Notebook** (see [here](https://www.kaggle.com/ekami66/detailed-exploratory-data-analysis-with-python) for an example) containing the code you've written for this project and comments explaining it. This work will need to be pushed to your GitHub repository in order to submit your project. Do not push all the analysis... just the analysis that is relevant! You can start with the [starter notebook](04_eda.ipynb).
2. An **updated and organized README.md** file in the GitHub repository that describes the contents of the repository. This file should be the source of information for navigating through the repository.
3. A **short Keynote/PowerPoint/Google Slides/Jupyter slides presentation** giving a **high-level overview** of your methodology and recommendations for **non-technical clients**. The duration of the presentation should be **10 minutes**, then the discussion will continue for 5 minutes. Also put your slides (delivered as a PDF export) on Github to get a well-rounded project. **Do not present using your jupyter notebook!**

## The clients

- Please choose a client.

>[!NOTE]
>As these clients are made up (any resemblance to present people is absolutely random), please make assumptions about answers they would give to your questions. (i.e. How do you define a rich neighborhood? take the zipcodes with most houses in upper 10% percentile..). Whatever assumptions you make, please write them explicitly in your presentation and notebook.

| Name                | Client | Characteristics                                                                                                                                                                      |
| ------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Thomas Hansen       | Buyer  | 5 kids, no money, wants nice (social) neighborhood, Timing?, Location?                                                                                                               |
| Charles Christensen | Seller | Invest with big returns, wondering about renovation?, which Neighborhood? Timing?                                                                                                    |
| Bonnie Brown        | Seller | Has house and wants to move soon (timing?), but wants high profit in middle class NH (neighborhood)                                                                                  |
| Larry Sanders       | Buyer  | Waterfront , limited budget, nice & isolated but central neighborhood without kids (but got some of his own, just doesn't want his kids to play with other kids .. because of germs) |
| Nicole Johnson      | Buyer  | Lively, central neighborhood, middle price range, right timing (within a year)                                                                                                       |
| Jennifer Montgomery | Buyer  | High budget, wants to show off, timing within a month, waterfront, renovated, high grades, resell within 1 year                                                                      |
| Bonnie Williams     | Seller | Has several houses, some in bad neighborhoods, willing to evict people, timing?, big returns, open for renovations                                                                   |
| William Rodriguez   | Buyer  | 2 people, country (best timing & non-renovated) & city house (fast & central location), wants two houses                                                                             |
| Erin Robinson       | Buyer  | Invest in poor neighborhood, buying & selling, costs back + little profit, socially responsible                                                                                      |
| Jacob Phillips      | Buyer  | Unlimited Budget, 4+ bathrooms or smaller house nearby, big lot (tennis court & pool), golf, historic, no waterfront                                                                 |
| Zachary Brooks      | Seller | Invests in historical houses, best neighborhoods, high profits, best timing within a year, should renovate?                                                                          |
| Timothy Stevens     | Seller | Owns expensive houses in the center, needs to get rid, best timing within a year, open for renovation when profits rise                                                              |
| Amy Williams        | Seller | Mafiosi, sells several central houses(top10%) over time, needs average outskirt houses over time to hide from the FBI                                                                |
|
---------------------------------

## 1. Choosen Client

| Larry Sanders       | Buyer  | Waterfront , limited budget, nice & isolated but central neighborhood without kids (but got some of his own, just doesn't want his kids to play with other kids .. because of germs) |
----
## Client Requirements (Larry Sanders) → Variables
| Requirement           | Operationalization (Variable)                   |
|-----------------------|-------------------------------------------------|
| Limited budget        | price < King County median                      |
| Nice neighborhood     | high grade / condition; sqft_living15 as proxy  |
| Isolated              | large sqft_lot                                  |
| Central               | zipcode / distance to downtown Seattle (lat/long)|
| No kids (proxy)       | fewer bedrooms (≤ 2)                            |
Filter for : Buyers: are able to buy ponly from Sellers
----
## 2. Describe the data
**Problem:** before computing anything we need to know what one row is, what each column measures, its unit, and whether the computer reads it the way we expect.

**Think first:** look at the first rows. What is one row? Which columns are categories, which are measurements? Which units do you see?



Necesarry HYPOTHESES for the client Larry Sanders	 
1. Waterfront houses are more expensive then non-waterfront houses, so affordable waterfront homes have smaller living areas.
2. The closer a neighborhood is to the city center, the fewer bedrooms the houses have on average.
3. The closer a house is to the city center, the smaller its lot size and its neighbors' lot sizes are.
4. Only a small share of homes below the median price meet all of the client's criteria at once.

2. Limited budget: Having not a high Budged
3. Nice neighborhood: Good condition Houses in Neighboorhood (Expenseive ones)
4. Isolated: Large lot size
5. Cenral: less distance or central zipcode codes
5. Without kids" (Proxy): Havomg Smaller bedroom counts
6. Buyers: are able to buy ponly from Sellers





## Hypotheses
H1: Waterfront houses have a higher price than non-waterfront houses.
H2: Within the client's budget, waterfront houses have a smaller living area (sqft_living) than non-waterfront houses.
H3: Large lot size and central location are in conflict: central houses have smaller lots.
H4: Only a small share of homes below the median price meet all of the client's criteria at once.

## Findings | Insight | Evidence | Recommendation
**Problem:** a chart is not a finding. The team needs: what we found, the evidence, and what to do.

| Insight | Evidence | Recommendation |
|---|---|---|
| e.g. Central and isolated rarely go together | e.g. median sqft_lot central vs. outer zipcodes: X vs. Y | e.g. client must prioritize: centrality OR large lot |
| e.g. Waterfront in budget means much less space | e.g. median sqft_living waterfront vs. non-waterfront below median price: X vs. Y | e.g. recommend non-waterfront with a water view (view > 0) |

Die X- und Y-Werte musst du mit deinen eigenen Ergebnissen ersetzen. Gib dort keine Zahlen

---
## Findings | Insight | Evidence | Recommendation |

