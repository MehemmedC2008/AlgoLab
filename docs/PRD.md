# PRD: AlgoLab — Interactive Algorithms & Data Structures Learning App

| | |
|---|---|
| **Status** | Draft v0.7 |
| **Date** | 2026-12-02 |
| **Owner** | TBD |
| **Prototype** | [prototype/index.html](../prototype/index.html) (single offline HTML file) |
| **Roadmap** | [ROADMAP.md](ROADMAP.md) |

### Changelog
- **v0.7** — Production setup decided: solo developer (under 5 h/week), **tiny first release** (Bubble Sort + BST + 5 problems), public GitHub repo, GitHub Pages hosting with hash-based URLs, simple code for a React newcomer, content drafted by Claude and reviewed by the owner. Added §6.4 Release plan.
- **v0.6** — Synced with the second HTML prototype. Added a **homepage** (hero + zig-zag sections with live animations), a **top-left menu** (Home, Topics, Code Exercises, Progress), a **top-right search** (orange magnifying-glass button that expands), a separate **Code Exercises** section with LeetCode-style problems, and a **Progress** page (replaces the "Reset progress" button). The **Formal / Intuitive** switch moved to the topic page only and defaults to **Formal**. Name **and logo** are placeholders that may change. Requirements renumbered.
- **v0.5** — Pseudocode treated like Java/C++ (shown, not answerable yet). Progressive hints for all exercises. Name: AlgoLab.
- **v0.4** — Runnable pseudocode (reverted in v0.5).
- **v0.3** — JS + Python runnable; Java/C++ later. CAD-style drawing editor. English only. Intuitive and Formal depths.
- **v0.2** — Written and coding exercises. Code in 5 languages. No accounts in the prototype.
- **v0.1** — Initial draft.

---

## 1. Overview

AlgoLab is a web app for learning algorithms and data structures (DSA). The idea for the prototype: **go to the website and learn it** — no install, no sign-up.

The app has four main areas, reachable from the menu:

| Area | Purpose |
|---|---|
| **Home** | Explains in a few short lines what AlgoLab is and why it helps, with live DSA animations. |
| **Topics** | The learning path. Each topic has **Learn**, **Visualize** and **Practice** tabs. |
| **Code Exercises** | A LeetCode-style problem bank: interview-style coding problems, tagged by topic and difficulty. |
| **Progress** | What the learner has done so far, plus export/import and reset. |

Inside a topic:
1. **Learn** — concept, complexity, and code in Pseudocode, Python, Java, C++ and JavaScript. The learner picks the explanation depth: **Formal** (default; invariants, proofs, derivations) or **Intuitive** (plain language, analogies).
2. **Visualize** — the algorithm animated step by step, with an explanation and the matching code line highlighted at every step.
3. **Practice** — **written exercises** (write stages, fill tables, draw trees/graphs) and an **"implement the algorithm" coding exercise**, all auto-checked, with progressive hints.

The learning flow: **see it → understand it → trace it by hand → code it.**

## 2. Problem

- Textbook and lecture explanations of DSA are static; learners struggle to mentally simulate how state changes over time.
- Existing visualizers often show animations without explaining *why* each step happens.
- Practice platforms (LeetCode, etc.) focus on coding interviews and assume the learner already understands the fundamentals.
- Exams and courses often require tracing algorithms by hand (writing sort passes, drawing trees), which coding platforms don't practice.
- When learners get stuck, they usually jump straight to the full solution and learn little; there is rarely a middle step.
- There is a gap for one beginner-friendly place that covers learning the concept **and** applying it in interview-style problems.

## 3. Goals & Non-Goals

