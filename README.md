# 🫁 A Novel Hybrid Deep Learning Method for Early Detection of Lung Cancer (CCDC-HNN)

A deep learning system that detects lung cancer from **CT scan images** at an early stage. It segments cancerous regions with **U-Net** and classifies the detected nodules as **Benign or Malignant** using **CCDC-HNN (Cancer Cell Detection using Hybrid Neural Network)**, a hybrid of **CNN and LSTM**.

![Python](https://img.shields.io/badge/Python-3.7-blue)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN%20%2B%20LSTM-orange)
![Segmentation](https://img.shields.io/badge/Segmentation-U--Net-purple)
![Dataset](https://img.shields.io/badge/Dataset-LIDC--IDRI-green)

---

## 📌 Overview

Lung cancer is one of the leading causes of cancer deaths, and detecting it early greatly improves a patient's chances of survival. Manually reading CT scans is slow and prone to error, especially for small nodules. This project automates the process by combining image segmentation and a hybrid neural network to:

- Locate cancerous regions in lung CT scans,
- Classify them as benign or malignant, and
- Provide size details of the detected region to help assess cancer stage.

## ✨ Features

- 🧠 **Hybrid CCDC-HNN model** combining CNN (feature extraction) and LSTM (classification)
- 🎯 **U-Net segmentation** to identify tumor boundaries
- 🔍 **Benign vs. Malignant classification** of detected nodules
- 📏 **Size information** of detected cancer cells to help assess cancer stage
- 📈 **Training accuracy and loss graphs**
- 🖥️ **Python application** with a module for each stage of the pipeline

## 🧩 Modules

| # | Module | Description |
|---|---|---|
| 1 | **Upload LIDC-IDRI Dataset** | Loads the dataset into the application |
| 2 | **Process Dataset** | Reads all images, then resizes and normalizes pixel values |
| 3 | **Train & Test Split** | Splits the data into 80% for training and 20% for testing |
| 4 | **Run Hybrid CCDC-HNN Algorithm** | Trains the model on the 80% training set and calculates prediction accuracy on the 20% test set |
| 5 | **Cancer Cell Detection & Classification** | Upload a test image, U-Net segments the cancer cell (if present), and CCDC-HNN classifies it as Benign or Malignant |
| 6 | **CCDC-HNN Training Graph** | Plots the training accuracy and loss graph |

## 🔄 How It Works

```text
CT Scan Images (LIDC-IDRI)
          ↓
Preprocessing (resize + normalize)
          ↓
Train / Test Split (80% / 20%)
          ↓
U-Net Segmentation  →  tumor region and size
          ↓
CCDC-HNN (CNN + LSTM) Classification
          ↓
Benign / Malignant


🛠️ Tech Stack
Language: Python 3.7

Models: CNN + LSTM hybrid (CCDC-HNN), U-Net

Dataset: LIDC-IDRI (Lung Image Database Consortium and Image Database Resource Initiative)

Domain: Medical Image Processing, Deep Learning



🚀 Getting Started
Prerequisites
Python 3.7

pip

Minimum Intel i3 processor (a GPU is recommended for faster training)


# Clone the repository
git clone https://github.com/Arvindu05/lung-cancer-detection-by-neural-networks.git
cd lung-cancer-detection-by-neural-networks

# (Optional) create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux / macOS

# Install dependencies
pip install -r requirements.txt


Run the Application

python Main.py

📁 Project Structure

├── model/              # Saved trained model files
├── .gitignore          # Ignored files and folders
├── Main.py             # Main application entry point
├── SCREENS.docx        # Application screenshots and documentation
├── requirements.txt    # Python dependencies
├── run.bat             # Windows launch script
├── test.png            # Sample test CT image
└── README.md


🔮 Future Enhancements
Support for 3D CT volumes and additional datasets

Staging of cancer based on nodule size

Web-based interface for radiologists

Explainability maps to show why a nodule was classified as malignant











.

[[# 🫁 A Novel Hybrid Deep Learning Method for Early Detection of Lung Cancer (CCDC-HNN)

A deep learning system that detects lung cancer from **CT scan images** at an early stage. It segments cancerous regions with **U-Net** and classifies the detected nodules as **Benign or Malignant** using **CCDC-HNN (Cancer Cell Detection using Hybrid Neural Network)**, a hybrid of **CNN and LSTM**.

![Python](https://img.shields.io/badge/Python-3.7-blue)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN%20%2B%20LSTM-orange)
![Segmentation](https://img.shields.io/badge/Segmentation-U--Net-purple)
![Dataset](https://img.shields.io/badge/Dataset-LIDC--IDRI-green)

---

## 📌 Overview

Lung cancer is one of the leading causes of cancer deaths, and detecting it early greatly improves a patient's chances of survival. Manually reading CT scans is slow and prone to error, especially for small nodules. This project automates the process by combining image segmentation and a hybrid neural network to:

- locate cancerous regions in lung CT scans,
- classify them as benign or malignant, and
- give physicians the size of the detected region to help understand the cancer stage.

## ✨ Features

- 🧠 **Hybrid CCDC-HNN model** combining CNN (feature extraction) and LSTM (classification)
- 🎯 **U-Net segmentation** to identify tumor boundaries
- 🔍 **Benign vs. Malignant classification** of detected nodules
- 📏 **Size information** of detected cancer cells to help assess cancer stage
- 📈 **Training accuracy and loss graphs**
- 🖥️ **Python application** with a module for each stage of the pipeline

## 🧩 Modules

| # | Module | Description |
|---|---|---|
| 1 | **Upload LIDC-IDRI Dataset** | Loads the dataset into the application |
| 2 | **Process Dataset** | Reads all images, then resizes and normalizes pixel values |
| 3 | **Train & Test Split** | Splits the data into 80% for training and 20% for testing |
| 4 | **Run Hybrid CCDC-HNN Algorithm** | Trains the model on the 80% training set and calculates prediction accuracy on the 20% test set |
| 5 | **Cancer Cell Detection & Classification** | Upload a test image, U-Net segments the cancer cell (if present) and CCDC-HNN classifies it as Benign or Malignant |
| 6 | **CCDC-HNN Training Graph** | Plots the training accuracy and loss graph |

## 🔄 How It Works

```
CT Scan Images (LIDC-IDRI)
          ↓
Preprocessing (resize + normalize)
          ↓
Train / Test Split (80% / 20%)
          ↓
U-Net Segmentation  →  tumor region and size
          ↓
CCDC-HNN (CNN + LSTM) Classification
          ↓
Benign / Malignant
```

## 🛠️ Tech Stack

- **Language:** Python 3.7
- **Models:** CNN + LSTM hybrid (CCDC-HNN), U-Net
- **Dataset:** [LIDC-IDRI](https://www.cancerimagingarchive.net/collection/lidc-idri/) (Lung Image Database Consortium and Image Database Resource Initiative), also available on Kaggle
- **Domain:** Medical Image Processing, Deep Learning

## 🚀 Getting Started

### Prerequisites

- Python 3.7
- pip
- Minimum Intel i3 processor (a GPU is recommended for faster training)


### Installation

```bash
# Clone the repository
git clone [https://github.com/empatiharshit28-cyber/lung-cancer-detection-by-neural-networks.git](https://github.com/empatiharshit28-cyber/lung-cancer-detection-by-neural-networks.git)
cd lung-cancer-detection-by-neural-networks

# (Optional) create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux / macOS

# Install dependencies
pip install -r requirements.txt

### Run the application

```bash
python <your-main-file>.py
```

### Usage

1. Click **Upload LIDC-IDRI Dataset** and select the dataset folder.
2. Click **Process Dataset** to resize and normalize the images.
3. Click **Train & Test Split** to create the 80/20 split.
4. Click **Run Hybrid CCDC-HNN Algorithm** to train the model and view the test accuracy.
5. Click **Cancer Cell Detection & Classification**, upload a CT image, and view the segmented region with its Benign / Malignant result.
6. Click **CCDC-HNN Training Graph** to see the accuracy and loss curves.

## 📁 Project Structure

```
├── dataset/            # LIDC-IDRI CT scan images
├── model/              # Saved trained model files
├── <your-main-file>.py # Main application
├── requirements.txt    # Python dependencies
└── README.md
```

> Update the folder and file names above to match your repository.

## 📊 Results

Add your results here after running the project:

| Metric | Value |
|---|---|
| Training Accuracy | XX% |
| Test Accuracy | XX% |

You can also add screenshots of the segmentation output and the training graph.

## 🔮 Future Enhancements

- Support for 3D CT volumes and more datasets
- Staging of cancer based on nodule size
- Web-based interface for radiologists
- Explainability maps to show why a nodule was classified as malignant

## ⚠️ Disclaimer

This project is built for **research and educational purposes only**. It is not a medical device and must not be used as a substitute for professional diagnosis by a qualified radiologist or doctor.

## 👤 Author


- **Empati Harshit**
- GitHub: [empatiharshit28-cyber](https://github.com/empatiharshit28-cyber)
- LinkedIn: [harshit-empati](https://www.linkedin.com/in/harshit-empati)
 

# 🫁 A Novel Hybrid Deep Learning Method for Early Detection of Lung Cancer (CCDC-HNN)

A deep learning system that detects lung cancer from **CT scan images** at an early stage. It segments cancerous regions with **U-Net** and classifies the detected nodules as **Benign or Malignant** using **CCDC-HNN (Cancer Cell Detection using Hybrid Neural Network)**, a hybrid of **CNN and LSTM**.

![Python](https://img.shields.io/badge/Python-3.7-blue)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN%20%2B%20LSTM-orange)
![Segmentation](https://img.shields.io/badge/Segmentation-U--Net-purple)
![Dataset](https://img.shields.io/badge/Dataset-LIDC--IDRI-green)

---

## 📌 Overview

Lung cancer is one of the leading causes of cancer deaths, and detecting it early greatly improves a patient's chances of survival. Manually reading CT scans is slow and prone to error, especially for small nodules. This project automates the process by combining image segmentation and a hybrid neural network to:

- Locate cancerous regions in lung CT scans,
- Classify them as benign or malignant, and
- Provide size details of the detected region to help assess cancer stage.

## ✨ Features

- 🧠 **Hybrid CCDC-HNN model** combining CNN (feature extraction) and LSTM (classification)
- 🎯 **U-Net segmentation** to identify tumor boundaries
- 🔍 **Benign vs. Malignant classification** of detected nodules
- 📏 **Size information** of detected cancer cells to help assess cancer stage
- 📈 **Training accuracy and loss graphs**
- 🖥️ **Python application** with a module for each stage of the pipeline

## 🧩 Modules

| # | Module | Description |
|---|---|---|
| 1 | **Upload LIDC-IDRI Dataset** | Loads the dataset into the application |
| 2 | **Process Dataset** | Reads all images, then resizes and normalizes pixel values |
| 3 | **Train & Test Split** | Splits the data into 80% for training and 20% for testing |
| 4 | **Run Hybrid CCDC-HNN Algorithm** | Trains the model on the 80% training set and calculates prediction accuracy on the 20% test set |
| 5 | **Cancer Cell Detection & Classification** | Upload a test image, U-Net segments the cancer cell (if present), and CCDC-HNN classifies it as Benign or Malignant |
| 6 | **CCDC-HNN Training Graph** | Plots the training accuracy and loss graph |

## 🔄 How It Works

```text
CT Scan Images (LIDC-IDRI)
          ↓
Preprocessing (resize + normalize)
          ↓
Train / Test Split (80% / 20%)
          ↓
U-Net Segmentation  →  tumor region and size
          ↓
CCDC-HNN (CNN + LSTM) Classification
          ↓
Benign / Malignant
🛠️ Tech Stack
Language: Python 3.7

Models: CNN + LSTM hybrid (CCDC-HNN), U-Net

Dataset: LIDC-IDRI (Lung Image Database Consortium and Image Database Resource Initiative)

Domain: Medical Image Processing, Deep Learning

🚀 Getting Started
Prerequisites
Python 3.7

pip

Minimum Intel i3 processor (a GPU is recommended for faster training)

Installation
Bash
# Clone the repository
git clone https://github.com/Arvindu05/lung-cancer-detection-by-neural-networks.git
cd lung-cancer-detection-by-neural-networks

# (Optional) create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux / macOS

# Install dependencies
pip install -r requirements.txt
Run the Application
Bash
python Main.py
Or run run.bat on Windows.

Usage
Click Upload LIDC-IDRI Dataset and select the dataset folder.

Click Process Dataset to resize and normalize the images.

Click Train & Test Split to create the 80/20 split.

Click Run Hybrid CCDC-HNN Algorithm to train the model and view the test accuracy.

Click Cancer Cell Detection & Classification, upload a CT image, and view the segmented region with its Benign / Malignant result.

Click CCDC-HNN Training Graph to see the accuracy and loss curves.

📁 Project Structure
Plaintext
├── model/              # Saved trained model files
├── .gitignore          # Ignored files and folders
├── Main.py             # Main application entry point
├── SCREENS.docx        # Application screenshots and documentation
├── requirements.txt    # Python dependencies
├── run.bat             # Windows launch script
├── test.png            # Sample test CT image
└── README.md
📊 Results
Metric	Value
Training Accuracy	XX%
Test Accuracy	XX%
🔮 Future Enhancements
Support for 3D CT volumes and additional datasets

Staging of cancer based on nodule size

Web-based interface for radiologists

Explainability maps to show why a nodule was classified as malignant


⚠️ Disclaimer
This project is built for research and educational purposes only. It is not a medical device and must not be used as a substitute for professional diagnosis by a qualified radiologist or doctor.



👤 Contributors
Empati Harshit — GitHub: @empatiharshit28-cyber | LinkedIn: harshit-empati

Arvindu05 — GitHub: @Arvindu05

