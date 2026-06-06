# Research: Document Editing

Real-time collaborative editing of product-development artefacts (markdown, HTML, Mermaid) with inline comments and live version history. This is the foundational substrate the rest of the `collaborate` epic builds on. Research explores the CRDT/OT technical landscape and the high-risk seam where live collaborative edits become committed git history.

## Starting Point

What we know so far:
- **Prompted by:** Epic "collaborate" needs Google-Docs-style real-time co-editing of markdown/HTML/Mermaid artefacts with inline comments and live versioning — the foundational substrate other topics build on.
- **Starting point:** technical feasibility and architecture — the CRDT/OT substrate choice, and the seam where live edits become git commits.
- **Constraints:** multiplayer from day one; tightly coupled to the `versioning-and-git` topic at the live-edit→commit seam; artefacts are markdown/HTML/Mermaid static files.
- **Prior input:** a background research pass produced detailed findings at `.workflows/collaborate/research-scratch/document-editing.md` — folded in below as primary input.

---

## The two hard sub-problems

The product needs Google-Docs-style co-editing over artefacts that ultimately live as plain-text files (markdown, HTML, Mermaid `.mmd`). Everything decomposes into two hard problems plus four supporting concerns:

1. **Real-time convergence** — multiple users editing concurrently must converge without clobbering each other, ideally with offline tolerance.
2. **The git seam** — live edits must periodically crystallise into discrete, human-meaningful git commits. Live editing state (a CRDT/OT log) and git history (a DAG of immutable text snapshots with authorship + messages) are *fundamentally different data models*. Reconciling them is the highest-risk part of this topic and where most bespoke work lands. (Co-designed with the `versioning-and-git` topic.)

Supporting concerns: rich-text mapping (WYSIWYG ↔ markdown/HTML/Mermaid), inline comments anchored to moving text, live version history/snapshots, and the sync backend's persistence/scaling/auth/presence story.

---

## Approach landscape

### CRDT vs Operational Transform (OT)

- **OT** puts conflict logic in the transport/transform layer and assumes a **central server that owns operation ordering**. Weakness: undo complexity (Google Docs models undo as a *new inverse operation*) and no clean offline/P2P story (needs an always-available authoritative server).
- **CRDT** puts the logic in the data type — operations carry IDs/causal info/tombstones so they merge in **any order** (offline, P2P, multi-region). Cost: metadata + **tombstone growth** (deletes are marked, not removed → unbounded growth, needs compaction), and a pointed critique ("Why we don't use Yjs") argues rich-text CRDTs can't give true causal ordering without a central authority and produce surprising edge-case merges. That critique's alternative is **server-centric version-based rebasing** (closer to `prosemirror-collab`).
- **Hybrid in the wild:** Notion reportedly uses CRDT for block *structure* + OT for text *within* blocks.

**Tension (not yet decided):** server-side OT rebasing avoids tombstone/history-model pain, but the *ecosystem* (editor bindings, presence, providers, persistence adapters) is overwhelmingly built around the **Yjs CRDT**. Picking CRDT buys enormous off-the-shelf machinery; the central server can still be the authoritative persistence/snapshot point.

### The named reference stack: Yjs + Tiptap + Hocuspocus (all MIT)

- **Yjs** — the CRDT engine (~920K weekly downloads; production default). Fastest mainstream JS CRDT, ~18 kB, largest ecosystem. Provides `Y.Doc`/`Y.XmlFragment`/`Y.Text`, the **Awareness** presence protocol, **RelativePosition** stable anchors, and **snapshots**.
- **Tiptap Collaboration extension** — wires a ProseMirror/Tiptap editor to a `Y.Doc` (`ySyncPlugin`), with collaborative undo/redo and presence cursors; solves ProseMirror position-mapping under remote changes.
- **Hocuspocus** — official Yjs WebSocket backend (Ueberdosis), MIT, mature (v4.x in 2026). Modular persistence (SQLite/S3/Redis), Redis for horizontal scaling, auth hooks.

**Commercial caveat (key budget decision):** Hocuspocus self-host is free, but several "Google-Docs-feel" features — **Comments**, **document history**, managed scaling — are positioned as Tiptap's **paid** Collaboration/Documents Platform (~$49–$999/mo public tiers). The OSS primitives exist (RelativePosition, snapshots), so comments/history *can* be built on raw Yjs + Hocuspocus — but that re-implements what Tiptap sells.

### Alternatives

- **Automerge** — standout for **git-like history** (change-based fork/branch/merge, built-in history + attribution). But large (~320 kB), slower, and only **alpha** Tiptap/ProseMirror support. History model is directly relevant to the git seam; rich-text ecosystem immaturity is the risk.
- **Loro** — fastest in benchmarks (Fugue, 2–5× smaller encoded docs), snapshot versioning. Ecosystem early-stage; multiple sources call it not yet production-ready. Watch, don't bet.
- **Sync backends:** **y-sweet** (Rust, built-in S3 persistence, horizontal scaling — simpler than Hocuspocus if you don't need Tiptap's commercial comments/history); **Liveblocks** (fully-managed, prebuilt comments/UI — fastest to polish, lock-in + per-seat cost); **ElectricSQL** (Postgres sync, frames Yjs as complementary — relevant only if the app already standardises on Electric).
- **Editors:** ProseMirror (foundation) / Tiptap (friendlier wrapper) as primary; CodeMirror/Monaco "source mode" for raw markdown/HTML/Mermaid; Lexical and Slate also have Yjs bindings.

