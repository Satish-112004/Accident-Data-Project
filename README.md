🚦 Road Accident Data Analysis (India, 2017–2018)
A data analysis project exploring road accident trends across different neighborhood types in India using the official Road Accidents 2018 – Table 3.4 dataset. The project covers data cleaning, exploratory data analysis (EDA), outlier detection, correlation analysis, and feature engineering.

📁 Project Structure
├── Accident_Data_Project-2.ipynb   # Main Jupyter Notebook
├── Road-Accidents-2018-Table-3.4.csv  # Raw input dataset
├── accidents_engineered.csv        # Final engineered dataset (output)
└── README.md

📊 Dataset Overview
PropertyDetailsSourceRoad Accidents in India – 2018 (Table 3.4)Raw Shape11 rows × 10 columnsClean Shape6 rows × 10 columnsFinal Shape6 rows × 17 columns (after feature engineering)
Columns in Raw Data

Type of Neighborhood — Area category (Residential, Institutional, Market/Commercial, Open Area, Others, Total)
Total Accidents - 2017 / 2018 — Count of accidents per neighborhood type
Total Accidents - % Age change — Year-over-year % change
Persons Killed - 2017 / 2018 — Fatality counts
Persons Killed - % Age change
Persons Injured - 2017 / 2018 — Injury counts
Persons Injured - % Age change


🔧 Tech Stack
LibraryPurposepandasData loading, cleaning, manipulationnumpyNumerical operationsmatplotlibBar charts and visualizationsseabornCorrelation heatmapscipyStatistical supportscikit-learnLabel encoding for ML readiness

🔄 Project Workflow
Phase 1 — Load & Clean

Loaded the CSV and inspected shape: 11 rows × 10 columns
Found 5 null values in percentage change columns (these belonged to the Share in Total summary row)
Dropped the Share in Total row → clean shape: 6 rows × 10 columns, zero nulls

Phase 2 — Visualisation
Three bar charts comparing 2017 vs 2018 across all neighborhood types:

Total Accidents Comparison
Persons Killed Comparison
Persons Injured Comparison

Phase 3 — EDA

Descriptive Statistics — Mean total accidents ~1.55 lakh; high standard deviation due to the "Total" aggregate row
Correlation Matrix — Strong positive correlations among all three 2018 metrics (accidents, killed, injured)

Phase 4 — Outlier Detection

Visual (Box plots) — Side-by-side box plots for all three 2018 metrics
Mathematical (IQR Rule) for Total Accidents - 2018:

Q1 = 66,606 | Q3 = 1,85,395 | IQR = 1,18,788
Fence: −1,11,576 to 3,63,577
Outlier detected: Total row with 4,67,044 accidents (expected — it's the aggregate)



Phase 5 — Feature Engineering
7 new features were engineered:
FeatureFormulaFatality_Rate_2017(Killed 2017 / Accidents 2017) × 100Fatality_Rate_2018(Killed 2018 / Accidents 2018) × 100Fatality_Rate_ChangeFatality_Rate_2018 − Fatality_Rate_2017Injury_Rate_2017(Injured 2017 / Accidents 2017) × 100Injury_Rate_2018(Injured 2018 / Accidents 2018) × 100Injury_Rate_ChangeInjury_Rate_2018 − Injury_Rate_2017Area_LabelLabel-encoded Type of Neighborhood (for ML use)
Phase 6 — Export

Final engineered dataset saved as accidents_engineered.csv (6 rows × 17 columns)


📌 Key Findings

Residential Areas saw the highest fatality rate increase between 2017 and 2018 (+2.72 percentage points)
Open Areas had the highest injury rate in 2018 at 103.5% (more injuries than accidents, implying multiple injuries per crash)
Market/Commercial Areas showed a slight improvement in both fatality and injury rates
All three 2018 metrics (accidents, fatalities, injuries) are strongly correlated, as expected
The "Total" row is a statistical outlier but is structurally expected and excluded from deeper analysis


🚀 Getting Started
Prerequisites
bashpip install pandas numpy matplotlib seaborn scipy scikit-learn
Run the Notebook
bashjupyter notebook Accident_Data_Project-2.ipynb
Make sure Road-Accidents-2018-Table-3.4.csv is in the same directory as the notebook.

📂 Output
After running all cells, a cleaned and feature-engineered CSV file will be generated:
accidents_engineered.csv
This file is ML-ready with encoded labels and derived rate features.

📜 License
This project is for educational and analytical purposes. The dataset is sourced from official Indian road accident statistics (Ministry of Road Transport & Highways, 2018)
