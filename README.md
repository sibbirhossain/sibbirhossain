# Hi, I'm Md Sibbir Hossain 👋

### Software Engineer · Machine Learning Engineer
I build **real-time, explainable ML systems** that catch payment fraud, and the **production automation** behind U.S. Medicaid billing.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mdsibbirhossain)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mdhossainsibbir@gmail.com)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=MMJRxLEAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0002-0795-4512)

| 💼 Experience | 📄 Research | 🎓 Education |
|:--|:--|:--|
| **Software Engineer**, 1st Aide Home Care (NYC), 2025–present. Lead engineer for billing, compliance and authorization automation | **8 peer-reviewed papers**, **196 citations**, h-index 7. Top paper cited 63× in about a year | **M.S. Computer Science**, The City College of New York (CUNY), 2025 |

---

## 🚀 Featured projects

### 🛡️ [FinGuard-XAI](https://github.com/sibbirhossain/finguard-xai): real-time graph ML for payment fraud
Turns every payment into part of a live graph of cards, devices, merchants and IPs, so coordinated fraud rings become visible.

| Metric | Baseline ML | **FinGuard-XAI** |
|:--|:--:|:--:|
| Detection quality (PR-AUC) | 0.70 | **0.93** |
| False alarms | 2.5% | **0.6% (4× fewer)** |
| Never-seen fraud caught | 6% | **34% (5.7× more)** |
| Scoring latency (p95) | – | **4.7 ms** |

`PyTorch Geometric` `FastAPI` `Docker` `GitHub Actions` · DOI-archived, MIT-licensed

### 🏥 [MedicaidGuard-XAI](https://github.com/sibbirhossain/medicaidguard-xai): explainable Medicaid fraud detection
One of the few open models that join Medicaid billing claims with Electronic Visit Verification (EVV) data, with a SHAP explanation for every alert.
- **ROC-AUC 0.95** on real CMS data (5,410 providers, 500K+ claims), peer-reviewed 2026
- Adding EVV signals lifts PR-AUC from **0.44 to 0.89**
- 43 tests, calibrated scores, REST API, Docker

`scikit-learn` `LightGBM` `SHAP` `FastAPI` `Docker`

---

## 🏗️ Production engineering

I ship the internal tools a NYC Medicaid home-care agency runs on every day:
- **Authorization monitor:** an n8n workflow checks a health-plan portal each weekday and emails a report of changed authorizations
- **Billing and payroll portals:** Google Apps Script web apps with Google sign-in, Medicaid-ID auto-fill and full edit audit logs
- **Document pipeline:** a Google Drive API job that parses and standardizes 256+ authorization PDFs
- **Reconciliation:** reports that cross-check health-plan authorizations against HHAeXchange records

---

## 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![PyG](https://img.shields.io/badge/PyG-3C2179?style=flat-square&logo=pyg&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-FF0051?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Google Apps Script](https://img.shields.io/badge/Apps_Script-4285F4?style=flat-square&logo=google&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

---

### 📫 Open to Software Engineer and ML Engineer roles
Let's talk: [LinkedIn](https://linkedin.com/in/mdsibbirhossain) · [mdhossainsibbir@gmail.com](mailto:mdhossainsibbir@gmail.com)
