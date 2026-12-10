# Human Activity Pattern Clustering

## Project Overview

This project focuses on discovering human activity patterns using unsupervised machine learning techniques.

It uses smartphone sensor measurements collected through accelerometer and gyroscope sensors to identify groups of similar movement patterns.

The project uses the UCI Human Activity Recognition Using Smartphones dataset.

## Dataset

The dataset contains:
- 10,299 samples.
- 561 original sensor features.
- 30 participants.
- 6 physical activities.

### Activities
- Walking
- Walking Upstairs
- Walking Downstairs
- Sitting
- Standing
- Laying

Dataset Source:
[UCI Human Activity Recognition Using Smartphones](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)

## Project Workflow

1. Dataset Collection and Understanding
2. Data Cleaning and Preparation
3. Exploratory Data Analysis (EDA)
4. Feature Engineering and Feature Selection
5. Feature Scaling and Dimensionality Reduction using PCA
6. Clustering Model Implementation
7. Model Evaluation and Comparison
8. Final Model Selection

## Clustering Algorithms

The project explores the following algorithms:

- K-Means
- K-Means++ Initialization
- Bisecting K-Means
- DBSCAN

MiniBatchKMeans is also considered as an additional scalable model variant.

## Evaluation Metrics

The clustering models are evaluated using suitable unsupervised learning metrics:

- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Score

Activity labels are kept separate from clustering inputs and are used only for post-clustering interpretation.

## Technologies Used

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Joblib
- Streamlit

## Repository Structure

```text
Human-Activity-Pattern-Clustering/
│
├── notebooks/
├── data/
├── models/
├── results/
├── app/
├── README.md
├── requirements.txt
└── .gitignore
