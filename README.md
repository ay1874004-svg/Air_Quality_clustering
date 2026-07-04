# 🌍 Air Quality Clustering Analysis of Indian Cities using Unsupervised Machine Learning

## 📌 Project Overview

Air pollution is one of the major environmental challenges in India, affecting public health and quality of life. This project applies **Unsupervised Machine Learning** techniques to analyze air quality data collected from different Indian cities and identify hidden pollution patterns without using predefined labels.

The project demonstrates the complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), clustering, model evaluation, and visualization.

---

## 🎯 Project Objective

- Analyze India's air quality data.
- Perform data cleaning and preprocessing.
- Explore pollution trends using visualizations.
- Group similar air quality observations using clustering algorithms.
- Compare the performance of different clustering techniques.
- Save trained machine learning models for future use.

---

## 📂 Dataset

**Dataset Name:** Air Quality Data in India

**Source:** Kaggle

https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india

**Dataset Used**

- city_day.csv

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pickle

---

## 📊 Exploratory Data Analysis

The following analyses were performed:

- Dataset Overview
- Missing Value Analysis
- Duplicate Removal
- Statistical Summary
- Correlation Heatmap
- Distribution of Air Pollutants
- Boxplots for Outlier Detection
- PM2.5 vs AQI Scatter Plot
- City-wise Average AQI Visualization

---

## 🤖 Machine Learning Models

Two unsupervised machine learning algorithms were implemented:

### 1. K-Means Clustering

- Elbow Method for optimal cluster selection
- Cluster visualization using PCA
- Cluster distribution analysis

### 2. DBSCAN Clustering

- Density-based clustering
- Automatic outlier detection
- PCA visualization

---

## 📈 Model Evaluation

The clustering models were evaluated using:

- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Score

These metrics help determine the quality and compactness of the generated clusters.

---

## 📉 Visualizations

The project includes:

- Missing Value Plot
- Correlation Heatmap
- Histograms
- Boxplots
- Scatter Plots
- Elbow Curve
- PCA Cluster Visualization
- Cluster Distribution Charts

---

## 📁 Project Structure

```
MinorProject2/
│
├── 📁 Dataset/
│   └── city_day.csv
│
├── 📁 Notebook/
│   └── Air_Quality_Clustering.ipynb
│
├── 📁 models/
│   ├── kmeans_model.pkl
│   ├── dbscan_model.pkl
│
├── 📁 Images/
│   ├── heatmap.png
│   ├── missing_values.png
│   ├── aqi_distribution.png
│   ├── boxplots.png
│   ├── pm25_vs_aqi.png
│   ├── city_wise_aqi.png
│   ├── elbow_method.png
│   ├── kmeans_clusters.png
│   ├── dbscan_clusters.png
│   └── cluster_distribution.png
│
├── 📁 Report/
│   ├── Minor_Project_Report.pdf
│   └── Air_Quality_Clustered.csv
│
├── README.md
└── .gitignore
```

---

## ⚙ Installation

Clone the repository

```bash
git clone https://github.com/ay1874004-svg/Air_Quality_clustering
```

Move into the project directory

```bash
cd MinorProjecrt2
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

## ▶ How to Run

1. Open the Jupyter Notebook.
2. Place **city_day.csv** in the project directory.
3. Run all notebook cells sequentially.
4. The notebook will:
   - Clean the data
   - Perform EDA
   - Train K-Means and DBSCAN models
   - Evaluate both models
   - Save trained models
   - Export the clustered dataset

---

## 💾 Saved Models

The following files are generated after training:

- `kmeans_model.pkl`
- `dbscan_model.pkl`

These files can be loaded later for inference without retraining.

---

## 📌 Results

- Successfully clustered air quality observations into meaningful groups.
- Compared K-Means and DBSCAN using standard clustering evaluation metrics.
- Visualized clusters using Principal Component Analysis (PCA).
- Identified pollution patterns across different Indian cities.

---

## 🚀 Future Improvements

- Experiment with Hierarchical Clustering.
- Apply Gaussian Mixture Models (GMM).
- Develop an interactive Streamlit web application.
- Build a Power BI dashboard for pollution insights.
- Incorporate real-time AQI data from public APIs.

---

## 📚 Learning Outcomes

Through this project, the following concepts were learned:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Scaling
- Unsupervised Machine Learning
- K-Means Clustering
- DBSCAN Clustering
- Principal Component Analysis (PCA)
- Model Evaluation
- Model Serialization using Pickle

---

## 👨‍💻 Author

**Adarsh Yadav**

Github: https://github.com/ay1874004-svg

Linkedin: https://www.linkedin.com/in/adarsh-yadav-1a4766328/

---

## 📄 License

This project is created for academic and educational purposes.