# 🚨 Spam Beep

**An Intelligent SMS Spam Detection System using Natural Language Processing and Machine Learning**

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://spam-beep-capstone-project-4t4zyr82huryhkuq8azmcn.streamlit.app/)

Spam Beep is a capstone project that classifies SMS text as either **SPAM** or **legitimate (HAM)**. It combines TF-IDF text features with URL-, email-, and address-related indicators, then uses a trained machine-learning model to produce real-time predictions through an interactive Streamlit interface.

## Live Application

👉 **Try Spam Beep:** https://spam-beep-capstone-project-4t4zyr82huryhkuq8azmcn.streamlit.app/

## Features

- Paste or type an SMS message for instant analysis.
- Choose from built-in spam, legitimate, and shortened-URL examples.
- Receive a clear **SPAM** or **legitimate** prediction.
- View the number and details of detected URLs and email addresses.
- Identify commonly used shortened links and IP-address-based URLs.
- Use a lightweight, responsive interface hosted with Streamlit.
- Includes clear safety guidance explaining the limitations of automated predictions.

## How It Works

1. **Text preparation** converts the message to lowercase, replaces URLs and email addresses with placeholders, and normalizes whitespace.
2. **URL and email analysis** records URL count, email count, shortened-URL presence, and IP-address indicators.
3. **Feature extraction** combines cleaned text TF-IDF features with selected numerical indicators.
4. **Prediction** sends the prepared data to a saved Linear SVM pipeline.
5. **Results** are displayed with relevant message indicators and a safety notice.

## Model Results

The project compared three supervised machine-learning models using a held-out test set of **1,034 messages**.

| Model | Accuracy | Spam Precision | Spam Recall | Spam F1-Score |
|---|---:|---:|---:|---:|
| Linear SVM | 98.16% | 95.16% | 90.08% | 92.55% |
| Logistic Regression | 97.78% | 90.91% | 91.60% | 91.25% |
| Multinomial Naive Bayes | 96.23% | 100.00% | 70.23% | 82.51% |

### Selected Model

**Linear Support Vector Machine (Linear SVM)** was selected as the primary model. It achieved the strongest overall accuracy and spam F1-score while maintaining good spam precision.

## Dataset

This project uses the [SMS Spam Collection Dataset](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) from the UCI Machine Learning Repository.

- Original messages: 5,572
- Original HAM messages: 4,825
- Original SPAM messages: 747
- Duplicate messages removed: 403
- Final dataset: 5,169 messages
- Final HAM messages: 4,516
- Final SPAM messages: 653

The cleaned dataset was divided into 80% training data and 20% testing data using stratified sampling.

## Technology Stack

- Python
- Streamlit
- Pandas
- Scikit-learn 1.6.1
- TF-IDF Vectorization
- Linear SVM
- Joblib

## Project Structure

```text
.
├── app.py                              # Streamlit application and prediction interface
├── messageguard_model.joblib           # Saved trained machine-learning pipeline
├── Spam_Identifiaction_Model.ipynb     # Data preparation, modelling, and evaluation
├── requirements.txt                    # Python dependencies
└── README.md                           # Project documentation
```

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/Zoey236/Spam-beep-capstone-project.git
cd Spam-beep-capstone-project
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Start the application

```bash
streamlit run app.py
```

Streamlit will print a local URL, usually `http://localhost:8501`, which can be opened in a browser.

## Example Messages

### Spam example

```text
Congratulations! You have won a $400 prize. Call now to claim your reward!
```

### Legitimate example

```text
Hey, bro are we still meeting tomorrow? Let me know what time works for you, so we meet.
```

### Shortened URL example

```text
Your account has been selected for a reward. Visit http://bit.ly/example to claim your prize.
```

## Limitations

Spam Beep is an educational machine-learning application rather than a complete security system.

- Predictions are based on patterns from historical training data and may not generalize to modern or deliberately disguised spam.
- Legitimate messages can be classified incorrectly, and fraudulent messages can be missed.
- URL detection does not open links or determine whether a website is safe.
- The app does not check website reputation or independently verify message authenticity.

Users should remain cautious about unknown links, requests for personal information, and urgent payment requests.

## Future Improvements

- Add authorized email and message-channel support.
- Integrate URL reputation and threat-intelligence services.
- Support OCR-based screenshot analysis.
- Develop a REST API and more advanced web interface.
- Retrain with larger and more recent datasets.
- Explore transformer and deep-learning approaches.

## Author

**Zoey236**

GitHub: https://github.com/Zoey236

## License

This project was developed for academic and educational purposes.
