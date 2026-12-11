# DVA: Design Document

**Version:** 0.17.2\
**Status:** Provisional. Working design model, not an implementation specification.\
**Previous version:** 0.17.1\
**Motto:** Evidence over speculation.

[Design references](#39-design-references)

## Version 0.17.2: Change Summary

Record Engelbart and Clief Notes as research references in section 39; no implementation changes.

## Version 0.17.1: Change Summary

The prototype lets users drag a panel's title grip to preview and commit a new order in the workspace. Dragging its bottom-right handle changes its width and height. Undo and Redo cover both gestures. Workspace JSON saves the panel order and any custom dimensions.

## Version 0.17.0: Change Summary

Explore DVA as an all-in-one creative workspace. A writer can turn the material already in their workspace into a project dashboard, an interactive document, or a reusable tool. The same workspace can handle writing, research, organization, and publishing.

### YAML-authored interactive documents

Start with a concrete writing workflow. A story note can gain an **Open outline** button and a **Scene references** carousel that browses existing maps and character notes. The author can edit the controls in source or inspect their properties in DVA. The document and its views use the same referenced items. Later, an HTML export could expose the same carousel and link to an included outline.

This example illustrates possible fields inside a Markdown file's YAML front matter.

```yaml
components:
  - type: button
    label: Open outline
    action:
      id: open-item
      target: story-outline
  - type: carousel
    label: Scene references
    items:
      - scene-map
      - character-notes
```

- A component definition names the type, its properties, the items it displays, and any action to invoke. DVA validates the declaration and renders it using a supported component. The button resolves its target and uses the same registered **Open item** action as other DVA controls.
- Give authors a source view, a property inspector, and a live preview of the same component. In the story example, reordering the carousel through the inspector updates the authored item order. Browsing to the next card changes only the viewer's current position.
- Store file-owned declarations in the Markdown file's YAML front matter. Embedded documents can use the same data model in workspace JSON. Rendering and inspection follow the project's existing rules for source ownership.
- Explore a shared component model for DVA and browser export. The export preview should show which content is included and which actions are available to readers. A carousel can browse packaged items in the browser. An **Open outline** button can become a link when the outline is included. Report any missing targets or desktop-only actions before export.
- For a first prototype, render one button and one carousel with manual navigation. Check that keyboard users can browse the carousel and activate the button, that source and inspector edits stay in sync, and that a missing target produces a clear message.

### Prior art for an all-in-one workspace

- **Glamorous Toolkit** shows how a single object can have a general inspector and views tailored to the task. Study its directory example to see how a specialized view can make the same underlying data easier to work with. In DVA, try viewing a collection of notes as source, a list, and a carousel. [The Moldable Development Environment](https://book.gtoolkit.com/the-moldable-development-environment-7d4vgu73hjq8fsi6s3wy8wqpt)
- **Material Design 3** provides component behavior and layout examples for buttons and carousels. Use its desktop guidance to evaluate how a carousel fits a resizable panel, and use W3C's carousel pattern to check labels, focus, and previous/next controls. [Material Design 3 desktop components](https://m3.material.io/foundations/desktop/components) · [Material 3 carousel examples](https://developer.android.com/develop/ui/compose/components/carousel) · [W3C carousel pattern](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/)
- **Home Assistant** has YAML-defined dashboard buttons with configurable actions such as navigation. Study how it describes the action alongside the button's properties. DVA can apply the pattern to its own registered actions and workspace items. [Home Assistant dashboard actions](https://www.home-assistant.io/dashboards/actions/)
- **Coda** puts writing, controls, tables, and formulas on the same document canvas. Study how a control in one part of a document can affect a view elsewhere. In DVA, try adding a filter to a collection of project notes without moving the notes out of the writing workspace. [Coda canvas controls](https://help.coda.io/hc/en-us/articles/39555865536013-Canvas-control-basics)
- **Quarto** shows a route from Markdown and YAML options to a browser dashboard with cards and layout. Study its source-to-output workflow when designing how a DVA workspace can become an interactive publication. [Quarto dashboards](https://quarto.org/docs/dashboards/)

## Version 0.16.2: Change Summary

Add a design reference guide that connects foundational reading, working examples, and technical sources to concrete DVA design questions.

## Version 0.16.1: Change Summary

Use **panel** for the movable, resizable region in a window. Panels can show a single item directly or group items in tabs. Clarify that users define mark syntax and behavior, with built-in defaults as a starting point.

## Version 0.16.0: Change Summary

### Consistency of interaction, diversity of expression

Drawing on Jef Raskin's [The Humane Interface](https://en.wikipedia.org/wiki/The_Humane_Interface), explore monotony of design as a way to reduce the attention and learning required to operate DVA. Raskin's strict monotony favors one method per atomic task. DVA's proposed adaptation, **semantic monotony**, instead favors one consistent operation and meaning across accessible input methods (keyboard, pointer, menus, direct manipulation and AI). This is a DVA interpretation, not Raskin's terminology. Avoid redundant paths that add confusion without meaningful accessibility or workflow benefits.

- Explore a common interaction grammar across documents, panels, tables, images, components and extensions: select, inspect, move, reference, duplicate, search, undo and ask AI, where supported. Do not force unsupported operations onto every object.
- Explore a canonical action registry with stable identifiers, applicability, input/output contracts, permissions, validation and undo semantics. Different interaction surfaces should invoke the same underlying operation where their intent is equivalent. AI must respect the same authorization and validation boundaries as other inputs.
- Standardize action meanings, selection and navigation conventions, inspection, terminology and recovery behavior. Preserve variation in appearance, layout, content representation, specialized tools and accessible input preferences.
- Explore orthogonality: independently composable capabilities such as inspection, search, presentation and AI assistance, without unnecessary coupling or changes to underlying content. Explicitly handle exceptions and dependencies rather than promising universal applicability.
- Extensions should inherit familiar interaction conventions where practical; specialized interactions remain possible when justified by the task.
- Evaluate through concrete workflows: can a user transfer learned interactions to unfamiliar objects or extensions, predict outcomes, recover from errors and complete tasks without manuals? Compare strict and semantic monotony where useful; avoid enforcing either dogmatically.

This extends interface feng shui, learn-through-use, reusable inspection and contextual capability discovery. The aim is complexity in what people create rather than unnecessary complexity in operating the environment. These are provisional design directions, not implemented features. The linked article is an introductory reference; the full book and related prior art remain research leads.

## Version 0.15.0: Change Summary
Adopt the MetaModules Contextual Discovery and Consideration Architecture (`modules/contextual-discovery-and-consideration.md`) as a shared provisional design reference. DVA should support learning through pursuing intentions rather than requiring manuals or memorized commands. Recognition rather than recall and the paradox of the active user are relevant research leads.

- Make capabilities visible through contextual actions, working examples, inspectable components and optional example workspaces. Documentation and public presentation should demonstrate concrete workflows before abstract terminology. Where feasible, examples should be editable and reusable; Material Design 3 is a visual reference rather than a direct-manipulation interaction model.
- AI should discover actual supported capabilities and relevant considerations even when the user does not know what to ask. For a blog publishing request, discover HTML export, surface privacy/security/accessibility considerations, preview the exact public output and flag private notes, metadata, credentials, local paths and unsafe dependencies. Keep redaction and publication under user control; automated reviews do not guarantee security.
- Use safe defaults and deterministic validation independently of AI. Distinguish optional suggestions from significant risks and required permission gates. Avoid overwhelming the user or silently modifying content.
- DVA owns the interaction, preview, inspection and review experience; shared discovery guidance lives in Meta-Modules, while SMH-Tree may provide scoped retrieval and routing. These are proposed responsibilities, not implemented integrations.

## Version 0.14.1: Change Summary

Elevate three existing research references to foundational interface-design references alongside Dynamicland's computing philosophy.

- [Laws of UX](https://lawsofux.com/) (Jon Yablonski): use interaction psychology to evaluate cognitive load, discoverability, familiarity, feedback and attention. Treat heuristics as contextual guidance, not universal rules.
- The Humane Interface (Jef Raskin): reduce unnecessary cognitive effort, support consistent and learnable interactions, and avoid needless modes and interruptions.
- A Pattern Language (Christopher Alexander and collaborators): explore interconnected, adaptable design patterns for an environment people inhabit. Translate spatial principles into panel arrangement, navigation, hierarchy, continuity and coherent customization rather than literally reproducing architectural patterns.

Together these inform DVA's interface feng shui: functional navigation, aesthetic coherence and respect for attention. Dynamicland informs computing as a medium for thought; these references inform the experience of inhabiting that medium. Use them to guide design reviews and task-based evaluation, not as rigid requirements or claims of implemented behavior. Detailed source study remains future research.

## Version 0.14.0: Change Summary

This design refinement records philosophical references, progressive composition, and the importance of functional and aesthetic interface flow. These are design directions, not immediate implementation requirements.

### Computing as a medium for thought

- Treat [Dynamicland / CDG Research Agenda (2014)](https://dynamicland.org/2014/CDG_Research_Agenda.pdf) as a foundational philosophical reference for interactive representations, exploration and human agency, rather than a specification to reproduce. DVA explores a desktop, writing-first and AI-assisted interpretation; physical and communal computing are not implied requirements.
- Structure emerges from thought; functionality emerges from need; tools emerge from repeated use. A note may become a structured document, interactive artifact, reusable tool or extension without requiring the user to choose an application category in advance. Every stage is a valid stopping point.
- AI bridges intention and implementation. Preserve optional user-authored intent, constraints, assumptions and examples alongside composed artifacts so future changes can respect their purpose. Generate inspectable acceptance examples where useful, distinguish expected from observed behavior, and let users correct either.
- Extend inspectability beyond property values: where supported, expose the source, controlling properties, rules, dependencies and available actions of a selected element. Contextual capability discovery should use registered capabilities, not require memorization or an AI connection. Reuse previously composed capabilities when relevant, with user control over adoption and modification.

### Interface flow and aesthetics (working concept: interface feng shui)

The workspace is an environment to inhabit, not merely a collection of features. Functional navigation and aesthetic coherence are equally important design concerns. The user's experience of the Dynamicland website illustrates a caution: intellectually compelling and visually interesting material can still be difficult to navigate. Do not confuse novelty, flexibility or visual richness with usability.

- Maintain spatial continuity, clear orientation, predictable navigation, visible context and understandable routes back to previous work.
- Use visual hierarchy, purposeful whitespace, readable typography, consistent controls and restrained motion to guide attention. Preserve accessibility, keyboard navigation, focus visibility, contrast and reduced-motion preferences.
- Provide coherent defaults and progressive disclosure; customization should not be a prerequisite for comfortable use. Keep advanced capabilities discoverable without overwhelming the immediate task.
- Allow personal aesthetic expression while retaining legibility and functional consistency. Evaluate the experience of sustained creative work, not just isolated feature demonstrations.
- Assess proposed interfaces with representative tasks: finding and returning to a document, moving between related items, discovering an unfamiliar action, inspecting and modifying an artifact, and recovering from mistakes. Observe navigation friction, orientation, errors, accessibility and subjective comfort. Avoid imposing arbitrary numerical targets before baseline evidence exists.
- Ask whether a feature helps people think and create or merely gives them another thing to operate.

### Additional prior art and research leads

- [Glamorous Toolkit](https://gtoolkit.com/): moldable development, problem-specific views and inspectors.
- [Lively.next](https://lively-next.org/), [Squeak](https://squeak.org/) and [Self](https://selflanguage.org/): live, inspectable and modifiable environments.
- [Observable](https://observablehq.com/) and [Grist](https://www.getgrist.com/): reactive computation and multiple representations of structured data.
- [Dynamicland](https://dynamicland.org/), [Media for Thinking the Unthinkable](https://worrydream.com/MediaForThinkingTheUnthinkable/) and [Up and Down the Ladder of Abstraction](https://worrydream.com/LadderOfAbstraction/): representations as instruments of thought.
- Jef Raskin's The Humane Interface and Archy; Christopher Alexander's A Pattern Language: cognitive friction and coherent inhabitable environments.
- [Material Design](https://m3.material.io/), [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) and [Laws of UX](https://lawsofux.com/): practical interface design references, not mandatory visual styles.

References are investigation leads; their detailed applicability and current availability require verification. The CDG agenda is a philosophical reference identified by the user, not a claim that the full PDF has been reviewed. No runtime or implementation acceptance is implied.

## Version 0.13.0: Change Summary

This provisional design expansion establishes DVA as a general-purpose creative and project environment, preserving its writing-first foundation. Independent experiments can contribute reusable capabilities without requiring consolidation into DVA.

### Human-readable qualities and on-demand composition

- Keep JSON as the canonical workspace representation for embedded content, layout, marks and workspace-owned state. For standalone Markdown files, explicitly authored YAML front matter is authoritative for file-owned properties; parsed JSON-compatible values and indexes are derived. This refines the earlier export-only metadata model: workspace-owned metadata and file-owned properties have distinct ownership, and exported copies do not automatically become authoritative. Resolve collisions explicitly rather than silently overwriting either source.
- Support raw source, rendered Markdown composition, and schema-driven inspectors as complementary views of the same information. Preserve unknown properties, comments and unrelated formatting during targeted edits; validate changes and retain recovery paths.
- Allow user-defined and extension-defined qualities to influence cards, filtering, relationships, presentation and trusted actions. The website's front matter-driven visibility, status, tags and imagery provide a practical precedent.
- Separate content, properties, optional schemas, representations and behavior. Ordinary document declarations are data, not arbitrary executable instructions. Actions require registered capabilities and appropriate permissions.
- AI is a discovery and composition interface: users can ask how to create a link, button, calculation or custom view without memorizing syntax. A discoverable capability registry should expose supported properties, schemas, actions, examples, extension versions and constraints. Models should inspect actual capabilities, propose validated changes and show results rather than invent unsupported syntax.
- Illustrative, not finalized syntax: a YAML button record with label, action (open-url) and target. The same record should be editable through source, inspector and AI-assisted changes. Ordinary Markdown links remain useful.
- Users need not adopt or build a separate application for every problem. A conversation can produce a narrowly tailored spreadsheet-like calculation, tracker, comparison or interactive document using existing primitives. Inspect inputs, formulas, outputs and assumptions; edit individual details, test examples, preserve provenance and reuse components. Artifacts should persist and remain usable without a model connection. General-purpose applications and external integrations remain options when appropriate.
- Preserve user control: preview proposed changes, support undo, validate formulas and references, isolate execution, and require explicit authorization for privileged or external side effects. Never treat generated output as verified merely because it renders.
- Potential contributors include SMH-Tree (branching AI context), F-2 (navigation), Meta-Modules (discoverable instructions), reusable inspector (property editing), Sketch-to-ASCII (textual visual communication), creative instruction kits and cloud/model evaluation experiments. These are possible relationships, not integration commitments.

### Prior art for further investigation

- [Obsidian Properties](https://obsidian.md/help/properties) and [Bases](https://obsidian.md/help/bases): file properties and dynamic views.
- [Logseq properties](https://github.com/logseq/docs/blob/master/pages/Properties.md) and [Org-mode](https://orgmode.org/org.html): block/heading properties and structured text.
- [Quarto](https://quarto.org/docs/) and [Astro Content Collections](https://docs.astro.build/en/guides/content-collections/): declarative rendering, publishing and schemas.
- [JSON Forms](https://jsonforms.io/docs/), [React JSON Schema Form](https://github.com/rjsf-team/react-jsonschema-form), [Decap CMS](https://decapcms.org/docs/widgets/): schema-driven inspectors.
- [TiddlyWiki](https://tiddlywiki.com/), HyperCard, [Ink & Switch](https://www.inkandswitch.com/), [Node-RED](https://nodered.org/): malleable software, interactive documents and end-user composition.
- [MCP](https://modelcontextprotocol.io/) and [IntelliSense](https://code.visualstudio.com/docs/editing/intellisense): discoverable capabilities and contextual assistance.
- [yaml](https://eemeli.org/yaml/) and [ruamel.yaml](https://yaml.dev/doc/ruamel.yaml/): candidates for round-trip YAML editing.

These references are research leads, not verified implementation dependencies. Exact syntax, schema ownership, capability contracts, formula engine, permission model and runtime remain open. No implementation or test acceptance is implied.

## Version 0.12.0: Change Summary

This update makes the extension ecosystem a more explicit part of DVA's modular workspace design. DVA should provide a stable, documented extension interface so built-in and community-created tools can contribute panels, commands, content views, import/export handlers, and shared capabilities. The File Finder and Sketch to Text are examples of tools that should be able to use these interfaces rather than requiring their functionality to be hardwired into the core. The API, packaging, discovery, permissions, and compatibility rules remain design work; this does not claim an extension system is implemented or tested.

## Version 0.11.0: Change Summary

This update adds an example of citation-aware reading and writing to the existing mark, annotation, metadata, and export model. A citation can remain semantically attached to relevant text while its presentation changes by view: unobtrusive annotation in reading view, visible citation while composing or reviewing, and conventional inline citation plus bibliography output when exported. This refines existing design principles; it does not claim the behavior is implemented or tested.

## Version 0.10.0: Change Summary

This update establishes workspace publishing as a first-class export goal: a workspace can be rendered as a browser-readable HTML experience so recipients can explore the work without installing DVA. It also clarifies that workspace JSON remains authoritative for DVA metadata, while supported metadata and marks may be embedded in standalone text files through explicit save/export behavior and selectable export profiles. These are design decisions, not claims that publishing or metadata synchronization has been implemented or tested.

### File operations and naming

- The File menu is the central, discoverable place for workspace and file operations. It should contain the full set of file operations for now without adding permanent toolbar buttons for every action.
- Use clear, consistent names across menus, panels, and context menus. The File menu is the canonical place to discover operations; right-click menus expose relevant contextual actions as an additional route.
- Working labels: **Open Workspace…**, **Save Workspace**, **Save Workspace As…**, **Open File…**, and **Show Workspace Location**. These distinguish the workspace JSON from ordinary text files. Exact wording may be refined while preserving that distinction.
- The in-app **Files** panel is the ordinary folder explorer for browsing and opening text files and other supported file types.
- Preserve all existing keyboard shortcuts. Do not add new shortcuts for File menu operations or other features unless the user explicitly requests them. Existing shortcuts such as Ctrl/Cmd+S, Ctrl/Cmd+F, and Ctrl/Cmd+N remain unchanged.

### Panel placement and drag-and-drop

- Panels are movable and resizable. Splitting creates another panel but does not permanently lock the new panel into that split.
- The user's drag/drop location determines placement intent. The live preview shows the resulting layout before the drop is committed, including panels that will slide or resize to make room.
- Dropping onto a panel's tab area opens the item as a tab there; dropping at an edge previews a split in that direction; dropping into available workspace space, including below existing panels, previews a new panel there.
- When space is constrained, the placement may use a tab, rearrange existing panels, or place the new panel in the next available space. The pointer location and visible preview, not an opaque placement choice, communicate the result.
- Dropping an external file into the workspace opens it in a new panel or tab according to the preview, without unexpectedly replacing existing content.
- Dropping a file onto the Files panel is a file-management interaction, distinct from dropping it into the writing workspace. Exact copy/move semantics for file-management drops remain open.
- The intended future drop targets include ordinary text files, images, PDFs, and additional supported files or content from other applications. Support depends on the relevant file type, integration, and security constraints; this is not a claim that all types are currently supported.

### Scrolling and width

- The workspace layout must not require horizontal scrolling. Panels adapt, resize, or rearrange to available width; horizontal splits remain allowed.
- Workspace-level overflow is vertical only. Content-specific navigation such as zooming or panning an image is separate from horizontal scrolling the workspace layout.

### Workspace persistence decision

- The canonical workspace is a JSON file containing writing and the current panel/workspace state.
- The current first schema is intentionally small and versioned. It records only what the prototype currently needs; it is not the final full workspace model.
- The default location is Tauri's app-specific writable data directory, in `workspace.json`. Never assume the installed application's directory is writable.
- Portable builds may configure a dedicated writable `app-data` directory. User-selected workspace locations remain a planned extension, not implemented behavior.
- The existing `dva.workspace.v1` localStorage source is retained after migration. It is not removed as part of migration.
- Native load/save commands and a guarded localStorage migration path are now implemented in source. They are not considered verified until CI passes and the actual desktop close/reopen flow is tested.

#### First workspace JSON schema (schemaVersion 1)

```json
{
  "schemaVersion": 1,
  "panels": [
    {
      "id": 1,
      "title": "Untitled",
      "content": "Your writing goes here."
    }
  ],
  "activePanelId": 1
}
```

Field meanings and validation:
- `schemaVersion`: required integer identifying the document format. The first implementation accepts version `1`; unknown versions are rejected rather than guessed at.
- `panels`: ordered array of panel records. Array order determines display order. Each panel has a positive, unique numeric `id`, a string `title`, and string `content`. The optional `size` object stores positive integer `width` and `height` values in CSS pixels. Panels without a saved size use the responsive default. An empty array is valid when the user closes the final panel.
- `activePanelId`: ID of the currently active panel. For a non-empty panel list it must reference an existing panel. When the list is empty, the current prototype uses `0`.
- Future workspace fields such as windows, panels, tabs, marks, file references, cursor positions, settings, history, and relationships should be added through deliberate schema evolution rather than silently inferred from this first schema.

#### File lifecycle and recovery contract

- Native path: Tauri app-data directory + `workspace.json`; the resolved path is shown in the workspace's bottom hint layer.
- Save strategy: serialize to `workspace.json.tmp`, flush and read it back, validate it, preserve the previous file as `workspace.json.bak` when replacing an existing file, then verify the installed document.
- Startup: if valid JSON exists, load it. If it is missing, migrate a valid `dva.workspace.v1` browser-storage snapshot; if neither exists, create the initial workspace JSON.
- Migration only runs when the native JSON file is missing. The old localStorage value is not deleted.
- Malformed localStorage, invalid JSON, unsupported schema versions, or native load errors pause initialization and autosave. DVA must not silently initialize a starter workspace over data it could not read.
- A failed save is reported visibly. The in-memory text remains available while the app is open, but the user must not assume that a failed save has reached disk.
- The backup file is a recovery aid, not yet a user-facing version-history system. Restore UI, user-selected locations, and broader import/export remain future work.

Tauri supports app-specific data directories and explicit directory overrides, including portable-build layouts. The implementation must account for platform-specific writability and use least-privilege filesystem access: [Tauri configuration reference](https://v2.tauri.app/reference/config/) and [Tauri filesystem plugin](https://v2.tauri.app/plugin/file-system/).

### Keyboard and save behavior

- The agreed search/find shortcut is Ctrl/Cmd+F. Ctrl/Cmd+P is not the intended shortcut.
- The current source implements Ctrl/Cmd+F; verify the shortcut in automated tests and the desktop runtime before accepting it.
- Ctrl/Cmd+S must produce an observable result. It should flush pending workspace writes and communicate success or failure, rather than appearing inert when autosave has already run.
- Search scope for the current prototype is panel titles and panel content. Broader file/workspace search is future behavior, not implied by this shortcut change.

### Existing implementation boundary

The current source stores the canonical desktop workspace in native `workspace.json` through narrow Rust commands and keeps browser localStorage as a migration source/fallback for non-Tauri preview. The code also pauses initialization when stored data cannot be validated. These are source-level implementation facts, not proof that the native runtime works: CI, Rust tests, and real desktop close/reopen acceptance must establish that.

### Maintenance and recovery

- Keep one canonical current design document and one current test record; use Git history for older versions.
- Maintain a separate [DVA Maintenance Guide](DVA-Maintenance.md) as the handoff and recovery checklist.
- The maintenance guide must preserve the last known baseline, exact outstanding work, test gates, and recovery rules so a new session can resume without re-deriving decisions.

## Version 0.6.9: Change Summary

This patch establishes the first persistence and keyboard-shortcut slice in the running prototype. The frontend now autosaves panel content and active-panel state to local storage, offers an explicit Save action and Ctrl/Cmd+S, creates panels with Ctrl/Cmd+N, and currently opens panel search with Ctrl/Cmd+P. The agreed target shortcut is Ctrl/Cmd+F; the mismatch remains outstanding. These are implementation changes, not yet verified by an executed test run or restart acceptance check.

### Added in this version

- Autosave the current panel collection and active panel to versioned local-storage key `dva.workspace.v1`.
- Restore saved panels on startup and tolerate missing, malformed, or incompatible saved data by starting with a starter panel.
- Show a visible local-save status and expose an explicit Save button.
- Implement Ctrl/Cmd+S, Ctrl/Cmd+N, and Ctrl/Cmd+P; panel search filters panel titles and content and opens a selected result.
- Add regression tests for persistence, keyboard shortcuts, and panel search. The tests must be executed before the candidate is accepted.
- Add automated CI checks for dependency installation, tests, and production build.

### Current implementation boundary

This is a prototype persistence layer, not yet the intended canonical workspace JSON file. Browser/WebView local storage is convenient for immediate persistence, but it is origin-specific and does not yet provide user-chosen workspace files, export/import, history snapshots, migration tooling, or recovery from storage-device failure. Those remain separate work. See the current test record for actual execution evidence.

## Version 0.6.7: Change Summary

This patch records the repository's single-current-document maintenance rule and adopts the current modular development workflow. The design document now has a stable filename; its SemVer version is maintained inside the document, and Git history plus diffs preserve and expose earlier states without keeping versioned copies in the working tree.

### Workflow and document maintenance
- Adopt the canonical MetaModules Development State Machine Workflow (`workflows/Development-State-Machine-Workflow.md`).
- Discover and apply relevant modules from the configured MetaModules repository. For software implementation, apply Testing and Verification (`modules/testing-and-verification.md`).
- Keep one canonical current file per document in its project folder. Update it in place and increment its own SemVer in its header; do not create version-suffixed duplicates.
- Before accepting a document update, inspect the diff against the previous committed state, verify the changes and relevant links and structure, and commit the accepted state. Git history serves as the recovery and version archive.
- Preserve candidate status honestly. If a candidate is not accepted, use the diff and Git history to repair or restore it. Do not describe it as accepted merely because it was written.
- The workflow remains a separate reusable module. This project-specific file records how DVA adopts it rather than duplicating its contents.


### Added or clarified in this version

- Panel-first interaction: panels are the primary workspace units; tabs are an optional way to organize or switch between panel contents, not the foundation of the entire workspace.
- Modular app surfaces: DVA should support running our own apps inside the workspace when their architecture and runtime allow it, with clear interfaces for presentation, state, and communication.
- Reusable app capabilities: where appropriate, an app's core functionality should be separable from its full-window presentation so DVA can host that functionality in a panel or launch the app independently.
- Broad compatibility goal: support a range of embedded web apps, purpose-built DVA modules, connected tools, and external native applications, while being honest about technical and security limits.
- Mark Index: provide a dedicated, viewable index of marks that can be browsed like an outline and used to jump to each mark's location.
- Inspectable workspace: file views, indexes, app/workspace JSON, and relevant metadata can be opened as panels and edited in place where appropriate.

### Established or clarified in this version
- DVA is a full desktop application, not merely a webpage.
- Initial implementation stack: Tauri 2 + React + TypeScript + Vite.
- This stack choice is a starting decision, not a claim that Tauri is automatically faster in every workload. Verify startup, typing, panel drag/resize, file operations, and large-workspace behavior against acceptance checks.
- Workspace content and working state remain JSON-first.
- Native file and operating-system access must pass through narrowly scoped Tauri commands and capabilities; the frontend must not receive unrestricted filesystem access.
- DVA adopts the canonical MetaModules Development State Machine Workflow (`workflows/Development-State-Machine-Workflow.md`) for design, implementation, source inspection, testing, stop gates, recovery, and maintenance evidence.
- AI is responsible for executing available automated tests and applicable runtime/acceptance checks, reporting exact commands and results, and identifying failed or unverified acceptance gates.
- Technology decisions, planned features, implemented behavior, and tested behavior must remain distinguishable.

This document describes intended behavior and current design decisions. A design decision is not evidence that the feature has been implemented or tested.

### Established in this version

- The workspace is JSON-first. The workspace JSON contains working content and layout, not just configuration.
- Writing does not require creating or naming files.
- Windows, panels, tabs, and items form the working environment.
- Marks are anchored in text. Their definitions and appearance settings are global.
- Mark delimiters remain visible in Full view. Their visual emphasis changes with cursor and selection context, not their existence.
- Everyday editing uses Full view by default.
- Mark appearance is customizable through settings.
- Workspace history behaves like a game's save system: automatic snapshots, optional names, flags, and user-defined tags.
- Earlier snapshots can be inspected and opened alongside current work without replacing it.
- Restoring a snapshot is a deliberate operation. The current state must be preserved first.
- Git is an optional additional version-control layer, not a requirement for ordinary workspace history.
- Save-history storage remains an implementation question.

This document describes intended behavior. A design decision is not evidence that the feature has been implemented or tested.

---

## 1. Core Idea

DVA is a writing-first workspace for creating, exploring, revising, comparing, and connecting long-form work.

**Structure should emerge from the work, not be defined before it.**

The user writes, experiments, connects, and organizes without stopping to manage files, names, or categories. Structure appears when it becomes useful.

DVA combines the freedom of an open writing space with the navigability of a structured environment. Its purpose is not to make writers manage information more efficiently. Its purpose is to make the work easier to create and understand.

## 2. Primary User

The writer or creator.

The system exists to help a person create, explore, revise, compare, connect, and navigate. It should support incomplete ideas, alternate possibilities, temporary material, and evolving structures without requiring premature decisions.

## 3. The Problem

Most tools separate creating from organizing. Users must name, file, categorize, and link material before it exists, then maintain that organization as the work grows.

That separation creates friction.

The intended process is:

`create → work → notice a relationship → mark or connect`

Structure is a byproduct of writing, not a prerequisite.

## 4. Principles

**Visible structure.** Don't make users remember where something lives.

**Visible actions.** Don't make users remember commands.

**Multiple interaction paths.** Keyboard, mouse, right-click, drag, and typed commands should reach the same actions. No single interaction method is required.

**Don't hide context unnecessarily.** Opening or interacting with one thing should not require forgetting another.

**Preserve possibility.** Exploration and abandoned alternatives can remain available without being treated as current or canonical.

**Evidence over speculation.** Distinguish established behavior from assumptions, hypotheses, and untested implementation ideas.

The context principle is load-bearing.

## 5. North Star

The user creates naturally. The structure of their work becomes context. The user navigates that context rather than having to remember everything.

Make these transitions inexpensive:

- What is happening now?
- What caused it?
- Who is involved?
- What do they know?
- What has changed?
- What remains unresolved?
- What else could have happened?

DVA preserves not only what exists, but how it developed and what alternatives remain possible.

## 6. Architecture

The workspace is a JSON file containing the working state and content.

It is not merely layout or configuration. Content itself belongs in the workspace by default.

Embedded content lives directly inside the workspace JSON. This is the default.

Standalone text files are optional. The workspace can reference files on disk when independent file identity becomes useful.

The workspace JSON may contain:

- Windows, panels, tabs, and items
- Embedded content
- File references
- Cursor and scroll positions
- Layout and active-tab state
- Workspace-specific settings and overrides
- Metadata and connections associated with workspace content

System-wide settings live separately.

The workspace is intended to be inspectable, portable, understandable, and versionable. The design does not require a hidden database to be the authoritative home of the writing.

### Layered model

```text
Workspace (JSON)
└── Windows
    └── Panels
        └── Open items (shown directly or organized in tabs)
            ├── Embedded: content in workspace JSON
            ├── File: content on disk
            └── View: search, history, settings, etc.
```

| Layer | Meaning |
|---|---|
| Workspace | The working environment and its content |
| Window | An operating-system window |
| Panel | A movable, resizable region that shows an item directly or groups items in tabs |
| Tab | A view of an item, with its own navigation state |
| Open item | Content or a tool view displayed in a panel |

An item can be open in multiple tabs. Tabs can move between panels and windows. A tab can be torn off into a new window and moved back, browser-style.

An embedded item can be promoted to a file or a separate workspace.

Writing does not require understanding the internal data model. The user works with panels, tabs, and content.

### Architectural principle

Content has a home by default. A separate file is an optional change of representation, not a prerequisite for existence.

Consequences:

- Creating content does not require a naming dialog.
- Autosave preserves new work without requiring a separate file.
- Panels and references can operate on content regardless of file identity.
- Promotion is an explicit decision to give content an independent representation.
- A workspace can travel as a self-contained unit, subject to any separately referenced files.

Work can live in the workspace indefinitely without a separate file.

### Technology Stack

DVA's initial implementation direction is **Tauri 2 + React + TypeScript + Vite**, reusing the stack already in use for Git Visual. This avoids maintaining two separate desktop/frontend approaches while the user is learning and testing reusable interface patterns.

| Area | Decision | Status / boundary |
|---|---|---|
| Desktop runtime | Tauri 2 | Initial choice. Uses the operating system's webview rather than bundling its own browser runtime. |
| UI framework | React | Chosen for component-based panels and independently updated interface regions. Keep state boundaries deliberate to avoid unnecessary rerenders. |
| Language | TypeScript | Chosen for clearer interfaces between workspace data, panel state, and native commands. |
| Frontend tooling | Vite | Reuse the Git Visual stack. |
| Native layer | Rust commands through Tauri | Handle filesystem access, workspace persistence, and OS integration behind narrow, explicit interfaces. |
| Workspace representation | JSON-first | Workspace JSON remains the canonical home for working content and layout. A database is not required as the source of truth. |
| Source control | Git and GitHub | Used for development. Git integration inside DVA remains optional for end users. |
| Tests | Automated tests plus runtime/acceptance checks | AI must execute available tests and report actual evidence. A test plan or generated test code alone does not count as a test run. |

#### Why start with Tauri + React

- The Git Visual project already establishes this stack, so patterns, tooling, and lessons can be reused.
- Tauri's use of the system webview generally reduces packaged runtime size, while React provides reusable UI components.
- The writing workspace, panel system, and persistence layer can be separated so performance problems can be measured and addressed without replacing the whole application.
- The choice avoids assuming that Electron is necessary for a desktop writing workspace.

#### Trade-offs and validation

Tauri does not guarantee that the app's interface will be faster. Performance depends on rendering strategy, state management, file operations, and background work. The system webview also means browser behavior can differ between operating systems. On Windows, Tauri uses WebView2.

Before expanding the feature set, build a small vertical slice and test startup, typing latency, panel drag/resize, save/reopen correctness, and responsiveness with a representative larger workspace. If the stack fails a required check, stop and investigate before building more features. Reconsider the framework only with evidence that the problem cannot reasonably be addressed within the current architecture.

#### Security baseline

- Use Tauri's capability/permission model with least privilege.
- Keep file access in narrow Rust commands or approved plugins; validate paths and inputs at the native boundary.
- Do not expose arbitrary filesystem access to the frontend.
- Treat workspace JSON as untrusted input: validate its shape and handle invalid or older versions without destroying user data.
- Do not treat a technology choice or security checklist as evidence that implementation is already secure.

#### Decision status

Tauri 2 + React + TypeScript + Vite is the initial stack for the prototype. It is not an irreversible commitment. Any reconsideration must compare observed results against the same behavioral and performance checks. The development workflow remains separate from app architecture and is adopted at version 1.2.0.

## 7. Where Things Live

Content belongs in one of two conceptual places.

**In the text:** Position-anchored marks, comments, iterations, and other inline structures. They render at their anchors and travel with the text.

**In a panel:** Views projected from content and its metadata, such as an index, outline, tree, iteration view, search results, save history, or comparison.

Views may derive information from content, but they should not silently become competing sources of truth.

The same underlying text and metadata may have different presentations for different tasks. For example, a research citation can remain attached to the sentence or passage it references while a reading view displays it as a small contextual annotation rather than interrupting the prose. A composing or review view can show the citation inline, and a conventional-paper export can render it inline in the required citation style. These are views of the same relationship, not separate manually maintained citations.

## 8. Open Items

An item is the content or tool view a panel can display directly or in a tab.

### Embedded

- Stored inline in workspace JSON.
- Persistent without requiring a file.
- The default for new content.
- Can be promoted to a file or workspace.
- Can remain embedded permanently.

A user can create an entire project from embedded content without ever turning pieces into separate files.

### File-backed item

- Text content stored in a standalone file on disk and referenced by workspace JSON.
- Can be opened in multiple tabs.
- Can be versioned with Git if the user chooses to use Git.
- Can be created by promoting embedded writing into a standalone text file.

Other external file types, including images and PDFs, can also be opened as supported items or views. Their viewing and annotation behavior follows the external-document rules in §11; support for each type depends on the relevant implementation.

### View

A tool view is not ordinary writing content. It displays or operates on other content.

Examples include search, settings, file exploration, save history, comparison, and version-control interfaces.

## 9. Windows, Panels, and Tabs

**Windows** are operating-system windows. They hold panels and can be torn off or restored. Their positions can be remembered.

**Panels** are movable, resizable regions within a window. A panel can show one item directly or group multiple items in tabs. A horizontal or vertical split creates another panel.

**Tabs** point to items. They maintain their own cursor, scroll position, and view settings. Tabs can be moved between panels, opened in separate windows, or closed independently.

### Intended behavior

- Drag a tab out of a window to create a new window.
- Drag a tab back to merge it into another window.
- Open the same item in multiple tabs.
- Restore the previous working arrangement when reopening a workspace.
- Keep source and destination files accessible side by side while the user works between them.
- Opening an item from the file finder should not unexpectedly replace the current item or destroy the working arrangement. Prefer opening alongside the current item, or let the user choose the destination panel.
- Remember the arrangement so the user can return to the same set of files and panels later.
- Panels can be moved and resized independently after creation. A split creates a new panel but does not permanently bind that panel to the split position.
- For drag-and-drop placement, the pointer's target determines the intended result and a live preview shows the actual resulting layout before release. A tab-area drop creates a tab in that panel. An edge drop previews a split in that direction. A drop into available space, including beneath existing panels, previews a new panel there.
- If space is constrained, DVA may make room by resizing or moving other panels, use a tab where the pointer indicates, or place the panel in the next available space. The preview must make the consequence visible before committing.

The goal is to reduce tab juggling and repeated split-panel setup. The user should not need to reconstruct the workspace every time they move information between files.

Session restoration preserves panels, tabs, active tabs, cursor and scroll positions, and window positions where supported.

Horizontal splits are allowed, but the workspace layout must not require horizontal scrolling. Workspace-level overflow is vertical only. Panels and their content adapt to the available width; content-specific image zooming or panning is distinct from workspace scrolling.

Exact implementation details and edge cases remain subject to refinement.

## 10. Panel Content and Navigation

A panel is a flexible view surface, not a fixed-size text box. Its content and navigation behavior should fit what it displays. **Any panel may contain long, scrollable content, paginated content, or other appropriate interaction models.** These capabilities are not restricted to PDF panels or to one special kind of panel.

Examples include:

- Long-form writing that scrolls vertically within the panel.
- Documents divided into pages, with page navigation and continuous scrolling where appropriate.
- Images that can be zoomed, panned, or inspected at different scales.
- Lists, indexes, trees, search results, and other views that can grow beyond the visible panel area.
- Content with its own navigation state, selection, annotations, or contextual controls.

### Panel behavior principles

- Each panel manages its own content navigation, including scroll position, current page, zoom, and selection where applicable.
- Content should not become inaccessible merely because it exceeds the panel's visible dimensions.
- Panels should not force the entire workspace to scroll when the intended behavior is for the content inside an individual panel to scroll.
- Ordinary workspace and writing navigation must not require horizontal scrolling. Workspace-level overflow is vertical only; panels must adapt to available width. Horizontal splits are allowed and do not imply a horizontal workspace scrollbar.
- A panel may offer both continuous scrolling and page-by-page navigation when the content type supports both.
- Navigation state should be preserved when switching tabs or restoring the workspace, where meaningful and technically supported.
- Panels remain resizable, movable, and rearrangeable after creation or splitting. Their content should adapt to available space without losing its underlying identity or relationships.
- Content-specific interactions should be provided where useful, rather than assuming every panel is only an editable text area.

This is a general workspace capability, not a requirement that every panel implement every interaction. The content type determines which behaviors make sense.

## 11. External Documents, Images, and PDF Annotations

DVA should allow users to drag supported external files, including PDFs and images, from the operating system into the workspace. Dropping a file should open or add it in a suitable panel while preserving the user's existing workspace and working context. The user should not have to close or replace an existing item just to inspect another file.

External files remain distinct from embedded workspace content. The workspace may reference the source file and store DVA-specific viewing state and annotation metadata without silently rewriting the original file. The exact import, linking, copying, and embedded-asset policies remain implementation decisions and must be made explicit in the interface.

### PDF viewing

- Display PDF pages within a resizable panel.
- Support page-by-page navigation and, where practical, continuous vertical scrolling.
- Preserve relevant per-tab viewing state, such as current page, scroll position, zoom, and selected annotation.
- Keep document navigation inside the PDF panel so that reading a long document does not unnecessarily move the entire workspace.
- Allow related notes or other panels to remain open beside the PDF.

### Annotations and contextual comments

Users should be able to select text or mark a region of a PDF and attach a comment to that annotation. The comment appears in a small contextual panel beside the relevant page, in a familiar webpage-style layout. It should be visually clear which annotation the comment refers to.

The annotation relationship is semantic, not positional: an annotation has a stable identity and a reference to its location in the source document, while the comment panel has its own layout position in the DVA workspace. Moving or resizing a comment panel must not change what the comment refers to.

Intended behavior:

- Selecting an annotation can reveal or focus its associated comment panel.
- Comments remain associated with the relevant page and annotation while the user scrolls, navigates between pages, or changes zoom.
- When practical, the relevant page location and its comment should be visible together; if not, DVA should provide a clear navigation or focus cue rather than implying the comment is still visibly beside an off-screen location.
- Comments may be edited, reopened, or dismissed without deleting the source document or annotation unintentionally.
- Users can keep multiple comments available and navigate between their annotations.
- The annotation and comment relationship should survive workspace save/reopen and layout changes.
- Moving, resizing, or rearranging panels must not break the annotation's document reference.
- DVA-specific annotations should not silently alter the original PDF. Whether annotations can also be exported or embedded into a copied PDF is a separate, explicit capability.

### Annotation location and persistence

Store enough information to reconnect an annotation to its source document and location. Possible anchors include selected text plus page identity and/or page-relative geometry. The implementation must account for zoom, scrolling, and PDF rendering changes; raw screen coordinates alone are not a reliable anchor. The exact anchor format, behavior when the source PDF changes, and support for scanned/image-only PDFs remain open implementation questions.

Comments and annotation metadata belong to DVA's workspace data unless a later explicit export or interoperability feature says otherwise. The source PDF remains the source document, and a comment's on-screen panel location is not the annotation's identity.

## 12. Panel-First Workspace and Modular Applications

DVA is **panel-first**, not tab-first. Panels are the primary units of workspace composition. Tabs remain available as a useful way to group, stack, or switch between panel contents, but the workspace should not assume that the user thinks of work primarily as a row of tabs. A panel may hold a document, a native DVA feature, an app surface, or a connected tool, and panels can be arranged together according to the task.

Zed is a useful reference for editor panes and project-aware tools; tmux is a reference for composable, persistent work surfaces. DVA takes the broader direction: a flexible workspace where different kinds of content and applications can coexist, with panels supporting more than text editors and terminal sessions.

### Run our apps inside DVA

A core goal is to run other applications we create inside DVA when practical, so our apps can become modular parts of a larger workflow rather than isolated full-window destinations. For example, a visual Git client, file browser, Soundthing, or future tools could be opened as panel surfaces alongside writing, documents, and each other.

The design should favor reusable capabilities and explicit app interfaces over assuming every tool must own the whole window. Where an app can separate its core functionality from its presentation, DVA should be able to host its UI or a suitable view inside a panel while preserving the app's own identity and data. A tool should also be able to run independently when that is useful.

### Integration modes

DVA should support a set of integration modes rather than treating every app as the same kind of embedded object:

1. **Native DVA panels:** functionality built directly into DVA, such as writing, file browsing, search, history, PDF viewing, and workspace controls.
2. **DVA modules and app surfaces:** purpose-built modules or our own apps that expose a supported interface for being hosted in a DVA panel.
3. **Embedded web apps:** web-based tools displayed in a panel where browser, authentication, embedding, and security constraints allow it.
4. **Connected tools:** apps or services accessed through an API, plugin, local protocol, or another explicit integration, even when their full UI is not embedded.
5. **External native applications:** desktop apps that run in their own OS window when direct embedding is unavailable or unsuitable.

The goal is broad capability and modularity, not an inaccurate promise that literally every application can be embedded inside DVA. The workspace should make the best supported integration mode feel coherent.

### Panel behavior for app surfaces

Where technically supported, an app surface should participate in DVA's common workspace behavior:

- Open in a panel and coexist with other panel contents.
- Be split, resized, moved, grouped, or switched through tabs as the user chooses.
- Preserve relevant state when the workspace is saved and restored.
- Support multiple instances where the app's data and runtime model permit them.
- Respect the same content-area principles as other panels, including scrolling, pagination, and content-specific navigation.
- Communicate with DVA and other modules through explicit, documented interfaces rather than relying on hidden coupling.
- Keep app state and data identity separate from the panel's current size, position, or tab grouping.

Not every app must support every operation. The integration contract should declare which capabilities it supports, such as multiple instances, persistence, file access, drag-and-drop, or cross-panel messaging.

### Modularity and boundaries

DVA should make it possible to add or replace modules without redesigning the entire workspace. A module should have a defined entry point, supported lifecycle, clear data ownership, and an explicit way to communicate with DVA. The exact module API, discovery mechanism, permissions, and packaging strategy remain open design questions.

Security is part of the architecture. Embedded websites and external tools must not automatically gain unrestricted access to DVA's files, workspace data, or native commands. Access should be explicit and scoped. Arbitrary native desktop windows cannot be assumed to behave like React components, and some websites cannot be embedded because of their own policies or authentication constraints.

### Extension ecosystem and public API direction

DVA should support an extension ecosystem inspired by tools such as Obsidian, adapted to DVA's panel-first workspace. The goal is not merely to add optional buttons: extensions should be able to contribute useful capabilities and new ways to work with workspace content.

The intended extension model should allow, where relevant:

- **Panels and views:** add a new tool panel or an alternate view over existing content without replacing the underlying source of truth.
- **Commands and actions:** register discoverable actions that can be reached through DVA's command discovery and appropriate menus or context actions.
- **Content integrations:** add import/export handlers, supported content types, renderers, or converters.
- **Workspace-aware tools:** read or update workspace content through documented APIs, with clear ownership and explicit user-visible effects.
- **Shared capabilities:** expose narrowly scoped services that other extensions can use, so tools can compose instead of becoming isolated mini-apps.
- **Independent lifecycle:** install, enable, disable, update, configure, and remove extensions independently where the packaging model permits.

The File Finder and Sketch to Text are candidate proving grounds. The File Finder should be able to provide file search/navigation and send selected content into a panel through supported interfaces. Sketch to Text should be able to present a drawing surface and insert or export its text representation without needing privileged access to the entire workspace. They may ship bundled with DVA initially, but should exercise the same extension-facing contracts intended for third-party developers.

The core should own foundational responsibilities such as workspace state, panel layout, persistence, extension lifecycle, permissions, and stable API contracts. Specialized features should live in replaceable modules when that separation is practical. Avoid both extremes: making every tiny behavior an extension adds needless complexity, while embedding every tool directly in the core prevents the ecosystem from growing independently.

The API must state its supported capabilities and compatibility version. Extensions should declare the permissions and capabilities they need, and DVA should grant only the access required. A trusted-looking extension must not receive unrestricted filesystem, network, credential, or native-command access by default. Untrusted or incompatible extensions should fail safely and explain the problem clearly.

Do not assume every extension is a JavaScript plugin. Some integrations may be embedded web views, external processes, native applications, or remote services, each with different isolation, lifecycle, and security constraints. DVA should expose a coherent integration model without pretending these runtimes are interchangeable. Prioritize a small, documented API and validate it against DVA's own tools before promising broad third-party compatibility.

This is an architectural goal, not an implemented extension system. The exact API, packaging and distribution format, extension discovery/registry, signing or trust model, sandboxing, compatibility policy, and support for native or external-process extensions remain open decisions.

This is a long-term architectural goal, not a requirement to ship universal app hosting in the first prototype. Start with the panel abstraction and a small number of controlled module types, then validate the interface with our own apps before expanding compatibility.

## 13. Marks

A mark is anchored to a position in text and moves with that text. The anchor rule stays consistent so users can predict what happens when they move a passage.

Users can define their own mark syntax and choose what each mark does.

### Default mark types

| Mark | Default meaning |
|---|---|
| `//` | Inline comment |
| `@` | Query that opens a panel |
| `#` | Tag or declaration that can feed an index |
| `/` | Command |
| `*` | Flexible, user-defined mark |
| `()` | Aside or softer comment |
| `[]` | Reference |
| `\|` | Attribute or key-value structure |

Users can keep, remap, or extend these defaults.

### Citation and reference presentation

Citations and references can use the existing mark, annotation, and metadata model rather than requiring a separate copy of the text for each reading style. The citation's semantic association with its relevant text is stored in workspace metadata; the visible citation and its placement are presentation choices.

For example, a research passage may read naturally in Reading View while a citation such as `(Smith, 2026)` appears in a small contextual annotation beside the passage or in an associated reference panel. The reader can inspect the source without the citation interrupting the sentence. In Writing or Review View, the same citation can appear inline. A conventional research-paper export can render the inline citation and corresponding bibliography entry using the selected style.

- Keep the citation associated with the relevant text when the text is edited or rearranged, using the workspace's anchor and relationship rules.
- Let the user inspect the source without forcing the reading presentation to use the same layout as a conventional paper.
- Keep the semantic relationship in workspace JSON; changing its visual placement must not create a second citation record or detach it from its text.
- Treat reading, writing, review, and export as presentation modes over the same underlying material. Do not imply that the current prototype already implements these modes or automatic citation-style generation.

### Mark Index and navigation

Marks have their own **browsable index**, available as a workspace view or panel. It functions like an outline: users can inspect the marks collected from the relevant workspace scope and jump directly to the source location of a chosen mark.

- Selecting an index entry navigates to the source content and positions the relevant mark for inspection or editing.
- Index entries should identify the mark's type and provide enough context to distinguish nearby or similar marks.
- The index is a navigational view over existing marks, not a separate owner of the marked content. Editing, moving, or deleting source content follows the mark's underlying position and lifecycle rules.
- The index should respect DVA's global mark definitions while allowing useful grouping or filtering by mark type, source, or workspace scope where appropriate.
- The index itself should be available as a panel and participate in DVA's panel-first layout, so users can keep it beside the writing or other content they are navigating.
- If a source location is no longer available, the entry should make that state clear rather than jumping to an unrelated location.

The exact grouping, filtering, hierarchy, and whether the index is workspace-wide or scoped to a chosen document remain open UI decisions. The core requirement is that users can browse marks and jump to their locations without manually searching the text.

### Global mark definitions

Mark definitions and mark appearance settings are global.

The user's mark definitions apply throughout DVA, so a configured mark has the same meaning across panels.

Mark meaning and theme selection are separate concerns. A theme can affect the surrounding visual environment, but changing a theme does not redefine mark behavior.

### Mark rendering: established behavior

Everyday editing uses **Full view** by default.

Full view displays the complete mark syntax. Mark delimiters remain visible alongside their contents. They are not removed, hidden, or replaced merely because the cursor moves away.

The visual emphasis of delimiters changes according to context:

- When the cursor is inside a mark, its delimiters become prominent.
- When a selection touches a mark, its delimiters become prominent.
- When a selection spans multiple marks, each touched mark receives the appropriate emphasis.
- When the user works with surrounding text, unrelated delimiters can become subdued.
- The underlying text and mark structure remain unchanged by these visual transitions.

For example, `[color]` continues to display both brackets and its contents. The brackets may be emphasized or subdued, but they do not disappear.

### Custom appearance

Users can customize how each mark type appears through settings.

Appearance options use the visual treatments supported by DVA, potentially including color, weight, italics, underline, background, and other styles.

Defaults are sensible and editable. Users should not need to accept the author's preferred appearance as a permanent constraint.

The exact settings interface and complete list of supported treatments remain implementation questions.

### Commands

A mark's definition can bind it to an action. The default command syntax starts with `/`. Users can bind actions to other mark syntax.

An action can leave a mark inline, remove it, or leave a trace in history, depending on the configured behavior. For example, `/[setting: add more]` illustrates one possible way to express an append action with a reference. The rules for recognizing and triggering configured commands remain open.

### References

The default reference syntax uses `[]`. Users can define other ways to express a reference. References persist inline and can act as links to items. They may support collapsed presentations while retaining the underlying syntax in Full view.

Clicking a reference can navigate to its item.

Deleting a mark must not automatically delete content it previously referenced or appended. A reference is not an owner.

### View modes

Three transparency levels are retained:

- **Clean:** Prose-focused rendering with marks hidden from the reading presentation.
- **Markers:** Margin indicators for working with marks.
- **Full:** Complete mark syntax remains visible and can be inspected or edited.

These are alternative presentations of the same underlying content. Different tabs may use different view modes simultaneously.

Full is the everyday default. Clean and Markers remain optional views, not requirements for editing.

Text can also use either a scrollable, webpage-style presentation or a fixed, panel-sized presentation. Ordinary writing views avoid horizontal scrolling.

## 14. Aggregation

Aggregation appends content to an item. For example, a user can define `[setting: add world stuff]` to append the associated content to the end of the `setting` item and leave a reference at the mark's original position.

With the same inputs and options, the Append action has the same effect whether it comes from a mark, a menu, or a drag.

- The source text shows the reference.
- Following the reference navigates to the destination.
- The destination contains the appended content.
- Deleting the reference does not automatically delete the appended content.

The item is the aggregation. The mark is the reference.

Command triggering, duplicate handling, and undo behavior require prototype testing.

## 15. Iteration

An iteration creates another possibility without destroying the current one.

The intended interaction is:

1. The user invokes an iteration at a position.
2. An adjacent tab opens for the alternate version.
3. Both versions remain available for comparison.
4. The iteration can be revisited or cycled through without requiring elaborate setup.

Iteration is designed to feel inexpensive, closer to a keystroke than a project-management operation.

Export options may include inline iterations, separate versions, or both. Exact defaults remain open.

## 16. Branches, Possibility Space, and Status

A user can branch from any point without committing the main line to that alternative.

Not every branch belongs in the current story. It should not need to be discarded simply because it is not currently used.

DVA preserves possibility space, not just finished work.

Provisional statuses include:

- Canon
- Provisional
- Archived

Branch structure should be expressed by the relationship between pieces of work, rather than requiring a status for every branch.

An unused branch is not wasted work.

## 17. Naming

Naming is earned, not required.

Internal identifiers let DVA locate each item reliably. Human-readable names are optional annotations.

- IDs are required internally.
- Names may remain blank.
- A blank name must not be replaced with a timestamp pretending to be a name.
- Content remains findable through its contents and relationships.
- Users can name an item when a name becomes useful.

The first experience does not force a naming system onto new content.

## 18. Promotion

Promotion is not saving. The content already exists in the workspace and is autosaved there.

Three operations remain distinct:

| Operation | Purpose | Effect on original |
|---|---|---|
| Autosave | Preserve the working environment | Unchanged |
| Promote to file | Give an item its own file identity | Open item becomes file-backed |
| Export | Produce a separate `.txt` or `.md` file | Unchanged |

**Autosave preserves. Promotion transforms. Export duplicates.**

### Promotion to file

- Write the content to a file.
- Replace the embedded content representation with a file reference.
- Update tabs pointing to that item.
- Preserve the item's identity and working relationships where possible.

The intended user experience is simply: “I want this to be its own file now.”

### Promotion to workspace

A item can become a separate workspace file with the minimum structure needed to contain it.

This is a change of representation, not duplication. The original workspace no longer contains the promoted item as its own embedded content.

Exact creation and failure-handling behavior remains an implementation concern.

## 19. Context Layers

Long work accumulates structure over time. Provisional layers include:

- Text
- Characters
- World
- Relationships
- Events
- State
- Knowledge
- Threads
- Provenance

These layers emerge from marks and connections. DVA does not require users to declare all categories before writing.

One particularly useful distinction is knowledge versus truth: characters do not automatically know what the author knows.

## 20. Navigation, Not Memory

Local context is easy to summarize. Global narrative context may live many scenes earlier.

The workspace preserves progression, not merely current facts.

For example:

`Alice trusts Daniel → Daniel lies → Alice becomes suspicious → Alice discovers the lie → Alice distrusts Daniel`

The current state is a view over a progression. Earlier states and causal connections remain available.

Save history extends this principle to the workspace itself: not only the development of the writing, but earlier arrangements of the writing environment can be revisited.

## 21. The Writer's Workflow

The intended flow is:

`write → mark → connect → branch → iterate → compare → explore`

Every step is designed as a natural extension of writing. Structure is a byproduct, not a prerequisite.

## 22. Day One

The app opens to one empty panel and a faint contextual control layer.

No required template, category picker, or onboarding process interrupts the first act of writing.

The tool makes possible actions visible without making them mandatory.

## 23. The Control Layer

A contextual action list appears at the bottom of the workspace.

It reflects what is possible given the focused panel, cursor, selection, and open panels.

It changes as the user works and helps teach the application's grammar.

The control layer:

- Contains actions, not writing content.
- Is present by default at low opacity.
- Has user-controllable opacity, including fully hidden.
- Shows the actions most likely to be relevant rather than every available command.

Commands, marks, right-click menus, keyboard actions, and the control layer are alternate routes to the same underlying operations.

## 24. Search, Files, History, Git, and Settings

These are plain-named views that may overlap in purpose.

**Search:** Find files, marks, positions, content, tags, save states, and actions. Search is designed to support combinations of content and tags, such as finding content matching `card` and `game`, or combining tag filters like `tag:card` and `tag:game`. Exact query syntax remains open.

**Files:** An in-app folder explorer. Multiple folder panels may remain open. Drag-and-drop supports movement between panels. The file browser itself is an ordinary panel, not a special navigation layer that hides the real file structure. Users should be able to open files and supported metadata/configuration files as panels, and edit them in place when appropriate.

**File menu and contextual actions:** The File menu is the central place to discover workspace and file operations. For now, it contains the complete set of these operations without requiring permanent buttons for each one. Use clear, consistent names across the File menu, Files panel, and right-click menus. Right-click menus expose relevant contextual actions but do not replace the File menu. Working labels are **Open Workspace…**, **Save Workspace**, **Save Workspace As…**, **Open File…**, and **Show Workspace Location**. These labels distinguish loading/saving the whole workspace JSON from opening an ordinary file. Preserve all existing keyboard shortcuts, including Ctrl/Cmd+S, Ctrl/Cmd+F, and Ctrl/Cmd+N. Do not add shortcuts for these new operations or other features unless the user explicitly requests them.

**External drag-and-drop:** Dropping a supported external file into the workspace opens it in a new panel or tab according to the visible placement preview, without unexpectedly replacing existing content. Intended future file types include text files, images, PDFs, and other supported files or content from external applications. A drop onto the Files panel is a file-management interaction rather than an instruction to open the item in the workspace; exact copy/move behavior remains open. Actual support depends on file type, integration, and security constraints.

**Inspectable Workspace and App Data:** The workspace structure should be visible from within DVA. Users can open the workspace JSON, app/module configuration JSON, indexes, and relevant metadata as panels alongside the content they describe. Where a file or data object is editable, users should be able to edit it directly and see the effects reflected in the workspace, subject to validation and clear error handling. A readable property editor and a raw JSON/text view may both be offered over the same underlying data; they must not become competing sources of truth.

**Drag-to-Append:** Select text in an open document and drag that selection onto a file in the file finder. Dropping onto a file appends the selected text to the end of the destination by default. The destination does not need to be opened first, and the source document remains available. This supports sorting rough notes into established files without tab juggling or manual copy-and-paste.

The operation should be undoable and make it clear whether the text is being moved or copied. Avoid forcing a destination-location dialog: appending is the simple default, and the user can reorganize the destination later. The exact move/copy gesture remains to be finalized.

**Mark Index Panel:** A dedicated panel gathers marks from the current workspace into a navigable index. It helps users find and browse marked content without searching every document manually. Selecting an index entry takes the user to its mark in the source text. The index derives its entries from marks. Mark types such as `#` declarations can contribute entries. Grouping, filters, and presentation remain open design details.

**Save History:** Browse earlier workspace snapshots, inspect their contents and metadata, compare versions, and restore a previous state deliberately.

**Git:** An optional version-control interface for users who want commits, branches, diffs, remotes, and related operations.

**Settings:** Preferences, themes, mark definitions, mark appearance, and other configurable behavior.

Everyday history must not require the user to understand Git.

## 25. Settings and Themes

Settings and themes are related but distinct.

### Settings scope

- System-wide settings: defaults and preferences across DVA, stored separately.
- Workspace settings: preferences specific to a workspace, stored in its JSON.
- Panel or tab settings: preferences specific to a panel or tab, stored with its definition where appropriate.

### Theme scope

Themes can be selected or overridden at three levels:

`System-wide theme → Workspace theme → Panel theme`

A panel inherits from its workspace, which inherits from the system-wide default unless an override is selected.

Theme availability and theme selection are separate. System-wide settings define which themes are available, while workspace and panel settings determine which theme is active.

### Global mark settings

Global settings govern mark definitions and appearance across all panels.

Themes do not silently overwrite explicit mark-style preferences. The precise precedence rules between theme defaults and explicit style settings should be defined before implementation.

Non-theme settings inheritance remains an open question. The default assumption is that mark definitions and appearance remain global regardless of that future decision.

## 26. Save History and Version Control

### Purpose

Save history preserves the development of a workspace and makes earlier states easy to find and use.

The user should be able to:

- Inspect previous workspace states.
- Revisit an earlier version.
- Compare current and past work.
- Open an earlier state in another panel.
- Continue developing from an earlier state.
- Restore a previous state intentionally.
- Attach their own context to saved states.

The design requirement is the user experience, not a specific storage mechanism.

### Automatic snapshots

DVA creates history snapshots automatically. Normal writing does not require the user to remember to save a named version.

Autosave and save history are related but distinct:

- **Autosave** preserves the latest working state and supports recovery.
- **Save history** preserves earlier states so the user can revisit, compare, and restore them.

A rapidly changing working state must not make all earlier states indistinguishable or inaccessible.

Snapshot frequency, deduplication, retention, and storage costs require implementation testing.

### Optional names, flags, and tags

A user may annotate a snapshot with:

- **Name:** A human-readable label, such as `Before rewriting the ending`.
- **Flags:** Lightweight markers for states worth revisiting or distinguishing.
- **Tags:** User-defined metadata for searching, filtering, and organizing history.

These annotations are optional. Automatic snapshots remain useful even when unnamed and untagged.

Save states have their own metadata. This is another layer of the same general DVA principle: the application uses structure to make work navigable without requiring users to organize everything in advance.

**A snapshot records what the workspace was. Its metadata records what that snapshot means to the user.**

Changing a snapshot's name, flags, or tags must not silently change the content recorded in the snapshot.

The exact flag model and tagging interface remain open.

### Browsing and comparison

The user sees a plain-named Save History view containing browsable snapshots.

Selecting a snapshot allows inspection or preview without replacing the current workspace.

The user can open a past state in another panel and compare it with current work. This should feel like opening another view, not checking out an old commit.

The interface clearly distinguishes the current state from the state being inspected.

### Restore

Restoring a snapshot is a deliberate operation.

Before restoration, DVA preserves the current state so that the user does not accidentally destroy the work they were doing.

Inspection and comparison must not implicitly restore or replace the current workspace.

Exact confirmation and recovery behavior should be established through usability testing.

### Git is optional

Git is an additional version-control capability, not a requirement for ordinary workspace history.

DVA's everyday history interface does not force users to think in terms of commits, branches, staging, or working trees.

For users who choose to use Git, an advanced interface may expose those concepts directly.

Workspace history and versioning of standalone files are separate concerns. A file can use Git when it lives in a repository, while workspace history should remain useful without Git.

The design does not yet choose whether history snapshots are stored as separate JSON files, in a companion folder, through Git, or through a combination of mechanisms.

### Branching from history

Opening an old state for inspection does not change the current state.

Developing from an earlier state should create a distinguishable continuation or alternative rather than silently overwriting the current version. The exact data model and interaction for this remain open.

This preserves DVA's broader principle: alternate possibilities should remain available without forcing the user to choose a single canonical path too early.

### Workspace location

The workspace lives at a user-chosen location, with a convenient default. Choosing where the workspace is stored should not force the user to choose how history works.

### Recovery

Automatic crash recovery is a separate responsibility from browsing history. It preserves recent work even if the user has not created a named save.

The relationship between recovery checkpoints and user-visible snapshots must be designed so that recovery remains reliable without flooding the history interface with confusing entries.

## 27. Autosave

Autosave preserves the current working state without requiring explicit user action.

Intended save triggers include:

- A short periodic timer, initially proposed at five seconds.
- Loss of focus or window blur.
- Explicit save.
- Workspace close or application quit.

The implementation must handle unsaved changes and write failures safely.

Expected destinations:

- Embedded content → workspace JSON.
- File-backed content → its file on disk.
- Layout, cursor, and scroll state → workspace JSON.
- System-wide settings → settings file.
- Workspace-specific settings → workspace JSON.
- Historical snapshots and their annotations → the selected history-storage mechanism.

The five-second interval is a starting value, not a verified guarantee. Crash-loss bounds must be tested in the actual implementation.

## 28. Export

Export is non-destructive duplication into a new file.

It does not replace the original item or change its identity.

### Export formats

**Clean:** Marks are stripped to produce prose-focused output.

**Full:** Marks remain inline as literal text, readable and searchable.

**Structured:** Content can be exported with companion data for comments, iterations, or metadata.

**Citation-aware views and export:** Citation metadata can remain attached to its relevant text while different views present it differently. Reading View may move the visible citation into a contextual annotation or reference panel to preserve prose flow; Writing or Review View may display it inline; conventional-paper export may render inline citations and a bibliography in the selected citation style. The chosen presentation must not change the underlying citation relationship. Citation-style support, bibliography generation, and the exact view controls remain design details to validate before implementation.

**HTML publication:** Render the workspace itself as a browser-readable publication. The export should preserve the author's panel arrangement, navigation, and supported links/relationships so the workspace can be the work, rather than forcing the author to rebuild it as a conventional document. Recipients should be able to open and explore the published result in an ordinary browser without installing DVA. The default publication is read-only but interactive for navigation; editing published copies and synchronizing edits back to DVA are separate capabilities, not implied by HTML export.

HTML output may be a single self-contained file when practical, or a folder/package containing HTML, assets, and data when that is more reliable for the workspace's size or linked resources. Do not promise that every workspace can be represented faithfully in one file. Unsupported content and external references must be handled explicitly rather than silently omitted or broken.

### Metadata and export profiles

Workspace JSON remains the authoritative source for workspace-owned DVA metadata, marks, comments, and relationships. Explicitly authored standalone file properties are file-owned as clarified in version 0.13.0. When saving or exporting a standalone text file, DVA may serialize supported metadata and marks into that file as a portable copy, such as YAML front matter in Markdown. This copy does not become a second authoritative source.

- Opening or adding an existing file should not silently rewrite it merely to insert metadata.
- Saving a file with DVA metadata embedding enabled, or choosing an export profile that includes metadata, may write the supported representation into the output file.
- Export profiles can include or omit marks and metadata, allowing full/structured output as well as clean text intended for readers or other tools.
- Formats without a suitable in-file convention, such as ordinary `.txt`, need an explicit format choice or a companion metadata file if metadata must travel separately from the clean text.
- If a file's embedded metadata is edited outside DVA, reconciliation with the workspace JSON needs an explicit conflict policy; DVA must not silently overwrite either version without a defined rule.

Iteration output may be inline, separated, omitted from the main text, or presented in both forms.

The user chooses the output. Defaults can evolve from observed use. Publishing profiles should be reusable so a creator can generate different reader experiences from the same workspace without rebuilding it.

An exported file behaves like any other file. It can be opened, edited, referenced, versioned, and exported again.

## 29. Cross-Workspace Opening

Users can open content from another workspace without abandoning the current one.

The intended flow is to find an item, open it in the current workspace, then reference, compare, or develop it there.

Exact handling of external file references and workspace ownership remains an implementation question.

## 30. Related Context

Links and tags are distinct but related.

Links point to other items. Tags label or group material. Metadata records these connections and properties.

Connections may exist at inline, item, or workspace scope. Their visibility is independently configurable.

Users can create links and tags through inline marks, selection actions, or context menus.

Selecting or clicking a line can temporarily surface related panels. The user can pin those panels, add them permanently, or enable a mode that keeps them open.

A Related Context view brings together material that works together without necessarily belonging to the same document or category.

For example, two stories may share a universe; a lore entry explains technology in one story; a character's discovery in another changes how that technology is understood. These connections remain outside the prose unless the user chooses to show them.

## 31. Workspace JSON Schema

The following conceptual schema illustrates a panel that uses tabs.

```json
{
  "version": "0.2.0",
  "workspace": {
    "id": "ws-example",
    "name": "",
    "created": "2026-10-20T12:00:00Z",
    "modified": "2026-10-20T12:05:00Z"
  },
  "windows": [
    {
      "id": "win-1",
      "panels": ["panel-1"],
      "activePanel": "panel-1",
      "layout": "single"
    }
  ],
  "panels": [
    {
      "id": "panel-1",
      "tabs": ["tab-1"],
      "activeTab": "tab-1"
    }
  ],
  "tabs": [
    {
      "id": "tab-1",
      "item": {
        "kind": "embeddedContent",
        "id": "embedded-main"
      },
      "view": "full",
      "scroll": "vertical",
      "cursor": {
        "line": 1,
        "col": 1
      },
      "scrollTop": 0,
      "themeOverride": null
    }
  ],
  "files": [],
  "embeddedContent": [
    {
      "id": "embedded-main",
      "name": "",
      "content": "Begin writing here.",
      "created": "2026-10-20T12:00:00Z",
      "modified": "2026-10-20T12:05:00Z",
      "tags": [],
      "links": []
    }
  ],
  "settings": {
    "theme": null,
    "themeOverrides": null,
    "workspaceOverrides": null
  }
}
```

### Inspectability and direct editing

The workspace JSON is not an inaccessible implementation detail. It is part of the inspectable workspace model and may be opened as a panel beside the workspace it describes. The same principle applies to app/module JSON, supported configuration files, indexes, and metadata that users are permitted to edit.

- Provide a direct route from a panel or file entry to the underlying file or data representation.
- Make it clear which file or data object is being viewed or edited, and whether changes are saved.
- Validate structured edits before applying them; malformed JSON or invalid references should produce actionable feedback rather than silently corrupting the workspace.
- Changes made through a friendly UI and changes made through the raw representation must resolve to the same underlying data. Avoid separate shadow copies that drift apart.
- Keep a safe recovery path for invalid edits, such as retaining the last valid workspace state or offering an explicit revert.
- Do not expose secrets, credentials, or privileged runtime internals simply because a JSON/configuration panel exists. Inspectability applies to user-owned workspace data and explicitly permitted configuration.

The goal is one visible layer of abstraction: users can work through a purpose-built view when that is convenient, but can inspect the real files, metadata, and configuration without having to discover hidden storage layers or leave the workspace.

### Schema notes

- `embeddedContent[]` contains inline content.
- `files[]` contains references to external files.
- `tabs[].item` identifies an embedded, file, or view.
- `tabs[].themeOverride` can select a tab-specific theme.
- Names may remain blank.
- System-wide settings live separately.
- Global settings store mark definitions and appearance preferences.
- Workspace history does not need to be embedded as a `history[]` array. It may live in a separate storage structure.
- Snapshot annotations must be associated reliably with the snapshots they describe, regardless of the storage mechanism.

The schema will need versioning, validation, and migration rules as the app evolves. Flexibility does not remove the need for a consistent structure.

## 32. Three Formats

| Format | Purpose |
|---|---|
| Workspace JSON | Continuing the work and preserving the working environment |
| Exported manuscript | Reading or sharing the work |
| Save history | Inspecting, comparing, and managing earlier working states |

These formats serve different needs without competing to become the single representation of everything.

## 33. Current Design Goals

The intended design supports:

- Multiple splits, tabs, panels, and windows.
- A multi-purpose workspace that can host supported app views and connected tools alongside writing and documents.
- Distinct integration modes for native DVA panels, embedded web content, integrated tools, and external native applications.
- App surfaces that participate in tabbing, splitting, resizing, and restoration where technically supported.
- Persistent side-by-side access to source and destination files.
- Dragging selected text onto a file to append it to the destination.
- A dedicated, navigable Mark Index Panel.
- The same item open in multiple tabs.
- Browser-style tab tear-off and reintegration.
- Content that exists without file identity.
- Generic saving without forced naming.
- A writing-first workspace model.
- Inline marks that create structure.
- Aggregation through references and appending.
- Commands distinct from persistent references.
- Autosave and recovery.
- Browsable save history independent of Git.
- Optional snapshot names, flags, and tags.
- Opening and comparing older snapshots without replacing current work.
- Deliberate restoration with current-state preservation.
- Optional Git integration.
- Non-destructive export.
- Links and tags at multiple scopes.
- Related Context views.
- Globally consistent mark definitions and appearance.
- Customizable mark rendering with persistent visible delimiters in Full view.

These are design goals, not a claim that each has been implemented or verified.

## 34. Open Questions for Future Refinement

### Marks and writing

- How DVA recognizes user-defined mark syntax and when action marks trigger.
- Exact behavior of combined command and reference syntax.
- Undo behavior for commands, references, and appended content.
- How mark styles are configured and previewed.
- Which visual treatments are supported.
- How Clean and Markers views interact with the Full-view editing behavior.

### Layout and navigation

- Exact split and tab interaction details beyond the established pointer-directed placement preview.
- How a placement preview should resolve edge cases when the workspace is crowded or has no obvious free area.
- Default behavior when opening an item from the file finder while another item is active.
- Copy/move semantics and undo for dropping files into the Files panel; separately, the established drag-to-append text operation still needs clear move-versus-copy behavior and undo.
- Mark Index Panel grouping, filters, sorting, and navigation behavior.
- How cross-workspace content is opened and referenced.
- Folder explorer operations.
- Search result presentation and filtering.
- How transient related panels appear and disappear.


### Save history

- Snapshot storage mechanism.
- Snapshot frequency, deduplication, and retention.
- How named saves, flags, and tags appear in the interface.
- Whether flags have predefined meanings or are entirely user-defined.
- How snapshot annotations are stored and migrated.
- How an older snapshot becomes a new continuation.
- How to distinguish automatic recovery points from browsable history.
- How large workspaces and external files are represented in snapshots.
- How the interface communicates current state versus historical inspection.

### Settings and themes

- Exact precedence between theme defaults and explicit global mark styles.
- Which non-theme settings, if any, should inherit across scopes.
- Theme file format and discovery behavior.
- Exact settings editor and JSON editing experience.

These questions remain open intentionally. Decisions follow discussion, prototypes, and evidence rather than speculation.

## 35. Design Vocabulary

| Term | Meaning |
|---|---|
| Workspace | The container for working state and content, represented by JSON |
| Window | Operating-system window containing panels |
| Panel | Movable, resizable region that shows an item directly or groups items in tabs |
| Tab | View of an item with its own navigation state |
| Open item | Content or tool view displayed in a panel |
| Embedded content | Writing stored directly inside workspace JSON by default |
| File | Content stored separately on disk, such as a text file, image, or PDF |
| Workspace File | JSON file that stores the DVA workspace and its working state |
| Files | In-app folder explorer panel |
| File menu | Central menu for discovering workspace and file operations |
| View | A presentation or tool operating on content |
| Mark | A text-anchored structure whose definition supplies its syntax and behavior |
| Command | A mark that triggers an action |
| Reference | A persistent mark pointing to an item |
| Aggregation | Appending content to an item |
| Promotion | Moving embedded content into its own file or workspace |
| Export | Non-destructive duplication into a new file |
| Controls | Contextual action layer |
| Save history | Automatic, browsable snapshots of workspace states |
| Snapshot | A preserved historical workspace state |
| Snapshot metadata | Optional name, flags, and tags associated with a snapshot |
| Restore | Deliberately replacing the current working state with an earlier snapshot after preserving the current state |
| Git | Optional version-control integration |
| Settings | Preferences scoped to system, workspace, or panel as appropriate |
| Theme | Visual treatment inherited from system to workspace to panel |
| Link | A connection to another piece of content or tool view |
| Tag | A label or grouping |
| Related Context | A view over connected material across documents |
| App surface | A supported app or tool view displayed in or associated with a workspace panel |
| Integrated tool | An external service or app that communicates with DVA through an explicit integration |

## 36. Inline Queries (`@`)

`@` is the default mark for an inline query. It provides a way to consult an external model from inside the text.

Intended behavior:

1. Type the configured query mark followed by a question or prompt.
2. A panel opens beside the text.
3. The response appears in its own panel.
4. The user may copy, reference, develop, ignore, or delete the response.

The response is a suggestion, not canon. Nothing writes into canonical content automatically.

The query and response are stored as workspace content and autosaved like other embedded material.

The model provider and configuration are implementation details. If no model is configured, the query mark can still open an empty panel for manual use.

External responses must remain visible, attributable, and rejectable.

## 37. The Thesis, Restated

Structure is a byproduct of writing, not a prerequisite.

New writing lives inside the workspace by default. A separate file is optional.

The center is the continuity of the creative process. The user starts writing, notices something, branches it, connects it, compares it, or develops it elsewhere. DVA supports those actions without requiring the user to stop and decide how everything must be filed, named, or classified.

History is part of that continuity. Earlier work remains available to inspect and develop. Names, flags, and tags help the user find meaningful states without requiring manual save management.

Git may provide additional power, but ordinary writing history does not depend on understanding version-control machinery.

The app is the app is the app: content, structure, navigation, and history use consistent concepts wherever possible.

DVA doesn't need to persuade writers to adopt a new philosophy of file management. It needs to make writing easier.

**Everything else is implementation.**

---

## 38. AI Testing, Evidence, and Stop Gates

Testing is required development work, not an optional final review. AI must run the available tests for each implementation candidate and record what actually happened.

### Required stop gates

1. **Before implementation:** identify the last accepted baseline, define observable acceptance checks, and confirm the change is scoped.
2. **After implementation:** inspect the diff and run available formatting, type-checking, linting, and unit/integration tests.
3. **Runtime gate:** run the app where the environment permits and test the relevant user flows, including persistence and recovery where applicable.
4. **Acceptance gate:** compare results against each required acceptance check. Any failure, skipped required check, or unverified critical behavior blocks acceptance.
5. **After repair:** rerun the failed check and the relevant regression suite. Do not treat a code edit as proof of a fix.
6. **Before recording acceptance:** verify the diff, record exact commands and outcomes, and update the latest test record and maintenance document only with supported results.

### AI test execution rules

- Run tests rather than merely suggesting tests or writing a test plan.
- Record exact commands, environment, commit or candidate identity, pass/fail status, and relevant output.
- Separate automated results from manual/runtime checks.
- Clearly label tests that could not be run and why. Never describe an unrun or skipped test as passed.
- If a required check fails, stop feature expansion, report the failure, and repair or ask for a decision if the cause is ambiguous.
- Preserve the last accepted version and keep candidate changes recoverable.
- A passing test suite does not prove untested behavior; list coverage gaps and remaining risks.

### Test record

Maintain one current DVA test record describing the most recent test run: [DVA Test Record](DVA-Test-Record.md). Update it after actual test execution. It must state explicitly when no tests have yet been run. The record is evidence of a run, not a substitute for executable tests.

These gates apply to the initial vertical slice and later changes. They are intended to prevent the project from accumulating features on top of an unverified foundation.

## 39. Design References

**Intelligence augmentation:** [Douglas Engelbart, Augmenting Human Intellect: A Conceptual Framework (1962)](https://www.dougengelbart.org/content/view/138/) — Sections II-A, II-C-5 and IV provide foundational research for an integrated, human-directed working environment, flexible representations, iterative exploration and incremental improvements. Evaluate DVA's linked views, editable documents and reversible interactions by whether they improve understanding and reduce the effort of restructuring work. This is prior art, not an additional implementation requirement.

**Contemporary workflow research:** [Clief Notes](https://www.skool.com/cliefnotes/about) — public description of file-based AI workflows, reusable prompts and durable working structures. Investigate concrete examples for portable, human-readable workspace content without treating folders as the only interaction model. Lessons and effectiveness claims remain unverified.

Use these references to identify a pattern worth trying and a workflow that can show whether it fits DVA.

For the main design direction, start with the story-note example and the sources that inform the workspace, component behavior, authoring, and browser output. [YAML-authored interactive documents](#yaml-authored-interactive-documents) · [Prior art for an all-in-one workspace](#prior-art-for-an-all-in-one-workspace)

- **Learnable interaction and interface flow.** Observe whether a writer can discover an action through the Control Layer, use it in a new context, and predict the result. Consult the foundational sources on attention, learnability, and arranging an environment people work in. [The Humane Interface](https://www.informit.com/store/humane-interface-new-directions-for-designing-interactive-9780201379372) · [A Pattern Language](https://christopher-alexander-ces-archive.org/book/a-pattern-language/) · [Foundational interface references](#version-0141-change-summary) · [Learn-through-use and contextual assistance](#version-0150-change-summary)
- **Malleable tools and representations.** Follow a real note as it becomes structured material, an inspectable view, or a reusable tool. Use Dynamicland and the live-system references to explore what the user can inspect, change, and reuse at each stage. [Dynamicland research agenda archive](https://dynamicland.org/archive/2014/Research_agenda?category=Posters_2014) · [Live environments and interactive representations](#additional-prior-art-and-research-leads)
- **Panel layout and session continuity.** Compare splitting, moving, and returning to working surfaces. In a DVA prototype, reopen a workspace with the same item visible in two panels and check each view's position and focus. [Zed features](https://zed.dev/features) · [tmux usage](https://github.com/tmux/tmux/wiki/Getting-Started) · [DVA layout](#9-windows-panels-and-tabs)
- **Marks, citations, and annotations.** Study how an editor maps positions through edits and how an external annotation can describe its target by position or by quoted text and surrounding context. Test moving a marked passage, selecting repeated text, and reopening a source that has changed. Keep mark syntax configurable in those tests. [ProseMirror transforms](https://github.com/ProseMirror/prosemirror-transform) · [W3C Web Annotation selectors](https://www.w3.org/TR/annotation-model/#selectors) · [DVA marks](#13-marks)
- **Actions and extensions.** Use context-sensitive commands and extension registration as precedents. Try the same append through a configured mark, menu, and drag with the same input and destination. Check the result, undo, and when each route is offered. [VS Code command contexts](https://code.visualstudio.com/api/references/when-clause-contexts) · [Obsidian plugin example](https://docs.obsidian.md/Plugins/Getting%20started/Build%20a%20plugin) · [DVA aggregation](#14-aggregation)
- **Properties, inspection, and publishing.** Use one document to test raw source, an inspector, and rendered output. Check which file owns each property, whether a targeted edit preserves unrelated fields, and which properties appear in export. [Property, schema, and publishing tools](#prior-art-for-further-investigation) · [DVA export](#28-export)
- **Local ownership and recovery.** Test saving and reopening work, inspecting the underlying file, and recovering after an interrupted write. Use local-first principles to guide choices about ownership and portability, and the Tauri references to evaluate filesystem access. [Local-first software](https://www.inkandswitch.com/essay/local-first/) · [DVA persistence and platform references](#file-lifecycle-and-recovery-contract) · [DVA save history](#26-save-history-and-version-control)
- **Related prototypes.** Consult the existing notes on File Finder, Sketch to Text, the reusable inspector, Git Visual, and the other related projects when a DVA design could reuse a tested interaction or capability. [Composition and related experiments](#human-readable-qualities-and-on-demand-composition) · [Stack and Git Visual](#technology-stack) · [Extension proving grounds](#extension-ecosystem-and-public-api-direction)

End of document.
