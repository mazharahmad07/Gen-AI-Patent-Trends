# Generative AI Patent Landscape Analytics (2010–2025)

An exploratory patent analytics pipeline in Python that loads global Generative AI patent records from the WIPO dataset (`wipo-pub-2007-tech1.xlsx`), performs basic cleaning and standardization on assignee and country fields, and visualizes filing volume, top assignees, dominant technology areas, and leading priority countries.

## Dataset Overview
- **Source file:** `wipo-pub-2007-tech1.xlsx` (configured locally in the notebook)
- **Scale:** 148,113 records across 12 metadata columns (`PATENT_FAMILY_ID`, `#FiledPatents`, `PUBLICATION_YEAR`, `FILING_YEAR`, `INVENTOR_COUNTRY`, `Priority Country`, `TECHNOLOGY_NAME`, `INPADOC Family ID`, `Applicants`, `Owner Type: Company`, `Owner Type: Research Institution`, and `Family Members by Authority`)
- **Active analysis window:** Publication years `2010–2025` (filtered for trend and country-level charts)[cite: 7]

## Pipeline Summary
1. **Ingestion & Inspection:** Loads `wipo-pub-2007-tech1.xlsx` with `pandas` (`read_excel`), converts `PUBLICATION_YEAR` to an integer `pub_year` column, and inspects available columns.
2. **Preprocessing:** Filters out missing values, blank strings, and placeholder labels (such as `"Not Available"` and `"Unknown"`) across `Applicants` and `Priority Country`, and standardizes assignee names to uppercase/trimmed strings (`Applicants_cleaned`).
3. **Aggregation & Filtering:** Excludes `"GENAI TOTAL"` aggregate rows when ranking individual technology modes, and derives `assignee_country` from `Priority Country` (with a string-parsing fallback).
4. **Visualization:** Generates matplotlib charts for annual filing volume, top 10 assignees, top 10 technology areas, and yearly filing trajectories for the top 5 priority countries.[cite: 7]

## Visualizations
- **GenAI Patent Filings (2010–2025):** Annual line chart with markers tracking `PATENT_FAMILY_ID` counts per publication year.
- **Top 10 GenAI Patent Assignees:** Ranked bar chart of the most prolific standardized applicants.
- **Top Technology Areas in GenAI Patents:** Horizontal bar chart of the top 10 `TECHNOLOGY_NAME` categories (excluding `"GENAI TOTAL"`).
- **GenAI Patent Filings by Top 5 Assignee Countries (2010–2025):** Multi-line trend chart comparing annual filing activity across the top 5 priority countries.[cite: 7]
