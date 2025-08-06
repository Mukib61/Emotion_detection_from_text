# Emotion Classification from Tweets using Machine Learning and Deep Learning Models

## 📌 Purpose
The purpose of this project is to **compare the performance of different machine learning and deep learning models** for classifying emotions in tweets.

---

## 🧠 Algorithms/Models Used
1. **Logistic Regression (LR)**
2. **Random Forest (RF)**
3. **Convolutional Neural Network (CNN)**
4. **Neural Network (NN)**
5. **BERT (Bidirectional Encoder Representations from Transformers)**

---

## 🏆 Results (Accuracy)
| Model         | Accuracy |
|---------------|----------|
| Logistic Regression (LR) | 0.552    |
| Random Forest (RF)       | 0.544    |
| Convolutional Neural Network (CNN) | 0.558    |
| Neural Network (NN)      | 0.555    |
| **BERT**                 | **0.620** |

---

## ✅ Best Model: BERT

**Why BERT?**
- Achieved the highest accuracy of **62%**
- Capable of capturing **contextual relationships** and **semantic nuances** in language
- Outperformed traditional models due to its **transformer-based architecture**
- Demonstrated superior generalization and predictive performance

These results highlight the effectiveness of BERT in text classification tasks and underscore the value of using transformer-based models in NLP.

---

## 📊 Dataset

- **Source**: Twitter (via [data.world](https://data.world))
- **Provided by**: [Crowdflower](https://www.figure-eight.com/), a US-based data enrichment and crowdsourcing company
- **Size**: 39,827 tweets
- **Labels**: 13 different emotional attitudes

---

## 🔄 Preprocessing

### ✅ Class Balancing
- The dataset was imbalanced across 13 classes
- To reduce imbalance, classes were grouped into **three main categories**:

| Emotion Category | Included Emotions |
|------------------|-------------------|
| **Positive**     | Enthusiasm, Love, Fun, Happiness, Relief |
| **Negative**     | Empty, Sadness, Worry, Hate, Boredom, Anger |
| **Neutral**      | Surprise, Neutral |

- This categorization reduced the imbalance rate to **13.17%**, closer to ideal thresholds.

### 🧹 Data Cleaning
Steps performed:
- Removed special characters
- Removed single characters and unnecessary whitespaces
- Removed prefixed `'b'` from byte strings
- Converted text to lowercase
- Applied **lemmatization**
- Removed **stopwords**

### 🔠 Tokenization
Used **NLTK’s `sent_tokenize()`** method to split text into sentences for effective processing.

---

## 💻 Technologies Used
- Python
- scikit-learn
- TensorFlow / Keras
- NLTK
- Transformers (HuggingFace)
- Pandas, NumPy
- Matplotlib / Seaborn

  
