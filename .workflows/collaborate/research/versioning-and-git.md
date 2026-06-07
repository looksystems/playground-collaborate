# Research: Versioning And Git

Git-backed storage and version control for collaborative artefacts via GitHub/GitLab: diffs, branching, merging, and the hard seam of reconciling real-time collaborative edits with discrete git commits. The most pre-explored of the unstarted `collaborate` topics — its core machinery emerged as a byproduct of the `document-editing` and `chat` research passes. This pass **harvests what's already established and resolves the open policy decisions** rather than starting cold.

## Starting Point

What we know so far:
- **Prompted by:** Most pre-explored of the unstarted `collaborate` topics. The CRDT⇄git machinery was worked out as a byproduct of `document-editing` and `chat`. This pass harvests and ratifies rather than re-deriving.
- **Starting point:** resolve open policy decisions (see below), validate the carried-forward machinery, and fill the two genuine gaps (GitLab adapter / host-agnostic interface; the unexamined `rtgh` reference).
- **Constraints:** carry forward already-explored machinery — don't re-derive it.
- **Reference input:** Graft (`tkjaer/graft`) — working recipe for the git-seam reconciliation.

### Already explored — carry forward, don't re-derive

- **The CRDT⇄git seam, both directions.** Debounced commit at a boundary (~60s idle, flush on disconnect, no-op suppression, server as commit point). External git changes reconciled back into the live doc via push-webhook + `node-diff3` 3-way merge with last-committed text as the merge base (working recipe from `tkjaer/graft`).
- **Unit model:** `room = project/branch worktree`; server-managed worktrees; branches-never-main; idiomatic PRs/merges.
- **Host integration shape:** GitHub adapter proven; host-agnostic "GitHub adapter + GitLab twin" as a thin swappable layer.
- **Serialized-clean-text-as-artefact** (not opaque CRDT state) as the committed form.
- **From chat:** lazy worktree creation; conversation archived at the merge boundary (optional); abandoned-session disposition (user-directed archive/discard).

### Open — what this pass owns

1. **Commit-boundary ratification** — debounced vs explicit-save vs on-PR-action vs a mix.
2. **`node-diff3`-on-markdown adequacy** in agent-heavy, no-human-present flows — manual MergeView fallback vs auto-resolution policy.
3. **Multi-author commit attribution** — `Co-authored-by:` trailers vs commit-per-author-flush. Co-owned with `ai-agents`.
4. **Snapshot retention & GC** — fine-grained live history vs git handover.
5. **The GitLab adapter and the concrete host-agnostic interface.**
6. **Branch/PR/merge workflow UX** surfaced in-product.
7. **GitHub Next's "Realtime GitHub" / `rtgh`** (lostintangent) — flagged but never investigated.

---

## Harvest — what's already established (carried forward)

This topic's core machinery was worked out as a byproduct of `document-editing` and `chat`, plus two dedicated background passes (`research-scratch/versioning-and-git.md`, `research-scratch/versioning-and-git-gitlab-parity.md`). Folded in here as primary input so this file is self-contained; the open decisions follow.

### H1. The two-layer model — CRDT working copy + git archive

The foundational shape (from `document-editing`, confirmed by user): **the CRDT is the live working state; git commits are an explicit, coarse-grained checkpoint event — never a per-keystroke or per-op mapping.** Git is the durable, reviewable, interoperable *archive*; the CRDT is the *working copy*. The committed form is **serialized clean text** (markdown/HTML/Mermaid), not opaque CRDT state. CRDT binary updates persist to object storage / a DB for live durability — **not** to git.

Prior art that proves the pattern: Ink & Switch's **Upwelling/Patchwork** ("named draft / edit-group = the commit-equivalent", "formality on demand", "keystroke granularity is wrong"); GitBook (change-request merge → one commit); Decap (draft → branch → PR → merge).

### H2. The git seam operates in BOTH directions

Versioning is not one-directional. Changes originate at either level and both must stay convergent (user framing, confirmed):

- **(a) CRDT-server level** — live editors + in-doc agents mutate the `Y.Doc`; CRDT auto-merges. The **(a)→(b)** path debounce-serializes to clean text and commits to git.
- **(b) git level** — external commits, PR merges, branch advances (`main` moving), manual file edits, filesystem/terminal agents. The **(b)→(a)** path must detect these and reconcile them back into the live CRDT.

