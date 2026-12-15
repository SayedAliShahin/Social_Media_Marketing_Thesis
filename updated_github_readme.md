# Social Media Purchase Drivers: What Actually Converts Malaysian Users?

![Status](https://img.shields.io/badge/Status-Proposal%20Completed%20%7C%20Phase%202%20In%20Progress-blue)
![Results](https://img.shields.io/badge/Phase%201%20Results-Preliminary-yellow)
![Design](https://img.shields.io/badge/Design-Explanatory%20Sequential%20(QUAN%20%E2%86%92%20qual)-orange)
![Stack](https://img.shields.io/badge/Stack-Python%20%7C%20PLS--SEM%20%7C%20QualCoder-lightgrey)

> **In 10 seconds:** I analysed survey data from **205 Malaysian social media users**. How people respond to social media ads has the **strongest link to buying ($\beta =$ <span style="color:red">**0.528 — VERIFY AGAINST YOUR PLSPM RUN**</span>)**, channel preference and referral is second ($\beta =$ <span style="color:red">**0.288 — VERIFY**</span>), and family/friend influence is **not significant at 5% ($\beta =$ <span style="color:red">**0.138, p = .064 — VERIFY**</span>)**. Expert interviews are now underway to explain *why*.

**Author:** Sayed Ali Shahin · M.A. Economics, Universitas Islam Internasional Indonesia (UIII) · Depok, 2026

---

## Business Context & Decision
Brands use content, influencers, live streams, and reviews to sell on social media. However, exposure alone does not explain why some users convert while others scroll past—and published evidence on whether peer and family pressure drives online purchases remains mixed.

* **Core Decision:** Where should marketing budgets concentrate: on high-converting ad creative and promotions, on making social media a frictionless and trusted purchasing channel, or on social influence? And can brands reliably count on direct peer pressure at all?
* **Northstar Metrics:** Analysis sample ($N = 205$), Ad Response $\rightarrow$ Purchasing ($\beta =$ <span style="color:red">**0.528**</span>), Channel Preference & Referral $\rightarrow$ Purchasing ($\beta =$ <span style="color:red">**0.288**</span>), Social Influence $\rightarrow$ Purchasing ($\beta =$ <span style="color:red">**0.138, p = .064**</span>).

---

## Executive Summary & Recommendations

| Order | Action | Target Scope | Basis & Next Step |
| :--- | :--- | :--- | :--- |
| **1** | **Prioritize high-converting ad creative and promotional messaging** | Ad awareness, attention, and discount/promotion-driven information seeking (`ATTD`) | Strongest link to buying: $\beta =$ <span style="color:red">**0.528, p < .001**</span>. *Caveat:* items measure ad response rather than general attitude toward buying. HTMT check pending. |
| **2** | **Make social media a seamless and reliable purchasing channel** | Channel preference and user willingness to recommend it (`PBC`) | Second strongest driver: $\beta =$ <span style="color:red">**0.288, p < .001**</span>. *Caveat:* items measure channel preference and referral rather than checkout ease directly. Phase 2 experts will weigh in. |
| **3** | **Avoid over-relying on direct family/friend social pressure** | Direct peer and family influence (`SN`) | Not supported at 5%: $\beta =$ <span style="color:red">**0.138, p = .064**</span>. Phase 2 interviews will uncover whether influence operates indirectly (e.g., via reviews or creators). |

*Note: Recommendations are provisional and will be finalized following Phase 2 expert interviews.*

---

## Deep-Dive Findings & Visual Evidence

### 1. The Data
* **Source:** Zhou et al. (2022), open on Mendeley Data under CC BY 4.0, no personal identifiers.
* **Sample:** 219 responses $\rightarrow$ excluded 14 non-social-media users $\rightarrow$ **205 analysed**. 16 five-point Likert items (4 per construct). Zero missing values; all responses validated within the 1–5 range.
* **Demographics:** Malaysian social media users aged 17+, recruited via convenience and snowball sampling (**81.5% Chinese, 10.2% Malay, 7.8% Indian**).

<p align="center">
  <img src="assets/research_model.png" width="700" alt="Research model: Attitude, Social Norms and Perceived Behavioural Control predicting Purchasing Behaviour" />
</p>

> **Key Takeaway:** <span style="color:red">**[ADD 1-SENTENCE INSIGHT SUMMARIZING THE RESEARCH MODEL DIAGRAM ABOVE — e.g., Ad response (ATTD) exerts nearly twice the direct effect on purchasing behaviour compared to channel preference (PBC), while social norms (SN) fail to reach statistical significance.]**</span>

---

### 2. What Drives Purchasing? (Phase 1: PLS-SEM)
Reflective PLS-SEM executed in Python (`plspm`), 5,000 bootstrap resamples, 95% confidence level. Full code available in [`notebooks/02_pls_sem_analysis.ipynb`](notebooks/02_pls_sem_analysis.ipynb).

| Hypothesis | Path Tested | Standardised $\beta$ | $p$-value | Result |
| :--- | :--- | :---: | :---: | :--- |
| **H1** | Response to ads (`ATTD`) $\rightarrow$ Purchasing (`PB`) | <span style="color:red">**0.528**</span> | <span style="color:red">**< .001**</span> | Supported |
| **H2** | Social influence (`SN`) $\rightarrow$ Purchasing (`PB`) | <span style="color:red">**0.138**</span> | <span style="color:red">**.064**</span> | Not supported at 5% |
| **H3** | Channel preference & referral (`PBC`) $\rightarrow$ Purchasing (`PB`) | <span style="color:red">**0.288**</span> | <span style="color:red">**< .001**</span> | Supported |

* **Ad response leads:** Its standardised effect is roughly **1.8$\times$** stronger than channel preference and referral ($0.528 / 0.288$).
* **Channel preference and referral is a solid second:** Users who plan to rely on social media as a purchase reference—and recommend it to others—report significantly higher purchasing behaviour.
* **Social influence stalls:** Positive in direction but borderline ($p = .064$). Treated rigorously as *"not supported at the 5% threshold"* rather than *"zero effect."*

<p align="center">
  <img src="assets/path_coefficients.png" width="700" alt="Standardised path coefficients with bootstrapped 95% confidence intervals" />
</p>

> **Key Takeaway:** <span style="color:red">**[ADD 1-SENTENCE INSIGHT ON THE CONFIDENCE INTERVALS — e.g., Bootstrapped 95% confidence intervals confirm that H1 and H3 sit well above zero, whereas H2 crosses the zero threshold.]**</span>

---

### 3. Can We Trust the Numbers? (Measurement & Validity Check)
Two survey items sit conceptually close together: `ATTD4` (*"I ever purchase a product that I have become aware of through social media"*) and `PB4` (*"I had the experience of buying a product due to the influence of social media"*). The diagnostic checks below test whether construct overlap or collinearity inflates the structural paths.

| Diagnostic Check | Threshold / Criterion | Result |
| :--- | :--- | :--- |
| Cronbach's $\alpha$ | $\ge 0.70$ per construct | **> 0.91 for all constructs** |
| Outer loadings | Preferably $\ge 0.70$ | <span style="color:red">**[INSERT RANGE, e.g., 0.84 – 0.93]**</span> |
| Composite Reliability (CR) / AVE | CR $\ge 0.70$, AVE $\ge 0.50$ | <span style="color:red">**[INSERT CR & AVE VALUES]**</span> |
| Discriminant validity (HTMT) | $< 0.90$ (ideally $< 0.85$) | <span style="color:red">**[INSERT MAX HTMT VALUE — CRITICAL FOR ATTD/PB]**</span> |
| Inner VIF | $< 3.3$ ideal, $< 5.0$ acceptable | <span style="color:red">**[INSERT MAX INNER VIF]**</span> |
| Common method bias | Harman's single-factor + full-collinearity VIF | <span style="color:red">**[INSERT % VARIANCE & MAX VIF]**</span> |
| Explanatory power ($R^2$, Adj. $R^2$, $f^2$) | Reported for `PB` | <span style="color:red">**[INSERT R², ADJ R², AND f² VALUES]**</span> |

<span style="color:red">**[DELETE THIS LINE ONCE THE TABLE ABOVE IS FILLED:]**</span> *Until these diagnostics are populated from `02_pls_sem_analysis.ipynb`, treat the path coefficients as preliminary.*

---

### 4. Why Is Social Influence Weak? (Phase 2: Qualitative Follow-Up)
Quantitative models show *how strong* a relationship is, not *why* it happens. Three competing hypotheses identified in the thesis are currently being tested:
1. **Measurement gap:** Online social influence may operate through product reviews, creators, and visible social proof rather than direct family/friend pressure.
2. **Individualized decision-making:** Users may treat social media shopping as a private, impulse-driven activity rather than a socially negotiated one.
3. **Affective vs. deliberate pathways:** Social cues may trigger immediate urges rather than reasoned, planned behaviour (Solihin et al., 2026).

* **Method:** 5–7 Malaysian social media and digital marketing experts (2+ years' industry experience), 30–45 minute semi-structured online interviews, reflexive thematic analysis in `QualCoder`.
* **Integration Output:** A joint display matrix merging Phase 1 quantitative paths with Phase 2 qualitative themes (confirmation, expansion, or discordance).

| Hypothesis | Quantitative Result | Expert Theme | Integration Outcome |
| :--- | :--- | :--- | :--- |
| H1 `ATTD` $\rightarrow$ `PB` | $\beta =$ <span style="color:red">**0.528**</span> | <span style="color:red">**[INSERT THEME SUMMARY AFTER INTERVIEWS]**</span> | <span style="color:red">**[Confirmation / Expansion / Discordance]**</span> |
| H2 `SN` $\rightarrow$ `PB` | $\beta =$ <span style="color:red">**0.138, n.s.**</span> | <span style="color:red">**[INSERT THEME SUMMARY AFTER INTERVIEWS]**</span> | <span style="color:red">**[Confirmation / Expansion / Discordance]**</span> |
| H3 `PBC` $\rightarrow$ `PB` | $\beta =$ <span style="color:red">**0.288**</span> | <span style="color:red">**[INSERT THEME SUMMARY AFTER INTERVIEWS]**</span> | <span style="color:red">**[Confirmation / Expansion / Discordance]**</span> |

---

## Repository Structure & Tech Stack

**Tools:** Python (`pandas`, `numpy`, `scipy`, `statsmodels` for screening & power analysis · `pingouin` for reliability · `plspm` for structural equation modelling) · `QualCoder` (thematic coding)

```text
├── assets/                              # High-res charts rendered in this README
│   ├── research_model.png               # <--- ENSURE THIS FILE EXISTS
│   └── path_coefficients.png            # <--- ENSURE THIS FILE EXISTS
├── data/
│   └── README_data_source.md            # Citation, CC BY 4.0 licence, retrieval steps
├── notebooks/
│   ├── 01_data_screening_power.ipynb    # Range checks, SM_Usage filtering (219 → 205), sensitivity power
│   └── 02_pls_sem_analysis.ipynb        # Reliability, HTMT, VIF, paths, bootstrapping
├── qualitative/
│   └── interview_protocol_guide.md      # 8-section semi-structured interview guide
└── README.md
```

---

## Assumptions, Limitations & Technical Appendix
* **Out of Scope:** Estimating revenue/ROAS, establishing strict causal inference, or generalizing across all Malaysian demographics.
* **Key Methodological Caveats:**
  * **Cross-sectional, self-reported data (2022):** Demonstrates correlation rather than causality; exact data collection dates are undocumented in the source dataset.
  * **Non-probability sample (81.5% Chinese):** Findings reflect the surveyed cohort and should not be extrapolated nationally without weighting.
  * **Secondary instrument constraints:** Questionnaire items (`ATTD`, `PBC`, `PB`) extend beyond strict textbook Theory of Planned Behaviour (TPB) definitions; interpretations are anchored strictly to what the items measure.
  * **Self-reported outcome:** `PB` blends purchase willingness, likelihood, and past behaviour rather than verified transaction logs.
  * **Statistical sensitivity:** Minimum detectable effect size at 80% power ($\alpha = .05$) is $f^2 = 0.0553$; smaller true effects (such as `SN`) may go undetected.
  * **Unmeasured confounders:** Perceived risk, price sensitivity, and creator credibility were not captured in the dataset.
  * **Qualitative panel size:** Expert interviews ($N = 5\text{–}7$) provide explanatory depth rather than statistical generalization.

<details>
<summary><b>Click to expand: The 16 questionnaire items (verbatim, Zhou et al., 2022)</b></summary>

| Construct | Code | Item |
| :-- | :-- | :-- |
| Purchase Behaviour | PB1 | I am willing to buy a product promoted on social media. |
| | PB2 | There is a high probability that I would purchase a product because of the impact of social media. |
| | PB3 | I am easily influenced by advertisements on social media and further purchase behaviour. |
| | PB4 | I had the experience of buying a product due to the influence of social media. |
| Attitude | ATTD1 | Advertisements on social media can help me to be aware of the existence of products. |
| | ATTD2 | Advertisements on social media more easily attract my attention when compared to other advertising channels. |
| | ATTD3 | Prominent keywords such as promotion and discount on social media will attract my attention to seek more product information. |
| | ATTD4 | I ever purchase a product that I have become aware of through social media. |
| Social Norms | SN1 | My family influence my purchasing decision towards social media marketing. |
| | SN2 | People around me think that I should purchase products through social media. |
| | SN3 | I feel good if many people purchased products through social media. |
| | SN4 | My friends encourage me to purchase products through social media. |
| Perceived Behavioural Control | PBC1 | Frequency product advertisement on social media led me to buy. |
| | PBC2 | I will choose social media as a reference channel for purchasing in the future. |
| | PBC3 | I will recommend my friend choose social media as a reference channel for making purchase intention in the future. |
| | PBC4 | I will recommend family choose social media as a reference channel for making purchase intention in the future. |

</details>

**Ethics:** Secondary data used under CC BY 4.0 with full attribution. Phase 2 interviews follow written informed consent, participant anonymization (`E1–E7`), encrypted storage, and member checking.

**Data Citation:** Zhou, Y., Loi, A. M.-W., Tan, G. W.-H., Lo, P.-S., & Lim, W. (2022). The survey dataset of The Influence of theory of planned behaviour on purchase behaviour on social media. *Data in Brief, 42*, 108239. https://doi.org/10.1016/j.dib.2022.108239 · Mendeley Data, V2, https://doi.org/10.17632/nzy5528nst.2

**Contact:** sayed.shahin@students.uiii.ac.id · <span style="color:red">**[ADD YOUR LINKEDIN PROFILE URL HERE]**</span>