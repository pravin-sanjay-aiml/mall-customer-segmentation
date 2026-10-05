## Mall Customer Segmentation Project (Unsupervised ML)

Completed a professional, modular 8-phase data science workflow for customer segmentation using the Mall Customers dataset (200 rows, 5 features).

### Key Components & Implementation:
* **Phase 1 (Dataset Understanding & EDA):** Inspected data structure, verified missing values/duplicates, and applied Local Outlier Factor (LOF) for anomaly/outlier detection.
* **Phase 2 (Preprocessing & Feature Selection):** Handled feature scaling using `StandardScaler` and isolated demographic variables for segment profiling.
* **Phase 3 (Optimal Cluster Selection):** Evaluated $k$ range (2-9) using the Elbow Method, Silhouette Score, and Davies-Bouldin Index to confirm optimal $k = 5$.
* **Phase 4 & 5 (Baseline & Model Comparison):** Established a K-Means baseline (~0.555 silhouette) and benchmarked against Agglomerative Clustering and GMM (high ARI agreement).
* **Phase 6 (Evaluation & Stability):** Verified model stability across random seeds (high ARI) and tested against synthetic random data baselines.
* **Phase 7 (Segment Profiling):** Profiled 5 distinct customer groups (*Cautious Affluent, Budget Shoppers, Mainstream, Premium Spenders, Aspirational Spenders*) and mapped actionable business strategies.
* **Phase 8 (Pipeline & Documentation):** Developed a production-ready scikit-learn pipeline, created a reusable inference function (`segment_new_customer`), and exported the labeled dataset (`Mall_Customers_Labeled.csv`).
