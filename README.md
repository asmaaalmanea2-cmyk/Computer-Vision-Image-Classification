# Rock Paper Scissors – Image Classification
**Training Program:** Computer Vision for Developers – SDAIA Academy
## SDAIA Academy

[Visit SDAIA Academy on GitHub](https://github.com/SDAIAAcademy)
## Project Overview

This project focuses on building an image classification model using Computer Vision and Deep Learning techniques.

The model is designed to recognize and classify hand gestures into three categories:

- Paper
- Rock
- Scissors

## Training Program & Course

This project was developed as part of the **Computer Vision for Developers** training program.

- **Academy:** [SDAIA Academy](https://sdaia-computervision.vercel.app/index.html)
- **Organization:** Saudi Data and AI Authority (SDAIA)
- **Course:** Computer Vision for Developers
- **Instructor:** Musa Ibn Rashid
- **Project Assignment:** Train a Vision Model on a Kaggle Dataset

## Project Objectives

- Build an image classification model.
- Train the model to recognize different hand gestures.
- Evaluate model performance using classification metrics.
- Test the trained model using new images.
- Save the trained model for future use.

## Dataset

The project uses the **Rock Paper Scissors** dataset from Kaggle.

- **Dataset Source:** [Kaggle – Rock Paper Scissors](https://www.kaggle.com/datasets/frtgnn/rock-paper-scissor)
- **Classes:** Paper, Rock, and Scissors.
- **Training Images:** 2,520 images.
- **Testing Images:** 372 images.
- **Training/Validation Split:** 80% training and 20% validation.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- Google Colab
- GitHub

## Model Architecture & Training

A Convolutional Neural Network (CNN) was developed to classify the three hand gesture categories.

The model includes:

- Convolutional layers for feature extraction.
- Max Pooling layers for dimensionality reduction.
- Data Augmentation to increase image diversity.
- Global Average Pooling.
- Dense layers for classification.
- Dropout to help reduce overfitting.

**Training Configuration:**

- Image Size: 128 × 128
- Optimizer: Adam
- Learning Rate: 0.0005
- Batch Size: 32
- Epochs: 15
- Loss Function: Sparse Categorical Crossentropy

## Model Performance

The final model was evaluated on an independent test dataset containing 372 images.

| Metric | Before Training | After Training |
|---|---:|---:|
| Test Loss | 1.0992 | 0.4825 |
| Test Accuracy | 33.33% | 80.11% |
| Macro Precision | 0.11 | 0.84 |
| Macro Recall | 0.33 | 0.80 |
| Macro F1-score | 0.17 | 0.79 |

### Classification Report

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Paper | 1.00 | 0.57 | 0.73 |
| Rock | 0.81 | 1.00 | 0.90 |
| Scissors | 0.70 | 0.83 | 0.76 |

### Results Interpretation

The model achieved **80.11% test accuracy** and a **0.79 macro F1-score** after training.

The model performed best on Rock images, achieving a recall of 1.00. However, it showed difficulty distinguishing some Paper and Scissors images.

The results indicate that the model learned useful patterns for classifying the three hand gestures, while further improvements may help enhance its ability to generalize to unseen images.

## Project Files

- `Computer_Vision_Project.ipynb` – Jupyter Notebook containing the project code, model training, evaluation, and prediction.
- `computer_vision_model.keras` – Saved trained model.

## How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Upload or connect the required dataset.
3. Run the notebook cells in order.
4. Train and evaluate the model.
5. Upload a new image to test the model's prediction.

## Team Members

- **Mashael Mohammed**
- **Asma Abdulrahman Al-Manea**

## Instructor

**Musa Ibn Rashid**

## Author

**Computer Vision Project Team**


