# Decision log

Record the trade-off as each task is completed. Proposed choices and course reference figures are marked explicitly.

| Decision | Choice and rejected alternative | Why | What it cost |
| --- | --- | --- | --- |
| Item granularity | Proposed: `Code_Product` over `ItemKey` | An exact SKU can be surfaced directly. Family-level aggregation provides denser evidence. | Course references are about 2.4% SKU density and 3.3% family density. About 41% of lines lack a family key. Verify both. |
| Implicit feedback | Compare binary, basket counts, log counts, and spend | Repeated baskets may indicate stronger interest. Log counts temper frequent purchases. Spend mixes preference and price. | Measure repeat share and changes in ranking performance. |
| Split | Course requirement: seeded leave-one-item-out for customers with at least three distinct products | The four methods face identical hidden targets and retain at least two products per evaluated customer. | Measure cohort exclusions. This protocol does not estimate prospective performance. |
| Candidate filter | Course requirement: exclude products already seen in training | The objective is discovering products the customer has yet to buy in their visible history. | Measure the number of filtered candidates and unavailable held-out products. |
| Model and rank | Pending comparison against popularity | Choose using measured lift, coverage, and operational cost. | Record rank curve, metric change, and compute cost. |
| Cold start | Compare popularity, one-item neighbors, family suggestions, and blending | Sparse-history customers still need recommendations. | Measure segment coverage, offline proxy results, and fallback complexity. |
