# AI Life in Pakistan 🇵🇰🤖

A small data project exploring how Pakistani students are using AI tools in daily academic life.

## Overview

This repository contains:

- A dataset of student responses related to AI usage in Pakistan.
- A dashboard image preview.
- A README describing project purpose and how to use the data.

The goal is to provide a simple, accessible starting point for analysis, visualization, and discussion around AI adoption in education.

## Repository Contents

- `AI_Student_Life_Pakistan_2026.csv` — Core dataset.
- `Ai in pakistan dashboard.jfif` — Dashboard snapshot/visual preview.
- `README.md` — Project documentation.

## Suggested Analysis Questions

You can use the dataset to explore questions like:

1. Which AI tools are most used by students?
2. How often do students use AI for study tasks?
3. Does AI use correlate with confidence, productivity, or grades?
4. What concerns do students have (accuracy, ethics, dependency, etc.)?
5. How does AI usage differ by city, institution, or study level (if available in data)?

## Quick Start

### Option 1: Spreadsheet tools

1. Open `AI_Student_Life_Pakistan_2026.csv` in Excel or Google Sheets.
2. Create pivot tables by variables (e.g., usage frequency, favorite tool).
3. Build charts for trends and comparisons.

### Option 2: Python (Pandas)

```python
import pandas as pd

# Load dataset
df = pd.read_csv("AI_Student_Life_Pakistan_2026.csv")

# Preview
print(df.head())
print(df.columns)

# Example: value counts of a column (replace with real column name)
# print(df["AI_Tool"].value_counts())
```

## Data Notes

- Please validate column names and data types before running deep analysis.
- If this dataset includes survey responses, consider handling:
  - Missing values
  - Duplicate records
  - Inconsistent categorical labels

## Potential Use Cases

- Academic mini-projects and classroom exercises
- Data visualization practice
- AI-in-education policy discussion
- Portfolio projects for beginner data analysts

## Contributing

Contributions are welcome. You can help by:

- Improving documentation
- Adding notebooks/scripts for analysis
- Creating better visual dashboards
- Sharing findings with clear methodology

## License

No explicit license is currently provided in this repository. If you plan to reuse the data publicly, add a license file and confirm data-sharing permissions.
