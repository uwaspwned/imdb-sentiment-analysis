# Movie Review Sentiment Analysis with Logistic Regression

> A text classification project using Logistic Regression. This project explores text vectorization methods (BoW, TF-IDF, n-grams) and the impact of hyperparameters on model performance.

* * *

## About The Project

The goal of this project is to classify movie reviews from the IMDB dataset (50,000 reviews) into positive and negative sentiments using Logistic Regression.

* * *

## Experiment Results

| Model | Vectorization | C Parameter | Accuracy |
|-------|---------------|-------------|----------|
| Baseline | 5000 words, unigrams | 1.0 | 0.8852 |
| Optimized | 10000 words, unigrams | 2.0 | 0.8893 |
| Final | 10000 words, unigrams+bigrams, custom stop_words | 2.0 | **0.8990** |

* * *

## Conclusions

1. **Achieved Accuracy**: the final model achieves 89.9% accuracy, which is comparable to the best results for classical approaches on this dataset.

2. **Key Improvements**:
   - Increasing vocabulary to 10,000 words yielded a ~0.4% boost
   - Adding bigrams while preserving negations yielded a ~1% boost
   - Regularization tuning (C=2.0) further improved performance

3. **Fundamental Limitations**:
   - Bag-of-Words based models cannot fully capture context and word order
   - The achieved ~90% accuracy is close to the theoretical maximum for this approach

* * *

## Potential Future Improvements

1. **Enhanced Preprocessing**:
   - Lemmatization and stemming

2. **Alternative Models**:
   - SVM with linear kernel
   - Random Forest
   - Gradient boosting on TF-IDF features
   - Transformers (BERT, RoBERTa)

3. **Methodological Enhancements**:
   - Cross-validation for hyperparameter tuning
   - Deeper error analysis on subsets

* * *

## Technologies Used

- **Python** 3.9+
- **pandas** — data processing
- **scikit-learn** — pipelines, vectorization, Logistic Regression, metrics
- **matplotlib**, **seaborn** — visualization
- **Jupyter Notebook** — development environment

* * *

## Try It Yourself

1. Clone the repository:

```bash
git clone https://github.com/uwaspwned/imdb-sentiment-analysis.git
cd imdb-sentiment-analysis
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews) and place the `IMDB Dataset.csv` file in the project folder

4. Run Jupyter Notebook:

```bash
jupyter notebook sentiment_analysis.ipynb
```

⭐ If you found this project useful — please star it!