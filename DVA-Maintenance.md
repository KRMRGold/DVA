# DVA Maintenance Guide

**Document version:** 0.5.0  
**Status:** Active handoff and recovery guide  


## Purpose

This file is the project's continuity anchor. A new chat or contributor should be able to resume work without guessing what was decided, rebuilding the plan from memory, or mistaking an intended feature for a working one.

Follow the canonical MetaModules Development State Machine Workflow (`workflows/Development-State-Machine-Workflow.md`) and discover applicable modules from the configured MetaModules repository. For software implementation, apply Testing and Verification (`modules/testing-and-verification.md`) where applicable.

## Current project state

- DVA is a Tauri 2 + React + TypeScript + Vite desktop prototype.
- The current UI supports editable panels, panel creation/closing, panel search, a Save action, autosave, and keyboard shortcuts.
- Search is Ctrl/Cmd+F, New Panel is Ctrl/Cmd+N, and Save is Ctrl/Cmd+S.
- Desktop source now uses a versioned native `workspace.json` through two narrow Rust commands, with a temporary file, read-back validation, and a `.bak` copy before replacing an existing file. This source has not yet passed the new native CI job or desktop-runtime acceptance.
- Browser preview retains `dva.workspace.v1` localStorage. When native JSON is absent, valid browser data is copied into JSON and verified; the original localStorage value is intentionally retained.
- Invalid browser data or native JSON blocks initialization/autosave and shows a recovery state rather than silently replacing the data with a starter workspace.
- The current design document is `DVAInitialDesignDoc.md` v0.12.0. User-selected workspace locations remain unimplemented.
- The user reports that writing survives closing and reopening the app. Keep this labeled as user-reported until the new JSON-backed desktop restart flow is independently tested.
- Dependency update: Vitest and the `@vitest/*` family are at 4.1.12.
- Historical CI verification: The documentation update passed hosted CI. The preceding dependency candidate passed `npm ci`, `npm audit` (0 vulnerabilities), `npm test` (8 tests), and `npm run build`. These results apply to the historical candidates, not necessarily the current revision. Windows desktop-runtime and native-persistence testing remain unverified.
- See [DVA-Test-Record.md](DVA-Test-Record.md) for detailed evidence. Keep older conflicting text corrected in that file rather than treating it as current.

## Decisions that must not be re-litigated without new evidence

### File operations and panel interaction (design decisions; not yet implemented)

- The File menu is the central discoverable place for workspace and file operations. Keep the always-visible UI compact rather than adding a permanent button for every operation.
- Use consistent, explicit names across UI locations. Current working labels are **Open Workspace…**, **Save Workspace**, **Save Workspace As…**, **Open File…**, and **Show Workspace Location**. The workspace JSON and ordinary files must never be presented as interchangeable concepts.
- The Files panel is the ordinary in-app folder explorer. Right-click menus provide relevant contextual routes without replacing the File menu as the canonical place to discover operations.
- Dragging a supported external file into the workspace opens it in a new panel or tab based on where the user drops it. A live preview shows the resulting layout, including panels sliding or resizing before the drop commits.
- A drop over a tab area targets a tab; a drop at an edge targets a split in that direction; a drop into open space, including beneath existing panels, targets a new panel there. The user's drop location communicates intent.
- Panels remain movable and resizable after a split; splitting does not lock the new panel in place.
- The workspace layout has no horizontal scrolling; workspace-level overflow is vertical only. Horizontal splits remain allowed. Content-specific zooming or panning is separate from workspace scrolling.
- Intended future external drop support includes text files, images, PDFs, and other supported files/content from other applications. Support and copy/move behavior depend on file type and drop target; this is design intent, not implemented behavior.
- Preserve all existing keyboard shortcuts, including Ctrl/Cmd+S, Ctrl/Cmd+F, and Ctrl/Cmd+N. Do not add new shortcuts for File menu operations or other features unless the user explicitly requests them.

### Workspace JSON and location

