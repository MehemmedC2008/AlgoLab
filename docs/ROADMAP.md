# AlgoLab — Mini Roadmap

Companion to [PRD.md](PRD.md) (v0.7).

**Assumptions:** one person, under 5 hours per week. Claude writes the code and drafts the content; you review, test and decide. Timeframes are estimates and depend mostly on review time.

**Strategy:** ship a **tiny first release** early to get real feedback, then add topics in small releases.

```
Phase 0 ✅ ─► Release 1 "Tiny" (~2.5–3 months) ─► Release 2 ─► Release 3 ─► Release 4 = full MVP ─► Later
```

## Release 1 — "Tiny" (target: ~2.5–3 months)
All features work end to end, with only two topics and five problems.

| Phase | Goal | Key deliverables | Done when | Est. |
|---|---|---|---|---|
| **0. Discovery** ✅ | Agree on what to build | PRD, two HTML prototypes | PRD approved | — |
| **1. Foundation** | The app shell is live on the internet | Public GitHub repo; React + TS + Vite + Tailwind project; GitHub Actions deploy to GitHub Pages; hash-based routing; header with menu (☰ on mobile), search button, theme; branding in one config; saved settings (depth = Formal, language, theme) and versioned progress store | Every menu page opens (even if empty) at the public GitHub Pages URL | ~2 weeks |
| **2. Bubble Sort: Learn + Visualize** | One topic fully readable and watchable | Step generator + tests; step player with controls and keyboard; code view in 5 languages with line sync; Formal/Intuitive switch; Learn content in both depths | Matches the prototype's Learn and Visualize tabs | ~2 weeks |
| **3. Practice engine** | Exercises work | Stage writing, tables, checker, feedback; hints; shared coding panel with JS runner and Python (Pyodide); "implement it" exercise; CAD-style drawing editor (React Flow) | Bubble Sort exercises and the BST drawing exercise work, in JS and Python | ~3–4 weeks |
| **4. BST, Code Exercises, Home, Progress** | All four menu areas are real | BST Learn + Visualize (insert, search, delete, traversals) + exercises; problem list, filters and problem page; the 5 prototype problems; search; Progress page with export/import/reset; homepage with animations | A new visitor can go Home → topic → problem → Progress without dead ends | ~3 weeks |
| **5. Polish & launch R1** | Ready for first real users | Accessibility basics (keyboard, contrast, reduced motion), mobile check, user testing with 3–5 people, fixes | Testers understand the app and finish an exercise without help | ~1–2 weeks |

Topics not in Release 1 stay visible in the catalog as **"Coming soon"**.

## Release 2 — Sorting & Searching (~1.5–2 months)
Selection, Insertion, Merge, Quick Sort; Linear and Binary Search (they reuse the bar visualizer). About 6 new problems.

## Release 3 — Linear Data Structures (~1.5–2 months)
Array, Stack, Queue, Singly Linked List, with box/arrow visualizers and operation buttons. About 6–8 new problems.

## Release 4 — Graphs → full MVP (~1.5–2 months)
BFS and DFS, with the graph visualizer and graph components in the drawing editor. About 6–8 new problems. After this release all 14 MVP topics and ~30 problems are live.

## Later
Answering in Pseudocode, Java and C++; accounts and cloud sync; more topics (heaps, hashing, Dijkstra, DP, …); algorithm comparison; final name and logo.

## Working rhythm (under 5 h/week)
- **One small, reviewable step per session.** Each step ends with something you can open and try, plus a short explanation of what was built and why (helpful while learning React).
- **Questions before code.** Any open decision is asked about before it is implemented.
- **Content:** Claude drafts explanations, code, tests and hints; you review. Automatic checks confirm every solution passes its tests.

## Main risks
- **Phase 3 is the largest** (drawing editor + Python in the browser). If time runs short, Release 1 can ship with JavaScript only and add Python right after.
- **Review time is the real bottleneck.** Short, focused reviews per step keep things moving.
- **OneDrive folder:** the project stays in OneDrive for now. If syncing causes slow installs or locked files, move it to a folder outside OneDrive.
