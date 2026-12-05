# Classical Machine Learning Face Recognition

**Notebook:** [Classical_ML_Face_Recognition.ipynb](Classical_ML_Face_Recognition.ipynb)

## Problem Statement
Identify which of 40 people appears in a face image using hand-crafted features and classical machine learning instead of deep learning.

## Approach
- Split the data into train, validation, and test sets
- Extracted HOG (edge and gradient) and LBP (texture) features
- Trained and compared SVM, Random Forest, and k-NN classifiers
- Used validation scores and cross-validation to detect overfitting

## Results
- An overfit model scored 100% on training data but only 38.8% on validation, a clear example of memorizing rather than learning.
- The best validation accuracy reported in the notebook was 92.5%.
- 5-fold cross-validation averaged 77.9% ± 7.5%.

Figures are saved in [results/](results/).

## Key Findings
- High training accuracy alone says nothing about real performance. Validation and cross-validation are what count.
- Feature choice matters as much as classifier choice: HOG captures shape, LBP captures texture.

## Technologies Used
Python, scikit-learn, scikit-image, OpenCV, NumPy, Matplotlib, Seaborn

## Dataset
[Olivetti Faces](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_olivetti_faces.html) (400 images, 40 people), loaded with `sklearn.datasets.fetch_olivetti_faces()`. It is not stored in this repository.

## How to Run
Open the notebook in Google Colab and run all cells.
