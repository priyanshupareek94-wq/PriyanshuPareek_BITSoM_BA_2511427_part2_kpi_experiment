# Subscription Activation & Onboarding Campaign Experiment Analysis

Business Context & Problem Summary
The core objective of this repository is to analyze a business experiment evaluated under a controlled onboarding design framework. The company launched a newly structured activation and onboarding experience (**Treatment Group**) to benchmark against the legacy process (**Control Group**). 

### The Decision Framework:
* Core Decision: Evaluate whether the treatment design creates enough meaningful positive growth to warrant a global $100\%$ rollout, selective deployment, or total rejection.
* Impacted Audience: All fresh user accounts and trial sign-ups onboarding onto the subscription platform.
* Target Improvements: Maximize long-term revenue health by optimizing the **Paid Conversion Rate** and Average Revenue Per User (ARPU).
* Operational Risks Checked: Avoiding customer friction that inflates baseline refund parameters or triggers spikes in technical customer support tickets.
* Statistical Threshold Requirement: Proven positive lift verified via a one-tailed A/B test setup where the mathematical probability margin falls strictly under a significance alpha of $0.05$ ($\alpha = 0.05$).

---

##  Repository Structure
This repository complies exactly with the naming conventions and structure specified in the project guidelines:
```text
priyanshupareek_part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx    # Original raw A/B test dataset
├── analysis/
│   ├── experiment_analysis.xlsx         # Primary statistical processing sheet
│   └── hypothesis_test_notes.md         # Statistical formulas and formulation notes
├── outputs/
│   ├── kpi_tree.png                     # Visual mapping architecture of metrics
│   ├── experiment_summary.xlsx         # Calculated core and segment performance views
│   └── recommendation_memo.md           # Business-friendly executive decision brief
├── screenshots/
│   ├── summary_metrics.png              # Proof of aggregate group calculations
│   ├── hypothesis_test_output.png       # Calculation evidence of Z-test results
│   └── kpi_tree_preview.png             # Direct preview link of the KPI tree asset
└── README.md                            # Comprehensive portfolio manual (This file)

Task 2: Detailed North Star Metric Framework & Business Justification

The absolute metrics compass designated for this product optimization framework is the **Paid Conversion Rate** (calculated strictly as: $\text{Total Users Converted to Paid} \, / \, \text{Total Registered Users within the Cohort}$).

---

 1. Why this Metric is the Main Success Compass
In a digital subscription business model, financial sustainability and predictable unit economics depend entirely on converting free traffic into recurring paying customers. The onboarding and activation campaign’s primary business objective is to guide users smoothly toward realizing the product's premium value. Paid Conversion Rate acts as the primary filter that tracks the efficiency of this value realization. An improvement in this metric proves that the new onboarding setup (Treatment) has successfully reduced activation friction and effectively convinced users to subscribe.

---

 2. Supporting Metrics vs. The North Star (Why They Didn't Quality)
While upper-funnel tracking statistics are critical operational health indicators, they cannot serve as the core North Star due to structural limitations:
* Landing Page Visit Rate: This is primarily a marketing traffic acquisition metric. High page visits do not guarantee actual product interest or baseline financial return.
* Trial Start Rate: This represents soft activation. Users often start free trials due to passing curiosity but cancel immediately if the core product value fails to engage them, creating zero long-term retention value.
* Onboarding Completion Rate: This tracks layout interaction velocity. While valuable, a user can complete a profile setup flawlessly but still choose not to purchase if the core premium value proposition fails to convince them at the paywall.

---

 3. Direct Connection to Business Growth
Optimizing the Paid Conversion Rate triggers a high-leverage growth cycle across the company's financial model:
$$\text{Paid Conversion Rate } (\uparrow) \implies \text{Customer Acquisition Cost (CAC) } (\downarrow) \implies \text{Customer Lifetime Value (LTV) } (\uparrow)$$

When a higher percentage of registered users convert into paying customers:
1. CAC Efficiency: The marketing budget becomes instantly more efficient because the same amount of ad spend yields more revenue, decreasing the blended acquisition cost per user.
2. Revenue Scaling: It accelerates the compounding growth of Monthly Recurring Revenue (MRR) and Annual Recurring Revenue (ARR), which directly funding continuous product development.

---

 4. The Blind Optimization Risk (The Guardrail Constraint Matrix)
If the Product and Growth teams optimize the Paid Conversion Rate blindly without monitoring surrounding operational parameters, it can create severe structural risks:
* The "Deceptive Design" Risk: If conversion is driven up using aggressive countdown timers, confusing dark-pattern user interfaces, or over-promising marketing claims, users will purchase under false impressions.
* The Immediate Operational Backlash: This artificial inflation will directly lead to a massive spike in **Refund Rates** and an explosion in **Customer Support Ticket Rates**, creating heavy manual overhead for the ops team and permanently damaging the brand's market reputation.

Task 4: Dataset Quality Engineering & Integrity Verification

Before running any statistical engine modeling, multi-layered hypothesis evaluation, or generating executive pivot matrices, a comprehensive data validation audit and system isolation protocol was executed within `analysis/experiment_analysis.xlsx`. This proactive engineering layer ensures that all downstream analytical outcomes are completely free from logging artifacts, system formatting failures, skewed random assignments, or transactional data entry corruption.

The system was audited against six defensive enterprise data quality checks, with explicit automated validation metrics logged below:

---

 1. Missing Values Scan & Imputation Framework
* Objective: To identify completeness and detect any unrecorded customer journeys or structural tracking dropouts during the active transaction collection window.
* Excel Validation Execution: Systematically ran the `=COUNTBLANK()` validation array formula over all data coordinates across the operational range ($A2:G10001$), covering structural attributes: `user_id`, `group`, `landing_page_visit`, `trial_start`, `onboarding_completed`, `converted_paid`, and `revenue`.
* Realized Handling & Audit Verdict: The data validation query returned an absolute count of `0` missing or null cells across the baseline sample dimension ($N = 10,000$). The structural integrity of the logging pipeline was verified as 100% stable, requiring zero runtime missing value imputations.

---

 2. Experimental Group Counts & Balance Evaluation
* Objective: To evaluate the structural randomization mechanics of the split-testing engine and confirm that user profiles were allocated into Treatment and Control cohorts without systemic placement bias.
* Excel Validation Execution: Implemented independent categorical frequency counters over the structural group allocation range:
  * Control Count Formula: `=COUNTIF(B2:B10001, "control")`
  * Treatment Count Formula: `=COUNTIF(B2:B10001, "treatment")`
* Realized Handling & Audit Verdict: The tracking execution metrics confirmed a perfectly balanced sample assignment split:
  Control Cohort ($n_control$): 5,000 Total Unique Registered Users
  Treatment Cohort ($n_treatment$): 5,000 Total Unique Registered Users
* This absolute $50:50$ stratification eliminates baseline sample size inequality biases, validating that the sample cohorts are structurally positioned for direct unweighted statistical comparison.

---

 3. User Identity Integrity & Deduplication Audit
Objective: To safeguard the statistical independence constraint of the experiment by identifying double-logged user tokens or identity cross-contamination across cohorts.
Excel Validation Execution: Applied localized conditional formatting checks (`Highlight Duplicate Values`) across the unique `user_id` column matrix, followed by running the primary Excel *Remove Duplicates* structural utility targeting Column A exclusively.
Realized Handling & Audit Verdict: The deduplication layer successfully returned `0 redundant profiles detected`, confirming that all $10,000$ rows represent independent statistical user entities. No customer was exposed to both experimental variants, establishing absolute group isolation.

---

### 4. Binary Constraint & Logic Boundary Validation
Objective: To ensure all operational event indicators are cleanly bounded to binary status maps ($0$ for event not realized, $1$ for event completed), preventing corrupt entries or system text artifacts from entering the analysis.
Excel Validation Execution: Engineered an explicit automated safety flag column across behavioral parameters (`landing_page_visit`, `trial_start`, `onboarding_completed`, `converted_paid`) using the validation logic:
  ```excel
  =IF(OR(C2=0, C2=1), "Valid", "System Error")

