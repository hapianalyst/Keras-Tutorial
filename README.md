# Multimodal Classification of New York Times News Sections

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://www.tensorflow.org/)
[![Keras](https://img.shields.io/badge/Keras-2.x-red.svg)](https://keras.io/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A deep learning project that implements and compares two distinct approaches for classifying New York Times news articles by section: **Convolutional Neural Networks (CNN)** for image classification and **Long Short-Term Memory (LSTM)** networks for text caption classification.

![Project Overview](https://i.ibb.co/67v6LVV8/Screenshot-2025-09-11-151406.png)

## 📋 Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Architecture](#architecture)
- [Key Features](#key-features)
- [Installation](#installation)
- [Usage](#usage)
- [Model Performance](#model-performance)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Results & Analysis](#results--analysis)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## 🎯 Overview

This project explores multimodal deep learning by implementing two independent classification models:

1. **CNN Model**: Classifies news images by their corresponding news section
2. **LSTM Model**: Classifies article captions (text) by their news section

The goal is to compare which modality (visual or textual) performs better at predicting the news section, and to understand why certain approaches work better than others.

## 📊 Dataset

The dataset consists of images and captions from New York Times articles, organized into **24 different news sections** including:
- World News
- Business
- Sports
- Technology
- Arts
- Opinion
- And more...

Each sample contains:
- **JPEG Image**: Visual content from the article
- **Text Caption**: Descriptive caption accompanying the image
- **Section Label**: The news section category (target variable)

## 🏗️ Architecture

### CNN Architecture (Image Classification)
```
Input Image (224x224x3)
    ↓
Conv2D Layers with MaxPooling
    ↓
Dropout for Regularization
    ↓
GlobalAveragePooling2D
    ↓
Dense Layers
    ↓
Output (24 classes)
```

### LSTM Architecture (Text Classification)
```
Input Text (Caption)
    ↓
Embedding Layer
    ↓
SpatialDropout1D
    ↓
Bidirectional LSTM
    ↓
Dense Layers
    ↓
Output (24 classes)
```

## ✨ Key Features

- **Multimodal Learning**: Separate models for visual and textual data
- **Data Preprocessing**: 
  - Image normalization and augmentation
  - Text tokenization and padding
  - One-hot encoding for multi-class labels
- **Model Optimization**: 
  - Adam optimizer with custom learning rate
  - Binary crossentropy loss function
  - Precision and Recall metrics tracking
- **Model Checkpointing**: Automatic saving of best model weights
- **Comprehensive Evaluation**: Training/validation curves, confusion matrices, and per-class performance analysis
- **Visualization**: Training history plots and example predictions

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- TensorFlow 2.x
- CUDA-capable GPU (recommended for training)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/nyt-multimodal-classification.git
cd nyt-multimodal-classification
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install required packages:
```bash
pip install -r requirements.txt
```

## 💻 Usage

### Running the Notebook

Open the Jupyter notebook:
```bash
jupyter notebook Keras_Tutorial.ipynb
```

Or use Google Colab for GPU access:
1. Upload `Keras_Tutorial.ipynb` to Google Drive
2. Open with Google Colab
3. Enable GPU: Runtime → Change runtime type → GPU

### Training the Models

The notebook contains step-by-step instructions for:

1. **Data Processing**:
   - Loading and preprocessing images
   - Tokenizing and padding text captions
   - Creating train/validation splits

2. **Model Training**:
   - CNN training on images
   - LSTM training on captions
   - Hyperparameter tuning

3. **Model Evaluation**:
   - Performance metrics calculation
   - Visualization of results
   - Comparison of modalities

## 📈 Model Performance

### CNN Model (Image Classification)
- **Accuracy**: ~XX%
- **Precision**: ~XX%
- **Recall**: ~XX%
- **Best performing sections**: [To be filled based on your results]

### LSTM Model (Caption Classification)
- **Accuracy**: ~XX%
- **Precision**: ~XX%
- **Recall**: ~XX%
- **Best performing sections**: [To be filled based on your results]

### Key Findings
- [Summary of which modality performed better]
- [Insights on why certain sections are easier/harder to classify]
- [Discussion of model strengths and limitations]

## 📁 Project Structure

```
nyt-multimodal-classification/
│
├── Keras_Tutorial.ipynb          # Main Jupyter notebook
├── README.md                      # Project documentation
├── requirements.txt               # Python dependencies
├── LICENSE                        # License file
│
├── data/                          # Dataset directory (not included)
│   ├── images/                    # News images
│   └── captions.csv               # Image captions and labels
│
├── models/                        # Saved model checkpoints
│   ├── cnn_best_weights.h5
│   └── lstm_best_weights.h5
│
└── results/                       # Training plots and results
    ├── cnn_training_history.png
    ├── lstm_training_history.png
    └── comparison_analysis.png
```

## 🛠️ Technologies Used

- **TensorFlow/Keras**: Deep learning framework
- **NumPy**: Numerical computing
- **Pandas**: Data manipulation
- **Matplotlib**: Data visualization
- **Scikit-learn**: Data preprocessing and metrics
- **Python 3.8+**: Programming language

## 🔍 Results & Analysis

### Comparative Analysis

**Image-based CNN Performance**:
- Strengths: [e.g., Good at identifying sports, technology sections]
- Weaknesses: [e.g., Struggles with abstract/opinion pieces]
- Visual features extracted: [e.g., Objects, scenes, compositions]

**Text-based LSTM Performance**:
- Strengths: [e.g., Better at nuanced classifications]
- Weaknesses: [e.g., Limited by caption length]
- Linguistic patterns identified: [e.g., Keywords, phrases, tone]

### Insights
1. **Modality Effectiveness**: [Which performed better overall]
2. **Section-Specific Patterns**: [Which sections are easier to classify]
3. **Complementary Information**: [How visual and textual data provide different signals]

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Contact

**Your Name**
- LinkedIn: [Your LinkedIn Profile](https://www.linkedin.com/in/yourprofile)
- Email: your.email@example.com
- GitHub: [@yourusername](https://github.com/yourusername)

## 🙏 Acknowledgments

- New York Times for the dataset
- TensorFlow and Keras communities
- Course instructors and teaching assistants

---

⭐ If you found this project helpful, please consider giving it a star!

**Keywords**: Deep Learning, CNN, LSTM, Multimodal Learning, Image Classification, Text Classification, TensorFlow, Keras, Neural Networks, Machine Learning, Computer Vision, Natural Language Processing
