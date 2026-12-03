# Review 3 (Checked Release) · 2. RAG app + technical research

**Hosted app:** https://savepoint.acw33firstliveproj.online/ask · **Repository:** https://github.com/ACW900/IS373_APPSTUDIO
**Stage:** Checked Release, due Dec 3, 2026, 1 p.m. ET.

| Quick links | |
|---|---|
| Sources | [Source manifest](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/app/rag_sources.json) (IDs, Steam IDs, titles, dates, permission note) · [live import record](https://savepoint.acw33firstliveproj.online/sources) |
| Choices, alternatives and reasons | [Case study: "Choices and alternatives" table](https://acw900.github.io/Portfolio/save-point-rag.html#choices) (search, database, chunks, model, hosting) · [Review 1 plan](../README.md#2-individual-rag-app--technical-research) (vector vs. graph vs. keyword research) |
| Earlier evidence | [Review 2 (Build) record](../review-2/2-rag-app.md) |
| Code and checks | [app/rag.py](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/app/rag.py) · [tests/test_rag.py](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/tests/test_rag.py) · [PR #8](https://github.com/ACW900/IS373_APPSTUDIO/pull/8) · [PR #9](https://github.com/ACW900/IS373_APPSTUDIO/pull/9) |

**Where each result came from:** `local` = my computer · `CI` = GitHub Actions · `hosted` = the live app on my droplet.

## Version and setup

| | |
|---|---|
| Running version | Commit `9d9a5d5` (PR #8, merged to `main` Dec 1). PR #9 (Dec 2) only added a test, so the running app code is unchanged. |
| Setup steps | [deploy/README.md](https://github.com/ACW900/IS373_APPSTUDIO/blob/main/deploy/README.md) (clone → `.env` → `docker compose up -d --build` → import) |
| Configuration | SQLite FTS5 (`porter unicode61`, BM25, hero name 5×) · Groq `openai/gpt-oss-20b`, reasoning effort low, max 800 tokens · top 4 chunks · limits 300 chars / 20 per visitor / 300 per site per day |

## Checks Canvas asks for

| Check | How | Result | Where |
|---|---|---|---|
| Data survives a restart | `docker compose restart savepoint`, then `/sources` | ✅ Dec 1 and again Dec 2 (`docker compose restart savepoint`): healthy, S01–S05 still there with the same chunk counts and versions. | hosted |
| Supported question | Q2 "Did Celeste's Shining Wonder get weaker?" | ✅ Dec 1: cited answer (S02-C03, S05-C04); numbers match; missed the cooldown change | hosted |
| Question the sources can't **fully** answer | "Why did Valve nerf Celeste's Shining Wonder?" (passages show *what* changed, not *why*) | ⚠️ Dec 2: found S05-C04 and S02-C03 and listed the changes correctly with citations, and **did not invent a reason**, but **did not say the patch notes don't explain why**. Expected an explicit "the notes don't give a reason". | hosted |
| Unanswerable question | Q5 "When is the next Deadlock patch coming out?" | ✅ Dec 1: no passages, model not called | hosted |
| Citations checked | Open each cited chunk and compare every claim | ✅ Dec 2: every number in Q1, Q2, Q3, Q4 and the partial answer matches the chunk it cites. Problems are **missing** information (Q2 cooldown, Q4 Oct 14 changes), not wrong numbers. | hosted |
| Repeat an import | `docker compose exec savepoint python -m app.rag import` on the server | ✅ `local` Nov 30: `unchanged` ×5 · ✅ `CI`: test_repeat_import_stores_nothing_new · ✅ hosted Dec 2: printed `unchanged` ×5; [/sources](https://savepoint.acw33firstliveproj.online/sources) shows 5 new `unchanged` rows (22:37 UTC), no duplicates | local · CI · hosted |
| Changed content handled | edited copy replaces old chunks | ✅ `CI`: test_changed_source_replaces_old_chunks | CI |
| Permissions: visitor | GET `/admin/rag` → 303 to login · GET `/api/admin` → 401 · POST `/admin/rag/import` and `/api/rag/import` → 404 (no web import route exists) | ✅ Dec 1 | hosted |
| Permissions: member vs admin | member gets 403 on `/admin/rag`; admin sees the log | ✅ `local` Dec 2: new test `test_question_log_member_403_admin_200` (member 403 and sees no questions → promoted admin 200 and sees the log → demoted 403 again), branch `rag-002-member-403` · ✅ `CI`: [PR #9](https://github.com/ACW900/IS373_APPSTUDIO/pull/9) [check passed](https://github.com/ACW900/IS373_APPSTUDIO/actions/runs/46986129331), [main after merge passed](https://github.com/ACW900/IS373_APPSTUDIO/actions/runs/46986162313) · ✅ hosted Dec 2: made my own account admin on the server (deploy/README command); `/admin/rag` showed the log (question, chunk IDs, status, model, time, answer) for today's questions. Before login the same URL redirected to /login. Noticed: the model's answers use Markdown (`**bold**`, tables), which the page shows as plain text: an Improve item. | local · CI · hosted |
| Automated checks | `tests/test_rag.py` + App Studio suite | ✅ [CI on PR #8](https://github.com/ACW900/IS373_APPSTUDIO/actions/runs/46564732316), [CI on main](https://github.com/ACW900/IS373_APPSTUDIO/actions/runs/46564749893) | CI |

## Evaluation: all five questions on the hosted app

| Q | Type | Question | Expected chunks | Returned | Answer correct and cited? |
|---|---|---|---|---|---|
| Q1 | exact term | What changed for Sinclair in the 10-05 patch? | S03-C03 | S03-C03, S02-C02, S01-C04, S01-C02 | ✅ all 9 Sinclair changes, correct, cited S03-C03 (3 extra chunks unused) |
| Q2 | paraphrase | Did Celeste's Shining Wonder get weaker? | S02-C03, S05-C04 | S05-C04, S02-C03 | ✅ all claims supported; 1 change missed |
| Q3 | across patches | How has Baba's Brew changed across patches? | S04-C02, S05-C03 | S05-C03, S04-C02, S04-C03 | ✅ all 6 Brew changes correct and cited; cooldown 25s → 27s → 28s |
| Q4 | time filter | What changed for Deadman Danny since early October? | S04-C04, S05-C05 | S05-C05, S04-C04 | ❌ listed only the 4 Nov 4 nerfs (correct, cited) and **left out all 14 Oct 14 changes** in S04-C04, treating Oct 14 as the starting point. Retrieval was right; the model misread the time range. |
| Q5 | unanswerable | When is the next Deadlock patch coming out? | none | none | ✅ abstained, model not called |

**What this shows (Dec 2):** retrieval found the expected chunks for all 5 questions. Generation is where the errors are: Q4 dropped a whole patch, and the "why" question didn't admit the notes have no reasons. All results came from the hosted app (Groq `openai/gpt-oss-20b`, top 4 chunks). **Fix to try at Improve:** tell the model to include every passage dated on or after a "since" date, and to say plainly when the passages don't answer "why"; then rerun Q4 and the "why" question.

## Change from plan

**Vector search moved from Release (Dec 3) to Improve (Dec 10).** Review 3 is about checking that the hosted app works; I'd rather check the keyword version thoroughly than add a new search method two days before the deadline. At Improve I'll add sqlite-vec with a recorded embedding model and compare it with this keyword baseline on the same five questions.

## Changed / checked / next
- **Changed:** added a test that members get 403 on the question log and admins get 200 ([PR #9](https://github.com/ACW900/IS373_APPSTUDIO/pull/9)); made my account admin on the hosted app; ran the full 5-question evaluation plus a "why" question on the hosted app; moved vector search to Improve (reason above). No app code changed since Build, so the hosted version is still `9d9a5d5`.
- **Checked:** restart keeps the data (hosted, twice); repeat import stores nothing new (local, CI, hosted); changed content replaces old chunks (CI); visitor, member and admin permissions (hosted, CI); every citation in 5 answers checked line by line against its chunk (hosted); CI green on PR #8, PR #9 and `main`.
- **Next (Improve, Dec 10):** fix the two answer problems (Q4 time range, "why" questions) and rerun them; show Markdown in answers properly; add vector search and compare it with this keyword baseline on Q1–Q5; a peer tries a supported and a missing-evidence question, I change something they found, and retest.

## Help received
Claude (an AI assistant) wrote the member-403 test, ran the hosted questions and the link and permission checks, compared each answer with its chunks, and drafted this page. I chose to move vectors to Improve, ran the server checks myself (repeat import, restart, making my account admin), logged in for the admin check, opened and merged PR #9, and reviewed the results.