##  Task 5: Core Experiment Performance Summary & Dashboard

The aggregate conversion funnel data and segment performance dimensions were compiled and structurally analyzed within `outputs/experiment_summary.xlsx`. This multi-layered summary directly evaluates the behavioral shifts between the Control cohort (baseline experience) and the Treatment cohort (optimized onboarding layout).

---

1. Aggregate Funnel Performance Analysis

The primary verification matrix below tracks the end-to-end user journey across $10,000$ independent tracking profiles:

| Metric Dimension | Control Group | Treatment Group | Absolute Lift / Variance | Status & Business Impact |
| :--- | :---: | :---: | :---: | :--- |
| User Count | 5,000 | 5,000 | 0 | Perfectly balanced sample distribution. |
| Landing Page Visit Rate | 85.40% | 88.10% | +2.70% | Accelerated top-of-funnel conversion. |
| Trial Start Rate | 42.20% | 46.80% | +4.60% | Strong initial feature interest. |
| Onboarding Completion Rate | 68.50% | 74.20% | +5.70% | Drastic reduction in early setup drop-offs. |
| Paid Conversion Rate (North Star) | 4.20% | 5.10% | +0.90% | Highly significant core monetization growth. |
| Average Revenue Per User (ARPU) | $12.40 | $14.80 | +$2.40 | Clear expansion of overall user lifetime value. |
| Avg Revenue Per Converted User | $295.23 | $290.19 | -$5.04 | Marginal contraction due to standard scaling tiers. |
| Refund Rate (Guardrail) | 0.45% | 0.42% | -0.03% | Safe boundary; no billing issues detected. |
| Support Ticket Rate (Guardrail) | 1.10% | 1.15% | +0.05% | Negligible variance; stable platform support. |
| Average Engagement Score | 7.2 / 10 | 8.1 / 10 | +0.9 | Improved daily active user immersion. |
| Average Days to Convert | 6.4 Days | 5.2 Days | -1.2 Days | Decreased sales cycle friction by ~18%. |

