# Product Requirements Document — "Forge"

**Project codename:** Forge
**Tagline:** From vibe coder to SWE — a learning operating system
**Type:** Single-page web app, runs entirely in the browser, no backend
**Owner:** You
**Status:** v1.0 spec

---

## 1. Problem Statement

A self-taught developer who relies heavily on AI ("vibe coder") wants to systematically rebuild themselves into a real software engineer — someone who understands not just how to ship, but why the systems work, why they fail, and how to design them. The information needed exists across dozens of websites, books, and platforms, but it's scattered. Bookmarks rot. Tabs get closed. Progress is invisible.

Forge is a personal learning operating system: a single offline-capable web app that consolidates the entire roadmap, every interactive learning resource, the reading list, the practice schedule, and the user's progress in one place. It rewards completion, surfaces what's next, and treats deep learning as a multi-month project — not a weekend tutorial.

The user is the only user. This is built for one person, by themselves.

---

## 2. Core Principles

1. **Depth over breadth.** Every topic includes PhD-grade detail — not just what to learn, but the conceptual model, common pitfalls, the "why," and what mastery looks like.
2. **Doing over reading.** Every concept links to an interactive playground, lab, or game. No passive resources unless they're foundational books.
3. **Progress that persists.** Everything the user marks as done, every checkbox, every note, saves locally and survives across sessions, browser restarts, and machine reboots.
4. **No accounts, no servers, no telemetry.** The user owns their data. It lives in their browser via `localStorage`. Optional export/import for backup.
5. **Offline-first.** Once the page is loaded, it works without internet. (Resource links require internet, but the app itself does not.)
6. **One file, zero dependencies.** The entire app is a single `index.html` file with embedded CSS and JS. It can be emailed, dropped on a USB stick, hosted anywhere, or run by double-clicking.

---

## 3. Users & Use Cases

**Primary user:** A developer (you) currently capable of shipping with AI assistance but lacking systematic CS / SWE foundations.

**Use cases:**
- "I have 30 minutes, what should I work on right now?"
- "Where am I in the roadmap?"
- "Show me only the security resources I haven't completed."
- "What's the difference between OAuth Authorization Code and Implicit flow again?" (in-app reference)
- "I just finished SQLBolt — mark it done."
- "I want to take notes on what I just learned about indexing."
- "How many hours of learning have I logged this week?"
- "Export my progress so I can back it up."

---

## 4. Information Architecture

Single-page application with seven primary sections, navigable via a fixed sidebar:

```
+----------------------------------------------------------+
|  FORGE                                                   |
+----------------------------------------------------------+
| +------+  +-----------------------------------------+   |
| | NAV  |  |                                          |   |
| |      |  |     ACTIVE SECTION CONTENT              |   |
| | 1    |  |                                          |   |
| | 2    |  |                                          |   |
| | 3    |  |                                          |   |
| | 4    |  |                                          |   |
| | 5    |  |                                          |   |
| | 6    |  |                                          |   |
| | 7    |  |                                          |   |
| +------+  +-----------------------------------------+   |
|                                                          |
|  Bottom: Global progress bar + streak counter            |
+----------------------------------------------------------+
```

### Section 1 — Dashboard
Landing view. Shows:
- Overall progress (% across all 8 phases)
- Current streak (days with at least one completion)
- "What's next" — the next 3 unfinished items in the user's current phase
- Quick stats: hours logged, resources completed, books read, current week of plan

### Section 2 — The Mindset
Foundational principles before any technical content. Five principles, each with PhD-level expansion:
1. Code is a liability, not an asset
2. You don't understand it until you can explain why it fails
3. AI is a force multiplier, not a substitute for understanding
4. Read 10x more code than you write
5. Boring is good

Each principle has: one-line statement, three-paragraph explanation, real-world example, counterargument and rebuttal, recommended further reading.

### Section 3 — The 8 Phases
The core roadmap. Each phase is a deeply detailed module:

- **Phase 1: Foundations** — CS fundamentals, computer architecture, Linux, Git
- **Phase 2: Programming Craft** — languages, paradigms, clean code, testing, debugging
- **Phase 3: Backend & Data** — HTTP, APIs, databases (SQL deep dive), caching, queues
- **Phase 4: Frontend** — HTML/CSS/JS, frameworks, browser performance, accessibility
- **Phase 5: Auth & Security** — auth flows, OWASP, crypto, secrets, threat modeling
- **Phase 6: DevOps & Production** — Docker, K8s, CI/CD, cloud, IaC, observability
- **Phase 7: System Design** — scaling, CAP, patterns, distributed systems
- **Phase 8: AI-Augmented Engineering** — prompting, verification loops, agent architecture

For each phase: overview, learning objectives, sub-topics with deep explanations, common misconceptions, mastery checklist, recommended sequence, and links to interactive resources.

### Section 4 — Practice Stack
Every interactive resource organized by category (Git, Linux, SQL, Algorithms, Frontend, Security, Docker/K8s, System Design, Networking, Regex, AI). Each resource shows:
- Name, link, type (game/lab/visualizer/challenge), difficulty
- Estimated time to complete
- Description (2-3 sentences)
- "Mark complete" checkbox (persists)
- "Add note" expandable field (persists)

Filterable by: completion status, category, difficulty, time required.

### Section 5 — The 13-Week Plan
Calendar-style view of the practice schedule. Each week is a card with:
- Week number, focus topic, primary platform
- Tasks for the week (subset of resources)
- "Start week" / "Complete week" buttons
- Notes field
- Visual progress: weeks completed turn green

