
# Factors Influencing Purchasing Behaviour in Social Media Marketing: Evidence from Malaysian Social Media Users

![Status](https://img.shields.io/badge/Status-Proposal%20Completed%20%7C%20Phase%202%20In%20Progress-blue)
![Program](https://img.shields.io/badge/Program-MA%20in%20Economics%20(UIII)-darkgreen)
![Methodology](https://img.shields.io/badge/Design-Explanatory%20Sequential%20(QUAN%20%E2%86%92%20qual)-orange)
![Tools](https://img.shields.io/badge/Stack-Python%20%7C%20PLS--SEM%20%7C%20QualCoder-lightgrey)

**Author:** Sayed Ali Shahin  
**Degree Program:** Master of Arts (M.A.) in Economics, Faculty of Economics and Business — Universitas Islam Internasional Indonesia (UIII)  
**Location:** Depok, West Java, Indonesia (2026)  

---

## 1. Executive Summary & Business Problem

Brands invest heavily in social media ads, live streams, and creator campaigns, yet views and engagement do not consistently translate into actual purchases. Grounded in Ajzen's **Theory of Planned Behaviour (TPB)**, this study examines how **Attitude (`ATTD`)**, **Social Norms (`SN`)**, and **Perceived Behavioural Control (`PBC`)** drive consumer **Purchasing Behaviour (`PB`)** among Malaysian social media users.

Specifically, this research investigates an empirical puzzle in digital commerce: **why Social Norms frequently show weak or statistically non-significant direct effects in survey models** despite the visibility of peer reviews, viral trends, and influencer endorsements on social platforms.

---

## 2. Research Design: Explanatory Sequential Mixed-Methods (`QUAN → qual`)

To capture both **statistical magnitude** and **real-world behavioral mechanisms**, the study integrates two sequential phases:

```text
[Phase 1: Quantitative (QUAN)]                  [Phase 2: Qualitative (qual)]                  [Integration]
Secondary Survey Data (N = 205)         --->    Semi-Structured Expert Interviews     --->     Joint Display Table
PLS-SEM Modeling in Python (plspm)              (5–7 Practitioners, QualCoder)                 Meta-Inferences & Strategy
```

### Phase 1: Quantitative Modeling (PLS-SEM in Python)
* **Data Source:** Openly published survey dataset of Malaysian social media users (Zhou et al., 2022; Mendeley Data, CC BY 4.0).
* **Data Screening & Quality Control:** Validated 219 raw records across 27 variables and 16 five-point Likert items for completeness and valid scale ranges (`1–5`). Excluded 14 non-social-media users (`SM_Usage`), yielding **`N = 205` analysis-ready respondents**.
* **Statistical Power Verification:** A G*Power-equivalent sensitivity analysis ($\alpha = 0.05$, $\text{power} = 0.80$, $3$ predictors) confirms a minimum detectable effect size of **$f^2 = 0.0553$**, ensuring sensitivity to small-to-medium structural effects.
* **Estimation & Diagnostics:** Mode A reflective Partial Least Squares Structural Equation Modeling (**PLS-SEM**) estimated in Python (`plspm`) with **5,000 bootstrap resamples** (95% confidence level), supplemented by reliability (`pingouin`), discriminant validity (`HTMT < 0.90`), and common method bias / collinearity checks (Harman's single-factor test and full collinearity `VIF`).

### Phase 2: Qualitative Contextualization (In Progress)
* **Sample:** Purposive sample of **5 to 7 Malaysian social media and digital marketing experts** ($\ge 2$ years of industry or academic domain experience).
* **Protocol & Analysis:** 30–45 minute semi-structured interviews analyzed via Braun & Clarke's (2006) six-phase **reflexive thematic analysis** (hybrid deductive-inductive coding) in **QualCoder** to explain why specific TPB pathways succeed or stall in real commercial settings.

---

## 3. Hypotheses & Preliminary Phase 1 Results

| Hypothesis | Structural Path | Standardized $\beta$ | $p$-value | Phase 1 Result | Key Takeaway |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **H1** | Attitude (`ATTD`) $\rightarrow$ Purchasing Behaviour (`PB`) | **0.528** | `< 0.001` | **Supported** | Strongest driver; ad awareness, attention, and promotional info-seeking strongly predict buying. |
| **H2** | Social Norms (`SN`) $\rightarrow$ Purchasing Behaviour (`PB`) | **0.138** | `0.064` | **Not Supported** *(at 5%)* | Weak, borderline direct effect—the core paradox explored in Phase 2 expert interviews. |
| **H3** | Perceived Behavioural Control (`PBC`) $\rightarrow$ Purchasing Behaviour (`PB`) | **0.288** | `< 0.001` | **Supported** | Second strongest driver; seamless purchase journeys and channel trust reinforce conversion. |

---

## 4. Technical Stack & Reproducibility

* **Data Cleaning, Screening & Power Analysis:** `Python` (`pandas`, `numpy`, `scipy`, `statsmodels`)
* **Reliability & Structural Equation Modeling:** `pingouin` (Cronbach's $\alpha$), `plspm` (measurement & structural model estimation, 5,000-sample bootstrapping)
* **Qualitative Coding & Synthesis:** `QualCoder` (reflexive thematic coding and audit trail)

### Planned Repository Structure
```text
├── data/
│   └── README_data_source.md        # Citation, CC BY 4.0 license & Mendeley Data retrieval instructions
├── notebooks/
│   ├── 01_data_screening_power.ipynb    # Range checks, SM_Usage filtering (219 -> 205) & sensitivity power analysis
│   └── 02_pls_sem_analysis.ipynb        # Measurement reliability, HTMT, VIF, structural paths & bootstrapping
├── qualitative/
│   └── interview_protocol_guide.md      # 8-section semi-structured practitioner interview framework
└── README.md
```

---

## 5. Methodological Scope & Data Governance

* **Ethical & License Compliance:** Secondary data is analyzed under Creative Commons Attribution 4.0 (**CC BY 4.0**) with zero personally identifiable information (PII). Phase 2 interviews follow written informed consent, participant anonymization (`E1–E7`), and member-checking validation.
* **Known Limitations:** Cross-sectional 2022 survey design, non-probability sample skewness (`81.5%` Chinese, `10.2%` Malay, `7.8%` Indian respondents), and conceptual overlap between select indicator items (`ATTD4` and `PB4`), which are explicitly tested via HTMT discriminant validity and contextualized through expert interviews.

---

## 6. Citation & Data Attribution

* **Primary Dataset:** Zhou, Y., Loi, A. M.-W., Tan, G. W.-H., Lo, P.-S., & Lim, W. (2022). *The survey dataset of The Influence of theory of planned behaviour on purchase behaviour on social media*. Data in Brief, 42, 108239. Mendeley Data, V2. `doi: 10.17632/nzy5528nst.2`
````[cite: 3]

### How to Use This Right Away
* **Create the GitHub repo today:** Name it `social-media-purchase-behaviour-tpb` (or `malaysia-social-commerce-pls-sem`), paste this `README.md` into the root, and upload your Google Colab PLS-SEM script into `notebooks/`[cite: 3].
* **Update once after your defense:** When you finish the 5–7 expert interviews in early 2027, you only need to change the top status badge to `Completed` and add a short **Phase 2 Expert Themes** table right under Section 3[cite: 3].

Would you like me to draft **LinkedIn Post #1** announcing your thesis proposal milestone and linking to this GitHub repository?









Social Media Purchase Drivers: What Actually Converts Users? (Malaysia Survey Analysis)Business Problem: Brands invest heavily in social media ads, influencer campaigns, and referral pushes, yet struggle to know which lever actually drives purchases—content/ad appeal, ease of buying, or peer/family pressure.Solution & Approach: Analyzed survey data from 205 active Malaysian social media users (screened from 219 raw responses; zero missing values) in Python (pandas, pingouin, plspm, statsmodels). Validated measurement reliability (Cronbach's α > 0.91 across all constructs) and built a Partial Least Squares Structural Equation Model (PLS-SEM) to measure how much each factor drives purchasing behaviour.Key Findings:Ad & Product Appeal (Attitude) is the #1 driver ($\beta = 0.528, p < 0.001$): Clear product awareness, promotions, and attention-grabbing ads have nearly twice the impact of any other factor.Ease & Channel Trust (Perceived Control) is #2 ($\beta = 0.288, p < 0.001$): Users who see social media as a reliable, low-friction channel are significantly more likely to buy and recommend it.Peer & Family Pressure (Social Norms) is weak/insignificant ($\beta = 0.138, p = 0.064$): In this sample, direct peer pressure does not reliably convert users on its own.Business Recommendations:Prioritize creative & offer clarity: Invest budget in high-converting ad creative, clear promotions, and product discovery rather than relying on generic social-proof messaging.Reduce buying friction: Streamline the path from ad click to checkout so users treat the platform as a trusted buying channel.Next Step (In Progress): Conducting 5–7 qualitative interviews with Malaysian digital marketing practitioners to explain why social norms underperform and how brands can bridge that gap.(Note: Because the dataset is cross-sectional and skewed toward Chinese Malaysian respondents at 81.5%, findings guide strategy for similar segments rather than representing all Malaysian consumers.)
