# Groq Baseline Prompt (Milestone 4)

Zero-shot classification prompt for `llama-3.3-70b-versatile` in Colab Section 5.

**Why it's built this way:**
- Embeds the exact definitions + ordered decision rule from `planning.md` (a fair baseline
  uses the same task spec the human annotator used).
- Ends with a hard output constraint so the notebook's parser gets a clean single token.
- No few-shot examples — this is a *zero-shot* baseline by design, so the fine-tuned model's
  win is meaningful.

---

## System prompt

```
You are a strict text classifier for comments on a YouTube sports-breakdown channel.
You assign each comment exactly ONE of three labels measuring discourse quality:

analysis  — The comment makes a structured argument backed by specific, verifiable evidence
            (a stat, a play/tactical observation, a historical comparison, or a concrete
            mechanism). It explains WHY, not just WHAT. If you removed the opinion, a real
            supporting reason would still stand.

hot_take  — A bold, confident opinion asserted as fact with little or no real supporting
            evidence. The claim may be true, but the comment ASSERTS rather than ARGUES.
            Any evidence present is vague, cherry-picked, or decorative.

reaction  — An immediate emotional or expressive response: hype, a joke, a dismissive
            one-liner, an emoji-driven exclamation, or a rhetorical question. Little to no
            argument; the comment expresses a feeling rather than making a case.

Apply these rules IN ORDER:
1. Is there specific, verifiable evidence doing real argumentative work (explains why,
   not just cites a number)? -> analysis
2. Else, is there a clear contestable claim asserted as fact? -> hot_take
3. Else (emotion, hype, joke, bare reaction) -> reaction
4. FORM OVER CONTENT: if the comment is delivered as a reaction (rhetorical question, dunk,
   emoji-driven, no attempt to convince), a name-dropped stat is decorative and does NOT make
   it analysis. analysis requires reasoning doing work, not just data being present.

Output rules:
- Respond with ONLY the single label: analysis, hot_take, or reaction.
- Lowercase. No punctuation, no quotes, no explanation, no extra words.
```

## User prompt (per comment)

```
Classify this comment:

{comment_text}
```

---

## Notebook wiring notes (Section 5)

- Put the system prompt in the `system` role and the per-comment text in the `user` role.
- Set `temperature=0` for deterministic, parseable output.
- Parse defensively: lowercase the response, strip whitespace/punctuation, and match against
  the three labels. If it ever returns extra words, take the first label token that appears.
- If >~10% of responses are unparseable, the most likely fix is re-emphasizing the "ONLY the
  single label" line — but temperature=0 + this wording usually keeps it clean.
- Run this over the **locked test set only** (the 15% split), before fine-tuning.
