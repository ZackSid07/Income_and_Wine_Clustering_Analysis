# Machine Learning Clustering Lab: K-Means & DBSCAN

Welcome! This repository contains a simple, easy-to-understand machine learning project that demonstrates how to group similar data together. This process is called **Clustering**.

We use two popular machine learning algorithms in this project:
1. **K-Means Clustering:** Groups data into a specific number of clusters (groups).
2. **DBSCAN:** Groups data based on how densely packed the points are and easily identifies "noisy" data or outliers.

## Project Overview

This project is divided into three simple experiments to show how clustering works on different types of data:

### Experiment 1: Income Dataset (Simple 2D Data)
* **What we did:** We took a dataset containing people's `Age` and `Income`.
* **Goal:** Group people into 3 clusters based on how much they earn relative to their age.
* **Why it's easy:** Because there are only 2 features (Age and Income), we can easily draw a standard X/Y graph to see the groups perfectly!

### Experiment 2: Wine Dataset (Complex Multi-Featured Data)
* **What we did:** We used a dataset describing different types of wine. Instead of just 2 features, this dataset has **13 features** (like Alcohol content, Malic Acid, Color Intensity, etc.).
* **Goal:** Group the wines into 3 distinct categories.
* **The Challenge:** You can't draw a 13-dimensional graph! 
* **The Solution:** We used a math trick called **PCA (Principal Component Analysis)**. PCA "squashes" the 13 features down to just 2 features, so we can easily draw a graph and look at our clusters.

### Experiment 3: DBSCAN on a 1D Array (Finding Outliers)
* **What we did:** We created a simple list of numbers. Most numbers were close together, but a few were completely random.
* **Goal:** Use DBSCAN to find the numbers that belong together and label the random, isolated numbers as "Noise" (labeled as `-1`).

## Technologies Used
This project is written in **Python** and is designed to run in **Google Colab**. It uses the following standard libraries:
* `pandas` & `numpy`: For reading and handling the data.
* `scikit-learn`: The main machine learning library used for K-Means, DBSCAN, PCA, and calculating scores.
* `matplotlib`: For drawing the beautiful graphs.

## How to Run This Code

You don't need to install anything on your computer to run this! 

1. **Open Google Colab:** Go to [colab.research.google.com](https://colab.research.google.com/).
2. **Upload the Notebook:** Upload the `.ipynb` file from this repository.
3. **Upload the Datasets:** * Look at the left-hand menu in Colab and click the **Folder icon** (Files).
   * Click the **Upload icon** and upload the two datasets included in this repo: `k-means.csv` and `wine-clustering.csv`.
4. **Run the Code:** Click the "Play" button on each block of code from top to bottom. 

## Understanding the Results (Evaluation)

To know if our machine learning model did a "good job", we calculate a **Silhouette Score**.
* **What is it?** It is a score from `-1` to `+1`. 
* **How to read it:** * A score close to **+1** means the groups are perfectly separated and well-defined (Great job!).
  * A score close to **0** means the groups are overlapping and a bit messy.
  * A **negative** score means the data was grouped into the wrong clusters.

In this project, you will see the code print out these scores so you can mathematically prove how well the algorithms worked!
