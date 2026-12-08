# Interview Preparation

Examples come from my capstone: the Olist Brazilian e-commerce dataset (about 100,000 orders, 9 tables), analysed with Python, SQLite/SQL and Looker Studio.

## Warm-Up & Portfolio Walkthrough

### Walk me through one of your recent data analytics projects—what was the business problem, what tools did you use, and what was the most important finding?

In my capstone project on the Olist Brazilian e-commerce dataset (about 100,000 orders across 9 tables), I helped address a problem where a growth manager needed to decide which customers, states, and categories should receive the next promotion and service investment. To answer this, I cleaned the data using a reusable Python function that outputs a cleaning log, loaded the tables into SQLite to answer seven business questions with SQL (using JOINs, GROUP BY with HAVING, and window functions), ran exploratory analysis and hypothesis testing in pandas and SciPy, and built a Looker Studio dashboard. The most important finding was that 97% of customers purchased only once—a 2.91% repeat rate—indicating a marketplace-wide retention problem rather than an issue isolated to one category or region. I also found that late deliveries were linked to much lower reviews, averaging 2.27 compared to 4.29 for on-time orders, which a Mann-Whitney test confirmed as statistically significant (p < 0.001) with a large effect size (r = 0.64), though with the caveat that this covers a single marketplace from 2016–2018 and shows an association rather than proving causation.

## Technical questions

### 1. What is the difference between a LEFT JOIN and an INNER JOIN, and when would you choose one over the other when merging transaction data with a master table

An INNER JOIN keeps only rows that have a match in both tables. A LEFT JOIN keeps every row from the left table and combines with matching rows from the right-hand table, and with NULL where there is no match.

- **Use LEFT JOIN** when the transactions are what I am counting and I must not lose any of them. In my project I started from orders and LEFT JOINed reviews, because orders with no review are still orders and dropping them would understate revenue and orders.
- **Use LEFT JOIN to find problems:** `WHERE master.id IS NULL` returns transactions whose product or customer is missing from the master table.
- **Use INNER JOIN** when only complete matches are valid for the question, for example average review by category, where an order with no review or no category adds nothing.

### 2. In plain English, what does a p-value tell us?

A p-value tells you how surprising your data would be if "nothing is actually happening" (no real effect, no real difference). A small p-value (which is often below 0.05) means the result would be pretty rare if nothing were happening.

It does not tell me the probability that my hypothesis is true, and it says nothing about how big or important the effect is. With about 96,000 orders almost any difference gets a small p-value, so I also report an effect size. In my project p < 0.001 told me the review gap between late and on-time orders was not chance, and r = 0.64 told me it was large.

### 3. Imagine a dataset has missing values and extreme outliers in a numeric amount column. How do you decide whether to drop rows, impute with the mean or median, or flag them?

First, I would investigate the missing values and outliers before deciding how to handle them. I wouldn't immediately delete records because they might contain useful information.

I would approach the problem in the following way:

1. Understand the missing values: I would establish how many values are missing and whether there is a pattern. For example, I would check whether the missing values are concentrated in a particular period or category.

2. Consider dropping rows: If only a small percentage of records are missing and removing them would not introduce bias or affect the analysis significantly, dropping those rows might be reasonable.

3. Consider mean imputation: If the data is relatively symmetrical and does not contain extreme outliers, I might use the mean because it represents the average value.

4. Consider median imputation: If the data is skewed or contains extreme outliers, I would generally prefer the median because it is less affected by unusually high or low values.

5. Flag outliers: I would investigate extreme values to establish whether they are genuine transactions or data entry errors. If they are legitimate, I might retain them and flag them for further analysis. If they are errors, I would correct or exclude them where justified.

Ultimately, my decision would depend on the nature of the data, the business context and how the treatment affects the final analysis. I would also document the decisions I make

## Behavioural questions (STAR)

### 1: Describe a situation where you had to explain a technical finding or limitation to someone without a data background. How did you make sure it was clear and actionable

In my capstone I had to turn a Mann-Whitney U test on 96,000 orders into something a non-technical growth manager could act on, and the result came with an important limitation: it showed an association, not a cause. Now I had to give the stakeholder a decision they could make, without the use of jargon, and without overclaiming.
My task was to communicate the findings in a way that could support practical decision-making.

Instead of focusing on the technical calculations, I simplified the results using charts, summaries and straightforward explanations. For example, rather than just presenting rainfall figures, I explained which months received more rainfall and which periods experienced lower rainfall.

I also explained that missing data could affect the reliability of some findings, so the recommendations needed to be interpreted with that limitation in mind.

As a result, I was able to present the analysis in a more understandable and actionable way. This experience taught me that data analysis is not just about producing accurate results; it is also about communicating those results effectively.

### 2: Tell me about a project where something did not go as planned or you had to learn a new tool or technique quickly to finish the task.

For my capstone dashboard, I had to learn Looker Studio from scratch on a tight deadline to deliver scorecards, a trend, two breakdowns, and a filter control. Things did not go smoothly at first: my initial upload read the month column as text and produced "invalid" chart errors, and a later PDF export came out with an empty chart. Instead of guessing, I read the error message, created a calculated field with `PARSE_DATE` to convert the text into a real date, and set the trend granularity to Year-Month to remove the resulting spikes. For the empty export, I worked out that a filter was still active, so I tested every filter in View mode, re-exported with nothing selected, and cross-checked each scorecard against my notebook—such as revenue of R$13.22M and 96,478 orders. Ultimately, I delivered a dashboard whose numbers matched my notebook, and the experience taught me to validate against a known number before trusting a chart and to always check data types, filter states, and totals against the source in any BI tool.