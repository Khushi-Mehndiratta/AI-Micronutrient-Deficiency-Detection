# AI-Based Nutritional Deficiency Detection Using Face and Tongue Images

## Overview
An AI-based system designed to identify potential nutritional deficiencies through facial and tongue image analysis. The system uses computer vision and deep learning techniques to classify images into predefined nutritional categories and generate dietary recommendations.

## Objectives
- Analyze facial and tongue images to identify visual patterns.
- Extract image features using the pretrained DINOv2 model.
- Apply K-Means clustering for pseudo-label generation.
- Classify nutritional deficiency categories using neural networks.
- Generate predictions with confidence scores and dietary recommendations.

## Technologies Used
- Python
- PyTorch
- DINOv2
- OpenCV
- Scikit-learn
- NumPy
- Matplotlib
- Seaborn

## Methodology
1. **Data Preprocessing:** Image resizing, RGB conversion, and normalization.
2. **Feature Extraction:** Extracting 768-dimensional feature vectors using DINOv2.
3. **Clustering:** Applying K-Means with four clusters for pseudo-label generation.
4. **Classification:** Training neural network models on extracted features.
5. **Evaluation:** Measuring performance using accuracy, precision, recall, and F1-score.
6. **Prediction:** Generating deficiency categories, confidence scores, and dietary recommendations.

## Classification Categories
- Healthy
- Iron Deficiency
- Vitamin B Deficiency
- Vitamin D Deficiency

## Model Architecture
- Pretrained DINOv2 for feature extraction.
- K-Means clustering for pseudo-label generation.
- Fully connected neural networks for classification.
- Separate models for facial and tongue image analysis.

## Project Files
- `MinorProject-KM.ipynb` – Complete project implementation.
- `MinorProject_KM.py` – Python source code.

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Applications
- Experimental nutritional screening.
- AI-based healthcare research.
- Computer vision applications in health monitoring.

## Disclaimer
This project is an academic research implementation. Its predictions are experimental and are not a substitute for professional medical diagnosis or laboratory testing.
