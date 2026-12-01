# Pinterest Analytics: Daily Impressions Analysis
  
The goal of this project is to analyze daily Pinterest impressions over a 3-month period. The data was collected from a personal Pinterest account. 

Questions to consider: 
  Which dates had the highest impressions?  
  How do Pinterest impressions change over time?  
  What patterns can we identify in content performance?  
  What recommendations could improve Pinterest engagement?

## Project Overview
This project analyzes Pinterest Analytics data to
identify trends and patterns in daily impressions.

Using Python, I cleaned, processed, and analyzed
daily impression data over a three-month period.

## Objectives
- Examine daily Pinterest impressions.
- Compare monthly average performance.
- Identify the highest and lowest performing days.
- Analyze daily increases and decreases.
- Evaluate trends using linear regression.

## Tools & Technologies
- Python
- pandas
- Matplotlib
- scikit-learn
- Jupyter Notebook

## Data Cleaning
The original Pinterest CSV export required cleaning
and restructuring before analysis.

- Standardized date formats, handled missing URL/board fields, and removed duplicate pin entries.
- Restructured csv file to rename and organize impressions column
- Removed duplicate or blank pins, which brought the number of pins down from 91 to 89

Raw account exports containing proprietary URLs or campaign identifiers have been anonymized/excluded in `pinterest_daily__cleaned.csv`. 




## Analysis
- Exploratory Data Analysis
- Descriptive Statistics
- Monthly Performance Comparisons
- Linear Regression
- Daily Change Analysis
- Data Visualization

## Key Findings
- Median daily impressions were 168,556.
- The highest verified daily impressions were 197,853.
- The lowest verified daily impressions were 138,766.
- Linear regression showed an extremely weak
  relationship between time and daily impressions.

## Project Files
- `pinterest_cleaning_data.ipynb`: Analysis and Python code
- `pinterest_modeling (1).ipynb`: Modeling code
- `data/`: Cleaned dataset, if shareable
- `visualizations/`: Generated charts

## Repository Structure 
```text
├── data/
│   ├── raw/                  # Original Pinterest CSV exports (gitignored)
│   └── processed/            # Cleaned, anonymized 90-day dataset
├── notebooks/
│   ├── 01_cleaning_data.ipynb
│   ├── 02_eda_trends.ipynb
├──  figures/              # EDA charts
├── requirements.txt
└── README.md


## Conclusion
This project provided hands-on experience with
data cleaning, exploratory data analysis,
statistical analysis, and data visualization
using Python.
