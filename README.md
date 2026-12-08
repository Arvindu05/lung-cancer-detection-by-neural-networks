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




Conversation with Gemini
WHAT SHOULD I DO NOW 
You already have push access to Arvindu05/lung-cancer-detection-by-neural-networks on main, and the repository currently has just a single Initial project upload commit (09507fa) with no README.md or repository description yet. Since you already have direct push access, you don't even need to fork it to push updates—unless you prefer keeping an isolated fork under your own account first.

Recommended Next Steps
1
Clone or pull the latest main branch locally
Use Git Bash or PowerShell
Clone lung-cancer-detection-by-neural-networks if you haven't already, or run git pull origin main so your local workspace matches the 09507fa commit.

2
Add a clear README.md and repository metadata
Create a README.md (using Add file on the page or locally) documenting the U-Net segmentation and CNN + LSTM lung nodule detection pipeline, dataset details (LIDC-IDRI), setup instructions (requirements.txt / run.bat), and usage of Main.py. Also fill in the About description and topics on the right sidebar.

3
Verify files and clean up stray artifacts
Check the existing files (model, Main.py, SCREENS.docx, requirements.txt, run.bat, test.png, and .gitignore) to make sure paths, dependencies, and large weights/test files are organized cleanly before pushing.

4
Commit and push your updates to main
Stage your changes, write a clear commit message (such as Add project README and setup documentation), and push directly to main.

I ACCESSTED IT 
Awesome—now that you've accepted the collaborator invite and have direct push access to Arvindu05/lung-cancer-detection-by-neural-networks, you can start contributing straight to main (or via a feature branch) without needing to fork first.

Here is the quickest workflow to get your changes live:

Add a README.md right on GitHub
Click Add a README on the page to document the project architecture (U-Net lung segmentation + hybrid CNN-LSTM nodule classification on the LIDC-IDRI dataset), setup steps (requirements.txt / run.bat), and contributor credits. Committing this immediately adds your GitHub profile (empatiharshit28-cyber) to the Contributors list on the right sidebar.

Clone the repository locally for code updates
Open Git Bash or PowerShell on your Windows machine and run:

Bash
git clone https://github.com/Arvindu05/lung-cancer-detection-by-neural-networks.git
cd lung-cancer-detection-by-neural-networks
Review and update the project files
Check Main.py, requirements.txt, run.bat, and the model folder locally in VS Code to ensure paths are relative and dependencies are pinned cleanly.

Commit and push your changes

Bash
git add .
git commit -m "Add documentation and project updates"
git push origin main
HOW TO ADD MYSELF AS CONTRIBUTOR 
GitHub automatically lists you under Insights → Contributors as soon as you make at least one commit to the default branch (main) using an email address linked to your GitHub account.

Right now, only Arvindu05 appears on the Contributors page because they authored the sole commit in the repository.

1
Go to the Code tab
On this repository
Click Code in the top-left navigation bar of Arvindu05/lung-cancer-detection-by-neural-networks.
Verification: You see the repository file list and the Add file button.

2
Create and commit a README.md file
2 min
Click Add file → Create new file (or click Add a README), name the file README.md, add your project overview and contributor credits, and click Commit changes... directly to main.
Verification: The commit completes and README.md appears in the repository file list with your avatar next to the latest commit.

3
Confirm your name on the Contributors graph
May take a few minutes
Return to Insights → Contributors and refresh the page.
Verification: Your GitHub profile card appears alongside Arvindu05 under Contributors (note that GitHub's graph cache can take a few minutes to update after your first commit).

Tip if pushing from Git locally: Before running git commit in Git Bash or VS Code, make sure your local Git email matches your GitHub account email (git config user.email "your-github-email@example.com"), otherwise GitHub will record the commit without linking it to your profile.

http://10.226.43.178/ISO/Student_Feedback.php
That URL ([http://10.226.43.178/ISO/Student_Feedback.php](http://10.226.43.178/ISO/Student_Feedback.php)) is a private local network IP address (10.226.43.178 — typically an internal campus or training center intranet server like C-DAC's local network), so I cannot open or fetch it directly from the cloud.

If you open that link in a browser tab while connected to that local Wi-Fi or LAN, I can see the shared page and help you with it—or tell me what you'd like to do with the student feedback form.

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
- Email: empatiharshit28@gmail.com](http://10.226.43.178/ISO](http://10.226.43.178/ISO/Student_Feedback.php)/Student_Feedback.php)
You're right on the README.md editor in Arvindu05/lung-cancer-detection-by-neural-networks, and your draft has a few syntax/repo details to fix before clicking Commit changes...:

Fix broken Markdown/links at the bottom & unclosed code fence: Your draft has an extra [[ at the top, an unclosed ``` under Installation, a stray ](http://10.226.43.178/ISO](http://10.226.43.178/ISO/Student_Feedback.php)/Student_Feedback.php) link at the end, and <your-main-file>.py instead of Main.py (which is the actual file in this repo).

Align with the repo's actual structure: The repo currently has Main.py, model, requirements.txt, run.bat, SCREENS.docx, test.png, and .gitignore, and the owner/remote path is Arvindu05/lung-cancer-detection-by-neural-networks (with your teammate/collaborator details alongside yours).

Ready-to-Paste README.md
Markdown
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

