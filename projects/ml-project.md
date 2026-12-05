# How Can We Prepare Housing Data for More Reliable Predictions?

## The business question
How can we improve the quality of housing data before using it to make predictions?

## The data
The dataset contained 20,640 California housing districts and 10 columns, including home values, income, population, and proximity to the ocean.

## What I did
I removed records with certain missing values, identified unusually high home values, and put numerical data on a consistent scale. I also converted location categories into five separate columns.

## What I found
Two home values of $35,850,000 and $34,130,000 were identified as data-entry errors and removed. The remaining dataset contained 20,600 records. Bedroom counts were excluded because most values were missing.

## Why it matters
Preparing data helps prevent errors and differences in measurement scales from unfairly influencing future predictions.

## Tools
Python, pandas, SciPy, Matplotlib, and scikit-learn.

👉 [See my full notebook]https://github.com/gschuste-rgb/portfolio/blob/main/projects/ZScoreStandardizationEncoding.ipynb
