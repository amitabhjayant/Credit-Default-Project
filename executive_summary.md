# Customer Risk Segmentation — Executive Summary

**Dataset:** UCI Default of Credit Card Clients (30,000 accounts, 6-month repayment history)
**Method:** Unsupervised segmentation (K-means, validated against Hierarchical, GMM, DBSCAN)
**Author:** [Your Name] | MSc Economics, IIT Delhi

---

## 1. Objective

Retail banks and card issuers need to identify which customers pose elevated credit risk *before* a formal default event, so that intervention (limit adjustments, outreach, monitoring) can happen early. This project segments 30,000 credit card customers into behaviorally distinct groups using **only unsupervised learning on repayment behavior** — no default labels were used to build the segments — and then checks whether those segments line up with real-world default outcomes.

## 2. Approach

Three engineered features captured the economics of repayment behavior, built from six months of billing and payment history:

| Feature | What it measures |
|---|---|
| `util_ratio` | Share of credit limit currently in use |
| `payment_ratio` | Share of billed amount actually repaid |
| `avg_delay` | Average repayment status across 6 months (on-time to delinquent) |
| `log_limit_bal` | Log-transformed credit limit (scale control) |

Raw monetary variables were log-transformed and outlier-clipped (using percentile floors/ceilings, not arbitrary cutoffs) to prevent a small number of extreme accounts from distorting the analysis — a necessary step given how skewed real financial data is. Features were standardized and four clustering methods were run and compared: **K-means, Hierarchical (Ward), Gaussian Mixture Models, and DBSCAN.**

## 3. Key Finding: Two Behaviorally and Economically Distinct Segments

K-means (k=2) produced the strongest, most stable segmentation across all three internal validation metrics (Silhouette, Davies-Bouldin, Calinski-Harabasz), and was independently corroborated by Hierarchical clustering, GMM, and a PCA-based visualization — all of which identified the same underlying risk direction in the data.

| | **Segment A — "Prudent Revolvers"** | **Segment B — "Stretched Revolvers"** |
|---|---|---|
| Size | 14,128 customers (47%) | 15,872 customers (53%) |
| Avg. utilization | 8% of credit limit | 73% of credit limit |
| Avg. repayment ratio | 82% of bill repaid | 9% of bill repaid |
| Avg. delay status | On-time (–0.83) | Trending late (+0.39) |
| **Actual default rate*** | **14.7%** | **28.8%** |

*\*Default outcome was withheld from clustering and used only afterward, to validate the segments.*

**This is the headline result: customers in Segment B default nearly twice as often as those in Segment A — a pattern the model found using only behavioral features, with no access to default history.** This confirms the segmentation captures real credit risk, not statistical noise.

## 4. Method Comparison & Robustness

| Method | Silhouette ↑ | Davies-Bouldin ↓ | Notes |
|---|---|---|---|
| **K-means (k=2)** | **0.375** | **1.075** | Best performer; primary model |
| GMM (k=2) | 0.350 | 1.120 | Close second; more imbalanced split |
| Hierarchical (Ward) | 0.287 | 1.213 | Same risk direction, weaker separation |
| DBSCAN | n/a* | n/a* | 89% in one dense cluster; flagged 456 accounts (1.5%) as statistical outliers |

*DBSCAN metrics aren't directly comparable — it doesn't assume a fixed cluster count, so its role here is anomaly detection, not segmentation.*

All four methods agree on the *direction* of risk (higher utilization + higher delay + lower repayment = higher risk), which gives confidence the finding is real rather than an artifact of one algorithm's assumptions. The moderate (not extreme) validation scores, together with a PCA visualization showing no natural gap between segments, indicate customer risk behaves as a **continuum rather than two cleanly separated tribes** — an honest and realistic characterization of retail credit behavior, not a limitation to paper over.

## 5. Business Recommendations

**Segment A — Prudent Revolvers (low risk, low utilization, near-full repayment)**
- Strong candidates for credit limit increases and premium product cross-sell
- Low intervention priority; retention-focused engagement

**Segment B — Stretched Revolvers (high utilization, low repayment, elevated delay)**
- Candidates for proactive monitoring and early-warning triggers
- Consider restructured repayment plans or targeted financial counseling rather than aggressive collections, which is often counterproductive at this stage
- Priority segment for credit limit review

**456 DBSCAN-flagged outlier accounts (1.5% of the book)**
- Statistically anomalous on multiple dimensions simultaneously; recommended for manual case-by-case review rather than either automated segment

## 6. Does Segmentation Improve Predictive Modeling?

As a final check, the cluster label was added as a feature to a logistic regression predicting default. **AUC did not improve** (0.6747 → 0.6747) — an expected result, since the cluster label is a compressed summary of the same features already available to the model, and adds no new information a linear model can't already extract directly. This confirms the segmentation's value is in producing an **interpretable, business-actionable summary** for decision-making — not in boosting a downstream predictive model that already has access to the underlying features.

## 7. Limitations

- Dataset is from Taiwan, 2005 — a benchmark dataset, not live/current data; behavioral patterns and thresholds would need re-validation on current-day, region-specific data before production use
- Segments reflect a continuum, not naturally isolated clusters — decision thresholds between segments should be treated as illustrative, not precise cutoffs
- Only 4 engineered features were used by design (for interpretability); a production model would likely incorporate a richer feature set

---

*Full technical notebook, code, and validation detail available in the accompanying repository.*
