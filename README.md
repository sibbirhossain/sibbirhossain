<h1 align="center">Md Sibbir Hossain</h1>

<p align="center">
  <b>AI/ML Researcher & Software Engineer</b><br/>
  I build explainable, real-time AI that protects U.S. payment systems, from card fraud to Medicaid program integrity
</p>

<p align="center">
  <a href="https://scholar.google.com/citations?user=MMJRxLEAAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-196%20citations%20%C2%B7%20h--index%207-4285F4?logo=googlescholar&logoColor=white" alt="Google Scholar"/></a>
  <a href="https://orcid.org/0009-0002-0795-4512"><img src="https://img.shields.io/badge/ORCID-0009--0002--0795--4512-A6CE39?logo=orcid&logoColor=white" alt="ORCID"/></a>
  <a href="https://www.linkedin.com/in/mdsibbirhossain/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://doi.org/10.5281/zenodo.22869687"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.22869687.svg" alt="DOI"/></a>
</p>

<table align="center">
  <tr>
    <td align="center"><h3>8</h3>peer-reviewed<br/>papers</td>
    <td align="center"><h3>196</h3>citations<br/>(h-index 7, i10-index 7)</td>
    <td align="center"><h3>63</h3>citations of my graph-AI<br/>fraud paper in ~1 year</td>
    <td align="center"><h3>2</h3>open-source research<br/>systems with DOI releases</td>
    <td align="center"><h3>~2,000</h3>caregivers at the Medicaid agency<br/>where I build production systems</td>
  </tr>
</table>

---

## 🎯 What I work on

I build **fraud-detection systems that analysts and auditors can trust**: fast enough to score payments in real time, robust when fraudsters change tactics, and explainable enough to defend every alert.

What sets my work apart is that it spans **research, open-source software, and production engineering inside a regulated U.S. healthcare payment environment**:

| 📄 Research | 💻 Open-source engineering | 🏥 Production engineering |
|---|---|---|
| 8 peer-reviewed papers on graph AI for fraud, explainable credit risk, and Medicaid program integrity | Reproducible, tested, MIT-licensed systems that turn those papers into working software anyone can audit | Software Engineer at a New York Medicaid home-care agency (~2,000 caregivers): billing automation, EVV compliance, authorization workflows |

---

## 🇺🇸 Why this matters to the United States

Payment fraud is a national problem, and the federal government is already treating machine learning as part of the answer:

