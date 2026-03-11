# 🌸 Iris Flower Classification

**Task 1 — CodeAlpha Data Science Internship**

A beginner-friendly machine learning project that trains a classification model to identify Iris flower species from physical measurements.

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Dataset](#dataset)
3. [Approach](#approach)
4. [Project Structure](#project-structure)
5. [Installation](#installation)
6. [Usage](#usage)
7. [Results](#results)
8. [Contributing](#contributing)
9. [License](#license)

---

## Overview

The Iris Flower Classification project uses supervised machine learning to predict the species of an Iris flower based on four physical measurements. It demonstrates a complete ML workflow — from loading data to evaluating a trained model — making it a great starting point for learning data science.

**Predicted classes:**

| Label | Species |
|---|---|
| 0 | *Iris setosa* |
| 1 | *Iris versicolor* |
| 2 | *Iris virginica* |

---

## Dataset

The project uses the classic **Iris dataset** (`Iris.csv`).

| Feature | Description |
|---|---|
| `SepalLengthCm` | Length of the sepal (cm) |
| `SepalWidthCm` | Width of the sepal (cm) |
| `PetalLengthCm` | Length of the petal (cm) |
| `PetalWidthCm` | Width of the petal (cm) |
| `Species` | Target label (flower species) |

- **150 samples** — 50 per species
- **4 numeric features**, 1 categorical target
- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/iris) / [Kaggle](https://www.kaggle.com/datasets/uciml/iris)

> **Note:** Download `Iris.csv` from the link above and place it in the project root before running the notebook.

---

## Approach

The notebook (`CodeAlpha_Task1.ipynb`) follows this workflow:

```
Load CSV → Drop Id column → Split features/target
    → 80/20 Train-Test Split → Train Decision Tree
    → Predict → Evaluate (Accuracy + Classification Report)
```

**Model:** `DecisionTreeClassifier` (scikit-learn)

**Evaluation metrics:**
- Accuracy score
- Confusion matrix
- Classification report (Precision / Recall / F1-score)

---

## Project Structure

```
CodeAlpha_IrisFlowerClassification/
├── CodeAlpha_Task1.ipynb   # Main Jupyter notebook (EDA + training + evaluation)
├── Iris.csv                # Dataset (download separately — see Dataset section)
├── LICENSE                 # MIT License
├── .gitignore
└── README.md
```

---

## Installation

### Prerequisites

- Python 3.8 or higher
- `pip` package manager

### 1 — Clone the repository

```bash
git clone https://github.com/abhishek23gecv/CodeAlpha_IrisFlowerClassification.git
cd CodeAlpha_IrisFlowerClassification
```

### 2 — Create a virtual environment (recommended)

```bash
# Using venv
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows

# OR using conda
conda create -n iris-env python=3.10
conda activate iris-env
```

### 3 — Install dependencies

```bash
pip install pandas scikit-learn notebook
```

### 4 — Add the dataset

Download `Iris.csv` (see [Dataset](#dataset) section) and place it in the project root.

---

## Usage

Launch the Jupyter notebook:

```bash
jupyter notebook CodeAlpha_Task1.ipynb
```

Then run all cells in order (`Kernel → Restart & Run All`) to:

1. Load and preprocess the dataset
2. Split data into training (80%) and test (20%) sets
3. Train the Decision Tree classifier
4. Print accuracy score and classification report
5. Make an example prediction on a new flower sample

---

## Results

Results are printed directly inside the notebook after running all cells. Expect output similar to:

```
Accuracy: <value>

              precision    recall  f1-score   support
 Iris-setosa       ...       ...      ...        ...
...
```

> Specific metric values depend on the random state and dataset version used. The Iris dataset is well-known to achieve very high accuracy with tree-based classifiers.

---

## Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to your fork: `git push origin feature/your-feature`
5. Open a Pull Request

Please keep changes focused and include a clear description of what was changed and why.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

