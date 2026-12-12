# Healthcare Appointment No-Show Data Analytics

## Project Overview

This end-to-end healthcare data analytics project examines medical appointment attendance to identify patterns associated with patients missing scheduled appointments. It covers data ingestion, cleaning, feature engineering, descriptive and diagnostic analysis, visualization, baseline machine learning and dataset export for dashboard development.

Developed for **JIE33104 – Big Data in Practice II**.

## Objectives

- Clean and preprocess medical appointment records.
- Identify attendance patterns across demographic, scheduling and medical variables.
- Investigate associations between waiting time, SMS reminders and appointment no-shows.
- Develop a baseline Logistic Regression classification model.
- Prepare a cleaned dataset for interactive business intelligence dashboards.

## Dataset

- Dataset: Medical Appointment No Shows
- Input file: `noshowappointments.csv`
- Original records: 110,527
- Cleaned records: 110,521
- Appointment period: April–June 2016

The dataset includes patient demographics, appointment scheduling information, neighbourhoods, medical conditions, SMS reminder status and appointment attendance.

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Project Workflow

1. **Data ingestion:** Upload the CSV, inspect its structure and review data types.
2. **Data cleaning:** Check missing values and duplicates, standardize column names and text, remove invalid ages and waiting times, and exclude identifiers from analysis.
3. **Feature engineering:** Derive waiting days, appointment month, weekday, age groups, waiting-time categories, binary handicap status and no-show flag.
4. **Exploratory data analysis:** Examine attendance by age, gender, SMS status, waiting time, month, neighbourhood and medical conditions.
5. **Visualization:** Generate charts showing attendance counts and no-show rates by age group and waiting time.
6. **Machine learning:** Train and evaluate a baseline Logistic Regression classifier using an 80:20 stratified split, one-hot encoding and standard scaling.
7. **Data export:** Export the cleaned dataset for dashboard development.

## Key Findings

| Metric | Result |
|---|---:|
| Cleaned appointments | 110,521 |
| Attended appointments | 88,207 |
| Missed appointments | 22,314 |
| Attendance rate | 79.81% |
| No-show rate | 20.19% |

### Waiting Time

| Waiting time | No-show rate |
|---|---:|
| Same day | 4.65% |
| 1–7 days | 24.15% |
| 8–14 days | 30.47% |
| 15–30 days | 32.59% |
| More than 30 days | 33.00% |

- Longer waiting times were associated with higher no-show rates.
- Teenagers had the highest no-show rate among the defined age groups (26.05%), while seniors had the lowest (15.21%).
- Appointments with SMS reminders had a no-show rate of 27.57%, compared with 16.70% without SMS. This association does not establish that reminders cause missed appointments.
- Santos Dumont had the highest no-show rate (28.92%) among neighbourhoods with at least 500 appointments.

## Machine Learning

A baseline Logistic Regression model predicts whether an appointment will be missed.

| Evaluation metric | Result |
|---|---:|
| Test accuracy | 79.61% |
| No-show precision | 38% |
| No-show recall | 2% |
| No-show F1-score | 3% |

Confusion matrix (rows: actual; columns: predicted):

| | Attended | No-show |
|---|---:|---:|
| Attended | 17,526 | 116 |
| No-show | 4,392 | 71 |

The model performs poorly at identifying missed appointments despite its overall accuracy. Its accuracy is slightly below the majority-class baseline of approximately 79.81%. Future improvements could include class weighting, threshold tuning and evaluation using precision-recall metrics.

## How to Run

1. Open `healthcare_no_show_big_data_workflow.ipynb` in Google Colab.
2. Obtain the Medical Appointment No Shows dataset and save it as `noshowappointments.csv`.
3. Run the notebook cells in order and upload the dataset when prompted.
4. Review the analysis, charts and classification results.
5. Download the exported cleaned dataset.

For local Jupyter execution, install the dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn
```

Replace the Google Colab-specific Drive mounting, upload and download cells with local file handling, such as `pd.read_csv('noshowappointments.csv')`.

## Repository Structure

```text
healthcare-no-show-data-analytics/
├── healthcare_no_show_big_data_workflow.ipynb
├── README.md
└── cleaned_healthcare_no_show_dataset.csv  # Generated after execution
```

## Dashboard Integration

The exported CSV is suitable for further visualization in Power BI, Tableau or Looker Studio. The notebook prepares the dataset but does not include a completed interactive dashboard.

## Limitations and Future Improvements

- The analysis identifies associations, not causal relationships.
- The classification model has low recall for missed appointments.
- The medical condition summary could be improved by standardizing the group-value column before combining tables.
- The dataset covers a limited historical period.
- The workflow uses Pandas rather than a distributed big data processing framework.

This project is intended for academic and educational purposes, not clinical decision-making.