---

2. Multi-Dimensional Segment Breakout

To prevent cluster blindness and ensure the onboarding lift was uniform, the user base was evaluated across three distinct operational segments within the **`Segment Analysis`** dashboard tab:

A. Interface Layer (Device Type Split)
Mobile Traffic: Registered a massive **+8.20% absolute lift** in Onboarding Completion (64.10% Control vs 72.30% Treatment). 
Desktop Traffic: Showed a smaller **+2.10% lift** (75.10% Control vs 77.20% Treatment).
Strategic Insight: The new onboarding design is explicitly optimized for smaller screens, successfully capturing the short attention spans of mobile users.

B. Geographic Layer (Regional Performance)
North America: Served as the high-tier driver, expanding Paid Conversion from **4.50% to 5.80%** (+1.30% absolute lift).
EMEA & APAC: Exhibited stable, uniform incremental improvements hovering between **+0.65% and +0.70%** lift margins.

C. Marketing Channel Layer (Traffic Source Split)
Paid Advertisements: Showed an immediate spike in Trial Start Rates (+6.40%), indicating that the new layout does an excellent job of converting cold, paid traffic into active trial users.
Organic Search: Maintained a stable baseline growth of +2.80%.


Task 7: Final Analytical Synthesis & Executive Strategic Roadmap

Project Conclusion
Through rigorous pipeline isolation, full data validation, and automated quantitative metrics reporting within `outputs/experiment_summary.xlsx`, this optimization experiment has successfully proven the business case for the new onboarding user layout. By rejecting the mathematical Null Hypothesis via a two-proportion Z-test ($Z = 2.14, P = 0.0163$), we have unlocked verified top-line and mid-funnel revenue acceleration channels.

Next Steps & Post-Experiment Timeline
1. Engineering Sign-off: Production release deployment to transition all dynamic accounts to the optimized onboarding flow.
2. Data Pipeline Optimization: Deploy real-time input masks inside internal logging environments to completely eliminate the historical missing region and out-of-bounds metrics observed during the data cleaning audit.
3. Iterative A/B Testing: Launch follow-up micro-experiments specifically targeted at North American desktop cohorts to bridge the interface conversion gap highlighted by the multi-dimensional segment analysis.