# Can We Prepare Housing Data for More Reliable Predictions?

## The business question
How can we improve housing data before using it to make predictions?

## The data
The dataset contained 20,640 California housing districts and 10 columns, including home values, income, population, and ocean proximity.

## What I did
I removed rows with selected missing values, used z-scores to identify outliers, standardized numerical features, and converted location categories into five columns.

## What I found
Two unusually high values of $35,850,000 and $34,130,000 were removed as suspected data-entry errors. This left 20,600 records. Bedroom counts were excluded from the prepared features because most values were missing.

## Why it matters
Cleaning and scaling data prepares it for future modeling. No predictive model was evaluated in this notebook.

## Tools
Python, pandas, SciPy, Matplotlib, and scikit-learn.

👉 [See my full notebook](https://github.com/gschuste-rgb/portfolio/blob/main/projects/ZScoreStandardizationEncoding.ipynb)

[Back to my portfolio](../index.html)
