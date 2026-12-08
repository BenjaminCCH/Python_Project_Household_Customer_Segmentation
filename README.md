# 🛒 Household Customer Segmentation

## 📌 Introduction

### 📝 Project Description

This project applied unsupervised machine learning techniques to segment households based on their purchasing behaviour, demographic characteristics, shopping patterns and product preferences.

Using the Dunnhumby Complete Journey dataset, approximately 2.5 million transactions from the primary transaction dataset were integrated with seven supplementary datasets to develop household-level customer profiles.

A range of clustering algorithms was evaluated across different variable groups to identify meaningful customer segments. The analysis focused on identifying distinct household characteristics and purchasing patterns that could support targeted marketing strategies and customer relationship management.
### 📥 Report Files

The final analytical report is available to view here: [**Household Customer Segmentation (PDF)**](./report/Household%20Customer%20Segmentation%20-%20Final%20Report.pdf).

The four Jupyter notebooks covering data merging, preprocessing and clustering analysis are available in the [**scripts folder**](./script/), together with the original datasets in the [**raw datasets folder**](./raw%20datasets/).

### 🚀 Steps to Run the Project

1. Clone or download this repository.
2. Upload the eight original CSV datasets from the `raw_datasets` folder to Google Drive.
3. Open the Jupyter notebooks in **Google Colab**.
4. Update the Google Drive file paths in each notebook to match your dataset directory.
5. Ensure that the required Python packages are installed before running the notebooks.
6. Run the notebooks sequentially in the following order:
   - `1. Customer Segmentation (Merging 1).ipynb`
   - `2. Customer Segmentation (Merging 2).ipynb`
   - `3. Customer Segmentation (Preprocessing).ipynb`
   - `4. Customer Segmentation (Clustering Algorithms Model 1 - Model 35).ipynb`

**Alternatively**, if you download the preprocessed dataset (`customer_segmentation_after_preprocessing.csv`) from the [**clean dataset folder**](./clean%20dataset/), upload it to Google Drive and update the file path in Notebook 4. You can then skip the first three notebooks and run only **Notebook 4** to perform the clustering analysis.

### 🧰 Tools

- **Programming Language:** Python
- **Development Environment:** Google Colab | Jupyter Notebook
- **Data Processing:** Pandas | NumPy | Dask
- **Machine Learning and Clustering:** Scikit-learn | HDBSCAN | MiniSom
- **Data Visualisation:** Matplotlib | Seaborn | Plotly
- **Clustering Validation:** Silhouette Score | Davies-Bouldin Index (DBI) | Calinski-Harabasz Index (CHI) | DBCV

### 📂 Data Source