### Mapping markdown / HTML / Mermaid

- **Markdown** — Tiptap Markdown extension is bidirectional (parse → ProseMirror JSON, serialize back); custom serializers for nested lists/code-block indentation. On-disk artefact is markdown; *live* state is the `Y.Doc`.
- **HTML** — ProseMirror JSON ↔ HTML is native (`@tiptap/static-renderer`).
- **Mermaid** — no official Tiptap integration. Practical pattern: treat Mermaid as a **fenced code block** edited collaboratively as text and **rendered to SVG client-side** in a custom NodeView. CRDT only ever sees source text → diffable, git-friendly. Graphical co-editing (drag nodes) is a much larger effort — out of v1 scope.
- **Design implication:** keep the CRDT representing **structured text with deterministic, stable serialization** so the git artefact is a clean, minimal-diff file. No binary/positional state in the document.

### Inline comments anchored to moving text

Canonical Yjs mechanism is **`Y.RelativePosition`** — a stable reference to the CRDT Item ID, not a numeric index, so it survives concurrent inserts/deletes. Store thread + start/end relative positions in a `Y.Map`; recompute absolute positions on change to re-render highlights. Edge cases: fully-deleted anchored range (orphaned comment UX), multi-line decorations, and re-anchoring after a git-driven document replacement. Tiptap sells a Comments product (REST API) — buy vs build on RelativePosition.

### Live version history / snapshots

Yjs **snapshots** capture point-in-time state as `{DeleteSet, StateVector}` (lightweight, not a full copy), and `ySyncPlugin` can render diffs between snapshots for track-changes. Caveat: a snapshot needs the **full update history still present** to reconstruct older states — it is not a standalone copy. Two kinds of history must not be conflated: (1) **live/fine-grained** (Yjs snapshots, ephemeral, GC-able) vs (2) **committed** (git commits, coarse, permanent — the versioning-and-git concern).

---

## Synthesis — leading candidate (to be decided in discussion, not here)

The lowest-risk 2025–2026 shape that keeps surfacing: **Tiptap (ProseMirror) editor + CodeMirror source mode + Yjs CRDT + Hocuspocus (or y-sweet) backend**, with the **central server as the authoritative snapshot/commit point**, comments on `Y.RelativePosition` (or bought from Tiptap), and the git seam handled by **deterministically serializing the `Y.Doc` to clean text and committing at explicit/debounced boundaries — never per keystroke**, reconciling external git edits via **diff-apply** rather than wholesale doc replacement. This isolates the bespoke, highest-risk work to the serialization + diff-reconciliation seam while leveraging off-the-shelf machinery for everything else. *Framed as the frontrunner with understood tradeoffs — the actual decision belongs to the discussion phase.*

---

## Key decisions & risks

| # | Decision / risk | Notes |
|---|---|---|
| 1 | **CRDT vs server-side OT rebasing** | Yjs/CRDT favoured for ecosystem; the "Why we don't use Yjs" critique (impedance mismatch, no causal ordering without central authority, surprising merges) is legitimate. Mitigation: central server is the authoritative snapshot/commit point. |
| 2 | **Build vs buy the collab backend** | Hocuspocus/y-sweet (MIT self-host) vs Tiptap Platform / Liveblocks (managed, paid, includes comments+history). Affects cost, lock-in, time-to-market, and how much of comments/history is self-built. |
| 3 | **The git seam (highest risk)** | Different data models. Must define commit boundary, serialization determinism, authorship, external-edit reconciliation. Bespoke. Co-design with versioning-and-git. |
| 4 | **Deterministic serialization** | Markdown/HTML round-trip must be byte-stable or git diffs get noisy. Custom serializers + round-trip tests (lists, code blocks, Mermaid fences). |
| 5 | **Tombstone / history growth** | CRDT docs accumulate tombstones + update history; snapshots need full history. Plan GC/compaction + snapshot-pruning; long-lived docs are the stress case. |
| 6 | **Comment re-anchoring across commits** | RelativePositions are stable within a live `Y.Doc` but a git round-trip / rebuild can invalidate them. Need re-anchor / orphan strategy after external edits + restores. |
| 7 | **Scaling & persistence** | Redis only *syncs* across instances; durable persistence is a separate extension. Writer affinity vs sticky sessions vs Redis fan-out affects ops complexity. |
| 8 | **Auth / presence / awareness** | Per-artefact authorization tied to the workspace permission model via Hocuspocus auth hooks; ensure ephemeral presence isn't persisted/committed. |
| 9 | **Mermaid & non-text artefacts** | Render-only (text in CRDT) is low-risk; graphical co-editing is a large separate effort — out of v1. |
| 10 | **Vendor / licensing posture** | Core OSS (Yjs, Tiptap core, ProseMirror, Hocuspocus, y-sweet, Automerge, Loro) is MIT/permissive. Commercial line sits at Tiptap's hosted Comments/History/Documents and Liveblocks. |

