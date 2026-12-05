
# COMP-641-Mushroom-Classification

## Project Description

Mushroom identification can be a difficult and potentially dangerous task, particularly for individuals with limited experience in mushroom foraging. Many poisonous mushrooms share similar physical characteristics with edible mushrooms, making it difficult to distinguish between the two. Incorrectly identifying a poisonous mushroom as edible can result in serious illness or even death. As mushroom foraging has become an increasingly popular recreational activity, there is an opportunity to explore how machine learning can assist with mushroom classification.

The purpose of our project was to develop and evaluate machine learning models capable of classifying mushrooms as either edible or poisonous based on their physical characteristics. These characteristics include cap shape, cap color, odor, gill color, spore print color, and other observable attributes. Our project addresses a supervised binary classification problem in which each mushroom is assigned to one of two classes. We developed multiple models to determine which is the best at classifying the mushrooms. There are no stakeholders at risk in our model creation and evaluation.

## Setup

### Jupyter Notebook (Anaconda)

If you are using Jupyter Notebook through Anaconda and have the latest version installed, no additional setup is required. Simply download the project files, open the notebooks, and run the cells.

If you do not have Anaconda installed, refer to the following resource for installation instructions:

- [Installing Jupyter Notebook on Windows](https://www.geeksforgeeks.org/installation-guide/install-jupyter-notebook-in-windows/)

### Visual Studio Code

If you are using Visual Studio Code, ensure that you have the following extensions installed:

- Python
- Jupyter

You should also be using Python version 3.10.2 or later.

Before running the notebooks, install the necessary packages and libraries by entering the following command in the first code cell:

```python
%pip install -U pandas numpy matplotlib seaborn scikit-learn scipy mlxtend
```

Once the packages have been installed, you should be able to run all notebook cells.

## Folder and File Structure

The main `COMP-641-Mushroom-Classification` folder contains four Jupyter notebooks, the mushroom dataset (`mushroom.csv`), and this README file.

Each notebook contains a different machine learning model or analysis used in the classification project:

| Notebook | Description |
|---|---|
| `Knn.ipynb` | Implements the K-Nearest Neighbors (KNN) classification model. |
| `LogisticRegression.ipynb` | Implements the Logistic Regression classification model. |
| `RandomForest.ipynb` | Implements the Random Forest classification model. |
| `MushroomClassification.ipynb` | Contains exploratory data analysis (EDA), correlation analysis using Chi-Square and Cramér's V, and the Naive Bayes classification model. |

Each notebook also includes some form of exploratory data analysis (EDA) and an evaluation of the respective model's performance.


