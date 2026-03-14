# 📧 Email/SMS Spam Classifier

A machine learning-powered web application that detects whether a given email or SMS message is **spam** or **not spam** — built with Python, scikit-learn, and Streamlit.

---

## 🚀 Demo

Enter any email or SMS message into the app and get an instant prediction.

![Spam Classifier App](https://img.shields.io/badge/Built%20With-Streamlit-red) ![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![ML](https://img.shields.io/badge/Model-Naive%20Bayes-green)

---

## 📁 Project Structure

```
spam-classifier/
│
├── app.py                  # Streamlit web application
├── spam-detection.ipynb    # Full ML pipeline notebook
├── spam.csv                # Dataset (5,572 messages)
├── model.pkl               # Trained Multinomial Naive Bayes model
├── vectorizer.pkl          # Fitted TF-IDF vectorizer
└── README.md
```

---

## ⚙️ How It Works

The prediction pipeline consists of four sequential steps:

### 1. `transform_text(text)` — Text Preprocessing
This custom function cleans and normalizes raw input text before it's passed to the model:

```python
def transform_text(text):
    text = text.lower()                          # Lowercase
    text = nltk.word_tokenize(text)              # Tokenize
    
    # Remove non-alphanumeric tokens
    y = [i for i in text if i.isalnum()]
    
    # Remove stopwords and punctuation
    y = [i for i in y if i not in stopwords.words('english')
                      and i not in string.punctuation]
    
    # Apply Porter Stemming
    y = [ps.stem(i) for i in y]
    
    return " ".join(y)
```

| Step | Operation | Example |
|------|-----------|---------|
| Lowercase | Normalize case | `"FREE" → "free"` |
| Tokenize | Split into words | `"win now!" → ["win", "now", "!"]` |
| Filter | Remove symbols & stopwords | `["win", "now"]` |
| Stem | Reduce to root form | `["win", "now"]` |

### 2. Vectorization
The cleaned text is converted into numerical features using a pre-fitted **TF-IDF Vectorizer** (`vectorizer.pkl`).

### 3. Prediction
A **Multinomial Naive Bayes** model (`model.pkl`) predicts whether the message is spam (`1`) or not spam (`0`).

### 4. Display
The result is rendered in the Streamlit UI — **"Spam"** or **"Not Spam"**.

---

## 🧠 Model Training

Multiple classifiers were evaluated in `spam-detection.ipynb`. The final model was selected based on **precision** (minimizing false positives is critical for spam detection).

| Algorithm | Accuracy | Precision |
|-----------|----------|-----------|
| **Naive Bayes** ✅ | 97.10% | **100.00%** |
| K-Nearest Neighbors | 90.52% | 100.00% |
| Random Forest | 97.58% | 98.29% |
| SVC | 97.58% | 97.48% |
| Logistic Regression | 95.84% | 97.03% |
| Decision Tree | 93.04% | 83.67% |

> **Multinomial Naive Bayes** was chosen — it achieves perfect precision (zero false positives) while maintaining strong overall accuracy, making it ideal for spam detection where falsely flagging legitimate messages is costly.

### Training Pipeline (from notebook)
1. **Data Cleaning** — Dropped irrelevant columns, removed duplicates
2. **EDA** — Explored class distribution and message statistics
3. **Text Preprocessing** — Applied `transform_text()` across the dataset
4. **Feature Engineering** — TF-IDF vectorization
5. **Model Evaluation** — Benchmarked 6+ classifiers using `train_classifier()`
6. **Serialization** — Saved best model and vectorizer with `pickle`

---

## 📊 Dataset

- **Source:** `spam.csv`
- **Size:** 5,572 messages
- **Labels:** `ham` (not spam) / `spam`
- **Features:** Raw SMS/email message text

---

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8+
- pip

### Install Dependencies

```bash
pip install streamlit scikit-learn nltk xgboost pandas numpy
```

### Download NLTK Data

```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
```

### Run the App

```bash
streamlit run app.py
```

The app will open at `http://localhost:8501`

---

## 📦 Dependencies

| Package | Purpose |
|---------|---------|
| `streamlit` | Web application framework |
| `scikit-learn` | ML models & TF-IDF vectorizer |
| `nltk` | Tokenization, stopwords, stemming |
| `pickle` | Model serialization |
| `pandas` | Data manipulation |
| `numpy` | Numerical operations |
| `xgboost` | Additional classifier (benchmarking) |

---

## 📌 Usage Example

1. Launch the app with `streamlit run app.py`
2. Paste any email or SMS message into the text area
3. Click **Predict**
4. The classifier will display **"Spam"** or **"Not Spam"**

**Example spam message:**
> *"Congratulations! You've won a $1,000 gift card. Click here to claim now!"*

**Example legitimate message:**
> *"Hey, are we still meeting for lunch tomorrow at noon?"*

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
