# Review 4 (Improve) · 2. RAG app + technical research

**Hosted app:** https://savepoint.acw33firstliveproj.online/ask · **Repository:** https://github.com/ACW900/IS373_APPSTUDIO
**Stage:** Improve, due Thu Dec 10, 2026, 11:59 p.m. ET.

| Quick links | |
|---|---|
| Sources | [Source manifest](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/app/rag_sources.json) · [live import record](https://savepoint.acw33firstliveproj.online/sources) |
| Evaluation set | [app/rag_eval.json](https://github.com/ACW900/IS373_APPSTUDIO/blob/rag-005-answer-fixes/app/rag_eval.json) (Q1–Q5 from Review 3, expected chunks written before running) |
| This stage's code | [ACW900/IS373_APPSTUDIO#10](https://github.com/ACW900/IS373_APPSTUDIO/pull/10) (commit `98a329c`) |
| Earlier evidence | [Review 3 record](../review-3/2-rag-app.md) (the problems fixed here) · [Review 2 record](../review-2/2-rag-app.md) |
| Case study | [save-point-rag.html](https://acw900.github.io/Portfolio/save-point-rag.html) |

**Where each result came from:** `local` = my computer · `CI` = GitHub Actions · `hosted` = the live app.

## Changes from my Review 3 evaluation (PR #10)

| Problem found at Review 3 | Change | Checked so far | Hosted retest |
|---|---|---|---|
| Q4 "since early October" left out all 14 Oct 14 changes | Prompt: go through every passage in a date range, including the boundary patch, and group by patch date; passages listed oldest first | ✅ `local` + `CI`: tests that the rule is in the prompt and the context is oldest first | ⬜ rerun Q4 after deploy |
| "Why did Valve nerf…?" didn't say the notes give no reason | Prompt: for "why" questions, start with "The patch notes don't give a reason for this change." and never guess | ✅ `local` + `CI`: prompt test | ⬜ rerun after deploy |
| Answers showed raw Markdown (`**bold**`, tables) | Answers rendered as HTML; text escaped first; citations link to the chunk | ✅ `local` + `CI`: 5 renderer tests incl. HTML injection, `/ask` page test | ⬜ check after deploy |

Model behavior (the first two rows) can only be confirmed on the hosted app, because tests don't call the model.

## Vector search (planned at Review 1, moved to Improve at Review 3)

| | |
|---|---|
| Choice | **Gemini `gemini-embedding-001`** (768 numbers per chunk), vectors in a plain SQLite table, cosine similarity in Python |
| Alternative considered | sqlite-vec extension (the Review 3 plan). Not needed: with about 100 chunks, comparing every vector in Python is instant and adds no extension to install on the server. Local embedding model: heavier container and slower on the droplet. |
| Methods on the Ask page | Keyword (BM25 baseline) · Meaning (vectors) · Both (hybrid, reciprocal rank fusion) |
| Safety | No vectors or Gemini error → falls back to keyword and says so. A vector match below the similarity threshold is not evidence, so unanswerable questions still get "not covered" without calling the model. |
| Checked so far | ✅ `local` + `CI`: 13 tests with a fake embedder (re-embed only changed chunks, remove orphans, rate-limit pacing, ranking, threshold, hybrid, fallbacks, page and API) |
| Comparison on Q1–Q5 | ✅ `local` Dec 5: all 31 chunks embedded (`python -m app.rag embed`), then `python -m app.rag compare` with the cutoff set to 0 to see every raw score. Raw output: [evidence/compare-2026-12-05.jsonl](evidence/compare-2026-12-05.jsonl) |

### Keyword vs vector vs hybrid on Q1–Q5 (`local`, Dec 5)

Vector scores are cosine similarity (1.0 = same meaning). Hybrid uses the 0.66 cutoff chosen below.

| Q | Expected | Keyword | Vector (expected chunks' rank · score) | Hybrid |
|---|---|---|---|---|
| Q1 | S03-C03 | ✅ | ✅ #1 · 0.766 | ✅ |
| Q2 | S02-C03, S05-C04 | ✅ | ✅ #1–2 · 0.761, 0.750 | ✅ |
| Q3 | S04-C02, S05-C03 | ✅ | ✅ #1–2 · 0.742, 0.737 | ✅ |
| Q4 | S04-C04, S05-C05 | ✅ | ✅ #1–2 · 0.679, 0.654 (but see the cutoff) | ✅ |
| Q5 | none | ✅ none | ❌ always returns something; best 0.650 | ✅ none (at 0.66) |

**Choosing the cutoff:** any cutoff that blocks Q5 (above 0.650) also drops Q4's Oct 14 chunk (0.654), which is the chunk Q4 needs. So **no cutoff gets vector-only search to 5/5**. Hybrid gets 5/5 at every cutoff from 0.655 to 0.67, because keyword search still brings the Oct 14 chunk. I set **0.66**, the middle of that range ([app/vectors.py](https://github.com/ACW900/IS373_APPSTUDIO/blob/rag-005-answer-fixes/app/vectors.py)).

**Default method: keyword (unchanged, recommended).** Keyword search already finds every expected chunk on all 5 questions, needs no outside service, and sends nothing to Google. Vector and hybrid stay as options on the Ask page.

**Limits of this result:** 5 questions is a small set, and the cutoff was tuned on the same 5 questions it was checked on. The margin is thin (Q5's best junk match is 0.650 against a 0.66 cutoff). Gemini scores sit in a narrow band (unrelated chunks still score about 0.6–0.7), so a cutoff alone is a weak "no evidence" signal. To show where vectors help, the next step is questions worded unlike the notes (for example "Which heroes got slower?"), with expected chunks written before running.

## Peer test (real classmate, not coached)

**Task given:** "Ask the app this question: ⬜ [one it can answer]. Then ask: ⬜ [one it can't]. Tell me which passage it used and whether you'd trust the answer."

| | First try | Retry after my change |
|---|---|---|
| Peer | ⬜ [name] | ⬜ same person |
| Date | ⬜ | ⬜ |
| Answerable question: passage found / answer | ⬜ | ⬜ |
| Can't-answer question: what it said | ⬜ | ⬜ |
| What confused them or what they didn't trust | ⬜ | ⬜ |

- **Peer issue:** [#2 Peer test: Save Point](https://github.com/ACW900/IS373-individual-record/issues/2) (opened Dec 5; tester: Dylan Hrusko) · findings ⬜
- **What I changed:** ⬜
- **What happened on the retry:** ⬜

## Changed / checked / next
- **Changed:** answer fixes and Markdown rendering; Gemini vector + hybrid search with keyword fallback ([PR #10](https://github.com/ACW900/IS373_APPSTUDIO/pull/10)). ⬜ peer-driven change.
- **Checked:** ✅ `local`: `studio.py check` passes except one Windows-only symlink test that also fails on `main`. ✅ `CI`: both checks (Linux and Windows) passed on PR #10 (Dec 5). ✅ `local`: Q1–Q5 keyword vs vector vs hybrid with real Gemini vectors (above). ⬜ hosted reruns (Q4, "why"). ⬜ peer retry.
- **Next:** final demo (Dec 8 or 10).

## Help received
Claude (an AI assistant) wrote the answer formatter, the prompt changes, the vector search code and its tests, and drafted this record. I chose Gemini for embeddings (from options Claude explained), created the API key and ran the embed and compare commands myself, ⬜ deployed to the server, and ⬜ ran the peer test. Claude picked the cutoff from the saved scores and recommended keeping keyword as the default; ⬜ I confirmed it.
