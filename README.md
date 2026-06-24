# TakeMeter

A fine-tuned text classifier that scores **discourse quality** in the comment section of a
YouTube sports breakdown channel. Each comment is classified as `analysis`, `hot_take`, or
`reaction`. This repo holds the dataset, planning docs, evaluation outputs, and the report.

> **Status:** 🚧 In progress. Sections marked _TODO_ get filled in as milestones complete.

---

## Community choice and reasoning

The dataset is drawn from the **comment sections of YouTube football (soccer) breakdown /
tactical-analysis channels** covering the 2026 World Cup. These threads were chosen because a
single video's comments span the full quality spectrum the project cares about: dense,
mechanism-based tactical arguments sit right next to bold one-line opinions and pure emotional
reactions. The "analysis vs. hot take vs. reaction" distinction is one this community actively
recognizes and argues over (commenters routinely debate whether a take is "real analysis" or
just "lucky/hype"), which makes it a meaningful, community-grounded classification task. See
[`planning.md`](planning.md) §1 for the full reasoning.

## Label taxonomy

| Label | One-sentence definition | Example 1 | Example 2 |
|-------|------------------------|-----------|-----------|
| `analysis` | Structured argument backed by specific, verifiable evidence — a stat, a tactical/positional observation, or a comparison — that explains *why*, not just *what*. | "Declan Rice should have had three assists today. Once he subbed off, England suddenly looked lost in midfield and crumbled defensively." | "Netherlands literally did not press Japan in the first half and dropped into a mid block, respecting Japan's ability to play out of the press." |
| `hot_take` | A bold opinion asserted as fact with little/no real supporting evidence (any evidence is vague, cherry-picked, or decorative). | "He's the most overrated player of the decade and it's not even close." | "Japanese coach is so much better than Koeman." |
| `reaction` | An immediate emotional/expressive response — hype, joke, one-liner; no real argument. | "BROO this edit goes crazy 🔥 chills every time" | "Bellingham was brilliant!" |

Full definitions, the ordered decision rule, and edge-case rules: see [`planning.md`](planning.md).

## Data: collection, labeling, distribution

- **Source:** Public top-level comments and replies under World Cup 2026 match-breakdown
  videos on YouTube football-analysis channels (a post-match England v Croatia reaction video,
  plus tactical breakdowns of Portugal v DR Congo and Japan v Netherlands). Public comments
  only; usernames, timestamps, and like-counts were stripped.
- **Labeling process:** Comments were copy-pasted in raw batches and pre-labeled by an LLM
  (Claude) against the definitions and ordered decision rule in `planning.md`, then **every row
  was reviewed and corrected by hand**; borderline cases are flagged in the CSV `notes` column
  (this LLM-assisted pre-labeling is disclosed in the AI usage section below). Non-English
  comments were excluded (the base model is English-only), as were spam/links and zero-signal
  noise. The `reaction` class was over-represented after collection (the post-match hype thread
  was ~72% reaction), so collection was deliberately steered toward tactical-breakdown videos
  to grow `analysis`/`hot_take`, and 38 of the lowest-signal reactions were trimmed for balance.
- **3 difficult-to-label examples + decisions:** documented in [`planning.md`](planning.md) §3
  (the "Brunos ego" cherry-picked-correlation case, the "Pickford is a liability" heated-but-
  evidenced case, and the embedded-tactical-question case).
- **Label distribution:**

| Label | Count | % |
|-------|------:|--:|
| analysis | 58 | 28.4% |
| hot_take | 67 | 32.8% |
| reaction | 79 | 38.7% |
| **Total** | 204 | 100% |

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
