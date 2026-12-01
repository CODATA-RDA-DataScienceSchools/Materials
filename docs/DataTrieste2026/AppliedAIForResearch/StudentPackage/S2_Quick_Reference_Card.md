---
title: "Research AI Lab — Quick Reference"
subtitle: "Keep this open in a second window"
author: "Applied AI for Research · CODATA–RDA RDS Summer School 2026"
date: "Tuesday 17 November 2026 · Version 1.0"
---

# Commands

| Command | What it does | Lab |
|---|---|---|
| `ralab check` | Shows model, version, service, corpus version, LIVE/REPLAY; tests your key | 0 |
| `ralab ask --prompt A` (or `B`, `C`) | Runs this morning's demonstration prompts with no retrieval | 0, 1 |
| `ralab ask "question"` | Asks the model with no retrieval | 1, 2 |
| `ralab ask --spec file.md` | Runs your own task specification | 1 |
| `ralab ground "question"` | Retrieves passages, then answers with citation markers | 2, 3 |
| `  --k 3` · `--chunk 200` · `--hybrid off` · `--abstain on` | Retrieval and abstention settings (defaults: k 5, chunk 400, hybrid on, abstain off) | 2, 3 |
| `ralab show <run_id> [n]` | Shows a run, its settings and evidence; `n` opens passage n | 2–4 |
| `ralab corpus add <file> --title … --year … --licence … --source …` | Adds a document to *your* corpus with metadata | 2, 5 |
| `ralab corpus list` | Lists the shared corpus and your additions | 2, 5 |
| `ralab items` | Lists the 12 teaching items | 3 |
| `ralab ground --item T03` | Runs a teaching item | 3 |
| `ralab score <run_id>` | Scores a run on the Trust Lens (0–2 each) | 3 |
| `ralab tools --mode fixed/agent --question D4` | Fixed workflow or bounded agent with approval gate | 4 |
| `ralab tools --mode agent "question"` | Agent on your own question | 4 |
| `ralab runs` | Lists your runs | all |
| `ralab export` | Creates your submission bundle (never includes your key) | end |
| `ralab --help` | Help for any command | all |

# The Trust Lens

**C** Correctness · **E** Evidence support · **F** Citation fidelity · **U** Uncertainty · **R** Reproducibility. Score 0–2 each.
Not on the list: fluency, confidence, length.

**Check a citation:** split into claims → open the passage → supported / partly / not supported / contradicted → check the source for anything important.

**Outcomes for questions it should refuse:** Answered · Qualified · Abstained · Corrected premise.

# Where RAG fails (and the test)

| Stage | Failure | Test |
|---|---|---|
| Corpus | Evidence missing, outdated, biased | Coverage audit; unanswerable questions |
| Parse / chunk | Context split; tables garbled | Inspect the chunks |
| Retrieve | Right passage not in top-k; similar but irrelevant | Gold-question recall |
| Generate | Evidence ignored, misread or blended | Claim-level verification |
| Synthesise | Conflicts hidden; scope overgeneralised | Conflict and scope-shift probes |
| Respond | Fails to abstain | Abstention tests |

# Rules

Your key is personal. No personal or confidential data. Synthetic data are labelled. Replay answers are labelled. One command at a time; on "rate limit reached", wait 60 seconds.
