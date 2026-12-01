# Task 1: Exploratory Data Analysis on Titanic Dataset

**Synent Technologies Internship — Data Science Track**
**Author:** MD. Saif Siam

## Problem Statement

The Titanic sank in 1912 and many passengers did not survive. This project asks a
simple question: **who survived, and why?** We explore the passenger data to find
which factors — passenger class, gender, age, fare — are linked to survival, and we
present the findings with charts and clear insights.

## Dataset Details

- **Source:** Kaggle Titanic dataset (`titanic.csv` in this folder)
- **Rows:** 891 passengers (one row per passenger)
- **Columns:** PassengerId, Survived (1 = survived, 0 = did not survive), Pclass
  (1 = first class, 2 = second, 3 = third), Name, Sex, Age, SibSp (siblings/spouses
  aboard), Parch (parents/children aboard), Ticket, Fare, Cabin, Embarked
  (port: S = Southampton, C = Cherbourg, Q = Queenstown)
- **Missing values before cleaning:**
  - Age: 177 missing
  - Cabin: 687 missing (77% of rows)
  - Embarked: 2 missing
  - All other columns: 0 missing
- **Duplicates:** 0

## Approach

1. **Load the data** with Pandas and look at its shape, first rows, column types
   and summary numbers.
2. **Clean the data:**
   - Fill missing `Age` with the median age (28 years).
   - Drop the `Cabin` column — 77% missing is too much to fix, and it is not
     needed for our questions.
   - Fill the 2 missing `Embarked` values with the most common port (S).
   - Check for duplicate rows (none found). After cleaning, 0 missing values remain.
3. **Study passenger demographics:** gender, class and age distributions.
4. **Analyse survival:** overall survival rate, then survival by class, by gender,
   by age group (Child 0–12, Teen 13–18, Young Adult 19–30, Adult 31–50,
   Senior 51+) and by fare. Also a correlation check of numbers against survival.
5. **Visualise:** 7 charts made with Matplotlib and Seaborn, saved in `charts/`
   and shown in the notebook.

## Results

- **Overall survival rate: 38.38%** — 342 of 891 passengers survived.
- **Class mattered a lot:** 1st class 62.96%, 2nd class 47.28%, 3rd class 24.24%.
- **Gender mattered the most:** women survived at 74.20%, men at only 18.89%.
  1st class women survived at 96.81%, while 3rd class men survived at only 13.54%.
- **Children had the best chance by age:** children (0–12) survived at 57.97%;
  young adults (19–30) had the lowest rate at 33.11%; seniors (51+) at 34.38%.
- **Passengers who paid more survived more:** survivors paid a median fare of
  $26.00 vs $10.50 for non-survivors (mean $48.40 vs $22.12).
- **Most passengers were 3rd class men:** 577 men vs 314 women; 491 passengers
  (more than half) travelled in 3rd class; average age 29.4 years.
- **Conclusion:** survival was not luck alone — it depended strongly on gender,
  passenger class and fare, i.e. on who you were and how much you could pay.

## How to Run

```bash
# 1. Go to the project folder
cd task1-titanic-eda

# 2. Create a virtual environment and install the libraries
python3 -m venv .venv
.venv/bin/pip install pandas matplotlib seaborn nbformat jupyter_client ipykernel nbconvert

# 3. Open the notebook (JupyterLab / Jupyter Notebook / VS Code)
.venv/bin/jupyter notebook titanic_eda.ipynb

# Or run it from the terminal and save the outputs:
.venv/bin/python -m nbconvert --to notebook --execute titanic_eda.ipynb \
    --output titanic_eda.ipynb --allow-errors
```

## Files

- `titanic_eda.ipynb` — the full analysis notebook (executed, with all outputs)
- `titanic.csv` — the Titanic dataset from Kaggle (891 rows)
- `README.md` — this file
- `charts/` — the 7 charts from the notebook:
  - `passenger_class_count.png` — passengers by class
  - `age_distribution.png` — age distribution
  - `survival_by_class.png` — survival rate by class
  - `survival_by_gender.png` — survival rate by gender
  - `survival_by_age_group.png` — survival rate by age group
  - `fare_by_survival.png` — fare of survivors vs non-survivors
  - `correlation_heatmap.png` — correlation of numbers with survival
- `build_notebook.py` — the script that builds the notebook file
