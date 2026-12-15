# Social Media Purchase Drivers: What Actually Converts Malaysian Users?

![Status](https://img.shields.io/badge/Status-Proposal%20Completed%20%7C%20Phase%202%20In%20Progress-blue)
![Results](https://img.shields.io/badge/Phase%201%20Results-Preliminary-yellow)
![Design](https://img.shields.io/badge/Design-Explanatory%20Sequential%20(QUAN%20%E2%86%92%20qual)-orange)
![Stack](https://img.shields.io/badge/Stack-Python%20%7C%20PLS--SEM%20%7C%20QualCoder-lightgrey)

> **In 10 seconds:** I analysed survey data from **205 Malaysian social media users**. How people respond to social media ads has the **strongest link to buying (β = 0.528)**, channel preference and referral is second (**β = 0.288**), and family/friend influence is **not significant at 5% (β = 0.138, p = .064)**. Expert interviews are now underway to explain *why*.

**Author:** Sayed Ali Shahin · M.A. Economics, Universitas Islam Internasional Indonesia (UIII) · Depok, 2026

<!--
AUTHOR CHECK (delete before publishing):
The beta and p-values (0.528 / 0.138 / 0.288; p = .064) are the same values your thesis cites for
Zhou et al. (2022) in Tables 2.2 and 2.3 and Section 1.3. Confirm they come from YOUR plspm run
before publishing. If not, replace them with your own estimates.
-->

---

## Business Context & Decision
Brands use content, influencers, live streams and reviews to sell on social media. But exposure alone doesn't explain why some people buy and others don't, and published evidence on whether family and friend influence matters online is mixed.

* **Core Decision:** Where should marketing effort concentrate: on how people respond to ads, on making social media a reliable place to buy, or on social influence? And can you count on social influence at all?
* **Northstar Metrics:** Analysis sample (`N = 205`), Attitude → Purchasing (`β = 0.528`), Perceived Control → Purchasing (`β = 0.288`), Social Norms → Purchasing (`β = 0.138`, `p = .064`).

---

## Executive Summary & Recommendations

| Order | Action | Target Scope | Basis & Next Step |
| :--- | :--- | :--- | :--- |
| **1** | **Concentrate on the efficacy and standard of advertising** | Ad awareness, attention, and promotion-driven information seeking (`ATTD`) | Strongest link to buying: `β = 0.528`, `p < .001`. *Caveat:* these items measure ad response, not attitude toward buying itself. HTMT check pending. |
| **2** | **Make social media an easy and reliable purchasing route** | Channel preference and willingness to recommend it (`PBC`) | Second strongest: `β = 0.288`, `p < .001`. *Caveat:* items measure channel preference and referral, not ease of purchase directly. Phase 2 experts will weigh in. |
| **3** | **Don't assume a direct social-influence effect** | Family and friend influence (`SN`) | Not supported at 5%: `β = 0.138`, `p = .064`. Phase 2 interviews will explain why. |

*Provisional: final recommendations will be written after the expert interviews.*

---

## Deep-Dive Findings & Visual Evidence

### 1. The Data
* **Source:** Zhou et al. (2022), open on Mendeley Data under CC BY 4.0, no personal identifiers.
* **Sample:** 219 responses → excluded 14 non-social-media users → **205 analysed**. 16 five-point Likert items, 4 per construct. No missing values, all answers within 1-5.
* **Who they are:** Malaysian social media users aged 17+, recruited by convenience and snowball sampling. **81.5% Chinese, 10.2% Malay, 7.8% Indian.**

<p align="center">
  <img src="assets/research_model.png" width="700" alt="Research model: Attitude, Social Norms and Perceived Behavioural Control predicting Purchasing Behaviour" />
</p>

---

### 2. What Drives Purchasing? (Phase 1: PLS-SEM)
Reflective PLS-SEM in Python (`plspm`), 5,000 bootstrap resamples, 95% confidence level.

| Hypothesis | What it tests | Standardised β | p-value | Result |
| :--- | :--- | :---: | :---: | :--- |
| **H1** | Response to ads (`ATTD`) → Purchasing (`PB`) | **0.528** | < .001 | Supported |
| **H2** | Social influence (`SN`) → Purchasing (`PB`) | **0.138** | .064 | Not supported at 5% |
| **H3** | Channel preference & referral (`PBC`) → Purchasing (`PB`) | **0.288** | < .001 | Supported |

* **Ad response leads.** Its coefficient is about **1.8×** that of channel preference and referral (0.528 / 0.288).
* **Channel preference and referral is a solid second.** People who plan to keep using social media as a purchase reference and recommend it also report higher purchasing.
* **Social influence stalls.** Positive but borderline. Treated as "not supported" under the 5% rule, not as "no effect".

<p align="center">
  <img src="assets/path_coefficients.png" width="700" alt="Standardised path coefficients with bootstrapped 95% confidence intervals" />
</p>

---

### 3. Can We Trust the Numbers? (Measurement Check)
Two items sit very close together: `ATTD4` ("I ever purchase a product that I have become aware of through social media") and `PB4` ("I had the experience of buying a product due to the influence of social media"). Whether that overlap affects the results is what the checks below test.

| Check | Criterion | Result |
| :--- | :--- | :--- |
| Cronbach's α | Reported per construct | **> 0.91 for all constructs** |
| Outer loadings | Preferably ≥ 0.70 | _pending_ |
| Discriminant validity (HTMT) | < 0.90 (ideally < 0.85) | _pending_ |
| Inner VIF | < 3.3 ideal, < 5.0 acceptable | _pending_ |
| Common method bias | Harman's test + full-collinearity VIF | _pending_ |
| R², adjusted R², f² | Reported | _pending_ |

Until these are in, treat the coefficients as **preliminary**.

---

### 4. Why Is Social Influence Weak? (Phase 2: In Progress)
A survey shows *how strong* a link is, not *why*. Possible explanations named in the thesis, **not yet tested**:
1. Social influence may come from reviews, celebrity recommendations and others' visible purchases, which some items may not capture.
2. People may see social media purchases as individual decisions.
3. Social pressure may work through immediate urges rather than careful thought (Solihin et al., 2026).

* **Method:** 5-7 Malaysian social media and digital marketing experts (2+ years' experience), 30-45 minute semi-structured online interviews, reflexive thematic analysis in `QualCoder`.
* **Output:** a joint display table comparing each hypothesis with the interview themes (confirmation, expansion or discordance).

| Hypothesis | Quantitative result | Expert theme | Agreement |
| :--- | :--- | :--- | :--- |
| H1 `ATTD` → `PB` | β = 0.528 | _pending_ | _pending_ |
| H2 `SN` → `PB` | β = 0.138, n.s. | _pending_ | _pending_ |
| H3 `PBC` → `PB` | β = 0.288 | _pending_ | _pending_ |

---

## Assumptions, Limitations & Technical Appendix
* **Not this study's job:** estimating sales or return on spend, proving cause and effect, or describing all Malaysian consumers.
* **Key Caveats:**
  * **Cross-sectional, self-reported, published 2022.** Shows association, not causation. Exact collection dates aren't documented.
  * **Non-probability sample (81.5% Chinese).** Results are limited to this sample.
  * **Secondary data.** The questionnaire couldn't be changed. `ATTD`, `PBC` and `PB` items stretch beyond textbook TPB definitions, so I read results by what the items actually ask.
  * **Outcome isn't verified purchasing.** `PB` mixes willingness, likelihood and past purchase.
  * **Sensitivity limit.** Minimum detectable effect is `f² = 0.0553`; smaller effects may go unnoticed.
  * **Out of scope:** perceived risk, price sensitivity, influencer credibility and trust.
  * **Small expert panel.** Gives depth, not statistical generalisation.
* **Analytical Scope:** Screening, power analysis and PLS-SEM are documented in `notebooks/`. Interview protocol is in `qualitative/`.

<details>
<summary><b>The 16 questionnaire items (verbatim, Zhou et al., 2022)</b></summary>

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

<details>
<summary><b>Tech stack & repository structure</b></summary>

**Tools:** Python in Google Colab: `pandas`, `numpy`, `scipy`, `statsmodels` (screening, power) · `pingouin` (Cronbach's α) · `plspm` (PLS-SEM) · `QualCoder` (thematic coding)

```text
├── assets/                              # Charts used in this README
├── data/
│   └── README_data_source.md            # Citation, CC BY 4.0 licence, retrieval steps
├── notebooks/
│   ├── 01_data_screening_power.ipynb    # Range checks, SM_Usage filtering (219 → 205), sensitivity power
│   └── 02_pls_sem_analysis.ipynb        # Reliability, HTMT, VIF, paths, bootstrapping
├── qualitative/
│   └── interview_protocol_guide.md      # 8-section semi-structured interview guide
└── README.md
```
</details>

**Ethics:** Secondary data used under CC BY 4.0 with the source cited. Interviews use written informed consent, coded participants (`E1-E7`), password-protected storage and member checking.

**Data citation:** Zhou, Y., Loi, A. M.-W., Tan, G. W.-H., Lo, P.-S., & Lim, W. (2022). The survey dataset of The Influence of theory of planned behaviour on purchase behaviour on social media. *Data in Brief, 42*, 108239. https://doi.org/10.1016/j.dib.2022.108239 · Mendeley Data, V2, https://doi.org/10.17632/nzy5528nst.2

**Contact:** sayed.shahin@students.uiii.ac.id
