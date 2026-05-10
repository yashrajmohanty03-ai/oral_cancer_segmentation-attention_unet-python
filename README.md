# 🩺 Oral Cancer Segmentation using Attention U-Net

---

# 📑 Table of Contents

- <a href="#overview">Overview</a>
- <a href="#problem-statement">Problem Statement</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#methods">Methods</a>
- <a href="#key-insights">Key Insights</a>
- <a href="#model-output">Dashboard / Model / Output</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#results--conclusion">Results & Conclusion</a>
- <a href="#future-work">Future Work</a>
- <a href="#author--contact">Author & Contact</a>

---

<h2><a class="anchor" id="overview"></a>Overview</h2>

This project focuses on automatic segmentation of oral cancer lesions from medical images using an Attention U-Net architecture with a pretrained ResNet34 encoder. The system helps identify affected regions accurately and supports AI-assisted medical diagnosis.

A complete deep learning pipeline was developed including preprocessing, augmentation, training, validation, prediction, and segmentation visualization.

---

<h2><a class="anchor" id="problem-statement"></a>Problem Statement</h2>

Manual segmentation of oral cancer lesions from clinical images is:

- Time-consuming
- Dependent on expert analysis
- Prone to human error
- Difficult for large-scale screening

This project aims to:

- Automatically detect lesion regions
- Generate accurate segmentation masks
- Improve early-stage diagnosis assistance
- Support medical image analysis using AI

---

<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- Oral medical lesion image dataset
- COCO format segmentation annotations
- Separate train and validation datasets
- Pixel-wise lesion masks generated from annotations

### Dataset Structure

```bash
oral_cancer_lesion/
│
├── train/
│   ├── images/
│   └── _annotations.coco.json
│
├── valid/
│   ├── images/
│   └── _annotations.coco.json
│
└── test/
    └── images/
```

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Python
- PyTorch
- OpenCV
- Albumentations
- segmentation-models-pytorch
- NumPy
- Matplotlib
- pycocotools
- Jupyter Notebook

---

<h2><a class="anchor" id="methods"></a>Methods</h2>

### Data Preprocessing

- Image resizing
- Normalization
- COCO mask generation

### Data Augmentation

Applied augmentations:

- Horizontal Flip
- Vertical Flip
- Rotation
- Brightness & Contrast
- Gaussian Noise

### Model Architecture

The project uses:

- Attention U-Net
- ResNet34 pretrained encoder
- Encoder-decoder segmentation pipeline
- Attention gates for lesion focus

### Optimization Techniques

- Dice Loss + BCE Loss
- Adam Optimizer
- Learning Rate Scheduler
- Early Stopping

---

<h2><a class="anchor" id="key-insights"></a>Key Insights</h2>

- Attention gates improved segmentation focus on lesion areas
- Data augmentation improved model generalization
- Dice Loss enhanced segmentation overlap performance
- Pretrained encoder improved feature extraction quality

---

<h2><a class="anchor" id="model-output"></a>Dashboard / Model / Output</h2>

### Workflow

```text
Input Image
     ↓
Preprocessing
     ↓
Attention U-Net
     ↓
Predicted Segmentation Mask
     ↓
Overlay Visualization
```

---

## 🖼️ Sample Predictions

| Original Image | Ground Truth Mask | Predicted Mask |
|---|---|---|
| ![](images/input1.png) | ![](images/mask1.png) | ![](images/pred1.png) |

---

## 🔍 Overlay Visualization

| Original Image | Overlay Output |
|---|---|
| ![](images/input2.png) | ![](images/overlay2.png) |

---

## 📊 Evaluation Metrics

| Metric | Description |
|---|---|
| Dice Score | Measures overlap between prediction and ground truth |
| IoU Score | Measures segmentation accuracy |
| Precision | Correct positive predictions |
| Recall | Lesion detection capability |

---

<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```bash
project/
│
├── data/
├── images/
├── notebooks/
├── outputs/
├── models/
├── train.py
├── predict.py
├── requirements.txt
└── README.md
```

---

<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

### Clone Repository

```bash
git clone https://github.com/Yashraj-hub448/oral-cancer-segmentation.git
cd oral-cancer-segmentation
```

### Install Dependencies

```bash
pip install pycocotools albumentations tqdm segmentation-models-pytorch
```

### Run Training

```bash
python train.py
```

OR

```bash
jupyter notebook
```

### Generate Predictions

Load the trained model and perform inference on test images.

---

<h2><a class="anchor" id="results--conclusion"></a>Results & Conclusion</h2>

### Results

The model successfully:

- Detected oral cancer lesion regions
- Generated accurate segmentation masks
- Achieved strong Dice and IoU performance

### Conclusion

Attention U-Net with a pretrained ResNet34 encoder demonstrated effective performance for oral cancer lesion segmentation and highlighted the importance of deep learning in medical imaging applications.

---

<h2><a class="anchor" id="future-work"></a>Future Work</h2>

Future enhancements include:

- Grad-CAM Explainable AI integration
- Real-time deployment using Flask/Streamlit
- Multi-class lesion segmentation
- Hyperparameter optimization
- Web & mobile deployment
- Larger clinical dataset training

---

<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

## Yashraj Mohanty

### Areas of Interest

- Deep Learning
- Computer Vision
- Medical Image Analysis
- Explainable AI

### Contact

- GitHub: github.com/yashrajmohanty03-ai
- LinkedIn: linkedin.com/in/yashraj-mohanty
- Email: yashrajmohanty3@gmail.com

---

