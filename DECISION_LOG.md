# Decision log

| Decision | Proposed choice | Alternative and trade-off | Evidence needed |
| --- | --- | --- | --- |
| Transaction grain | Confirm the meaning of one row before aggregating | Treating rows as purchases can overcount duplicate lines or undercount multi-unit purchases | Data dictionary, key checks, and quantity and return distributions |
| Preference signal | Start with binary purchase history | Purchase frequency may capture loyalty but can overweight frequently replenished staples | Compare both signals on the same validation window |
| Baseline ranking | Confirm what best-selling means after profiling | Units sold may favor bulk orders, while distinct buyers measure customer reach | Course requirements, quantity semantics, and rank sensitivity |
| Holdout | Use a chronological cutoff shared by all methods | A random split may let future transactions influence training | Date range, purchase counts by week, and customer and product overlap |
| Repeat purchases | Keep previously purchased products eligible | Filtering repeats tests product discovery and changes the business question | Repeat purchase share and feedback from the growth team |
| Cold start | Evaluate training-set popularity as a fallback for new customers | A segment-specific fallback needs segment data available at recommendation time | Coverage and ranking performance for customers with little or no history |
