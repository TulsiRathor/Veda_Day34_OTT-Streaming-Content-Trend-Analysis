# OTT Streaming Content Trend Analysis

## Project Overview
This project analyzes Netflix streaming content to identify trends in genres, content ratings, release years, country-wise distribution, and movie durations. The analysis aims to provide useful insights that can support content strategy decisions.

## Objectives
- Analyze Movies vs TV Shows distribution.
- Identify the most represented content categories.
- Analyze content ratings.
- Explore release-year trends.
- Study country-wise content distribution.
- Analyze movie duration and TV show seasons.

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SQL (MySQL Workbench)
- Microsoft Excel
- Jupyter Notebook

## Dataset
Dataset: Netflix Movies and TV Shows  
Source: Kaggle – https://www.kaggle.com/datasets/shivamb/netflix-shows

The original dataset contains 8,807 records and 12 columns.

## Project Workflow

1. **Data Cleaning:** Handled missing values, checked duplicates, and converted date columns into appropriate formats using Python.
2. **Exploratory Data Analysis:** Created visualizations to understand content distribution, ratings, genres, countries, release years, and durations.
3. **SQL Analysis:** Practiced data aggregation, filtering, joins, and content analysis queries.
4. **Excel Analysis:** Created PivotTables and charts to summarize the dataset.
5. **Business Insights:** Prepared a content strategy memo with actionable recommendations.

## Key Findings
- International Movies and Dramas are among the most represented categories.
- TV-MA and TV-14 are the most frequent content ratings.
- The United States, India, and the United Kingdom are the top represented countries.
- The dataset provides insights into Netflix's content catalog, not actual viewer preferences or watch counts.

## Deliverables
- Python EDA Notebook: `OTT_Streaming_Analysis.ipynb`
- Cleaned Dataset: `netflix_cleaned.csv`
- Excel Analysis: `Netflix_OTT_Analysis.xlsx`
- Content Strategy Memo: `Content_Strategy_Memo.md`
- SQL queries used for analysis.

## Note on SQL Data
The SQL table currently contains only 99 imported records because of an issue during CSV import. Therefore, SQL results are based on a partial dataset, while Python and Excel analysis use the full 8,807 records.

## Conclusion
This project helped explore OTT content trends using Python, SQL, and Excel. The findings provide an overview of the content available in the Netflix catalog and demonstrate how data analysis can support content planning and business decisions.
