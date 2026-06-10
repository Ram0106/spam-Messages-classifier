# Spam Email Classifier

A binary text classifier that detects whether a message is spam or ham (not spam). Built using Python and scikit-learn.

## Dataset

- Source: SMS Spam Collection Dataset
- Size: 5,572 messages
- Labels: ham (0) and spam (1)

## How It Works

1. Load and preprocess the dataset
2. Convert text messages into numerical features using TF-IDF Vectorization
3. Train a Multinomial Naive Bayes model
4. Evaluate on a 20% test split

## Model Performance

- Algorithm: Multinomial Naive Bayes
- Accuracy: 96%

## Tech Stack

- Python
- pandas
- NumPy
- scikit-learn (TfidfVectorizer, MultinomialNB, train_test_split, accuracy_score)

## Project Structure

```
spam-email-classifier/
├── spam.csv          # Dataset
├── spam_detector.py  # Main script
└── README.md
```

## How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/spam-email-classifier.git
cd spam-email-classifier
```

2. Install dependencies

```bash
pip install pandas numpy scikit-learn
```

3. Run the script

```bash
python spam_detector.py
```

## Example Prediction

Input: "Congratulations! You won a free iPhone"
Output: spam

## What I Learned

- Text preprocessing with TF-IDF
- Training and evaluating a Naive Bayes classifier
- Binary classification workflow with scikit-learn
