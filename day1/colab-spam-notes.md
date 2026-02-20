
# 🧠 Extended Trainer Notes – SPAM vs NOT-SPAM Classifier

---

## 🔹 Stage 1: Training Data
- I show a very small set of texts – 9 examples (3 SPAM, 6 NOT-SPAM).
- I explain: "This is a very simplified case – ideal for demonstrating how ML works."
- Binary classification: 1 = SPAM, 0 = NOT-SPAM
- Question for the group: "Can such a dataset be sufficient?" → discussion about data size

---

## 🔹 Stage 2: CountVectorizer + LogisticRegression

### CountVectorizer:
- Converts text into numbers – counts how many times each word appears in the text (bag-of-words).
- Example: "win prize" → [1, 1, 0, 0] (i.e. presence of words in the vocabulary)
- Does not take into account context, order, or meaning of words.

### LogisticRegression:
- A classic regression model – learns the boundary between classes.
- Based on the logistic function – prediction is a value from 0 to 1 (i.e. probability).
- Works well with small, not very complex datasets.

---

## 🧪 Stage 3: Testing Your Own Text
- Participants enter their own examples.
- I discuss the prediction result and probability values.
- I show `predict_proba` and explain that we can change the decision threshold (e.g. 0.6 instead of the default 0.5).
- I encourage experimentation: "What happens if we add the word 'free'?"

---

## 🔄 Stage 4: Multinomial Naive Bayes

### What is it?
- A probabilistic model based on Bayes' theorem.
- Assumes feature independence (naive assumption – hence the name).
- Assumes that input data are word counts (perfectly fits CountVectorizer).
- Very fast, works well with small datasets and text classification.

### Why does it work differently than LogisticRegression?
- LogisticRegression learns weights – assigns each word a value of influence on the result.
- Naive Bayes works statistically – compares the probability of word occurrence in both classes.
- May handle rare words and small datasets better.

---

## 🧮 Stage 5: TF-IDF Vectorizer

### What is it?
- TF = Term Frequency (how many times a word appears in a document)
- IDF = Inverse Document Frequency (whether the word is unique across the entire dataset)
- Works like "weighting" – frequent but uninformative words (e.g. "the", "your", "please") get lower weight.

### What does it change?
- Reduces the influence of words that are too common.
- Amplifies the significance of words specific to a given class.
- Can improve model quality, especially when data contains duplicates or spammy phrases.

---

## 🧠 Stage 6: Feature Importance

- I will show which words the model considers typical for SPAM and NOT-SPAM.
- This is the first step toward model interpretability.
- Sometimes the model picks odd words – e.g. "download" as spammy.
- I ask the group: "What surprised you in this list?"

---

## ✅ At the End
- I encourage participants to change the text, add new examples.
- They can test different models and vectorizers.
- This is a great moment to talk about the difference between "good accuracy" and "good understanding of data".
