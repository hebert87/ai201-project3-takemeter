# Labeling Guide

Your workflow for collecting and annotating the 200+ comments. Keep this open while you work.

## The CSV

`data/takemeter_dataset.csv` has three columns:

- `text` — the comment, **in double quotes**. If the comment itself contains a `"`, double it (`""`).
- `label` — exactly one of: `analysis`, `hot_take`, `reaction`.
- `notes` — anything that gave you pause (leave blank if clean). Write `prelabeled` here if an LLM pre-labeled the row.

The three rows currently in the file are *examples* — delete them once you start, or keep and overwrite.

## The decision rule (apply in this order)

1. Is there **specific, verifiable evidence doing real argumentative work** (a stat, a play/tactical observation, a comparison)? → **`analysis`**
2. Else, is there a **clear contestable claim asserted as fact** with weak/decorative/no evidence? → **`hot_take`**
3. Else (emotion, hype, joke, bare one-liner, vibe) → **`reaction`**

Tie-breaker for analysis vs hot_take: *strip the opinion framing — is there still a reason standing that genuinely supports the claim?* Yes → analysis. No → hot_take.

## Targets

- **200+ rows total.**
- Aim ~33% per label. Hard rule: no label below 20% or above 70%.
- After ~50 rows, run a quick count (below) and course-correct which videos you pull from.

## Quick count command

From the repo root:

```bash
tail -n +2 data/takemeter_dataset.csv | sed 's/.*,\([a-z_]*\),[^,]*$/\1/' | sort | uniq -c
```

(Or just open in a spreadsheet and use a pivot/COUNTIF — easier and less error-prone.)

## Collection tips

- Pull from 3–5 videos. Breakdown/film-room videos → more `analysis`. Highlight/hype/drama videos → more `reaction` and `hot_take`. Mix them to hit balance.
- Copy the comment text only — strip usernames, like counts, "Reply", timestamps.
- Skip: spam/links, sub-3-word noise with zero signal, non-English.
- When a row gives you pause, **write why in `notes`** — you need 3 of these for the README.

## Pre-labeling with an LLM (optional)

If you paste batches to an LLM for a first-pass label: give it the three definitions + the
ordered decision rule above, ask for one label per comment, then **review and fix every row**
yourself. Mark those rows `prelabeled` in `notes`. Disclose it in the README AI-usage section.

## When you're done

1. Confirm 200+ rows and the distribution is within 20–70% per label.
2. Append your 3 hardest examples + decisions to `planning.md` §3.
3. Fill the distribution table in `README.md`.
4. Move to Milestone 4 (baseline) in the Colab notebook.
