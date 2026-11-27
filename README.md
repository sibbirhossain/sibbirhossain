<h1 align="center">Md Sibbir Hossain</h1>

<p align="center">
  <b>AI/ML Researcher & Software Engineer</b><br/>
  Explainable, real-time AI that protects U.S. payment systems, from card fraud to Medicaid program integrity
</p>

<p align="center">
  <a href="https://scholar.google.com/citations?user=MMJRxLEAAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-185%2B%20citations%20%C2%B7%20h--index%207-4285F4?logo=googlescholar&logoColor=white" alt="Google Scholar"/></a>
  <a href="https://orcid.org/0009-0002-0795-4512"><img src="https://img.shields.io/badge/ORCID-0009--0002--0795--4512-A6CE39?logo=orcid&logoColor=white" alt="ORCID"/></a>
  <a href="https://www.linkedin.com/in/mdsibbirhossain/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://doi.org/10.5281/zenodo.22869687"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.22869687.svg" alt="DOI"/></a>
</p>

<p align="center">
  <b>8</b> peer-reviewed papers &nbsp;·&nbsp; <b>185+</b> citations &nbsp;·&nbsp; <b>h-index 7</b> &nbsp;·&nbsp; <b>2</b> open-source research systems with DOI releases &nbsp;·&nbsp; Editorial board member & peer reviewer
</p>

---

## 🎯 What I work on

I build **fraud-detection systems that analysts and auditors can trust**: fast enough to score payments in real time, robust when fraudsters change tactics, and explainable enough to defend every alert.

My work sits where three things meet:

| 📄 Research | 💻 Open-source engineering | 🏥 Industry practice |
|---|---|---|
| 8 peer-reviewed papers on graph AI for fraud, explainable credit risk, and Medicaid program integrity | Reproducible, tested, MIT-licensed systems that turn those papers into working software | Software Engineer at a New York home-care agency: Medicaid billing automation, EVV compliance, multi-payer authorizations |

### Why this problem matters

| Official source | Finding |
|---|---|
| Federal Trade Commission (2025) | Consumers reported **$12.5 billion** in fraud losses in 2024, up 25% in one year |
| FBI Internet Crime Complaint Center (2024 report) | **$16.6 billion** in reported cybercrime losses, up 33% |
| U.S. Government Accountability Office (GAO-24-105833) | Federal programs lose an estimated **$233–$521 billion per year** to fraud |

Fraud is increasingly **organized** (rings coordinating across cards, devices, and merchants) and **adaptive** (tactics no model has seen before). My work targets both.

---

## 🚀 Flagship systems

### 🛡️ [FinGuard-XAI](https://github.com/sibbirhossain/finguard-xai): real-time graph AI against coordinated and never-seen payment fraud

Turns my 2025 JEFAS paper on graph neural networks into a working system. Every payment is modeled as part of a live graph of cards, devices, merchants, and IP addresses.

| Controlled benchmark (5 seeds, 95% CIs) | Conventional ML | **FinGuard-XAI** |
|---|---|---|
| Detection quality (PR-AUC) | 0.70 | **0.93** |
| Legitimate transactions wrongly flagged | 2.5% | **0.6%**, about 4× fewer false alarms |
| Never-seen fraud type caught | 6% | **34%**, about 5.7× more |
| Fraud rings caught under combined evasion attack | 84% (unstable) | **98%** |
| Scoring latency (p95, single CPU thread) | | **4.7 ms** |

`Temporal GNN` · `Deep SVDD novelty channel` · `GNNExplainer alerts` · `adversarial testing` · `drift monitoring` · `FastAPI + React` · `Colab notebooks` · `preprint`

<sub>Headline results use controlled synthetic data with documented fraud scenarios. A public-benchmark pipeline (IEEE-CIS, 590k real transactions) is included.</sub>

### 🏥 [MedicaidGuard-XAI](https://github.com/sibbirhossain/medicaidguard-xai): explainable AI for Medicaid billing and Electronic Visit Verification

Medicaid spends **$908.8B a year** and reports **$37.4B in improper payments** (CMS). This work grew directly out of my day-to-day engineering on Medicaid billing and EVV compliance.

- **Peer-reviewed paper (2026):** Random Forest reaches **ROC-AUC 0.950** on real CMS provider data (5,410 providers, 500,000+ claims).
- **Open-source extension:** jointly models billing **and** EVV records, which are rarely studied together because no public dataset links them. On a synthetic benchmark, adding EVV improves PR-AUC by **+0.147**. The repo includes a nine-model statistical comparison, calibrated scores, SHAP explanations for every alert, 43 tests, Docker, and an API.
- **Rigor:** leakage-tested chronological splits, five stated hypotheses with results reported openly, including one that failed, and a full limitations section.

### ⚖️ ACRIS: Auditable Credit Risk Intelligence

A five-layer explainable-AI architecture that balances predictive performance against U.S. fair-lending and model-governance requirements: **ECOA**, **FCRA**, and model risk management. *(Journal of Business and Management Studies, 2026)*

---

## 📄 Selected publications

1. **Safeguarding Public Healthcare Spending with Explainable AI:** A Statistically Validated Machine Learning Framework for Medicaid Fraud Detection and Electronic Visit Verification (2026). [DOI](https://doi.org/10.32996/jcsts.2026.5.3.4)
2. **Auditable Credit Risk Intelligence for the U.S. Financial System:** A Scalable Explainable-AI Framework Reconciling Predictive Performance with ECOA, FCRA, and Model Risk Governance. *Journal of Business and Management Studies* (2026)
3. **Detecting Financial Fraud in Real-Time Transactions Using Graph Neural Networks and Anomaly Detection Techniques.** *JEFAS* 7(6), 2025. [DOI](https://doi.org/10.32996/jefas.2025.7.6.1)

📚 All 8 papers and citations: [Google Scholar](https://scholar.google.com/citations?user=MMJRxLEAAAAJ)

---

## 🧭 Research agenda (next 3–5 years)

- **Real-world validation:** publishing graph fraud-detection results on large public benchmarks, and on institutional data under data-use agreements
- **Adaptive-adversary defense:** detection that stays reliable as fraudsters change tactics, including white-box attacks
- **Healthcare program integrity:** graph-based, explainable methods for Medicaid networks of providers, caregivers, visits, and claims
- **Trustworthy AI in regulated finance:** auditable models that meet fair-lending and model-risk expectations

---

## 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![PyG](https://img.shields.io/badge/PyTorch%20Geometric-3C2179?logo=pyg&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-02569B) ![SHAP](https://img.shields.io/badge/SHAP-explainability-FF0051) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

## 🎓 Education

- **M.S. Computer Science**, The City College of New York (CUNY), 2025
- **B.S. Computer Science & Engineering**, American International University-Bangladesh

## 📫 Let's collaborate

I'm open to research collaboration with **universities, financial institutions, and public-sector program-integrity teams**, and happy to help anyone evaluate FinGuard-XAI or MedicaidGuard-XAI on their own data.

[LinkedIn](https://www.linkedin.com/in/mdsibbirhossain/) · [Google Scholar](https://scholar.google.com/citations?user=MMJRxLEAAAAJ) · [ORCID](https://orcid.org/0009-0002-0795-4512)
