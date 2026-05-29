## Exploratory Data Analysis Project: What is Influencing Mental Wellbeing?
A personal project demonstrating side-by-side analyses on a dataset containing 500 rows of mental health diagnoses, treatment plans, and outcomes through Excel formulas and Python scripting

## 📊 Project Overview
This repository features side-by-side exploratory analyses comparing spreadsheet and scripting workflows:

* Excel: Built a proportional odds logistic regression model utilizing the Solver add-in to maximize the log-likelihood function.
* Python: Executed an identical proportional odds logistic regression model and produced data visualizations.

The core objective was to determine if demographic, behavioral, or treatment factors hold statistically significant predictive power over mental health outcomes.

## 📁 Repository Structure
<pre> 
The project is organized into the following directory structure to compare both analytical tools efficiently:
├── 📂 data/
│   └── mental_health_diagnosis_treatment_dataset.csv      # The original dataset used by both tools
├── 📂 excel_analysis/
│   ├── project_1_ex1.xlsx                                 # Original Excel workbook with manual formulas
│   └── project_1_ex2.xlsx                                 # Excel workbook featuring final Solver setups
├── 📂 python_analysis/
│   └── project_1_py.ipynb                                 # Jupyter Notebook handling data processing, modeling, and visualization
├── 📂 reports/
│   ├── report_excel analysis_project_1.pdf                # Final PDF report covering the Excel workflow and findings
│   └── report_python analysis_project_1.pdf               # Final PDF report covering the Python workflow and findings
└── 📄 README.md                                           # Project documentation and summary (this file)
</pre>

## 🛠️ Technologies Used
* Microsoft Excel: Solver Add-in, Data Analysis Toolpak
* Python 3.x: pandas, numpy, scipy, matplotlib, seaborn, statsmodels

## 🔍 Features Analyzed
The dataset contains 500 records tracking the following variables:
* Demographics: Age, Gender
* Clinical Factors: Diagnosis, Medication, Therapy Type
* Behavioral Metrics: Sleep Quality (Scale 1–10), Physical Activity (Hours/Week)
* Target Variable: Patient Outcome

## 📈 Key Insights & Results
* Cross-Tool Validation: Both Excel's Solver and Python's statsmodels yielded matching coefficients, proving mathematical consistency across both platforms.
* Exploratory Outcomes: The proportional odds logistic regression revealed that none of the tracked variables (including sleep, activity, or therapy type), including the interaction, had a statistically significant impact on the final outcome.
* Workflow Efficiency: While the statistical conclusions were identical, the Python allowed for faster model building and the iterative plotting using Seaborn.

## 🚀 Getting Started
## Prerequisites
To execute the Python analysis, make sure you have Python 3.x installed along with the required libraries:
* pandas
* numpy
* scipy
* matplotlib
* seaborn
* statsmodels

## Execution Steps
1. Download the Files: Download or clone this repository directly from GitHub to your local machine.
2. Install Dependencies: Open your terminal or command prompt and install the required Python libraries listed above.
3. Run Python Analysis: Execute project_1_py.ipynb within your environment to view the statistical summary and generate the visualization plots.
4. View Excel Model: Open project_1_ex1.xlsx and project_1_ex2.xlsx in Microsoft Excel to inspect the manual log-likelihood equations and Solver parameters.

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