### Goals
- Make the purpose of the app clear within seconds of landing on the homepage.
- Provide clear, controllable visualizations for core algorithms and data structures.
- Pair every visualization step with an explanation, in a depth the learner chooses.
- Show implementations in Pseudocode, Python, Java, C++ and JavaScript.
- Offer written (hand-tracing) and coding exercises per topic, plus a separate bank of interview-style problems.
- Help stuck learners with progressive hints instead of only showing the answer.
- Let learners see their progress in one place.
- Open the website and start learning: no account, no install.
- Make topics, problems, languages and branding (name, logo) easy to add or change.

### Non-Goals (for the prototype)
- User accounts, login, and cross-device progress sync (see §11).
- Answering coding exercises in Pseudocode, Java or C++. These are shown in the code view and as reference solutions, but answers in them come later (see §11).
- Any backend server. The prototype is a fully static site.
- Languages other than English for content and UI.
- Free-hand sketching (the drawing canvas uses structured nodes and edges only).
- Contests, rankings, discussion boards or user-submitted problems.
- Native mobile apps (responsive web is enough).
- Monetization.

## 4. Target Users

| Persona | Description | Needs |
|---|---|---|
| **Student** | CS undergrad taking a DSA course | Intuition and formal rigor for lecture material, hand-tracing practice for exams |
| **Self-taught developer** | Learning fundamentals without formal CS background | Beginner-friendly explanations, gradual difficulty, code in a language they know |
| **Interview refresher** | Working developer brushing up | Quick review, LeetCode-style practice, complexity recap |
| **Instructor** (secondary) | Teacher demonstrating concepts | Clean visualizations to show in class |

## 5. User Stories

**First visit & navigation**
- As a first-time visitor, I want the homepage to show me in a few seconds what AlgoLab does and how it helps, without reading long text.
- As a visitor, I want to see the app in action (animations) before I click anything.
- As a learner, I want a menu at the top left to move between Home, Topics, Code Exercises and Progress.
- As a learner, I want an always-visible search button at the top right to find any topic or problem quickly.

**Learning a topic**
- As a learner, I want to pick a topic from a catalog grouped by category.
- As a learner, I want to play, pause, step forward and back through an algorithm, control the speed, and use my own input.
- As a learner, I want each step explained, with the matching code line highlighted, in the language I choose.
- As a CS student, I want the formal version by default: invariants, correctness proofs and complexity derivations.
- As a beginner, I want to switch to intuitive explanations with analogies, right on the topic page.

**Topic practice**
- As a student, I want to write out each pass of a sorting algorithm, fill in tables, and draw trees/graphs by dragging nodes from a component panel, and have them checked.
- As a learner, when I make a mistake, I want to see which step went wrong and why.
- As a learner, I want to implement the topic's algorithm in code and run it against tests.

**Code exercises**
- As an interview refresher, I want a list of LeetCode-style problems I can filter by difficulty, topic and status.
- As a learner, I want a problem page with the description on one side and a code editor on the other, with Run and Submit.
- As a learner, I want a link from a problem to the topic that teaches the idea behind it, and from a topic to related problems.

**Hints & solutions**
- As a stuck learner, I want hints that go from a subtle nudge to almost the answer, shown only when I ask.
- As a learner, I want to see the reference solution, in all five languages, after I have tried.

**Progress**
- As a learner, I want one page that shows what I have completed, how many hints I used, and lets me export, import or reset my progress.

## 6. Scope

### 6.1 MVP Topic List
| Category | Topics |
|---|---|
| Sorting | Bubble, Selection, Insertion, Merge, Quick |
| Searching | Linear, Binary |
| Linear Data Structures | Array, Stack, Queue, Singly Linked List |
| Trees | Binary Search Tree (insert/search/delete, traversals) |
| Graphs | BFS, DFS |

### 6.2 MVP Code Exercises
- Target: **at least 2 problems per MVP topic (~30 problems)**, mostly Easy and Medium, a few Hard.
- Prototype includes 5: Two Sum, Valid Parentheses, Binary Search, Sort Colors, Number of Islands.

