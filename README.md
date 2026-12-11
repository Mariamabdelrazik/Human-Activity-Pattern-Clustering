# Human Activity Pattern Clustering

## Project Overview
This project applies unsupervised machine learning techniques to Human Activity Recognition (HAR) sensor data. The main goal is to discover patterns and group similar human activities using smartphone accelerometer and gyroscope measurements.

The project focuses on data understanding, cleaning, exploratory data analysis, feature engineering, dimensionality reduction, clustering, and model evaluation.

## Dataset

We use the **UCI Human Activity Recognition (HAR) Using Smartphones Dataset**.

**Dataset Link:**  
https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones

### Dataset Information
- **Total Samples:** 10,299
- **Original Features:** 561
- **Subjects:** 30
- **Activities:** 6
- **Training Samples:** 7,352
- **Testing Samples:** 2,947
- **Sensor Types:** Accelerometer and Gyroscope

### Activities
1. Walking
2. Walking Upstairs
3. Walking Downstairs
4. Sitting
5. Standing
6. Laying

The dataset contains sensor measurements collected from 30 volunteers performing six different physical activities while carrying a smartphone on their waist.

It includes time-domain and frequency-domain features extracted from accelerometer and gyroscope signals. The data is already segmented into fixed-size windows.

## Project Workflow

### 1. Dataset Collection and Cleaning
- Load and understand the dataset.
- Explore dataset structure, columns, and data types.
- Check for missing values and duplicate records.
- Detect and analyze potential outliers.
- Prepare the cleaned dataset for further analysis.

### 2. Exploratory Data Analysis (EDA)
- Analyze feature distributions and descriptive statistics.
- Visualize sensor measurements.
- Explore feature correlations and relationships.
- Study activity and subject distributions.
- Identify important patterns and observations.

### 3. Feature Engineering and Preparation
- Remove identical features.
- Analyze highly correlated features.
- Compare different feature representations.
- Apply dimensionality reduction using PCA.
- Compare PCA on the original feature scale with StandardScaler followed by PCA.

### 4. Clustering
- Apply relevant clustering algorithms studied in the course.
- Experiment with different model parameters.
- Compare clustering results using different feature representations.
- Tune model hyperparameters using GridSearchCV where applicable.

### 5. Model Evaluation and Comparison
Evaluate clustering models using:
- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index

Compare the results and select the best-performing model based on clustering quality and other relevant considerations.

## Important Notes
- Activity labels and subject IDs are kept separate from clustering input features.
- Activity labels are used only for post-clustering interpretation and evaluation.
- Different preprocessing and dimensionality-reduction approaches are compared before selecting the final representation.

## Technologies Used
- Python
- Google Colab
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
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── Human_Activity_Pattern_Clustering.ipynb
│
├── data/
├── models/
├── results/
│
└── app/
    ├── app.py
    └── README.md
```

## Team Contributions

The project is divided among five team members:

- **Member 1:** Dataset Collection, Understanding, and Cleaning.
- **Member 2:** Exploratory Data Analysis (EDA).
- **Member 3:** Feature Engineering and Data Preparation.
- **Member 4:** Clustering Models and Hyperparameter Tuning.
- **Member 5:** Additional Clustering Models, Final Evaluation, Model Comparison, and GUI Development.

## Project Goal
The final goal is to identify meaningful patterns in human activity sensor data, compare different clustering approaches, and select the most suitable model based on evaluation results.
