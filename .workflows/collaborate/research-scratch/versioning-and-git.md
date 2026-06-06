# Versioning & Git — Research Findings

Topic: **versioning-and-git** (epic: collaborate)
Date: 2026-06-06
Scope: Git-backed storage of artefacts via GitHub/GitLab; diff/branch/merge/diff workflows; embedding git; the "Graft" reference; and the central hard problem — reconciling continuous real-time collaborative edits with discrete, semantically-meaningful git commits.

---

## 1. Overview

Collaborate wants artefacts (documents and other product-development assets) to live in Git, version-controlled through GitHub/GitLab, while simultaneously supporting **real-time multi-user editing**. These two models are in fundamental tension:

- **Real-time collaboration** is a *continuous*, character-granular, conflict-free stream. State converges automatically (CRDT/OT). There are no "commits" — every keystroke is an operation, and the canonical state is the merged op-log.
- **Git** is a *discrete*, snapshot-based, human-curated history. A commit is a semantically meaningful unit authored by a person, with a message, parents, and a tree. Merges are explicit, and conflicts are surfaced for human resolution.

The core architectural decision for this epic is **where the seam sits between these two models** and **how live edits get materialised into commits**. Almost every product in this space (GitBook, Decap/Netlify CMS, Tina, Ink & Switch's Upwelling/Patchwork) is essentially a different answer to that one question. The headline finding: **the most successful designs keep a CRDT as the live working state and treat git commits as an explicit, coarse-grained checkpoint event — never a per-keystroke or per-op mapping.** Git is the durable, reviewable, interoperable *archive*; the CRDT is the *working copy*.

A key clarifying finding on the reference input: **"Graft" (orbitinghail/graft) is NOT a git tool and is only loosely relevant** — see §6. The git concept of "grafts" (fake-ancestry in `.git/info/grafts`, now superseded by `git replace`) is a separate, unrelated thing and is not what the epic means.

---

## 2. Git-as-backend landscape

### 2.1 GitHub/GitLab as the backing store

Using GitHub/GitLab as the artefact store is well-trodden (Decap CMS, Tina, GitBook all do it). Two integration shapes:

- **GitHub App (recommended)** — install-based, fine-grained per-repo permissions, and **rate limits that scale with the number of repositories and org users** on an installation access token, rather than a flat cap. This is the right model for a multi-tenant product. ([GitHub App rate limits](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/rate-limits-for-github-apps))
- **OAuth App** — flat **5,000 req/hour per OAuth app** (15,000 if owned by a GHEC org), and **does not scale**; the limit is shared across all of a user's apps/PATs acting on their behalf. Fine for low-volume editor flows, weak as a high-throughput backend. ([OAuth rate limits](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/rate-limits-for-oauth-apps))

GitLab has an analogous model (GitLab App / OAuth + per-instance rate limits). Decap and GitBook both support GitHub **and** GitLab backends, so dual-provider support is realistic but doubles the integration surface.

**Rate-limit implication for live editing:** if every edit session tried to commit frequently, an app could burn its budget fast. This reinforces the §3 conclusion: **commits must be coarse and debounced, not per-edit.** Monitor via response headers (`X-RateLimit-*`) and the `GET /rate_limit` endpoint. ([REST rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api))

### 2.2 Programmatic commit/branch/merge/diff via the Git Data API

You do **not** need a working directory on the server. GitHub's **Git Data API** lets you build commits from raw objects:

1. `POST .../git/blobs` — create blob(s) for file content.
2. `POST .../git/trees` — assemble a tree from blob SHAs (and a `base_tree` for incremental change). **Limit: 100,000 entries / 7 MB when using the recursive parameter**; responses set `truncated: true` if exceeded, requiring sub-tree-at-a-time traversal. ([Trees API](https://docs.github.com/en/rest/git/trees))
3. `POST .../git/commits` — create a commit pointing at the tree, with author/committer and parent SHAs.
4. `PATCH .../git/refs/heads/{branch}` — fast-forward (or force) the branch ref to the new commit.

Branches = create/update refs. Merges = `POST .../merges` (server-side merge) or PR-based. Diffs = compare API (`GET .../compare/{base}...{head}`) or fetch patch/diff media types. This is exactly the toolkit Decap/Tina/GitBook use under the hood.

### 2.3 Embedding git in the app

- **isomorphic-git** — pure-JS git for Node + browser, "bring your own" filesystem (pairs with **LightningFS**) and HTTP client; can fetch/push to GitHub/GitLab. Best when you want git *in the client/edge* without native deps. ([isomorphic-git](https://isomorphic-git.org/))
- **libgit2** — portable C library, bindings for Rust/Node (nodegit)/Python/.NET. Fast, full-featured, but a native dependency. Best server-side when performance matters. ([libgit2](https://github.com/libgit2/libgit2))
- isomorphic-git deliberately did **not** wrap libgit2, trading raw speed for portability and flexibility.

For most server-backed architectures, **calling the GitHub/GitLab REST Git Data API directly is simpler than embedding git at all** — no local clone, no disk state to manage, native to the hosting platform. Embedding git (isomorphic-git/libgit2) becomes attractive only for offline/edge clients or when you need local history operations without a round-trip.

### 2.4 Large files / Git LFS concerns

Git is a poor store for large or binary artefacts:

- GitHub warns at **50 MiB**, blocks pushes over **100 MB** per file. Repos should stay **< 1 GB (ideal), < 5 GB (soft cap)** before support intervenes. ([About large files](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github))
- **Git LFS** stores pointers in-repo and blobs out-of-band (per-file cap 5 GB), with **storage + bandwidth quotas** (10 GiB/10 GiB on Free/Pro; 250 GiB on Team/Enterprise). Collaborators without LFS configured only get pointer files. ([Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage))

**Implication:** keep text/structured artefacts in git; push images, exports, attachments, and CRDT binary snapshots to object storage (S3/R2) and reference them — do **not** dump them in the repo or even LFS unless the quota economics are understood.

---

## 3. The live-edits-to-commits seam (the core problem)

This is the heart of the epic. The problem: a CRDT (e.g. Yjs/Automerge/Loro) produces a continuous, conflict-free op-stream; git wants discrete, authored, message-bearing commits. **When does a live session become a commit, who authors it, where are the boundaries, and how do branches/merges interact with a live session?**

### 3.1 Why a naive 1:1 mapping fails

- **Per-keystroke/per-op commits** are useless: they overwhelm reviewers, blow rate limits, and have no semantic meaning. Upwelling's explicit lesson: *"Keystroke Granularity Is Wrong"* — fine-grained per-keystroke suggestions overwhelm reviewers; named intentional units (like git commits) scale. ([Upwelling](https://www.inkandswitch.com/upwelling/))
- **CRDT snapshots are not git snapshots.** In Yjs, a "snapshot" is a *lightweight reference into existing history* (a state vector + delete set), not stored content; Yjs has `UndoManager` but **no built-in history browsing or branching**. Deriving git commits from a Yjs doc therefore requires custom checkpoint logic — Yjs gives you the substrate (deterministic diff between any two state vectors) but not the version-control UX. ([Yjs versioning](https://www.palanikannan.com/blogs/version-history-and-snapshots-in-yjs), [Yjs vs Automerge vs Loro](https://www.pkgpulse.com/guides/yjs-vs-automerge-vs-loro-crdt-libraries-2026))

### 3.2 The proven pattern: CRDT = working copy, git commit = explicit checkpoint

The strongest prior art is **Ink & Switch's Upwelling and Patchwork** (built on Automerge), which set out to do *exactly* this — combine real-time collaboration with version control. Their model:

- **Live editing happens inside a unit** (a "draft" in Upwelling; the doc itself in Patchwork's Edit Groups). The CRDT is always the live state.
- **A draft/layer is the commit-equivalent** — a *named, intentional* set of changes (e.g. "Copyedit Section 2"), reviewed and merged onto a linear "stack" with full attribution. This is the git-commit analogue, deliberately coarse. ([Upwelling](https://www.inkandswitch.com/upwelling/))
- **Automerge computes exact diffs between any two points in history** without heuristics, because the full edit history is retained — so the diff for review is precise, not a textual 3-way guess. ([Patchwork notebook](https://www.inkandswitch.com/patchwork/notebook/2024-version-control/05/))
- **"Formality on demand"** (Patchwork Edit Groups): contributors edit directly with no branches/suggestions; **after** an editing session they *retroactively* group related edits and attach rationale. Groups can be spatial (a rewritten section) or scattered (a search-and-replace across the doc). The reviewer reverts disagreeable changes rather than approving each. This decouples *when you edit* from *when you impose commit structure*. ([Edit Groups](https://www.inkandswitch.com/patchwork/notebook/2024-version-control/05/))

This maps cleanly onto git: **a "draft"/"edit group" is materialised as a git commit (or a squashed PR) at merge time.** The CRDT op-log is the source of truth for the live session; git receives the *distilled* result.

### 3.3 Concrete answers to the seam questions

- **When do live edits get committed?** On an explicit boundary, not continuously. Candidate triggers (combine several):
  - **Explicit user action** — "save version" / "merge draft" / "publish" (most semantically meaningful; matches GitBook change-request merge → commit).
  - **Session/idle debounce** — flush the CRDT to a git commit after N minutes of inactivity or session end (durability/checkpoint commits, possibly to a side branch).
  - **Editorial-workflow transition** — entering review / approving moves content to a branch + PR (Decap model).
- **Who authors the commit?** For single-author drafts, the editor. For **co-edited** drafts there is no single git author — options: (a) the *merger/publisher* is the commit author with co-authors listed via `Co-authored-by:` trailers (git's native multi-author mechanism), or (b) attribute per-change using CRDT op authorship and split into per-author commits. Upwelling preserves full per-change attribution in the CRDT and surfaces it; git trailers are the lossy projection of that.
- **How are commit boundaries chosen?** Three viable strategies, in increasing fidelity:
  1. **Explicit/manual** — user names and merges a draft = one commit (Upwelling). Simplest, most meaningful.
  2. **Retroactive grouping** — auto-capture everything, let users group post-hoc into commits (Patchwork Edit Groups).
  3. **Heuristic auto-segmentation** — split by author + time gaps + spatial locality. Useful for *suggesting* boundaries but should not be the only mechanism (semantic intent can't be inferred from ops alone).
- **How do branches/merges interact with live sessions?** Upwelling's **"floating drafts"** is the key idea: when one draft merges onto the stack, **all other in-progress drafts automatically rebase on top of it**, so concurrent live editors see merged changes immediately and resolve semantic inconsistencies *before* their own merge — *"no surprises when the draft is merged."* This is the collaborative analogue of keeping feature branches rebased on main.

### 3.4 The irreducible hard part: semantic vs syntactic conflicts

CRDTs guarantee *syntactic* convergence (everyone ends at the same bytes) but **not semantic correctness**. Upwelling's canonical example: two writers independently changing "soft"→"frosty" and "soft"→"softy" can CRDT-merge into nonsense like **"frostysoft"**. The lesson across all sources: **automatic merge eliminates conflict *markers*, but human judgement is still required for semantic conflicts** (terminology consistency, contradictory rewrites). Therefore: surface auto-merged regions for *review* even though they don't "conflict" in the git sense. Do **not** assume CRDT auto-merge removes the need for human review. ([Upwelling](https://www.inkandswitch.com/upwelling/), [OT vs CRDT](https://www.tiny.cloud/blog/real-time-collaboration-ot-vs-crdt/))

---

## 4. Branching / merging / diff strategy

### 4.1 How comparable tools map the seam to git

- **GitBook** — bi-directional Git Sync, but tellingly **real-time collaboration is disabled when Git Sync is enabled / space is public**. Live edits and git sync are kept in *separate modes*. A **change-request merge produces one commit**, message templated as `GITBOOK-{n}: {subject}`. This is a strong signal that fully unifying live editing and git is hard enough that even GitBook segregates them. ([Live edits](https://gitbook.com/docs/collaboration/collaboration/live-edits), [Commits](https://gitbook.com/docs/getting-started/git-sync/commits), [Git Sync](https://gitbook.com/docs/getting-started/git-sync))
- **Decap CMS (ex-Netlify CMS)** — default: **save → direct commit to the publication branch**. With **Editorial Workflow** enabled: each unpublished entry gets its **own branch + a PR**; saving creates commits on that branch; publish = merge PR. Clean mapping of "draft → branch → PR → merge". ([Editorial Workflows](https://decapcms.org/docs/editorial-workflows/))
- **Tina CMS** — similar git-backed commit-on-save, with editorial/PR workflows layered on.
- **Automerge/Patchwork** — branches and merges are **CRDT-native** (clone doc → edit → merge with deterministic conflict-free join + exact diffs). No textual 3-way merge, no conflict markers; branch/merge is fast and low-ceremony. ([Automerge](https://github.com/automerge/automerge), [Patchwork](https://www.inkandswitch.com/project/patchwork/))

### 4.2 Recommended strategy shape

- **Diffs:** compute *semantic* diffs from the CRDT history (Automerge/Yjs can diff two state vectors exactly) for the *in-app* review UX; project to *textual* git diffs only at commit/PR time for git-native consumers. Two diff representations, two audiences.
- **Branches:** map a "draft"/"workspace" to a git branch. Keep drafts rebased ("floating") on the trunk so live editors see merged trunk changes early.
- **Merges:** prefer **PR-based merges** (squash to one semantic commit per draft) for the git side; use **CRDT merge** for the live side. The CRDT merge is the real reconciliation; the git merge is a clean replay of the distilled result.

---

## 5. Recommended direction

**Adopt a two-layer model: CRDT working state + git archive, joined by explicit, coarse checkpoints.**

1. **Live layer = CRDT** (recommendation: **Yjs** for mature editor bindings/ecosystem, or **Automerge/Loro** if rich native history/branching is a first-class requirement). The CRDT op-log is the source of truth during editing. Persist CRDT binary updates to object storage / a DB for durability, **not** to git.
2. **Archive layer = git** via the **GitHub/GitLab Git Data API** behind a **GitHub App** (scaling rate limits, per-repo permissions). Materialise commits from the CRDT only at explicit boundaries.
3. **Commit boundary = an explicit "version/draft/publish" event**, optionally augmented by idle-debounced durability checkpoints to a side branch. Default to **Upwelling-style named drafts** (→ squashed PR commit) with **Patchwork-style retroactive edit-grouping** as the power-user refinement.
4. **Authorship:** publisher as commit author + `Co-authored-by:` trailers derived from CRDT op authorship; retain full fine-grained attribution in the CRDT for the in-app history view.
5. **Branch/merge:** draft = branch (kept rebased/floating on trunk); publish = squash-merge PR. CRDT handles syntactic reconciliation; **always surface auto-merged regions for human semantic review**.
6. **Large/binary artefacts and CRDT snapshots → object storage**, referenced from git; keep the repo lean (text + structured artefacts only).
7. Treat **Graft as a *candidate persistence/edge-sync substrate*, not a versioning solution** (see §6) — interesting for offline-first durability of the CRDT/SQLite layer, orthogonal to the git seam.

This keeps git as a *clean, reviewable, interoperable archive* (other tools, humans, and CI can consume it normally) while giving editors a true real-time experience, and it avoids the dead-end of trying to map every op to a commit.

---

## 6. The "Graft" reference — what it is and its relevance

**Graft = `orbitinghail/graft`**, an open-source **transactional storage engine** for *lazy, partial, strongly-consistent replication* aimed at edge/offline-first/distributed apps. It is **not a git tool and has no commit/branch/merge VCS semantics in the git sense.** ([github.com/orbitinghail/graft](https://github.com/orbitinghail/graft), [graft.rs internals](https://graft.rs/docs/internals/))

What it actually is, architecturally:
- **Volumes** = logical data views over time, composed of **Snapshots** (immutable views defined by **LSN ranges** in a log), containing **Segments** (deduplicated, Zstd-compressed pages, up to 64/frame), of **Pages** (the data unit).
- **Page-granular, schema-agnostic** updates: "turns object storage into a transactional system" supporting consistent updates to *subsets* of data without imposing a format. Most commonly used via a **SQLite extension** (so it's "SQLite on object storage"). ([sqlite docs](https://github.com/orbitinghail/graft/blob/main/docs/sqlite.md))
- **Serializable Snapshot Isolation**; lock-free reads on immutable snapshots; commits are **strictly serialized via OCC** (validate base snapshot still current → global write lock → append commit with monotonically increasing LSN → abort on conflict).
- **As of summer 2025, Graft removed all middleman services** — clients (SQLite or otherwise) talk **directly to object storage** (e.g. S3) for reads/writes to Volumes. Push does **rollup** (dedup/compress many local commits into one remote commit via conditional writes); pull streams only missing commits, pages loaded on-demand. ([Graft README](https://github.com/orbitinghail/graft), ["Stop syncing everything"](https://sqlsync.dev/posts/stop-syncing-everything/))
- **Status: Alpha** — contact maintainers before production use.

**Relevance to this epic:** Graft has *commit-like* (LSN/snapshot, OCC) semantics but **no branching/merging** — "divergence requires manual intervention." So it is **not** a substitute for git-based versioning. Where it *could* matter: as a **persistence/edge-replication substrate** for the live layer (e.g. durable, offline-first, partial-sync storage of CRDT state or a SQLite-backed artefact store) — i.e. an alternative to plain object storage or Postgres for layer (1) above. It is *orthogonal* to the CRDT↔git seam, not a solution to it. **Recommendation: note it as a possible persistence option, do not treat it as the versioning mechanism.**

(Disambiguation: the git feature called "grafts" — fake parent ancestry in `.git/info/grafts`, now deprecated in favour of `git replace` — is a different, unrelated thing and almost certainly not what the epic means.)

---

## 7. Key decisions & risks

**Decisions to make:**
- **CRDT choice** — Yjs (ecosystem/bindings) vs Automerge/Loro (native history & branching). Trades editor-integration maturity against built-in version-control primitives.
- **Commit-boundary policy** — explicit-only, retroactive grouping, heuristic auto-segmentation, or a blend. Default: explicit + optional retroactive grouping.
- **Server-side git mechanism** — direct GitHub/GitLab Git Data API (simplest, recommended) vs embedding isomorphic-git/libgit2 (needed only for offline/edge local history).
- **Single vs dual provider** (GitHub *and* GitLab) — doubles integration surface; decide early.
- **Authorship model** — publisher + co-author trailers vs per-author commit splitting.
- **What lives in git vs object storage** — text/structured in git; binaries, exports, CRDT snapshots in object storage.

**Risks:**
- **Semantic merge failures** — CRDT auto-merge produces convergent-but-nonsensical results ("frostysoft"); auto-merge is *not* a substitute for human review. (High likelihood, medium impact — mitigate with mandatory review of auto-merged regions.)
- **Rate limits / API throughput** — frequent commits exhaust GitHub budgets; mitigate with coarse, debounced commits and GitHub App scaling limits.
- **Repo bloat** — committing snapshots/binaries degrades clone/sync; mitigate via object storage + lean repos (< 1 GB ideal).
- **Two-source-of-truth drift** — if both git (external commits) and the CRDT can be edited, reconciling external git commits back into the live CRDT is a *second* hard seam. GitBook's response was to **forbid simultaneity** (real-time off when Git Sync on). Decide whether external git edits are allowed during live sessions, and how they re-enter the CRDT.
- **Attribution loss** — projecting many co-authors and fine-grained CRDT authorship onto coarse git commits loses fidelity; keep the rich history in the CRDT layer.
- **Graft maturity** — Alpha; not production-ready; don't put it on the critical path yet.
- **CRDT history growth** — retaining full op-history (needed for exact diffs) grows unbounded; need compaction/snapshotting strategy that preserves diffability at chosen checkpoints.

---

## 8. Open questions

1. **Bi-directional or one-way?** Is git a write-only archive of the live layer, or can users also commit *in* GitHub/GitLab and have those flow back into the live CRDT? The reverse direction is a distinct, harder reconciliation problem (and the reason GitBook segregates the modes).
2. **What is the unit of a "commit"** in product terms — a doc save, a published version, a reviewed draft, an edit group? This drives the whole UX.
3. **Granularity of git history** users actually want — every checkpoint, or only published versions? Side-branch for durability checkpoints + clean trunk for published versions?
4. **Multi-artefact transactions** — when one logical change spans several files/artefacts, is that one commit (atomic) or many? (Argues for tree-based commits via the Git Data API.)
5. **Conflict UX** when external git history diverges from live state — three-way merge surfaced to whom, in what representation (semantic vs textual)?
6. **Does the epic want offline-first?** If yes, that elevates embedded git (isomorphic-git) and/or Graft from "nice to have" to architecturally central.
7. **Identity mapping** — app users ↔ git authors/committers; how are commits attributed when the app acts via a GitHub App installation token rather than as the user?

---

## 9. Sources

- Graft (storage engine): https://github.com/orbitinghail/graft
- Graft internals: https://graft.rs/docs/internals/
- Graft + SQLite: https://github.com/orbitinghail/graft/blob/main/docs/sqlite.md
- "Stop syncing everything" (SQLSync/Graft rationale): https://sqlsync.dev/posts/stop-syncing-everything/
- Ink & Switch — Upwelling (real-time + version control for writers): https://www.inkandswitch.com/upwelling/
- Ink & Switch — Patchwork project: https://www.inkandswitch.com/project/patchwork/
- Patchwork notebook — Edit Groups: https://www.inkandswitch.com/patchwork/notebook/2024-version-control/05/
- Patchwork notebook — History and diffs with Automerge: https://www.inkandswitch.com/patchwork/notebook/08/
- Automerge (CRDT + version control): https://github.com/automerge/automerge
- Yjs version history & snapshots deep dive: https://www.palanikannan.com/blogs/version-history-and-snapshots-in-yjs
- Yjs vs Automerge vs Loro (CRDT libraries 2026): https://www.pkgpulse.com/guides/yjs-vs-automerge-vs-loro-crdt-libraries-2026
- OT vs CRDT for real-time collaboration: https://www.tiny.cloud/blog/real-time-collaboration-ot-vs-crdt/
- GitBook live edits: https://gitbook.com/docs/collaboration/collaboration/live-edits
- GitBook Git Sync: https://gitbook.com/docs/getting-started/git-sync
- GitBook commit messages/autolink: https://gitbook.com/docs/getting-started/git-sync/commits
- Decap CMS editorial workflows: https://decapcms.org/docs/editorial-workflows/
- GitHub Git Data — Trees API (limits): https://docs.github.com/en/rest/git/trees
- GitHub App rate limits: https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/rate-limits-for-github-apps
- GitHub OAuth app rate limits: https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/rate-limits-for-oauth-apps
- GitHub REST rate limits: https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
- GitHub large files: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github
- Git LFS: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage
- isomorphic-git: https://isomorphic-git.org/
- libgit2: https://github.com/libgit2/libgit2