### 6.3 Supported Languages
| Language | Code view | Reference solutions | Learner can answer in it |
|---|---|---|---|
| Pseudocode | ✅ | ✅ | Future extra |
| Python | ✅ | ✅ | ✅ |
| JavaScript | ✅ | ✅ | ✅ |
| Java | ✅ | ✅ | Future extra |
| C++ | ✅ | ✅ | Future extra |

Content and UI are English only for now; all text lives in content files, not in components, so translation is possible later.

### 6.4 Release plan
The MVP ships in four small releases (details and estimates in [ROADMAP.md](ROADMAP.md)):

| Release | Topics | Code exercises |
|---|---|---|
| **R1 "Tiny"** | Bubble Sort, Binary Search Tree (both complete: Learn, Visualize, Practice) | The 5 prototype problems |
| **R2** | + Selection, Insertion, Merge, Quick Sort; Linear, Binary Search | ~+6 |
| **R3** | + Array, Stack, Queue, Singly Linked List | ~+6–8 |
| **R4 = full MVP** | + BFS, DFS | ~+6–8 (total ~30) |

R1 includes every feature (homepage, menu, search, topics, Code Exercises, Progress, hints, JS + Python). Topics not yet released appear in the catalog as "Coming soon".

### 6.5 Post-MVP Candidates
- Topics: Heap / Priority Queue, Hash Table, AVL / Red-Black Trees, Dijkstra, Bellman-Ford, A*, MST (Prim, Kruskal), Topological Sort, Dynamic Programming, Union-Find, Tries.
- Side-by-side algorithm comparison.
- Answering in Pseudocode, Java and C++ (§11.1).
- Accounts and cloud sync (§11.2).

## 7. Functional Requirements

### 7.1 Layout, navigation & branding
- **FR-1** **Header** (sticky, on every page): logo/name at the top left, then the **menu**; **search** and theme toggle at the top right.
- **FR-2** **Menu** items: Home, Topics, Code Exercises, Progress. The current section is highlighted. On small screens the links fold into a ☰ button.
- **FR-3** **Branding is replaceable.** The app name and logo are placeholders and may change. Both are defined in one place (a config value for the name, one logo asset/component) and never hard-coded elsewhere.
- **FR-4** Light/dark theme toggle, remembered.
- **FR-5** Shareable URLs for every page, topic tab, exercise and problem (e.g., `#/topic/bubble-sort/visualize?input=5,3,8,1`, `#/code/two-sum`).

### 7.2 Search
- **FR-6** A **round magnifying-glass button** at the top right, in a bright color that stands out in both light and dark themes (orange in the prototype), so it is always easy to find.
- **FR-7** Pressing it **expands** a search field next to it. Pressing it again with an empty field, pressing Esc, or clicking outside collapses it. The `/` key opens it from anywhere.
- **FR-8** Results appear in a dropdown as the user types, grouped into **Topics** and **Code Exercises** (matching names, categories, tags and difficulty). Arrow keys + Enter open a result.

### 7.3 Homepage
- **FR-9** **Hero**: a short headline, one sentence explaining what AlgoLab is, two buttons ("Start learning" → Topics, "Try code exercises" → Code Exercises), a few key numbers (topics, languages, hints), and a live **sorting animation**.
- **FR-10** **Zig-zag sections**: four rows that alternate text and visual sides. Each has a step label, a short title and one or two lines of text, plus a live animation:

  | # | Section | Animation |
  |---|---|---|
  | 1 | See it — watch it run, step by step | BFS spreading through a graph, with the queue shown |
  | 2 | Understand it — know why each step happens | Bars + pseudocode with the current line highlighted + step explanation |
  | 3 | Trace it by hand — practise like it's exam day | A BST being built insertion by insertion, ending in "✓ Checked" |
  | 4 | Code it — then write the real thing | Code with test cases turning green, ending in "Accepted" |
