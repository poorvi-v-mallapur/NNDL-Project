# Automated Blood Cell Detection Using Deep Learning (YOLO)

This project automates the detection and counting of human blood cells using the YOLOv11n deep learning model on microscopic images. It aims to speed up laboratory workflows and improve accuracy in medical diagnostics.

## 📌 Project Overview
- **Objective:** Automate blood cell detection and classification using YOLOv11n for fast, accurate hematological diagnostics.
- **Target Cells:** RBCs, WBCs, and Platelets.
- **Dataset:** BCCD (Blood Cell Count Detection Dataset) – 732 annotated images.
- **Model:** YOLOv11n (Ultralytics implementation).

## 🛠️ Technologies Used
- **Programming Language:** Python 3.8
- **Framework:** PyTorch
- **Object Detection:** Ultralytics YOLOv11n
- **Environment:** Google Colab (GPU)
- **Image Processing:** OpenCV
- **Annotation Tool:** LabelImg

## 📈 Results
| Metric           | YOLOv11n |
|------------------|----------|
| mAP@0.5          | 90.50%   |
| Inference Speed  | 3.9 ms   |
| Precision        | 0.96     |
| Recall           | 0.91     |

## References

- Dataset: BCCD (Kaggle/Roboflow)
- Research Paper: Deep Learning in Hematology: YOLO11n for Blood Cell Detection (IJCACET 2025)
- Framework: Ultralytics YOLO
- Tools: Google Colab, PyTorch, OpenCV, LabelImg
