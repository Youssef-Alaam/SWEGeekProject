# Forge — architectural rules

Forge is a single-file web app (`index.html`) that runs entirely in the browser with no backend. Claude Code (and any AI assistant) should respect the following constraints unless explicitly told otherwise.

## Hard constraints

- **Single file.** All HTML, CSS, and JavaScript live in `index.html`. No external CSS files, no external JS files, no build step, no bundler, no transpiler.
- **Zero runtime dependencies.** No CDN imports, no `<script src="https://...">`, no npm packages, no fonts loaded from third-party hosts. The current Google Fonts `@import` for Fraunces, JetBrains Mono, and Inter is the *one* exception. Do not add more.
- **No backend.** No fetch calls to APIs, no servers, no analytics, no telemetry. The user's data must never leave their device.
- **State lives in localStorage** under the single key `forge_state`. The schema is documented in `PRD.md` §8. If you change the shape of stored data, bump `CURRENT_VERSION` in `index.html` and write a migration in `loadState()` so existing users don't lose progress.
- **Offline-first.** Once the page is loaded, every feature except outbound resource links must work without a network.

## Architectural patterns to maintain

- **Render functions are pure.** They read from `state` and return HTML strings. They do not mutate `state`. Mutation happens in handler functions, which call `saveState()` and then `refreshAll()` (or the relevant section's renderer).
- **Event handling is delegated.** There is one `click` listener, one `change` listener, one `input` listener, and one `blur` listener at the document level. New interactive elements use `data-*` attributes (e.g. `data-resource-toggle`, `data-week`), not inline `onclick` handlers.
- **Data lives in top-of-script constants.** `PRINCIPLES`, `PHASES`, `RESOURCES`, `WEEKS`, `BOOKS`, `REFERENCE`. New content goes in those arrays/objects following the existing schema. Do not invent parallel data structures.
- **Storage goes through the abstraction.** Reads via `loadState()` / `getResourceState()` / `getBookState()` / `getWeekState()`. Writes via `saveState(state)`. Do not call `localStorage.setItem` directly outside that wrapper.

## Visual / UX rules

- **Aesthetic: editorial-meets-terminal.** Serif headings (Fraunces), monospace labels and meta (JetBrains Mono), restrained color palette (ink, paper, three grays, one accent). Don't introduce gradients, multiple accent colors, drop shadows beyond what already exists, or visual noise without explicit request.
- **Light + dark themes.** Both must remain legible. Use the existing CSS custom properties (`--ink`, `--paper`, `--paper-2`, `--rule`, `--muted`, `--accent`) — don't hardcode colors in new rules.
- **Accessibility is a hard requirement.** Keyboard navigation must work, focus must be visible, semantic HTML over divs, sufficient contrast in both themes. Every interactive control needs an accessible label.
- **Mobile must remain usable.** The grid collapses to single column at `900px`. Test layout changes at that breakpoint.

## Things to refuse / push back on

- "Let's add Tailwind / a CSS framework" — no, the styling is intentional.
- "Let's split this into separate files" — no, single-file is a feature.
- "Let's add a backend / sync / accounts" — no, that's explicitly v2 scope.
- "Let's add analytics so we can see usage" — no, zero telemetry.
- "Let's pull in lodash / dayjs / a utility library" — no, the standard library is enough.

## Local development

```bash
# Serve the file from a local HTTP server (so localStorage uses an http:// origin
# instead of file://, which some browsers restrict)
python3 -m http.server 8000
# Then visit http://localhost:8000
```

Or just double-click `index.html` to open from `file://` — works for development, but be aware your `file://` localStorage is a separate origin from any deployed version.

## When in doubt

Re-read `PRD.md` for product intent and `COMPANION.md` for the user-facing story. If a proposed change conflicts with either, surface the conflict before implementing.
