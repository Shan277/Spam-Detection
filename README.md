📧 Email/SMS Spam Classifier
A machine learning-powered web application that detects whether a given email or SMS message is spam or not spam — built with Python, scikit-learn, and Streamlit.

🚀 Demo
Enter any email or SMS message into the app and get an instant prediction.
Show Image Show Image Show Image

📁 Project Structure
spam-classifier/
│
├── app.py                  # Streamlit web application
├── spam-detection.ipynb    # Full ML pipeline notebook
├── spam.csv                # Dataset (5,572 messages)
├── model.pkl               # Trained Multinomial Naive Bayes model
├── vectorizer.pkl          # Fitted TF-IDF vectorizer
└── README.md

⚙️ How It Works
The prediction pipeline consists of four sequential steps:
1. transform_text(text) — Text Preprocessing
This custom function cleans and normalizes raw input text before it's passed to the model:
pythondef transform_text(text):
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
StepOperationExampleLowercaseNormalize case"FREE" → "free"TokenizeSplit into words"win now!" → ["win", "now", "!"]FilterRemove symbols & stopwords["win", "now"]StemReduce to root form["win", "now"]
2. Vectorization
The cleaned text is converted into numerical features using a pre-fitted TF-IDF Vectorizer (vectorizer.pkl).
3. Prediction
A Multinomial Naive Bayes model (model.pkl) predicts whether the message is spam (1) or not spam (0).
4. Display
The result is rendered in the Streamlit UI — "Spam" or "Not Spam".

🧠 Model Training
Multiple classifiers were evaluated in spam-detection.ipynb. The final model was selected based on precision (minimizing false positives is critical for spam detection).
AlgorithmAccuracyPrecisionNaive Bayes ✅97.10%100.00%K-Nearest Neighbors90.52%100.00%Random Forest97.58%98.29%SVC97.58%97.48%Logistic Regression95.84%97.03%Decision Tree93.04%83.67%

Multinomial Naive Bayes was chosen — it achieves perfect precision (zero false positives) while maintaining strong overall accuracy, making it ideal for spam detection where falsely flagging legitimate messages is costly.

Training Pipeline (from notebook)

Data Cleaning — Dropped irrelevant columns, removed duplicates
EDA — Explored class distribution and message statistics
Text Preprocessing — Applied transform_text() across the dataset
Feature Engineering — TF-IDF vectorization
Model Evaluation — Benchmarked 6+ classifiers using train_classifier()
Serialization — Saved best model and vectorizer with pickle


📊 Dataset

Source: spam.csv
Size: 5,572 messages
Labels: ham (not spam) / spam
Features: Raw SMS/email message text


🛠️ Installation & Setup
Prerequisites

Python 3.8+
pip

Install Dependencies
bashpip install streamlit scikit-learn nltk xgboost pandas numpy
Download NLTK Data
pythonimport nltk
nltk.download('punkt')
nltk.download('stopwords')
Run the App
bashstreamlit run app.py
The app will open at http://localhost:8501

📦 Dependencies
PackagePurposestreamlitWeb application frameworkscikit-learnML models & TF-IDF vectorizernltkTokenization, stopwords, stemmingpickleModel serializationpandasData manipulationnumpyNumerical operationsxgboostAdditional classifier (benchmarking)

📌 Usage Example

Launch the app with streamlit run app.py
Paste any email or SMS message into the text area
Click Predict
The classifier will display "Spam" or "Not Spam"

Example spam message:

"Congratulations! You've won a $1,000 gift card. Click here to claim now!"

Example legitimate message:

"Hey, are we still meeting for lunch tomorrow at noon?"
