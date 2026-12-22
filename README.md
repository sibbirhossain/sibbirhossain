# Md Sibbir Hossain

### Software Engineer and Machine Learning Engineer

I build **explainable AI that detects financial and Medicaid fraud**, and the **production software** that keeps Medicaid billing running at a New York home care agency. My research and my engineering address the same problem: protecting payments that people and public programs depend on.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-1F3A5F?style=for-the-badge)](https://linkedin.com/in/mdsibbirhossain)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-1F3A5F?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=MMJRxLEAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-1F3A5F?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0002-0795-4512)
[![Email](https://img.shields.io/badge/Email-1F3A5F?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mdhossainsibbir@gmail.com)

| 8 | 196 | 7 | 2 |
|:--:|:--:|:--:|:--:|
| **peer-reviewed papers** | **citations** | **h-index** | **open-source fraud detection systems** |

## The problem I work on

- **$15.9 billion** in fraud losses reported by U.S. consumers in 2025, up from over $12 billion the year before ([FTC](https://www.ftc.gov/news-events/news/press-releases/2026/03/ftc-testifies-joint-economic-committee-agencys-efforts-combat-fraud))
- **$46.84 billion** in estimated Medicaid improper payments in fiscal 2026, or 7.08% of payments ([CMS estimate, via Becker's](https://www.beckershospitalreview.com/finance/cms-flags-112b-in-improper-payments-9-things-to-know/)). Most trace to missing documentation, not proven fraud, so reviewers need tools that show their reasoning.

I design systems that rank risk in real time, explain every alert, and leave the final decision to a person.

## Featured systems

### [FinGuard-XAI](https://github.com/sibbirhossain/finguard-xai): real-time graph AI for payment fraud

Links cards, devices, merchants and IP addresses in a live graph to expose coordinated fraud rings that transaction-by-transaction models miss.

| | Conventional model | FinGuard-XAI |
|:--|:--:|:--:|
| Detection quality (PR-AUC) | 0.70 | **0.93** |
| Fraud caught | 71.9% | **89.5%** |
| Legitimate payments wrongly flagged | 2.5% | **0.6%** |

Scores a payment in **4.7 ms** (p95, one CPU thread). [DOI-archived](https://doi.org/10.5281/zenodo.22869687) with tests and CI.<br>
<sub>Results are averages over 5 seeds on controlled synthetic data. Stack: PyTorch Geometric, FastAPI, React, Docker</sub>

### [MedicaidGuard-XAI](https://github.com/sibbirhossain/medicaidguard-xai): explainable Medicaid program integrity

Combines billing claims with Electronic Visit Verification (EVV) records, the home care visit data required by the 21st Century Cures Act, and gives reviewers a reason for every alert.

- **Published research:** ROC-AUC **0.95** on CMS data covering 5,410 providers and 500,000+ claims ([paper, 2026](https://doi.org/10.32996/jcsts.2026.5.3.4))
- **Open-source benchmark:** adding EVV to billing data raises PR-AUC from **0.44 to 0.74** on synthetic claims
- **[Live results dashboard](https://sibbirhossain.github.io/medicaidguard-xai/)**, REST API and Docker image

<sub>Stack: LightGBM, scikit-learn, SHAP, FastAPI, Docker</sub>

## Production engineering

**Software Engineer, 1st Aide Home Care, New York (2025 to present).** I lead a team of 8 across technology, billing and payroll, and build the internal tools the agency uses:

| System | What it does |
|:--|:--|
| **Authorization monitoring** | Checks a health plan portal every weekday and emails a report of changed authorizations |
| **Billing and payroll portals** | Web apps with Google sign-in, Medicaid ID auto-fill and full edit history |
| **Document pipeline** | Parses and standardizes authorization PDFs, 256+ processed |
| **Reconciliation** | Cross-checks health plan authorizations against HHAeXchange records |

## Selected research

- **Safeguarding Public Healthcare Spending with Explainable AI**, Frontiers in Computer Science and Artificial Intelligence, 2026 ([DOI](https://doi.org/10.32996/jcsts.2026.5.3.4))
- **Auditable Credit Risk Intelligence for the U.S. Financial System**, Journal of Business and Management Studies, 2026
- **Detecting Financial Fraud in Real-Time Transactions Using Graph Neural Networks and Anomaly Detection Techniques**, JEFAS, 2025 ([DOI](https://doi.org/10.32996/jefas.2025.7.6.1))

Also a journal peer reviewer and editorial board member. [All publications](https://scholar.google.com/citations?user=MMJRxLEAAAAJ)

## Technical skills

| | |
|:--|:--|
| **Machine learning** | Python, PyTorch, PyTorch Geometric, scikit-learn, LightGBM, SHAP |
| **Software** | FastAPI, React, REST APIs, Docker, GitHub Actions |
| **Automation** | n8n, Google Apps Script, Google Drive API |

**Education:** M.S. Computer Science, The City College of New York (CUNY), 2025

---

**Open to Software Engineer and Machine Learning Engineer roles.** Reach me on [LinkedIn](https://linkedin.com/in/mdsibbirhossain) or at [mdhossainsibbir@gmail.com](mailto:mdhossainsibbir@gmail.com).
