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

{Content follows}
