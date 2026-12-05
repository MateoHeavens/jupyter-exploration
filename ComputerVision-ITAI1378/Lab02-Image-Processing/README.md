# Image Processing: From Pixels to Perception

**Notebook:** [Image_Processing_Pixels_to_Perception.ipynb](Image_Processing_Pixels_to_Perception.ipynb)

## Problem Statement
Before a model can recognize anything, an image has to be understood as data. This lab treats images as matrices of numbers and applies the basic operations that every computer vision pipeline builds on.

## Approach
- Loaded sample images and inspected their shape, data type, and RGB channels
- Converted to grayscale and applied point operations (brightness, contrast)
- Applied neighborhood filters: blurring, sharpening, and edge detection
- Analyzed histograms and improved contrast with histogram equalization and CLAHE

## Results
Saved figures in [results/](results/) show channel splits, filtered images, edge maps, and before-and-after histograms.

## Key Findings
- An image is an array, so most enhancements are simple array math with clipping to the 0 to 255 range.
- Edge detection and contrast enhancement make structure easier to see, which helps later feature extraction.
- CLAHE improves local contrast without washing out bright regions the way global equalization can.

## Technologies Used
Python, OpenCV, NumPy, Matplotlib, Pillow

## Dataset
Sample images are downloaded inside the notebook from Wikimedia Commons. No dataset upload is needed.

## How to Run
Open the notebook in Google Colab and run all cells.