**Graft (`tkjaer/graft`) proves (b)→(a):** a git **push webhook** watches the host; on an external change to a file with a live room it runs a **3-way merge** (base = stashed `savedContent` = last-committed text, ours = live doc, theirs = git HEAD) and applies the result inside a `doc.transact` so all clients converge — the exact mirror of the (a)→(b) debounced commit, with loop-avoidance skipping the server's own commits.

> NB on naming: the *reference* tool is `tkjaer/graft` (the git-app + VSCode-client editor). It is **not** `orbitinghail/graft` (a SQLite-on-object-storage edge-replication engine) — that one is only loosely relevant, a possible persistence substrate, not the versioning mechanism.

### H3. Unit model — room = project/branch worktree

(From `document-editing`, supersedes Graft's per-file-room shape for our design.)

- **Room = a project at a branch** you join or leave — the sync boundary, not a single file.
- **Projects partition files** (no overlap) → no cross-project contention; aligns with per-project RBAC.
- **Server manages real local worktrees and runs real git** — genuine git client doing `merge`/branch/PR against the remote, not REST file-writes.
- **Within a room, per-document `Y.Doc`** for live editing (confirmed).
- **Always on branches, never on `main`** — live editing happens on a branch worktree; integration to `main` is plain idiomatic git (rebase/merge/PR) as human-triggered actions. This **bounds the high-risk CRDT↔git seam to within a single branch**; branch→main is conventional git with normal conflict resolution. De-risks the whole topic.
- **Lazy worktree creation** (from `chat`): a room's worktree is created on join, evicted on idle. Cost model = disk + git processes per *live* project/branch, not per-file room count.

### H4. Host integration — host-agnostic interface is realistic (GitHub adapter + GitLab twin)

From the dedicated GitLab-parity pass. A single `GitBackend` interface serving both hosts is realistic for the **data plane**; the **auth/identity plane leaks** and must be a per-adapter capability.

**Clean / host-agnostic (6 of 7 operations):**
- `resolveRef`, `createBranch`/`deleteBranch`, `compare` — direct ref/branch/compare endpoints both sides.
- `commit(branch, message, author, fileActions[], baseSha?)` — **GitHub fans out** to blobs→tree(`base_tree`)→commit→PATCH-ref (~4 calls); **GitLab is one** `POST .../repository/commits` with an `actions[]` array (create/update/delete/move/chmod). GitLab's single-call multi-file commit is *simpler*.
- `openMergeRequest` — GitHub "pull request" vs GitLab "merge request"; same shape, different nouns.
- `verifyWebhook` / `parsePushEvent` — both HMAC-SHA256 push webhooks; differ in header names (`X-Hub-Signature-256` vs `webhook-signature: v1,…` over `id.timestamp.body`) and field names; GitLab truncates `commits[]` at 20 (fetch-the-rest fallback). Absorbable behind a parser.

**Where it leaks:**
- **(L1) Identity / token acquisition — the one genuine divergence.** GitHub App = install once, mint short-lived (~1h) installation tokens on demand, rate-limit scales with installation. **GitLab has no install-identity equivalent** — choose between (i) **OAuth-delegated** commits with each user's `write_repository` token (commits are literally the user's; simplest attribution; but hold/refresh per-user tokens) or (ii) **project/group access tokens** backed by an auto-created **bot user** (stable per-tenant service identity, doesn't consume a seat; but provisioned ahead of time, not minted on demand). Model as explicit capability `identityModel: "app-installation" | "oauth-user" | "resource-bot"`.
- **(L2) Committer mutability.** GitHub: author+committer both settable. GitLab: **author settable, committer forced to the authenticated (bot/user) identity.** Expose `author` always; treat `committer` as best-effort (`committerSettable: boolean`).
- **(L3) Atomicity failure modes.** GitLab single-call commit is atomic by construction; GitHub's multi-step sequence can partially fail (orphan blobs/trees) → adapter-internal compensation. Same contract, different internal robustness work.
- **(L4) Base URL + capability detection.** Self-managed GitLab and GHES both need configurable base URL + feature-detection (webhook signing, action types, API version). `capabilities()` probe from day one; don't assume cloud parity per instance.
- **(L5) REST suffices for the write path** on both — no GraphQL needed for commit/branch/webhook ops.

**Rate limits** differ in shape (GitHub App scales with tenancy; GitLab.com flat 2,000 req/min per user, admin-tunable/often uncapped self-managed) but both demand the same defensive behaviour: **coarse/debounced commits + honour `RateLimit-*`/`Retry-After` headers**. Coarse-commit design (H1) makes GitLab's flat budget fine.

**Attribution mechanism is at full parity:** `author_*` fields + `Co-authored-by:` trailers (a plain git message convention, host-agnostic; GitLab even exposes a `%{co_authored_by}` squash-template placeholder). Only the committer field is less malleable on GitLab (L2).

---

## Open decisions — what this pass owns

The agenda for this session. Several are *partially* pre-answered by the harvest above; the job is to ratify, fill the gaps, and surface remaining tradeoffs.

1. **Commit-boundary ratification** — debounced vs explicit-save vs on-PR-action vs mix. *(document-editing logged a steer: "configurable — explicit + debounce", never per-keystroke. Ratify the default and the configurability surface.)*
2. **`node-diff3`-on-markdown adequacy** in agent-heavy, no-human-present flows — manual MergeView fallback vs auto-resolution policy. *(document-editing's session/agent-edit model narrowed this: one primary edit-capable agent per session → no agent-vs-agent collisions; residual surface is live-session ⇄ external git, configurable conflict policy, block/queue default. Confirm whether that fully closes it.)*
3. **Multi-author commit attribution** — `Co-authored-by:` trailers vs commit-per-author-flush vs attribute-to-save-triggerer. Co-owned with `ai-agents`. Mechanism parity confirmed (H4); the *policy* is open.
4. **Snapshot retention & GC** — fine-grained live history vs git handover. How long is CRDT/checkpoint history kept before git is the system of record; how is growth bounded.
5. **The GitLab adapter and concrete host-agnostic interface** — largely answered by H4; ratify the `GitBackend` shape and the `identityModel` capability boundary.
6. **Branch/PR/merge workflow UX** surfaced in-product — how branches, PRs, merges, and conflict resolution appear to users who aren't thinking in git terms.
7. **GitHub Next's "Realtime GitHub" / `rtgh`** (lostintangent) — a second, institutionally-backed take on real-time edits over git; flagged in `document-editing` open-Q #12, never investigated. Candidate for a deep dive.

---

## Session resolutions (2026-06-07)

### R1. Agent edit model — propose-approve, not direct co-write (user)

Refines (and partly supersedes) `document-editing`'s "one primary edit-capable agent edits the CRDT directly" model:

- **The human sees and owns the live document.** The agent does **not** co-write the CRDT as an equal author.
- **The agent offers diffs and asks permission** — the **same permission flow as Claude Code** (propose an edit → human accepts / rejects / accept-all-in-session auto-accept toggle).
- **Consequences:**
  - **Multi-author attribution (open decision #3) falls out for free** — this is exactly Claude Code's model: the **human is the committing author**; the agent rides along as a **`Co-authored-by:` trailer** on the diffs the human accepted. No commit-per-author-flush, no "who really wrote this" ambiguity. Mechanism parity already confirmed (H4), so this works identically on GitHub and GitLab.
  - **The scary "no-human-present auto-merge" case shrinks** (open decision #2) — agent edits are never unattended writes into the live doc; a human is in the loop approving. The hard conflict surface stays bounded to live-session ⇄ external-git (level b), as `document-editing` already narrowed.
  - **Tension to stay deliberate about:** this pulls the agent *out* of the CRDT as a direct writer. The earlier "agent edits CRDT, converges automatically" framing is superseded for the approval-gated flow. (An always-in-doc agent that writes level-(a) ops directly may still exist as a separate mode — not yet reconciled.)

### R2. Two commit boundaries, not one (user) — ratifies decision #1

The commit boundary isn't a single policy — there are **two distinct boundaries** with different philosophies:

- **(a) CRDT → server worktree (local commit).** *More freedom.* Free (local git — no API, no rate limit), so be liberal: **debounced auto-commit** (~60s idle, GitDoc-style), **error-gated** (never checkpoint a structurally-broken artefact — GitDoc refuses to commit files with pending errors; our analogue is invalid markdown/Mermaid/HTML). Provides durability + fine-grained recovery points on the branch worktree.
- **(b) server worktree → remote (push).** *More purposeful.* This is where rate limits, outside-world visibility, and semantic meaning live. Triggered by a **deliberate action** — "save version" / publish / PR. Coarse and authored.

**Why this matters:**
- **Dissolves the rate-limit concern** (scratch §2.1 / §6): the costly thing was always frequent *remote* commits, but boundary (a) never touches the remote. Coarse pushes at (b) keep GitLab's flat per-user budget (and GitHub's) comfortable.
- **Durability is decoupled from (b):** in-flight work is already durable via CRDT persistence to object storage (H1) + liberal (a) commits. So (b) is **publish, not backup** — it can be purely purposeful without risking data loss.
- **Composes with "always on branches, never main" (H3):** (a) accumulates on the branch worktree; (b) publishes the branch; PR→main is the most purposeful, human-gated boundary of all.
- **Corroboration:** GitDoc (lostintangent) independently validates the (a)-side stance — debounced, error-gated, coarse auto-commit-on-save, never per-keystroke (deep-dive F6).

**Open at (b):** does the push *squash* the noisy (a) history into a clean semantic commit, or *preserve* the fine-grained trail on the remote? Ties directly to retention/GC (decision #4). — **resolved by R3** (squash / preserve / reorganise, configurable).

### R3. Squash / preserve / reorganise at push (b) — configurable, three modes (user)

Resolves R2's open sub-question. Not a binary — a **third, curation mode**:

- **squash** → collapse the (a)-trail into one commit (clean, lossy).
- **preserve** → push the raw error-gated (a)-trail as-is (complete, noisy).
- **reorganise** → curate the (a)-trail into **logical slices** before it crosses to the remote. This is Ink & Switch Patchwork's **"formality on demand" / edit-groups** (scratch §3.2): capture liberally, impose meaning retroactively.

**Why reorganise is the interesting default:**
- **It rescues attribution (closes review F5).** Blind squash destroys the per-diff `Co-authored-by` trail; reorganising re-slices from the underlying accepted-diff record, so each logical slice carries its *own* correct co-author trailers. Attribution survives because you slice from the fine-grained truth rather than flattening it.
- **The slicer is an agent job under R1.** "Group these 40 autosaves into 4 logical commits with messages" fits the propose-approve flow exactly: agent proposes the slicing, human accepts/adjusts. AI-assisted commit curation.
- **Hard dependency → retention:** reorganising requires the fine-grained (a)-trail *with per-diff authorship* to exist at publish time. So the raw trail is load-bearing at least up to (b). What survives *after* publish — **resolved by R6/R9/R10**: a changeset-level attributed record always exists locally via the continuous (a) checkpoints; archiving preserves that floor by default, only the per-op layer decays.

### R4. Attribution model — graceful degradation across tiers; git = accountability, not authorship (user)

Attribution is genuinely harder in multiplayer, and git's single-author model is the wrong frame to force it into. Resolution: **let each tier express the attribution it can.**

- **CRDT server rendition** — **real blow-by-blow attribution**. Every op carries its author (human or agent). This is the complete, faithful record — and the *only* place full multiplayer authorship lives.
- **Local git (a)** — intermediate; session-level.
- **Remote commits/branches (b)** — **the session owner is accountable.** The git commit records *who is responsible*, not a faithful authorship breakdown.

**The key move: separate accountability from authorship.** A git commit from a multiplayer session names the **accountable session owner** as author/committer, with participants (humans + agents) as `Co-authored-by:` trailers; the faithful who-did-what stays in the CRDT layer, which can actually express it. More honest *and* more useful than a fabricated single author.

**Closes review F4 (autonomous / no-human-approver attribution).** F4 flagged that R1's "human approves → human authors" collapses under accept-all / headless agent runs. R4 answers it: **the session owner is accountable regardless of moment-to-moment approval** — an autonomous agent session rolls up to whoever owns the session. (Convergence check **resolved (R5, user-agreed):** yes — the session owner is always the **responsible human**; an agent can't be accountable, so an agent-looking session rolls up to the human who launched it.)

**Implication for retention (decision #4):** if the CRDT layer is the *system of record for authorship*, GC-ing it loses faithful attribution forever. There may be a reason to retain a serialized attribution log even after the live CRDT state is collected. — *feeds #4*.

### R5. Layered granularity — undo is CRDT, git (a) is checkpoints (user)

Closing clarification on R4's "session owner is always the responsible human" (agreed → F4 fully closed), plus a refinement of R2: **local git (a) commits are *checkpoints*, not the undo substrate.** Undo/redo comes from the CRDT (Yjs `UndoManager`), so the fine-grained "step back" affordance never touches git. This corrects R2's loose "fine-grained recovery points" wording — (a) is coarser than per-edit by design.

The stack that falls out:

| Layer | Granularity | Purpose | Mechanism |
|---|---|---|---|
| CRDT ops | per-edit | live convergence + **undo/redo** + blow-by-blow attribution | Yjs + `UndoManager` |
| CRDT snapshots | periodic | cross-session time-travel / "earlier states" scrub | Yjs snapshots |
| Local git (a) | **checkpoint** (debounced) | durability + recovery checkpoints | worktree commits |
| Remote git (b) | logical slice / version | published, accountable history | push / PR |

**Answers the version-history fork:** the continuous "scrub earlier states" UX is a **CRDT affordance** (undo + snapshots), *not* a git one. Git = checkpoints + published versions, not the scrub substrate. → fine-grained time-travel is a property of the CRDT layer's retention, which lands us in decision #4.

### R6. Retention & GC — tiered, keyed off session lifecycle (user) — resolves decision #4

**Default: keep the CRDT history durably**, with **compaction / handover as configurable options that trigger as sessions age or are archived.** A storage-tiering policy keyed off the room lifecycle (`chat` already established rooms have one: lazy creation, archive at merge boundary, user-directed abandoned-session disposition).

- **Hot (live / recent):** full CRDT history retained → full undo, time-travel, blow-by-blow attribution.
- **Warm (aging):** optional **compaction** — collapse the op-log to periodic snapshots (keeps coarse time-travel between snapshots; loses per-op undo below the interval).
- **Cold (archived):** optional **handover** to git — checkpoints (a) + slices (b) become the system of record; optionally retain a **serialized attribution log** (per R4) so accountability survives even after the live CRDT is collected.

**Symmetry worth noting:** attribution degrades across *space* (CRDT → local git → remote, R4); retention degrades across *time* (hot → warm → cold, R6). Same principle — full fidelity where cheap/useful, graceful degradation away from the hot path.

**Closes review F6** (GC was a bare heading). **Resolves review F2 by promotion:** "keep durably" makes the CRDT persistence layer the history-of-record, so durable-and-restorable becomes a **stated requirement**, not an assumption. (Yjs cost constraint stands — snapshots need the full update log to reconstruct; tombstone growth — which is *why* compaction exists as the warm-tier tool.)

**Still open:** the *trigger thresholds* (what age / what archival event flips hot→warm→cold) and whether compaction is automatic-policy or user-chosen at archival — likely both (system default + user override, mirroring chat's disposition fork). — *parked, not blocking*

### R7. Branch/PR/merge UX vocabulary — cheap, reversible, deliberately parked (user) — decision #6

For now **git-native *or* translated are both acceptable.** The vocabulary/presentation is a **cheap, easily-reversible decision** — *not* architecture.

- **Why it's cheap:** the underlying model is **invariant to the choice** — real branches, real PRs, real git underneath regardless. Git-native vs translated only changes labels and affordances on top. Ship git-native, observe real users, re-skin to translated later at the cost of a presentation layer, not a re-architecture.
- **The "hidden" posture** (git as pure implementation detail) is the one that *would* fight the model — "branches-never-main, idiomatic PRs" (H3) means branches/PRs are meant to be real workflow objects — so full hiding is the only posture with architectural friction; the other two are free.
- **rtgh's "conflict-as-document-node"** (deep-dive F4) is the concrete pattern available if/when we move toward translated — real git underneath, conflict presented as a native in-editor interaction.

**Closes review F7** — parked as a correct deferral (low-cost, reversible, decoupled from architecture), not an unresolved gap.

### R8. Propose-approve is a permission layer over the same CRDT merge (user) — closes review F3

Reconciles R1 with `document-editing`'s "agent edits CRDT directly" model. They were never two competing merge mechanisms:

- **The merge always happens via the CRDT**, exactly as before. Agent edits converge through the `Y.Doc` like any other op; a doc that moved between propose and approve is absorbed by the CRDT the same way it absorbs any concurrent edit.
- **Propose-approve is a control/permission layer**, not a second reconciliation path. It governs *whether* the agent's CRDT writes are **staged pending approval** or **applied directly** — i.e. it's about **managing agent permissions** and giving the human control over the approval mode: **approve each change / auto-approve edits / etc.** This is exactly the Claude Code permission model (ask-every-time ↔ auto-accept), not a separate edit pathway.
- **"Direct-write agent" and "propose-approve agent" are the same mechanism at two permission settings** — auto-approve *is* direct write; approve-each is the gated setting. An approved proposal is just a CRDT op.

**Corrects R1's wording:** R1 said propose-approve "pulls the agent out of the CRDT as a direct writer" — more precisely, it **puts a permission gate in front of the agent's CRDT writes.** The agent never leaves the CRDT.

**Closes review F3** — the unreconciled "separate direct-write mode" is a non-issue; it's the same mechanism with the gate open. The in-session CRDT-convergence guarantee from `document-editing` is intact. Attribution (R4) is unaffected — gated or auto, the accepted op carries the agent as a participant under the accountable session owner.

---

## Deep dive — rtgh / "Realtime GitHub" (GitHub Next) + GitDoc (2026-06-07)

Investigated decision #7. Findings in `.workflows/.cache/collaborate/research/versioning-and-git/deep-dive-001-rtgh.md`.

**What rtgh is.** A real, **archived** (Nov 2023) GitHub Next research prototype — "multiplayer collaboration for your whole repo," Google-Docs-style editing where a **branch = a room** and you merge back to main when ready. Credited to **Jake Donham & Devon Rifkin** — *not* lostintangent (that was a conflation; lostintangent's relevant artefact is GitDoc, below). No public source; all architecture claims are from the project page.

**rtgh made the opposite bet from us on the live layer** — a genuine "second institutionally-backed take," and the contrast is instructive:

| Axis | Our design (graft-derived) | rtgh |
|---|---|---|
| Live working-copy | **Yjs CRDT** | **No CRDT** — OT-style ProseMirror-transaction rebasing against a server-held branch hash (prosemirror-collab) |
| Live authority | CRDT merge | **Central server** holds authoritative branch hash |
| Committed form | **clean serialized text** | **opaque ProseMirror/Tiptap JSON** |
| (b)→(a) reconcile | `node-diff3` 3-way merge on *text* | git-style 3-way merge on *JSON structure* (conflicts as in-doc nodes) — *was unimplemented at archival* |
| Host coupling | host-agnostic (GH+GL) | GitHub-specific |

**Where they converge (validation):** branch = collaboration room; integrate via PR/merge; **a three-way merge is the right primitive** for reconciling branch divergence against a live doc; git-is-storage, not git-as-realtime-transport. Two independent teams landing on the same structural skeleton is a strong signal it's sound.

**What rtgh surfaces that we should weigh:**
- **Structured/semantic merge (deep-dive F4/F5).** rtgh merges the *document's JSON tree*, guaranteeing a structurally-valid document, and renders conflicts as **first-class in-editor nodes** two humans resolve live — *not* `<<<<<<<` text markers. Our `node-diff3`-on-text can in principle inject a conflict marker mid-Mermaid/HTML block and break the artefact. Tension: structured-JSON-in-git is *worse* for human PR review/grep — which is exactly why we chose clean text. rtgh's authors consider plain line-diff3 "fatal" for structured realtime edits; **we should confirm our debounced cadence keeps the text-merge surface small enough to stay safe** (feeds decision #2).
- **"Conflict-as-document-node" UX (F4)** — a concrete pattern for decision #6 (branch/PR/merge in a realtime context).
- **Hash-CAS concurrency (F3)** — "client submits change + last-seen branch hash; server accepts or tells you to rebase-and-retry." A clean compare-and-swap model for **our (a)→(b) commit step**: a debounced commit succeeds only if HEAD is unchanged, else rebase/merge then retry.
- **Unlogged prior art (F-open):** rtgh cites **Irmin** (git-like DB with mergeable types) and **Replicache** (sync engine, server authority + client rebase) — adjacent to our seam, not yet logged.

**GitDoc (lostintangent) — the actual relevant artefact (deep-dive F6).** A single-user VS Code extension that auto-commits on save with a **debounce (default 30s)**, auto-push/pull, supports **squash**, and **refuses to commit files with pending errors**. No realtime/CRDT layer. It's independent corroboration of our **(a)-boundary** stance — *debounced, error-gated, coarse commits, never per-keystroke* — and the source of R2's "error-gated" framing. (Caveat the review flagged: GitDoc gates on language-server diagnostics for *code*; our validity oracle for markdown/Mermaid/HTML is not yet defined — open.)

### R9. CRDT serialization substrate + attribution-via-git-changesets (user) — resolves review-002 F2/F1

**CRDT serialization substrate (still an open impl choice, direction set):** the stack is Yjs + **Hocuspocus**, whose persistence is modular (SQLite / S3 / Redis adapters; the Database adapter can target **Postgres**). Established principle: CRDT binary updates persist to a **DB and/or object storage** for durability — *never* to git. Sensible shape: **Postgres** for the live update/document store (transactional, queryable, co-located with app data + RBAC); **object storage (S3/R2)** for large snapshots/binaries (keep-repo-lean). *Which* substrate is a real, still-open implementation decision (ties to `document-editing`'s self-host-vs-managed-backend open Q) — recorded, not pinned.

**Attribution survives via git changesets — no bespoke "attribution log" needed (closes F2):** the durable attribution record is **git itself, at changeset granularity**. On export/reorganise into the archive, each logical commit is attributed to its author(s) via author line + `Co-authored-by:` trailers. Three honest tiers:
- **Warm** — blow-by-blow per-op authorship, live in the CRDT / Postgres store.
- **Archive (git)** — distilled to **per-changeset author + co-authors** in the commits (durable, standard — what `git blame`/`log` are for).
- Per-op forensic detail is a **warm-session affordance** that decays to per-changeset on archival — acceptable, because per-changeset is the granularity downstream consumers actually use.

This **retires the under-specified "serialized attribution log"** referenced in R4/R6: it collapses into git commit metadata. R4's "CRDT is the only place full multiplayer authorship lives" relaxes to "the only *live* place" — git holds the durable changeset-grained projection.

**Bears on F1 (multi-author slice ownership):** prefer slicing changesets so each aligns to a clean author; where edits genuinely interleave in one slice, R4's rule applies — the **accountable session owner** is the commit author, the rest ride as `Co-authored-by:`. So a slice never needs a single "true" author beyond the accountable owner.

> Supersedes the "serialized attribution log" wording in R4 and R6 (cold tier): the durable record is git changeset metadata, not a separate artifact.

### R10. Archiving ≠ publishing — two separate operations with different compaction floors (user) — resolves review-002 F3

The retention/GC compaction (R6) and the remote push (R2/R3) are **two distinct operations**, not one:

- **Archiving** (lifecycle/retention, R6): default **floor = changeset granularity** — preserve the per-changeset record and its attribution; drop only the sub-changeset per-op CRDT detail.
- **Publishing to remote** (boundary b): **flatten** by default (squash).
- Both **configurable — the user's purview** (consistent with R6's "keep durably + options" and R3's squash/preserve/reorganise).

**Resolves F3 (the compaction-vs-publish ordering hazard) structurally, not by invariant:** boundary (a) *continuously* produces local git checkpoint commits, so there is **always a changeset-level, attributed record on the worktree — independent of whether anything was ever published to the remote.** Archiving preserves that floor by default; only the per-op forensic layer below it decays. The hazard "compaction strips attribution before it's distilled to git" cannot occur, because distillation into git changesets is *continuous* via (a), not deferred to publish time. The remote and the archive are two consumers of the same local changeset record — flatten or preserve to taste.

> Refines R6: the cold-tier "handover to git" isn't a risky one-shot distillation — the changeset record already exists locally from (a) and is what archiving retains.

### R11. The no-human auto-merge corner is mostly vacuous — conflict is gated on concurrency (user) — resolves review-002 F4 / sharpens Q1

User challenge: *if no human is editing the CRDT, how do we get a merge conflict on the live doc or worktree at all?* Tracing it dissolves the scary case. The (b)→(a) merge only fires on an **external git change to the live branch**; every source of such a change requires a **second actor** that contradicts the "no human present" premise:

- **Another human/session on the same branch** — but the branch *is* the room (H3); the agent holds the session, no second human edits it.
- **A filesystem/terminal (level-b) agent editing the worktree on disk** — but in an autonomous run the agent edits *through the CRDT* (R8), not files behind the session's back. No level-b actor.
- **`main` advancing / rebase** — a deliberate human-triggered integration action (H3), not a spontaneous mid-session event.

**A single autonomous agent editing via the CRDT is a single writer; one writer can't conflict with itself.** The merge surface is gated entirely on *concurrency*, and an autonomous-single-actor run has none. The "frostysoft no-human auto-merge" is unreachable unless one *also* posits a concurrent external writer — exactly what "no human editing" excludes.

**So F4/Q1 reduces from a semantic-merge-correctness problem to a concurrency-control policy:** *do we permit a concurrent external writer on a branch with an active autonomous session?*
- **No** (active session locks the branch) → conflict cannot arise.
- **Yes** → block/queue holds the external write for later reconciliation (the divergence-pending-review failure direction, not corruption).

Either way it's coordination policy, not a no-human auto-resolver. **The genuinely-hard "semantically-wrong silent auto-merge with no human" case requires concurrency that the autonomous-single-actor scenario doesn't have.** (Q1's residual narrows accordingly — see below.)

---

## Open questions — carry-forward (not research blockers)

The seven agenda decisions are resolved or correctly parked (H1–H4, R1–R8, deep dive). These residuals are for discussion/spec or implementation, not research decisions:

- **Q1 (review F9) — `node-diff3`-on-markdown semantic-merge residual.** The hard case decision #2 cares about: a (b)→(a) external-git 3-way merge that converges *syntactically* (no conflict markers) but is *semantically wrong* (the "frostysoft" class). `document-editing` already accepted the mitigation — **surface auto-merged regions for human review** (CRDT auto-merge ≠ semantic correctness). With R1/R8 the live doc is human-owned, so the merge result lands in front of a human; conflict policy is configurable (block/queue default). **Known accepted risk to carry, not an open decision** — but the "no human present + auto-accept" corner (R4's autonomous case) still routes to the configurable block/queue default rather than a no-human auto-resolver. Confirm acceptability in discussion.
- **Q2 (review F10) — GitBackend operational edges.** Interface *shape* is sound (H4); these are the parity pass's leftover operational Qs to settle in spec: GitLab per-tenant token provisioning/rotation ownership; OAuth refresh-token storage burden; committer-fidelity acceptability (GitLab forces committer = bot/user); self-managed GitLab version floor + capability detection; >20-commit push-truncation handling in the reconciler; MR-vs-PR squash-template differences (incl. `%{co_authored_by}`).
- **Q3 (review F11) — app-RBAC vs host-native-permissions divergence.** Inherited from `document-editing` (parked there for this topic). R1/R4 commit via the app's integration identity, so: an app-tier "editor" without host write access, or a commit whose author names a user lacking host permission. Reconciliation/surfacing is a discussion/spec concern.
- **Q4 (review F1) — error-gating validity oracle.** R2(a)'s error-gated checkpoints need a concrete "structurally broken" definition per artefact type. Markdown is permissive (rarely "invalid"), so the oracle mostly bites for **Mermaid / HTML / code** (parseable → checkpoint; unparseable → skip). Define per type in spec. **Durability-window concern resolved (review-002 F5, user-agreed):** error-gating **defers git-readability, never durability** — CRDT persistence operates at the op/update level independent of artefact validity, so the live state is saved op-by-op even while unparseable; error-gating only blocks writing a *broken checkpoint to git*, with CRDT persistence carrying durability across the gap. The two layers cover each other; nothing is at risk. (Only the *oracle definition per type* remains a spec detail.)
- **Q5 (R6 thresholds) — retention tier triggers.** What age / archival event flips hot→warm→cold, and automatic-policy vs user-choice at archival (likely both: system default + user override, mirroring `chat`'s disposition fork).

