# Project 01: Exploratory Data Analysis (EDA) on the Titanic Dataset

Exploratory Data Analysis (EDA) on the Titanic passenger dataset using Python, Pandas, NumPy, Matplotlib, and Seaborn to inspect, clean, analyze, and visualize passenger survival patterns across gender, passenger class, and age groups.

## Research Questions & Key Findings

1. **Did women have a higher survival rate than men?**
   - **Yes.** Female passengers had an approximate survival rate of **74.20%**, compared with **18.89%** for male passengers.
2. **Did passenger class affect survival chances?**
   - **Yes.** Survival rates differed substantially across passenger classes:
     - **First Class:** 62.96%
     - **Second Class:** 47.28%
     - **Third Class:** 24.24%
3. **How did passenger age relate to survival?**
   - Survival rates varied across age groups, with children generally showing better survival outcomes than many adult age groups.

> **Note:** These are descriptive findings from the observed Titanic dataset showing associations rather than causal proof.

## Tools & Libraries

- Python 3.10+
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Repository Contents

- `Project_01_Titanic_EDA.ipynb` — Main EDA Jupyter Notebook (data loading, inspection, missing-value cleaning, grouping/aggregation, visualizations, and findings)
- `Titanic_EDA_Project_01.ipynb` — Alternate EDA notebook following the Project 01 guide
- `Titanic-Dataset.csv` — Titanic passenger dataset
- `test.csv` — Test dataset split
- `gender_submission.csv` — Sample gender-based submission file
- `Project_Summary.pdf` — Concise project summary report
- `project-1-guide.pdf` — Project 01 learner guide

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/hariomgupta2596-source/Project_01_Titanic.git
   cd Project_01_Titanic
   ```
2. Install the required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook Project_01_Titanic_EDA.ipynb
   ```
