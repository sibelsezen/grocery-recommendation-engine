# Grocery recommender project roadmap

The project measures whether grocery recommendations based on purchase history can beat a popularity baseline. Follow the course order and use the same product eligibility rules and held-out targets for all four methods.

Follow Tasks 1–12 in the single [project notebook](notebooks/01_data_profiling.ipynb). The [README](README.md#run-the-notebook) gives the environment and data setup.

## Tasks 1-4 — before you model anything

| Course task | Verified analysis |
| --- | --- |
| Task 1 — Load and profile | Inspected the raw file, parsed dates, computed line spend, and reported counts, date range, and missingness. |
| Task 2 — Decide your item granularity | Chose exact SKUs and quantified the coverage and density trade-off of using product families. |
| Task 3 — Measure the sparsity you actually have | Deduplicated customer–SKU pairs, summarized products per customer, and ranked products by distinct buyers. The median was six products, 18.51% of customers bought one product, and distinct buyers ranged from 33 to 3,604 per SKU. |
| Task 4 — Build the user-item matrix | Built a labeled sparse CSR matrix with 15,000 customer rows, 333 product columns, and 119,464 observed pairs. Density was 2.39%. |

## Tasks 5-6 — the rating you invent, and the bar you must clear

| Course task | Verified analysis |
| --- | --- |
| Task 5 — Design the implicit rating | Used `log1p(distinct basket count)` to capture repeat purchases while limiting the influence of high counts. |
| Task 6 — The baseline | Created the shared seed-7 leave-one-product-out split before ranking SKUs by distinct training buyers. Excluding known purchases, the baseline reached 0.2189 Recall@10. |

## Before you build: neighbourhoods, matrix factorisation, and SVD

Item-item compares product columns. User-user compares customer rows. Factorisation represents both customers and products with a smaller set of factors. The models use the same weighted training matrix. Unobserved entries express unknown preference, although plain TruncatedSVD includes the zeros when reconstructing the matrix.

## Tasks 7-10 — three models, one honest evaluation

| Course task | Verified analysis |
| --- | --- |
| Task 7 — Item-item collaborative filtering | Used cosine similarity between product columns, removed self-similarity, and scored unseen SKUs using purchase history. Recall@10 was 0.3447. |
| Task 8 — User-user collaborative filtering | Normalized customer rows, computed cosine similarity in batches, and excluded self-neighbors. Recall@10 was 0.3038. |
| Task 9 — Matrix factorisation, and its rank | Swept TruncatedSVD ranks 8, 16, 32, and 64. Recall@10 declined from 0.2766 to 0.2440, 0.1840, and 0.1139. Rank 8 was the strongest SVD variant observed on this holdout. |
| Task 10 — Evaluate | Compared all four methods on 10,906 common targets using Recall@10, NDCG@10, and relative lift over popularity. The full table is in the [README](README.md). |

## Tasks 11-12 — the fifth you cannot model, and the write-up

| Course task | Outcome |
| --- | --- |
| Task 11 — Cold start | Defined popularity for customers without purchase history, and item-item with popularity backfill for customers with known SKUs. Verified two examples with ten recommendations each. Cold-start ranking quality remains unmeasured. |
| Task 12 — The decision log and the write-up | Documented trade-offs and the proposed rollout in the [decision log](DECISION_LOG.md) and [growth recommendation](GROWTH_RECOMMENDATION.md). |

## Deliverables

| Deliverable | Status |
| --- | --- |
| README with data, weighting, protocol, metrics, and fallback | [Available](README.md) |
| Four-column decision log with measured trade-offs | [Available](DECISION_LOG.md) |
| One-page recommendation for the growth team | [Available](GROWTH_RECOMMENDATION.md) |
| Repository executable from a clean checkout with the local CSV | [Single project notebook](notebooks/01_data_profiling.ipynb) and [run instructions](README.md#run-the-notebook). |
