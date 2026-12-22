<img src="assets/hero.svg" width="100%" alt="Md Sibbir Hossain, Software and Machine Learning Engineer">

<p align="center">
  <a href="https://linkedin.com/in/mdsibbirhossain"><img src="assets/linkedin.svg" width="24%" alt="LinkedIn: connect with me"></a>
  <a href="https://scholar.google.com/citations?user=MMJRxLEAAAAJ"><img src="assets/scholar.svg" width="24%" alt="Google Scholar: read my papers"></a>
  <a href="https://orcid.org/0009-0002-0795-4512"><img src="assets/orcid.svg" width="24%" alt="ORCID: research record"></a>
  <a href="mailto:mdhossainsibbir@gmail.com"><img src="assets/email.svg" width="24%" alt="Email: get in touch"></a>
</p>

I build **explainable AI that detects financial and Medicaid fraud**, and the **production software** that keeps Medicaid billing running at a New York home care agency. Both protect payments that people and public programs depend on.

<img src="assets/stats.svg" width="100%" alt="8 peer-reviewed papers, 196 citations, h-index 7, 4.7 ms p95 payment scoring">

## The problem I work on

- **$15.9 billion** in fraud losses reported by U.S. consumers in 2025, up from over $12 billion the year before ([FTC](https://www.ftc.gov/news-events/news/press-releases/2026/03/ftc-testifies-joint-economic-committee-agencys-efforts-combat-fraud))
- **$46.84 billion** in estimated Medicaid improper payments in fiscal 2026, or 7.08% of payments ([CMS estimate, via Becker's](https://www.beckershospitalreview.com/finance/cms-flags-112b-in-improper-payments-9-things-to-know/)). Most trace to missing documentation, not proven fraud, so reviewers need tools that show their reasoning.

## Featured systems

### [FinGuard-XAI](https://github.com/sibbirhossain/finguard-xai): real-time graph AI for payment fraud

Links cards, devices, merchants and IP addresses in a live graph to expose coordinated fraud rings that transaction-by-transaction models miss.

<a href="https://github.com/sibbirhossain/finguard-xai"><img src="assets/finguard-results.svg" width="100%" alt="On synthetic data, FinGuard-XAI catches 89.5% of fraud vs 71.9% for a conventional model, with PR-AUC 0.93 vs 0.70 and false alarms of 0.6% vs 2.5%"></a>

<details>
<summary><b>How it works</b></summary>

1. **Live graph:** every payment updates a time-aware graph, with tests that check no future data leaks into a decision.
2. **Two detectors:** a graph neural network catches known fraud patterns, and a separate novelty detector looks for new ones.
3. **Explained alerts:** each alert shows the devices, merchants and links behind it.

</details>

<details>
<summary><b>How it handles new fraud and evasion</b></summary>

| Test on synthetic data | Graph model only | With novelty detector |
|:--|:--:|:--:|
| Fraud type never seen in training | 5.9% caught | **33.5% caught** |
| Combined evasion attack by fraud rings | 83.9% caught | **97.6% caught** |

The trade-off is more false alarms: 0.91% instead of 0.19% in the first test, and about 1.4% instead of 0.6% in the second.

</details>

[Code](https://github.com/sibbirhossain/finguard-xai) · [Run it in Colab](https://colab.research.google.com/github/sibbirhossain/finguard-xai/blob/main/notebooks/02_solution_and_benchmark.ipynb) · [DOI archive](https://doi.org/10.5281/zenodo.22869687) · `PyTorch Geometric` `FastAPI` `React` `Docker`

### [MedicaidGuard-XAI](https://github.com/sibbirhossain/medicaidguard-xai): explainable Medicaid program integrity

Combines billing claims with Electronic Visit Verification (EVV) records, the home care visit data required by the 21st Century Cures Act, and gives reviewers a reason for every alert.

<a href="https://sibbirhossain.github.io/medicaidguard-xai/"><img src="assets/medicaidguard-results.svg" width="100%" alt="ROC-AUC 0.95 on CMS data in the 2026 paper. On synthetic claims, adding EVV to billing data raises PR-AUC from 0.44 to 0.74"></a>

<details>
<summary><b>The paper and the open-source benchmark</b></summary>

| | Peer-reviewed paper | Open-source repository |
|:--|:--|:--|
| Data | CMS data: 5,410 providers, 500,000+ claims | Synthetic: 45,297 claims, 43,106 visit records |
| Focus | Billing-based fraud detection | Billing and visit data modeled together |
| Best model | Random Forest | LightGBM |

Alerts are recommendations for human review, not findings of fraud.

</details>

[Live dashboard](https://sibbirhossain.github.io/medicaidguard-xai/) · [Code](https://github.com/sibbirhossain/medicaidguard-xai) · [Paper](https://doi.org/10.32996/jcsts.2026.5.3.4) · `LightGBM` `SHAP` `FastAPI` `Docker`

## Production engineering

**Software Engineer, 1st Aide Home Care, New York (2025 to present).** I lead a team of 8 across technology, billing and payroll, and build the internal tools the agency uses.

| System | What it does |
|:--|:--|
| **Authorization monitoring** | Checks a health plan portal every weekday and emails a report of changed authorizations |
| **Billing and payroll portals** | Web apps with Google sign-in, Medicaid ID auto-fill and full edit history |
| **Document pipeline** | Parses and standardizes authorization PDFs, 256+ processed |
| **Reconciliation** | Cross-checks health plan authorizations against HHAeXchange records |

## Research and skills

<details open>
<summary><b>Selected publications</b></summary>

- **Safeguarding Public Healthcare Spending with Explainable AI**, Frontiers in Computer Science and Artificial Intelligence, 2026 ([DOI](https://doi.org/10.32996/jcsts.2026.5.3.4))
- **Auditable Credit Risk Intelligence for the U.S. Financial System**, Journal of Business and Management Studies, 2026
- **Detecting Financial Fraud in Real-Time Transactions Using Graph Neural Networks and Anomaly Detection Techniques**, JEFAS, 2025 ([DOI](https://doi.org/10.32996/jefas.2025.7.6.1))

Also a journal peer reviewer and editorial board member. [All publications](https://scholar.google.com/citations?user=MMJRxLEAAAAJ)

</details>

<details open>
<summary><b>Technical skills</b></summary>

| Area | Tools |
|:--|:--|
| **Machine learning** | Python, PyTorch, PyTorch Geometric, scikit-learn, LightGBM, SHAP |
| **Software** | FastAPI, React, REST APIs, Docker, GitHub Actions |
| **Automation** | n8n, Google Apps Script, Google Drive API |

</details>

**Education:** M.S. Computer Science, The City College of New York (CUNY), 2025

---

**Open to Software Engineer and Machine Learning Engineer roles.** Reach me on [LinkedIn](https://linkedin.com/in/mdsibbirhossain) or at [mdhossainsibbir@gmail.com](mailto:mdhossainsibbir@gmail.com).
