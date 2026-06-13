# Project 1 — README: How to Run the Notebooks
### OULAD Comparative Analysis | HIDE Institute, April 2026

---

## Table of Contents
1. [Project Structure](#1-project-structure)
2. [Requirements](#2-requirements)
3. [Dataset: What Was Used & How to Get the Real One](#3-dataset)
4. [API Key: How to Get & Configure It (Notebook 2)](#4-api-key)
5. [Running Each Notebook](#5-running-each-notebook)
6. [Deliverables Summary](#6-deliverables-summary)
7. [Troubleshooting](#7-troubleshooting)

---

## 1. Project Structure

```
project1/
├── notebooks/
│   ├── notebook1_classical_preprocessing.ipynb   ← Notebook 1
│   ├── notebook2_llm_analysis.ipynb              ← Notebook 2
│   └── notebook3_automated_profiling.ipynb       ← Notebook 3
├── data/
│   └── master_preprocessed.csv                   ← Output of Notebook 1
├── reports/
│   ├── project1_comprehensive_report.docx        ← Final report
│   ├── llm_prompts_and_responses.json            ← LLM log (Notebook 2 output)
│   └── fig1_demographics.png ... fig11_vle_profile.png
└── README.md                                      ← This file
```

---

## 2. Requirements

### Python Version
- Python 3.9 or higher recommended

### Install all dependencies with one command:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn ydata-profiling jupyter nbformat requests
```

Or using a requirements file — create `requirements.txt` with:

```
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
scikit-learn>=1.3
ydata-profiling>=4.5
jupyter>=1.0
nbformat>=5.9
requests>=2.31
```

Then run:

```bash
pip install -r requirements.txt
```

---

## 3. Dataset

### What dataset was used in these notebooks?

The notebooks use a **synthetic representative dataset** — generated in Python using `numpy` with a fixed random seed (`seed=42`). It is NOT the real OULAD data.

**Why?** The real OULAD dataset requires a manual download and is large (~50MB). The synthetic version was designed to:
- Match the real OULAD's **table structure** exactly (same column names and types)
- Reproduce the real dataset's **known distributions** (e.g., ~60% pass rate, right-skewed VLE clicks)
- Simulate its **data quality issues** (missing imd_band, score gaps, outliers)
- Allow the notebooks to run **without downloading anything**

### Option A — Run as-is (Synthetic Data) ✅ Recommended for quick review

No setup needed. All three notebooks generate the dataset automatically. Just run them.

### Option B — Use the Real OULAD Dataset

If your instructor wants analysis on the actual Open University data:

1. Go to: **https://analyse.kmi.open.ac.uk/open-dataset**
2. Download the zip file (contains 7 CSV files)
3. Extract to the `project1/data/` folder
4. In each notebook, replace the data generation block (labelled `# Recreate dataset`) with:

```python
import pandas as pd

studentInfo       = pd.read_csv('data/studentInfo.csv')
studentAssessment = pd.read_csv('data/studentAssessment.csv')
studentVle        = pd.read_csv('data/studentVle.csv')
# Optional:
courses           = pd.read_csv('data/courses.csv')
assessments       = pd.read_csv('data/assessments.csv')
vle               = pd.read_csv('data/vle.csv')
```

> The column names in the notebooks match the real OULAD CSV headers exactly, so no other changes are needed.

---

## 4. API Key — Notebook 2 Setup

### What is the API key?

Notebook 2 calls **Anthropic's Claude API** to generate LLM-based insights. This requires a personal API key from Anthropic. The key is secret — like a password — and is **not included** in the notebook for security reasons.

### How to get your API key:

1. Go to **https://console.anthropic.com**
2. Sign up or log in
3. Click **"API Keys"** in the left sidebar
4. Click **"Create Key"** → give it a name (e.g., "Project1")
5. **Copy the key** — it starts with `sk-ant-...`
   > ⚠️ You only see it once. Copy it immediately.
6. You may need to add a payment method for API credits (a few cents of usage covers this notebook)

### Where to put the key in Notebook 2:

Open `notebook2_llm_analysis.ipynb` and find the `call_claude()` function. It looks like this:

```python
def call_claude(title, system_msg, user_msg, max_tokens=1500):
    url = 'https://api.anthropic.com/v1/messages'
    headers = {'Content-Type': 'application/json'}   # ← find this line
    ...
```

**Add your API key to the headers dictionary:**

```python
def call_claude(title, system_msg, user_msg, max_tokens=1500):
    url = 'https://api.anthropic.com/v1/messages'
    headers = {
        'Content-Type': 'application/json',
        'x-api-key': 'sk-ant-YOUR-KEY-HERE',        # ← add this line
        'anthropic-version': '2023-06-01'            # ← add this line
    }
    ...
```

Replace `sk-ant-YOUR-KEY-HERE` with your actual key.

### Security warning ⚠️

**Never share your key or upload the notebook with the key visible to a public platform** (e.g., GitHub). If submitting to an instructor privately, it is safe to include it in the notebook. After submission, delete or rotate the key at console.anthropic.com.

---

## 5. Running Each Notebook

### Method A — JupyterLab (Recommended)

```bash
# Navigate to the project folder
cd project1/

# Launch Jupyter
jupyter lab

# Or classic Jupyter Notebook:
jupyter notebook
```

Then open each notebook from the file browser and run all cells with:
**Kernel → Restart & Run All**

### Method B — Run from Terminal (no browser)

```bash
jupyter nbconvert --to notebook --execute notebooks/notebook1_classical_preprocessing.ipynb \
  --output notebook1_classical_preprocessing.ipynb --output-dir notebooks/ \
  --ExecutePreprocessor.timeout=300
```

Repeat for notebooks 2 and 3.

### Recommended Run Order

| Step | Notebook | Dependencies |
|------|----------|-------------|
| 1st  | `notebook1_classical_preprocessing.ipynb` | None — generates the base dataset |
| 2nd  | `notebook2_llm_analysis.ipynb` | Requires API key (see Section 4) |
| 3rd  | `notebook3_automated_profiling.ipynb` | None — independent of Notebooks 1 & 2 |

> Notebooks 2 and 3 regenerate the dataset internally, so they can also be run independently.

### Expected Run Times

| Notebook | Expected Time |
|----------|--------------|
| Notebook 1 | ~30–60 seconds |
| Notebook 2 | ~60–120 seconds (depends on API response time) |
| Notebook 3 | ~30–60 seconds |

---

## 6. Deliverables Summary

| Deliverable | File | What it contains |
|-------------|------|-----------------|
| Notebook 1 | `notebook1_classical_preprocessing.ipynb` | EDA, imputation, outlier handling, encoding, scaling, feature engineering — 5 figures |
| Notebook 2 | `notebook2_llm_analysis.ipynb` | 5 LLM prompts to Claude API on: overview, VLE engagement, socioeconomic bias, missing data, comparative evaluation |
| Notebook 3 | `notebook3_automated_profiling.ipynb` | ydata-profiling report + manual profiling of all 3 OULAD tables — 5 figures |
| LLM Log | `llm_prompts_and_responses.json` | Full record of all prompts sent and responses received from the Claude API |
| Report | `project1_comprehensive_report.docx` | 7-section Word document: methodology, findings, comparative analysis, critical evaluation, practical implications |

---

## 7. Troubleshooting

### "ModuleNotFoundError: No module named 'ydata_profiling'"
```bash
pip install ydata-profiling
```

### Notebook 2: "authentication_error" or "x-api-key header is required"
You have not added the API key. Follow Section 4 above exactly. Make sure there are no extra spaces around your key.

### Notebook 2: "insufficient_quota" error
Your Anthropic account has no credits. Add a payment method at https://console.anthropic.com and add at least $5 of credits.

### Figures not showing inline
Make sure you have a display backend. At the top of any notebook, add:
```python
%matplotlib inline
```

### Kernel crashes or runs out of memory
The VLE table has 30,000 rows (synthetic) or ~10 million rows (real OULAD). If running on the real dataset and memory is limited, add this after loading studentVle:
```python
studentVle = studentVle.sample(500_000, random_state=42)  # use a sample
```

### "FileNotFoundError" for figures in the report
The figures are generated by the notebooks into the `reports/` folder. Run all three notebooks first before opening the Word report.

---

*Project 1 | Data Preprocessing Module | HIDE Institute | April 2026*
*Dataset: OULAD (CC BY 4.0) — Open University, UK*
*LLM: Anthropic Claude (claude-sonnet-4-20250514)*
