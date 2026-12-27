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
2. **Feature scaling:** Standardized the features using `StandardScaler`.
3. **Dimensionality reduction:** Applied PCA to reduce the three standardized features into two principal components for visualization. The first two components explained 77% of the total variance.
4. **K-means clustering:** Implemented K-means with Euclidean distance and a deterministic sharding initialization method. Used the elbow method and within-cluster sum of squares (WSS) to select the number of clusters.
5. **Gaussian Mixture Models:** Applied GMM and compared Bayesian Information Criterion (BIC) and Integrated Completed Likelihood (ICL) to select the number of components.
6. **Model evaluation:** Compared clustering quality using silhouette scores and Adjusted Rand Index (ARI).
7. **Customer profiling:** Examined cluster sizes, average age, income, and membership history to develop customer personas and marketing recommendations.

## Cluster Visualizations

### PCA Visualization

PCA was used to project the standardized customer data into two dimensions, making it easier to visualize the customer groups.

**K-means Clustering**

![K-means PCA visualization](images/kmeans_pca.png)

**Gaussian Mixture Model Clustering**

![GMM PCA visualization](images/gmm_pca.png)

The PCA visualizations show how each algorithm separates customers into groups based on their demographic and membership characteristics.

### 3D Customer Segmentation

Interactive 3D scatter plots were also created using Plotly to visualize customer clusters using the original features: age, membership date, and income.

- K-means 3D visualization
- GMM 3D visualization

These plots provide another perspective on how customer groups differ across the three original features.

## Customer Segment Profiles

The cluster profiles revealed meaningful differences in customer demographics and membership history.

### K-means Segments

| Cluster | Customers | Average Age | Average Income |
|---|---:|---:|---:|
| 0 | 5,668 | 66 | $84,865 |
| 1 | 5,983 | 45 | $50,852 |
| 2 | 3,174 | 52 | $58,087 |

- **Cluster 0 – Affluent Older Customers:** Older customers with the highest average income, making them potential targets for premium products and exclusive rewards.
- **Cluster 1 – Younger, Budget-Conscious Customers:** Younger customers with comparatively lower incomes, making them potential targets for affordable deals and discounts.
- **Cluster 2 – Long-Time, Moderate-Income Customers:** Customers with moderate incomes and earlier membership dates, making them potential targets for loyalty rewards and retention campaigns.

## Model Evaluation

The two clustering algorithms were evaluated using silhouette scores and Adjusted Rand Index.

| Evaluation Metric | K-means | GMM |
|---|---:|---:|
| Silhouette Score | 0.30 | 0.26 |
| Number of clusters in reported profiles | 3 | 3 |

**Adjusted Rand Index (ARI): 0.48**

K-means achieved a slightly higher silhouette score, indicating somewhat better-defined clusters on this dataset. The ARI of 0.48 indicates moderate agreement between the two clustering approaches, suggesting that they identify some similar customer groups while assigning other customers differently.

## Marketing Recommendations

I recommend using **K-means segmentation** for targeted marketing because it achieved the higher silhouette score and produced customer groups with useful demographic differences.

Potential marketing strategies include:

- **Cluster 0:** Offer premium drinks, exclusive promotions, and personalized rewards to higher-income customers.
- **Cluster 1:** Provide affordable drink deals, discounts, and value-oriented promotions.
- **Cluster 2:** Encourage continued engagement through loyalty rewards, membership bonuses, and retention campaigns.

These segments could help Starbucks develop more relevant promotions instead of using the same marketing strategy for every customer.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Plotly
- Scikit-learn
- PCA
- K-means Clustering
- Gaussian Mixture Models (GMM)
- StandardScaler

## Key Takeaways

This project strengthened my understanding of unsupervised machine learning, dimensionality reduction, clustering algorithms, and model evaluation. It also demonstrated how customer segmentation can turn raw demographic data into actionable business insights and targeted marketing strategies.
