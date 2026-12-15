# Grocery Recommendation Engine

Can personalized recommendations help customers discover products more effectively than a top-10 best-sellers list? On a shared offline evaluation of 10,906 customers, item-item collaborative filtering led all four methods on Recall@10 and NDCG@10.

## Data and item granularity

The course file, `recom_v2.csv`, contains 216,865 purchase lines from 15,000 customers between August 26 and December 3, 2022. One row represents one product line. `Main_ID` and `Transaction_ID` together identify a shopping basket.

The recommendation unit is the exact SKU (`Code_Product`). All 333 SKUs have product codes, while the broader family identifier (`ItemKey`) is missing on 88,176 lines (40.66%). The full descriptive matrix has 119,464 observed customer–SKU pairs and 2.39% density.

## Implicit rating and split

The implicit rating is `log1p(count)`, where count is the number of distinct baskets in which a customer purchased a SKU. The log preserves the repeat-purchase signal and reduces the influence of high counts. An unobserved pair has unknown preference.

Using seed 7, we randomly held out one distinct SKU for each customer with at least three distinct purchased SKUs. The same 10,906 targets were used for every method. Removing the entire held-out pair left 108,558 training pairs and zero train–holdout overlap. All weights, popularity counts, similarities, and factors used for scoring came from the retained training interactions. Every method ranked SKUs from the training catalog and excluded the customer's known training purchases.

## Evaluation results

| Method | Hits | Recall@10 | NDCG@10 | Recall lift | NDCG lift |
| --- | ---: | ---: | ---: | ---: | ---: |
| Popularity | 2,387 | 0.2189 | 0.1218 | — | — |
| Item-item | 3,759 | 0.3447 | 0.2020 | +57.48% | +65.91% |
| User-user | 3,313 | 0.3038 | 0.1726 | +38.79% | +41.75% |
| TruncatedSVD (rank 8) | 3,017 | 0.2766 | 0.1575 | +26.39% | +29.32% |

Recall@10 is the fraction of hidden targets found in the top ten. NDCG@10 rewards higher positions and gives misses zero credit. Lift is the relative change versus popularity using unrounded metric values. SVD rank 8 was selected on this same holdout, so its performance is exploratory. These results measure retrospective product discovery.

## Cold-start policy

Show training-set best-sellers to customers with no known purchases. For customers with at least one known SKU, rank candidates with item-item, exclude known purchases, and fill any remaining slots with popular products. Customers with one known SKU use that product as the starting point. The two cold-start examples verified list generation and the exclusion rule. Ranking quality for customers with zero or one known SKU remains unmeasured.

## Run the notebook

[01_data_profiling.ipynb](notebooks/01_data_profiling.ipynb) is the single project notebook for Tasks 1–12, from profiling through cold start and the decision log. The growth-team write-up is linked below.

1. Place the course CSV at `data/recom_v2.csv`. Git ignores that directory.
2. From the repository root, create a Python environment and install the dependencies.

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install pandas numpy scipy scikit-learn matplotlib notebook ipykernel
   ```

3. From the `notebooks/` directory, launch Jupyter and open `01_data_profiling.ipynb`. Select the environment you created and run the cells in order. The notebook expects `../data/recom_v2.csv` relative to that directory. The `%pip` cells are optional once the dependencies are installed.

- [Project roadmap](PROJECT_PLAN.md)
- [Decision log](DECISION_LOG.md)
- [Recommendation for the growth team](GROWTH_RECOMMENDATION.md)
