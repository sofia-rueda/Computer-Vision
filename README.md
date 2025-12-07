# 🌤️ Weather Image Classification Using CNNs & Transfer Learning

##  Project Overview

This project focuses on classifying weather images into four categories: **Cloudy, Rain, Shine, and Sunrise** using Convolutional Neural Networks (CNNs).
Several models were developed and compared—including a baseline CNN, an augmented CNN, early-stopping CNN, VGG16, and ResNet—to evaluate how different training strategies and architectures affect performance.

The goal was to understand how preprocessing, augmentation, and transfer learning impact image classification accuracy on a relatively small dataset.

---

##  Dataset

The dataset used is the Multi-class Weather Dataset, available publicly on Kaggle:

➡️ https://www.kaggle.com/datasets/pratik2901/multiclass-weather-dataset/data

It contains weather images categorized into four classes:

* Cloudy

* Rain

* Shine

* Sunrise
  
After preprocessing and splitting, the final test set contains 171 images.

---

##  Methods & Preprocessing

### **Image Preparation**

* Images resized to **150×150** or **224×224** depending on model.
* Normalized to the `[0, 1]` pixel range.
* Used Keras `ImageDataGenerator` for loading and preprocessing.

### **Data Augmentation**

Applied to improve generalization:

* Rotation (±15°)
* Horizontal flips
* Width/height shifts
* Zoom
* Brightness adjustments
* Minor shear

This significantly improved model performance—especially for the baseline CNN.

---

##  Models Implemented

### **1️⃣ Baseline CNN**

A lightweight custom convolutional model including:

* Conv2D → MaxPool layers
* Dense + Dropout
* Softmax output for 4 classes

Accuracy: **64%**

---

### **2️⃣ Augmented CNN**

Same model as baseline but trained with strong augmentation.
Accuracy improved to **81%**.

---

### **3️⃣ Early Stopping CNN**

Baseline model + augmentation + early stopping to prevent overfitting.

This version reached **91%**, showing the effectiveness of regularization.

---

### **4️⃣ VGG16 (Transfer Learning)**

Pretrained ImageNet model with:

* Frozen base layers
* Custom dense head
* Fine-tuning

Performance: **95%**, the best overall.

---

### **5️⃣ ResNet50**

Also pretrained, but performance was weak on this dataset (≈44%).
Likely due to:

* Overfitting
* Dataset size
* Architecture mismatch for small images

---

##  Results Summary

| Model                       | Accuracy         |
| --------------------------- | ---------------- |
| Baseline CNN                | 64%              |
| Augmented CNN               | 81%              |
| CNN + Early Stopping        | **91%**          |
| **VGG16 Transfer Learning** | ⭐ **95%** (Best) |
| ResNet                      | 44%              |

All classification reports and confusion matrices are included in the **Appendix** section of the PDF report.

---

##  Visuals Included

The full report includes:

* Training & validation accuracy curves
* Loss curves
* Confusion matrices for each model
* Classification reports
* Sample predictions

---

##  Key Findings

* **Data augmentation** dramatically improves baseline CNN performance.
* **Early stopping** prevents overfitting and stabilizes accuracy.
* **Transfer learning**, especially with **VGG16**, significantly outperforms all custom models.
* **ResNet** underperformed, likely due to dataset size and complexity.

---

##  Future Improvements

Future extensions to improve performance include:

Expanding the dataset to improve robustness, applying more extensive fine-tuning—particularly for models like ResNet—experimenting with modern architectures such as EfficientNet or Vision Transformers (ViT), and using class-balanced sampling to reduce bias and strengthen performance across underrepresented classes.

---

##  Full Report

A full PDF report is included in the repository with:

* Methods
* Model architectures
* Training details
* Results
* Appendices (accuracy/loss plots, confusion matrices, classification reports)

---

##  References

* TensorFlow / Keras documentation
* VGG16 & ResNet ImageNet papers
* Kaggle weather images dataset
* Tutorials on CNNs and transfer learning


