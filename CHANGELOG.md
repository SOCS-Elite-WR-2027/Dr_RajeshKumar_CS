# Changelog

All notable commit-by-commit progressions for this project are documented in this file (most recent first).

---

## [4fc6f16] - 2026-12-24 22:38:41 IST

- **Progression**: `44fa5e5` --> `59bd1b3` --> `4fc6f16`
- **Old Commit Hash**: `44fa5e5`
- **New Commit Hash**: `4fc6f16`
- **Timestamp (IST)**: `2026-12-24 22:38:41 IST`
- **Commit Message**: `committed`

### Progression Summary
Added the **Do To List** Progressive Web App (PWA) inside `Source-Code/` (4 new files, 456 insertions).
Created `index.html` with Today, Subjects (`DSA`, `OS`, `DBMS`, `Networks`, `Project`), and Progress tabs, Quick-Add sheet, dark/light theme, and `localStorage` persistence.
Added `manifest.json`, `icon.svg`, and offline-caching `sw.js` so the app can be packaged into an Android APK without Flutter or a local Android SDK.
This commit builds on the previous `development` branch progression after `59bd1b3`.

### Keylogger Report
`setup/keylogger/Windows/logs/2026-12-23__21-01-44.log` remains the latest session log on disk.
No newer log file was generated specifically for today's PWA scaffolding session.
The four new files in `Source-Code/` were generated via the Antigravity assistant and then staged manually before running `/commit-progression-changelog-builder`.
The staged diff matches the commit cleanly.

---

## [44fa5e5] - 2026-12-23 22:29:44 IST

- **Progression**: `75e57de` --> `7605302` --> `44fa5e5`
- **Old Commit Hash**: `75e57de`
- **New Commit Hash**: `44fa5e5`
- **Timestamp (IST)**: `2026-12-23 22:29:44 IST`
- **Commit Message**: `committed`

### Progression Summary
Updated `PROMPT.md` with a concise revision (1 insertion, 12 deletions).
Trimmed outdated lines from the prompt template to keep it streamlined.
Kept the agent wiring, `opencode.json`, and `setup/AGENTS.md` unchanged from the previous commit.
This commit continues the progression on the `development` branch.

### Keylogger Report
`setup/keylogger/Windows/logs/2026-12-23__21-01-44.log` remains the latest recorded session log.
Earlier activity showed VS Code open on `PROMPT.md` and git configuration commands.
No new manual typing inside `PROMPT.md` beyond the staged cleanup was recorded in a newer log.
The log aligns with the progression leading into this commit.

---

## [75e57de] - 2026-12-23 22:13:02 IST

- **Progression**: `0bc95d4` --> `75e57de`
- **Old Commit Hash**: `0bc95d4`
- **New Commit Hash**: `75e57de`
- **Timestamp (IST)**: `2026-12-23 22:13:02 IST`
- **Commit Message**: `chore: update project files and commit Antigravity changes`

### Progression Summary
Moved the `commit-progression-changelog-builder` skill and its `update_changelog.py` helper script from `setup/.agents/` to the root `.agents/` folder.
Updated `opencode.json` so `skills` points to `./.agents/skills`, registering the skill from the repository root.
Updated all `setup/.agents/skills/...` path references inside `setup/AGENTS.md` to `.agents/skills/...`.
Left unstaged changes in `PROMPT.md` untouched so this commit captures only the agent layout and registration updates.

### Keylogger Report
`setup/keylogger/Windows/logs/2026-12-23__21-01-44.log` is the newest log file for this session.
It captures VS Code activity in `PROMPT.md`, configuring git `user.name` and `user.email`, and brief Chrome browsing (Google, WhatsApp, GitHub).
The file moves and config edits in `opencode.json` and `setup/AGENTS.md` were applied via the Antigravity assistant rather than typed directly.
The log matches the git setup leading into this commit.

---

## [a2b4a70] - 2026-12-10 23:51:22 IST

- **Progression**: `a46535e` --> `57bde24` --> `a2b4a70`
- **Old Commit Hash**: `a46535e`
- **New Commit Hash**: `a2b4a70`
- **Timestamp (IST)**: `2026-12-10 23:51:22 IST`
- **Commit Message**: `chore(template): single-copy agent layout and 5-step build prompt`

### Progression Summary
Removed the duplicate root .agents/, keylogger/ and .opencode/commands copies so setup/ is the single home for the agent.
Added a root opencode.json that registers the nested skill, loads setup/AGENTS.md and defines /commit from setup/COMMIT_COMMAND.md.
Renamed the app folder SRC/ to Source-Code/ and rewrote PROMPT.md as a five-step build plan with commit checkpoints, screenshots, APK and AAB output.
Deleted the 53.63 MB apk/app-release.apk artifact and repointed setup docs, SKILL.md and update_changelog.py to setup/ paths.

### Keylogger Report
setup/keylogger/Windows/logs/2026-12-10__22-20-26.log (6.8 KB) covers this session in VS Code on application-02.
It records the OpenCode chat asking which files matter, the request to stop duplicating the agent, and the SRC to Source-Code rename.
It also shows edits to PROMPT.md, README.md and COMMIT_COMMAND.md, plus typing /commit.
A newer log, 2026-12-10__23-00-00.log, is empty, and no root keylogger/ logs exist because that folder was removed.

---

## [a46535e] - 2026-12-10 22:34:40 IST

- **Progression**: `None (Initial Commit)` --> `a46535e`
- **Old Commit Hash**: `None (Initial Commit)`
- **New Commit Hash**: `a46535e`
- **Timestamp (IST)**: `2026-12-10 22:34:40 IST`
- **Commit Message**: `first commit on the opencode`

### Progression Summary
Added the commit-progression-changelog-builder skill and the /commit slash command.
Documented the mandatory two-commit changelog workflow in AGENTS.md and PROMPT.md.
Promoted the keylogger to keylogger/ with logs/.gitkeep tracked and binaries/logs ignored.
Captured the initial project template (docs, assets, APK) in the repository's first commit.

### Keylogger Report
keylogger/Windows/logs/ contains only .gitkeep; no promoted-keylogger .log exists for this session.
The active keylogger is klog_main.exe (pid 11636) running from setup/keylogger/Windows/, writing to setup logs.
Its newest log, 2026-12-10__22-20-26.log, records the VS Code edits and git add/commit typing behind this commit.
No root-path keylog matched this commit; start the promoted keylogger/Windows copy to populate that folder.

---
