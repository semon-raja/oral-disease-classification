# Oral Disease Classification using Deep Learning

## Project Overview
This project presents a Deep Learning-based Oral Disease Classification system developed using Convolutional Neural Networks (CNNs). The model is trained to identify different oral diseases from dental images and classify them accurately.

The project compares multiple pre-trained deep learning architectures including VGG16, ResNet50, DenseNet121, EfficientNetB0, and MobileNetV2 to determine the best-performing model for oral disease detection.

EfficientNetB0 achieved the best performance among all tested models.

---

## Features
- Oral disease image classification using Deep Learning
- Comparison of multiple CNN architectures
- Data preprocessing and augmentation
- Performance evaluation using Accuracy, Precision, Recall, and F1-Score
- Confusion matrix visualization
- Gradio-based prediction interface
- Medical image classification workflow

---

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- OpenCV
- Scikit-learn
- Gradio

---

## Dataset
The dataset contains categorized oral disease images used for training and evaluation.

### Disease Classes
- Gingivitis
- Hypodontia
- Calculus

---

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|------|------|------|------|------|
| VGG16 | 72.1% | 71% | 70% | 70% |
| ResNet50 | 76.0% | 74% | 73% | 73% |
| DenseNet121 | 80.2% | 79% | 78% | 78% |
| EfficientNetB0 | **82.4%** | **81%** | **81%** | **81%** |
| MobileNetV2 | 78.3% | 77% | 76% | 76% |

### Best Performing Model
- **Model:** EfficientNetB0
- **Accuracy:** 82.4%
- **Precision:** 81%
- **Recall:** 81%
- **F1-Score:** 81%

---



## Project Workflow
1. Dataset Collection
2. Data Preprocessing
3. Image Augmentation
4. Model Training
5. Model Evaluation
6. Performance Comparison
7. Prediction System Development

---

## Project Structure

```text
Oral-Disease-Classification/
│
├── Oral_Disease_Classification.ipynb
├── README.md
├── requirements.txt
├── images/
│   ├── performance_table.png
│   ├── model_comparison.png
│   └── confusion_matrix.png
│
└── dataset/
```

---

## Installation and Setup

### Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Navigate to Project Folder

```bash
cd Oral-Disease-Classification
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

---

## Future Improvements
- Increase dataset size for better generalization
- Deploy as a web application
- Integrate real-time image prediction
- Use advanced transfer learning models
- Improve prediction accuracy with fine-tuning

---

## Applications
- AI-assisted dental diagnosis
- Healthcare image analysis
- Clinical decision support systems
- Medical image classification research

---

## Author
### Semon Raja
B.Tech Computer Science Engineering (Artificial Intelligence)

---

## License
This project is developed for educational and research purposes.