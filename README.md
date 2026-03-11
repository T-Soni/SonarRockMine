# Sonar Rock vs. Mine Prediction

## Project Overview
This project focuses on underwater object detection using sonar data. The goal is to build a machine learning model capable of distinguishing between **Rocks** and **Naval Mines** (metal cylinders) based on sonar frequency patterns.

## Technical Stack
* **Language:** Python
* **Data Analysis:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (Logistic Regression)

## Dataset
The dataset contains 60 frequency patterns for each observation, labeled as:
* **R:** Rock
* **M:** Mine (Metal Cylinder)

## Project Workflow
1. **Data Preprocessing:** Analyzed statistical measures of the dataset using Pandas.
2. **Train-Test Split:** Divided the data into training and testing sets to evaluate model generalization.
3. **Model Implementation:** Trained a **Logistic Regression** model, which is highly effective for binary classification tasks.
4. **Performance Evaluation:** Achieved high accuracy scores on both training and test datasets.

## How to Run
1. Ensure you have Python installed.
2. Install dependencies: `pip install numpy pandas scikit-learn`
3. Open the `SonarRockMine.ipynb` file in VS Code or Jupyter Notebook and run all cells.