- **FR-11** A closing call-to-action with the same two buttons.
- **FR-12** Text stays short (headline + 1–2 lines per section). Animations loop, run without user input, stop when the user leaves the page, and respect the OS "reduce motion" setting (show a static frame instead).
- **FR-13** The homepage has no connection to the depth setting or topic selection.

### 7.4 Topics catalog
- **FR-14** Topics grouped by category. Each card shows name, short description, difficulty and status (Not started / In progress x/y / Completed).

### 7.5 Topic page
- **FR-15** Header with breadcrumb, topic name, difficulty, and the tabs **Learn**, **Visualize**, **Practice**.
- **FR-16** **Explanation depth switch: Formal / Intuitive**, shown on the topic page next to the title, on all three tabs. It is **not** shown on the homepage or catalog and is never asked up front.
  - **Default: Formal.** The last choice is remembered across topics.
  - **Formal** — definitions, loop invariants, correctness proofs, complexity derivations (recurrences, summations), best/worst-case inputs.
  - **Intuitive** — plain language, analogies, worked examples, informal complexity reasoning.
  - Affects: Learn text, Visualize step explanations, hints, and which exercises appear (some exercises are Formal-only, e.g., "choose the loop invariant"; the list notes when more appear in Formal).

**Learn**
- **FR-17** Concept overview in the chosen depth.
- **FR-18** Complexity table (best / average / worst, space, stability for sorts).
- **FR-19** Code view with tabs: Pseudocode, Python, Java, C++, JavaScript. The language choice is remembered.
- **FR-20** "Practise this" box linking to related problems in Code Exercises.

**Visualize**
- **FR-21** Animated visualization suited to the topic (bars, nodes/edges, boxes).
- **FR-22** Controls: Play, Pause, Step forward, Step back, Reset, Speed. Keyboard: Space, ←, →.
- **FR-23** Input: random or custom (validated; size limits such as ≤ 16 bars, ≤ 15 graph nodes).
- **FR-24** For data structures: operation buttons (Push/Pop, Insert/Delete) with a value field.
- **FR-25** Step explanation panel, code line highlighting in the active language, live counters (comparisons, swaps, queue/stack contents), and a color legend.

### 7.6 Topic practice — written exercises
- **FR-26** **Stage writing** — write the state after each step/pass in editable rows.
- **FR-27** **Tables** — fill in complexity tables or trace tables (e.g., BFS queue/visited per step, binary search low/mid/high).
- **FR-28** **Drawing** — a CAD-style node-and-edge editor:
  - Canvas in the main area; **component panel on the right** with **Components** (tree node, graph node, list node, array cell, edge types — only those the exercise needs are enabled) and **Properties** (value, weight, direction of the selected item).
  - Drag components onto the canvas. Toolbar: Select/Move, Connect (parent → child), Delete, Pan, Undo/Redo, Zoom, Auto-layout, Clear.
  - Snap to grid; keyboard shortcuts (V/C/D/H tools, N add node, Delete, Ctrl+Z/Y, arrows to nudge, Esc), and a keyboard path for every action ("Add node", "Add edge to child" in Properties).
  - Checked by **structure** (values, edges, direction, left/right for trees), never by exact position.
- **FR-29** Answers are checked against the algorithm's step generator, so random inputs can be checked too ("New array" button).
- **FR-30** Feedback highlights the first wrong stage/cell/node, explains why, and lets the learner fix and check again.
- **FR-31** Formal-only concept checks (multiple choice) are allowed, e.g., choosing the correct loop invariant.

### 7.7 Topic practice — "implement it" coding exercise
- **FR-32** Each topic has at least one exercise to implement the algorithm or data structure itself (e.g., `bubbleSort(arr)`), using the shared coding panel (§7.9).
- **FR-33** Reference solution in all five languages with a short walkthrough, hidden until the learner has tried (or confirms).

### 7.8 Code Exercises (problem bank)
These are **separate from the topic exercises**: interview-style problems, like LeetCode, that apply one or more topics.

