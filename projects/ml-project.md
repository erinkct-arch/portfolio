# Can we group wines by their chemical characteristics?

## The business question
Can wines be grouped into meaningful categories based on their phenol and flavanoid levels?

## The data
176 wine samples from the same region in Italy, representing different grape varieties. The dataset included 13 characteristics.

## What I did
Used K-means clustering to group wines based on two characteristics: phenols and flavanoids. Scaled the data and selected three clusters.

## What I found
Three distinct groups emerged: wines with high, medium, and low levels of both characteristics. The groups did not overlap.

## Why it matters
Grouping wines by shared characteristics can help identify patterns and potentially distinguish wine categories. Further knowledge about wine varieties would be needed to interpret the groups.

## Tools
Python, pandas, Matplotlib, Seaborn, scikit-learn.

[See my full notebook](https://github.com/erinkct-arch/portfolio/blob/main/projects/erinthomasassignment2.ipynb)