### Section 6 — Reading Stack
Curated book list with:
- Title, author, why it matters, when to read it
- "Owned / Reading / Read / Skipped" status
- Notes field per book
- Approximate hours

### Section 7 — Reference
Quick-lookup cheatsheets for:
- HTTP status codes
- SQL JOIN types (with diagrams)
- Auth flow diagrams (Authorization Code, OIDC, Sessions)
- OWASP Top 10
- Big O cheat sheet
- Linux command reference
- Git recovery commands

This section is most useful when actively coding — quick answers to "wait, which JOIN do I want?"

---

## 5. Functional Requirements

### F1 — Progress tracking
Every resource, book, week, and phase has a completion state stored in `localStorage`. State updates immediately on click, no save button needed.

### F2 — Notes
Every resource and book has an expandable notes field. Notes save on blur (when the field loses focus) and persist.

### F3 — Filtering & search
Practice Stack section supports:
- Filter by category
- Filter by completion status (All / Done / Not started / In progress)
- Filter by difficulty
- Free-text search across resource names and descriptions

### F4 — Streak tracking
A "streak" counter increments by 1 for each calendar day on which the user marks at least one item complete. If a day passes with no completion, the streak resets. The current streak and all-time best streak are both displayed.

### F5 — Time logging
Optional. User can log hours spent on a resource manually. Total hours are aggregated on the dashboard.

### F6 — Export / Import
A button in settings exports all progress as a JSON file. Another button imports a JSON file, replacing current state. This is the user's backup mechanism.

### F7 — Reset
A button (with confirmation modal) wipes all progress. For starting fresh.

### F8 — Theme
Dark mode default. Toggle for light mode. Choice persists.

---

## 6. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| File size | Under 200 KB total (one HTML file) |
| Initial load | Under 500 ms on a modern laptop |
| Works offline | Yes — once loaded, no network required for app to function |
| Browser support | Latest Chrome, Firefox, Safari, Edge |
| Mobile responsive | Yes — usable on phones, optimized for laptops |
| Dependencies | Zero. No CDN, no fonts loaded externally, no JS frameworks |
| Accessibility | Keyboard navigable, semantic HTML, sufficient contrast |
| Privacy | Zero data leaves the device. No analytics. |

---

## 7. Visual Design Direction

**Aesthetic:** Editorial-meets-terminal. Think *Bloomberg terminal* fused with *a beautiful book*. Confident typography. Disciplined use of color. Dense information presented elegantly. Motion only where it serves clarity.

- **Type:** A serif display face for headers (suggesting depth, scholarship). A clean monospace for technical content (channeling the developer environment). System sans for body where serif would be overkill.
- **Color:** Predominantly grayscale (deep ink black, paper cream, three or four shades of gray). One single accent color — a saturated amber or oxblood red — used sparingly for active state, current focus, completion. Restraint here is the point.
- **Spacing:** Generous. The page breathes. Content feels considered.
- **Detail:** Subtle textures (a faint noise overlay), ruled lines instead of borders, small caps for category labels, drop caps on phase intros.

The aesthetic should feel like a *serious place to study*, not a kanban board.

---

## 8. Data Model

All state lives under a single `localStorage` key called `forge_state`. Schema:

```json
{
  "version": 1,
  "created_at": "ISO-8601 timestamp",
  "updated_at": "ISO-8601 timestamp",
  "theme": "dark" | "light",
  "resources": {
    "<resource_id>": {
      "completed": boolean,
      "completed_at": "ISO-8601 timestamp | null",
      "hours_logged": number,
      "notes": string
    }
  },
  "books": {
    "<book_id>": {
      "status": "owned" | "reading" | "read" | "skipped",
      "notes": string
    }
  },
  "weeks": {
    "<week_number>": {
      "status": "not_started" | "in_progress" | "done",
      "notes": string
    }
  },
  "phases": {
    "<phase_id>": {
      "completed": boolean
    }
  },
  "streak": {
    "current": number,
    "best": number,
    "last_completion_date": "YYYY-MM-DD | null"
  }
}
```

All reads/writes go through a thin storage abstraction so the schema can be migrated cleanly when v2 ships.

---

## 9. Technical Architecture

```
index.html (single file)
- <head>
  - meta + title
  - inline <style> — all CSS, ~600 lines
  - inline data: const ROADMAP_DATA = {...}  <- all content as JS object
- <body>
  - <aside> sidebar nav
  - <main> content area, sections rendered dynamically
- <script>
  - state management (localStorage wrapper)
  - render functions per section
  - event handlers
  - init()
```

No build step. No npm install. Open the file in a browser, it works.

---

## 10. Out of Scope (v1)

- User accounts, multi-device sync, cloud backup
- Embedded interactive labs (we link out, not host)
- Social features, sharing, leaderboards
- Mobile app
- Spaced repetition / quiz engine (good idea for v2)
- AI tutor integration (planned for v2)
- Custom roadmap editing — content is curated, not user-generated

---

## 11. Success Metrics

This is a personal tool, so success is qualitative:

1. The user uses it weekly for at least three months.
2. The user completes at least Phase 1 and Phase 2 in full.
3. The user feels measurably more competent in code review and architecture conversations after six months.
4. The user adds their own notes — meaning they're learning, not just bookmarking.

---

## 12. Future (v2+)

- Spaced repetition for reference content
- Optional AI tutor (paste a concept, get a Socratic-style quiz)
- Project gallery — user adds their own builds
- Time-blocking integration (export this week's tasks to calendar)
- Markdown notes export
- Public read-only share link (generated client-side)
