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
| Comparison on Q1–Q5 | ⬜ needs the Gemini key: `python -m app.rag embed`, then `python -m app.rag compare` |

### Keyword vs vector vs hybrid on Q1–Q5

| Q | Expected | Keyword (Review 3) | Vector | Hybrid |
|---|---|---|---|---|
| Q1 | S03-C03 | ✅ found | ⬜ | ⬜ |
| Q2 | S02-C03, S05-C04 | ✅ found | ⬜ | ⬜ |
| Q3 | S04-C02, S05-C03 | ✅ found | ⬜ | ⬜ |
| Q4 | S04-C04, S05-C05 | ✅ found | ⬜ | ⬜ |
| Q5 | none | ✅ none | ⬜ | ⬜ |

**Threshold:** ⬜ (provisional 0.60; set from the scores above) · **Default method chosen:** ⬜ and why.

## Peer test (real classmate, not coached)

**Task given:** "Ask the app this question: ⬜ [one it can answer]. Then ask: ⬜ [one it can't]. Tell me which passage it used and whether you'd trust the answer."

| | First try | Retry after my change |
|---|---|---|
| Peer | ⬜ [name] | ⬜ same person |
| Date | ⬜ | ⬜ |
| Answerable question: passage found / answer | ⬜ | ⬜ |
| Can't-answer question: what it said | ⬜ | ⬜ |
| What confused them or what they didn't trust | ⬜ | ⬜ |

- **Peer issue:** ⬜ [link]
- **What I changed:** ⬜
- **What happened on the retry:** ⬜

## Changed / checked / next
- **Changed:** answer fixes and Markdown rendering; Gemini vector + hybrid search with keyword fallback ([PR #10](https://github.com/ACW900/IS373_APPSTUDIO/pull/10)). ⬜ peer-driven change.
- **Checked:** ✅ `local`: `studio.py check` passes except one Windows-only symlink test that also fails on `main`. ✅ `CI`: Linux check passed on PR #10 (Dec 5). ⬜ Windows CI. ⬜ hosted reruns (Q4, "why"). ⬜ Q1–Q5 comparison. ⬜ peer retry.
- **Next:** final demo (Dec 8 or 10).

## Help received
Claude (an AI assistant) wrote the answer formatter, the prompt changes, the vector search code and its tests, and drafted this record. I chose Gemini for embeddings (from options Claude explained), ⬜ created the API key and deployed to the server myself, and ⬜ ran the peer test.
