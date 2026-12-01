# MyMedAdvisor: Disease Prediction and Medicine Recommendation

Team project behind the IEEE ICCRTEE 2025 paper "MyMedAdvisor Using Machine Learning" ([IEEE Xplore](PASTE_IEEE_LINK)). The system predicts a likely disease from symptoms and lists related medicines.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/k-s-balaji/MyMedAdvisor_Using_Machine_Learning/blob/main/MyMedAdvisor_Using_Machine_Learning.ipynb)

## Team and contributions

| Member | Contribution |
|---|---|
| **Balaji K S** | Contributed to the development and implementation of Random Forest, SVM and Gradient Boosting classifiers for disease prediction. Evaluated and compared them using accuracy, precision, recall and F1-score (Steps 3–4 of the notebook). |
| **Ajay Kumar P** | Data preparation: loaded and cleaned the medicine data, applied NLP preprocessing (punctuation and stop-word removal, stemming), handled missing values and encoded symptoms into binary features (Steps 1–2 of the notebook). |

The paper has additional co-authors, listed on [IEEE Xplore](https://ieeexplore.ieee.org/document/11053111).

## Pipeline (notebook steps)
1. Data loading
2. Preprocessing and encoding (NLP cleaning, one-hot symptom features)
3. Model building: Random Forest, SVM, Gradient Boosting
4. Performance evaluation
5. Sample test predictions
6. Disease prediction from entered symptoms
7. Medicine recommendation

## Data
620 binary symptom features, 50 disease classes, 9,720 records. Source dataset: [ADD SOURCE / LINK].

## Results (micro-averaged, test set)

| Model | Accuracy |
|---|---|
| SVC | 97.67% |
| Random Forest | 98.42% |
| Gradient Boosting | 98.18% |

Random Forest performed best, in line with the 98.42% reported in the paper. Results vary slightly between runs. UPDATE THIS TABLE FROM YOUR FINAL RUN.

## How to run
1. Click **Open in Colab**.
2. Upload the CSV files from the `data` folder to the Colab files panel (or keep the `data/` paths if you cloned the repo).
3. Run all cells.

## Tech stack
Python, Pandas, NLTK, scikit-learn, Matplotlib, WordCloud

## Disclaimer
This is an academic project. It is not medical advice and must not be used to diagnose or choose medication.

## License
MIT
