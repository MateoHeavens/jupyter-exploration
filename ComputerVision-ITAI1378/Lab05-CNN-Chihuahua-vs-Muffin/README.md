# CNN: Chihuahua vs Muffin

**Notebook:** [CNN_Chihuahua_vs_Muffin.ipynb](CNN_Chihuahua_vs_Muffin.ipynb)

## Problem Statement
Improve on the fully connected network from [Lab 04](../Lab04-Neural-Network-Chihuahua-vs-Muffin/) by using a convolutional neural network that keeps the spatial structure of the image.

## Approach
- Built a CNN in PyTorch with three convolutional blocks (32, 64, and 128 filters)
- Applied training-time data augmentation and normalization
- Trained for 10 epochs and tracked training and validation loss and accuracy

## Results
- Final validation accuracy: **96.7%** (validation loss 0.141)
- Final training accuracy: 94.2%

Figures are saved in [results/](results/).

## Key Findings
- Convolutions learn local features such as edges, fur, and texture, and lifted validation accuracy from 80% to 96.7%.
- Validation accuracy above training accuracy shows that augmentation and dropout kept the model from overfitting.

## Technologies Used
Python, PyTorch, torchvision, torchsummary, NumPy, Matplotlib

## Dataset
[Chihuahua vs Muffin workshop dataset](https://github.com/patitimoner/workshop-chihuahua-vs-muffin), cloned inside the notebook. It is not stored in this repository.

## How to Run
Open the notebook in Google Colab, choose a GPU runtime, and run all cells.
