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

---

## 📈 Analysis Overview

1. **Data Merging and Integration**

   Integrated eight datasets containing transaction, demographic, product, promotional campaign and coupon redemption information to create a comprehensive household-level transaction dataset.

2. **Data Preprocessing and Feature Engineering**

   Cleaned and transformed transactional data, engineered new variables and aggregated approximately 2.5 million transactions into household-level customer profiles. Applied ordinal encoding, CLR transformation, Yeo-Johnson transformation and RobustScaler to prepare the data for clustering.

3. **Clustering Model Development and Evaluation**

   Developed and evaluated 35 clustering models using different algorithms and combinations of RFM, demographic, behavioural and product preference variables. Compared clustering performance using internal validation metrics, cluster distributions and interpretability to identify the most suitable models.

4. **Model Comparison and Dimensionality Reduction**

   Compared the selected models against alternative combinations of variables and advanced clustering algorithms, including GMM and SOM. Applied PCA to examine its impact on clustering performance and used PCA and t-SNE visualisations to assess cluster separation.

5. **Customer Cluster Profiling and Interpretation**

   Conducted detailed cluster profile analyses for the two selected K-Means models to understand differences in purchasing behaviour, customer demographics, promotional engagement and product preferences. Identified potential marketing strategies for different household customer segments.

---

## 🎯 Conclusion

The analysis evaluated 35 clustering models and identified K-Means RFM Model 1 and K-Means Demographic Model 7 as the most suitable models for household customer segmentation. Both models produced four distinct and interpretable customer segments, providing complementary insights into household purchasing behaviour and demographic characteristics.

The RFM model identified four customer types: Mid-Loyal, Mid-Value; Loyal; Mid-Loyal, Low-Value; and Non-Loyal customers. Meanwhile, the demographic model identified Middle-Aged Couples, Young Couples, Middle-Aged Large Families and Senior Couples with different income levels.

Overall, the findings demonstrate that customer segmentation based on purchasing behaviour and demographic characteristics can provide valuable insights into household shopping patterns and promotional engagement. These insights can support more targeted marketing campaigns, personalised promotions and customer retention strategies.