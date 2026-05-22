# 🎫 SupportIQ — Auto Tagging Support Tickets Using LLM

> An AI-powered system that automatically classifies and tags customer support tickets into categories using Large Language Models — with zero-shot, few-shot, and fine-tuned approaches.

---

## ✨ Features

- **Zero-Shot Classification** — No training required. Uses `facebook/bart-large-mnli`.
- **Few-Shot Classification** — 10 labelled examples improve accuracy significantly.
- **Fine-Tuned Model** — DistilBERT fine-tuned on your own labelled data.
- **Top-3 Predictions** — Returns the 3 most likely categories with confidence scores.
- **Batch Prediction** — Upload a CSV of tickets and download results instantly.
- **Interactive Dashboard** — 7-page Streamlit UI with charts, metrics, and comparisons.
- **Modular Architecture** — Every component is a clean, testable Python module.

---

## 🗂️ Project Structure

```
support-ticket-auto-tagging/
│
├── data/
│   ├── raw/                    # Place original raw data here
│   ├── processed/              # Preprocessed datasets saved here
│   └── sample_dataset.csv      # 100 labelled support tickets (ready to use)
│
├── models/
│   ├── fine_tuned/             # Saved fine-tuned DistilBERT model
│   └── saved_models/           # Other checkpoints
│
├── notebooks/
│   └── experimentation.ipynb   # Interactive exploration and testing
│
├── src/
│   ├── config.py               # All configuration in one place
│   ├── utils.py                # Logging, timing, file helpers
│   ├── data_loader.py          # CSV loading and validation
│   ├── preprocessing.py        # Text cleaning, label encoding, splitting
│   ├── zero_shot_classifier.py # Zero-shot NLI classification
│   ├── few_shot_classifier.py  # Few-shot prompt-augmented classification
│   ├── fine_tuning.py          # Fine-tune DistilBERT with Trainer API
│   ├── inference.py            # Load fine-tuned model for prediction
│   └── evaluation.py           # Metrics, charts, confusion matrix
│
├── app/
│   ├── streamlit_app.py        # Main Streamlit dashboard (7 pages)
│   ├── ui_components.py        # Reusable UI widgets
│   └── styles.css              # Custom dark theme
│
├── prompts/
│   ├── zero_shot_prompt.txt    # Zero-shot prompt template
│   └── few_shot_prompt.txt     # Editable few-shot examples
│
├── results/
│   ├── metrics/                # Saved JSON metrics
│   ├── plots/                  # Exported charts
│   └── predictions/            # Batch prediction CSVs
│
├── requirements.txt
├── README.md
├── .gitignore
└── run.sh                      # One-command launcher
```

---

## 🚀 Quick Start

### 1. Clone / Download

```bash
git clone https://github.com/yourname/support-ticket-auto-tagging.git
cd support-ticket-auto-tagging
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
# OR
bash run.sh install
```

### 3. Launch the Dashboard

```bash
streamlit run app/streamlit_app.py
# OR
bash run.sh
```

Open your browser at **http://localhost:8501**

### 4. (Optional) Fine-Tune the Model

```bash
python -m src.fine_tuning
# OR
bash run.sh train
```

Training takes ~5 minutes on a GPU, ~30 minutes on CPU.

---

## 🤖 Models Used

| Model | Approach | Hugging Face ID |
|-------|----------|-----------------|
| BART-large-MNLI | Zero-Shot | `facebook/bart-large-mnli` |
| DistilBERT-MNLI | Few-Shot | `typeform/distilbert-base-uncased-mnli` |
| DistilBERT | Fine-Tuned | `distilbert-base-uncased` |

---

## 📊 Expected Performance

| Approach | Accuracy | F1 Score |
|----------|----------|----------|
| Zero-Shot | ~62% | ~0.59 |
| Few-Shot | ~71% | ~0.69 |
| Fine-Tuned | ~92% | ~0.91 |

*Performance on 10-class classification with 100 test samples.*

---

## 📝 Ticket Categories

| Category | Description |
|----------|-------------|
| Billing Issue | Payment problems, wrong charges |
| Technical Problem | Bugs, crashes, API errors |
| Refund Request | Return & money-back requests |
| Account Access | Login, lock-out, session issues |
| Subscription Issue | Plan changes, renewals, cancellations |
| Shipping Delay | Late or lost deliveries |
| Product Defect | Damaged or faulty goods |
| Password Reset | Forgotten or expired passwords |
| Complaint | Negative experience reports |
| General Inquiry | Information requests |

---

## 🖥️ Dashboard Pages

1. **Home** — Overview and quick stats
2. **Predict Ticket** — Live single + batch prediction
3. **Model Comparison** — Side-by-side accuracy charts
4. **Evaluation Metrics** — Confusion matrices & reports
5. **Dataset Explorer** — Filter, visualise, download data
6. **About** — Architecture and tech stack

---

## 📤 Example Output

**Input:**
```
My order arrived damaged and I want a refund for it.
```

**Output (Zero-Shot):**
```
1. Product Defect — 91.2%
2. Refund Request — 87.5%
3. Complaint      — 62.3%
```

---

## 🔧 Configuration

All settings are in `src/config.py`:

```python
CATEGORIES     = [...]         # Add/remove categories here
ZERO_SHOT_MODEL = "..."        # Swap model
TOP_K           = 3            # Change number of predictions
BATCH_SIZE      = 16           # Training batch size
NUM_EPOCHS      = 3            # Training epochs
```

---

## 📖 Adding Your Own Data

1. Prepare a CSV with columns: `ticket_text`, `category`
2. Place it in `data/raw/`
3. Update `SAMPLE_DATASET_PATH` in `src/config.py`
4. Re-run fine-tuning: `bash run.sh train`

---

## 🔬 Customising Few-Shot Examples

Edit `prompts/few_shot_prompt.txt`:

```
Ticket: "Your example ticket here." → Category: "Billing Issue"
```

The classifier picks these up automatically — no code changes needed.

---

## 📄 License

MIT License — see `LICENSE` for details.

---

## 🙏 Acknowledgements

- [Hugging Face Transformers](https://huggingface.co/transformers/)
- [Streamlit](https://streamlit.io/)
- [facebook/bart-large-mnli](https://huggingface.co/facebook/bart-large-mnli)
# Phase-2-Task-5-Auto-Tagging-Support-Tickets-Using-LLM
