# 📓 Notebooks

This folder contains Jupyter/Kaggle notebook used in the **Iranian Cars Detection (13 Classes) — YOLOv8** project.

## Contents
- **iranian-car-detection-yolov8.ipynb** — Complete pipeline for:
  - Loading dataset
  - Training YOLOv8 model
  - Evaluating on the test split (mAP, Precision, Recall)
  - Plotting metrics (loss curves, PR/F1/P/R curves, confusion matrix)
  - Running sample predictions

## Usage
1. Open the notebook in **Kaggle** or **Google Colab**.
2. Ensure dependencies are installed:
   ```bash
   pip install -r ../requirements.txt
   ```
3. Run cells sequentially for full reproduction of results.

## Notes
- The primary notebook is optimized for Kaggle GPU (2 * T4) -> [Kaggle Notebook Link](https://www.kaggle.com/code/hosseinmashayekhi/iranian-car-detection-yolov8)

- You may need to adjust file paths if running locally.