# 📊 Exploratory Data Analysis of Student Performance Database

A complete B.E./B.Tech mini-project performing Exploratory Data Analysis (EDA)
on a synthetic-but-realistic student performance dataset (5,200+ records, 29
columns) using Python.

## 🎯 Project Overview

This project analyzes student academic and behavioral data to uncover
relationships between attendance, study habits, marks, CGPA, skills, and
placement outcomes — and validates the key findings with formal statistical
hypothesis tests (t-test, chi-square, ANOVA, correlation).

## 📁 Repository Structure

```
EDA_Student_Project/
│
├── student_database.csv          # Raw synthetic dataset (5,200+ rows, 29 cols)
├── EDA_Student_Project.ipynb     # Full analysis notebook (Colab/Jupyter ready)
├── README.md                     # This file
├── requirements.txt              # Python dependencies
├── images/                       # Sample exported chart images
│   ├── correlation_heatmap.png
│   ├── cgpa_distribution.png
│   ├── attendance_analysis.png
│   └── placement_dashboard.png
└── report.pdf                    # Printable summary report
```

## 🧠 What the Notebook Covers

1. **Import Libraries** — NumPy, Pandas, Matplotlib, Seaborn, Plotly, SciPy
2. **Load Dataset** — shape, head/tail, info, dtypes
3. **Data Cleaning** — missing values, duplicates, dtype fixes, IQR-based outlier treatment
4. **Descriptive Statistics** — mean, median, mode, variance, std dev, percentiles, skew, kurtosis, correlation
5. **Univariate Analysis** — histograms, countplots, pie charts, KDE, boxplots, violin plots
6. **Bivariate Analysis** — scatter, line, grouped bar, heatmap, pairplot, department boxplots
7. **Multivariate Analysis** — correlation heatmap, 3D scatter, bubble chart, KMeans clustering, treemap, sunburst
8. **Feature Engineering** — Grade, Performance Category, Attendance Category, CGPA Classification, At-Risk flag
9. **Performance Insights** — department rankings, gender comparison, placement/scholarship/hostel analysis
10. **Statistical Analysis** — T-Test, Chi-Square, ANOVA, Pearson correlation test, hypothesis testing
11. **Interactive Dashboard** — Plotly dashboard with department/gender/semester/placement/scholarship filters
12. **25 Key Insights**, a **Conclusion**, and **17 Recommendations**

## ▶️ How to Run

### Option A — Google Colab (recommended, zero setup)
1. Go to [colab.research.google.com](https://colab.research.google.com)
2. `File → Upload Notebook` → select `EDA_Student_Project.ipynb`
3. Upload `student_database.csv` to the Colab session (left sidebar → Files → Upload),
   or mount Google Drive and place it in the same folder.
4. Run all cells: `Runtime → Run all`. All required libraries (Pandas, Plotly,
   Seaborn, SciPy, scikit-learn) are pre-installed in Colab.

### Option B — Local Jupyter Notebook
```bash
git clone <your-repo-url>
cd EDA_Student_Project
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook EDA_Student_Project.ipynb
```
Then run all cells top to bottom (`Kernel → Restart & Run All`).

## 📦 Requirements
See `requirements.txt`. Core libraries: `pandas`, `numpy`, `matplotlib`,
`seaborn`, `plotly`, `scipy`, `scikit-learn`, `jupyter`.

## 📈 Dataset Description

| Column | Description |
|---|---|
| Student_ID | Unique student identifier |
| Name, Gender, Age | Demographics |
| Department, Year, Semester, Section | Academic enrollment info |
| Attendance_Percentage | % classes attended |
| Study_Hours_Per_Day | Average self-study hours |
| Assignment_Score, Internal_Marks, External_Marks, Final_Marks | Assessment scores |
| CGPA, Backlogs | Overall academic standing |
| Scholarship, Family_Income | Socio-economic info |
| Hosteller_DayScholar, Internet_Access | Living/access conditions |
| Extra_Curricular | Co-curricular participation |
| Placement_Status, Internship_Count | Career outcomes |
| Programming_Skills, Communication_Skills | Self/rated skill scores (1-10) |
| City, State | Location |
| Graduation_Status, Pass_Fail | Final outcome flags |

> **Note:** This dataset is synthetically generated with realistic statistical
> relationships (e.g., study hours → marks, attendance → CGPA, skills →
> placement) for educational/mini-project purposes. It does not represent
> real students.

## ✅ Notebook Reproducibility
The notebook runs top-to-bottom without errors in both Google Colab and a
standard local Jupyter environment with `requirements.txt` installed.

## 📄 License
Free to use and adapt for academic/educational purposes.
