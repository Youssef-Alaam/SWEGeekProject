# The Forge Companion Guide

**Three things in one document:**
1. How your data is saved locally (and how to never lose it)
2. How to use Claude Code to extend, modify, or rebuild Forge automatically
3. How to deploy Forge on the open web for free

Read sections in order if this is your first time. Skip to whatever you need if you're returning.

---

## Part 1 — How your data is saved locally

### What "saved locally" actually means

Forge stores everything in your browser's **`localStorage`**. This is a key-value store the browser provides to web pages, separate from cookies, separate from any cloud service. The data lives on your physical device, in a folder belonging to your browser, never leaving your machine.

The technical details, because they matter:

- **Key:** `forge_state`
- **Value:** A JSON string containing every checkbox, every note, every status, every streak day
- **Origin scope:** localStorage is scoped to an origin (protocol + domain + port). Forge running from `file://` is one origin. Forge running from `https://yourdomain.com` is another. Data does not transfer between them automatically.
- **Persistence:** Survives browser close, computer reboot, OS update. Survives indefinitely until something explicitly clears it.
- **Size limit:** ~5–10 MB depending on browser. Forge uses a few KB. You will not run out of space.

### Where to inspect it manually

You can see the actual stored data in your browser's developer tools. This is useful if something looks wrong, or if you want to copy it to another machine without using export/import.

**Chrome / Edge / Brave:**
1. Open Forge in the browser
2. Press `F12` (or right-click → Inspect)
3. Click the **Application** tab in DevTools
4. In the left sidebar, expand **Local Storage**
5. Click the entry for the origin Forge is served from
6. You'll see the key `forge_state` with its JSON value

**Firefox:**
1. F12 → **Storage** tab → **Local Storage** → click origin → see `forge_state`

**Safari:**
1. Enable the Develop menu (Preferences → Advanced → "Show Develop menu")
2. Develop → Show Web Inspector
3. **Storage** tab → **Local Storage**

You can edit the value directly in DevTools if you ever need to fix something manually. The JSON schema is documented at the bottom of the PRD.

### When data can be lost

Be aware of these scenarios — they're the only ways to lose progress:

- **Clearing browsing data** with "Cookies and other site data" checked
- **Using Incognito / Private mode** — localStorage is wiped when the private window closes
- **Some browser extensions** that aggressively clean storage (cookie auto-deleters, privacy extensions)
- **Switching to a different browser** — Chrome's localStorage is invisible to Firefox
- **Switching to a different machine** — your data is on this device only
- **Re-deploying to a different domain** — the origin changes, so the storage is fresh

The defense against all of these is the same: **export regularly**.

### The backup discipline

Open the Settings page in Forge. Click **Export progress (JSON)**. A small file called `forge-backup-YYYY-MM-DD.json` downloads. Save it somewhere durable.

Where "somewhere durable" means:

- A cloud-synced folder (Dropbox, iCloud Drive, Google Drive, OneDrive)
- A Git repository you push regularly
- An email to yourself, with the file attached
- All of the above, on different days

The export file is a few KB. You can keep months of backups without thinking about disk space. When something goes wrong — a browser update glitches, you accidentally clear data, you switch laptops — you go to Settings, click **Import from file**, pick the most recent backup, and you're whole again.

**A reasonable rhythm:** export on the last day of every week. Or after any meaningful study session. Or never, if you don't mind starting over after a disaster. Your call.

### Cross-device sync (or the lack of it)

Forge has no cloud sync. This is a deliberate choice — no servers means no accounts, no telemetry, no privacy leaks, no monthly bill, no failure modes you don't control. The trade-off is that your laptop's progress is invisible to your phone unless you do something about it.

The workaround if you want to study on multiple devices: export from device A, transfer the JSON file to device B, import. Tedious but reliable. If you want true sync, that's a v2 feature requiring a backend, and beyond the scope of this version.

---

## Part 2 — Using Claude Code to extend Forge

Claude Code is Anthropic's command-line tool that lets Claude read your codebase, edit files, run commands, and ship changes for you. It's how you turn "I'd like Forge to also track my LeetCode progress" into "done, with tests, in five minutes" without writing the code yourself.

### Installation, once

Claude Code requires Node.js 18 or newer. Install it:

```bash
npm install -g @anthropic-ai/claude-code
```

Then start it from any directory:

```bash
claude
```

The first run will walk you through authentication. After that, you launch it from your project folder and it has full context on your code.

### Setting up Forge as a Claude Code project

Create a folder for the project and move `index.html` into it:

```bash
mkdir forge
cd forge
# put index.html in this folder
git init
git add index.html
git commit -m "Initial Forge"
```

Now open Claude Code in that folder:

```bash
claude
```

Claude Code now has read access to `index.html` and write access to anything you ask it to create or modify. You talk to it in plain English.

### The data structures Claude Code needs to know about

If you're going to ask Claude Code to extend Forge, here's the map of where things live in `index.html`. All of these are JavaScript arrays/objects inside the `<script>` block, near the top, clearly commented:

