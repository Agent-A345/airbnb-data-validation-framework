# 🏠 Airbnb Data Validation Framework

A production-style, automated data validation framework built on the [Airbnb Open Dataset](https://www.kaggle.com/datasets/arianazmoudeh/airbnbopendata). The entire pipeline lives in a single Jupyter Notebook and covers schema checks, null thresholds, range rules, category validation, duplicate detection, a data quality score, and a self-contained HTML report.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Notebook Sections](#notebook-sections)
- [Sample Output](#sample-output)
- [Tech Stack](#tech-stack)
- [License](#license)

---

## 🔍 Overview

Instead of just cleaning data, this framework:

1. Loads the raw CSV dataset
2. Applies a configurable set of validation rules via a custom Rule Engine
3. Produces a per-rule PASS/FAIL report with severity levels
4. Computes an overall Data Quality Score (0-100)
5. Exports a self-contained HTML validation report with embedded charts

---

## ✨ Features

| Feature | Details |
|---|---|
| ✅ Schema Validation | Required columns, dtype checks |
| 🔢 Null Threshold Checks | Configurable max null% per column |
| 📏 Range Validation | Price, review rate, availability, lat/long, construction year |
| 🗂️ Category Validation | Room type, cancellation policy, borough names (flags typos) |
| 📅 Date Validation | Parseable dates, future date detection |
| 🔁 Duplicate Detection | Full-row and primary-key duplicates |
| ⚙️ Rule Engine | Plug-in architecture, add rules without touching core logic |
| 🟢🟡🔴 Severity Levels | Low / Medium / Critical per rule |
| 🪲 Error Log | Row-level table: row index, column, rule, description |
| 📊 Quality Score | Weighted 4-component score (missing values, duplicates, schema, rule pass rate) |
| 📈 Dashboard Charts | Pie chart (pass/fail split) + horizontal bar chart (pass% per rule) |
| 🔧 Auto-Fix Suggestions | Specific remediation advice for every failed rule |
| 🌐 HTML Report | Self-contained report with embedded charts, summary table, error log, and recommendations |

---

## 📁 Project Structure

```
airbnb-data-validation-framework/
├── Airbnb_Data_Validation_Framework.ipynb   # Main notebook (run this)
├── Airbnb_Open_Data.csv                     # Source dataset (download from Kaggle)
└── README.md
```

---

## 🚀 Getting Started

### Option 1: Google Colab (Recommended)

1. Upload `Airbnb_Data_Validation_Framework.ipynb` to [Google Colab](https://colab.research.google.com/)
2. Upload `Airbnb_Open_Data.csv` to the Colab session (`/content/`)
3. Run all cells (`Runtime > Run all`)

### Option 2: Local Jupyter

```bash
git clone https://github.com/your-username/airbnb-data-validation-framework.git
cd airbnb-data-validation-framework
pip install pandas numpy matplotlib seaborn jinja2 jupyter
jupyter notebook Airbnb_Data_Validation_Framework.ipynb
```

> Download the dataset from Kaggle and place `Airbnb_Open_Data.csv` in the same directory, then update `CSV_PATH` in Cell 4 accordingly.

---

## 📓 Notebook Sections

| Section | Description |
|---|---|
| 1. Imports and Setup | Libraries, icon constants, display config |
| 2. Rule Engine | `RuleEngine` and `ValidationResult` classes |
| 3. Validation Functions | Factory functions for null, range, category, regex, date rules |
| 4. Load Dataset | CSV ingestion, dtype inference, null summary |
| 5. Run Validations | Schema + duplicate + null threshold + 17 row-level rules |
| 6. Validation Summary and Dashboard | Summary table, pie chart, rule-wise bar chart |
| 7. Error Log and Severity | Flat error table with 🟢🟡🔴 severity breakdown |
| 8. Data Quality Score | Weighted score + gauge chart |
| 9. Rule-wise Pass Rates | Sorted pass% table per rule |
| 10. Auto-Fix Suggestions | Actionable remediation per failed rule |
| 11. HTML Report Generation | Jinja2-rendered self-contained HTML report |

---

## 📊 Sample Output

```
================================================
  VALIDATION DASHBOARD
================================================
  Rules Checked  :  30
  Passed         :  18
  Failed         :  12
  Warnings       :   0
================================================

  Rule                              Pass %   Result
  Price > 0                         99.8%    ✅
  Neighbourhood Group Category      99.7%    ❌
  Review Rate 1-5                   98.4%    ❌
  Last Review Date Valid           100.0%    ✅
  ...

================================================
  Overall Quality Score  :  87.4 / 100
================================================
```

---

## 🛠️ Tech Stack

- **Python 3.10+**
- **pandas** - data loading and manipulation
- **numpy** - numeric operations
- **matplotlib / seaborn** - charts and visualizations
- **jinja2** - HTML report templating
- **re** - regex-based format validation
- **IPython.display** - rich in-notebook rendering

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
