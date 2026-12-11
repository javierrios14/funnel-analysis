# E-commerce Funnel Analysis

Where do shoppers drop off between viewing a product and purchasing — and does that drop-off differ by brand or price band?

A SQL + Python portfolio project analyzing one month of real e-commerce event data, run entirely locally with DuckDB (no cloud warehouse).

## Question

Of the shoppers who view a product, how many add it to cart, and how many purchase? Where is the biggest leak, and which brands or price bands convert best and worst?

## Data

- **Source:** [eCommerce Events History in Cosmetics Shop](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop) (Kaggle, REES46 Marketing Platform) — please credit the source if you reuse it.
- **Slice used:** October 2019 only (`2019-Oct.csv`), ~4.1M events.
- **One row = one event:** `event_time`, `event_type` (`view`, `cart`, `remove_from_cart`, `purchase`), `product_id`, `category_id`, `category_code`, `brand`, `price`, `user_id`, `user_session`.
- The raw CSV is **not** committed to this repo. Download it from Kaggle and place it in `data/2019-Oct.csv`.

## Method

1. **Funnel definition:** `view -> cart -> purchase`, counted at the session level (`user_session`) so one shopper browsing many products doesn't inflate the top of the funnel. User-level counts reported alongside for comparison.
2. **Step conversion:** % of sessions reaching each step, and % converting from one step to the next.
3. **Segmentation:** the same funnel cut by brand (top brands by sessions) and by price band, to find where conversion differs.
4. **Tools:** DuckDB for SQL (queries in `queries/`), Python/pandas + matplotlib for charts (notebook in `notebooks/`, output in `charts/`).

## Outputs

1. Funnel table: sessions at view / cart / purchase with step conversion %.
2. Funnel chart + one segmentation chart (brand or price band).
3. Three plain-language findings and one recommendation (below, once analysis is done).

## Findings

_To be filled in during the analysis (Days 3–9 of the plan)._

1. TBD
2. TBD
3. TBD

**Recommendation:** TBD

## How to run

1. Download `2019-Oct.csv` from the Kaggle link above into `data/`.
2. Install DuckDB: `pip install duckdb pandas matplotlib jupyter`
3. Run the queries in `queries/` in order (each `.sql` file reads `data/2019-Oct.csv` directly).
4. Open `notebooks/funnel.ipynb` to reproduce the charts.

## Limitations

- One store, one month (Oct 2019): no seasonality, and results may not generalize to other categories.
- No checkout event in this dataset, so the funnel ends at purchase; cart-to-purchase mixes checkout friction with changed minds.
- `category_code` is mostly missing in this dataset, so segmentation uses brand and price instead.
