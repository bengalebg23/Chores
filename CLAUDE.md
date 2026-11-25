# The House Ledger (Chores)

Family chores tracker PWA. React 18.3.1 + Babel standalone (compiled in the browser) + Tailwind, synced with Firebase Realtime Database. Cream paper look.

Live: https://bengalebg23.github.io/Chores/

## How Ben works
- Ben works from his phone. He asks for changes in chat and Claude pushes them straight to the deploy branch. There's no local build and no pull-request review.
- Pushing to `main` deploys via GitHub Pages within a minute or two.
- The repo is **public**. Never commit secrets, API keys meant to stay private, family photos or personal data.

## Every release
- Bump the version in all three places together: `VERSION` in `index.html`, `CACHE_VERSION` in `sw.js`, and "Current version" in `HANDOFF.md`.
- Keep `HANDOFF.md` up to date (version, what changed, open threads) if the repo has one.
- After pushing, give Ben the live URL and the new version number so he can check it on his phone.

## Code rules
- Single-file app: keep HTML, CSS and JS in `index.html`. No build step, bundler or npm packages.
- Pin exact CDN versions (no `@latest` or floating majors). A floating Babel major broke an app before.
- Self-review before pushing: duplicate `const`/`let` in one scope, variable shadowing inside loops, unclosed template literals, undefined references.
- Defer re-renders triggered inside click handlers with `setTimeout(..., 0)` to avoid detached-node bugs from bubbled events.
- Don't swallow Firebase errors with a bare `console.warn`. Surface them so permission problems are visible.
- UK English in all user-facing text.
- Bulk Firebase writes: use direct awaited `set()` calls. Debounced save helpers only keep the last write in a tight loop.
- Never let a fresh or cleared device overwrite cloud data on first load. Read the cloud first, merge, then write.

## This app
- `HANDOFF.md` is the full reference: storage model, sync rules, Firebase config, version history and gotchas. Read it before non-trivial changes.
- Firebase project `house-ledger-26622` (europe-west1), paths `/history` and `/customTasks`. HomeDashboard reads the same database, so don't rename paths without updating it too.
- `patches/` holds the old Termux patch scripts, kept for history. Ben used to apply version-stamped Python-heredoc patches on his phone. Use that workflow only if direct pushing isn't available.
