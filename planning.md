# TakeMeter — Planning

> Working notes and design decisions, written **before** data collection.
> The polished, reader-facing version of this lives in `README.md`.

---

## 1. Community

**Community:** Comment sections of a **YouTube sports breakdown / film-room channel**
(candidate channels below — pick one and lock it before collecting).

Candidate channels (pick ONE, note it here once chosen):
- `[ ]` **JxmyHighroller** — NBA analysis/storytelling; comments range from genuine tactical points to pure hype.
- `[ ]` **Thinking Basketball** — heavy film/stat analysis; attracts both serious analysis and contrarian hot takes.
- `[ ]` **Coach Nick / BBALLBREAKDOWN** — tactical breakdowns; strong analysis-vs-reaction split.
- `[ ]` **JJ Redick / mainstream NBA show clips** — broader audience → more reaction/hot-take noise (good for balance).

**Chosen channel:** `__________` (fill in)

**Why this community is a good fit for classification:**
Sports breakdown videos provoke a wide *quality spectrum* of comments in the same thread:
some viewers respond with film/stat-backed arguments, some drop a confident one-liner with
no support, and many just react emotionally ("GOAT", "this aged well 😂"). That natural
variance is exactly what a discourse-quality classifier needs — if every comment were the
same register, there'd be nothing to learn. The "analysis vs. hot take vs. reaction"
distinction is also something the community itself recognizes and argues about constantly.

---

## 2. Labels (taxonomy)

Three mutually exclusive labels. A comment gets **exactly one**.

### `analysis`
**Definition:** The comment makes a structured argument backed by specific, verifiable
evidence — a stat, a play/tactical observation, a historical comparison, or a concrete
mechanism. If you removed the opinion, there would still be a reason left standing.

Examples:
1. > "People forget his on/off was +12 that season — the offense completely fell apart when he sat, which is why the 'empty stats' argument doesn't hold up."
2. > "The reason the zone worked here is the weak-side defender is cheating two steps toward the nail, so the corner skip is always open. Watch the help rotation at 4:12."

### `hot_take`
**Definition:** A bold, confident *opinion* stated as fact with little or no supporting
evidence. The claim might be true, but the comment **asserts** rather than **argues**.
Evidence, if present, is vague, cherry-picked, or decorative.

Examples:
1. > "He's the most overrated player of the decade and it's not even close."
2. > "Prime Iverson beats any guard in today's league, easy. Nobody could check him."

### `reaction`
**Definition:** An immediate emotional or expressive response to the video or moment.
Little to no argument — the comment is expressing a *feeling*, hype, a joke, or a one-liner.

Examples:
1. > "BROO this edit goes crazy 🔥 chills every time"
2. > "Nah this aged like milk 💀💀"

---

## 3. Hard edge cases (decision rules)

### 3 genuinely difficult examples I labeled (and what I decided)

**1. "Brunos ego is back after winning the PFA. Every time he controls the game Portugal
plays bad. Last year Vitinha controlled the game and we won the Nations League."**
Candidate labels: `analysis` vs `hot_take`. It *looks* like analysis — it cites a comparison
(Vitinha controlling → won the Nations League) as evidence. **Decided `hot_take`.** Per Edge
Case A, the "evidence" is a single cherry-picked correlation deployed to prop up an "ego" jab,
not reasoning that does real work. Strip the opinion and you're left with one decorative data
point, not an argument.

**2. "Pickford is a liability why try and save that shot with one hand??? Also punching
crosses that should have been caught!"**
Candidate labels: `hot_take` vs `analysis`. The "liability" framing and the rant tone scream
hot take. **Decided `analysis`.** Stripping the opinion leaves two specific, verifiable
observations (the one-handed save attempt, punching catchable crosses) that genuinely support
the claim — that's evidence doing argumentative work, even though the delivery is heated. This
is the mirror image of #1: heated framing but *real* evidence vs calm-ish framing but
*decorative* evidence.

