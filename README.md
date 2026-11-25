# Grocery Recommendation Engine

Can a personalized top-10 grocery list predict what a customer buys next better than showing everyone the same ten best-sellers?

This project uses three months of grocery transactions. Purchases provide implicit feedback about customer preferences. The final deliverable is a reproducible comparison and a recommendation for the growth team, including how to serve customers with little or no purchase history.

## Course milestones

| Tasks | Work | Deliverable |
| --- | --- | --- |
| 1–4 | Profile the data, confirm transaction granularity, and measure sparsity | Labeled sparse customer–product matrix and data profile |
| 5–6 | Define the implicit feedback signal and score the ten best-sellers | Documented preference rule and baseline results |
| 7–10 | Compare item–item, user–user, and matrix factorization with the baseline on the same split | Top-10 ranking metrics and coverage by model |
| 11–12 | Evaluate cold start and summarize what to ship | Growth-team write-up and completed decision log |

## Notebook sequence

- [Data profiling](notebooks/01_data_profiling.ipynb)
- [Customer–product matrix](notebooks/02_customer_product_matrix.ipynb)
- [Top-10 popularity baseline](notebooks/03_popularity_baseline.ipynb)
- [Personalized model comparison](notebooks/04_model_comparison.ipynb)
- [Cold start and rollout recommendation](notebooks/05_cold_start_and_recommendation.ipynb)

## Proposed evaluation

- Use a chronological split. Fit all models, popularity rankings, and preference weights using training transactions only. Reserve the final window for evaluation and tune any settings on an earlier validation window.
- Start with binary customer–product purchase history as the preference signal. Compare purchase frequency if repeated purchases add useful information after transaction grain and returns are understood.
- Rank the top 10 products from the training catalog. Keep repeat purchases eligible initially because grocery replenishment is part of the use case. Apply the same eligibility rules to every method.
- Report Recall@10 and NDCG@10. Recall measures how many relevant products the list recovers, and NDCG rewards placing them higher. Report customer coverage and how many held-out purchases involve products unseen in training.
- Compare results for returning and new customers. Test the training-set popularity list as a fallback for customers the personalized methods cannot serve. If the personalized models do not beat popularity, report that result and recommend the strongest supported option.

## Status

The notebooks currently contain task outlines. The transaction dataset and Module 2.2 data details are needed to confirm the schema, split dates, and baseline ranking rule. Results are pending.

Keep transaction extracts under the local `data/` directory. Git ignores this directory.

See [DECISION_LOG.md](DECISION_LOG.md) for proposed choices and how to validate them.
