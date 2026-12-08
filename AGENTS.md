# AGENTS.md

Guidance for AI assistants (and humans) making incremental fixes to this
plugin. Read this before branching; it exists so a fix can go from bug
report to released version without rediscovering the process.

## What this is

- **python-panel**: an Obsidian community plugin (desktop only) that runs
  Python scripts from a sidebar. TypeScript, bundled with esbuild against
  the Obsidian API (`obsidian` 1.13.x, `minAppVersion` 1.13.0).
- Canonical repo: `git@github.com:DwightIvany/python-panel`. The local
  clone may live in a temporary folder, so always branch from a freshly
  pulled `main`.
- The plugin is published on the community list. Fixes ship **only**
  through GitHub releases cut from this repo. Never patch an installed
  copy inside a vault (`.obsidian/plugins/python-panel/`); Obsidian loads
  `main.js` at startup and a hand-patched copy will be overwritten.

## Layout

- `main.ts` — plugin entry: view registration, ribbon icon, commands,
  settings load/save, "open latest weekly note" command.
- `view.ts` — the sidebar view: button rendering and script execution.
  `SELECTION_SCRIPT_NAMES` marks scripts that receive the editor
  selection; see `runSelectionScript`.
- `settings.ts` — settings tab (script list, separators, reordering).
- `separator.ts` — separator entry parse/format helpers.
- `nodebridge.ts` — the only Node surface (typed `child_process` exec
  wrapper). File I/O goes through the Vault adapter API, not `fs`.
- `styles.css` — panel styles, shipped in releases.
- `esbuild.config.mjs` — bundler config. `build.ps1` — standalone Windows
  build for machines without Node.
- `main.js` — build output, gitignored. Never commit it (or
  `node_modules/`, `data.json`).

## Build and verify

```bash
npm ci                 # install pinned dependencies
npm run typecheck      # tsc -noEmit -skipLibCheck
npm run build          # production bundle -> main.js (repo root)
```

There is no test suite. Verification means: typecheck passes, build
passes, and the changed behavior is exercised manually in Obsidian (the
agent usually cannot do this; say so in the PR and ask the maintainer to
retest). After installing an update, reload Obsidian (Ctrl+R) before
retesting.

Code style: tabs, double quotes, semicolons; Obsidian API idioms; match
the surrounding file. Comments only for non-obvious behavior, in the
style already present.

## Releasing (maintainer merges, agent prepares)

Releases are tag-triggered. `.github/workflows/release.yml` runs on any
tag push, **fails unless the tag equals `manifest.json`'s version**
(bare version, no `v` prefix), then typechecks, builds, attests, and
creates a GitHub release with `main.js`, `manifest.json`, `styles.css`.
Obsidian community updates flow from that release automatically.

Version bumps are separate commits on `main`, never part of a fix branch.
History convention: `Release x.y.z: <short summary>` (see `git log`).

Steps after a fix branch is merged to `main`:

1. `git checkout main && git pull --ff-only` and confirm the fix is in.
2. Bump the version in **four** places:
   - `manifest.json` — `"version"`.
   - `versions.json` — add `"x.y.z": "1.13.0"` at the top.
   - `package.json` — `"version"`.
   - `package-lock.json` — two spots: top-level `"version"` and
     `packages[""].version`.
3. Do **not** use `npm run version` or `npm version`: the `version`
   script in `package.json` calls `version-bump.mjs`, which is missing
   from the repo, so it fails. Edit the files by hand.
4. Commit: `Release x.y.z: <summary of user-visible change>`.
5. Create a lightweight tag (matches existing tags) and push both:

```bash
git tag x.y.z
git push origin main
git push origin x.y.z
```

## Verifying a release

The `gh` CLI token on the maintainer's machine has been invalid; the
repo is public, so use the unauthenticated API instead:

```bash
# latest workflow runs (look for the tag's run to reach completed/success)
curl -s "https://api.github.com/repos/DwightIvany/python-panel/actions/runs?per_page=3"

# release exists with main.js, manifest.json, styles.css assets
curl -s "https://api.github.com/repos/DwightIvany/python-panel/releases/tags/x.y.z"
```

## Where bug reports live

Bug reports arrive as notes in the maintainer's Obsidian vault, e.g.
`~/Dropbox/ToDo/personal/python-panel-focus-bug.md` (symptom, repro,
root cause, candidate fix). The vault has its own `AGENTS.md`/`CLAUDE.md`
conventions; follow them when reading or updating notes there, and
update the bug note's Status once a fix ships.

## Hard-won lessons

- **Focus bug (fixed in 1.1.6):** clicking a sidebar button moves
  workspace focus to the panel leaf, so
  `getActiveViewOfType(MarkdownView)` returns null at click time. Never
  rely on it alone for the target editor; scan leaves and accept only a
  `MarkdownView` with a live `editor` (background-tab views can exist
  with an uninitialized editor). See `runSelectionScript` in `view.ts`.
- Long-running scripts (Outlook Selenium walks) need the extended
  timeout in `scriptTimeoutMs`; the default 60 s kills them.
