
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pandas numpy matplotlib seaborn ipykernel

python -m pip install notebook


# Grocery Recommendation Engine

Can personalized recommendations surface more relevant, previously unpurchased grocery products than a top-10 popularity list?

The input is three months of transaction lines. A purchase is an implicit signal of interest. An unobserved customer–product pair has unknown preference.

## Project workflow

| Notebook | Tasks |
| --- | --- |
| [Data profiling](notebooks/01_data_profiling.ipynb) | 1, 2, 3 |
| [Customer–product matrix](notebooks/02_customer_product_matrix.ipynb) | 4, 5 |
| [Popularity baseline](notebooks/03_popularity_baseline.ipynb) | 6 |
| [Model comparison](notebooks/04_model_comparison.ipynb) | 7, 8, 9, 10 |
| [Cold start and growth recommendation](notebooks/05_cold_start_and_recommendation.ipynb) | 11, 12 |

See the [project roadmap](PROJECT_PLAN.md) for all 12 task requirements and the [decision log](DECISION_LOG.md) for choices and trade-offs.

## Evaluation

Use one seeded random leave-one-item-out split (seed 7). For each customer with at least three distinct purchased products, hold out one distinct product and remove every line for that customer–product pair before deriving weights, popularity, similarities, or factors. Keep their other products as known history. Rank from the training catalog and exclude training-owned items for all four methods. Count held-out targets missing from the training catalog as misses and report their count. Recall@10 is the fraction of customers whose hidden product appears in the top 10. NDCG@10 gives more credit when the hidden item ranks higher. Report lift as (model score − baseline score) ÷ baseline score when the baseline is nonzero. This is an offline product discovery test.

The four primary methods are popularity by distinct training buyers, item–item cosine, user–user cosine, and TruncatedSVD. Record their results in one table and recommend whether to ship a personalized method or retain popularity. Specify a fallback for customers with limited history and how the growth team will monitor catalog coverage.

## Data and status

Place the course file at `data/recom_v2.csv` locally. Git ignores `data/`. The notebooks currently contain task instructions and expected outputs. Implementation, clean-checkout execution instructions, and measured results are pending the CSV.
