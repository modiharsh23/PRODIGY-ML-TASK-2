# **Customer Segmentation using K-Means Clustering**

This repository contains a machine learning project that performs customer segmentation for a retail store using the K-means clustering algorithm. The model groups customers based on their annual income and spending score, identifying distinct personas for targeted marketing.

## **Table of Contents**
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results and Interpretation](#results-and-interpretation)
- [How to Run](#how-to-run)
- [Libraries Used](#libraries-used)

## **Project Overview**
The goal of this project is to apply unsupervised machine learning to segment customers into different groups based on their purchasing behavior. By understanding these segments, a retail business can develop more effective and personalized marketing strategies. The notebook walks through the entire process, from data exploration to cluster interpretation.

## **Dataset**
The dataset used is the **Mall Customer Segmentation Data**, sourced from [Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python). It contains basic information about mall customers.

**Features used for clustering:**
- **`Annual Income (k$)`**
- **`Spending Score (1-100)`**: A score assigned to customers based on their spending behavior.

## **Methodology**
The project is structured into the following key steps:
1.  **Data Loading and Exploration**: The dataset is loaded and inspected for quality, and the distributions of key features are visualized.
2.  **Optimal Cluster Determination**: The **Elbow Method** is used to find the optimal number of clusters (K). This method calculates the Within-Cluster Sum of Squares (WCSS) for different values of K, and the "elbow" point on the resulting plot indicates the best K.
3.  **Model Training**: A `KMeans` model from scikit-learn is trained on the data using the optimal K value (which was determined to be 5).
4.  **Cluster Visualization**: The resulting customer segments are visualized using a scatter plot, with each cluster color-coded for clarity.

## **Results and Interpretation**

The K-means algorithm successfully identified 5 distinct customer segments:

| Cluster | Persona         | Characteristics                    | Marketing Strategy                                  |
|---------|-----------------|------------------------------------|-----------------------------------------------------|
| 1       | **Careful** | High Income, Low Spending Score    | Focus on quality, durability, and investment value. |
| 2       | **Standard** | Average Income, Average Spending   | Target with standard promotions and loyalty programs. |
| 3       | **Target (VIPs)**| High Income, High Spending Score   | Offer exclusive deals and early access to new items. |
| 4       | **Careless** | Low Income, High Spending Score    | Promote sales, credit options, and frequent-buyer rewards. |
| 5       | **Sensible** | Low Income, Low Spending Score     | Attract with discounts and value-for-money offers.  |

## **How to Run**
1.  Clone this repository to your local machine:
    ```bash
    git clone https://github.com/modiharsh23/PRODIGY-ML-TASK-2.git
    ```
2.  Navigate to the project directory:
    ```bash
    cd https://github.com/modiharsh23/PRODIGY-ML-TASK-2.git
    ```
3.  Install the required libraries:
    ```bash
    pip install numpy pandas matplotlib seaborn scikit-learn
    ```
4.  Download the `Mall_Customers.csv` file from the Kaggle link provided above and place it in a `DATA` subfolder.

5.  Open and run the `Task-2.ipynb` notebook in a Jupyter environment (like Jupyter Notebook or JupyterLab).

## **Libraries Used**
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`