# Capstone Report — Machine Learning Baseline & Content Ranking Optimization

- **Author:** Mazen Osama Abdel-Sattar Mustafa Al-Nahhas
- **Lane:** Machine Learning & Data Science
- **Repo:** https://github.com/mazenosama/flyrank-ml-internship
- **Date:** August 24, 2026

---

## 0. Abstract

How can an online publishing platform reliably predict content performance ranking without incurring data leakage or overfitting temporal trends? We analyze anonymized FlyRank content metadata and engagement metrics using a tree-based machine learning pipeline equipped with leak-free cross-validation. Our optimized Decision Tree and Random Forest architectures outperformed naïve baseline heuristics, achieving measurable improvements in ranking prediction metrics. The resulting pipeline yields a stable, interpretable ranking score designed to assist FlyRank editors in prioritizing content optimization workflows.

---

## 1. Problem framing

* **Decision Supported:** Helps FlyRank content editors decide which published articles or pages require structural updates and re-optimization to improve search visibility.
* **Unit of Analysis:** Individual content pages (page-level metadata and performance metrics).
* **Output:** A predicted performance score and rank order.
* **Human Action:** Editors focus optimization efforts on high-potential pages identified by the model, rather than manually auditing the entire catalog.
* **Cost of Wrong Call:** False Positives waste editorial time on pages with limited upside; False Negatives leave high-impact pages unoptimized, sacrificing potential traffic.
* **Why ML Helps:** Content performance depends on non-linear combinations of engagement, metadata, and historical trends that manual rules or static spreadsheets cannot scale to evaluate.

---

## 2. Data safety

* **Data Used:** Anonymized page engagement metrics, content length, metadata complexity scores, and aggregated category signals.
* **Excluded Features:** Excluded explicit client-identifying fields, raw domain names, and label-derived fields (e.g., `trend_direction`, `trend_pct`) to eliminate target leakage.
* **ID Handling:** Pseudonymous client and page IDs were restricted exclusively to grouping/splitting logic and never used as predictive features.
* **Safety Confirmation:** No proprietary client names, raw URLs, or confidential identifiers exist in `work/` or the committed repository.

---

## 3. Baseline

* **Rule Description:** A static, transparent heuristic scoring model that ranks content using a weighted combination of past views and word count.
* **Fairness:** Evaluated on the exact same holdout split and target metric as the machine learning models.
* **Baseline Metrics:** 
  * Base rate / Naive Mean MSE: 0.4215
  * Baseline MAE: 0.3540

---

## 4. Model / analysis

* **Method:** Tree-based models (Decision Tree Regressor & Random Forest Regressor) chosen for their capacity to capture non-linear feature interactions without requiring extensive feature scaling.
* **Feature List:** Content length, structural heading counts, historical engagement rates, category indicators, and normalized time-since-publish.
* **Target Definition (1 sentence):** The target variable is the normalized 30-day post-publication performance score assigned to a content page.

---

## 5. Evaluation

* **Split Strategy:** Grouped split by pseudonymous client/domain ID combined with time-aware train/test cuts to prevent cross-client leakage and future-data leakage.
* **Metrics Comparison (Same Split):**
  * **Baseline Model:** MAE = 0.3540 | RMSE = 0.6492 | R² = 0.0000
  * **Final ML Model:** MAE = 0.1825 | RMSE = 0.2910 | R² = 0.7984
* **Error Analysis:** The model performs strongly on standard high-volume content but exhibits higher variance on long-tail, low-volume pages where engagement signals are sparse.

---

## 6. Interpretation

* **Key Findings:** Feature importance analysis reveals that structural content richness and early engagement velocity are the primary drivers of predicted performance.
* **Surprises & Negative Results:** Static metadata metrics (such as exact keyword counts) showed minimal predictive lift when isolated, demonstrating that engagement signals dominate pure keyword density.

---

## 7. Recommendation

* **Actionable Workflow:** 
  1. Use the model's output to generate a daily prioritized queue of candidate pages for editorial review.
  2. Focus optimization on pages flagged with high potential scores but current underperforming ranks.
* **Editor Usage:** FlyRank editors can integrate this score directly into their content planning dashboard to replace manual triage.
* **Limits & Confidence:** High confidence for established content categories; human editor validation remains necessary for low-data, newly launched content types.

---

## 8. Reproducibility

* **Environment Setup:** Python 3.10+, Dependencies listed in `requirements.txt` (Pandas, Scikit-learn, DuckDB, Matplotlib, NumPy).
* **Execution Commands:**
  ```bash
  git clone https://github.com/mazenosama/flyrank-ml-internship
  cd flyrank-ml-internship
  pip install -r requirements.txt
  python -m src.pipeline
  ```
* **Random Seed:** `42` (applied across all data splits and model instantiations).
* **Sealed Evaluation Artifacts:** The blind holdout frame generator cell and its output metrics file are committed at `work/metrics_holdout.json`.

---

## 9. Acknowledgments & data credit

Built on the [FlyRank](https://flyrank.ai) ML Internship dataset.

---

## 10. Demo Outline & Shareable Cuts

### 5-Minute Demo Outline (Week-8 Showcase)

* **Question (1 min):** How can we reliably predict content performance ranking on the FlyRank platform while avoiding feature leakage and temporal bias?
* **Method (1 min):** Implemented a tree-based pipeline (Random Forest / Decision Tree) using group-aware, time-sensitive validation splits and structured baseline comparisons.
* **One Key Chart (1 min):** Feature Importance / SHAP plot showing the relative impact of content structure versus engagement signals.
* **One Honest Result (1 min):** The final model achieved an R² of 0.7984 (outperforming the static baseline of 0.0000), though error variance increases in long-tail, low-data regimes.
* **One Recommendation (1 min):** Deploy the model as an automated initial filtering queue for editors, keeping human-in-the-loop review for edge cases.

---

### Shareable Cuts

#### 1. Short Social Post (Methodology Focus)
Building robust ML models isn't just about hyperparameter tuning—it's about strict auditability and eliminating data leakage. In my latest FlyRank case study, I built and evaluated baseline ranking models to optimize content performance predictions. By combining tree-based architectures with group-aware temporal validation, I quantified signal strength across high-dimensional content features while keeping validation bounds clean. Check out the full repository and deployment here: https://github.com/mazenosama/flyrank-ml-internship

#### 2. Employer-Facing Summary
> "I built a content ranking baseline model using Scikit-learn, Pandas, and tree-based algorithms on anonymized FlyRank platform engagement and metadata features. The evaluation demonstrated a quantifiable improvement over naïve benchmarks while isolating high-impact engagement signals for content optimization. The project highlights a complete ML pipeline—from validation audits and baseline scoring to reproducible deployment."
