# A/B Test: Average Bidding vs Maximum Bidding

## Project Overview
This project analyzes an A/B test comparing **Average Bidding** and **Maximum Bidding** strategies for an online advertising system.  
The goal was to evaluate whether the new Average Bidding system improves key business metrics such as **Conversion Rate (CR)**, **Click-through Rate (CTR)**, **Cost per Click (CPC)**, and **Cost per Acquisition (CPA)**.

The full analysis is available in [`AB_Test.ipynb`](./AB_Test.ipynb).

---
## Project Highlights
- Designed and executed a **full A/B testing workflow**: hypothesis → sample size → analysis → business insight  
- Combined **statistical rigor** (z-test, t-test, CI) with **business interpretation**  
- Produced actionable recommendations for decision-making

---  
## Business Conclusion
- The new **Average Bidding** system increases clicks but fails to improve actual conversions.  
- Higher CTR did not translate into higher CR, suggesting users click more but hesitate to convert.  
- CPC and CPA showed no improvement, raising concerns about ROI.  
- **Recommendation:** Do **not** launch the new system yet. Extend the experiment to a larger sample and perform customer funnel analysis to identify where drop-offs occur.
---

## Experiment Design
- **Hypothesis**  
  - **Null (H₀):** No difference between Average Bidding and Maximum Bidding.  
  - **Alternative (H₁):** There is a significant difference.  
- **Unit of Diversion:** Randomized split of site visitors  
- **Target Population:** Visitors in the last 90 days  
- **Minimum Sample Size per Variation:** ~13,600 (calculated via power analysis, α=0.05, β=0.2)  
- **Primary Metric:** Conversion Rate (CR)  
- **Diagnostic Metrics:** CTR, CPC, CPA  
- **Test Duration:** 1 month  

---

## Data & Methods
- **Data Preparation:** Aggregated control and experiment group data from `Two_Groups_Summarized.csv`.  
- **Metrics Computed:** CTR, CPC, CPA, CR.  
- **Statistical Analysis:**  
  - Proportion z-tests for CTR/CR  
  - Confidence intervals for all metrics  
  - T-tests for CPC and CPA  
- **Tools & Libraries:** Python, Pandas, NumPy, Jupyter Notebook  

---

## Key Results
- **CTR (Click-through Rate):** ↑ ~3% (**statistically & practically significant**)  
- **CR (Conversion Rate):** ↓ ~1% (**statistically significant, negative impact**)  
- **CPC (Cost per Click):** No significant change, slightly higher in experiment  
- **CPA (Cost per Acquisition):** No significant change, slightly higher in experiment  