- **FR-34** **Problem list**: number, title, difficulty (Easy / Medium / Hard, color-coded), topic tags, status (✓ solved, ◐ attempted). A "solved x / y" counter.
- **FR-35** **Filters**: difficulty, topic, status. Filter state is kept in the URL.
- **FR-36** **Problem page**, two columns:
  - **Left**: tabs **Description** (statement, examples with explanation, constraints, link to the related topic), **Hints** (progressive, §7.10), **Solution** (hidden until tried or confirmed; explanation, complexity, code in all five languages).
  - **Right**: the shared coding panel (§7.9).
- **FR-37** Each problem is tagged with one or more topics. Topic pages link to related problems (FR-20) and problems link back to their topics.
- **FR-38** Each problem defines: statement, examples, constraints, function name per language, argument names, starter code (JS, Python), visible and hidden tests (language-neutral JSON), hints, reference solutions (5 languages), explanation and complexity.

### 7.9 Shared coding panel
- **FR-39** Code editor with line numbers, syntax highlighting, auto-indent; language picker with **JavaScript and Python** enabled and Pseudocode / Java / C++ listed as "answering comes later".
- **FR-40** **Run** runs the visible tests; **Submit** runs all tests including hidden ones. A full pass on Submit marks the exercise as solved ("Accepted").
- **FR-41** Results per test: input (argument names + values), expected, output, stdout, errors. Hidden tests show only pass/fail.
- **FR-42** Time limit per run (3–5 s) so infinite loops do not freeze the page.
- **FR-43** Code is auto-saved per exercise and language; "Reset code" restores the starter code.
- **FR-44** Gentle warning when a sorting exercise uses the built-in sort.

### 7.10 Hints
- **FR-45** On request only. Hints are hidden by default; after several failed attempts the app may only point out that hints exist.
- **FR-46** 2–4 hints per exercise, revealed one at a time, from subtle to direct:

  | Level | Purpose | Example (Two Sum) |
  |---|---|---|
  | **1 — Nudge** | Points to the idea without saying how | "For each number, which other number would you need to reach the target?" |
  | **2 — Direction** | Names the approach | "A hash map lets you check in O(1) whether you have seen a number." |
  | **3 — Almost there** | Concrete partial answer, not the full solution | "Walk once; check if target − nums[i] is in the map; if not, store nums[i] → i." |
- **FR-47** After the last hint comes "Show solution", with a confirmation.
- **FR-48** Hints can depend on depth (Formal hints may refer to invariants) and, in written exercises, on where the learner went wrong.
- **FR-49** Hint usage is recorded ("solved with 2 hints") but never blocks completion.

### 7.11 Progress page
- **FR-50** Overall progress bar (exercises done / total).
- **FR-51** Summary: topics completed, topic exercises done, code exercises solved, hints used.
- **FR-52** Per topic: status and each exercise's status and hints used, with links back to the exercise. Optional (e.g., Formal-only) exercises are marked as optional.
- **FR-53** Code exercises table: problem, difficulty, status, hints used.
- **FR-54** **Your data**: Export progress (JSON file), Import progress (with confirmation), and **Reset all progress** (with confirmation; keeps theme/language/depth preferences). There is no reset button anywhere else.
- **FR-55** A topic counts as **completed** when all its required exercises are done. A problem counts as **solved** when all its tests pass on Submit.
- **FR-56** All progress is stored locally (localStorage / IndexedDB) in one versioned format, ready for future account sync.

## 8. Non-Functional Requirements