| Constant | Holds | What to ask Claude Code about |
|----------|-------|-------------------------------|
| `PRINCIPLES` | The 5 mindset principles | "Add a sixth principle about X" |
| `PHASES` | The 8 learning phases with full curriculum | "Add Phase 9 on machine learning fundamentals" |
| `RESOURCES` | All ~50 interactive learning links | "Add these 5 new SQL resources" |
| `WEEKS` | The 13-week study plan | "Extend the plan to 26 weeks" |
| `BOOKS` | The 10-book reading list | "Add three more books on distributed systems" |
| `REFERENCE` | The cheatsheet tables | "Add a TCP/UDP reference table" |

Each entry follows a clear schema visible in the existing data. Claude Code will pattern-match on the existing structure when you ask it to add new items.

### Five concrete things to ask Claude Code

Copy-paste any of these, adjusted to your needs.

**Extending the data:**

> Add 8 more resources to the Practice Stack under a new category called "Functional Programming". Cover Haskell, Elm, F#, OCaml, and at least three exercism tracks. Match the existing schema — id, cat, name, url, type, difficulty (1-3), hours, desc.

**Adding a feature:**

> Add a "Daily Goal" feature. Users can set a number of resources per day they want to complete. Show a progress bar on the Dashboard for today's goal. The goal is stored in localStorage as part of forge_state, under a new "settings" key. Don't break existing state for users who don't have it set.

**Restructuring:**

> Split the Reference section into its own page-per-table. Each table should have a permalink (using URL hash) so I can bookmark `forge.html#ref/owasp` and land directly on the OWASP table.

**Visual changes:**

> Tighten the typography on the Phases section. Reduce the line-height of `.phase-summary` to 1.4. Make the `.phase-num` background numbers slightly more transparent. Add a subtle hover effect on `.phase-card` that lifts it 2px.

**A new section entirely:**

> Add a new top-level section called "Projects". It's a list of projects I should build, organized by phase. Each project has: title, description, phase it belongs to, estimated hours, status (not-started / in-progress / shipped). Use the same UI patterns as the existing sections. Wire it into the sidebar nav. Persist status in forge_state.

For each request, Claude Code will: read `index.html`, propose the diff, show it to you, apply it on confirmation, and (if you ask) commit it to git. You stay in control of what ships.

### Telling Claude Code about the architectural rules

Forge has constraints that aren't obvious from looking at one file. To prevent Claude Code from breaking them, give it a `CLAUDE.md` file in the project root. Claude Code reads this automatically and treats it as standing instructions. (See `CLAUDE.md` in this repo for the version that ships with Forge.)

This file teaches Claude Code the invisible rules so it won't suggest "let's add Tailwind" or "let's split this into separate files" — both of which would be reasonable defaults but break Forge's intentional architecture.

### The development loop, end to end

A typical Claude Code session for extending Forge:

```bash
cd forge
claude
> "Add a Pomodoro timer to the sidebar. 25-minute work, 5-minute break. Persists across page refresh. Show notification when a session completes."

# Claude Code reads index.html, drafts the changes, shows you a diff
# You review, ask for tweaks, approve

> "Now add a setting to customize the work and break durations"

# Iterate

> "Commit this with message 'Add Pomodoro timer'"

# Done. Refresh the browser and see the new feature.
```

You never wrote the code. You directed it. The discipline from Phase 8 of the roadmap applies — read every line Claude Code produces before approving. You are the one shipping it.

---

## Part 3 — Deploying Forge on the open web

You may want Forge accessible from a real URL — for use on multiple devices, for sharing, or just because it feels more real. Here are three ways, ordered from simplest to most flexible.

### Option A — Just open the file

The dumbest option, and perfectly valid: double-click `index.html`. Your default browser opens it. It works. Bookmark the local file in your browser. Done.

The downside: localStorage scoped to `file://` is a different scope from `https://`, and some browsers restrict what `file://` pages can do. If you ever serve it from a real URL, your local-file progress won't carry over.

### Option B — GitHub Pages, free

Push `index.html` to a public GitHub repo. In repo settings → Pages, set source to your main branch root. In a minute or two, you have `https://yourusername.github.io/repo-name/` serving Forge.

```bash
# In your forge folder
git init
git add .
git commit -m "Forge"
gh repo create forge --public --source=. --push
# Then in GitHub web UI: Settings -> Pages -> Source -> main -> Save
```

Free, fast, works on any device with a browser. Updates: push to main, redeploy is automatic.

### Option C — Netlify or Vercel, also free, faster

Netlify or Vercel will give you a custom subdomain (`forge-yourname.netlify.app`) and deploy on every git push. Drag and drop `index.html` into the Netlify dashboard for the simplest possible deploy — no git required.

Both have generous free tiers that cover this kind of static site forever.

### Option D — Your own domain

Once Forge is on Netlify or GitHub Pages, you can point a custom domain at it. Buy a domain, add a CNAME record pointing at the platform's hostname, configure the platform to expect that domain. Detail is platform-specific but well-documented.

The benefit beyond aesthetics: a stable origin you control. If you ever migrate hosting, the URL stays the same, and so does your localStorage data — because the origin (your domain) hasn't changed.

---

## A final note on the discipline

Forge is a tool for showing up. Its value is not in the design or the data — those would take a weekend to recreate. Its value is the record of work it accumulates, every checkbox, every week marked done, every note you write to yourself when something finally clicks.

The Forge that helps you most is the one you've used for six months. The work happens between visits. The tool is just a place to hang the proof.

Export your data this Sunday.
