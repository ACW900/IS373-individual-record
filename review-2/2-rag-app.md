# Review 2 (Build) · 2. RAG app + technical research

**Hosted app:** https://savepoint.acw33firstliveproj.online/ask
**Repository:** https://github.com/ACW900/IS373_APPSTUDIO · [PR #8](https://github.com/ACW900/IS373_APPSTUDIO/pull/8) (branch `rag-001-build`, commit `9d9a5d5`, merged Dec 1) · App Studio submission kept as tag `app-studio-submission`
**Stage:** Build, Dec 1, 2026. Status labels: `observed locally` · `observed hosted` · `planned`.

| Quick links | |
|---|---|
| Source manifest (IDs, Steam IDs, titles, dates, permission note) | [app/rag_sources.json](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/app/rag_sources.json) |
| Import record (live) | https://savepoint.acw33firstliveproj.online/sources |
| One stored chunk (live) | https://savepoint.acw33firstliveproj.online/sources/S05#S05-C04 |
| Code: import, chunking, search, answer | [app/rag.py](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/app/rag.py) · pages: [app/features/rag.py](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/app/features/rag.py) |
| Checks | [tests/test_rag.py](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/tests/test_rag.py) · [CI on PR #8](https://github.com/ACW900/IS373_APPSTUDIO/actions/runs/46564732316) |
| Repeatable setup | [deploy/README.md](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/deploy/README.md) · [Dockerfile](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/Dockerfile) · [deploy/compose.yaml](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/deploy/compose.yaml) |

## The path, step by step

| Step | What happens | Where to see it | Status |
|---|---|---|---|
| Import | `python -m app.rag import` fetches the 5 official patch notes (S01–S05) from Steam's news API, stores the original text and a content version | [Import record](https://savepoint.acw33firstliveproj.online/sources) | observed hosted (5 × `added`, Dec 1 03:04 UTC) |
| Prepare + chunk | Steam's `[p]…[/p]` markup → one change per line → **one chunk per hero (or item) per patch**, IDs like `S05-C04` | [S05 stored chunks](https://savepoint.acw33firstliveproj.online/sources/S05) | observed hosted |
| Index | SQLite FTS5 (porter tokenizer), hero name weighted 5× in BM25 | `app/rag.py` → `retrieve()` | observed locally |
| Retrieve | Top 4 chunks for the question, shown with chunk ID, source, date and score | `/ask` → "Passages search found" | observed hosted |
| Generate | Groq `openai/gpt-oss-20b`, called on the server; it sees **only** the retrieved chunks and must cite chunk IDs or say "The imported patch notes don't cover that." | `/ask` → "Answer" | observed hosted |
| Cite | Each passage links to `/sources/<id>#<chunk>` and to the original Steam page | [`/sources/S05#S05-C04`](https://savepoint.acw33firstliveproj.online/sources/S05#S05-C04) | observed hosted |

## One real question (Q2 from my plan)

**Question:** "Did Celeste's Shining Wonder get weaker?"
**Expected (Review 1):** S02 Celeste chunk + S05-C04.

| | Result |
|---|---|
| Source imported | S05 · Deadlock - Minor Update - 11-04-2026 · https://store.steampowered.com/news/app/1422450/view/1848664643339845 |
| Stored piece | `S05-C04` (Celeste, 8 lines), e.g. "Shining Wonder - Cooldown increased from 160s to 170s" |
| Passages found (actual, hosted, Dec 1) | `S05-C04` Celeste (BM25 −12.59), `S02-C03` Celeste (−11.58). Nothing else. Same as the local run. |
| Answer the model generated (Groq `openai/gpt-oss-20b`, hosted, Dec 1) | "Yes. Several updates reduced the power of Celeste's Shining Wonder." In the 08-22-2026 patch: damage 165 → 140, spirit scaling 0.9 → 0.6, bounce range 17.5 m → 16.5 m, plus a T2 spirit-scaling bonus "but overall the ability became weaker" **(S02-C03)**. In the 11-04-2026 patch: slow −32% → −28%, T1 slow −16% → −14%, T2 bonus damage +90 → +80, bounce range 15.5 m → 15 m **(S05-C04)**. |
| Claim check (by me, against the stored chunks) | Every number in the answer matches a line in the chunk it cites. **Missed:** the S05 cooldown increase (160s → 170s), which also supports "weaker". **Judgment, not a fact:** "overall the ability became weaker" for S02 weighs a damage cut against a T2 buff; the patch notes don't say that. |

**Difference from my plan:** I expected the S02 Celeste chunk to be `S02-C02`. The real chunker gives `S02-C03`, because each item in S02 (Radiant Regeneration, Restorative Locket) got its own chunk first. The right passage was still found.

## All five planned questions (retrieval only, actual, local, Nov 30)

| Q | Question | Expected (plan) | Actually returned (top first) | Match? |
|---|---|---|---|---|
| Q1 | What changed for Sinclair in the 10-05 patch? | S03-C03 | S03-C03, S02-C02, S01-C04, S01-C02 | ✅ first hit (3 weak extras) |
| Q2 | Did Celeste's Shining Wonder get weaker? | S02 Celeste, S05-C04 | S05-C04, S02-C03 | ✅ |
| Q3 | How has Baba's Brew changed across patches? | S04-C02, S05-C03 | S05-C03, S04-C02, S04-C03 | ✅ (1 extra) |
| Q4 | What changed for Deadman Danny since early October? | S04-C04, S05-C05 | S05-C05, S04-C04 | ✅ |
| Q5 | When is the next patch coming out? (unanswerable) | none | none, so the model is not called | ✅ |

On the hosted app (Dec 1): **Q2** answered with citations (above). **Q5** returned no passages, so the app said "The imported patch notes don't cover that." and **did not call the model** (status `no evidence (model not called)`). Generation for Q1, Q3 and Q4 is planned for the Release evaluation.

## Checks that actually ran

- **Automated tests:** `tests/test_rag.py`, 13 checks, all passing locally on Nov 30 (117 passed in the full suite; the 1 failure is an existing Windows-only symlink test from App Studio). Covers: one chunk per hero in order; **repeat import stores nothing new** ("unchanged"); **edited source replaces old chunks**; **empty source rejected, nothing stored**; retrieval finds the expected chunk and returns nothing for an unknown question; the model only sees retrieved passages; **no evidence → model not called**; model failure still shows passages; ask page end-to-end; CSRF and the 300-character limit; the 20-per-day visitor limit; admin-only question log; importing from a mocked Steam feed. Test fixtures are made-up text, so no Valve text is in the repo.
- **Repeat import on real data:** second import printed `unchanged` for all 5 sources. `observed locally`
- **Hosted checks (Dec 1):** opened https://savepoint.acw33firstliveproj.online as a visitor over HTTPS; `/health` returned `{"status":"ok","mode":"production"}`; supported question (Q2) answered with citations; unsupported question (Q5) abstained without calling the model; citation link `/sources/S05#S05-C04` opened the right chunk and links to the Steam original. `observed hosted`
- **Restart check (Dec 1):** ran `docker compose restart savepoint` on the server; afterwards `/health` was ok and `/api/rag/sources` still listed S01–S05 with the same chunk counts and versions (the database is in the `savepoint_data` volume). `observed hosted`
- **CI:** [PR #8 check passed](https://github.com/ACW900/IS373_APPSTUDIO/actions/runs/46564732316) and [main after merge passed](https://github.com/ACW900/IS373_APPSTUDIO/actions/runs/46564749893) (Linux + Windows, includes the App Studio browser tests). `observed in CI`

## Labels: what's unfinished or not what the plan said

- **Retrieval is the keyword baseline (FTS5), not vectors yet.** My plan chose vector search (sqlite-vec). Vectors are planned for Release (Dec 3) so I can compare them with this baseline on the same 5 questions.
- **Nothing is mocked in the app.** Tests use a stand-in for the model; the live app calls Groq. If the key is missing or Groq is down, the page says "model unavailable" and still shows the passages.
- **Permission:** official Valve patch notes, shown as short passages with links back to Steam; the permission question to the instructor is still open.
- **Limits:** 300-character questions, 20 per visitor per day, 300 per site per day; import is a server command, not a public route; the API key only lives in the server's `.env`.

## Hosted operation and limits

| | |
|---|---|
| Running revision | Commit `9d9a5d5` (branch `rag-001-build`, same code merged to `main` in PR #8), cloned to `~/apps/savepoint` on my DigitalOcean droplet |
| How it runs | Docker container `savepoint` (Python 3.12, FastAPI/uvicorn, non-root user) on the shared `web` network; Caddy serves it over HTTPS. No port is open to the internet directly. |
| Data | SQLite database in the `savepoint_data` Docker volume (survives restarts, checked Dec 1) |
| Database | SQLite FTS5, `porter unicode61` tokenizer, BM25 with the hero name weighted 5× |
| Model | Groq `openai/gpt-oss-20b`, `reasoning_effort: low`, max 800 output tokens; key only in the server's `deploy/.env` |
| Usage limits | 300 characters per question; 20 questions per visitor per day; 300 per site per day; container memory capped at 512 MB |
| Cost | Groq free tier (1,000 requests/day). At paid rates this would be about $0.10 per 1,000 questions (course cost handout, a calculation, not measured). Measured token use is planned for Release. |
| Admin actions | Import is a server command (`python -m app.rag import`), not a web route; the question log `/admin/rag` is admin-only |

## Changed / checked / next

- **Changed:** built the import → keyword search → Groq answer path in Save Point, with citation pages and limits; hosted it at savepoint.acw33firstliveproj.online. Retrieval is the keyword baseline instead of my planned vectors (time), labeled above.
- **Checked:** 13 automated checks (CI passed on PR #8 and `main`); real-data repeat import (`unchanged` ×5); Q1–Q5 retrieval against my expected chunks; hosted Q2 answer with a claim check, hosted Q5 abstain, citation link, restart persistence.
- **Next (Release, Dec 3):** add sqlite-vec vector search with a recorded embedding model and compare it to this baseline on Q1–Q5; run generation for all 5 questions and record citation support; log token use per question; get the permission answer.

## Help received

Claude (an AI assistant) wrote the import/search/answer code, tests, Docker files and deploy steps from my Review 1 plan, and I reviewed and ran them. I made the choices (Deadlock, keyword baseline first, Groq gpt-oss-20b, hosting on my droplet), created the Groq key, and ran the deployment on my server.
