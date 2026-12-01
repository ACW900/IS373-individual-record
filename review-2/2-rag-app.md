# Review 2 (Build) · 2. RAG app + technical research

**Hosted app:** https://savepoint.acw33firstliveproj.online/ask
**Repository:** https://github.com/ACW900/IS373_APPSTUDIO · branch `rag-001-build` (commit `9d9a5d5`) · App Studio submission kept as tag `app-studio-submission`
**Stage:** Build, Dec 1, 2026. Status labels: `observed locally` · `observed hosted` · `planned`.

## The path, step by step

| Step | What happens | Where to see it | Status |
|---|---|---|---|
| Import | `python -m app.rag import` fetches the 5 official patch notes (S01–S05) from Steam's news API, stores the original text and a content version | [Import record](https://savepoint.acw33firstliveproj.online/sources) | observed locally · hosted: [fill after deploy] |
| Prepare + chunk | Steam's `[p]…[/p]` markup → one change per line → **one chunk per hero (or item) per patch**, IDs like `S05-C04` | [S05 stored chunks](https://savepoint.acw33firstliveproj.online/sources/S05) | observed locally |
| Index | SQLite FTS5 (porter tokenizer), hero name weighted 5× in BM25 | `app/rag.py` → `retrieve()` | observed locally |
| Retrieve | Top 4 chunks for the question, shown with chunk ID, source, date and score | `/ask` → "Passages search found" | observed locally |
| Generate | Groq `openai/gpt-oss-20b`, called on the server; it sees **only** the retrieved chunks and must cite chunk IDs or say "The imported patch notes don't cover that." | `/ask` → "Answer" | **hosted: [fill after deploy]** |
| Cite | Each passage links to `/sources/<id>#<chunk>` and to the original Steam page | `/sources/S05#S05-C04` | observed locally |

## One real question (Q2 from my plan)

**Question:** "Did Celeste's Shining Wonder get weaker?"
**Expected (Review 1):** S02 Celeste chunk + S05-C04.

| | Result |
|---|---|
| Source imported | S05 · Deadlock - Minor Update - 11-04-2026 · https://store.steampowered.com/news/app/1422450/view/1848664643339845 |
| Stored piece | `S05-C04` (Celeste, 8 lines), e.g. "Shining Wonder - Cooldown increased from 160s to 170s" |
| Passages found (actual, local, Nov 30) | `S05-C04` Celeste (BM25 −12.59), `S02-C03` Celeste (−11.58). Nothing else. |
| Answer the model generated | [fill after the live check: paste the hosted answer] |
| Claim check | [fill after the live check: which cited lines support the answer] |

**Difference from my plan:** I expected the S02 Celeste chunk to be `S02-C02`. The real chunker gives `S02-C03`, because each item in S02 (Radiant Regeneration, Restorative Locket) got its own chunk first. The right passage was still found.

## All five planned questions (retrieval only, actual, local, Nov 30)

| Q | Question | Expected (plan) | Actually returned (top first) | Match? |
|---|---|---|---|---|
| Q1 | What changed for Sinclair in the 10-05 patch? | S03-C03 | S03-C03, S02-C02, S01-C04, S01-C02 | ✅ first hit (3 weak extras) |
| Q2 | Did Celeste's Shining Wonder get weaker? | S02 Celeste, S05-C04 | S05-C04, S02-C03 | ✅ |
| Q3 | How has Baba's Brew changed across patches? | S04-C02, S05-C03 | S05-C03, S04-C02, S04-C03 | ✅ (1 extra) |
| Q4 | What changed for Deadman Danny since early October? | S04-C04, S05-C05 | S05-C05, S04-C04 | ✅ |
| Q5 | When is the next patch coming out? (unanswerable) | none | none, so the model is not called | ✅ |

Generation for Q1–Q5 on the hosted app: **planned for the live check** (needs the Groq key on the server).

## Checks that actually ran

- **Automated tests:** `tests/test_rag.py`, 13 checks, all passing locally on Nov 30 (117 passed in the full suite; the 1 failure is an existing Windows-only symlink test from App Studio). Covers: one chunk per hero in order; **repeat import stores nothing new** ("unchanged"); **edited source replaces old chunks**; **empty source rejected, nothing stored**; retrieval finds the expected chunk and returns nothing for an unknown question; the model only sees retrieved passages; **no evidence → model not called**; model failure still shows passages; ask page end-to-end; CSRF and the 300-character limit; the 20-per-day visitor limit; admin-only question log; importing from a mocked Steam feed. Test fixtures are made-up text, so no Valve text is in the repo.
- **Repeat import on real data:** second import printed `unchanged` for all 5 sources. `observed locally`
- **Hosted checks:** HTTPS visitor test, supported + unsupported question, cited link opens, restart keeps the sources. [fill after deploy] `planned`
- **CI:** GitHub Actions runs on the pull request. [link after the PR is opened]

## Labels: what's unfinished or not what the plan said

- **Retrieval is the keyword baseline (FTS5), not vectors yet.** My plan chose vector search (sqlite-vec). Vectors are planned for Release (Dec 3) so I can compare them with this baseline on the same 5 questions.
- **Nothing is mocked in the app.** Tests use a stand-in for the model; the live app calls Groq. If the key is missing or Groq is down, the page says "model unavailable" and still shows the passages.
- **Permission:** official Valve patch notes, shown as short passages with links back to Steam; the permission question to the instructor is still open.
- **Limits:** 300-character questions, 20 per visitor per day, 300 per site per day; import is a server command, not a public route; the API key only lives in the server's `.env`.

## Help received

Claude (an AI assistant) wrote the import/search/answer code, tests, Docker files and deploy steps from my Review 1 plan, and I reviewed and ran them. I made the choices (Deadlock, keyword baseline first, Groq gpt-oss-20b, hosting on my droplet), created the Groq key, and ran the deployment on my server.
