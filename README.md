# Assigment_3
# Smoking Data Analysis (AI-assisted)

This project analyzes a health dataset to compute percentages of smokers overall, by men, or by groups.

## Features
- Compute percent of men who smoke (assignment requirement).
- Compute percent of smokers overall.
- Compute percent by group (e.g., by sex).
- Robust error handling (missing files, columns, or divide-by-zero).

## Usage
```bash
python analyze_smoking.py --file "smoking_health_data_final (1).csv" --question percent_men_smoke
python analyze_smoking.py --file "smoking_health_data_final (1).csv" --question overall_percent_smoke
python analyze_smoking.py --file "smoking_health_data_final (1).csv" --question percent_by_group --group sex
