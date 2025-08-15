# 🚗 Iranian Cars Detection using YOLOv8  

This project detects **13 types of Iranian cars** using **YOLOv8** trained on a custom dataset collected and annotated manually and via Roboflow. The goal was to create a robust real-world detection system capable of working both on close-up and street-level images.

![YOLOv8 Detection Example](./results/realworld/realworld8.jpg)

---

## 📖 Project Overview  
We developed a custom object detection model for 13 popular Iranian car types:

- mazda-2000  
- nissan-zamiad  
- peugeot-206  
- peugeot-207i  
- peugeot-405  
- peugeot-pars  
- peykan  
- pride-111  
- pride-131  
- quik  
- renault-l90  
- samand  
- tiba2  

The model was trained on **close-range** images first, then augmented with **real-world street images** to improve performance.

---

## 📂 Dataset  
- **Initial set**: 100 images per class (~1300 total), close-up views.  
- Annotated with **Roboflow** in YOLOv8 format.  
- Applied augmentation:  
  - Resize: 640×640 px  
  - Rotation: ±10°  
  - Brightness: ±10%  
- Added **420 real-world street images** with multiple cars per image.  
- Final dataset split: **Train 70% / Valid 20% / Test 10%**.  
- Exported in **YOLOv8 format** for Colab training.  

---

## 🛠 Tools & Libraries Used
- [YOLOv8 by Ultralytics](https://github.com/ultralytics/ultralytics)
- Python 3.11
- Google Colab
- Roboflow (annotation & augmentation)
---

## ⚙ Model Training  
- Framework: **Ultralytics YOLOv8**  
- Model variant: `yolov8n.pt` (lightweight, fast)  
- Optimizer: **SGD** (default)  
- Epochs: 50 (with the option to resume training)  
- Image size: 640×640 px  
- Batch size: 16  

---

## 🔹 Train from Scratch
If you want to train the model from scratch(or see [Kaggle Notebook Link](https://www.kaggle.com/code/hosseinmashayekhi/iranian-car-detection-yolov8)):

 1. Prepare your dataset in YOLO format with `train/`, `val/`, and `test/` folders.

 2. Update `data.yaml` to include paths to your dataset.

 3. Run:

```bash
yolo task=detect mode=train model=yolov8n.pt data=data.yaml epochs=50 imgsz=640 batch=16
```

Resume training from a checkpoint:

```bash
yolo task=detect mode=train model=runs/detect/train/weights/last.pt data=data.yaml epochs=30 imgsz=640 batch=16
```
The best weights are saved as:
``````
runs/detect/train/weights/best.pt
``````

---

## 📊 Model Evaluation
**1-Internal Test Set (Dataset test split)**

- mAP@50: **0.89**

- mAP@50-95: **0.81**

- Precision: **91%**

- Recall: **83%**


**2-Real-World Test Set (Unseen street images)**

- mAP@50: **~0.79**

Noted class confusion between `peugeot-206` and `peugeot-207i` in some cases.

---

## 🔍 How to Use
**1.Install dependencies**
```bash
pip install ultralytics opencv-python matplotlib
```
**2. Load Pretrained Model for Inference**
```bash
from ultralytics import YOLO

# Load best weights
model = YOLO("best.pt")

# Run prediction
results = model.predict(source="path/to/image_or_folder", conf=0.4)

# Save results
results[0].save("output.jpg")

```

---

## 📈 Results
Example predictions on real-world images:

![photo](./results/realworld/realworld2.jpg)
![photo2](./results/realworld/realworld7.jpg)
![photo3](./results/realworld/realworld6.jpg)

---

## 📌 Challenges Faced
- Class imbalance (e.g., fewer nissan-zamiad images)

- Similarity between certain car models (e.g., peugeot-206 and peugeot-207i)

- Real-world images had occlusions, blur, and small objects

---

## 🚀 Future Work

- Collect more balanced real-world images.

- Fine-tune with larger YOLO variants for improved accuracy.

- Deploy as web app or mobile app for live detection.

---

## 📓 Notebook Access
- **View on GitHub:** [notebooks/iranian-car_detection-yolov8.ipynb](notebooks/iranian-car-detection-yolov8.ipynb)
- **Run on Kaggle (interactive):** [Kaggle Notebook Link](https://www.kaggle.com/code/hosseinmashayekhi/iranian-car-detection-yolov8)