| Area | Requirement |
|---|---|
| **Access** | Public website; no sign-up or install. |
| **Performance** | Homepage interactive in < 2 s on broadband; animations at 60 fps; Python runtime (Pyodide) loaded only when needed. |
| **Accessibility** | Keyboard-operable everywhere; WCAG AA contrast (including the search button); colors never the only signal; text alternative next to every animation; reduced-motion support; drawing editor usable without drag-and-drop. |
| **Responsive** | Desktop-first; menu collapses on small screens; homepage and visualizations work on tablet and phone; coding is desktop-focused. |
| **Security** | User code runs only in the user's browser, in a Web Worker with a time limit. No server runs user code. |
| **Browser support** | Latest two versions of Chrome, Firefox, Safari, Edge. |
| **Extensibility** | New topic = step generator + content file + registry entry. New problem = one content file. New answer language = runner adapter + starter code. New name/logo = one config change. |
| **Correctness** | Unit tests for every step generator and checker. CI runs every JS/Python reference solution against its tests, and checks that starter code fails them. |

## 9. Proposed Technical Approach

> Recommendation, open for discussion. The HTML prototype implements the same ideas in plain JavaScript.

- **Frontend:** React + TypeScript, Vite. **Styling:** Tailwind CSS. **Routing:** React Router with **hash-based URLs** (`/#/`, `/#/topics`, `/#/topic/:slug/:tab`, `/#/code`, `/#/code/:id/:tab`, `/#/progress`), because GitHub Pages cannot serve other URL styles without workarounds.
- **Simplicity first:** the owner is new to React, so the code uses plain, well-known patterns, as few libraries as possible, and short explanations of each new concept as it is introduced.
- **Rendering:** SVG + React for visualizations and homepage animations; Framer Motion or CSS transitions.
- **Drawing editor:** React Flow with a custom right-side component panel.
- **Code editor:** Monaco or CodeMirror 6.
- **Search:** client-side index over topics and problems (e.g., Fuse.js or a simple filter).
- **State:** plain React state and context first; add Zustand only if it becomes necessary.
- **Testing:** Vitest, React Testing Library.
- **Repository:** public GitHub repo, with the HTML prototype kept in `/prototype` as a visual reference.
- **Hosting:** GitHub Pages, deployed automatically by GitHub Actions on every push to the main branch.

### 9.1 Step-recording model
Each algorithm is a pure function that runs on the input and records a list of steps:

```ts
interface Step {
  state: VisualState;                                   // values + highlights
  explanation: { formal: string; intuitive: string };   // both depths
  codeLine: string;                                     // logical line id, e.g. "compare"
  counters?: Record<string, number>;
}
function bubbleSort(input: number[]): Step[]
```

Each language's code maps its own line numbers to the logical ids. The same `Step[]` powers the visualizer, the explanations and code highlighting, the written-exercise checker, and the homepage animations.

### 9.2 Code execution
| Language | How it runs |
|---|---|
| JavaScript | In the browser, in a Web Worker |
| Python | In the browser via Pyodide, in a Web Worker, loaded on first Run |
| Pseudocode, Java, C++ | Not run in the prototype (§11.1) |

All runners implement `run(code, fnName, tests) → results`. Tests are language-neutral JSON: `{ args: [...], expected: ... }`. If a function returns nothing, the (mutated) first argument is compared, which supports in-place problems such as Sort Colors.

### 9.3 Content model
- **Topic:** metadata, overview (formal + intuitive), code per language with line maps, complexity, step explanation templates, written exercises (type, config, depth tag, hints), "implement it" exercise, related problem ids.
- **Problem:** id, number, title, difficulty, topic tags, statement, examples, constraints, function names, argument names, starter code, visible/hidden tests, hints, solutions (5 languages), explanation, complexity.
- **Hint:** `{ level, text, depth?, targets? }`.

### 9.4 Pseudocode style guide
One textbook style everywhere (close to CLRS): `←` for assignment, explicit `end` keywords, lowercase keywords, `length(A)`, `swap A[i] and A[j]`, `∞`, `null`. Topic pseudocode is 1-indexed; problem solutions follow the problem's indexing (0-indexed, like the expected output).

## 10. Success Metrics

