# Breast Cancer Detection (Medical Imaging)

A deep learning project for detecting breast cancer in mammogram images using ResNet50 U-Net architecture. This project achieves 91% Dice score on 780+ mammograms with advanced data augmentation and explainability techniques.

## Overview

This project implements a state-of-the-art medical imaging system for breast cancer detection using deep learning. The system processes mammogram images with CLAHE (Contrast Limited Adaptive Histogram Equalization) augmentation and employs ResNet50 U-Net architecture for accurate segmentation and classification.

**Key Achievement**: 91% Dice score on 780+ mammogram images.

## Features

- **ResNet50 U-Net Architecture**: Advanced deep learning model for medical image segmentation
- **CLAHE Augmentation**: Contrast Limited Adaptive Histogram Equalization for image enhancement
- **Grad-CAM Visualization**: Explainability through gradient-weighted class activation mapping
- **Weights & Biases Integration**: Comprehensive experiment tracking and monitoring
- **Data Augmentation**: Rotation and elastic distortion pipelines for improved robustness
- **High Performance**: 91% Dice score on mammogram dataset

## Technologies Used

- **PyTorch**: Deep learning framework
- **ResNet50**: Pre-trained backbone architecture
- **U-Net**: Segmentation architecture
- **Weights & Biases (W&B)**: Experiment tracking and visualization
- **Grad-CAM**: Model explainability and visualization
- **CLAHE**: Image preprocessing and augmentation
- **Computer Vision**: Advanced image processing techniques

## Project Structure

```
Breast-Cancer-Detection/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── Kaggle_2.ipynb          # Main implementation notebook
└── docs/
    └── Kaggle_2.pdf            # Project documentation
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/aryamanjalali/breast-cancer-detection.git
cd breast-cancer-detection
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook notebooks/Kaggle_2.ipynb
```

2. Follow the notebook cells to:
   - Load and preprocess mammogram images
   - Apply CLAHE augmentation
   - Train ResNet50 U-Net model
   - Generate Grad-CAM visualizations
   - Track experiments with Weights & Biases
   - Evaluate model performance

## Key Components

### Data Preprocessing
- CLAHE (Contrast Limited Adaptive Histogram Equalization) for image enhancement
- Rotation augmentation for data diversity
- Elastic distortion for improved robustness

### Model Architecture
- ResNet50 backbone for feature extraction
- U-Net decoder for precise segmentation
- Optimized for medical imaging tasks

### Explainability
- Grad-CAM visualizations for model interpretability
- Feature map analysis
- Attention visualization

### Experiment Tracking
- Weights & Biases integration
- Comprehensive logging of hyperparameters
- Performance metrics tracking

## Results

- **Dice Score**: 91% on test dataset
- **Dataset**: 780+ mammogram images
- **Model**: ResNet50 U-Net architecture
- **Augmentation**: CLAHE, rotation, elastic distortion

## Author

**Aryaman Jalali**
- GitHub: [@aryamanjalali](https://github.com/aryamanjalali)
- LinkedIn: [aryamanjalali](https://www.linkedin.com/in/aryamanjalali/)
- Email: aryamanj@bu.edu

## License

This project is for educational and research purposes.

## Acknowledgments

- Kaggle competition organizers
- Medical imaging research community
- PyTorch and Weights & Biases teams

