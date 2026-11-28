<div align="center">

<img src="assets/banner.svg" alt="Applied AI and Data Intelligence — healthcare classification, PCA, image analysis and explainable machine learning" width="100%">

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Applied%20ML-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Academic%20portfolio-555555?style=flat-square)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0002--5904--9477-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0002-5904-9477)

[Purpose](#portfolio-purpose) · [Featured work](#featured-work) · [Practicals](#additional-practicals) · [Skills](#skills-demonstrated) · [Reproduce](#reproducing-the-notebooks) · [Scope](#scope-and-responsible-use)

</div>

---

> **Abstract.** A curated academic portfolio of Jupyter notebooks from the AI for Data Intelligence module at Canterbury Christ Church University. The work progresses from data exploration and preprocessing through supervised classification, dimensionality reduction, image analysis and explainable machine learning, with a focus on healthcare datasets and careful interpretation of evaluation metrics.

## At a glance

| | |
| :--- | :--- |
| **Context** | AI for Data Intelligence module, MSc Cybersecurity Technology, Canterbury Christ Church University |
| **Themes** | Healthcare classification · preprocessing · PCA · numeric and image data · explainability |
| **Stack** | Python · NumPy · pandas · Matplotlib · scikit-learn · Jupyter |
| **Start here** | [`XAI.ipynb`](XAI.ipynb) for explainable machine learning, then the healthcare classification notebooks below |

## Portfolio purpose

These notebooks document the progression from data exploration and preprocessing to model evaluation and interpretation during the AI for Data Intelligence module at Canterbury Christ Church University. The collection demonstrates practical implementation and reflective experimentation rather than a single production application.

## Featured work

| Notebook | Focus | Methods demonstrated |
| :--- | :--- | :--- |
| [`XAI.ipynb`](XAI.ipynb) | Explainable machine learning | Model interpretation and feature attribution |
| [`Breast Cancer (Week-6).ipynb`](Breast%20Cancer%20%28Week-6%29.ipynb) | Healthcare classification | Preprocessing, classification and evaluation |
| [`Week 3(Heart Disease)`](Week%203%28Heart%20Disease%29) | Heart-disease analysis | Structured clinical data exploration and modelling |
| [`Week - 4 (PCA).ipynb`](Week%20-%204%20%28PCA%29.ipynb) | Dimensionality reduction | Principal component analysis and visualisation |
| [`Week -2 (Numeric and Image).ipynb`](Week%20-2%20%28Numeric%20and%20Image%29.ipynb) | Mixed data modalities | Numeric and image-data processing |

## Additional practicals

| Files | Focus |
| :--- | :--- |
| `Week -7.ipynb`, `Week - 7 (2).ipynb` | Applied machine-learning exercises |
| `Week - 8 (Practical Worksheet).ipynb` | Guided practical workflow |
| `Week - 9.ipynb`, `Week - 10.ipynb`, `Week -11.ipynb` | Later module experiments and evaluation |

The original coursework filenames are retained for provenance. Each notebook should be read as an individual learning artefact with its own dataset and experimental assumptions.

## Skills demonstrated

- Python and notebook-based analytical workflows
- NumPy, pandas, Matplotlib and scikit-learn
- Data cleaning, exploration and feature preparation
- Supervised classification and metric interpretation
- Principal component analysis
- Explainability and model interpretation
- Technical documentation of experimental decisions

## Reproducing the notebooks

```bash
git clone https://github.com/siamabdurrahman/applied-ai-data-intelligence.git
cd applied-ai-data-intelligence
python -m venv .venv
```

Activate the environment, then install the declared dependencies:

```bash
pip install -r requirements.txt
jupyter notebook
```

Some notebooks require external datasets or optional packages referenced within their cells. Review the notebook configuration and replace historical local paths before execution.

## Scope and responsible use

> [!IMPORTANT]
> This repository contains coursework and learning artefacts. Results are not presented as externally validated research estimates, and the healthcare examples are not clinically validated or suitable for diagnosis, treatment or patient-care decisions.

Dataset licences and usage conditions should be checked at the original source before reuse.

## Author

**Abdur Rahman Siam**, MSc Cybersecurity Technology (with Distinction), Canterbury Christ Church University
Explainable and trustworthy AI, digital health, multimodal sensing, privacy-preserving machine learning and IoT security.

[![ORCID](https://img.shields.io/badge/ORCID-0009--0002--5904--9477-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0002-5904-9477)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?hl=en&user=3IRGku4AAAAJ)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abdur%20Rahman%20Siam-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdur-rahman-siam-86a705353)
[![GitHub](https://img.shields.io/badge/GitHub-Research%20profile-0B1F3A?style=flat-square&logo=github&logoColor=white)](https://github.com/siamabdurrahman)

Machine-readable citation metadata is available in [`CITATION.cff`](CITATION.cff).
