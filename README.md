# Which Social Media Marketing Levers Are Linked to Purchases? A Decision Guide Based on Malaysian Social Media Users

*Thesis project: Factors Influencing Purchasing Behaviour in Social Media Marketing: Evidence from Malaysian Social Media Users*

![Status](https://img.shields.io/badge/Status-Proposal%20Completed%20%7C%20Phase%202%20In%20Progress-blue)
![Results](https://img.shields.io/badge/Phase%201%20Results-Preliminary-yellow)
![Design](https://img.shields.io/badge/Design-Explanatory%20Sequential%20(QUAN%20%E2%86%92%20qual)-orange)
![Stack](https://img.shields.io/badge/Stack-Python%20%7C%20PLS--SEM%20%7C%20QualCoder-lightgrey)
![Data](https://img.shields.io/badge/Data-CC%20BY%204.0-green)

**Author:** Sayed Ali Shahin · M.A. Economics, Faculty of Economics and Business, Universitas Islam Internasional Indonesia (UIII) · Depok, 2026

<!--
AUTHOR CHECK (delete before publishing):
The beta and p-values below (0.528 / 0.138 / 0.288; p = .064) are the same values your thesis cites for
Zhou et al. (2022) in Tables 2.2 and 2.3 and Section 1.3. Before publishing, confirm they come from YOUR
plspm run. If they do not, replace them with your own estimates.
-->

---

## At a Glance

| | |
| :-- | :-- |
| **Who this is for** | Business owners and marketing decision-makers who sell, or plan to sell, through social media |
| **The decision question** | Which parts of social media marketing are most strongly linked to customers buying, and where should effort concentrate? |
| **Answer so far (preliminary)** | How people respond to social media advertising has the strongest link to purchasing, a preference for social media as a buying channel (and willingness to recommend it) is second, and family and friend influence shows no significant direct link at the 5% level |
| **Use it for** | Directional guidance on where to concentrate marketing effort, within the limits below |
| **Do not use it for** | Estimating sales or return on spend, proving cause and effect, or assuming it describes all Malaysian consumers |
| **Still to come** | Measurement checks (Phase 1 diagnostics) and interviews with 5-7 Malaysian practitioners to explain *why* the results look this way (Phase 2) |

**Navigation:** [Business Scenario](#1-business-scenario-the-decision-at-stake) · [Executive Summary](#2-executive-summary-the-decision-summary) · [Data Overview](#3-data-overview-what-the-evidence-is-based-on) · [Insights Deep Dive](#4-insights-deep-dive) · [Recommendations](#5-recommendations-decision-guide) · [Project Limitations](#6-project-limitations-where-not-to-over-read) · [Appendix](#appendix-reproducibility-ethics--citation)

---

## 1. Business Scenario: The Decision at Stake

**Context.** Social media is used for business, not only communication. Consumers discover products, evaluate them, read user feedback and buy within the same platform, while brands use content, influencers, live streams and online reviews for marketing, engagement and credibility.

**The business problem.** The key question for a business is *why some customers buy and others do not*, not just how many people read a marketing message. Exposure to digital marketing alone does not explain why some consumers complete a purchase. Understanding social media purchase behaviour helps firms plan their marketing and use their resources better.

**The puzzle.** Published evidence on whether **social influence** (family, friends, others' purchases) drives buying online is inconsistent:

| Finding | Studies cited in the thesis |
| :-- | :-- |
| Social norms **were** influential | Live-stream purchase intention among Malaysian consumers (Hasim et al., 2023); TikTok Shop affiliate context (Zahra et al., 2026) |
| Social norms were **weak or non-significant** | Green-food purchase intention in Malaysia (Sharan et al., 2026); green-food purchasing in Turkey (Armutcu et al., 2023) |

The dataset analysed here shows the same inconsistency. A survey can show the presence and strength of a relationship, but not the reason behind it.

**The decisions this project informs** (each maps to a research question):

| # | Decision a business owner faces | What this project examines | Research question |
| :-: | :-- | :-- | :-: |
| 1 | Should marketing effort concentrate on how customers respond to our advertising? | Link between attitude toward social media marketing and purchasing behaviour | RQ1 |
| 2 | Should we count on family and friend influence to drive sales? | Link between social norms and purchasing behaviour | RQ2 |
| 3 | Should we invest in social media as a reliable purchasing route that customers keep using and recommend? | Link between perceived behavioural control and purchasing behaviour | RQ3 |
| 4 | How do practitioners explain the relative influence of these factors, especially social influence? | Expert interviews (Phase 2) | RQ4 |

**The framework in business terms.** The study uses a TPB-informed model (Ajzen, 1991). The labels below are defined by what the original questionnaire items measure (Zhou et al., 2022), which differs in places from textbook TPB definitions.

| Construct | In plain language | What the survey items measure |
| :-- | :-- | :-- |
| Attitude (`ATTD`) | **Response to social media advertising** | Product awareness, advertising attention, interest in promotional information, and previous purchasing experience |
| Social Norms (`SN`) | **Social influence** | Family influence, perceived expectations, social proof, and peer encouragement |
| Perceived Behavioural Control (`PBC`) | **Channel preference and referral** | Advertising influence, willingness to use social media as a reference channel for future purchases, and willingness to recommend it to others |
| Purchasing Behaviour (`PB`), the outcome | **Purchasing responses** | Purchase willingness, perceived purchase likelihood, tendency toward social media advertising, and previous purchasing experience |

---

## 2. Executive Summary: The Decision Summary

**Preliminary Phase 1 result (PLS-SEM, N = 205).** *How to read the table: the standardised β shows how strongly each factor is linked to purchasing behaviour (larger = stronger link in this model). A p-value below .05 means the link is statistically significant at the 5% level.*

| Decision area | Path | Standardised β | p-value | Result | Evidence status |
| :-- | :-- | :-: | :-: | :-- | :-- |
| Response to social media advertising | `ATTD` → `PB` | **0.528** | < .001 | Supported (H1) | Significant; preliminary, pending measurement checks |
| Channel preference and referral | `PBC` → `PB` | **0.288** | < .001 | Supported (H3) | Significant; preliminary, pending measurement checks |
| Social influence | `SN` → `PB` | **0.138** | .064 | Not supported at 5% (H2) | Borderline; explanation pending Phase 2 |

![Path coefficients](assets/path_coefficients.png)
<!-- Chart of the three standardised paths with bootstrapped 95% confidence intervals, from notebook 02 -->

**What we know**
- **Response to advertising has the largest coefficient** (0.528), about 1.8 times that of channel preference and referral (0.528 / 0.288).
- **Channel preference and referral is a significant second** (0.288).
- **Social influence is positive but not significant at 5%** (0.138, p = .064).

**What we do not know yet**
- Whether measurement overlap between constructs affects these numbers (HTMT, outer loadings and VIF are still to be reported).
- **Why** social influence shows a weak direct effect. That is the job of the expert interviews.

**Practical implication stated in the thesis.** If attitude and perceived control outweigh social norms, businesses could concentrate more on the efficacy and standard of their advertising and on making social media an easy and reliable purchasing route. Expert interviews will show how this applies in the Malaysian social media sector.

**Read with care.** The data are a cross-sectional 2022 survey, a non-probability sample that is 81.5% Chinese, and self-reported. The results are limited to this sample and do not generalise to all Malaysian social media users ([details](#6-project-limitations-where-not-to-over-read)). The ranking applies to this model and sample, not as a universal ranking of the three factors.

---

## 3. Data Overview: What the Evidence Is Based On

| Item | Detail |
| :-- | :-- |
| **Source** | Zhou et al. (2022), *Data in Brief*; Mendeley Data V2; licence CC BY 4.0; no personally identifiable information |
| **Accessed** | September 2026 from data.mendeley.com |
| **Original collection** | Self-administered online survey (Google Forms), shared via WeChat, voluntary, no incentives; non-probability convenience sampling plus snowball sampling; Malaysian respondents aged 17+ with at least one social media account. The survey went to 340 people and 219 responded. |
| **Dataset** | 219 records, 27 variables, 16 five-point Likert items (4 per construct) |
| **Quality checks** | No missing values; all Likert responses within 1-5; all records unique |
| **Screening** | Excluded 14 respondents who do not use social media (`SM_Usage`, questionnaire item QA6) |
| **Analysis sample** | **N = 205** |
| **Sample composition** | 81.5% Chinese · 10.2% Malay · 7.8% Indian |
| **Timing** | Published 2022; the dataset documentation does not give exact collection dates |

### Does this sample look like your customers?
This is the first thing to check before acting on the results. The evidence comes from Malaysian social media users aged 17+, recruited by convenience and snowball sampling, and 81.5% of them are Chinese. The study makes no claim beyond this sample.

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

### How the evidence was produced (summary)
Zhou et al. (2022) analysed the data with multiple linear regression on averaged construct scores and assessed construct quality only with Cronbach's alpha. This project re-analyses the same dataset with **reflective (Mode A) PLS-SEM** in Python (`plspm`), which checks the quality of the measurements before testing the links between factors. Full technical steps are in the notebooks.

```text
Screen (219 → 205) → Sensitivity power → Measurement model → Structural model → Bootstrap (5,000)
                     f² = 0.0553          loadings, α,        ATTD, SN, PBC → PB   95% CIs, p-values
                                          HTMT, VIF, CMB
```

- **Sensitivity power:** with N = 205, 3 predictors, α = .05 and power = .80, the minimum detectable effect is **f² = 0.0553**. Effects smaller than this may go unnoticed.
- **Decision rule:** a hypothesis is supported when the path is positive and significant at 5% (two-tailed) with a bootstrapped 95% CI excluding zero. Positive but non-significant paths are reported as not supported.

### Measurement-quality scorecard (how much to trust the numbers)
_Fill the pending cells from `notebooks/02_pls_sem_analysis.ipynb`. The criteria are the guidelines set in the thesis analysis plan._

| Check | Criterion (thesis plan) | Result |
| :-- | :-- | :-- |
| Internal consistency (Cronbach's α) | Reported for each construct | **> 0.91 for all constructs** |
| Indicator reliability (outer loadings) | Preferably ≥ 0.70 | _pending_ |
| Discriminant validity (HTMT) | < 0.90 (ideally < 0.85); Fornell-Larcker as fallback | _pending_ |
| Collinearity (inner VIF) | < 3.3 ideal, < 5.0 acceptable | _pending_ |
| Common method bias | Harman's single-factor test and full-collinearity VIF | _pending_ |
| Explanatory power | R², adjusted R², f² | _pending_ |

---

## 4. Insights Deep Dive

Each insight gives the finding, what it means for a decision, and what it does *not* tell you.

### Insight 1: Response to social media advertising has the strongest link with purchasing behaviour
**β = 0.528, p < .001 (H1 supported).**

- Among the three factors, `ATTD` has the largest standardised coefficient.
- The `ATTD` items mainly cover **product awareness, attention to advertisements, and seeking product information after seeing promotion keywords**, plus one item on a past purchase. The thesis therefore interprets this scale as **advertising-related responses**, not a direct measure of attitude toward purchasing itself.

**Decision it informs:** whether to concentrate on the efficacy and standard of your advertising. In this sample, how strongly people respond to social media advertising tracks their reported purchasing behaviour more closely than the other two factors do.

**What it does not tell you:** which specific ad formats, creative choices or promotions work, or how much sales would change. None of these were measured.

### Insight 2: Channel preference and referral is a significant second
**β = 0.288, p < .001 (H3 supported).**

- The `PBC` items cover **advertising influence on buying, intention to use social media as a reference channel for future purchases, and intention to recommend it to friends and family**.
- The thesis notes that these items focus on advertising impact, future channel preference and referral intentions, **not on perceived ability or control over purchasing**.

**Decision it informs:** whether social media should be treated as a lasting purchasing route. People who plan to keep using social media as a purchase reference channel and to recommend it also report higher purchasing behaviour.

**What it does not tell you:** whether purchases are easy or hard, or whether customers trust the channel. Neither was measured. Whether this link reflects "ease of buying" is a question for the expert interviews.

### Insight 3: Social influence shows no significant direct effect at the 5% level
**β = 0.138, p = .064 (H2 not supported at 5%).**

- The coefficient is positive but borderline, and the thesis decision rule classes positive non-significant paths as "not supported".
- The sample's sensitivity limit is f² = 0.0553, so smaller effects may go unnoticed.
- The `SN` items are about family influence, others' expectations, feeling good when many people buy, and friends' encouragement.

**Decision it informs:** whether to count on family and friend influence as a direct driver of sales. In this dataset, it does not show a reliable direct link as measured by these four items.

**What it does not tell you:** that social influence is irrelevant, or why it is weak here. The survey cannot say, which motivates Phase 2.

### Insight 4: Measurement overlap must be checked before the headline numbers are trusted
- `ATTD4` ("I ever purchase a product that I have become aware of through social media") and `PB4` ("I had the experience of buying a product due to the influence of social media") are conceptually very close.
- `ATTD`, `PBC` and `PB` items each include elements beyond their textbook TPB definitions (see the framework table in Section 1).
- **HTMT, outer loadings and VIF are the planned checks** for whether this overlap affects the structural estimates.

**Decision it informs:** how firmly to act on Insights 1 and 2. Until the scorecard above is complete, treat the coefficients as preliminary.

### Insight 5 (Phase 2, in progress): Why social influence shows a weak direct effect
The thesis proposes expert interviews to interpret this finding. The possible explanations it names are:

| Possible explanation | Where it comes from in the thesis |
| :-- | :-- |
| Social influence may come from reviews, celebrity recommendations and others' visible purchases, which some survey items may not capture | Research gap (Section 1.3) |
| Consumers may regard social media purchases as individual decisions | Research gap (Section 1.3) |
| Social pressure may operate through immediate urges rather than careful consideration before purchase | Literature review (Section 2.5), citing Solihin et al. (2026) |

These are possibilities to explore, **not tested conclusions**.

**Phase 2 design:** 5-7 purposively sampled experts with at least 2 years of experience in social media marketing, digital marketing, social commerce or consumer behaviour in Malaysia; online semi-structured interviews of about 30-45 minutes in English; reflexive thematic analysis (Braun & Clarke, 2006) with hybrid deductive-inductive coding in QualCoder.

**Joint display (to be completed):**

| Hypothesis | Quantitative result (preliminary) | Qualitative theme | Type of agreement (confirmation / expansion / discordance) |
| :-- | :-- | :-- | :-- |
| H1 `ATTD` → `PB` | β = 0.528, supported | _pending_ | _pending_ |
| H2 `SN` → `PB` | β = 0.138, not supported at 5% | _pending_ | _pending_ |
| H3 `PBC` → `PB` | β = 0.288, supported | _pending_ | _pending_ |

---

## 5. Recommendations: Decision Guide

> **Provisional.** The thesis states that expert perspectives will guide how these findings apply to the Malaysian social media sector. Final recommendations will be written after Phase 2.

### What the evidence supports

| Decision | Direction the evidence points | Basis in this study | Caveat | What would firm it up |
| :-- | :-- | :-- | :-- | :-- |
| Where to concentrate marketing effort | **Concentrate on the efficacy and standard of advertising** | `ATTD` has the largest coefficient (β = 0.528); the thesis names this as a practical implication if attitude and perceived control exceed social norms | `ATTD` items measure ad awareness, attention and information-seeking, not attitude toward purchasing | HTMT result; Phase 2 expert view |
| Whether social media should be a lasting purchasing route | **Make social media an easy and reliable purchasing route** | `PBC` is significant (β = 0.288); the thesis names this as a practical implication under the same condition | `PBC` items measure channel preference and referral intentions, not ease of purchase directly | Phase 2: experts will be asked about this |
| Whether to count on family and friend influence | **Do not assume a direct social-influence effect in this sample** | `SN` is not significant at 5% (β = 0.138, p = .064) | Borderline result in a sample that is not representative | Phase 2 explanations |
| How to apply this in the Malaysian sector | **Wait for the expert interpretation** | Phase 2 interviews (RQ4) | Pending | Completed interviews and joint display |

### What this project cannot support

| Decision a business owner might want to make | Why this study cannot support it |
| :-- | :-- |
| "How much will sales rise if we change X?" | The study reports standardised associations, not sales or return-on-spend estimates |
| "Doing X will cause more purchases" | Cross-sectional, self-reported data show correlation, not causality |
| "This applies to all Malaysian consumers" | Non-probability sample, 81.5% Chinese; results limited to this sample |
| "Customers' real purchases are driven by X" | The outcome mixes willingness, likelihood and past purchase; it is not a clean measure of actual purchasing |
| Decisions about price, perceived risk, influencer credibility or trust | These variables are outside the model |
| "Which specific ad format or platform is best" | Platforms and formats were not compared |

### Checklist before acting on these results
1. **Do your customers resemble the sample?** (Malaysian social media users aged 17+, 81.5% Chinese)
2. **Is the measurement scorecard complete?** (Section 3: loadings, HTMT, VIF, common method bias)
3. **Have the Phase 2 expert findings been added?** (Section 4, Insight 5)
4. **Are you treating the results as associations, not proven causes?**

---

## 6. Project Limitations: Where Not to Over-Read

| Limitation | Risk to a decision | How the study handles it |
| :-- | :-- | :-- |
| **Cross-sectional, self-reported data** | Shows correlations, not causality; social media platforms and shopping behaviour change rapidly | Hypotheses are phrased as associations |
| **Data are from 2022** | May not represent current social media use; exact collection dates are not documented | Stated as a limitation |
| **Non-probability sample (convenience + snowball); 81.5% Chinese, 10.2% Malay, 7.8% Indian** | Not representative of Malaysia; results are limited to this sample | No generalisation to all Malaysian social media users is claimed |
| **Secondary data** | The questionnaire and sampling could not be modified | The original instrument is used unchanged and interpreted by what its items actually ask |
| **Construct overlap and definition gaps** (`ATTD4` vs `PB4`; `ATTD`, `PBC`, `PB` items extend beyond textbook TPB meanings) | May affect how links between constructs are interpreted | HTMT, outer loadings and VIF are checked; items are interpreted by content; experts will comment |
| **Outcome is not a clean measure of actual purchasing** | `PB` includes willingness, likelihood and past purchase | Described as purchasing responses |
| **Statistical sensitivity** | Minimum detectable f² = 0.0553; smaller effects may be missed | Non-significant results are reported honestly as "not supported" |
| **Common method bias** | All variables come from one self-reported survey | Harman's single-factor test and full-collinearity VIF are planned (reported in Chapter 4) |
| **Limited scope of variables** | Perceived risk, price sensitivity, influencer credibility and trust are not modelled | Stated as outside the study's scope |
| **Small expert panel (5-7)** | Interviews give explanation and depth, not statistical generalisation | Member checking, audit trail of coding decisions, and supervisor review of sample transcripts |

---

## Appendix: Reproducibility, Ethics & Citation

**Planned repository structure**
```text
├── assets/                              # Charts used in this README
├── data/
│   └── README_data_source.md            # Citation, CC BY 4.0 licence, Mendeley Data retrieval steps
├── notebooks/
│   ├── 01_data_screening_power.ipynb    # Range checks, SM_Usage filtering (219 → 205), sensitivity power
│   └── 02_pls_sem_analysis.ipynb        # Reliability, HTMT, VIF, structural paths, bootstrapping
├── qualitative/
│   └── interview_protocol_guide.md      # 8-section semi-structured interview guide
└── README.md
```

**Tools:** Python in Google Colab: `pandas`, `numpy`, `scipy`, `statsmodels` (screening, descriptives, power) · `pingouin` (Cronbach's α) · `plspm` (PLS-SEM) · `QualCoder` (reflexive thematic coding and audit trail)

**Data governance and ethics:** Secondary data are used under CC BY 4.0, with the source cited and for a purpose consistent with the original study. The dataset has no names or contact details. Interviews use written informed consent, permission for audio recording, coded participant identifiers (`E1-E7`), removal of identifying details, password-protected storage, and member checking.

**Data citation:** Zhou, Y., Loi, A. M.-W., Tan, G. W.-H., Lo, P.-S., & Lim, W. (2022). The survey dataset of The Influence of theory of planned behaviour on purchase behaviour on social media. *Data in Brief, 42*, 108239. https://doi.org/10.1016/j.dib.2022.108239 · Dataset: Mendeley Data, V2, https://doi.org/10.17632/nzy5528nst.2

**Project citation:** Shahin, S. A. (2026). *Factors influencing purchasing behaviour in social media marketing: Evidence from Malaysian social media users* [Thesis proposal]. Universitas Islam Internasional Indonesia.

**Contact:** sayed.shahin@students.uiii.ac.id