**Source:** [Dunnhumby – The Complete Journey (Kaggle)](https://www.kaggle.com/datasets/frtgnn/dunnhumby-the-complete-journey)

The dataset contains approximately 2.5 million household-level transactions recorded over a two-year period from 2,500 households. It consists of one primary transaction dataset and seven supporting metadata datasets containing demographic, product, promotional campaign and coupon redemption information.

This project integrates these datasets to develop household-level customer profiles and identify distinct customer segments based on purchasing behaviour, demographics and product preferences.

**Additional Documentation:** Detailed information about the dataset is available in the [**Dunnhumby – The Complete Journey User Guide (PDF)**](https://github.com/Lanbig/CSC465-visualization-project/blob/master/Dataset/dunnhumby%20-%20The%20Complete%20Journey%20User%20Guide.pdf) on GitHub.



## 🛠️ Skills Showcased

- **Data Import and Integration:** Integrated eight CSV datasets using Dask, combining transaction records with demographic, product, promotional campaign and coupon redemption information.

- **Large-Scale Data Processing and Manipulation:** Processed approximately 2.5 million transaction records using Dask, applying data cleaning, merging and aggregation techniques to develop household-level customer profiles.

- **Exploratory Data Analysis (EDA) and Feature Engineering:** Examined data distributions, missing values, outliers and correlations. Engineered RFM metrics and variables representing shopping patterns, discount usage and product preferences.

- **Data Preprocessing:** Applied ordinal encoding, Centered Log-Ratio (CLR) transformation, Yeo-Johnson transformation and RobustScaler to prepare variables for clustering.

- **Unsupervised Machine Learning:** Implemented and evaluated 35 clustering models using K-Means, Hierarchical Clustering, DBSCAN, HDBSCAN, Gaussian Mixture Models (GMM) and Self-Organizing Maps (SOM).

- **Model Evaluation:** Evaluated clustering performance using Silhouette Score, Davies-Bouldin Index (DBI), Calinski-Harabasz Index (CHI) and DBCV.

- **Dimensionality Reduction and Visualisation:** Applied Principal Component Analysis (PCA) and t-SNE to visualise cluster separation and explore household segmentation patterns.

- **Customer Segmentation and Profiling:** Interpreted demographic, RFM, behavioural and product preference characteristics to identify distinct household segments and potential marketing opportunities.



## 📊 Analysis Overview

Among the 35 clustering models evaluated, Model 1 and Model 7 were selected based on clustering validation metrics (Silhouette Score, Davies–Bouldin Index and Calinski–Harabasz Index), cluster distribution, number of clusters and business interpretability. Model 1 used Recency, Frequency and Monetary (RFM) variables to group households based on purchasing behaviour, while Model 7 used demographic variables, including age, income, household size and number of children. The resulting clusters were further profiled using additional variables to explore differences in household characteristics and purchasing patterns.

### 1. RFM-Based Customer Segmentation (Model 1)

Applied K-Means clustering to Recency, Frequency and Monetary (RFM) variables to identify four household customer segments based on purchasing engagement and spending behaviour.

![Figure 4-9. t-SNE visualisation of RFM-based customer segmentation](images/figure_1.png)

*Figure 1. t-SNE visualisation of RFM-based customer segmentation.*

The model identified four distinct customer segments:

| Customer Segment | Cluster Characteristics |
|---|---|
| **Loyal** | Most recently active customers with the highest purchase frequency and spending. |
| **Mid-Loyal (Mid-Value)** | Moderately engaged customers with relatively higher spending. |
| **Mid-Loyal (Low-Value)** | Moderately engaged customers with lower spending. |
| **Non-Loyal** | Least recently active customers with the lowest purchase frequency and spending. |

Further cluster profiling using behavioural and product preference variables revealed additional differences in purchasing patterns. For example, non-loyal customers tended to shop more frequently in the afternoon and evening, showed limited coupon usage and had a higher preference for meat products.

### 2. Demographic-Based Customer Segmentation (Model 7)

Applied K-Means clustering to demographic variables, including age group, income group, household size and children count, to identify four household customer segments based on demographic characteristics.

![Figure 4-13. t-SNE visualisation of demographic-based customer segmentation](images/figure_2.png)

*Figure 2. t-SNE visualisation of demographic-based customer segmentation.*

The model identified four distinct household customer segments:

| Customer Segment | Cluster Characteristics |
|---|---|
| **Middle-Aged Couple (Middle Income)** | Aged 45–54, earning $50–74K, with two household members and no children. |
| **Young Couple (Low Income)** | Aged 25–34, earning $35–49K, with two household members and no children. |
| **Middle-Aged Large Family (Middle Income)** | Aged 35–44, earning $50–74K, with five or more household members and three or more children. |
| **Senior Couple (Low Income)** | Aged 65+, earning $35–49K, with two household members and no children. |

Further cluster profiling using RFM, behavioural and product preference variables revealed differences in purchasing patterns across demographic segments. For example, young couples tended to shop more frequently in the evening and at night, showed limited coupon usage and had a higher preference for general grocery and health and personal care products.




## 🎯 Conclusion

This project identified distinct household customer segments using unsupervised machine learning. Among the 35 clustering models evaluated, Model 1 (RFM-based segmentation) and Model 7 (demographic-based segmentation) were selected based on clustering validation metrics, cluster distribution and business interpretability. The two models provided complementary insights into customer purchasing behaviour, spending patterns and demographic characteristics.

From a business perspective, these models could support targeted marketing strategies, such as loyalty programmes for high-value customers, promotional incentives for less engaged customers and personalised product recommendations based on demographic profiles. By regularly updating customer profiles with new transaction data, businesses could monitor changes in purchasing behaviour and refine their marketing strategies to improve customer engagement and retention.