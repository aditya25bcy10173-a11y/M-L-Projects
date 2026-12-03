# SMS Scam & Spam Message Classification

A notebook-based text-classification experiment using the ScamShield dataset. The notebook explores real-message filtering, text cleaning, TF-IDF representations, and supervised classification workflows for identifying suspicious messages.

## Workflow

```mermaid
flowchart TD
    A[Load ScamShield dataset] --> B[Inspect splits and labels]
    B --> C[Filter real-message records]
    C --> D[Clean and normalize text]
    D --> E[TF-IDF word and bigram features]
    E --> F[Train classification models]
    F --> G[Evaluate on validation/test data]
    G --> H[Export model and vectorizer artifacts]
```

## Repository contents

- `sms.ipynb` — dataset exploration, text preprocessing, feature extraction, and model experiments.
- `text_utils.py` — reusable message cleaner that normalizes password-like strings, URLs, masked sequences, digits, and whitespace.
- `sms_classifier.joblib` — saved classifier artifact.
- `readme` — legacy note file.

## Dataset

The notebook loads `sidzzz07/scamshield-dataset` using Hugging Face Datasets. It inspects train/validation/test splits and filters records whose IDs begin with `real_` in parts of the workflow. Check the dataset card for source, label definitions, licensing, and any synthetic-data policy before reuse.

## Setup

```bash
git clone https://github.com/aditya25bcy10173-a11y/M-L-Projects.git
cd M-L-Projects/SMS
python -m venv .venv
```

Activate the environment and install the notebook dependencies:

```bash
pip install pandas numpy datasets huggingface-hub scikit-learn joblib jupyter
jupyter notebook sms.ipynb
```

## Notes

The notebook contains multiple experimental training paths and should be reviewed from top to bottom before using exported artifacts. Reproduce the exact preprocessing and label mapping used to train a model before inference. Do not treat model predictions as a guarantee that a message is safe.

## License

No project-specific license file was identified.