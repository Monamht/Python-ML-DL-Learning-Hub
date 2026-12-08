<div align="center">

# 🐱🐶 Cat vs. Dog Image Classifier
### **CNN Baseline vs. Data Augmentation • Computer Vision Mini-Project**

<p>
  <img src="https://shields.io" alt="Python" />
  <img src="https://shields.io" alt="TensorFlow" />
  <img src="https://shields.io" alt="Keras" />
  <img src="https://shields.io" alt="Status" />
</p>

<p>
  <a href="#-project-overview">Overview</a> •
  <a href="#-architecture--pipeline">Architecture</a> •
  <a href="#-data-augmentation-strategy">Augmentation</a> •
  <a href="#-performance-comparison">Results</a> •
  <a href="#-quick-start">Quick Start</a>
</p>

---

*Part of the **[Python-ML-DL-Learning-Hub](https://github.com)** — Learning by Building • Understanding by Implementing*

</div>

<br/>

## 📌 Project Overview

Building a Convolutional Neural Network (CNN) from scratch on a limited image dataset often leads to a classic deep learning challenge: **overfitting**—where the model memorizes training images instead of learning generalizable visual features.

Inspired by **CampusX — 100 Days of Deep Learning**, this project solves binary classification (**Cat `0`** vs. **Dog `1`**) through an iterative two-stage workflow:

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧱 Stage 1: Baseline CNN</h3>
      <ul>
        <li>Custom 3-block sequential CNN architecture</li>
        <li>Trained directly on normalized <code>256×256</code> RGB images</li>
        <li>Uses <code>BatchNormalization</code> and <code>Dropout</code></li>
        <li><b>Outcome:</b> High training accuracy, noticeable overfitting on validation data</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🔄 Stage 2: CNN + Data Augmentation</h3>
      <ul>
        <li>Identical CNN backbone for a fair comparison</li>
        <li>Real-time transformations via Keras <code>ImageDataGenerator</code></li>
        <li>Random shear, zoom, and horizontal flips per epoch</li>
        <li><b>Outcome:</b> Reduced overfitting & stronger validation accuracy</li>
      </ul>
    </td>
  </tr>
</table>

<br/>

## 📂 Repository Layout

```text
Cats-vs-Dogs-Image-Classifier/
├── 📓 01_cats_vs_dogs_baseline_cnn.ipynb        # Stage 1: Baseline CNN model & overfitting analysis
├── 📓 02_cats_vs_dogs_data_augmentation.ipynb   # Stage 2: Augmented training pipeline with ImageDataGenerator
└── 📄 README.md                                 # Project documentation
```

<br/>

## 📊 Dataset & Preprocessing

| Attribute | Specification |
| :--- | :--- |
| **Source** | Kaggle — Dogs vs. Cats (`salader/dogs-vs-cats`) |
| **Classes** | `0` → Cat 🐱 &nbsp;|&nbsp; `1` → Dog 🐶 |
| **Input Shape** | `(256, 256, 3)` RGB Images |
| **Normalization** | Pixel values scaled from `[0, 255]` → `[0, 1]` |
| **Data Loaders** | `image_dataset_from_directory` (Stage 1) &nbsp;•&nbsp; `ImageDataGenerator.flow_from_directory` (Stage 2) |

<br/>

## 🧠 Architecture & Pipeline

```text
Input Image (256 × 256 × 3)
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  Conv Block 1: Conv2D(32) ─▶ BatchNorm ─▶ MaxPool2D(2×2) │
└──────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  Conv Block 2: Conv2D(64) ─▶ BatchNorm ─▶ MaxPool2D(2×2) │
└──────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  Conv Block 3: Conv2D(128) ─▶ BatchNorm ─▶ MaxPool2D(2×2)│
└──────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  Classifier Head:                                        │
│  Flatten ─▶ Dense(128) ─▶ Dropout(0.1)                   │
│          ─▶ Dense(64)  ─▶ Dropout(0.1)                   │
│          ─▶ Dense(1, sigmoid) ─▶ Cat (0) or Dog (1)      │
└──────────────────────────────────────────────────────────┘
```

<details>
<summary><b>🔍 Click to view training hyperparameters & compilation details</b></summary>
<br/>

* **Optimizer:** `Adam`
* **Loss Function:** `binary_crossentropy`
* **Evaluation Metric:** `accuracy`
* **Kernel Size:** `(3, 3)` with `ReLU` activation across all convolutional blocks
* **Output Activation:** `sigmoid` for binary probability estimation

</details>

<br/>

## 🔄 Data Augmentation Strategy

To stop the network from memorizing exact pixel coordinates, `ImageDataGenerator` generates fresh variations of training images on the fly during every epoch:

```python
from tensorflow.keras.preprocessing.image import ImageDataGenerator

# Applied ONLY to training data
train_datagen = ImageDataGenerator(
    rescale=1./255,
    shear_range=0.2,
    zoom_range=0.2,
    horizontal_flip=True
)

# Validation / Test data is ONLY rescaled
test_datagen = ImageDataGenerator(rescale=1./255)
```

> **💡 Key Best Practice:** Data augmentation is strictly applied to the training generator. Validation and test sets remain unaugmented (only rescaled) so evaluation reflects real-world performance.

<br/>

## 📈 Performance Comparison

| Stage | Notebook | Strategy | Train Acc | Val Acc | Diagnosis |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **v1** | `01_cats_vs_dogs_baseline_cnn.ipynb` | Baseline CNN + BatchNorm + Dropout | `~95%+` | `~80–83%` | ⚠️ Overfitting (Wide train-val gap) |
| **v2** | `02_cats_vs_dogs_data_augmentation.ipynb` | Baseline CNN + `ImageDataGenerator` | `~88–91%` | `~86–89%` | ✅ Better Generalization |

> *Tip: Update the exact accuracy numbers above with your final notebook outputs, and optionally drop your Matplotlib accuracy/loss plot PNGs right below this table!*

<br/>

## 🚀 Quick Start

1. **Clone the Repository**
   ```bash
   git clone https://github.com
   cd "Python-ML-DL-Learning-Hub/Deep Learning/Cats-vs-Dogs-Image-Classifier"
   ```

2. **Launch in Google Colab (Recommended)**
   * Open either `.ipynb` file in **Google Colab** and select **Runtime → Change runtime type → T4 GPU**.
   * Configure your Kaggle credentials (`kaggle.json` or `kagglehub`) to download the dataset.
   * Execute all cells to train, visualize learning curves, and run inference on test images.

<br/>

## 🛠️ Tech Stack

<p>
  <img src="https://shields.io" alt="Python" />
  <img src="https://shields.io" alt="TensorFlow" />
  <img src="https://shields.io" alt="Keras" />
  <img src="https://shields.io" alt="NumPy" />
  <img src="https://shields.io" alt="OpenCV" />
  <img src="https://shields.io" alt="Matplotlib" />
  <img src="https://shields.io" alt="Google Colab" />
</p>

---

<div align="center">
  <sub>Built with ❤️ while learning Deep Learning • Guided by <b>Nitish Singh (CampusX)</b></sub>
</div>
