# AIML-intern-task-12-kmeans-customer-segmentation
Unsupervised segmentation for business use

## Dataset ##
Mall Customer Segmentation (Kaggle)

## Actions Performed ##
1. Load mall dataset and inspect income and spending score columns.
2. Drop CustomerID column since it does not help clustering.
3. Apply StandardScaler to features for balanced distance calculation.
4. Run KMeans for multiple values of K and store inertia values.
5. Plot elbow curve to decide optimal number of clusters.
6. Train KMeans with selected K value.
7. Add cluster labels back into dataset.
8. Visualize clusters using scatter plot.
9. Interpret each cluster and label them as customer types.

## Deliverables ##
Elbow plot: Elbow-plot.png
Cluster visualization: Cluster-visualization.png
Segmented dataset CSV: segmented_mall_customers.csv