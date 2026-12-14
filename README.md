# CSIT212 Mini-Project: Regression Analysis

**Generative AI Use, Learning Confidence, & Academic Performance**

- **Author:** ALEGARBES, DUFF DAREN P.
- **Course and Section:** CSIT212 - F1
- **Sampling seed (last three digits of ID):** 793

**Research question:** Are students' generative-AI study habits and confidence levels linearly associated with their midterm exam performance?

## Files

| File | Description |
|---|---|
| `Alegarbes_LinearRegression.ipynb` | Completed notebook (Parts A–H), executed top to bottom |
| `Alegarbes_Dataset.csv` | Cleaned 30-student sample with encoded columns (dummies, `confidence`) |
| `my_sample.csv` | Personal 30-student sample drawn in Part A (`random_state = 793`) |
| `record_data.xlsx` | Original dataset (305 students) used only in Part A |
| `README.txt` | Data dictionary provided with the assignment |

## How to reproduce

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn openpyxl jupyter
jupyter notebook Alegarbes_LinearRegression.ipynb   # Kernel → Restart & Run All
```

Keep `record_data.xlsx` in the same folder as the notebook.
