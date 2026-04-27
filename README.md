# Sentiment Analysis System

A deep learning-based NLP project that classifies student feedback into positive or negative sentiment using BiGRU with Attention.

---

## Features

- Advanced preprocessing (emoji handling, normalization)
- Tokenization and sequence padding
- Multiple model comparison
- Best model: BiGRU with Attention
- Real-time prediction system

---

## Model Performance

| Model | Accuracy |
|------|--------|
| BiLSTM | 78.44% |
| BiGRU | 79.05% |
| CNN | 79.13% |
| CNN+BiGRU | 78.81% |
| BiGRU + Attention | 79.18% |

---

## Preprocessing

- Removed URLs and mentions  
- Converted emojis and emoticons  
- Expanded contractions  
- Normalized repeated characters  

---

## Tech Stack

- Python  
- TensorFlow / Keras  
- Natural Language Processing  

---

## Dataset

- Sentiment140 (1.6 million tweets)  
- Used subset: 50,000 samples  

---

## Future Work

- Add neutral sentiment class  
- Improve sarcasm detection  
- Explore transformer-based models  

---

## Author

Lakshaya R
