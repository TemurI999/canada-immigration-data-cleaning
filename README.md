# Reshaping the UN International Migration Flows Dataset (Canada)

This repository contains the solution notebook for the assignment: reshape the raw UN *International Migration Flows to and from Selected Countries* spreadsheet (Canada, by Citizenship) into a clean, analysis-ready DataFrame.

## Overview

The raw sheet (`Canada.xlsx`, sheet `Canada by Citizenship`) has UN metadata/citation rows above the table and a two-row header. The notebook loads it, drops redundant columns, renames the remaining ones, adds a `Total` column summing 1980-2013, and sets `Country` as the index — turning the raw sheet into the tidy format shown in the assignment.

## Contents

- `canada_immigration_data_cleaning.ipynb` — fully executed Jupyter Notebook with the full step-by-step transformation, explanations, and a short bonus visualization of the top 10 source countries.
- `Canada.xlsx` — the source dataset (UN International Migration Flows, Canada, 2015 Revision), included so the notebook runs end-to-end without any external download.

## How to run

```bash
pip install pandas numpy matplotlib openpyxl jupyter
jupyter notebook canada_immigration_data_cleaning.ipynb
```

## Data source

United Nations, Department of Economic and Social Affairs, Population Division (2015). *International Migration Flows to and from Selected Countries: The 2015 Revision* (POP/DB/MIG/Flow/Rev.2015).
