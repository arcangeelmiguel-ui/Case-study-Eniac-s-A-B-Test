# ENIAC × MAGIST
### A/B Testing & Statistical Decision-Making

> Data-driven decision on which homepage banner to keep live.
> **Decision: Keep Version A.**

---

## 1. Executive Summary

**Client:** ENIAC — E-commerce for computers & electronics  
**Partner:** MAGIST  
**Objective:** Identify the homepage banner with the highest conversion performance.

Four banner variations were tested in a controlled experiment. The decision was based not only on Click-Through Rate, but also on user retention metrics.

**Final Recommendation:**  
Retain **Version A (White — SHOP NOW)** as the live version. No alternative demonstrated a statistically significant improvement.

---

## 2. Experiment Design

| Version | Button Color | Button Text | Role |
| :--- | :--- | :--- | :--- |
| **A** | White | SHOP NOW | Control |
| **B** | Red | SHOP NOW | Variant |
| **C** | White | SEE DEALS | Variant |
| **D** | Red | SEE DEALS | Variant |

**Experiment Period:** October 13 – 20, 2021  
**Baseline Traffic:** 50,061 visits  
**Experiment Traffic:** 100,182 visits

| Version | Visits | Clicks | CTR |
| :--- | :--- | :--- | :--- |
| A | 25,326 | 512 | 2.02% |
| B | 24,747 | 281 | 1.14% |
| C | 24,876 | 527 | 2.12% |
| D | 25,233 | 193 | 0.76% |

---

## 3. Methodology

The analysis follows a rigorous, three-stage statistical framework.

### 3.1 Welch’s t-Test — Page A vs. Page B

Comparison of two independent samples with unequal variances.

- **Significance Level:** α = 0.10 | **Confidence:** 0.90
- **Test Statistic:** t = -1.10
- **Degrees of Freedom:** df = 27.69 ≈ 28
- **Critical Values:** -1.701 / +1.701
- **Result:** H0 not rejected. No significant difference.

### 3.2 Chi-Squared Test of Independence — A vs. B vs. C vs. D

Test to determine whether click behaviour depends on the banner version.

- **Contingency Table:** Click / No-Click × Version
- **Degrees of Freedom:** df = (4-1) × (2-1) = 3
- **Result:** Significant association. Click behaviour depends on the version.

### 3.3 Post-Hoc Analysis with Bonferroni Correction — A vs. C

A and C showed the highest CTR and were compared directly.

- **Hypothesis:** H0: A and C are equal. H1: A and C are different.
- **Correction:** α Bonferroni = 0.05 / 6 = 0.0083
  *6 = all possible pairs from 4 versions*
- **Result:** Chi² = 0.53, p-value = 0.46, df = 1
- **Decision:** p = 0.46 > 0.0083 → H0 not rejected. No significant difference between A and C.

---

## 4. Business Metrics Beyond CTR

A high CTR alone is not sufficient. Retention metrics were evaluated in parallel.

| Version | CTR | Drop-Off Rate | Homepage-Return Rate |
| :--- | :--- | :--- | :--- |
| **A** | 2.02% — Good | **~62% — Best** | 5.3% — Highest |
| B | 1.14% — Low | No data — Collection error | No data — Collection error |
| **C** | **2.12% — Highest** | ~71% — Worst | 4.7% — Medium |
| D | 0.76% — Lowest | ~69% — High | **~2.6% — Best** |

**Definitions:**
- **Drop-Off Rate:** Share of users who leave without continuing. Lower is better.
- **Homepage-Return Rate:** Share of users who return to the homepage after navigating. Lower is better.

---

## 5. Conclusion & Business Decision

**We keep Version A.**

1.  **No statistical evidence:** The difference between A (2.02%) and C (2.12%) is not significant (p = 0.46).
2.  **Retention risk:** C has a substantially higher Drop-Off (71% vs. 62%). More clicks do not compensate for more lost users.
3.  **Control principle:** The control version is retained unless a challenger is *clearly and significantly* better. Version C does not meet this standard.

> **Statistical Rule Applied:** If the new version is not significantly better than the control, keep the control.

---

## 6. Technology Stack

- **Language:** Python 3
- **Environment:** Google Colab
- **Libraries:** pandas, NumPy, SciPy, Matplotlib
- **Key Function:** `scipy.stats.chi2_contingency`

---

## 7. Repository Structure

```text
├── eniac_a.csv
├── eniac_b.csv
├── eniac_c.csv
├── eniac_d.csv
├── notebook.ipynb      # Full analysis: Welch, Chi-Squared, Bonferroni
└── README.md
