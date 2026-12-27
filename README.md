# Starbucks-customer-clustering
silhouette 0.30 vs 0.26、ARI 0.48
# Starbucks Customer Segmentation with Clustering

## Overview

This project applies unsupervised machine learning techniques to segment Starbucks customers based on demographic and membership information. The goal is to identify groups of customers with similar characteristics that could help businesses better understand customer behavior and develop targeted marketing strategies.

Two clustering algorithms, **K-means** and **Gaussian Mixture Models (GMM)**, were implemented and compared to evaluate their effectiveness in identifying meaningful customer segments.

## Dataset and Features

The analysis uses three customer features:

- **Age:** Customer age.
- **Income:** Customer annual income.
- **Membership Date:** Date the customer became a Starbucks Rewards member.

The membership date was converted from its original YYYYMMDD format into the number of days since January 1, 1970. Features were standardized using `StandardScaler` to ensure that differences in numerical scales did not disproportionately influence clustering.

## Methodology

The project followed these steps:

1. **Data preprocessing:** Selected relevant customer features and handled membership date conversion.
2. **Feature scaling:** Applied standardization to age, income, and membership date.
3. **K-means clustering:** Implemented K-means clustering to group customers based on distances between observations and cluster centers.
4. **Gaussian Mixture Models:** Applied GMM to identify clusters using probabilistic assignments.
5. **Model evaluation:** Compared clustering performance using silhouette scores and Adjusted Rand Index (ARI).

Both algorithms were evaluated using three clusters.

## Results

| Evaluation Metric | K-means | GMM |
|---|---:|---:|
| Number of clusters | 3 | 3 |
| Silhouette Score | 0.30 | 0.26 |

The Adjusted Rand Index between the two clustering methods was **0.48**, indicating moderate agreement between their cluster assignments.

K-means produced the higher silhouette score, suggesting better-defined clusters for this dataset.

### K-means Customer Segments

The three K-means clusters showed the following average characteristics:

| Cluster | Average Age | Average Income |
|---|---:|---:|
| 0 | 65.98 | $84,865 |
| 1 | 44.62 | $50,852 |
| 2 | 52.12 | $58,087 |

These results reveal differences in customer demographics and income levels across the three segments.

## Conclusion

K-means performed slightly better than GMM based on the silhouette score and was selected as the preferred clustering method. The resulting customer segments demonstrate how unsupervised learning can uncover patterns in customer data without requiring predefined labels.

This project provided hands-on experience with data preprocessing, feature engineering, clustering algorithms, and evaluating unsupervised machine learning models.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- K-means Clustering
- Gaussian Mixture Models (GMM)
- StandardScaler
