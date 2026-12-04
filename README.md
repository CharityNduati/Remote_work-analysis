# 📊 Post-COVID Remote Work Preferences Analysis

An exploratory data analysis (EDA) project examining preferred post-COVID remote work shares across various industry sectors using 2021 survey data.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📌 Overview

The COVID-19 pandemic fundamentally reshaped workplace norms and employee expectations regarding flexibility. This project analyzes industry-level survey data (`df_industry.csv`) to identify which sectors exhibit the highest employee preference for remote work arrangements in a post-pandemic environment.

### Key Objectives
* **Clean & Prepare:** Standardize industry naming conventions, remove metadata artifacts, and handle missing values.
* **Aggregate & Rank:** Calculate mean preferred post-COVID remote work shares across distinct industry sectors.
* **Visualize:** Highlight the top 6 industries driving the remote-first workplace transition.

---

## 🛠️ Tech Stack & Dependencies

* **Python 3.x**
* **Pandas:** Data manipulation, cleaning, grouping, and aggregation.
* **NumPy:** Numerical operations and missing value handling.
* **Matplotlib:** Data visualization and chart styling.

---

## 📂 Repository Structure

```text
├── data/
│   └── df_industry.csv              # Raw industry survey dataset
├── notebooks/
│   └── remote_work_analysis.ipynb   # Main Jupyter Notebook with EDA & plots
├── REPORT.md                        # Detailed analytical findings & insights
└── README.md                        # Project documentation
```

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/post-covid-remote-work-analysis.git
   cd post-covid-remote-work-analysis
   ```

2. **Install required packages:**
   ```bash
   pip install pandas numpy matplotlib
   ```

3. **Run the analysis:**
   Launch Jupyter Notebook or JupyterLab and open the main analysis file:
   ```bash
   jupyter notebook
   ```

---

## 📈 Summary of Findings

Analysis of the top 6 industries reveals a strong correlation between digital/knowledge-based workflows and high remote work preference:

| Rank | Industry Sector | Mean Preferred Remote Share (%) |
| :--- | :--- | :---: |
| **1** | **Information** | **62.14%** |
| **2** | **Finance & Insurance** | **57.99%** |
| **3** | **Professional & Business Services** | **54.17%** |
| **4** | **Other** | **42.73%** |
| **5** | **Education** | **40.53%** |
| **6** | **Manufacturing** | **32.73%** |

*For deeper statistical context and methodology details, see [`REPORT.md`](./REPORT.md).*