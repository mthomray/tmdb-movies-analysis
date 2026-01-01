# Investigate a Dataset: TMDb Movies Analysis

**Author:** Matthew Ray  
**Context:** Udacity Data Analyst Nanodegree Project  
**Tools:** Python, pandas, NumPy, matplotlib  
**Skills Demonstrated:** Data wrangling, exploratory data analysis, feature engineering, data visualization, analytical reasoning

---

## Project Overview

This project analyzes the **TMDb Movies Dataset**, which contains information on **10,866 films**, including production budgets, box office revenue, genres, popularity, and audience ratings.

The analysis was completed as part of the **Udacity Data Analyst Nanodegree** and focuses on applying real-world data analysis techniques to answer business-relevant questions using Python.

The primary objective is to understand how **movie budgets relate to revenue and profitability**, and to identify which **genres consistently generate the highest median revenue**.

---

## Dataset Description

- **Source:** TMDb Movies Dataset
- **Rows:** 10,866 movies
- **Columns:** 21 original features

Each row represents a single film, with attributes covering:

- Financial performance (budget, revenue, inflation-adjusted values)
- Content metadata (genres, runtime, director, cast)
- Audience engagement (popularity, vote count, vote average)
- Release information (release date, release year)

### Notable Dataset Characteristics

- Many categorical fields contain multiple values separated by `|` (e.g., genres).
- Budget and revenue columns contain many zero values, which likely indicate missing data rather than true zero-cost productions.
- Revenue figures represent gross box office earnings and do not account for marketing or distribution costs.

---

## Research Questions

1. How does a movie’s budget affect its revenue and return on investment (ROI)?
2. Which genres have the highest median revenue?
3. Does runtime influence audience ratings? (exploratory)

---

## Data Wrangling and Cleaning

The following steps were performed to prepare the data for analysis:

- Converted `release_date` from string to datetime format
- Checked for and removed duplicate movie IDs
- Engineered a new **ROI (Return on Investment)** feature: ROI = (revenue - budget) / budget
- Removed movies with zero budget or zero revenue, as ROI cannot be computed and these values distort summary statistics
- Dropped rows with missing genre information, which is required for genre-based analysis

### Final Dataset

- **Rows:** 3,854 movies
- **Columns:** 22 (including ROI)

Filtering ensures that all remaining observations contain usable financial data.

---

## Exploratory Data Analysis

### Budget vs Revenue

- Higher budgets are generally associated with higher box office revenue.
- The relationship is positive but not linear, suggesting diminishing returns at very high budget levels.

### Budget vs ROI

- ROI does not increase with budget.
- Many mid- and lower-budget films achieve higher ROI than large-budget blockbusters.
- A high production budget increases revenue potential but does not guarantee profitability.

### Runtime vs Audience Rating

- No strong relationship exists between runtime and average user rating.
- Movies between approximately 90 and 140 minutes span the full range of ratings.

---

## Genre Revenue Analysis

Movies often belong to multiple genres. To analyze genre performance accurately:

1. The `genres` column was split on the `|` delimiter.
2. Each genre was analyzed independently after exploding the data.

### Top Genres by Median Revenue

The highest-earning genres (by median revenue) include:

- Animation
- Family
- Adventure
- Fantasy
- Action
- Science Fiction

These genres frequently align with franchise films and large studio releases, which helps explain their consistently high revenue performance.

---

## Key Findings

- Larger budgets increase the likelihood of high total revenue, but not high profitability.
- ROI highlights efficiency, revealing that many financially successful films are not the most expensive.
- Spectacle-driven genres tend to generate the highest median revenue.

---

## Limitations

- Revenue figures represent gross earnings, not net profit.
- Marketing and distribution costs are not available.
- Filtering out zero-budget and zero-revenue films reduces sample size and may bias results toward major studio productions.
- Genre analysis treats multi-genre films as independent observations.

---

## Future Work

Potential extensions of this analysis include:

- Comparing domestic versus international revenue
- Examining director or cast influence on ROI
- Analyzing budget and revenue trends across decades
- Applying regression models to quantify relationships
- Performing text-based sentiment analysis on taglines or plot summaries

---

## How to Run the .ipynb File

1. Clone the repository
2. Install dependencies:
   pip install pandas numpy matplotlib
3. Open and run the notebook
   jupyter notebook Investigate_a_Dataset.ipynb
   An HTML export of the notebook is included for convenient viewing.

## Files Included

`Investigate_a_dataset.ipynb` - Full analysis notebook
`Investigate_a_dataset.html` - Exported HTML report
`README.md` - Project documentation