---

## Open questions

1. **Where exactly is the commit boundary?** Explicit "save version", debounced idle, on PR/branch action, or a mix? Core coupling to versioning-and-git.
2. **Is live CRDT state ever committed, or only serialized text?** (Recommendation leans serialized-text-as-artefact; confirm whether opaque CRDT state is archived for fidelity.)
3. **How are external git edits reconciled into a live `Y.Doc`** without losing in-flight edits or breaking anchors? Diff-apply vs doc-replace.
4. **Self-host the sync backend or buy managed?** Drives comments/history build-vs-buy and the cost model.
5. **Per-artefact auth model** and its mapping onto connection auth + workspace permissions.
6. **Snapshot retention & GC policy** — how long is fine-grained live history kept before git takes over; how is growth bounded.
7. **Multi-artefact / cross-document operations** — is each artefact its own `Y.Doc`/room, and how do branch-level (multi-file) operations interact with per-document live sessions?
8. **Track-changes / suggestion mode** — needed for product-dev review flows? Interacts with snapshots + comments, may push toward Tiptap paid features.

*(Full sourced version with citations: `.workflows/collaborate/research-scratch/document-editing.md`.)*

---

## Session notes — user input (2026-06-06)

- **Concurrency scale:** small number of concurrent editors per artefact expected. Not a large-room problem — though Yjs is known to handle heavy loads, so scale is not the binding constraint here. → de-emphasises the managed-scaling driver in build-vs-buy; the decision is more about comments/history features than raw scale.
- **Who edits:** **humans and agents edit together.** Working model the user has in mind: edits happen against the **CRDT**, then **sync from the CRDT doc → git**. This makes concurrent human+agent editing of one artefact a day-one assumption, and confirms the CRDT-as-working-copy / git-as-published-history direction. Reinforces the `ai-agents` topic's "document⇄filesystem diff-merge" risk as a shared seam.
- **Feature scope:** **start simple and grow out** — not all of suggestion-mode / rich time-travel on day one. Lowers the immediate pull toward Tiptap's paid history/comments tier; basic presence + comments + commit-to-git is the starting bar.
- **Git seam steer:** investigate the **Graft** project — user notes it has a **git app and a VSCode client**. (NB: the versioning-and-git background pass found `orbitinghail/graft` to be a SQLite-on-object-storage edge-replication engine, *not* a git tool — so either a different "Graft" is meant or it has a git-facing surface. Deep-dive dispatched to resolve.)

### Reference implementation: `tkjaer/graft` (resolved 2026-06-06)

User pointed to **https://github.com/tkjaer/graft** — confirmed a *different* project from `orbitinghail/graft`. It is a **collaborative markdown editor for GitHub** that is almost a one-to-one prototype of this topic. Highly informative as a reference (not a dependency — author calls it "a vibe-coded project… not battle-tested", 2 stars, no releases).

**Why it matters:** it validates the entire frontrunner stack end-to-end and supplies concrete patterns for our two hardest seams.

- **Stack = our frontrunner, proven to compose:** **Yjs CRDT + Tiptap (WYSIWYG) + CodeMirror 6 (live markdown source)** in a dual-pane UI, with **suggesting/track-changes mode** (green insert / red delete) and **inline comments**. Web app (Vue/Vite) **+ a VSCode extension** + optional Node.js sync server. TypeScript throughout.
- **Git-seam pattern (directly relevant):** two modes —
  - *Single-user, no sync server:* client talks **directly to GitHub's REST API**.
  - *Multi-user:* browsers + VSCode extension connect over WebSocket to an optional **`y-websocket` + GitHub persistence-hooks** server that **debounces edits before persisting to GitHub** (commits to branches). This is exactly the "CRDT working copy → debounced commit at a boundary, central server as commit point" shape the research converged on — now with an existence proof.
- **Comment-anchoring insight (answers risk #6 / open-Q about re-anchoring):** comments are stored on a **dedicated orphan branch `graft-comments` as JSON** (keeps annotation metadata out of content branches), and anchors use **contextual text matching — exact match first, then fuzzy prefix/suffix** — *not* pure Yjs `RelativePosition`. This is the pragmatic answer to "how do comments survive a git round-trip": persist a text-anchor that can be re-resolved against any version, rather than relying on CRDT-internal positions that don't survive a doc rebuild.
- **GitHub-only today → ties straight to the open GitLab question:** Graft's "GitHub persistence hooks" / direct-REST-API approach is precisely the host adapter that would need a **GitLab twin**. It's evidence the per-host integration is a thin, swappable layer — reinforcing the host-agnostic git-backend interface idea (GitHub adapter + GitLab adapter).
- Comments-as-orphan-branch and contextual anchoring are the two ideas most worth stealing.

Source: https://github.com/tkjaer/graft
