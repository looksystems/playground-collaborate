# Research: Document Editing (real-time collaborative artefacts)

Topic owner: collaborate epic
Date: 2026-06-06
Scope: Real-time collaborative editing of product-development artefacts — markdown, HTML, Mermaid diagrams and similar static files — with inline comments and live version history. This is the CRDT / OT problem space. Tightly coupled to the separate **versioning-and-git** concern at the seam where live edits become committed history.

---

## Overview

The product needs Google-Docs-style co-editing over artefacts that ultimately live as plain-text files (markdown, HTML, Mermaid `.mmd`). Two hard sub-problems:

1. **Real-time convergence** — multiple users editing the same document concurrently must converge to the same state without clobbering each other, ideally with offline tolerance.
2. **The git seam** — those live edits must periodically crystallise into discrete, human-meaningful git commits. Live editing state (a CRDT/OT log) and git history (a DAG of immutable text snapshots with authorship and messages) are fundamentally different data models. Reconciling them is the highest-risk part of this topic and is where most bespoke work will land.

Around these sit four supporting concerns: rich-text mapping (how a WYSIWYG/structured editor maps onto markdown/HTML/Mermaid), inline comments anchored to moving text, live version history/snapshots, and the sync-backend's persistence/scaling/auth/presence story.

The dominant, lowest-risk technology choice in 2025-2026 is the **Yjs + ProseMirror/Tiptap + Hocuspocus (or y-sweet)** stack. The main strategic decision is *not* which CRDT library — it is **how much of the collaboration backend to build vs. buy**, and **how to design the live-edit-to-git boundary**.

---

## Approach landscape

### CRDT vs Operational Transform (OT)

