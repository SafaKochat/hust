# 🔥 Thermal Image Analysis & GAN Generation (Induction Motor Dataset)

This project performs **Exploratory Data Analysis (EDA)** and builds a **Generative Adversarial Network (GAN)** to generate synthetic thermal images from an induction motor dataset.

---

## 🚀 Project Goals

- Analyze thermal image dataset using EDA
- Understand class distribution and image characteristics
- Preprocess and augment images for deep learning
- Build a GAN from scratch using TensorFlow
- Generate synthetic thermal images
- Compare real vs generated images using correlation

---

## 🧠 Key Features

- 📊 Dataset exploration (class distribution, pixel intensity, image sizes)
- 🖼️ Visualization of sample thermal images
- ⚙️ Image preprocessing (resize, normalization)
- 🔄 Data augmentation (rotation, zoom, shift, flip)
- 🧬 Custom GAN implementation (Generator + Discriminator)
- 🎨 Image generation during training epochs
- 📈 Similarity analysis using Pearson correlation

---

## 🛠️ Technologies Used

- Python 3
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- PIL (Pillow)
- Kaggle Notebook Environment

---

## 📁 Dataset

The dataset is loaded from Kaggle: /kaggle/input/thermal-images-of-induction-motor

It contains multiple classes of thermal images representing different conditions of an induction motor.

---

## ⚙️ Project Pipeline

### 1. Exploratory Data Analysis (EDA)
- Count images per class
- Visualize class distribution
- Display sample images
- Analyze image sizes
- Analyze pixel intensity distribution

---

### 2. Data Preprocessing
- Resize images to 64×64
- Normalize pixel values to [-1, 1]
- Convert images to RGB format

---

### 3. Data Augmentation
Applied transformations:
- Rotation
- Width/Height shift
- Zoom
- Shear
- Horizontal flip

Each image is expanded into multiple augmented versions.

---

### 4. GAN Architecture

#### Generator
- Dense layer → reshape → Conv2DTranspose layers
- Upsamples noise vector into 64×64 image
- Batch Normalization + ReLU
- Output activation: `tanh`

#### Discriminator
- CNN-based classifier
- LeakyReLU activations
- Dropout for regularization
- Outputs real vs fake probability

---

## 🧪 Training Details

- Epochs: 200
- Batch size: 32
- Optimizer: Adam (lr = 0.0001)
- Loss: Binary Crossentropy

Training process:
- Generator creates fake images from noise
- Discriminator learns to classify real vs fake
- Both networks improve iteratively

---

## 📊 Results

- Generated images are visualized at each epoch
- Loss curves (generator vs discriminator)
- Final comparison between real and synthetic images
- Correlation score between real and generated samples

---

## 📷 Outputs

- Class distribution bar plot
- Sample images per class
- Pixel intensity histogram
- Generated images grid (epoch-wise)
- Real vs generated comparison

---

## 📌 Future Improvements

- Replace GAN with DCGAN or WGAN-GP for stability
- Add FID score for better evaluation
- Train on higher resolution images
- Add conditional GAN (class-controlled generation)
- Deploy using Streamlit web app

---

## ⚠️ Notes

- Designed for Kaggle notebook environment
- GAN training may be unstable without tuning
- Data augmentation significantly increases training time

---

## 👩‍💻 Author

Developed by Safa Kochat  
AI & Deep Learning Enthusiast 🤖🔥

