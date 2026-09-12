# Toxic Comment Detection

A Natural Language Processing (NLP) machine learning project for detecting toxic comments from text.

The project explores toxic comment classification using a dataset containing **50,000 comments** and Jupyter notebooks for data analysis, model development, and prediction.

## 🚀 Project Overview

Online platforms contain large amounts of user-generated content, making automatic toxicity detection useful for content moderation and safer online communities.

This project focuses on building a machine learning workflow that can analyze a text comment and determine whether it contains toxic content.

### Main Objectives

* Explore and preprocess textual comment data
* Analyze the toxic comment dataset
* Convert text into machine-learning-friendly features
* Train and evaluate a toxicity detection model
* Make predictions on new comments
* Practice NLP and text classification techniques

## 📂 Repository Structure

```text
toxic_comment_detection/
│
├── toxic_comments_50000.csv
├── predition.ipynb
├── prediction2.ipynb
└── README.md
```

### Files

| File                       | Description                                                             |
| -------------------------- | ----------------------------------------------------------------------- |
| `toxic_comments_50000.csv` | Dataset containing 50,000 toxic-comment records                         |
| `predition.ipynb`          | Notebook containing the initial experimentation and prediction workflow |
| `prediction2.ipynb`        | Notebook containing additional experimentation and prediction work      |
| `README.md`                | Project documentation                                                   |

## 🧠 NLP Workflow

The general workflow followed in this project is:

```text
Raw Comments
     ↓
Data Exploration
     ↓
Text Preprocessing
     ↓
Feature Extraction
     ↓
Model Training
     ↓
Model Evaluation
     ↓
Toxicity Prediction
```

## 📊 Dataset

The repository includes:

```text
toxic_comments_50000.csv
```

The dataset contains **50,000 comments** used for developing and testing the toxicity detection workflow.

The project treats the problem as a text classification task, where textual comments are analyzed to identify toxic content.

## 🛠️ Technologies Used

* **Python**
* **Jupyter Notebook**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **Natural Language Processing (NLP)**
* **Machine Learning**

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AnujrajShrestha/toxic_comment_detection.git
```

### 2. Navigate to the project

```bash
cd toxic_comment_detection
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

On macOS/Linux:

```bash
source venv/bin/activate
```

### 4. Install dependencies

Install the required Python libraries:

```bash
pip install pandas numpy scikit-learn jupyter
```

### 5. Start Jupyter Notebook

```bash
jupyter notebook
```

Open either:

```text
predition.ipynb
```

or:

```text
prediction2.ipynb
```

and run the notebook cells sequentially.

## 🔍 Example Use Case

After training the model, a new comment can be passed through the same preprocessing and feature-extraction pipeline to generate a toxicity prediction.

```text
Input:
"This is an example comment."

        ↓

NLP Preprocessing

        ↓

Feature Extraction

        ↓

Trained Model

        ↓

Prediction
```

## 📈 Future Improvements

Some possible improvements for this project include:

* Add a dedicated `requirements.txt`
* Clean up and consolidate the notebooks
* Add proper train/validation/test splits
* Compare multiple ML algorithms
* Add confusion matrix and classification reports
* Handle class imbalance more carefully
* Build a reusable prediction pipeline
* Save the trained model with `joblib` or `pickle`
* Create a FastAPI REST API
* Build a frontend for real-time toxicity detection
* Experiment with deep learning and transformer-based models such as BERT

## 🎯 Learning Outcomes

This project provides practical experience with:

* Natural Language Processing
* Text classification
* Data preprocessing
* Feature engineering
* Machine learning model development
* Model prediction
* Working with real-world text datasets
* Jupyter-based ML experimentation

## 👨‍💻 Author

**Anuj Shrestha**

GitHub: [AnujrajShrestha](https://github.com/AnujrajShrestha)

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

---

**Built as an NLP and Machine Learning project for learning and experimentation.**
