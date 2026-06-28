# ⚙️ HUST Bearing Fault Diagnosis using Signal Processing & Time-Series Imaging

This project focuses on **bearing fault diagnosis** using the HUST dataset. It includes full preprocessing of vibration signals from `.mat` files, segmentation, normalization, and transformation into multiple time-series image representations (GADF, GASF, MTF, RP) for deep learning classification.

---

## 🚀 Project Objectives

- Load and analyze raw vibration signals from HUST `.mat` dataset
- Convert MATLAB signals into structured CSV format
- Perform signal segmentation (2048 samples per window)
- Normalize time-series data
- Transform signals into image representations:
  - Gramian Angular Field (GADF)
  - Gramian Angular Summation Field (GASF)
  - Markov Transition Field (MTF)
  - Recurrence Plot (RP)
- Split dataset into training / validation / test sets

---

## 🧠 Key Features

- 📂 Loading and exploration of `.mat` vibration data
- 📊 Signal visualization and statistical analysis
- 🔄 Conversion of `.mat` → `.csv`
- ✂️ Time-series segmentation (2048-point windows)
- 📉 Min-Max normalization per segment
- 🖼️ Transformation into multiple image representations:
  - GADF (difference encoding)
  - GASF (summation encoding)
  - MTF (Markov transitions)
  - RP (recurrence plots)
- 📦 Dataset splitting for deep learning models

---

## 🛠️ Technologies Used

- Python 3
- NumPy
- Pandas
- Matplotlib
- SciPy
- Scikit-learn (optional)
- PyTS (time-series image transformations)
- Google Colab / Google Drive

---

## 📁 Dataset

- Source: HUST Bearing Dataset
- Format: `.mat` files containing vibration signals
- Each file includes:
  - `data` (vibration signal)
  - `fs` (sampling frequency)
  - Additional metadata (rpm, ru, etc.)


---

## ⚙️ Pipeline Overview

### 1. Data Loading
- Load `.mat` files using `scipy.io.loadmat`
- Extract vibration signals

---

### 2. Exploratory Data Analysis (EDA)
- Plot raw vibration signals
- Inspect signal length and structure
- Compare different fault classes (N, B, I, IO, etc.)

---

### 3. Data Conversion
- Convert `.mat` files into `.csv`
- Store structured signal data for further processing

---

### 4. Data Organization
- Group signals into fault categories:
  - Normal (N)
  - Ball fault (B)
  - Inner race fault (I)
  - Outer race fault (O)
  - Combined faults (IB, OB, IO)

---

### 5. Signal Segmentation
- Split long signals into fixed windows:
  - Segment length: 2048 samples
- Result: structured dataset (e.g., 250 segments per file)

---

### 6. Normalization
- Apply Min-Max normalization per segment
- Scale data to improve model stability

---

### 7. Time-Series to Image Conversion

#### 🌀 Gramian Angular Field (GADF / GASF)
- Encodes temporal correlations into images
- Used for CNN-based classification

#### 🔁 Markov Transition Field (MTF)
- Captures transition probabilities between signal states

#### ♻️ Recurrence Plot (RP)
- Represents repeated patterns in time-series

---

### 8. Image Dataset Generation
- Convert each segment into images
- Save into structured directories:
- R8_images/
├── gadf/
├── gasf/
├── mtf/
├── rp/

---

### 9. Dataset Splitting
- Train / Validation / Test split:
  - 70% training
  - 15% validation
  - 15% testing

---

## 📊 Outputs

- Raw vibration signal plots
- Class-wise signal comparisons
- Segmented time-series signals
- Normalized signals
- GADF / GASF / MTF / RP images
- Train/val/test dataset split

---

## 📌 Challenges

- Large signal sizes (512k samples)
- Heavy memory usage during segmentation
- Image generation time for GADF/MTF
- Directory management complexity

---

## 💡 Future Improvements

- Train CNN / ResNet on generated images
- Apply transfer learning (EfficientNet, ResNet50)
- Compare performance between GADF vs MTF vs RP
- Add real-time fault detection system
- Optimize segmentation pipeline for speed

---