| Official source | Finding |
|---|---|
| U.S. Government Accountability Office ([GAO-24-105833](https://www.gao.gov/products/gao-24-105833)) | Federal programs lose an estimated **$233–$521 billion per year** to fraud |
| CMS | Medicaid reported **$37.4 billion** in improper payments (FY2025) |
| U.S. Treasury ([press release](https://home.treasury.gov/news/press-releases/jy2650)) | Machine-learning-driven processes helped prevent and recover **over $4 billion** in fraud and improper payments in FY2024, up from $652.7 million the year before |
| Federal Trade Commission (2025) | Consumers reported **$12.5 billion** in fraud losses in 2024, up 25% in one year |
| FBI Internet Crime Complaint Center (2024 report) | **$16.6 billion** in reported cybercrime losses, up 33% |

My work lines up with two federal mandates:

- **[Payment Integrity Information Act of 2019](https://www.congress.gov/116/plaws/publ117/PLAW-116publ117.htm)** requires federal agencies to identify, reduce, and report improper payments. MedicaidGuard-XAI and FinGuard-XAI produce explainable, auditable risk scores built for exactly this kind of review.
- **21st Century Cures Act §12006** requires Electronic Visit Verification for Medicaid home-care services in every state. My research is among the few open, reproducible efforts to model EVV data together with billing data.

Fraud is increasingly **organized** (rings coordinating across cards, devices, and merchants) and **adaptive** (tactics no model has seen before). My work targets both.

---

## 🌍 Research others build on

My 2025 paper, *Detecting Financial Fraud in Real-Time Transactions Using Graph Neural Networks and Anomaly Detection Techniques*, has been cited **63 times** in roughly a year. Independent researchers cite it in work published by:

**IEEE** (including *IEEE Transactions*) · **Elsevier** (*Expert Systems with Applications*) · **Springer** (*Cybersecurity*, *Quantum Machine Intelligence*) · **Wiley** (*Expert Systems*, *Concurrency and Computation*) · **ACM** · **MDPI**, plus graduate research at the **University of Sydney** and **Murdoch University**.

📚 [See all citing work on Google Scholar](https://scholar.google.com/citations?user=MMJRxLEAAAAJ)

---

## ✅ Evidence at a glance

| Claim | Where to verify |
|---|---|
| 8 peer-reviewed papers, 196 citations, h-index 7 | [Google Scholar](https://scholar.google.com/citations?user=MMJRxLEAAAAJ) · [ORCID](https://orcid.org/0009-0002-0795-4512) |
| Graph-AI fraud paper cited 63 times, including in IEEE, Elsevier, Springer, Wiley, and ACM publications | [Citing articles](https://scholar.google.com/scholar?cites=15912567146315759162) |
| Peer-reviewed Medicaid fraud and EVV framework (2026) | [DOI 10.32996/jcsts.2026.5.3.4](https://doi.org/10.32996/jcsts.2026.5.3.4) |
| Open, archived, citable research software | [FinGuard-XAI DOI](https://doi.org/10.5281/zenodo.22869687) · [MedicaidGuard-XAI](https://github.com/sibbirhossain/medicaidguard-xai) |
| Hands-on engineering in U.S. Medicaid payment operations | Software Engineer, 1st Aide Home Care, New York (2025–present) |

---

## 🚀 Flagship systems

### 🛡️ [FinGuard-XAI](https://github.com/sibbirhossain/finguard-xai): real-time graph AI against coordinated and never-seen payment fraud

Turns my most-cited paper into a working system. Every payment becomes part of a live graph of cards, devices, merchants, and IP addresses, so fraud rings that look normal one transaction at a time become visible.

```mermaid
flowchart LR
    A[Payment event] --> B[Streaming temporal graph<br/>cards · devices · merchants · IPs]
    B --> C[Temporal GNN<br/>known fraud patterns]
    B --> D[Deep SVDD novelty channel<br/>never-seen fraud]
    C --> E{Risk fusion}
    D --> E
    E -->|alert| F[GNNExplainer<br/>why this was flagged]
    E --> G[FastAPI + live React dashboard]
```

| Controlled benchmark (5 seeds, 95% CIs) | Conventional ML | **FinGuard-XAI** |
|---|---|---|
| Detection quality (PR-AUC) | 0.70 | **0.93** |
| Legitimate transactions wrongly flagged | 2.5% | **0.6%**, about 4× fewer false alarms |
| Never-seen fraud type caught | 6% | **34%**, about 5.7× more |
| Fraud rings caught under combined evasion attack | 84% (unstable) | **98%** |
| Scoring latency (p95, single CPU thread) | | **4.7 ms** |

<sub>Headline results use controlled synthetic data with documented fraud scenarios. A public-benchmark pipeline (IEEE-CIS, 590k real transactions) is included.</sub>

### 🏥 [MedicaidGuard-XAI](https://github.com/sibbirhossain/medicaidguard-xai): explainable AI for Medicaid billing and Electronic Visit Verification

Home-care visits have no outside witness, only a billing claim and an EVV check-in record. The two are almost never modeled together because no public dataset links them. I work with both every day, so I built the model that joins them.

- **Peer-reviewed paper (2026):** Random Forest reaches **ROC-AUC 0.950** on real CMS provider data (5,410 providers, 500,000+ claims).
- **Open-source extension:** combining billing and EVV raises PR-AUC from **0.437 to 0.889** on a synthetic benchmark. The repo includes a nine-model statistical comparison, calibrated scores, SHAP explanations for every alert, 43 tests, Docker, and an API.
- **Rigor:** leakage-tested chronological splits, five stated hypotheses with results reported openly, including one that failed, and a full limitations section.

<p align="center">
  <img src="https://github.com/sibbirhossain/medicaidguard-xai/raw/main/assets/charts/feature_ablation.png" width="640" alt="PR-AUC rises from 0.437 with billing data alone to 0.889 with the full billing + EVV feature set (synthetic benchmark)"/>
</p>

### ⚖️ ACRIS: Auditable Credit Risk Intelligence

A five-layer explainable-AI architecture that balances predictive performance against U.S. fair-lending and model-governance requirements: **ECOA**, **FCRA**, and model risk management.

---

## 🏥 Production engineering in U.S. Medicaid home care

At 1st Aide Home Care (New York), I build the automation behind billing, compliance, and authorizations for an agency with about 2,000 caregivers:

- **Authorization-change monitoring:** an n8n workflow that checks a managed-care health plan's provider portal every weekday and emails a report of changed authorizations
- **Cross-platform reconciliation:** reports that cross-check health-plan authorizations against HHAeXchange records
- **Payroll & billing issue tracking:** Google Apps Script that auto-fills patient records by Medicaid ID and keeps an audit log of every edit
- **Document pipeline:** a Google Drive API job that extracts metadata with regex and standardizes 256+ authorization PDFs
- **Workflow automation:** a visit-confirmation scheduler, authorization alerts, and EVV training-assignment tracking
- **Compliance enablement:** bilingual (English/Bangla) caregiver guides for the EVV phone check-in system, and a documented authorization workflow SOP

This hands-on work is where my research questions come from.

---

## 📄 Selected publications

1. **Detecting Financial Fraud in Real-Time Transactions Using Graph Neural Networks and Anomaly Detection Techniques.** *Journal of Economics, Finance and Accounting Studies* 7(6), 2025. [DOI](https://doi.org/10.32996/jefas.2025.7.6.1) · **63 citations**
2. **Safeguarding Public Healthcare Spending with Explainable AI:** A Statistically Validated Machine Learning Framework for Medicaid Fraud Detection and Electronic Visit Verification. *Frontiers in Computer Science and Artificial Intelligence* 5(3), 2026. [DOI](https://doi.org/10.32996/jcsts.2026.5.3.4)
3. **Auditable Credit Risk Intelligence for the U.S. Financial System:** A Scalable Explainable-AI Framework Reconciling Predictive Performance with ECOA, FCRA, and Model Risk Governance. *Journal of Business and Management Studies* 8(9), 2026. [DOI](https://doi.org/10.32996/jbms.2026.8.9.12)

📚 All 8 papers: [Google Scholar](https://scholar.google.com/citations?user=MMJRxLEAAAAJ) · [ORCID](https://orcid.org/0009-0002-0795-4512)

**Service:** Editorial board member and journal peer reviewer

---

## 🧭 Research agenda (next 3–5 years)

My goal is to move explainable fraud detection from research into the hands of U.S. payment-integrity teams in banks, payment processors, state Medicaid agencies, and federal programs:

- **Real-world validation:** publishing graph fraud-detection results on large public benchmarks, and on institutional data under data-use agreements
- **Adaptive-adversary defense:** detection that stays reliable as fraudsters change tactics, including white-box attacks
- **Healthcare program integrity:** graph-based, explainable methods for Medicaid networks of providers, caregivers, visits, and claims
- **Trustworthy AI in regulated finance:** auditable models that meet fair-lending and model-risk expectations

---

## 🛠️ Tech stack

**ML & research:** ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![PyG](https://img.shields.io/badge/PyTorch%20Geometric-3C2179?logo=pyg&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-02569B) ![SHAP](https://img.shields.io/badge/SHAP-explainability-FF0051)

**Engineering:** ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

**Automation:** ![Google Apps Script](https://img.shields.io/badge/Apps%20Script-4285F4?logo=google&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white) ![Make](https://img.shields.io/badge/Make-6D00CC?logo=make&logoColor=white)

## 🎓 Education

- **M.S. Computer Science**, The City College of New York (CUNY), 2025
- **B.S. Computer Science & Engineering**, American International University-Bangladesh, 2022

## 📫 Let's collaborate

I'm open to research collaboration with **universities, financial institutions, and public-sector program-integrity teams**, and happy to help anyone evaluate FinGuard-XAI or MedicaidGuard-XAI on their own data.

[LinkedIn](https://www.linkedin.com/in/mdsibbirhossain/) · [Google Scholar](https://scholar.google.com/citations?user=MMJRxLEAAAAJ) · [ORCID](https://orcid.org/0009-0002-0795-4512)
