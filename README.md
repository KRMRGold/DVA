# DVA

DVA is a panel-first, modular desktop workspace. This repository contains its current design, implementation, and verification records.

A workspace for arranging and developing ideas across flexible panels instead of imposing a single document layout.

**Status:** Desktop prototype; native desktop acceptance remains pending in the test record.

## Core mechanics

- Move and resize panels within a workspace.
- Undo and redo layout changes; reopen saved work.
- Work with structured workspace data and native filesystem persistence.

## Try it

From `app/`, run `npm ci` and `npm run dev` to explore the browser frontend.

**Development:** Human-directed design and AI-assisted implementation using Tauri 2, Rust, React, TypeScript and Vite. See the verification record for tested behavior and remaining desktop checks.

## Canonical documents

- [DVA Initial Design](DVAInitialDesignDoc.md) — current design and requirements.
- [DVA Test Record](DVA-Test-Record.md) — verification evidence and acceptance status.
- [DVA Maintenance Guide](DVA-Maintenance.md) — project continuity, decisions, next steps, verification gates, and recovery rules.

## Development guidance

Follow [MetaModules](https://github.com/KRMRGold/MetaModules), including its canonical documentation maintenance rules, Development State Machine Workflow, and Testing and Verification module. Project-specific decisions and verification evidence remain in the DVA documents above.
