# Vision Transformers and Vision-Language Models

**Notebook:** [ViT_and_SmolVLM.ipynb](ViT_and_SmolVLM.ipynb)

## Problem Statement
Modern vision models can answer questions about an image in plain language. This lab explores how Vision Transformers see images and uses a small vision-language model for practical tasks.

## Approach
- Split images into patches to see how a Vision Transformer turns an image into tokens
- Loaded `HuggingFaceTB/SmolVLM-500M-Instruct` with Hugging Face Transformers
- Asked the model questions about images, then reused the same model for several jobs
- Applied it to a workforce task: writing accessibility alt text for images

## Results
Model answers and visualizations are in the notebook. Saved figures are in [results/](results/).

## Key Findings
- A ViT treats an image like a sentence of patch tokens, so the same transformer ideas from NLP apply to vision.
- One instruction-tuned VLM can caption, answer questions, and write alt text with only a change of prompt.
- Small VLMs are fast and cheap but can miss details or invent them, so outputs need human review.

## Technologies Used
Python, PyTorch, Hugging Face Transformers, SmolVLM, Matplotlib, Pillow

## Dataset
Sample images are downloaded inside the notebook (Hugging Face documentation images and Ultralytics samples). No dataset is stored in this repository.

## How to Run
Open the notebook in Google Colab with a T4 GPU runtime and run all cells.
