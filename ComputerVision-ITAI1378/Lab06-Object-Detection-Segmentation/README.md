# Object Detection and Image Segmentation with YOLO11

**Notebook:** [YOLO11_Detection_and_Segmentation.ipynb](YOLO11_Detection_and_Segmentation.ipynb)
**Written report:** [Lab06_Report_Abraham_Barreto.docx](Lab06_Report_Abraham_Barreto.docx)

## Problem Statement
Classification says *what* is in an image. Many real applications also need *where* each object is and its exact outline. This lab compares classification, detection, and segmentation.

## Approach
- Ran pretrained YOLO11n to detect objects with bounding boxes and confidence scores
- Read the model output: classes, boxes, and scores
- Tested how the confidence threshold trades missed objects against false alarms
- Ran YOLO11n-seg for instance segmentation masks
- Explained IoU (intersection over union) as the overlap measure behind detection evaluation

## Results
Detection and segmentation outputs on several test images are saved in [results/](results/).

## Key Findings
- Lowering the confidence threshold finds more objects but adds false positives. Raising it does the opposite.
- Segmentation gives pixel-level outlines that boxes cannot, at a higher compute cost.
- Pick the task to fit the job: counting needs detection, measuring shape or area needs segmentation.

## Technologies Used
Python, Ultralytics YOLO11, NumPy, Matplotlib, Pillow

## Dataset
Pretrained YOLO11 weights (trained on [COCO](https://cocodataset.org)) download automatically. Test images load from Ultralytics sample URLs. No dataset is stored in this repository.

## How to Run
Open the notebook in Google Colab and run all cells. `ultralytics` is installed in the first cell.
