# SMS-spam-classifier
# SMS Spam Detection

A Machine Learning-based SMS Spam Detection application that classifies text messages as **Spam** or **Not Spam** using Natural Language Processing (NLP) techniques and a trained classification model.

## Features

- Detects spam SMS messages in real time.
- Text preprocessing using NLTK.
- TF-IDF vectorization.
- Machine Learning model for classification.
- Simple Streamlit web interface.
- Pre-trained model and vectorizer included.

## Project Structure

```text
SMS-Spam-Detection/
│
├── App.py                  # Streamlit application
├── App.ipynb               # Application notebook
├── Spam-detection.ipynb    # Model training notebook
├── spam.csv                # Dataset
├── model.plk               # Trained ML model
├── vectorizer.pkl          # TF-IDF vectorizer
└── README.md
```

## Technologies Used

- Python
- Streamlit
- Scikit-learn
- NLTK
- Pandas
- NumPy
- Matplotlib
- Seaborn
- WordCloud

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/SMS-Spam-Detection.git
cd SMS-Spam-Detection
```

### 2. Create Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux/Mac**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Download NLTK Resources

Open Python and run:

```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
```

## Running the Application

Start the Streamlit application:

```bash
streamlit run App.py
```

The application will open in your browser at:

```text
http://localhost:8501
```

## How It Works

1. User enters an SMS message.
2. The text is cleaned and preprocessed.
3. Stopwords and punctuation are removed.
4. Words are stemmed using Porter Stemmer.
5. TF-IDF converts text into numerical features.
6. The trained model predicts whether the message is spam or not.

## Dataset

The project uses the SMS Spam Collection dataset stored in:

```text
spam.csv
```

The dataset contains labeled SMS messages categorized as:

- Spam
- Ham (Not Spam)

## Model Files

### vectorizer.pkl

Stores the trained TF-IDF vectorizer.

### model.plk

Stores the trained Machine Learning classifier.

## Example

**Input**

```text
Congratulations! You've won a free iPhone. Click here now.
```

**Output**

```text
Spam
```

**Input**

```text
Hey, are we meeting at 6 PM today?
```

**Output**

```text
Not Spam
```

## Future Improvements

- Deploy on Streamlit Cloud.
- Add confidence scores.
- Support multiple languages.
- Compare multiple ML algorithms.
- Improve UI/UX.

## Author

Manoj Kumar

## License

This project is intended for educational and learning purposes.
