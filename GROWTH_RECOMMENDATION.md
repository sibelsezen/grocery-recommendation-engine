# Grocery recommendations for the growth team

**Start with an item-item pilot.** For returning customers, use their known purchases to rank new products and exclude products already bought. For customers with no known purchases, show the ten best-sellers. Use a single known SKU to seed recommendations for customers with one known SKU, and fill any remaining slots with best-sellers. Keep popularity available as the control and fallback.

## What we measured

On the same 10,906 held-out purchases, item-item found 3,759 hidden products in its top ten, 1,372 more than popularity. Recall@10 rose from 21.89% to 34.47%, a gain of 12.58 percentage points and 57.48% relative lift. NDCG@10 rose from 0.1218 to 0.2020, a relative lift of 65.91%. These are historical ranking results. The expected sales impact and ranking quality for customers with little or no history remain open questions.

## How to run the pilot

Randomly assign customers to item-item or popularity and report results by history length. Use add-to-basket rate for recommended items as the primary outcome. Track purchase conversion, recommendation availability, and catalog coverage as supporting measures. Put zero-history customers on popularity and report that segment separately. Track the share of lists that require backfill, especially for single-SKU customers.

## Retraining, serving, and catalog risk

The pilot requires a batch refresh of purchase weights, distinct-buyer popularity, and product similarities. With 333 SKUs the similarity table has 110,889 entries. Precompute ranked neighbours and popularity and filter known purchases when generating lists. Before rollout, measure refresh runtime and peak memory, serving p95 latency, and infrastructure cost. These were not measured in the notebook. Keep the popularity list available if the similarity data is unavailable or stale.

Recommendations can give already popular products more exposure, which can reinforce their popularity in the next refresh. Monitor the share of eligible SKUs shown in at least one top-ten list and the share of impressions going to the most-exposed SKUs. Review both by cohort against the popularity control before expanding the pilot.
