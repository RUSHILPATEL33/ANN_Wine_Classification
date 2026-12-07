# ANN Wine Classification 🍷

A beginner-friendly Artificial Neural Network (ANN) project that uses the **Scikit-learn Wine Dataset** to classify wine samples into three different categories based on their chemical properties.

## 📌 Project Overview

This project demonstrates how to build, train, and evaluate an Artificial Neural Network using TensorFlow and Keras.

The model takes 13 numerical features as input and predicts one of three wine classes.

## 📊 Dataset

- **Dataset:** Scikit-learn Wine Dataset
- **Total Samples:** 178
- **Features:** 13 numerical features
- **Target Classes:** 3
- **Missing Values:** None

The features represent chemical properties such as alcohol, malic acid, magnesium, and proline.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

## ⚙️ Project Workflow

1. Imported the required libraries.
2. Loaded the Wine dataset.
3. Performed Exploratory Data Analysis (EDA).
4. Separated features and target labels.
5. Split the dataset into training and testing sets.
6. Applied feature scaling using `StandardScaler`.
7. Converted target labels into one-hot encoded format.
8. Built an Artificial Neural Network.
9. Compiled and trained the model.
10. Evaluated model performance.
11. Visualized accuracy and loss.
12. Made predictions on a sample.

## 🧠 ANN Architecture

The model uses a Sequential neural network with the following architecture:

| Layer | Configuration |
|---|---|
| Input Layer | 13 features |
| Hidden Layer 1 | 16 neurons, ReLU |
| Hidden Layer 2 | 8 neurons, ReLU |
| Output Layer | 3 neurons, Softmax |

**Model Configuration:**
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 100
- Batch Size: 16

## 📈 Model Performance

The model achieved the following results on the test dataset:

| Metric | Score |
|---|---:|
| Test Accuracy | 100% |
| Test Loss | 0.0552 |
| Precision | 1.00 |
| Recall | 1.00 |
| F1-Score | 1.00 |

### Confusion Matrix

| Actual / Predicted | Class 0 | Class 1 | Class 2 |
|---|---:|---:|---:|
| Class 0 | 12 | 0 | 0 |
| Class 1 | 0 | 14 | 0 |
| Class 2 | 0 | 0 | 10 |

All 36 test samples were classified correctly.

**Note:** The dataset is relatively small, so these results should not be interpreted as a guarantee of the same performance on unseen datasets.

## 📉 Visualizations

The notebook includes:
- Training vs. Validation Accuracy
- Training vs. Validation Loss
- Confusion Matrix

These visualizations help understand the model's learning process and classification performance.

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the project directory

```bash
cd ANN-Wine-Classification
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

Open `ANN_Wine_Classification.ipynb` using Jupyter Notebook or Google Colab and execute the cells.

## 📁 Project Structure

```text
ANN-Wine-Classification/
│
├── ANN_Wine_Classification.ipynb
├── README.md
└── requirements.txt
```

## 🎯 Learning Outcomes

Through this project, I practised:

- Understanding Artificial Neural Networks.
- Data preprocessing and feature scaling.
- One-hot encoding.
- Building neural networks using TensorFlow/Keras.
- Model training and evaluation.
- Understanding precision, recall, and F1-score.
- Visualizing training and validation performance.
- Making predictions using a trained ANN.

---

**Project Type:** Machine Learning / Deep Learning  
**Model:** Artificial Neural Network (ANN)  
**Dataset:** Scikit-learn Wine Dataset
