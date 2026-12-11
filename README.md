# SMS Spam Classification

This academic practice project explores supervised text classification on labeled SMS messages. The repository includes an exploration notebook, data directories, and a record of experiments with text cleanup, bag-of-words, TF-IDF, and Multinomial Naive Bayes.

## Run the notebook

From the repository root with Python 3:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook notebooks/01_exploration.ipynb
```

[The exploration notebook](notebooks/01_exploration.ipynb) and [experiment notes](experiments/notes.md) are the entry points. The notes describe a held-out test split and fitting the TF-IDF vectorizer on training data before evaluating a Naive Bayes baseline. They record accuracy as the evaluation metric without publishing a numerical score or a reusable benchmark command.

## Follow-up evaluation

Package preprocessing and model fitting into a scikit-learn pipeline, fix the split seed, and report spam precision, recall, and F1 alongside accuracy. A majority-class baseline and confusion matrix would make the results easier to interpret.
