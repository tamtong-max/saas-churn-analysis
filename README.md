# SaaS Subscriptions, Billing & Churn Analysis

Group analytics project (ISBA 2401) analyzing 15,000 B2B SaaS contracts (159,792 invoices; 60,000 users, Jan 2023–Sep 2026) in Python (`pandas`, `numpy`, `matplotlib`, `scipy`, `statsmodels`, `scikit-learn`)[cite: 1, 2].

## Key Findings
- **Pricing & Revenue:** Annual discounts cost ~$4.04M/month in live MRR with no significant 12-month retention lift ($p = 0.95$); companies with 201+ employees generate 56% of live MRR from 13% of live contracts[cite: 2].
- **Retention Lifecycle:** Monthly cancellation stays steady at ~1.35% per contract-month across tenure windows[cite: 2].
- **Second-Subscription Propensity:** Faster first-purchase accounts show higher repeat-purchase rates (verify ML section in the final notebook before citing AUC 0.58)[cite: 2].

## Caveats
- Uses a synthetic Kaggle dataset (*GenerateRealData*, CC BY 4.0)[cite: 2].
- Cohort comparisons use `observed_12m` to handle right-censoring[cite: 2].
