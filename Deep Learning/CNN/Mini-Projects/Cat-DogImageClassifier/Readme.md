# 🐱🐶 Cat vs. Dog Image Classifier

> `Python` • `TensorFlow / Keras` • `KaggleHub` • `OpenCV` • `Matplotlib`

A **Convolutional Neural Network (CNN)** built with TensorFlow and Keras to classify images of cats and dogs. The pipeline automates dataset retrieval via `kagglehub`, normalizes image tensors, trains a 3-block CNN with `BatchNormalization` and `Dropout`, visualizes learning curves, and runs single-image inference.

---

## 📌 Project Overview

This project walks through a complete end-to-end binary image classification workflow across **7 structured steps**:

1. **Automated Dataset Download:** Fetches the `salader/dogsvscats` dataset directly using `kagglehub`.
2. **Directory-Based Loading:** Streams training and validation splits via `keras.utils.image_dataset_from_directory` (`batch_size=32`, `256 × 256`).
3. **Pixel Normalization:** Rescales `[0, 255]` pixel values to `[0, 1]` `float32` tensors using `tf.data.Dataset.map()`.
4. **Custom CNN Architecture:** Extracts hierarchical visual features across three convolutional blocks followed by regularized dense layers.
5. **Model Training:** Compiles with `adam` and `binary_crossentropy` over `10` epochs (optimized for Colab T4 GPU).
6. **Performance Visualization:** Plots side-by-side training vs. validation accuracy and loss curves.
7. **Custom Inference Pipeline:** Loads, resizes, normalizes, and predicts the class of newly uploaded images using OpenCV.

---

## 📊 Dataset

* **Dataset:** `salader/dogsvscats` (fetched via `kagglehub.dataset_download`)
* **Input Resolution:** `256 × 256 × 3` (RGB)
* **Batch Size:** `32`
* **Class Encoding:** Inferred alphabetically (`0` = Cat, `1` = Dog)

---

## 🧠 CNN Model Architecture

The model uses a `Sequential` architecture with three progressive convolutional blocks (`32 → 64 → 128` filters), each stabilized with **Batch Normalization** and downsampled via **Max Pooling**, followed by **Dropout (`0.1`)** regularization before classification (~14.85M total parameters):

```text
Input Image (256 × 256 × 3)
       │
       ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ Block 1: Conv2D (32, 3×3, ReLU) ➔ BatchNorm ➔ MaxPool2D ➔ (127, 127, 32)   │
├────────────────────────────────────────────────────────────────────────────┤
│ Block 2: Conv2D (64, 3×3, ReLU) ➔ BatchNorm ➔ MaxPool2D ➔ (62, 62, 64)     │
├────────────────────────────────────────────────────────────────────────────┤
│ Block 3: Conv2D (128, 3×3, ReLU) ➔ BatchNorm ➔ MaxPool2D ➔ (30, 30, 128)   │
└────────────────────────────────────────────────────────────────────────────┘
       │
       ▼
Flatten ➔ (115,200)
       │
       ▼
Dense (128, ReLU) ➔ Dropout (0.1)
       │
       ▼
Dense (64, ReLU)  ➔ Dropout (0.1)
       │
       ▼
Dense (1, Sigmoid) ➔ Output (< 0.5: 🐱 Cat | ≥ 0.5: 🐶 Dog)
```

### ⚙️ Training Configuration

| Parameter | Value |
| :--- | :--- |
| **Optimizer** | Adam |
| **Loss Function** | Binary Cross-Entropy (`binary_crossentropy`) |
| **Metrics** | Accuracy |
| **Epochs** | 10 |
| **Hardware** | Google Colab T4 GPU |

---

## 🚀 How to Run

### 1. Train the Model
1. Open `cats_vs_dog_ImageClassifier.ipynb` in Google Colab.
2. Enable GPU acceleration (`Runtime → Change runtime type → T4 GPU`).
3. Run **Steps 1 through 6** sequentially to download the dataset, train the CNN, and view the accuracy/loss plots.

### 2. Predict on a New Image
1. Upload a test image (e.g., `cat.jpg` or `dog.jpg`) to your Colab session storage (`/content/`).
2. Set `image_path` in **Step 7** to match your uploaded filename.
3. Run the inference cell to display the image and view the predicted label along with the raw sigmoid score.

---

## 📂 Repository Structure

```text
Cat-DogImageClassifier/
├── cats_vs_dog_ImageClassifier.ipynb   # Complete 7-step training, evaluation & inference notebook
└── README.md                           # Project documentation
```

---

## 🔮 Future Enhancements
* [ ] Apply **Data Augmentation** (`RandomFlip`, `RandomRotation`, `RandomZoom`) to further reduce overfitting.
* [ ] Add **EarlyStopping** and **ModelCheckpoint** callbacks to automatically save the best weights.
* [ ] Benchmark against **Transfer Learning** backbones such as `MobileNetV2` or `ResNet50`.

---

<p align="center">
  Part of the <b>Python-ML-DL-Learning-Hub</b> repository
</p>
