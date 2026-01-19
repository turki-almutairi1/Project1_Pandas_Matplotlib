# Bike Share Case Study – Google Data Analytics Certificate

## Overview

This project is a data analysis cap stone completed as part of the **Google Data Analytics Professional Certificate**. The analysis focuses on bike ride data from a **fictional bike-sharing company**, with the objective of understanding usage patterns and behavioral differences between different types of riders.

The project demonstrates a complete data analysis workflow: data cleaning, feature engineering, exploratory analysis, and visualization using Python.

---

## Dataset

* **Provider:** Google (Google Data Analytics Professional Certificate)
* **Company:** Fictional bike-sharing company
* **Format:** Monthly CSV files
* **Description:** Each file contains detailed information about individual bike rides, including start/end times, station details, and rider type.

The raw data is kept unchanged to preserve data integrity and reproducibility.

---

## Tools & Libraries

The analysis was performed using the following Python libraries:

* **Pandas** – data cleaning, transformation, and aggregation
* **NumPy** – numerical operations and array handling
* **Matplotlib** – data visualization

All work was done using **Jupyter Notebooks**.

---

## Project Structure

```
CASE STUDY 1/
│
├── raw_data/            # Original CSV files provided by Google
├── clean_data/          # Cleaned and processed dataset
│   └── rides_df.csv
│
├── visualization/       # Final visual outputs
│   └── dashboard.png
│
├── cleaning.ipynb       # Data cleaning and feature engineering steps
├── analysis.ipynb       # Exploratory analysis and visualizations
└── README.md
```

---

## Data Cleaning

The `cleaning.ipynb` notebook includes the following steps:

* Merging multiple monthly CSV files into a single dataset
* Parsing and validating date and time columns
* Creating new features such as ride length, day of week, and month
* Handling missing and invalid values
* Removing records that do not meet analysis criteria

The cleaned dataset is saved for reuse in the analysis phase.

---

## Analysis & Visualizations

The `analysis.ipynb` notebook explores:

* Differences in ride duration between rider types
* Daily and monthly usage trends
* Popular stations and usage patterns
* Seasonal changes in rider behavior

Key findings are summarized visually in `dashboard.png`.

---

## Key Insights

* Certain rider types tend to take longer rides on average
* Usage patterns vary significantly by time of year
* Rider behavior shows clear differences across days of the week

---

## How to Run This Project

1. Clone the repository
2. Ensure Python 3 is installed
3. Install required libraries:

   ```bash
   pip install pandas numpy matplotlib
   ```
4. Run the notebooks in order:

   * `cleaning.ipynb`
   * `analysis.ipynb`

---

## Notes

* This project is for educational purposes as part of the Google Data Analytics Certificate.
* The company and scenario are fictional, but the analysis workflow reflects real-world data practices.

---

## Author

Turki Almutairi