**3. "If the Netherlands start exploiting the wings faster with Van de Ven and Gakpo in the
next match, do you see them topping the group easily?"**
Candidate labels: `reaction` (it's a question) vs `analysis`. **Decided `analysis`.** Per Edge
Case C, a question that embeds a specific tactical observation/proposal (exploit the wings
with two named players) counts as analysis; only a *bare* question ("what should they do?")
would be `reaction`. The hardest part: the question is *asking for a prediction*, which pulled
toward reaction — but the embedded named-player tactical proposal is the deciding factor.

**Edge case A — opinion + one decorative stat.**
> "LeBron is overrated, his Finals record is 4-6."
Could be `analysis` (cites a stat) or `hot_take` (accusatory framing, cherry-picked number).
**Decision rule:** If the evidence would genuinely support the claim once you strip the
opinion framing → `analysis`. If the stat is selected *for effect* and isn't part of real
reasoning → `hot_take`. A lone won-loss record used as a mic-drop → **`hot_take`**.

**Edge case B — emotional reaction that contains a real point.**
> "I'm SO tired of people ignoring that his defense single-handedly won them the series 😤"
Emotional register (`reaction`) but there's an implicit claim.
**Decision rule:** If the emotional expression is the *point* and the claim is unsupported
assertion → judge by whether evidence is present. Pure emotion + bare assertion → `hot_take`
if there's a clear contestable claim, `reaction` if it's mostly venting/hype with no
arguable claim. Tie-breaker: is there anything a person could *argue back against*? If yes →
`hot_take`; if it's just a vibe → `reaction`.

**Edge case C — question.**
> "Wait why didn't they just double the post here?"
**Decision rule:** A genuine analytical question that advances discussion → `analysis` only
if it embeds a specific observation; a bare/rhetorical question → `reaction`.

**Edge case D — reaction-form comment that name-drops a stat or claim.**
> "Why are we acting like 30/10/10 in an elimination game is normal??"
> "People really forgot how bad he was in the 2011 Finals 💀"
Delivered as a reaction (rhetorical question / dunk / emoji), but a real stat or contestable
claim is present. Surfaced by the Milestone-2 label stress-test as the main strain point.
**Form-over-content rule:** classify by *delivery, not by the mere presence of a number*. A
stat name-dropped inside a "can you believe this" exclamation is decorative → `reaction` (or
`hot_take` if it's a flat assertion). It's only `analysis` when the comment is actually trying
to argue — it explains *why*, not just *what*. → first example `reaction`; second `hot_take`
(flat contestable assertion) or `reaction` if read as pure venting.

**Decision-rule summary (apply in order):**
1. Is there specific, verifiable evidence that does real argumentative work — i.e. the comment
   explains *why*, not just cites a number? → `analysis`
2. Else, is there a clear contestable claim asserted as fact? → `hot_take`
3. Else (emotion, hype, joke, bare reaction) → `reaction`
4. **Form-over-content tie-breaker:** if delivered as a reaction (rhetorical question, dunk,
   emoji-driven, no attempt to convince), a name-dropped stat is decorative — do **not** let it
   promote the comment to `analysis`. `analysis` requires reasoning doing work, not data present.

---

## 4. Data collection plan

- **Source:** Public top-level comments and replies on 3–5 videos from the chosen channel.
- **Method:** Manual copy-paste into `data/takemeter_dataset.csv`. ~200 examples total.
  Manual collection keeps me close to the data and is fast enough (~1–2 hrs).
- **Target distribution:** ~33% per label; hard floor of **20% per label**, hard ceiling
  of **70%** for any single label (assignment requirement).
- **If a label is underrepresented after 200:** go find more videos/threads likely to
  produce that label (e.g. seek tactical-breakdown threads for `analysis`, highlight/hype
  videos for `reaction`) and collect targeted additional examples until each label ≥ 20%.

> **What actually happened (logged during collection):** The first batch (133 comments) came
> from a post-match *hype* video after a 4-0 England win. Result: `reaction` 72%,
> `hot_take` 20%, `analysis` 8% — badly skewed, `reaction` over the 70% ceiling and
> `analysis` far under the 20% floor. This is a *sourcing* artifact, not a labeling error:
> post-win hype threads are structurally dominated by emotional reactions, and
> mechanism-based `analysis` comments are rare there. **Remedy (chosen):** targeted
> collection — pull `analysis` from tactical-breakdown / film-room / player-rating-review
> videos and `hot_take` from debate / "is X overrated" / ranking / controversy videos, then
> trim surplus `reaction` rows. Target ~70 per class (~210 total), each class 25–40%.
- **Exclusions:** no comments behind auth, no bot/spam-link comments, no comments < ~3 words
  that carry no signal (or bucket clearly empty ones as `reaction`).

---

## 5. Evaluation metrics

- **Overall accuracy** — headline number, and the basis for the baseline-vs-fine-tuned
  comparison. (Random guess on 3 classes ≈ 33%, so accuracy must clear that meaningfully.)
- **Per-class precision / recall / F1** — accuracy alone hides class-specific failure.
  I specifically expect `analysis` vs `hot_take` to be the hard boundary, so I need the
  per-class F1 to see if one class is collapsing.
- **Confusion matrix** — to see the *direction* of errors (e.g. analysis → hot_take), which
  tells me exactly which boundary the model hasn't learned.
- **Macro-F1** — because I care equally about all three classes despite any imbalance.

Why these and not just accuracy: the interesting failure mode here is confusing the two
"argument-shaped" classes (`analysis`/`hot_take`); a high overall accuracy could still hide
a model that never correctly separates them. Per-class F1 + the confusion matrix surface that.

---

## 6. Definition of success

- **Minimum bar (fine-tuning "worked"):** fine-tuned model beats the zero-shot Groq baseline
  on overall accuracy **and** improves macro-F1.
- **Good enough to be interesting:** every per-class F1 ≥ 0.60, macro-F1 ≥ 0.65.
- **Deployment-useful (aspirational):** every per-class F1 ≥ 0.70, and the `analysis`
  precision is high enough (≥ 0.70) that a "this is a substantive take" flag wouldn't be
  noisy in a real community tool.
- **Honest non-goal:** I do *not* expect >90% accuracy — this is a subjective, fuzzy-boundary
  task. Suspiciously high accuracy would make me check for label leakage or too-easy labels.

---

## AI Tool Plan

**Label stress-testing.** Before annotating, I'll give an LLM (Claude) my three definitions
+ decision rules and ask it to generate 5–10 boundary comments (especially analysis/hot_take
borderline). Any it produces that I *can't* cleanly classify → I tighten the definitions
here before labeling 200. **Status: DONE.** Ran a 10-comment stress-test; 8/10 classified
cleanly. The two strain points were both the same shape — a comment delivered as a
*reaction* (rhetorical question / emoji dunk) that name-drops a stat or claim. Outcome: added
**Edge Case D + the form-over-content tie-breaker** (rule 4) to §3 so a decorative stat can't
promote a reaction to `analysis`. The boundary that held best was decorative-stat hot_takes
(Edge Case A) — the existing rule already covered those.

**Annotation assistance.** Decision: `[ ] yes / [ ] no`. If yes, I'll paste batches of
unlabeled comments + my definitions to an LLM for a *pre-label*, then **review and correct
every single one** myself. I'll track pre-labeled rows with a `prelabeled` note in the CSV
`notes` column so I can disclose it in the README AI-usage section. Skimming is not review.

**Failure analysis.** After fine-tuning, I'll paste the list of misclassified test examples
to an LLM and ask it to surface systematic patterns (label pair confused, post length,
sarcasm, low-info posts). I will then **re-read the examples myself to verify** each claimed
pattern before putting it in the report, and note anything I had to correct or discard.

---

## Stretch features (update before starting any)

- `[ ]` Inter-annotator reliability (≥1 person labels 30+, report Cohen's kappa)
- `[ ]` Confidence calibration
- `[ ]` Error pattern analysis (systematic, not just per-example)
- `[ ]` Deployed interface
