## SMS Spam Detector

A compact notebook workflow to clean SMS text and train/evaluate multiple spam classifiers (TF-IDF + RandomForest, Word2Vec/Doc2Vec, simple RNN).

- Notebook: `sms_spam_detector.ipynb`
- Data: `raw_messages.csv`, train/test splits (`train_texts.csv`, `test_texts.csv`, `train_labels.csv`, `test_labels.csv`)

### Run
1) Install Python deps for pandas, numpy, scikit-learn, gensim, keras, nltk, matplotlib.  
2) Open the notebook and run cells top to bottom.  
3) Review metrics/plots to compare models.
