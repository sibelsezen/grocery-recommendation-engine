# Grocery recommender project roadmap

## How to think about the project

Imagine a customer bought milk, bread, eggs, coffee, rice, and apples. Hide coffee and build recommendations using the five remaining products. A hit means coffee appears in the top ten. Moving coffee from tenth to second leaves Recall unchanged and raises NDCG. Compare the same quiz against a popularity list and three personalized approaches before recommending what the growth team should use.

## Input and reference checks

The course specifies `recom_v2.csv`, one row per basket line. `Main_ID` identifies a customer, `Transaction_ID` a basket, `Date` a purchase timestamp, `Price` unit price, `Amount` quantity, `Code_Product` the exact SKU, and `ItemKey` a broader family. Course reference figures include 216,865 lines, 15,000 customers, 333 SKUs, 152 families, dates from August 26 to December 3, 2022, about 41% missing family IDs, about 2.4% SKU density, and roughly 18% single-product customers. Confirm these against the CSV. All course figures are reference checks rather than measurements from this repository.

## Shared evaluation protocol

Use one seeded random leave-one-item-out split (seed 7). For each customer with at least three distinct purchased products, hold out one distinct product and remove every line for that customer–product pair before deriving weights, popularity, similarities, or factors. Keep their other products as known history. Rank from the training catalog and exclude training-owned items for all four methods. Count held-out targets missing from the training catalog as misses and report their count. Recall@10 is the fraction of customers whose hidden product appears in the top 10. NDCG@10 gives more credit when the hidden item ranks higher. Report lift as (model score − baseline score) ÷ baseline score when the baseline is nonzero. This is an offline product discovery test.

## Tasks 1–12

### Task 1 — Load and profile the transaction lines

Read `data/recom_v2.csv`. Verify the CSV index before dropping it, parse `Date`, and compute line spend as `Price × Amount`. Report row, customer, transaction, product, and family counts, date range, and missingness per column. Inspect duplicate lines, nonpositive quantities and prices, and identifier validity before choosing a cleaning policy.

[Data profiling](notebooks/01_data_profiling.ipynb)

### Task 2 — Choose the item granularity

Compare exact `Code_Product` SKUs with coarser `ItemKey` families. Measure unique items, density, missing-family rows and what would be lost if they were dropped. Log the choice, rejected alternative, rationale, and measured cost. Exact SKUs are the proposed starting point because customers can purchase them directly.

[Data profiling](notebooks/01_data_profiling.ipynb)

### Task 3 — Measure sparsity and popularity skew

Deduplicate customer–item pairs for the profile. Compute density as observed pairs divided by customers × items and sparsity as one minus density. Summarize distinct items per customer, including the median and share with exactly one. Rank products by distinct buyers and plot the head and long tail. Report repeat-pair share using distinct baskets.

[Data profiling](notebooks/01_data_profiling.ipynb)

### Task 4 — Build the labeled sparse matrix

Construct a SciPy CSR matrix with customers as rows and products as columns. Keep stable ID-to-index and index-to-ID mappings. Validate dimensions and nonzero counts. Use presence values for the initial matrix and build the model-ready weighted matrix from training interactions after the shared split.

[Customer–product matrix](notebooks/02_customer_product_matrix.ipynb)

### Task 5 — Define the implicit feedback signal

Compare binary, distinct-basket count, log1p(count), and spend. Discuss recency as an optional signal. Explain what two different weights mean in purchase terms, why expensive products can dominate raw spend, and what normalization would be needed for spend. Log the proposed weight and alternatives. A zero records no observed interaction.

[Customer–product matrix](notebooks/02_customer_product_matrix.ipynb)

### Task 6 — Score the popularity baseline first

Build the shared, seeded leave-one-item-out split before any scoring. Rank products by distinct training buyers and recommend up to 10 after filtering each customer's training purchases. Use deterministic ties and the same cohort, candidate rules, and metrics as the personalized methods. Record measured results before building the personalized models.

[Popularity baseline](notebooks/03_popularity_baseline.ipynb)

### Task 7 — Implement item–item collaborative filtering

L2-normalize item vectors, compute cosine similarities between columns, and zero the diagonal. Score candidates from the items in each customer's training history, mask those items, and rank the remainder.

[Model comparison](notebooks/04_model_comparison.ipynb)

### Task 8 — Implement user–user collaborative filtering

L2-normalize customer vectors, compute cosine similarities between rows, and exclude self-neighbors. Score candidates from similar customers' training purchases. Use sparse or batched computation to avoid a dense 15,000 × 15,000 allocation. Explain how limited overlap affects the comparison.

[Model comparison](notebooks/04_model_comparison.ipynb)

### Task 9 — Evaluate matrix factorization ranks

Run TruncatedSVD at ranks 8, 16, 32, and 64 where supported. Plot rank against held-out ranking performance and explain how sparsity and zero-filled reconstruction can affect the results. Document the rank choice. Confidence-weighted implicit ALS is an optional comparison that gives observed purchases greater weight than unobserved entries.

[Model comparison](notebooks/04_model_comparison.ipynb)

### Task 10 — Compare the four methods

Evaluate popularity, item–item, user–user, and SVD on the same held-out targets. Report Recall@10, NDCG@10, and percentage lift versus popularity in a four-row table. Report coverage and candidate limitations, and keep any test-split rank sweep labeled exploratory. Freeze settings beforehand or tune within training for a defensible final estimate. Report underperformance if observed.

[Model comparison](notebooks/04_model_comparison.ipynb)

### Task 11 — Design the cold-start policy

Measure zero-, one-, and short-history coverage where observable. Compare popularity fallback, nearest items from a single seed, product-family suggestions where mapped, and confidence-based blending. Customers with fewer than three items remain outside the main evaluation cohort. A separate one-seed check can use richer histories with one visible item and a different held-out target. Define what every segment sees at serving time.

[Cold start and growth recommendation](notebooks/05_cold_start_and_recommendation.ipynb)

### Task 12 — Finish the decision log and growth write-up

Record each decision, selection and rejected alternative, rationale, and quantified cost. Deliver a clean-checkout workflow, README with the final protocol and metrics table, decision log, and one-page growth recommendation covering model, audience, fallback, measured lift, retraining and serving costs, popularity feedback loops, and catalog coverage.

[Cold start and growth recommendation](notebooks/05_cold_start_and_recommendation.ipynb)

## Industry context

This project covers candidate generation, the retrieval stage that supplies candidates to ranking and business-rule re-ranking. Extensions after the assignment include catalog diversity, online experiments, embedding retrieval, content-based cold start, sequential modeling, and serving and retraining design.
