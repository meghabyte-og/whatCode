# ⚡ whatCode — Pattern Recognition Trainer

Digital flashcards for the ~150 most important FAANG interview problems, organized by algorithm pattern (two pointers, sliding window, DP — including knapsack & fibonacci subtopics — backtracking, greedy, graphs, binary search, and more).

The core game: **you see the problem, you guess the pattern.** Pick from 10 pattern options, then flip the card to see the algorithm tag, approach, and pseudocode. The app tracks which algorithms you recognize well and which need work.

## Features

- 🃏 **Flip cards** — problem + description on the front, pattern tag + approach + pseudocode + complexity on the back
- 💡 **Hints** — every card has a concrete example you can reveal
- 🧠 **Guess the pattern** — 10 multiple-choice options per card (1 correct + 9 decoys)
- 🔥 **Streaks, XP & levels** — daily streaks, XP for guesses and reviews, level-up celebrations
- 🎉 **Confetti + sounds** — correct guesses and "Got it!" ratings are rewarded
- 📊 **Stats dashboard** — per-algorithm recognition accuracy (your weakest patterns sorted first) and per-topic mastery bars
- 🎯 **Weak spots mode** — filter to only the cards you keep missing
- 💾 **Progress persists** in your browser (localStorage) — no account needed

## Run it

No build step, no dependencies.

**Locally:** double-click `index.html`.

**GitHub Pages:**
1. Push this repo to GitHub
2. Repo → Settings → Pages → Source: `main` branch, `/ (root)`
3. Your site goes live at `https://<username>.github.io/<repo>/`

## Adding problems (the database)

All problems live in **`problems.js`** — a plain JavaScript array that acts as the database. To add a problem, copy any entry, paste it before the closing `];`, and edit:

```js
{id:151, num:1234, title:"Problem Name", diff:"Medium",
 topic:"Sliding Window",          // must match an existing topic to appear in filters/options,
                                  // or use a brand-new topic and it's added automatically
 sub:"Subtopic / technique",
 companies:["Google","Amazon"],
 desc:"Brief problem description (front of card).",
 hint:"A concrete example (revealed by the Hint button).",
 approach:"The key insight (back of card).",
 pseudo:"line one\nline two\nline three",   // \n = new line
 time:"O(n)", space:"O(1)",
 url:"https://leetcode.com/problems/..."},
```

Rules of thumb:

- `id` must be unique — just use the next number
- `diff` must be exactly `"Easy"`, `"Medium"`, or `"Hard"`
- New `topic` values automatically show up in the filter dropdown, guess options, and stats

## Current coverage (150 problems, 18 patterns)

Arrays & Hashing · Two Pointers · Sliding Window · Stack (incl. monotonic stack) · Binary Search (incl. search-on-answer) · Linked List (incl. Floyd's cycle detection, LRU) · Trees · Tries · Heap / Priority Queue (incl. two heaps) · Backtracking · Graphs (incl. flood fill, topological sort, union-find) · Advanced Graphs (Dijkstra, MST, Bellman-Ford, Eulerian path) · 1-D DP (fibonacci, 0/1 knapsack, LIS, Kadane-adjacent) · 2-D DP (LCS, unbounded knapsack, interval DP, edit distance) · Greedy (Kadane's) · Intervals · Math & Geometry · Bit Manipulation

## Resetting progress

Progress is stored under the `whatcode_v1` key in localStorage. To reset: DevTools → Application → Local Storage → delete `whatcode_v1`.
