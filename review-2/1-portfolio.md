# Review 2 (Build) · 1. Portfolio + career research

**Hosted portfolio:** https://acw900.github.io/Portfolio/ · **Code:** https://github.com/ACW900/Portfolio
**Stage:** Build, Dec 1, 2026. Status labels: `observed hosted` · `planned`.

## What to look at

| Part | Where on the site | Status |
|---|---|---|
| Introduction | Top of the page: "I build apps people use, and ship them with automated pipelines." | observed hosted |
| Target role | Box under the intro: AI automation / DevOps intern | observed hosted |
| Navigation | Header: Projects · About · Contact | observed hosted |
| Project sections | 8 cards, newest first (Save Point → Raspberry Pi, including the group placeholder), each with "For" / "Ships via", bullets, tags and Code / Live links | observed hosted |
| Case studies | Save Point, CI/CD pipeline and GameAtlas are marked **"Case study in progress"**; full write-ups are planned for Release/Improve | planned |
| In-progress work | "In progress" box at the end of Projects (vector search + evaluation for Save Point, remote 3D printing) | observed hosted |
| Group project | "Group Content System" card, labeled **Placeholder**: stage, my contribution so far, link to the team record; full case study at Release | observed hosted |
| Contact | LinkedIn button in the intro and a Contact section (LinkedIn message + GitHub) | observed hosted |

## How one employer posting shaped the design

**Posting:** Leidos, AI/Automation Development Intern (P4 in my Review 1 research, checked Nov 16, 2026).

The posting is an internship, and the people reviewing it are skimming for proof that I can build automation **and** test it. In Review 1 I chose **Layout A (evidence-first)** for that reason. On the built site that became:
- **Project cards first, story second.** A reviewer sees working projects one scroll down, instead of a long About section.
- **A "Ships via" line on every card.** Leidos asks for testing and QA of automation, so each card says how the project is tested and deployed (CI, health checks, rollback), not only what it does.
- **Live demo and Code one click away** on each card, so claims can be checked.

The hero line and the target-role box come from my Review 1 direction ("product-minded engineer who can also ship it").

## Changes since Review 1

- Built the site as plain HTML/CSS on GitHub Pages instead of the CI/CD domain from my plan: free, separate from course infrastructure, and easy to keep after the semester. *(Change from plan.)*
- Added the target-role box, the Save Point live-demo link and "Case study in progress" labels for Review 2 (commit `24ed604`).
- Added a labeled group-project placeholder card and LinkedIn contact links (commit `495ffed`), because the portfolio brief asks for a group case study naming my contribution and a professional contact route.

## Checked (actually done)

- Opened the hosted site on Nov 17 after GitHub Pages went live and confirmed the 7 cards, the links and the styling loaded. `observed hosted`
- Checked the page at desktop and phone width in light and dark mode on a local preview (no sideways scrolling). `observed locally`
- Checked the Review 2 changes on a local preview on Nov 30 (target-role box, 3 status labels, live-demo link). `observed locally`
- Dec 1: confirmed the hosted site shows the target-role box, the group placeholder card and both LinkedIn links. `observed hosted`

## Help received

Claude (an AI assistant) wrote the HTML/CSS from my chosen layout and my verified project list, and suggested the wording. I chose the layout, the projects and the target role, and approved the text.

**Next (Release, Dec 3):** write the Save Point case study (problem → decisions → checks → limits).
