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
- **Mermaid** — no *first-party* Tiptap integration, but **community extensions exist and are drop-in** (e.g. `md2docx/tiptap-extension-mermaid`, `md2docx/prosemirror-mermaid`, `syfxlin/tiptap-starter-kit`). Notably they implement exactly the predicted pattern: extend `@tiptap/extension-code-block-lowlight` with a NodeView that **renders SVG client-side**, dual-mode (edit raw Mermaid when focused, render when blurred), debounced. So the **CRDT only ever holds the Mermaid source text** → diffable, git-friendly, and the plugin approach *aligns with* the architecture rather than fighting it. Caveat: third-party (maturity/maintenance to be checked), not official. Graphical co-editing (drag nodes) remains a much larger effort — out of v1 scope. ([md2docx/tiptap-extension-mermaid](https://github.com/md2docx/tiptap-extension-mermaid/), [syfxlin/tiptap-starter-kit mermaid](https://github.com/syfxlin/tiptap-starter-kit/blob/master/docs/nodes/mermaid.md))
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
9. **Multi-author commit attribution** — how to attribute a single debounced commit containing edits from multiple distinct authors (humans + agents)? Options: commit-per-author-flush, `Co-authored-by:` trailers, or attribute to the save-triggering user. Graft punts on this. Co-owned with `ai-agents` and `versioning-and-git`.
10. **Is textual `node-diff3` 3-way merge good enough**, or does merging *markdown* (vs the structured ProseMirror tree) break documents on real conflicts? Graft falls back to *manual* MergeView — is manual resolution acceptable in an agent-heavy flow where no human may be present to resolve?
11. **Orphan-branch comment storage vs our own datastore** — elegant + infra-free, but couples comment writes to git-host API rate limits and the content debounce. Scales for our workspace, or keep comments in our own store?
12. **Chase GitHub Next "Realtime GitHub" / rtgh** (lostintangent) — a second, more institutionally-backed take on real-time edits over git; not yet investigated.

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

**Source-level detail (from background deep-dive, read of actual server code):**

- **Stack confirmed exactly:** `yjs ^13.6` + `y-websocket ^3` + `y-redis` pub/sub, Tiptap `extension-collaboration` + `collaboration-cursor`, CodeMirror 6, `tiptap-markdown ^0.8` with **explicit round-trip tests** (`test/roundtrip.test.ts`) — confirming markdown serialization determinism (our risk #4) is real and test-worthy. k8s HPA on WS connection count, sticky sessions on document ID.
- **Commit seam mechanics (reusable pattern):** room ID = `owner/repo/branch/path` → one `Y.Doc` per file per branch. On load, fetch file via Octokit, seed the doc, and stash file `sha` + raw text as `savedContent` in a `Y.Map("meta")` — **`savedContent` is deliberately kept as the merge base**. Saves are **debounced on idle (default 60s)**, flushed on last-disconnect and SIGTERM; **no-op suppression** skips commits when content == `savedContent`; commits via `createOrUpdateFileContents` with the stored sha. This is our "debounced commit at a boundary, server as commit point" model in working code.
- **External-edit reconciliation = answer to open-Q #3, implemented:** GitHub **push webhook** (HMAC-verified) detects changes to files with a live room; **skips the server's own commits** (loop-avoidance); resolves with **`node-diff3` 3-way merge** (base=`savedContent`, ours=live doc, theirs=HEAD). Clean merge → applied to the `Y.Doc` inside a `doc.transact` (all clients converge) + toast; conflict → **manual** client-side resolution via CodeMirror `@codemirror/merge` MergeView. Same path reused on a save-time HTTP 409. Validates "diff-apply, not doc-replace," with a concrete recipe: keep last-committed text as the CRDT merge base.
- **Authorship gap (important for us):** commits use a **single server identity / bot token** with a fixed message — per-user identity is authenticated for presence/access but **not threaded into commit authorship**. Graft **does not solve multi-author attribution**, and a single debounced commit spanning several human+agent authors is unaddressed. Directly feeds `ai-agents` and open-Q #2.
- **Comment anchoring is dual:** live source of truth is `Y.RelativePosition`; on persist it converts to a `TextAnchor` `{text, prefix, suffix}` (~50 chars context); on reload re-resolves **exact → fuzzy → orphaned**. (So RelativePosition *and* fuzzy text anchor, not one or the other.)
- **Maturity / licensing caveat:** 2 stars, created + last-pushed Feb 2026 (single burst), no releases; `package.json` says MIT but **there is no LICENSE file** → grant is ambiguous, confirm before reusing code verbatim. Author's own "make it work" phase is mostly unchecked. Pattern source, not a dependency.

New open questions raised by the deep-dive (added below): node-diff3-on-markdown adequacy in an agent-heavy flow with no human to resolve conflicts; orphan-branch comments vs our own store (couples to GitHub rate limits); and a second reference to chase — **GitHub Next's "Realtime GitHub" / rtgh** (lostintangent), a more institutionally-backed take on real-time edits over git.

### The seam operates at two levels — bidirectional CRDT⇄git sync (user framing, 2026-06-06)

User's key architectural point: versioning/merging is not one-directional (CRDT→git). It works at **two levels**, and changes can *originate* at either, so both directions must stay convergent:

- **(a) CRDT-server level** — live editors and in-document agents mutate the `Y.Doc`; the CRDT auto-merges. The debounced **(a)→(b)** path serializes to clean text and commits to git.
- **(b) git level** — external commits, PR merges, branch advances (`main` moving), manual file edits, and **agents that edit files on disk / via git** rather than in the live doc. The **(b)→(a)** path must detect those changes and reconcile them *back into* the live CRDT.

**Graft proves (b)→(a):** a git **push webhook** watches the host; on an external change to a file with a live room it runs a **3-way merge** (base = stashed `savedContent`, ours = live doc, theirs = git HEAD) and applies the result inside a `doc.transact` so all clients converge — the exact mirror of the (a)→(b) debounced commit, with loop-avoidance skipping the server's own commits.

Implications this framing surfaces (each an open thread, several co-owned with `versioning-and-git` and `ai-agents`):

1. **Two merge engines, different semantics.** Git merges at the commit-DAG / multi-file text level; the CRDT merges at the live-op level. A git-side merge must be *projected* into whatever CRDT rooms are open for the affected files. They are not the same merge and can disagree.
2. **Branching maps onto rooms.** A room is keyed `owner/repo/branch/path` — so branch switches and branch merges change a room's *base*. Reconciling a branch advance is the same diff3-into-`Y.Doc` operation, but branch/PR operations span **many files** while CRDT rooms are **per-file** — how do multi-file git operations fan out across per-file live sessions? *(Superseded — this per-file-room concern is resolved by the later "room = project/branch worktree" revision below: the room is the whole branch worktree, so there is no cross-room fan-out.)*
3. **Lazy vs eager (b)→(a).** Does a watcher reconcile only rooms that are currently open (lazy — reconcile-on-next-open for closed docs), or does something track git state for all docs? Graft only merges files with a *live* room; closed docs just reload fresh next time.
4. **Agents enter at either level.** An *in-doc* agent (@-mention, edits the `Y.Doc`) writes at level (a); a *terminal/filesystem* agent (the `ai-agents` local model) writes at level (b) and flows up through the same git→CRDT path as any external edit. So "agent edits" are not one mechanism — the entry level depends on agent type. Direct tie to `ai-agents`.
5. **Authoritative-when.** During a live session the CRDT is the working copy; git is published history. But a git-side truth (merged PR, advanced base) is authoritative for *its* change and must win its way up. The `savedContent` merge base is what makes "both can change, reconcile via 3-way" tractable.

### Unit of collaboration = project scope, on real git (user resolution, 2026-06-06)

Resolves the per-file-room vs whole-repo tension:

- **The collaborative unit is a *project*** — scopes several documents, plus *features* and *access to knowledge bases*. Not a single artefact, not the whole repo.
- **Opening a workspace defines folder access / structure**, defaulting from **preexisting repo rules** but **overridable**. Explicit design goal: **flexibility of structure** — don't impose a rigid layout.
- **Branches are real git branches; merges and PRs use idiomatic git patterns.** The product layers real-time editing *on top of* genuine git — it does not hide or replace the git model. A workspace is "at a branch"; branch switch / merge / PR are the real host operations.
- **How the levels compose:** per-file CRDT rooms (level a) sit *under* a project/branch scope; multi-file git operations (level b — PR merge, branch advance, an agent's multi-file commit) are ordinary git, reconciled into the affected per-file rooms via the (b)→(a) 3-way-merge path. The project scope is the grouping/permission boundary; the file is the live-edit boundary; the branch is real git. *(Refined below: the sync/room boundary was later moved up from per-file to the project/branch worktree — see "Revised architecture". Per-document CRDTs still exist, but inside one project/branch room, not as independent rooms.)*
- **Cross-topic wiring:** project→knowledge-base access ties to `knowledge-bases`; the *workspace* concept and folder-access UX tie to `client-surfaces`; "real branches / idiomatic PRs / merges" is the contract the `versioning-and-git` topic must honour (no bespoke branching abstraction).

This is the convergence point for document-editing: the substrate (Yjs+Tiptap+CodeMirror), the two-level bidirectional seam (debounced commit ⇄ webhook+diff3 merge, `savedContent` base), and now the unit of collaboration (project scope over real git) are all framed with tradeoffs surfaced. Remaining unknowns are deliberately deferred to discussion or are cross-topic (multi-author attribution, GitLab adapter identity, lazy-vs-eager upstream notifications).

### Revised architecture — room = project/branch worktree (F11, F6; user, 2026-06-06)

Important revision to the room-granularity model (supersedes the per-file-room shape inherited from Graft, for *our* design):

- **Room = a project/branch you join or leave** — the collaborative session/sync boundary is the **project at a branch**, *not* a single file.
- **Projects partition files (no overlap):** every file belongs to exactly one project → no cross-project file contention; aligns cleanly with per-project RBAC.
- **Server manages real local worktrees/clones and runs real git:** it holds working copies per active project/branch and performs `merge`, branch, and PR operations against the remote (GitHub/GitLab/…). "Real branches, idiomatic PRs/merges" taken literally — the server is a genuine git client, not just REST-API file writes.
- **Within a room, per-document CRDTs:** individual documents each still have their own `Y.Doc`/CRDT for live editing, sharing the one room/worktree/session context (per-file editing, intra-room, worktree as the shared git surface). **Confirmed (user, 2026-06-07): yes — per-document `Y.Doc` *within* the project/branch room.**

**Resolves F11 (fan-out):** a multi-file change (PR merge, agent's N-file commit) is a **single git op on one worktree, reconciled into one room** — no fan-out across N independent per-file rooms, and the lazy-vs-eager question largely evaporates (a room is joined or not; when joined it reflects the worktree).

**Reframes F6 (cost envelope):** scaling shifts from "in-memory `Y.Doc` per file" to **server-managed worktrees per active project/branch** — the cost model is **disk + git processes per live project/branch**, not per-file room count. A real but tractable, more conventional commitment (worktree lifecycle: clone/checkout on join, evict on idle).

**Reframes the (a)⇄(b) seam concretely:** (a)→(b) = CRDT state → write files into the worktree → `git commit` → push; (b)→(a) = remote change → worktree `pull`/`merge` → propagate into the live room's per-document CRDTs. The `node-diff3` reconciliation and `savedContent` base still apply per document, but inside a real worktree rather than via REST file fetches.

**Commit boundary — configurable: explicit + debounce (user, 2026-06-07):** resolves open-Q #1. The boundary at which a live doc materialises into a git commit is a **configurable policy**, not a single hardcoded rule — support **explicit "save version"** (user-triggered commit) **and** **debounced idle auto-commit**, with the mix configurable (e.g. explicit-only, or explicit + idle backstop). Never per-keystroke. Pairs with the configurable conflict policy and the lightweight convergence check.

**Key bounding principle — always on branches, never on `main` (user, 2026-06-06):** live collaborative editing always happens on a **branch** worktree; nothing edits `main` directly. Integration to `main` is **plain git — rebase / merge / PR — as human-triggered actions in the familiar patterns**. Consequences:
- The high-risk CRDT↔git seam is **bounded to within a single branch**; reaching `main` goes through ordinary review/PR flow.
- **No new sync inventions or novel interactions required** for integration — branch→main is idiomatic git, not bespoke real-time merging. The "fancy syncing" stays contained to the live branch worktree.
- Merge conflicts at integration time are **normal git conflicts**, resolved via normal git flow (human-triggered) — consistent with the configurable in-session conflict policy, but most conflict-handling is just git's, where humans already have mental models and tooling.
- De-risks the whole topic: the genuinely novel part is real-time editing *on a branch*; everything from branch to `main` is conventional.

### Seam observability — lightweight convergence detection (F7, 2026-06-06)

Resolves final-review finding F7. **Start simple with a lightweight convergence check, not full seam-observability:**

- **Mechanism:** compare the **serialized `Y.Doc`** against the **last-committed git blob** per file (hash/`savedContent` comparison) to detect silent drift between live state and committed git state; log/alert on mismatch.
- **Triggers (user, 2026-06-06):** run the check **(a) on a configured interval** (backstop — catches missed webhooks / drift not caused by an external push) **and/or (b) on the git-host webhook** (GitHub/GitLab push) — reusing the webhook already present for (b)→(a) external-edit reconciliation, so no new infra.
- Defers heavy observability (full metrics/traces/alert surface, conflict-frequency dashboards) until the two-way sync is actually in use; the cheap hash-convergence check is the day-one guardrail protecting real repository integrity.

### Offline / reconnection — what Yjs + Hocuspocus give us (F3, 2026-06-06)

Resolves final-review finding F3. **The generic offline/reconnect problem is largely solved off-the-shelf:**

- **`y-indexeddb` (`IndexeddbPersistence`)** persists the `Y.Doc` to browser IndexedDB → offline edits survive tab-close/offline/reload; doc reloads from IndexedDB on revisit. *Opt-in* — without it, unsynced offline edits are in-memory only and **lost on crash/tab-close**.
- **`HocuspocusProvider` auto-reconnect + Yjs sync protocol** exchanges state vectors and syncs missing updates both ways on reconnect; CRDT merge means offline edits **re-merge cleanly with concurrent remote changes, no clobber, no manual step**, regardless of offline duration.
- **Server-side persistence** (Hocuspocus Database/SQLite/S3 extension) → authoritative doc survives server restarts.
- Documented offline-first pattern = `HocuspocusProvider` + `IndexeddbPersistence` together.

**Residual risk (our architecture, not stock):**

1. **Must wire `y-indexeddb`** or the in-memory data-loss window is real.
2. **Git-seam-during-offline edge (the bespoke part):** vanilla Yjs reconnection assumes a *continuous shared CRDT history*, but our (b)→(a) path can rebuild/replace the server doc from a `node-diff3` git merge while a client is offline. Reconnecting a stale offline client against a git-altered doc is **not** stock Yjs sync — it's the same `savedContent`/diff3 reconciliation, now with an offline participant. Folds into the existing git-seam work, not a new workstream.
3. **Operational gotcha:** known Hocuspocus issue — provider may not re-send its auth token on reconnect (`isAuthenticated` stays true) → post-reconnect auth failure. Fixable but real.
4. Awareness/presence is ephemeral (cleared on disconnect) — correct by design.

Sources: [Yjs offline editing](https://docs.yjs.dev/getting-started/allowing-offline-editing), [Hocuspocus collaborative-editing guide](https://tiptap.dev/docs/hocuspocus/guides/collaborative-editing), [Hocuspocus reconnect-auth issue #566](https://github.com/ueberdosis/hocuspocus/issues/566).

### Access-control model — app-owned RBAC (user, 2026-06-06)

Resolves final-review finding F1 (project access-control model):

- **Start simple: the app/project has its own RBAC**, authoritative at the app layer and **scoped per project** (the project is itself an RBAC boundary, consistent with project-as-unit-of-collaboration). The product's role model (not the git host's native permissions) governs who can do what.
- **Git is accessed *through* the app**, gated by that RBAC — the app's integration identity/tokens (per the `versioning-and-git` GitLab-parity finding: GitHub app-installation token; GitLab OAuth/bot tokens) do the commits; app RBAC decides who may trigger them.
- **Not mirroring host permissions to start** — no bidirectional sync with GitHub/GitLab teams or branch protections in the simple version; the app RBAC is the gate.
- Open note (not blocking): app RBAC and host-native permissions can diverge (app-editor without host write access, or vice-versa); reconciling/surfacing that divergence is a later concern, parked for `versioning-and-git`. The agent tiers (primary editor / read-only / proxy) are the agent-side slice of this same RBAC.

> **F2 split-off:** the *content-trust* half of review finding F2 (sanitising rendered HTML/SVG/Mermaid and agent-authored content) was spun out into a new **`content-security`** topic, itself a subtopic of a new **`artefact-generation`** topic (how artefacts are produced). The RBAC/authz half is resolved above. Best-practices research on content-security is running separately.

### Session & agent-edit model — resolves the agent-conflict risk (user, 2026-06-06)

Resolves final-review finding F12 (node-diff3 merge without a human resolver):

- **One *primary* edit-capable agent per session.** Only one agent can make edits in a given session.
- **Secondary agents are read-only or human proxies** — they may communicate/participate in the session but don't write to the document directly (they act on behalf of, or feed, their human counterpart).
- **Consequence:** no agent-vs-agent edit collisions *within* a session. Inside a live session the human + the single primary agent both edit the **CRDT (level a)** and converge automatically — no diff3, no manual conflict path needed for the in-session case.
- **Residual conflict surface** is only **live-session ⇄ external git (level b)** — a PR merge, branch advance, or another session's commit landing while a session is live. The truly human-less variant ("autonomous agent session vs an external commit") is now a narrow case, reasonable to **defer** in the start-simple version (e.g. block/queue the commit pending review) rather than needing a full no-human auto-resolution engine on day one.
- **Conflict action is configurable (user, 2026-06-06).** What happens on an unresolvable agent-vs-git / session-vs-external conflict is a **configurable policy**, not a hardcoded behaviour — e.g. block/queue pending human review, prefer-ours / prefer-theirs, escalate asynchronously to a designated human. The system exposes the choice; start-simple can ship one sensible default (block/queue) with the policy surface designed in.
- Ties to `ai-agents` (the primary/secondary agent role model and what "a session" is) and `chat` (secondary agents participating in conversation).

### Serialization-determinism — what it is and what breaks (2026-06-06)

**Root mismatch:** Tiptap/ProseMirror store a **structured tree** (PM JSON), but the git artefact is a **markdown string**. Every commit runs `tree → serialize → markdown → git`, and load runs `markdown → parse → tree`. Determinism requires (1) the same logical doc always serializes to **byte-identical** markdown, and (2) `parse∘serialize` is a **stable fixed point**. Markdown is ambiguous (many byte-different spellings of the same content), so unpinned serialization makes equivalence and byte-equality diverge.

**What breaks:**
1. **Spurious git diffs (everyday):** `**bold**`↔`__bold__`, `-`/`*`/`+` bullets, ATX vs setext headings, inline vs reference links, list indentation, blank-line counts, trailing whitespace, fence style, escaping. A no-edit open+save can produce a diff → noisy PRs, broken `blame`, needless conflicts.
2. **Round-trip drift (dangerous):** if `parse∘serialize ≠ identity`, the first open+save of an external file **reformats the whole file** (huge mis-attributed commit), and content can mutate (lists re-indented, hard breaks lost, tables/HTML mangled, frontmatter/footnotes dropped, worst case a semantic change).
3. **The git seam amplifies it:** **no-op suppression breaks** (every debounce looks like a change → commit noise); **convergence check (F7) false-alarms** (`hash(serialized) ≠ blob`); **`node-diff3` 3-way merge corrupts** (spurious giant diffs vs base → constant conflicts/mis-merges); **comment anchors drift** (fuzzy text anchors re-resolve against shifted text → orphan).
4. **Stress cases:** GFM tables, task lists, footnotes, YAML frontmatter, embedded HTML, **Mermaid fences (byte-exact)**, mixed/nested lists — each needs a serializer that is a faithful inverse of the parser.

**Why it's the Tiptap-vs-Milkdown crux:** Tiptap converts a tree/HTML-centric model *to* markdown (lossy projection → hand-pinned serializers + round-trip tests; `tkjaer/graft` ships `roundtrip.test.ts` for exactly this). **Milkdown** *is* a markdown editor (remark/mdast + canonical stringifier) → `parse∘serialize` near-fixed-point out of the box; surface shrinks dramatically (doesn't vanish). **BlockNote** worst (block-JSON, markdown as export, no fidelity contract).

**Why pinning the serializer isn't sufficient (the obvious objection):** pinning controls *your own output choices* only — it makes self-authored output *consistent*, not *identity-preserving*, and it can't fix a lossy parse. Four reasons:
1. **Consistent ≠ identity-preserving.** Our model constantly ingests **external** markdown (human-authored elsewhere, agent-written to disk, `git merge` output). Parsing that and re-serializing with pinned style **renormalizes** it = a diff. Pinning makes the reformat consistent, not absent; first save of any external file restyles it.
2. **Parse is lossy.** The schema doesn't model everything markdown expresses (raw HTML, footnotes, directives → dropped/escaped), and *presentational* facts (bullet char used, hard-wrap column, table whitespace, blank-line spacing, `<!--comments-->`) are gone after parse — the serializer can't emit what the tree no longer holds. **No serializer pinning fixes a lossy parser.**
3. **"Pinned" = an ongoing correctness property of bespoke code.** The serializer must faithfully invert the parser for *every* construct (tables, task lists, Mermaid fences, info strings, nested lists); in Tiptap these are hand-written, buggy, and drift with features/library bumps. (Graft ships `roundtrip.test.ts` precisely because it isn't automatic.)
4. **Library/version drift.** The underlying markdown lib's escaping/spacing defaults can change across versions → mass reformat on next save unless the lib is pinned + tested too.

**Mitigations (any editor):** pin all serializer options; run output through a **canonical formatter (Prettier/remark) on commit** — the real fix for external input, but a **product decision** (it imposes our canonical style on everyone's files, restyling a repo the first time we touch it); **round-trip tests** in CI; treat repo **first-import as a one-time "normalize" commit**; optionally normalize *incoming* external edits before diffing. Markdown-native editors (Milkdown/remark) shrink the gap because parse is far less lossy and the stringifier is a tested canonical inverse.

> **Artefact types beyond markdown → split to its own topic `artefact-types-and-modes` (2026-06-07).** Artefacts aren't only markdown — also code and **live/interactive HTML artefacts** (ref: Thariq's "unreasonable effectiveness of HTML"), plus the **plan/develop "modes"** idea. Key insight that keeps it from destabilising this topic: **our substrate is artefact-agnostic** — CRDT-over-text + worktree + git syncs *any* text file (markdown/code/HTML); only the **editing surface** (rich-text vs CodeMirror) and **preview** (none / markdown-render / live-sandboxed-execution) vary by type, and live-HTML execution leans entirely on `content-security`'s sandboxed-iframe model. Full thread lives in `artefact-types-and-modes`.

### Does serialization risk lose Mermaid? No — it's the safest case (2026-06-06)

Common worry: does the lossy-parse / serialization risk mean we lose Mermaid or other markdown diagrams? **No — diagrams-as-code are the *safest* construct, not a casualty.**

- A Mermaid diagram is a **fenced code block** (` ```mermaid `). Fenced code blocks are treated as **opaque verbatim text** by every markdown parser/serializer — a parser does not reach inside a fence to reformat it. So the **source round-trips byte-for-byte**.
- The **CRDT holds only the Mermaid source text**; render-to-SVG is a **client-side NodeView** (presentation), which never touches stored bytes. Same mechanism GitHub/GitLab use to render Mermaid in markdown → host-consistent.
- Only discipline needed is the *easy* part of pinning: keep the **info string** (`mermaid`, the render trigger) and the **fence wrapper** (fence char/length, surrounding blank lines) stable. The fence *content* is never at risk.

**What the lossy-parse risk actually threatens (the real boundary):**
- **GFM/extension constructs** (tables, footnotes, definition lists) are the round-trip-fragile ones — Mermaid is *safer than a table*.
- **Binary/embedded diagram forms** — a diagram as embedded `<svg>`, raw HTML, or a referenced binary image — are the **F4 non-text-assets** concern, not a serialization loss.
- **Graphical diagram *editing*** (drag-node canvas) is a much larger feature, already out of v1 scope; editing Mermaid *as text* with live render is fully supported.

→ Rule of thumb: **diagrams-as-code survive (Mermaid/PlantUML/Graphviz fences); diagrams-as-binary or graphical-canvas editing are the hard cases.**

**What the Tiptap Mermaid plugins actually do (mechanics, from `md2docx/tiptap-extension-mermaid` + `prosemirror-mermaid`):**
- **Extends `@tiptap/extension-code-block-lowlight`** — a Mermaid diagram *is* a code block with language `mermaid`/`mmd`/`mindmap`. No new schema node.
- **Source stays as the code block's text content** — the only thing in the document model (and thus the CRDT and git).
- **Rendering is view-layer only:** injects the `prosemirror-mermaid` plugin which calls `mermaid.render()` → **SVG** (optimized via `@svg-fns/layout`); the **SVG lives in the DOM view, never in the document model**.
- **Dual-mode:** raw source when focused, rendered diagram when blurred; re-render **debounced (default 300 ms)**.
- **`data-id` node attribute** for stable render/caching identity.
- **Serialization untouched** — only the *display* of mermaid-language code blocks changes; markdown output is still a vanilla ` ```mermaid ` fence.

**Why it's right for us:** the predicted architecture shipped — source-as-fence in the model + CRDT + git; SVG purely in the view. ⇒ **zero serialization-determinism risk from Mermaid**; composes with Yjs cleanly (CRDT syncs the code-block *text*; each client renders SVG independently — rendering is not shared state). Watch only that the `data-id` view attribute doesn't leak into the markdown artefact (markdown fences can't carry attributes, so it naturally drops — confirm the serializer agrees).

### Comments — anchoring approaches for our stack (2026-06-07)

`RelativePosition` is **not** the only approach. Four families (official Yjs guidance: comments are either *document state* or *relative positions*; plus durable + git-review variants):

| | Approach | For us |
|---|---|---|
| **A** | **ProseMirror marks** (document-integrated) — inline mark on the span, moves with text via PM mapping, Yjs syncs as doc state (Tiptap Comments does this) | Most **precise live** (split → both halves keep mark). But lives *in the document* → must be **stripped from committed markdown**, and **ProseMirror-only** (not the CodeMirror code surface). |
| **B** | **Yjs `RelativePosition`** annotations in a `Y.Map`, recompute absolute pos on change | Decoupled (clean git), but **edge cases** (`relativePositionToAbsolutePosition` breaks on node splits; orphaning) and **Yjs-specific** → dies with the prosemirror-collab fork. |
| **C** | **Durable fuzzy text anchor** `{text, prefix, suffix}`, re-resolve exact→fuzzy→orphaned (Graft's persistence) | **Survives doc rebuild + git round-trip; editor/CRDT-agnostic; works on both surfaces.** Less precise live. |
| **D** | **Git line + commit-sha** (GitHub/GitLab PR-review style) | Brittle for moving text, but natural for a **review-on-commit mode**; maps onto host PR-review comments. |

**Shape for us = layered hybrid (Graft's model):** a **live-precision layer** (marks *or* RelativePosition) over a **durable fuzzy text anchor stored *out-of-document*** (our own store/sidecar) so comments survive reloads/git and never pollute committed markdown.

**Three of our decisions sharpen the choice:**
1. Clean-markdown-in-git + **two surfaces** (rich-text *and* CodeMirror) + the **Yjs-vs-prosemirror-collab fork** all point to anchoring *persistence* on **(C) fuzzy text anchor, out-of-document** — the one approach agnostic to our biggest open decision and working on both surfaces. Building comments on (C) **de-risks against the Yjs/prosemirror-collab fork.** Marks (A) give better live precision but couple to ProseMirror + risk git pollution.
2. **Two comment *modes*** worth separating: **live-editing** (moving text → hybrid anchor) vs **review-on-commit** (line+sha → can ride host PR-review comments). Possibly two systems.
3. The **live-precision** layer (RelativePosition vs marks) is **downstream of** the Yjs-vs-prosemirror-collab decision; the **durable fuzzy-anchor foundation is not** → safe to anchor the design on it now.

→ Refines Key Decision #6 / open-Q #11. Frontrunner: **fuzzy-anchor + out-of-document store as the foundation**, live-precision layer chosen with the sync-engine decision; separate review-on-commit comment mode using git line anchors.

### Build vs buy — pricing (2026-06-07)

User flagged the managed offerings look expensive. Confirmed, but our architecture mostly sidesteps them.

- **Tiptap** — editor is MIT/free; money is in the **Platform**: Start **$49/mo** (500 cloud docs), Team **$149/mo** (5k), Business **$999/mo** (50k), Enterprise custom (**on-prem only at Enterprise**). Paid tiers bundle collaboration, **Comments, document history, AI**, import/export; *tracked-changes (redlining)* + *AI Toolkit* are extra custom add-ons. **Only Tiptap-Cloud-stored docs count toward limits — self-hosted docs don't.** ([tiptap.dev/pricing](https://tiptap.dev/pricing))
- **Liveblocks** — usage-based: Free $0 (500 monthly-active rooms, 10 conns/room), **Pro $30/mo + $0.03/active room** over 500 + session-minutes ($0.002/min) + storage overage, **Team $600/mo**, Enterprise custom. Includes Comments, Yjs text, presence, AI, notifications. ([liveblocks.io/pricing](https://liveblocks.io/pricing))

**Insight for us:** we decided **the store is git + server-managed worktrees**, so the vendors' **per-document / per-room pricing is an awkward fit — we're not storing in their cloud.** Natural path = **self-host Hocuspocus or y-sweet (MIT, $0)**; the real "buy" question narrows to *specific features* — **Comments, version-history UI, tracked-changes, AI** — which we'd otherwise build on Yjs primitives. So: managed tiers *are* expensive (Business $999/mo; on-prem Enterprise-only), but our model likely avoids them — **cost becomes engineering (build comments/history), not licenses.** Updates open-Q #4 / Key Decision #2.

**Decision (user, 2026-06-07): BUILD, not buy.** Self-host the sync backend (Hocuspocus/y-sweet) and **build comments / version-history / tracked-changes on primitives** rather than adopting Tiptap Platform or Liveblocks as the backend. Resolves Key Decision #2 / open-Q #4.

### The "Why we don't use Yjs" critique (Moment) — and why it lands hard for us (2026-06-07)

Faithful read of [moment.dev "Lies I was told… Pt 2"](https://www.moment.dev/blog/lies-i-was-told-pt-2). Eight objections to Yjs/CRDTs for live editing:
1. **Delete/recreate the whole doc per keystroke** (y-prosemirror, *by design*) → breaks position-mapping (comments/presence), undo, widget state.
2. **Rich-text impedance** — CRDTs can't natively model rich text (open research problem); Yjs round-trips ProseMirror transactions ↔ XML (lossy + costly).
3. **Tombstone GC (YATA ~30s)** — pointless cost unless truly masterless P2P.
4. **Schema-validation fragility** — a schema throw could *permanently delete* a node and propagate it; dangerous after offline edits across a version upgrade.
5. **Permissions awkward** — must predict a CRDT op's materialized effect vs. just inspecting a transaction.
6. **Availability claim hollow** — you depend on permissions/presence/durability services anyway, so "you're using the CRDT as a *networking protocol*, not an availability strategy."
7. **~100× harder to debug.**
8. **Their alternative:** server-authoritative **version-based rebasing** via `prosemirror-collab` (~40 LOC). **Concession:** CRDTs uniquely win only for *truly-masterless P2P*, which most apps don't need.

**Balance:** one team's opinion, no benchmarks, Yjs is evolving finer-grained updates (y-prosemirror PR #216). **But it lands hard *for us*** because we've already chosen a **central authoritative server + server-managed worktrees + branches-never-main + per-project RBAC**, and we're explicitly *not* betting on masterless availability — i.e. **essentially their recommended model.** So `prosemirror-collab` (server rebasing) is a **real contender alongside Yjs**, not an edge case:

- **Yjs** = huge off-the-shelf ecosystem (Hocuspocus, offline via `y-indexeddb`, presence providers, Graft reference, Tiptap/Milkdown collab bindings all assume Yjs) + easy offline re-merge — **but** real rich-text/CRDT pain (the 8 points).
- **prosemirror-collab** = lean, server-authoritative (matches our other decisions), no tombstone GC / schema-fragility, easy permission checks + debugging — **but** you build more yourself and lose the Yjs ecosystem (incl. the markdown-native editor collab bindings).

⇒ Sharpens **Key Decision #1** into a genuine discussion-phase fork. Note the coupling: choosing prosemirror-collab over Yjs also reshapes the editor decision (Milkdown/Tiptap *collab* bindings are Yjs-based) and the offline story (lose `y-indexeddb`, build reconnection on `changes(lastSeenVersion)`).

### Editor options — survey for our use case (2026-06-06)

Good options beyond Tiptap, sorted for *our* needs (collaborative markdown/HTML/Mermaid, Yjs binding, dual WYSIWYG+source, comments, clean-markdown→git).

**ProseMirror family** (richest Yjs ecosystem — `y-prosemirror` is the most battle-tested binding):

- **Tiptap** — safe frontrunner. Headless PM wrapper, largest extension ecosystem, official Yjs collab, community Mermaid extensions, `tkjaer/graft` end-to-end proof. Markdown via serializers → round-trip fidelity (risk #4) is *yours to test*. Commercial line at comments/history.
- **Milkdown** — most interesting alternative *for us*: PM + Yjs + **Remark** = **markdown-native**, so its model is a real markdown AST → directly **reduces the serialization-determinism risk (#4)** that Tiptap leaves to you. Plugin-driven, headless. Has an **official first-party Mermaid plugin** (`@milkdown/plugin-diagram`, `mermaid.render()`→SVG, remark-based so the source is a standard ` ```mermaid ` fence). Trade-off: **much smaller community/ecosystem**, fewer ready-made features (comments etc.).
  - *Mermaid, nuanced (two Milkdown levels):* the **Milkdown framework** has an **official** `@milkdown/plugin-diagram` (compose-your-own-plugins path). But **Milkdown Crepe** (the batteries-included editor most start from) does **not** support Mermaid natively — maintainer: *"I'll consider it after footnote and math blocks; blocker is no well-defined CodeMirror language support for mermaid."* Workaround = custom `renderPreview` calling `mermaid.render()`, or wire `plugin-diagram` manually. ([Milkdown discussion #1479](https://github.com/orgs/Milkdown/discussions/1479))
  - **Net on Mermaid effort:** roughly a **wash** — neither editor is zero-config for Mermaid in a production collab setup. Tiptap's community extension is the most drop-in; Milkdown has an *official* plugin but Crepe needs manual wiring. So Mermaid is **not** a deciding factor either way; the decision rests on the bigger axes (markdown-native serialization safety vs general-ecosystem breadth).
- **BlockNote** — Notion-style **block** editor on PM+Tiptap, built-in Yjs/Liveblocks collab, polished OOB UX. But **React-only** and a **block-JSON model that *exports* markdown** → weakest for clean minimal-diff git artefacts. Good only if Notion-blocks UX is a product goal.

**Non-ProseMirror:**

- **Lexical** (Meta) — fast, modern, lower-level. Caveats for us: more collab **infra is DIY**, and its Yjs binding **hardcodes the root node → ~one Lexical editor per Yjs doc** (a constraint given within-room multi-document). Pick only if performance-critical.
- **Slate** — React-only, very customizable but build-a-lot; `slate-yjs` less battle-tested. Hard to justify over PM family here.

**Source mode (dual-pane raw side):**

- **CodeMirror 6** — clear pick: modular, strong markdown mode, `y-codemirror.next`, lightweight, good mobile; Graft pairs it with Tiptap exactly so.
- **Monaco** — heavier, code-oriented; overkill for markdown source unless serious code editing is needed.

**Sort against our priorities:** clean-markdown→git → **Milkdown** > Tiptap > BlockNote · Yjs maturity → PM family > Lexical > Slate · *general* ecosystem (comments/many nodes) → **Tiptap** · **Mermaid** → ~wash (both need integration; Tiptap community drop-in vs Milkdown official-plugin/Crepe-manual) · OOB polish → BlockNote · source pane → CodeMirror 6.

**Synthesis (decision → discussion):** two-horse race — **Tiptap** (ecosystem + proven + Mermaid + Graft reference) vs **Milkdown** (markdown-native, structurally de-risks serialization). BlockNote trades markdown-cleanliness for block UX; Lexical/Slate hard to justify. CodeMirror 6 settled for the source pane regardless.

Sources: [Lexical vs Tiptap vs BlockNote (PkgPulse 2026)](https://www.pkgpulse.com/guides/tiptap-vs-lexical-vs-slate-vs-quill-rich-text-editor-2026), [Liveblocks editor-framework guide](https://liveblocks.io/blog/which-rich-text-editor-framework-should-you-choose-in-2025), [Milkdown + Yjs (Yjs docs)](https://docs.yjs.dev/ecosystem/editor-bindings/milkdown), [Milkdown collaborative editing](https://milkdown.dev/docs/guide/collaborative-editing).

### Preliminary lean — editor (user, 2026-06-06)

User is **leaning toward Tiptap** as the editor, citing its **large plugin ecosystem (including Mermaid)** and extensibility. Consistent with the research's frontrunner. *Recorded as a preliminary position — the firm decision belongs to the discussion phase.* Supporting check: community Tiptap Mermaid extensions exist and implement Mermaid as a code-block→SVG NodeView, so the CRDT holds only source text — the plugin approach aligns with the git-friendly serialization requirement. Verify third-party extension maturity before committing in build.
