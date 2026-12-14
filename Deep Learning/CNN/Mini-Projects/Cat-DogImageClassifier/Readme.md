# 🐱🐶 Cat vs. Dog Image Classifier

[![Open In Colab](https://google.com)](https://google.com)
![Python](https://shields.io)
![TensorFlow](https://shields.io)
![OpenCV](https://shields.io)

A **Convolutional Neural Network (CNN)** deep learning model built with TensorFlow and Keras to classify images as either a **Cat** or a **Dog**, complete with a custom inference pipeline for testing on new images.

---

## 📌 Project Overview

Image classification is a foundational task in Computer Vision. This project demonstrates how a CNN extracts spatial features—such as edges, textures, ear shapes, and facial structures—to distinguish between cats and dogs with high accuracy.

### ✨ Key Features
* **End-to-End Pipeline:** Covers data loading, preprocessing, model architecture, training, evaluation, and single-image inference.
* **Image Normalization & Resizing:** Standardizes input images to `256 × 256 × 3` RGB tensors scaled to `[0, 1]`.
* **Custom Inference Script:** Allows uploading any new `.jpg` or `.png` image in Google Colab to get instant class predictions.

---

## 🛠️ Tech Stack

| Category | Tools & Libraries |
| :--- | :--- |
| **Language** | Python |
| **Deep Learning** | TensorFlow, Keras |
| **Image Processing** | OpenCV (`cv2`), NumPy |
| **Visualization** | Matplotlib |
| **Environment** | Google Colab |

---

## 🧠 Model & Pipeline Architecture

```text
Input Image (256x256x3)
       │
       ▼
Normalization (/ 255.0)
       │
       ▼
Convolutional & Pooling Layers (Feature Extraction)
       │
       ▼
Flatten & Dense Layers (Classification Head)
       │
       ▼
Sigmoid Output (< 0.5 ➔ 🐱 Cat | ≥ 0.5 ➔ 🐶 Dog)
```

---

## 🚀 How to Run

### 1. Run in Google Colab (Recommended)
Click the **"Open in Colab"** badge at the top of this README to launch the notebook directly in your browser with GPU support.

### 2. Test on Your Own Image
1. Run all training cells in the notebook.
2. Upload a test image (e.g., `cat.jpg` or `dog.jpg`) into the Colab `/content/` directory.
3. Run the **Inference** section at the bottom of the notebook:

```python
# Resize and normalize image
test_img_resized = cv2.resize(test_img_rgb, (256, 256))
test_input = test_img_resized.reshape((1, 256, 256, 3)) / 255.0

# Predict class
prediction = model.predict(test_input)
print("Prediction:", "It's a CAT! 🐱" if prediction[0][0] < 0.5 else "It's a DOG! 🐶")
```

---

## 📂 Repository Structure

```text
Cat-DogImageClassifier/
├── cats_vs_dog_ImageClassifier.ipynb   # Main model training & inference notebook
└── README.md                           # Project documentation
```

---

## 📈 Future Improvements
* [ ] Add **Data Augmentation** (random flips, rotations, zoom) to reduce overfitting.
* [ ] Experiment with **Transfer Learning** (e.g., MobileNetV2, VGG16, ResNet50).
* [ ] Deploy the trained model as an interactive web app using **Gradio** or **Streamlit**.

---

<p align="center">
  Made with ❤️ as part of the <b>Python-ML-DL-Learning-Hub</b>
</p>
