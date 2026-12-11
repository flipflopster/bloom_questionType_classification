# bloom_questionType_classification

Code repository for the master's thesis **"Question Classification: A Supervised Learning Approach to Support Test-Making"**
by Filipe Almeida Delmotte (Master in Computer Engineering, Iscte – Instituto Universitário de Lisboa).

The thesis classifies exam questions automatically, in English and in Portuguese, for two tasks:

- **Bloom's Taxonomy level**, using the first three levels: Remember (`BT1`), Understand (`BT2`) and Apply (`BT3`);
- **Question format**: true/false, multiple choice, short answer and long answer.

It compares classical pipelines (Bag-of-Words or TF-IDF vectors with an SVM or Logistic Regression classifier) with
fine-tuned transformer models (`roberta-base` for English, `xlm-roberta-base` for Portuguese).
The results are reported and discussed in the thesis.

## Contents

| Path | Description |
|---|---|
| [`text_classification_pipeline.ipynb`](text_classification_pipeline.ipynb) | The full pipeline: data loading, preprocessing, text representation, training, repeated evaluation and the preprocessing ablation |
| [`data/joined_dataset_translated_deepl.csv`](data/joined_dataset_translated_deepl.csv) | Bloom's Taxonomy dataset: 6,401 questions (`BT1`–`BT3`) in English and Portuguese |
| [`data/question_type_handpicked.csv`](data/question_type_handpicked.csv) | Question format dataset: 339 questions in English and Portuguese |
| [`data/README.md`](data/README.md) | Dataset columns, sources and licensing |

## Method

What the notebook does:

- **Data**: English runs use the original question text and Portuguese runs use its translation. Questions with
  identical text are kept once. The Bloom task keeps levels `BT1`–`BT3`.
- **Preprocessing (classical models)**: NLTK tokenization, then normalization (lowercase, punctuation removed,
  alphabetic tokens only). Stop-word removal (NLTK) and lemmatization (spaCy) are optional. Answer options (A–E) can
  optionally be appended to the question as `question? A) option B) option ...`.
- **Preprocessing (transformers)**: the raw question text, optionally followed by the answer options in the same format.
- **Text representation**: scikit-learn `CountVectorizer` (BOW) or `TfidfVectorizer` (TF-IDF). The token pattern is
  extended to keep the option markers `a)`–`e)` and `?`. The vocabulary is learned from all questions of the dataset
  before the train/test splits. Transformers use their pretrained tokenizers, with a maximum of 100 tokens.
- **Classification**: `SVC()` with default parameters and `LogisticRegression(max_iter=1000)`. The transformers are
  fine-tuned end-to-end (encoder and classification head) for 10 epochs, with batch size 32 and AdamW at learning
  rate 2e-5.
- **Evaluation**: each configuration is run 30 times. Each run makes a new random, stratified 80% / 20% train/test
  split, trains the model and evaluates it on the test part. The notebook reports the mean and standard deviation of
  accuracy and macro-F1 over the runs, plus the confusion matrix averaged over the runs.

The split seeds are drawn at random on every execution (`SEED = None`), as in the thesis experiments, so a re-run gives
slightly different numbers. Set `SEED` to an integer to make a run repeatable.

## Setup

Tested with Python 3.13.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -m spacy download pt_core_news_sm
```

On Windows, the PyPI build of PyTorch is CPU-only. For GPU fine-tuning, install the CUDA build before the
requirements:

```bash
pip install torch==2.6.0 --index-url https://download.pytorch.org/whl/cu124
```

The pretrained transformer models are downloaded from Hugging Face the first time they are used.

## Usage

Open `text_classification_pipeline.ipynb`, set the options in the **Configuration** cell and run all cells.
Tables and confusion-matrix figures are written to `results/`.

| Experiment in the thesis | Configuration |
|---|---|
| Classical models | `USE_TOKENIZATION = True`, `USE_NORMALIZATION = True`; `USE_STOPWORD_REMOVAL`, `USE_LEMMATIZATION` and `APPEND_OPTIONS` varied; `VECTORIZER = 'bow'` or `'tfidf'`; `USE_SVM = True`, `USE_LOGREG = True` |
| Preprocessing ablation (all combinations at once) | `RUN_ABLATION = True` |
| Transformer models | all preprocessing flags `False`; `APPEND_OPTIONS = True` or `False`; `VECTORIZER = 'roberta'` with `LANGUAGE = 'en'`, `VECTORIZER = 'xlm_roberta'` with `LANGUAGE = 'pt'` |
| Long vs. short answer | `TASK = 'question_type'`, `QUESTION_TYPE_CLASSES = ['short_answer', 'long_answer']` |

Classical models run in seconds to minutes on a CPU. Fine-tuning a transformer 30 times on the Bloom dataset takes on
the order of an hour or more on a consumer GPU.

## License

The code is released under the [MIT License](LICENSE). The datasets are covered by the terms in
[`data/README.md`](data/README.md).
