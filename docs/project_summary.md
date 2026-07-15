# Project Summary

## Objective

Create cohorts of Rolling Stones songs using audio features and unsupervised learning.

## Workflow

1. Load and inspect Rolling Stones track data.
2. Clean and engineer features such as duration in minutes.
3. Explore popularity, feature distributions, and correlations.
4. Recommend albums based on counts of popular songs.
5. Scale numeric audio features.
6. Use PCA for visualization.
7. Fit MiniBatch K-Means to assign songs into cohorts.
8. Summarize mean feature profiles by cluster.

## Modeling

The final workflow uses MiniBatch K-Means with four clusters. PCA is used for a two-dimensional visualization of the clusters, while clustering is performed on the scaled feature set.

## Deliverables

- Cleaned notebook
- Clustered song dataset
- Cluster profiles
- EDA and clustering figures
- Executive scholarly report