The conflict-resolution logic lives in different layers: in OT it lives in the transport/transform layer and assumes a **central server that owns operation ordering**; in a CRDT the logic lives in the data type itself, so operations carry enough metadata (unique IDs, causal info, tombstones) to merge in **any order**, enabling offline editing, P2P sync, and multi-region writes without a single ordering authority. ([systemdesignsandbox](https://www.systemdesignsandbox.com/learn/ot-vs-crdt), [tiny.cloud](https://www.tiny.cloud/blog/real-time-collaboration-ot-vs-crdt/))

Tradeoffs:

- **Metadata / tombstone growth.** CRDT operations carry more identifiers and *tombstones* (deleted characters are marked, not removed), so text CRDTs can grow unbounded and need compaction. Undo/redo chains add more metadata bloat — Automerge caps undo history at ~100 ops to bound growth. ([systemdesignsandbox](https://www.systemdesignsandbox.com/learn/ot-vs-crdt))
- **Causal ordering needs a central authority.** A pointed critique ("Why we don't use Yjs") argues that CRDTs *by definition* cannot give true causal ordering without a central authority, that rich-text CRDTs are still "an open research problem" with an impedance mismatch between the editor's transaction model and the CRDT's XML-tree model, and that automatic reconciliation produces surprising results in edge cases (e.g. concurrent substitution + deletion). Their recommended alternative is **server-centric version-based rebasing** (clients submit changes tagged with last-seen version; server or client rebases on mismatch) — closer to `prosemirror-collab` than to a CRDT. ([lobste.rs](https://lobste.rs/s/jh5ljk/lies_i_was_told_about_collaborative))
- **OT's weakness** is undo complexity (undoing your op can invalidate transforms applied to others' ops — Google Docs models undo as a *new inverse operation*) and the requirement of an always-available authoritative server (no clean offline/P2P story).
- **Hybrid in the wild.** Notion is reported to use CRDT for block *structure* and OT for text *within* blocks, to retain fine-grained undo control. ([systemdesignsandbox](https://www.systemdesignsandbox.com/learn/ot-vs-crdt))

**Bottom line:** For a centrally-hosted SaaS workspace, OT-style server rebasing is defensible and avoids tombstone/history-model pain. But the *ecosystem* — editor bindings, presence, providers, persistence adapters — is overwhelmingly built around the Yjs CRDT, so picking CRDT buys you a huge amount of off-the-shelf machinery. The pragmatic call is CRDT (Yjs) for the realtime layer, with the central server still acting as the authoritative persistence/snapshot point.

### The named reference stack: Yjs + Tiptap + Hocuspocus

These three are designed to fit together and are all MIT-licensed.

- **Yjs** — the CRDT engine (~920K weekly npm downloads, ~17K stars; the production default). Fastest mainstream JS CRDT, smallest footprint (~18 kB min+gz, no WASM), and by far the largest ecosystem of editor bindings and provider/storage adapters. Provides shared types (`Y.Doc`, `Y.XmlFragment`, `Y.Map`, `Y.Array`, `Y.Text`), the **Awareness** protocol for presence, **RelativePosition** for stable anchors, and **snapshots** for history. ([github.com/yjs/yjs](https://github.com/yjs/yjs), [pkgpulse](https://www.pkgpulse.com/guides/yjs-vs-automerge-vs-loro-crdt-libraries-2026))
- **Tiptap Collaboration extension** — wires a ProseMirror/Tiptap editor to a `Y.Doc`. Bridges ProseMirror's linear transaction model to Yjs's `Y.XmlFragment` via `@tiptap/y-tiptap`'s `ySyncPlugin`; provides collaborative undo/redo and `CollaborationCaret` (presence cursors over the Awareness protocol). Crucially it solves ProseMirror position-mapping under remote changes via `CollaborationMappablePosition`. ([tiptap.dev/docs/collaboration](https://tiptap.dev/docs/collaboration/getting-started/overview), [tiptap.dev/docs/editor/extensions/.../collaboration](https://tiptap.dev/docs/editor/extensions/functionality/collaboration))
- **Hocuspocus** — the official Yjs WebSocket backend from the Tiptap authors (Ueberdosis). MIT, mature and actively maintained (v4.x in 2026). Modular extensions: **Database** (bring-your-own persistence), **SQLite/S3/Redis** persistence, **Redis** for horizontal scaling, webhooks, and auth hooks. The `TiptapCollabProvider`/`HocuspocusProvider` connects the local `Y.Doc` to the server. ([github.com/ueberdosis/hocuspocus](https://github.com/ueberdosis/hocuspocus), [tiptap.dev/docs/hocuspocus](https://tiptap.dev/docs/hocuspocus/getting-started/overview))

**How they fit:** Tiptap (editor) holds a `Y.Doc`; the Collaboration extension keeps editor state and `Y.Doc` in sync; `HocuspocusProvider` syncs that `Y.Doc` over WebSocket to Hocuspocus; Hocuspocus broadcasts updates to other clients (via Redis pub/sub when multi-instance) and persists via a Database extension.

**Commercial caveat — important.** Hocuspocus (self-host) is MIT and free. But several "Google-Docs-feel" features — **Comments**, **document history**, and managed scaling — are positioned by Tiptap as part of their **paid Collaboration / Documents Platform** (cloud or Enterprise on-prem). Public pricing runs ~$49/mo (500 docs) to ~$999/mo (50K docs); advanced collaboration features "require managed documents" in Tiptap Platform or an Enterprise deployment. The open-source primitives exist (RelativePosition anchoring, snapshots), so comments and history *can* be built on raw Yjs + Hocuspocus, but you are then re-implementing what Tiptap sells. This buy-vs-build line is a key budget decision. ([tiptap.dev/pricing](https://tiptap.dev/pricing), [tiptap.dev/docs/comments](https://tiptap.dev/docs/comments/getting-started/overview))

### Alternatives worth considering

**CRDT engines:**
- **Automerge** (~85K weekly downloads) — the standout for **git-like history**: change-based architecture with fork/branch/merge, built-in history browsing and change attribution. Downsides: large bundle (~320 kB), slower, and only **alpha** Tiptap/ProseMirror support (`@automerge/prosemirror`). Its history model is directly relevant to the git seam, but ecosystem immaturity for rich text is a real risk. ([pkgpulse](https://www.pkgpulse.com/guides/yjs-vs-automerge-vs-loro-crdt-libraries-2026))
- **Loro** (~12K downloads) — fastest in benchmarks (Fugue algorithm, provably maximal non-interleaving; 2-5x smaller encoded docs, e.g. ~68 kB vs Yjs ~160 kB on the 260K-char trace) and offers snapshot-based versioning. But ecosystem is early-stage (basic ProseMirror binding, manual WebSocket wiring) and multiple sources call it not yet production-ready for this use case. One to watch, not to bet on now. ([loro.dev/docs/performance](https://loro.dev/docs/performance), [pkgpulse](https://www.pkgpulse.com/guides/yjs-vs-automerge-vs-loro-crdt-libraries-2026))

**Sync backends / "Yjs-as-a-service":**
- **y-sweet** (Jamsocket) — open-source Rust Yjs sync server with **built-in S3 persistence**, horizontal scaling via a session-backend model, presence/cursors. Self-host or run on Jamsocket. A strong, simpler alternative to Hocuspocus when S3-backed durability and Rust performance are attractive and you don't need Tiptap's commercial comments/history. ([github.com/jamsocket/y-sweet](https://github.com/jamsocket/y-sweet), [docs.jamsocket.com/y-sweet](https://docs.jamsocket.com/y-sweet))
- **Liveblocks** — commercial, fully-managed Yjs sync engine with permanent per-room storage, presence, and prebuilt comments/UI. Fastest path to a polished product; vendor lock-in and per-seat/usage cost are the tradeoffs. ([liveblocks.io/blog/introducing-liveblocks-yjs](https://liveblocks.io/blog/introducing-liveblocks-yjs))
- **ElectricSQL** — Postgres-centric sync; their own docs frame Yjs/CRDT as complementary rather than competing (their demo syncs a Yjs doc over HTTP/Durable Streams while app data syncs via Electric). Relevant if the broader app already standardises on Electric for data sync. ([electric-sql.com/docs/reference/alternatives](https://electric-sql.com/docs/reference/alternatives))

**Editors:** ProseMirror (the foundation; Tiptap is a friendlier wrapper), Lexical (Meta; Yjs binding exists), Slate (`slate-yjs`), CodeMirror/Monaco (for code/raw-markdown modes; both have Yjs bindings). For a markdown/HTML/Mermaid workspace, **Tiptap (ProseMirror)** is the natural primary editor with a CodeMirror "raw/source" mode as a secondary.

### Mapping markdown / HTML / Mermaid onto the stack

- **Markdown** — Tiptap's Markdown extension is bidirectional: parse markdown → ProseMirror JSON and serialize back via `getMarkdown()`; custom serializers handle nested lists/code-block indentation. The canonical on-disk artefact is markdown; the *live* edited state is the `Y.Doc` (ProseMirror JSON shape). ([tiptap.dev/docs/editor/markdown](https://tiptap.dev/docs/editor/markdown))
- **HTML** — ProseMirror JSON ↔ HTML is native; `@tiptap/static-renderer` converts JSON → HTML/React/Markdown for static rendering. ([tiptap.dev/docs/guides/output-json-html](https://tiptap.dev/docs/guides/output-json-html))
- **Mermaid** — no official Tiptap Mermaid integration found. Practical pattern: treat Mermaid as a **fenced code block** (`mermaid` language) that is collaboratively edited as text and **rendered to SVG client-side** via mermaid.js in a custom NodeView. The CRDT only ever sees the Mermaid source text, which keeps it diffable and git-friendly. Live co-editing of the diagram *graphically* (drag nodes) is a much larger undertaking and should be out of initial scope.

**Design implication:** keep the CRDT representing **structured text whose serialization is deterministic and stable** so that the artefact written to git is a clean, minimal-diff file. Avoid embedding binary/positional state in the document.

### Inline comments / annotations anchored to moving text

The canonical Yjs mechanism is **`Y.RelativePosition`**: a stable reference to the underlying CRDT Item ID (client+clock), not a numeric index, so it survives concurrent inserts/deletes before it. Pattern: store each comment/thread plus its start/end relative positions in a `Y.Map`; on document change, recompute absolute positions with `Y.createAbsolutePositionFromRelativePosition` / `relativePositionToAbsolutePosition` to re-render the highlight. The `assoc` flag controls whether an anchor binds to the character before or after a boundary. ([docs.yjs.dev/api/relative-positions](https://docs.yjs.dev/api/relative-positions), [discuss.yjs.dev RelativePosition for annotations](https://discuss.yjs.dev/t/how-to-keep-relativepositions-up-to-date/2653))

Edge cases to plan for: an anchored range whose text is fully deleted (orphaned comment → resolve/archive UX), multi-line decorations (`y-prosemirror` issue #44 history), and re-anchoring comments after a git-driven document replacement (see open questions). Tiptap sells a Comments product with a REST API for thread/comment CRUD outside the editor — viable to buy, or to build on RelativePosition. ([tiptap.dev/docs/comments/integrate/rest-api](https://tiptap.dev/docs/comments/integrate/rest-api))

### Live version history / snapshots

Yjs **snapshots** capture point-in-time state as a `{ DeleteSet, StateVector }` — lightweight, not a full copy. `Y.snapshot(doc)` / `Y.encodeSnapshot` to create+store (often base64 in a DB), `Y.decodeSnapshot` / `Y.createDocFromSnapshot` to reconstruct, and the `ySyncPlugin` can render diffs between snapshots for a "track changes" view. Snapshots require the **full update history** to still be present in the doc to reconstruct older states — a snapshot alone is *not* a standalone copy. ([deepwiki snapshots](https://deepwiki.com/yjs/yjs/6.3-snapshots), [discuss.yjs.dev versioning](https://discuss.yjs.dev/t/for-versioning-should-i-store-snapshot-or-document-copies/2421))

Two distinct kinds of "history" must not be conflated:
1. **Live/fine-grained history** — Yjs snapshots / update log, for time-travel and track-changes *within* the editing session. Ephemeral-ish, can be GC'd.
2. **Committed history** — git commits, coarse-grained, human-authored messages, permanent. This is the versioning-and-git concern.

---

## Recommended direction

For a centrally-hosted collaborative product-development workspace:

1. **Editor:** Tiptap (ProseMirror) as primary WYSIWYG editor; CodeMirror "source mode" with a Yjs binding for raw markdown/HTML/Mermaid editing. Mermaid rendered client-side from a fenced code block via a custom NodeView.
2. **CRDT:** Yjs. It is the only library with mature, production-tested Tiptap bindings, and the ecosystem advantage outweighs Loro's raw speed or Automerge's history model at this stage.
3. **Sync backend:** start with **Hocuspocus** (MIT, official, Tiptap-aligned) *or* **y-sweet** (if S3-native persistence + Rust perf are preferred). Scale horizontally with Redis pub/sub (Hocuspocus) once multi-instance; persist via a Database/S3 extension — **Redis syncs but does not persist**. ([tiptap.dev/docs/hocuspocus/guides/scalability](https://tiptap.dev/docs/hocuspocus/guides/scalability), [tiptap.dev/docs/hocuspocus/server/extensions/redis](https://tiptap.dev/docs/hocuspocus/server/extensions/redis))
4. **Persistence model:** the `Y.Doc` (binary CRDT state) is the live source of truth; the **server is the authoritative snapshot/commit point**. Store both the live CRDT update log (for reconnection/offline) and periodic encoded snapshots.
5. **Comments:** build on `Y.RelativePosition` if avoiding Tiptap's paid product; otherwise buy Tiptap Comments. Decide early — it affects the data model.
6. **The git seam (design this deliberately):**
   - Treat the CRDT as the *working copy* and git as the *published history*. They are different models — do **not** try to make git the live transport or make every keystroke a commit.
   - **Commit boundary:** a commit is produced by deterministically **serializing the `Y.Doc` to the canonical text artefact** (markdown/HTML/Mermaid source) and writing that file. Trigger commits on explicit user "publish/save version" actions and/or debounced idle checkpoints — *not* per edit.
   - **Authorship/message:** carry the active editors (from Awareness) and an optional user-supplied message into the commit metadata.
   - **Round-trip / external edits:** when a file changes in git outside the editor (a PR merge, an agent edit), you must reconcile that text back into the live `Y.Doc`. Safest pattern: compute a text diff between the current serialized doc and the incoming git version and apply it as a Yjs transaction (re-anchoring comments via their RelativePositions afterward), rather than replacing the doc wholesale.
   - Keep the canonical artefact as **clean, minimal-diff plain text** so git diffs stay human-reviewable; never commit raw CRDT binary as the artefact (it can optionally be stored alongside as opaque editing state, but it is not the reviewable history).

This isolates the bespoke, highest-risk work to the serialization + diff-reconciliation seam, while leveraging off-the-shelf machinery for everything else.

---

## Key decisions & risks

| # | Decision / risk | Notes |
|---|---|---|
| 1 | **CRDT vs server-side OT rebasing** | Yjs/CRDT chosen for ecosystem, but the "Why we don't use Yjs" critique (rich-text CRDT impedance mismatch, no causal ordering without central authority, surprising edge-case merges) is legitimate. Mitigation: central authoritative server is the snapshot/commit point; CRDT used as transport+merge, not as the system of record for history. ([lobste.rs](https://lobste.rs/s/jh5ljk/lies_i_was_told_about_collaborative)) |
| 2 | **Build vs buy the collab backend** | Hocuspocus/y-sweet (MIT, self-host) vs Tiptap Platform / Liveblocks (managed, paid, includes comments+history). Affects cost, lock-in, time-to-market, and how much of comments/history you implement yourself. |
| 3 | **The git seam (highest risk)** | Different data models. Must define commit boundary, serialization determinism, authorship, and external-edit reconciliation. Bespoke work. See versioning-and-git topic. |
| 4 | **Deterministic serialization** | Markdown/HTML round-tripping must be stable (same doc → byte-identical output) or git diffs become noisy. Custom Tiptap serializers needed; test round-trip fidelity (esp. lists, code blocks, Mermaid fences). |
| 5 | **Document/tombstone growth** | CRDT docs accumulate tombstones and update history; snapshots need full history to reconstruct. Plan GC/compaction and a snapshot-pruning policy; large/long-lived docs are the stress case. |
| 6 | **Comment re-anchoring across commits** | RelativePositions are stable within a live `Y.Doc` but a git round-trip / doc rebuild can invalidate them. Need a strategy to re-anchor or orphan comments after external edits and version restores. |
| 7 | **Scaling & persistence** | Redis only syncs across instances; durable persistence is a separate extension (SQLite/S3/Postgres). Single-writer-per-doc affinity vs sticky sessions vs Redis fan-out affects ops complexity. |
| 8 | **Auth / presence / awareness** | Hocuspocus auth hooks gate WebSocket connections and per-document access; Awareness carries ephemeral presence (cursors, names, colours). Need per-artefact authorization tied to the workspace's permission model, and to ensure presence data isn't persisted/committed. |
| 9 | **Mermaid & non-text artefacts** | Render-only (text source in CRDT) is low-risk; graphical co-editing is a large separate effort — keep out of v1. |
| 10 | **Vendor / licensing posture** | Core OSS pieces (Yjs, Tiptap editor core, ProseMirror, Hocuspocus, y-sweet, Automerge, Loro) are MIT/permissive. The *commercial* line sits at Tiptap's hosted Comments/History/Documents and Liveblocks. Confirm what must be paid for vs self-built. |

---

## Open questions

1. **Where exactly is the commit boundary?** Explicit user "save version", debounced idle checkpoint, on PR/branch action, or a mix? This is the core coupling to versioning-and-git and must be co-designed with that topic.
2. **Is the live CRDT state ever committed, or only the serialized text?** Recommendation is serialized text as the artefact; confirm whether opaque CRDT state is also archived for fidelity, and where.
3. **How are external git edits (PR merges, agent edits, manual file edits) reconciled into a live `Y.Doc`** without losing in-flight edits or breaking comment anchors? Diff-apply vs doc-replace?
4. **Do we self-host the sync backend or buy a managed service?** Drives the comments/history build-vs-buy and the whole cost model.
5. **What is the per-artefact auth model**, and how does it map onto Hocuspocus/y-sweet connection auth and the workspace permission system?
6. **Snapshot retention & GC policy** — how long is fine-grained live history kept before it's pruned in favour of git commits? How is tombstone/history growth bounded for long-lived docs?
7. **Multi-artefact / cross-document operations** — is each artefact its own `Y.Doc`/room, and how do branch-level operations (which span many files) interact with per-document live sessions?
8. **Track-changes / suggestion mode** — needed for product-dev review flows? If so it interacts with both snapshots and the comment model and may push toward Tiptap's paid features.

---

## Sources

- CRDT vs OT overview — https://www.systemdesignsandbox.com/learn/ot-vs-crdt
- OT vs CRDT (TinyMCE) — https://www.tiny.cloud/blog/real-time-collaboration-ot-vs-crdt/
- "Lies I was Told About Collaborative Editing, Part 2: Why we don't use Yjs" — https://lobste.rs/s/jh5ljk/lies_i_was_told_about_collaborative
- Yjs repo — https://github.com/yjs/yjs
- Yjs vs Automerge vs Loro (2026) — https://www.pkgpulse.com/guides/yjs-vs-automerge-vs-loro-crdt-libraries-2026
- Loro performance benchmarks — https://loro.dev/docs/performance
- Tiptap Collaboration overview — https://tiptap.dev/docs/collaboration/getting-started/overview
- Tiptap Collaboration extension — https://tiptap.dev/docs/editor/extensions/functionality/collaboration
- Hocuspocus repo — https://github.com/ueberdosis/hocuspocus
- Hocuspocus overview — https://tiptap.dev/docs/hocuspocus/getting-started/overview
- Hocuspocus scalability — https://tiptap.dev/docs/hocuspocus/guides/scalability
- Hocuspocus Redis extension — https://tiptap.dev/docs/hocuspocus/server/extensions/redis
- y-sweet repo — https://github.com/jamsocket/y-sweet
- y-sweet docs — https://docs.jamsocket.com/y-sweet
- Liveblocks Yjs — https://liveblocks.io/blog/introducing-liveblocks-yjs
- ElectricSQL alternatives — https://electric-sql.com/docs/reference/alternatives
- Yjs RelativePosition API — https://docs.yjs.dev/api/relative-positions
- RelativePosition for annotations (community) — https://discuss.yjs.dev/t/how-to-keep-relativepositions-up-to-date/2653
- Yjs snapshots (DeepWiki) — https://deepwiki.com/yjs/yjs/6.3-snapshots
- Yjs versioning: snapshot vs copy (community) — https://discuss.yjs.dev/t/for-versioning-should-i-store-snapshot-or-document-copies/2421
- Tiptap Markdown — https://tiptap.dev/docs/editor/markdown
- Tiptap JSON/HTML output — https://tiptap.dev/docs/guides/output-json-html
- Tiptap Comments overview — https://tiptap.dev/docs/comments/getting-started/overview
- Tiptap Comments REST API — https://tiptap.dev/docs/comments/integrate/rest-api
- Tiptap pricing — https://tiptap.dev/pricing
