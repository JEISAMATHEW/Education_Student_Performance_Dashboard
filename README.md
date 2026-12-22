# 🎓 Student Dropout Risk Analysis & Performance Dashboard

Student dropout risk analysis using Python (NumPy, Pandas, Matplotlib and Seaborn) on the records of 4,424 higher education students.

The project follows a practical data analysis workflow:

**Load Data → Clean Data → Analyse Performance → Classify Risk → Visualise → Build Dashboard → Generate Insights & Recommendations**

## 🏫 Industry

**Education — Higher Education and Learning Analytics**

## 💡 Business Problem

**Students at risk are identified late.**

Warning signs are spread across marks and fee records, so they are easy to miss. When problems are reviewed only after final results, a student may already have left.

This project explores these questions:

- What share of students drop out, graduate or remain enrolled?
- Which courses have the highest dropout rates?
- How is fee status related to dropout?
- Can first-semester results and fee status flag students who may need support?

## 🎯 Objective

Predict student dropout risk and present the results in a **Student Performance Dashboard**.

Risk is estimated with **fixed rules**, not a trained machine learning model.

## ✨ Key Features

- Data cleaning and validation with Pandas and NumPy.
- Course codes mapped to course names.
- Dropout, graduation and enrolment rates.
- Rule-based High, Medium and Low Risk classification.
- Five charts: outcome distribution, course dropout rates, risk composition, fee status and correlation heatmap.
- Combined dashboard with KPI gauges and a project summary, saved as a PNG image.

## 📊 Dataset

- **Source:** [UCI Machine Learning Repository — Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697)
- **File:** `data.csv` (semicolon-separated)
- **Records:** 4,424 students
- **Columns:** 36 features and 1 target
- **Licence:** CC BY 4.0

| Column used | Description |
|---|---|
| `Course` | Course code |
| `Admission grade` | Grade at admission (0–200) |
| `Age at enrollment` | Student's age when enrolled |
| `Tuition fees up to date` | 1 = yes, 0 = no |
| `Curricular units 1st sem (approved)` | Subjects passed in semester 1 |
| `Curricular units 2nd sem (approved)` | Subjects passed in semester 2 |
| `Curricular units 1st sem (grade)` | Semester 1 average grade (0–20) |
| `Curricular units 2nd sem (grade)` | Semester 2 average grade (0–20) |
| `Target` | Dropout, Enrolled or Graduate |

`Target` is recorded at the end of the normal course duration, so **Enrolled** means the student was still studying at that point.

**Citation:** Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). *Predict Students' Dropout and Academic Success* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89

## ⚖️ Risk Rules

The rules are applied in this order:

| Risk level | Condition |
|---|---|
| **High** | 2 or fewer subjects passed in semester 1, **or** semester 1 grade below 10, **or** fees not up to date |
| **Medium** | 5 or fewer subjects passed, **or** grade below 12 |
| **Low** | All other students |

## 📈 Key Insights

- **Outcomes:** 49.9% graduated, 32.1% dropped out and 17.9% were still enrolled.
- **Risk levels:** 1,258 students (28.4%) are High Risk, 1,554 Medium Risk and 1,612 Low Risk.
- **Actual dropout rate by risk level:** High 76.7%, Medium 21.6%, Low 7.5%.
- **Coverage:** the High Risk group contains 68% of all dropouts.
- **Fees:** the dropout rate is about 87% when fees are not up to date and 25% when they are.
- **Courses:** Equinculture (55%) and Informatics Engineering (54%) have high dropout rates. Biofuel Production Technologies is highest (67%) but has only 12 students.
- **Academic results:** semester grades and subjects passed are strongly related across the two semesters.

## ✅ Recommendations

- After each first semester, contact the students flagged High Risk.
- Offer fee plans to students with unpaid fees.
- Provide tutoring to students who pass few subjects.
- Review courses with high dropout rates, taking class size into account.
- Use risk flags only to offer support, never to penalise students.

## ⚠️ Limitations

- The rules were checked on the same data used to choose them, so they are not tested on unseen students.
- The data comes from one institution in Portugal and may not apply elsewhere.
- The dataset does not say when fee status was recorded.
- Students with no first-semester subjects are classed as High Risk.
- The analysis shows relationships, not the causes of dropout.

## 🛠️ Technology / Tools

- **Python 3**
- **NumPy** and **Pandas** — data cleaning and analysis
- **Matplotlib** and **Seaborn** — charts and dashboard
- **Jupyter Notebook**
- **Git & GitHub**

## 📁 Project Structure

```text
Education_Student_Performance_Dashboard/
│
├── analysis.ipynb
├── data.csv
├── student_dropout_risk_presentation.pptx
├── student_performance_dashboard.mp4
├── student_performance_dashboard.png
├── README.md
├── LICENSE
└── .gitignore
```

## 🖼️ Dashboard

![Student Performance Dashboard](https://github.com/JEISAMATHEW/Education_Student_Performance_Dashboard/blob/main/student_performance_dashboard.png?raw=true)

## ▶️ How to Run

1. Install [Anaconda](https://www.anaconda.com/download), or Python with Jupyter Notebook.
2. Clone or download this repository.
3. If needed, install the libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn notebook
   ```

4. Open `analysis.ipynb` in Jupyter Notebook.
5. Keep `data.csv` in the same folder.
6. Select **Run → Restart Kernel and Run All Cells**.

The notebook saves the dashboard as `student_performance_dashboard.png`.

## 🚀 Future Enhancements

- Export a list of High Risk students for counsellors.
- Add input checks and error handling.
- Train a machine learning model and test it on unseen data.
- Build an interactive dashboard.

---

**Project:** Student Dropout Risk Analysis & Performance Dashboard  
**Author:** Jeisa Mathew  
**Repository:** [Education_Student_Performance_Dashboard](https://github.com/JEISAMATHEW/Education_Student_Performance_Dashboard)