1. Workspace JSON is the canonical home for working content and workspace state, not merely a settings file or backup.
2. Default location: DVA's dedicated, writable app-data directory for ordinary installed builds.
3. A portable distribution may configure a dedicated `app-data` folder beside the executable, but only where writable. Never assume an installed app can write to its installation directory.
4. Users must be able to choose a different workspace location. The default should work without requiring the user to make that choice.
5. Existing localStorage content must be preserved during migration. Do not clear or overwrite the old source until the new JSON has been written and read back/validated successfully.
6. Validate the JSON schema. Treat invalid or older JSON as a recovery/migration case, not as permission to silently replace it with an empty workspace.
7. Use narrowly scoped native filesystem access; do not grant the frontend unrestricted filesystem access.

Reference: [Tauri configuration](https://v2.tauri.app/reference/config/) and [Tauri filesystem plugin](https://v2.tauri.app/plugin/file-system/).

### Existing prototype keyboard shortcuts and save feedback

- The current prototype has documented Ctrl/Cmd+F for Find/search, Ctrl/Cmd+S for Save/flush pending writes, and Ctrl/Cmd+N for New Panel.
- No new shortcuts are added for the File menu operations. Existing shortcut behavior remains unchanged unless the user explicitly requests a change.
- Search currently covers panel titles and content. Do not claim it searches files or the entire workspace.
- Keep implemented shortcuts, visible labels, tests, and documentation aligned.

## Current files

- `DVAInitialDesignDoc.md`: canonical design and architecture decisions.
- `DVA-Test-Record.md`: current verification evidence.
- `DVA-Maintenance.md`: this continuity, maintenance, and recovery guide.
- `app/src/App.tsx`: current prototype implementation.
- `app/src/App.test.tsx`: frontend regression tests.
- `app/package.json` and `app/package-lock.json`: dependencies and lockfile.
- `.github/workflows/ci.yml`: CI workflow for dependency installation, audit details, tests, and production build.

Keep one current copy of each document. Update in place, bump that document's own SemVer, inspect the diff, and use Git history as the archive. Do not create version-suffixed duplicates.

## Recent design decisions not yet implemented

The latest design update makes DVA's extension ecosystem more explicit. DVA should expose a documented extension API for panels/views, commands, content import/export, workspace-aware operations, and shared capabilities. Built-in examples such as File Finder and Sketch to Text should validate the same interfaces that community extensions would use. Extension lifecycle, permissions, compatibility, packaging/distribution, and native/external integration boundaries remain open design decisions. This is recorded in DVAInitialDesignDoc.md v0.12.0 alongside the citation-aware reading/writing, HTML-publication, and portable-metadata design goals. No application code changed as part of this documentation update. The extension ecosystem and those other features remain design goals, not implemented or tested behavior. The current implementation sequence and persistence verification gates below remain unchanged.

## Next implementation sequence

The current candidate is **canonical JSON persistence with guarded migration**. Source and regression tests have been committed; the current CI run must verify the frontend and native Rust schema tests. Real desktop acceptance remains a separate gate.

### 1. Establish the baseline

- Inspect the current branch, working tree, latest commit, relevant source, tests, and CI workflow.
- Read the latest design document, this guide, and the test record.
- CI now runs frontend checks plus `cargo test --manifest-path src-tauri/Cargo.toml` on Ubuntu with Tauri's Linux build dependencies. Confirm the run's final result before accepting the source.
- The connected GitHub workflow is the available test executor here; the assistant has not launched the Windows desktop runtime. Record exact CI run links and keep desktop acceptance pending.
- Keep the current user data and last known good commit recoverable before implementation.

### 2. Specify the smallest safe persistence slice

Before coding, define observable acceptance checks and settle only the schema details needed for the first migration:
- A schemaVersion 1 workspace JSON document contains panel content and active-panel state, matching `DVAInitialDesignDoc.md` v0.8.0.
- DVA uses an app-specific writable data directory by default.
- The application can report the actual workspace path.
- Missing data, invalid JSON, unsupported schema versions, and write failures produce explicit recoverable outcomes.
- Existing `dva.workspace.v1` localStorage data remains untouched until the JSON copy is successfully written and read back/validated.
- No broad filesystem permissions or silent fallback to an empty workspace.

Do not prematurely implement every future workspace concept in the design document. Preserve a clear path to extend the schema.

### 3. Implement native JSON persistence and migration

- Choose a narrowly scoped Tauri/Rust command or permission-scoped Tauri API appropriate to the current Tauri configuration.
- Add schema validation and a clear schema version.
- Current source writes a temporary file, flushes and reads it back, retains a `.bak` copy before replacing an existing file, and validates the installed document. Verify behavior through Rust tests and desktop acceptance; do not overstate this as proven atomic replacement.
- Migrate localStorage content without discarding the source before verification.
- Handle first launch, repeat launch, malformed source, malformed target, unsupported versions, write/permission errors, and retry after interruption.
- Make the current workspace path and save status discoverable in the UI.
- Keep migration idempotent: retrying after a partial failure must not duplicate or erase content.

### 4. Test persistence and recovery

Automated checks should cover at least:
- Serialization/deserialization round-trip of panels and active-panel state.
- Rejection of unsupported schema versions, duplicate IDs, and invalid active-panel references.
- Frontend preservation of malformed and structurally invalid localStorage values without autosaving a starter workspace over them.
- Migration from valid localStorage data only when native JSON is missing; the original source is retained.
- Preservation of a prior native JSON backup on replacement failure.
- Missing, malformed, and partially written JSON recovery behavior.
- Repeat startup without data loss or duplication.
- Save status and relevant keyboard behavior.

Then run `npm ci`, `npm audit`, `npm test`, and `npm run build`. Add native Rust/Tauri tests where the chosen implementation allows them.

### 5. Verify the actual desktop flow

In a real Tauri desktop run, verify:
- Existing localStorage writing migrates to the expected JSON path.
- The resulting JSON contains the expected panel content and state.
- Closing and reopening restores the workspace from JSON.
- Ctrl/Cmd+F, Ctrl/Cmd+S, Ctrl/Cmd+N, the Save button, and search behave correctly.
- Malformed JSON and write failures preserve recoverable content and provide understandable feedback.
- The app can start and continue writing without requiring the user to manually choose a path on first launch.

CI passing alone does not satisfy this gate. If the Windows desktop runtime cannot be tested, record that limitation and do not claim desktop acceptance.

### 6. Review, record, and accept

- Inspect the full diff for accidental changes, data-loss risks, permission expansion, and stale labels.
- Update the design document only where implementation reveals a confirmed decision or changes the implementation boundary.
- Update the test record with checks actually run; keep user-reported observations separate from independently verified results.
- Accept only when the required automated and runtime gates pass. If a required gate fails or cannot be checked, leave acceptance pending and record the blocker.
- Commit with a descriptive message after reviewing the diff. If a candidate breaks the app or risks user data, stop feature work and recover from the last known good commit/diff.

## Commands

Run from the repository's `app/` directory:

```sh
npm ci
npm audit
npm test
npm run build
npm run tauri dev
```

On Windows PowerShell, first enter the local clone's `app` directory. Do not assume a particular clone path.

## Stop conditions

Stop and investigate instead of continuing feature work if:

- Any existing writing disappears, is overwritten, or cannot be recovered.
- Migration cannot prove the new copy is valid before retiring the old source.
- A required test fails.
- A required check cannot run and the missing evidence affects data safety or core behavior.
- A change broadens filesystem permissions beyond the intended paths.
- Design docs, code, tests, and visible shortcuts disagree.
- The current baseline or candidate commit cannot be identified.

## Recovery rules

1. Preserve the current working tree and user data before attempting repair.
2. Identify the last known good commit and inspect `git diff` before reverting anything.
3. Revert or restore only the broken change when possible; do not discard unrelated user work.
4. After repair, rerun the failed check and relevant regression tests.
5. Update the test record with the failure, repair, and rerun result.
6. If the cause is unclear or recovery could destroy user data, stop and ask rather than guessing.

## Handoff template

At the end of a work session, leave a short handoff containing:

- Current branch and candidate commit.
- Files changed.
- What is implemented versus merely designed.
- Exact tests/build/runtime checks run and results.
- Remaining blockers and next smallest action.
- Any data-safety or migration concerns.

The next session should start by reading this guide, the design document, the test record, and the current diff/status. Do not restart the planning process from scratch unless repository evidence contradicts these records.
