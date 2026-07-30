# Healthcare Utilization Analysis

## Project Overview

This project analyzes synthetic Electronic Health Record (EHR) data to identify healthcare utilization patterns across patients. Using Python and data analysis techniques, the project explores encounter frequency, patient demographics, and healthcare usage trends to uncover insights that could support healthcare resource planning and population health management.

---

## Business Problem

Healthcare organizations must understand how patients utilize healthcare services to improve care coordination, allocate resources efficiently, and identify individuals with high healthcare utilization.

This analysis examines patient encounter data to better understand utilization patterns and demographic characteristics associated with frequent healthcare use.

---

## Dataset

- Synthetic Electronic Health Record (EHR) dataset generated using **Synthea**
- Multiple healthcare tables including patient demographics and encounters
- Approximately 1,100+ patients

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Analysis Performed

- Data cleaning and preprocessing
- Healthcare encounter distribution
- Descriptive statistics
- Patient age calculation
- Top 10 highest-utilization patients
- Demographic analysis (Gender, Race, Ethnicity)
- Data visualization
- Healthcare utilization insights

---

## Key Findings

- Healthcare encounters are highly right-skewed, with most patients having relatively few encounters.
- A small number of patients account for a disproportionately large share of healthcare utilization.
- The average patient had approximately **45.6 healthcare encounters**, while the median was **27**, indicating a non-uniform distribution.
- High-utilization patients may benefit from targeted care management and early intervention strategies.

---

## Project Structure

```
healthcare-utilization-analysis/
│
├── images/
├── README.md
└── ehr-healthcare-utilization-analysis.ipynb
```

---

## Sample Visualizations

### Distribution of Healthcare Encounters

![Healthcare Encounter Distribution](images/encounter_distribution.png)

### Top 10 Patients by Healthcare Encounters

![Top Patients](images/top_patients.png)

### Age Distribution of Top Patients

![Patient Age Distribution](images/patient_age_distribution.png)

---

## Future Improvements

- Build an interactive Power BI dashboard
- Explore utilization by medical conditions and diagnoses
- Analyze healthcare costs by encounter type
- Develop predictive models for identifying high-utilization patients

---

## Author

**Viniciah St. Julien**

- LinkedIn: www.linkedin.com/in/viniciah-st-julien-1b5142287
- GitHub: github.com/ViniciahS
