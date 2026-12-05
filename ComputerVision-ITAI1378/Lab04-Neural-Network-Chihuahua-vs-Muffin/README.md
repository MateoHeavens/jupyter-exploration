# Neural Network: Chihuahua vs Muffin

**Notebook:** [Neural_Network_Chihuahua_vs_Muffin.ipynb](Neural_Network_Chihuahua_vs_Muffin.ipynb)

## Problem Statement
Chihuahua faces and blueberry muffins look surprisingly alike. This lab trains a first neural network to tell them apart.

## Approach
- Built a fully connected network in PyTorch (128, 64, and 32 hidden units with dropout)
- Loaded separate train and validation folders with `torchvision.datasets.ImageFolder`
- Wrote the training loop with a loss function and optimizer and tracked accuracy per epoch

## Results
- Final training accuracy: 97.5%
- Final validation accuracy: 80.0%

Figures are saved in [results/](results/).

## Key Findings
- The gap between training and validation accuracy shows overfitting. A fully connected network flattens the image and loses spatial structure.
- That limitation is the motivation for the CNN in [Lab 05](../Lab05-CNN-Chihuahua-vs-Muffin/).

## Technologies Used
Python, PyTorch, torchvision, Matplotlib, tqdm

## Dataset
[Chihuahua vs Muffin workshop dataset](https://github.com/patitimoner/workshop-chihuahua-vs-muffin), cloned inside the notebook with `git clone`. It is not stored in this repository.

## How to Run
Open the notebook in Google Colab and run all cells. A GPU runtime is optional.
