# TakeMeter

A fine-tuned text classifier that scores **discourse quality** in the comment section of a
YouTube sports breakdown channel. Each comment is classified as `analysis`, `hot_take`, or
`reaction`. This repo holds the dataset, planning docs, evaluation outputs, and the report.

> **Status:** 🚧 In progress. Sections marked _TODO_ get filled in as milestones complete.

---

## Community choice and reasoning

_TODO (Milestone 6 — can lift from `planning.md` §1):_ which channel, why its comments vary
enough in quality to be an interesting classification task.

## Label taxonomy

| Label | One-sentence definition | Example 1 | Example 2 |
|-------|------------------------|-----------|-----------|
| `analysis` | Structured argument backed by specific, verifiable evidence (stat, tactical observation, comparison). | _TODO_ | _TODO_ |
| `hot_take` | Bold opinion asserted as fact with little/no real supporting evidence. | _TODO_ | _TODO_ |
| `reaction` | Immediate emotional/expressive response — hype, joke, one-liner; no real argument. | _TODO_ | _TODO_ |

Full definitions and decision rules: see [`planning.md`](planning.md).

## Data: collection, labeling, distribution

- **Source:** _TODO (channel + which videos)._
- **Labeling process:** _TODO (manual, definitions from planning.md, pre-label disclosure if used)._
- **Label distribution:**

| Label | Count | % |
|-------|------:|--:|
| analysis | _TODO_ | _TODO_ |
| hot_take | _TODO_ | _TODO_ |
| reaction | _TODO_ | _TODO_ |
| **Total** | _TODO_ | 100% |

- **3 difficult-to-label examples + decisions:** _TODO (pull from planning.md §3)._

## Fine-tuning approach

- **Base model:** `distilbert-base-uncased`.
- **Training setup:** _TODO (epochs, LR, batch size — note defaults were 3 / 2e-5 / 16)._
- **Key hyperparameter decision:** _TODO (what you changed or kept, and why)._

## Baseline (zero-shot)

- **Model:** Groq `llama-3.3-70b-versatile`, no task-specific training.
- **Prompt used:** _TODO (paste the exact prompt)._
- **How results were collected:** _TODO (ran over locked test set in notebook Section 5)._

## Evaluation report

### Overall accuracy

| Model | Accuracy | Macro-F1 |
|-------|---------:|---------:|
| Zero-shot baseline (Groq) | _TODO_ | _TODO_ |
| Fine-tuned DistilBERT | _TODO_ | _TODO_ |

### Per-class metrics

| Label | Baseline P / R / F1 | Fine-tuned P / R / F1 |
|-------|---------------------|------------------------|
| analysis | _TODO_ | _TODO_ |
| hot_take | _TODO_ | _TODO_ |
| reaction | _TODO_ | _TODO_ |

### Confusion matrix (fine-tuned, test set)

_Written as text below; supplementary image committed as `confusion_matrix.png`._

| true \ pred | analysis | hot_take | reaction |
|-------------|---------:|---------:|---------:|
| **analysis** | _TODO_ | _TODO_ | _TODO_ |
| **hot_take** | _TODO_ | _TODO_ | _TODO_ |
| **reaction** | _TODO_ | _TODO_ | _TODO_ |

### 3 wrong predictions, analyzed

1. _TODO — comment, true label, predicted label, **why** (which boundary, why hard, labeling vs data problem, what would fix it)._
2. _TODO_
3. _TODO_

### Sample classifications (fine-tuned model)

| Comment | Predicted | Confidence |
|---------|-----------|-----------:|
| _TODO_ | _TODO_ | _TODO_ |

_For one correct example above:_ _TODO — one sentence on why the prediction is reasonable._

## Reflection: what the model learned vs. what I intended

_TODO — higher-level than the wrong-prediction list. What did the decision boundary actually
capture? What did it overfit to (emojis? length? keywords like "stats"?) and what did it miss?_

## Spec reflection

- **One way the spec helped:** _TODO._
- **One way my implementation diverged from it and why:** _TODO._

## AI usage

_TODO — at least 2 specific instances: what I directed the AI to do, what it produced, what I
changed/overrode. Disclose any annotation pre-labeling here._

---

## Repo contents

- [`planning.md`](planning.md) — design decisions, label definitions, edge-case rules.
- [`data/takemeter_dataset.csv`](data/takemeter_dataset.csv) — the 200+ labeled examples (single file; notebook splits it).
- `evaluation_results.json` — exported from Colab (Milestone 5).
- `confusion_matrix.png` — exported from Colab (supplementary to the markdown table).
- [`LABELING_GUIDE.md`](LABELING_GUIDE.md) — workflow for annotating the dataset.

## How this was built

Fine-tuning ran in the starter Google Colab notebook on a free T4 GPU. This repo holds
everything outside the notebook.
