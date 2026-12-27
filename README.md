# Starbucks Customer Segmentation with Clustering

## Overview

This project applies unsupervised machine learning techniques to segment Starbucks customers based on demographic and membership information. The goal is to identify customer groups with similar characteristics and explore how these segments can support more effective, personalized marketing strategies.

I implemented and compared two clustering algorithms, **K-means** and **Gaussian Mixture Models (GMM)**, to identify patterns in customer age, income, and membership history. I also used Principal Component Analysis (PCA) to visualize the customer data and evaluate the resulting clusters.

## Dataset and Features

The analysis uses approximately 15,000 Starbucks customer records and three features:

- **Age:** Customer age.
- **Income:** Customer annual income.
- **Membership Date:** Date the customer joined Starbucks Rewards.

The membership date was converted into the number of days since January 1, 1970. All three features were standardized using Scikit-learn's `StandardScaler` before clustering.

## Methodology

1. **Data preprocessing:** Selected customer demographic and membership features and converted membership dates into numerical values.
2. **Feature scaling:** Standardized age, income, and membership date using `StandardScaler`.
3. **Dimensionality reduction:** Applied PCA to reduce the three standardized features into two principal components for visualization. The first two components explained 77% of the total variance.
4. **K-means clustering:** Implemented K-means with Euclidean distance and naive sharding initialization. Used the Within-Cluster Sum of Squares (WSS) elbow method to select **4 clusters**.
5. **Gaussian Mixture Models:** Applied GMM and compared Bayesian Information Criterion (BIC) and Integrated Completed Likelihood (ICL) to select **3 clusters**.
6. **Model evaluation:** Compared clustering quality using silhouette scores and Adjusted Rand Index (ARI).
7. **Customer profiling:** Analyzed cluster sizes, average age, income, and membership history to identify customer personas and potential marketing strategies.

## Cluster Visualizations

### K-means: 4 Customer Segments

A PCA scatter plot visualizes the four customer groups identified by K-means. A 3D scatter plot also displays the clusters using the original age, income, and membership date features.

<img width="695" height="560" alt="Screen Shot 2026-12-26 at 8 20 39 PM" src="https://github.com/user-attachments/assets/36d6c26f-2eef-4d65-bfe5-096005448bb4" />


### Gaussian Mixture Model: 3 Customer Segments

A corresponding PCA scatter plot visualizes the three groups identified by GMM. The 3D visualization provides another perspective on how GMM groups customers based on their demographic and membership characteristics.

<img width="750" height="562" alt="Screen Shot 2026-12-26 at 8 23 20 PM" src="https://github.com/user-attachments/assets/859cc76f-5cda-4e75-b301-1024105e6dd6" />


## Model Evaluation

| Evaluation Metric | K-means | GMM |
|---|---:|---:|
| Number of clusters | 4 | 3 |
| Silhouette Score | 0.30 | 0.26 |

**Adjusted Rand Index (ARI): 0.48**

K-means achieved a slightly higher silhouette score, suggesting somewhat better-defined clusters. The ARI of 0.48 indicates moderate agreement between the two algorithms, even though they identified different numbers of customer segments.

## Marketing Recommendation

I recommend using **K-means with four customer segments** for targeted marketing. It achieved a higher silhouette score than GMM and provides an additional segment for identifying differences among customers.

Potential marketing strategies include personalized promotions based on each cluster's average age, income, and membership history. These segments can help Starbucks better understand customer groups and develop more relevant offers.