For the prototype / MVP:
- All 14 MVP topics with Learn / Visualize / Practice; ≥ 3 written exercises and 1 "implement it" exercise per topic.
- ~30 code exercises, each with ≥ 2 hints, reference solutions in 5 languages, and passing CI.
- Every topic has Formal and Intuitive content.
- In user testing (5+ people): visitors can say what AlgoLab is for after ~10 seconds on the homepage; find the search button without help; build a requested tree in the drawing editor without help; rate hints as helpful without spoiling the answer.
- Run feedback in < 3 s for JS/Python (after Pyodide has loaded once).
- No visualization or checker bugs on MVP input sizes.

## 11. Future Extras (post-prototype)

### 11.1 More answer languages
- **Pseudocode:** an in-browser interpreter for the style in §9.4, accepting common variations. Enables answering in pseudocode, stepping through your own pseudocode, and guided formats (fill in the blanks, reorder lines, find the bug).
- **Java & C++:** through the same runner interface, via a code-execution service (e.g., self-hosted Judge0/Piston) or WebAssembly compilers.

### 11.2 Accounts & sync
Sign-up / login, cloud sync of progress and code, import of local progress on first login. Later: learning paths, streaks, instructor dashboards.

### 11.3 Final branding
Final name and logo, chosen before public launch (domain and trademark check).

## 12. Milestones
See [ROADMAP.md](ROADMAP.md) for the phased plan.

## 13. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Homepage animations slow the first load or distract | Lightweight SVG/CSS; start after first paint; pause off-screen; reduced-motion support. |
| Authoring ~30 problems with 5-language solutions and tests is a lot of work | Shared JSON tests; CI checks solutions and starter code; problem template. |
| Learners expect to answer in Pseudocode/Java/C++ | Label them "answering comes later"; JS/Python cover every exercise. |
| Hints too vague or too revealing | 3-level template; review in user testing; track where learners stop. |
| Two depths double authoring work | Write Formal first (default); Intuitive can follow per topic, marked "coming soon". |
| Branding changes late | Name and logo in one config/asset (FR-3). |
| CAD-style editor is a big UI component | Build on React Flow; start with tree nodes + directed edges. |
| Pyodide download is large | Lazy-load; cache with a service worker. |
| Some exercises have several valid answers (DFS order, pivot choice) | Fix the convention in the statement ("visit neighbours alphabetically", "pivot = last element"). |
| Scope creep | Lock MVP topic and problem lists; extras go to the backlog. |

## 14. Decisions & Open Questions

### Decided
- Name **AlgoLab** and its logo are placeholders for the prototype; both may change and live in one place.
- Four main areas: **Home, Topics, Code Exercises, Progress**, in a top-left menu (collapses to ☰ on mobile).
- **Search** at the top right: bright round magnifying-glass button that expands; searches topics and code exercises.
- **Homepage**: short hero + four zig-zag sections with live DSA animations.
- **Code Exercises** is a separate, LeetCode-style problem bank tagged by topic; topics keep their own "implement it" exercise.
- **Progress** page with stats, export/import and the only reset button.
- **Formal / Intuitive** switch lives on the topic page only (all tabs); default **Formal**; never asked up front.
- Written exercises: stages, tables, CAD-style drawing (node-and-edge, right-side component panel).
- Answers in JavaScript and Python; code and solutions shown in Pseudocode, Python, Java, C++ and JavaScript.
- Progressive hints on every exercise and problem, shown only on request.
- Public, fully static website; no accounts; English only for now.
- Solo project, under 5 h/week. **Tiny first release** (Bubble Sort + BST + 5 problems), then three topic releases to the full MVP.
- React + TypeScript + Vite + Tailwind, kept simple for a React newcomer.
- Public GitHub repo; GitHub Pages hosting via GitHub Actions; hash-based URLs.
- Content drafted by Claude, reviewed by the owner; automatic checks on every solution.
- Problem statements, examples and tests are written in our own words (classic problems are fine, copied text is not).
- The project stays in the current folder for now.

### Open
- None at the moment. UI polish will continue during development.
