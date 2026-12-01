# SQL Data Cleaning Project: World Layoffs Dataset
## Project Overview
This project demonstrates a structured, production-ready approach to cleaning real-world company layoffs data using MySQL. Starting from a raw layoffs table containing company, location, industry, total_laid_off, percentage_laid_off, date, stage, country, and funds_raised_millions, the process systematically addresses data quality issues to produce analysis-ready datasets.
Key steps implemented:
1.  Duplicate removal - Identified and eliminated exact and near-duplicate records.
2.  Data standardization - Normalized inconsistent values in industry, location, country, and stage fields for uniformity.
3.  Null / blank handling - Investigated and appropriately treated missing values in critical columns (e.g., total_laid_off, percentage_laid_off, funds_raised_millions).
4.  Column & row refinement - Removed unnecessary or low-value columns/rows after validation.

Staging tables (layoffs_staging and layoffs_staging2) were used throughout to preserve the original data and enable safe, iterative transformations. The final cleaned dataset supports reliable exploratory analysis, trend identification, and business insights on global workforce reductions.
