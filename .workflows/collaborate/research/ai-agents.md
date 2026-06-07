# Research: AI Agents

Cloud and local terminal-shared AI agents that edit collaborative documents from discussions and comments, with visible agent work (Claude Code as the reference UX). How agents are *run*, *invoked*, *made visible*, and *governed* — sitting downstream of the document-editing substrate and the versioning-and-git seam, and co-owning the agent edit/permission/attribution model with both.

## Starting Point

What we know so far:
- **Prompted by:** Selected from the epic menu right after `versioning-and-git` concluded — deliberately, because `ai-agents` co-owns several threads just resolved there, so the context is fresh. Three topics now have completed research: `document-editing`, `chat`, `versioning-and-git`.
- **Scope (discovery seed):** AI agents that modify documents based on discussions and comments, invoked by `@`-mentioning the agent or via a separate AI chat stream. Two deployment models: a **cloud-hosted** standard coding agent (sandbox/Lambda), and an agent running on the **user's own computer sharing their terminal**, connected to the session (e.g. via Claude Code **Channels**) — the latter flagged as **potentially central** to the whole system. Agent activity should be **visible** (Claude Code as the reference for surfacing agent work).
- **Starting point:** technical feasibility and architecture — the agent runtime(s), invocation, visibility, and governance.
- **Constraints:** carry forward the co-owned resolutions from `versioning-and-git` / `document-editing` rather than re-deriving; agent activity must be visible.
- **Pre-work harvested:** two dedicated background passes — `research-scratch/ai-agents.md` (runtimes, sandboxes, Anthropic agent surfaces, visibility UX) and `research-scratch/ai-agents-channels-equivalents.md` (competitive survey of Channels-like primitives). Folded in below; full sourcing lives in those files.

---

## Harvest — established pre-work (carry forward)

### H1. The runtime landscape — four concrete paths, two models

"Edit the document from a discussion" decomposes, on every path, into: (1) materialise the doc(s) as files the agent can read/edit, (2) run an agent turn seeded with discussion/comment context, (3) capture the resulting diff, (4) merge it back into the collaborative doc model (the CRDT). **The unit of work for a coding agent is a filesystem + a shell, not a rich-text document** — paths differ mainly in *where step 2 runs* and *how much of the runtime we own*.

| Path | Where the agent runs | Anthropic feature | Maturity |
|---|---|---|---|
| A. Self-hosted in our sandbox | Our cloud (E2B/Modal/Daytona/Lambda) | **Claude Agent SDK** | GA |
| B. Anthropic-managed agent | Anthropic cloud | **Managed Agents** REST API | Beta |
| C. Anthropic-hosted Claude Code | Anthropic cloud, GitHub-cloned | **Claude Code on the web** (`--remote`) | Research preview |
| D. User's machine, shared into our session | User's laptop/CI | **Channels** + **Remote Control** | Research preview |

A–C = the brief's "cloud-hosted coding agent." D = the "local terminal-shared agent." Channels is a **real, documented Claude Code feature** — the key finding for assessing the "central to the whole system" claim.

### H2. Cloud runner — sandbox + harness

- **Sandbox (runs untrusted agent-generated code → never the app server):** market consolidated on **E2B** (Firecracker microVM, strongest isolation, AI-agent-native, ~150ms cold start, pause preserves FS+memory), **Daytona** (containers, fastest cold start ~27–90ms, persistent workspaces), **Modal** (gVisor + GPU), raw **Lambda/Firecracker** (cheap, isolated, but 15-min cap, stateless). **Cost is per-vCPU-second of wall-clock uptime, not tokens** → idle sandboxes leak money; lifecycle/reaper policy is a real cost lever. Recommend E2B for the untrusted-code boundary.
- **Harness inside the sandbox:** (1) **Claude Agent SDK** (recommended self-hosted — same loop/tools as Claude Code; `query()`/`ClaudeSDKClient`; `allowedTools`, `permissionMode`, `hooks`, `mcpServers`, session resume/fork; `includePartialMessages` streams token+tool events = the raw material for "visible agent work"; API-key billed; may say "Powered by Claude" but **not** brand as "Claude Code"). (2) **Headless `claude -p`** — same engine as subprocess; `--output-format stream-json` is essentially the **wire format for surfacing agent activity**. (3) **Managed Agents** (Anthropic runs loop+sandbox; stateful; steer/interrupt; SSE; but beta header, no ZDR/HIPAA, least control). (4) **Claude Code on the web** (`--remote`) — closest existing product to our UX (web diff/review with inline comments-to-Claude, session sharing, auto-fix-from-CI) but **GitHub/repo-shaped + research preview** → UX north star, not a drop-in backend.
- **Cloud security model:** per-tenant microVM; default-deny egress allowlist; secrets brokered via proxy with short-lived scoped tokens (the GitHub-proxy pattern) — keep credentials *out* of the sandbox; every `Bash`/`Write`/`Edit` gated via `permissionMode`/`allowedTools` + `PreToolUse` hooks. Caveat: even network-"None" sandboxes can exfil via the model channel.

### H3. Local terminal-shared runner — Channels + Remote Control

The model flagged as potentially central; **directly supported and documented**.
- **Channels** = an **MCP server spawned by Claude Code as a stdio subprocess** that pushes external events into the user's *already-running* local session and receives structured replies. Inbound: `notifications/claude/channel` with `{content, meta}` → Claude sees `<channel ...>content</channel>` (meta keys → tag attributes for routing: `doc_id`, `comment_id`…); transport = poll a chat platform **or** a local `127.0.0.1` HTTP listener (POST discussion/comment events). Outbound: a **reply tool**. **Permission relay:** Claude Code forwards tool-approval prompts to the channel; a remote collaborator/UI can approve/deny. **Trust:** ungated channel = prompt-injection vector → gate on **sender identity** + pairing-code bootstrap; org-gated (`channelsEnabled` off by default), custom channels need `--dangerously-load-development-channels` until allowlisted; needs claude.ai/Console auth (not Bedrock/Vertex).
- **Remote Control** = local session registers with the Anthropic API and **polls outbound over HTTPS only** (no inbound port); phone/browser drive the *same* local session; nothing moves to cloud; relayed via Anthropic (not P2P); server mode hosts ≤32 sessions and can **`--spawn worktree` per session**. Requires claude.ai **subscription**; **rejects API keys**.
- **Verdict (from pre-work):** strategically central as a **first-class, possibly headline mode — but not the sole runtime.** Limitations argue against sole reliance: **liveness coupling** (only while the laptop's awake/session open; ~10-min drop times out), **auth mismatch** (subscription/Console only, rejects API keys → bad basis for multi-tenant SaaS billing), **research-preview + org gating**, **weak fan-out** (≤32 sessions/box). Must be backed by a cloud runner for always-on/async work and clean billing.

### H4. Channels' competitive position (channels-equivalents survey)

- **As a shipped product feature: currently distinctive.** Of major commercial agents (Codex, Copilot, Cursor, Jules, Devin), **none ships "external system pushes events into a *running local* agent, with reply + remote permission relay, execution staying on the user's machine."** Their "remote" story is the opposite vector — **local→cloud delegation returning a PR**.
- **As a pattern: not proprietary.** Channels ≈ "MCP server notifications + a reply tool + a small permission-relay extension over stdio." **Roo Code's `roocode-mcp-server`** is the one third-party analogue hitting all three ingredients (push-in + reply + remote approve/deny) — but community/immature. MCP (today), A2A (closest open protocol — push + reply + webhook + human-in-the-loop states, but models the agent as a network service), and ACP-over-HTTP (roadmap; editor↔agent permission forwarding exists) supply the ingredients.
- **Implication:** picking Channels buys the **most mature first-party** instance of a pattern competitors largely don't offer — but the differentiation is Anthropic's **packaging/trust model, not a capability moat**. Portability hedge: **MCP** is the reusable substrate for a vendor-neutral "push events into a local agent + reply + approve" shim; **AG-UI** is the right normalised **agent→collaborators** event vocabulary regardless of inbound bridge.

### H5. Invocation & visibility UX

- **Invocation:** `@agent` mention in a comment/discussion → materialise doc(s) + thread context → dispatch an agent turn (cloud: start/resume sandbox session; local: POST a channel event). A **separate AI chat stream** maps to a long-lived agent **session** (SDK resume / Managed Agents session / channel chat bridge). Steering/interrupt supported on both.
- **Visible agent work (Claude Code as reference):** stream reasoning+actions not just the final answer (the `stream-json`/SDK partial-message stream: init → token deltas → tool calls → tool results → permission requests → result-with-cost) rendered as a **live activity feed**; **inline file diffs** with accept/reject + comment-to-agent (mirrors Claude-on-web); **agent as a presence participant** (cursor/avatar, attributed edits); **replayable transcript** (every event carries `session_id`); **approvals surfaced inline**. Fan-out: normalise the agent stream into events pushed over the **same realtime layer** as presence/doc-sync. Track **AG-UI** (~16 typed agent→UI events) as a candidate normalised internal schema; **Liveblocks** as a candidate realtime backbone for human+agent actors.

### H6. Co-owned with versioning-and-git / document-editing — carry forward, don't re-derive

- **Agent edit model = propose-approve as a permission layer over the CRDT** (versioning-and-git R8). Agent edits are CRDT writes; propose-approve governs staged-pending-approval vs applied-directly — the Claude Code permission model (approve-each ↔ auto-approve). "Direct-write" and "propose-approve" are the same mechanism at two settings; this maps directly onto the SDK's `permissionMode`/`PreToolUse` and Channels' permission relay.
- **One primary edit-capable agent per session; secondaries read-only / human-proxy** (document-editing F12) → no agent-vs-agent collisions in-session.
- **Attribution = accountability, not authorship** (versioning-and-git R4): the responsible **human session owner** is accountable (commit author); agents ride as `Co-authored-by:`. Autonomous runs roll up to the owning human.
- **Agents enter at two levels** (document-editing seam): *in-doc* agent edits the `Y.Doc` (level a); *terminal/filesystem* agent edits the worktree on disk (level b) and flows up via the git→CRDT (b)→(a) path. The cloud-runner-in-a-worktree and the local-Remote-Control-`--spawn worktree` are both **level-(b)** entries; an SDK/MCP agent writing the live doc is **level-(a)**.
- **Agent permission tiers** (primary editor / read-only / proxy) = the agent-side slice of `access-control`'s RBAC (parked there).

---

## Session notes (2026-06-07)

### N1. Two agent roles — conversation-driver + dev-machine builder (user, exploratory — flagged "not sure how well this would work")

The user's working picture for the topic, marked tentative:
- **Agent 1 — conversation driver.** Participates in / drives the discussion, operating *on* the shared artefact we're aligning on (in-session).
- **Agent 2 (and possibly several) — dev-machine builder.** Runs on a developer's own machine, building a *derived, separate* artefact (e.g. a prototype) against the shared artefact as its **alignment/spec input — not its edit target**. Receives commands pushed from the session; shows responses in a **separate panel**.

**Reframe vs the earlier "edit the shared doc in my real environment" framing:** this is **build a separate, derived artefact in the developer's environment, coordinated by the shared session** — a **plan→develop handoff where develop runs on the dev's machine**. The user notes it's *another non-sandbox runtime* for an agent that participates in the discussion (compute + trust boundary at the dev's edge), and independently re-derives the **Channels** shape (push commands in, reply into a panel).

**Connections:** `artefact-types-and-modes` (plan-vs-develop modes — shared doc = plan, prototype = develop output); H6 in-doc vs filesystem/terminal split (this builder is a level-(b) filesystem agent, but pointed at a *different* artefact than the shared doc); `chat` (the agent participating in the conversation).

**Honest unknowns (not yet resolved):**
- **Liveness coupling** — the prototype is bound to one developer's awake+connected machine (the H3 limit). Plausibly fine if this is explicitly a *session-scoped, presence-bound "while we're aligning together"* feature; shaky as always-on infra.
- **What the panel shows** — the agent's *work-stream* (stream-json/AG-UI feed) vs the prototype's *running output* (live preview) — different plumbing; possibly both.
- **Prototype↔workspace relationship** — open (the fork being explored next): ephemeral remote viewport vs first-class synced artefact.

### N2. The doc-editing agent is just a CRDT client with agent permissions (user) — orthogonal axes

User: the dev-machine builder's **lightweight viewport** (N1) is "one expression" of that role — confirmed as one expression, not the whole story. And, on the *conversation-participating* agent: **it's given tools that work on the CRDT the same way a web client / human user does, but with the same permission structure as the server-side agent.**

This separates three axes that had been stuck together:
- **Where it runs** — local machine vs our cloud sandbox (deployment detail).
- **How it touches the artefact** — **CRDT-client tools, identical to a human/web client** (mutates the `Y.Doc` through tools, not files).
- **What it's allowed to do** — the propose-approve / permission-tier structure (R8/H6), identical regardless of runtime.

These are **orthogonal**. A doc-editing agent is "just another participant" — a CRDT client with agent-grade permissions; runtime location doesn't change the edit path or governance.

**Payoff:** dissolves the **doc⇄filesystem impedance (open #2) for this agent** — it never touches files for the shared doc, so edits converge automatically (R8) and it's a presence participant for free (H5). Also retires the H6 ambiguity for this case: a *locally-running doc agent is still level-(a)* — running locally ≠ editing via the filesystem.

**Honest tension (where the two roles connect):** "CRDT tools" fits **prose/markdown/diagram** artefacts well (range-mutation of structured text). It fits **code** *worse* — a coding agent's strength (the reason to use Claude Code / Agent SDK, H1) is native files+shell: edit, run the build, iterate. So the split may be principled, not arbitrary — mapping onto **two artefact natures**:
- **CRDT-client agent** → the documents we align *in* (prose/design) — level-(a), tool-mediated, runtime-agnostic.
- **Filesystem builder agent** → the code/prototype we build *from* that alignment — level-(b), files+shell, the dev-machine-builder role (N1).

(Ties to `artefact-types-and-modes`: editing-surface-per-type; the agent's *interface to the artefact* may likewise be per-type — CRDT tools vs files+shell. — to confirm with user.)

### N3. Two agent modes — Participant vs Remote Instance (user, clean reframe)

The organizing distinction for the topic. **Two distinct modes**, cut by *how the agent is present in the product* (not by artefact type or edit/execute — the user reframed past those):

- **Mode 1 — Participant.** Participates in the conversation and shared artefacts as a **first-class member** — running **server-side OR via tools/MCP** (the CRDT-client path, N2) — under the agent permission structure (R8/H6). *In* the workspace; its edits converge as any participant's; presence/attribution for free.
- **Mode 2 — Remote Claude instance.** A **full Claude (Code) instance running elsewhere** (e.g. the developer's machine), **interacted with via the UI** — a separate pane, or by **@-mention**. *Attached to* the workspace, surfaced as a distinct entity rather than woven in.

**Supersedes the framings above as the top-level cut.** N1's dev-machine builder + lightweight viewport and the "edit vs execute" axis collapse into **Mode 2** — they were all "a remote Claude you interact with via the UI"; what it does (build a prototype, etc.) is downstream of that. N2's orthogonal-axes insight stays, but as the *internals of Mode 1* (a Participant's runtime location vs CRDT-client edit path vs governance).

> Mapping: Mode 1 ≈ N2 (CRDT-client participant); Mode 2 ≈ N1 (remote instance / dev-machine builder, lightweight viewport as one expression). The two-mode cut is the user's authoritative frame.

**Open for Mode 2:** its relationship to the shared context — does the remote instance *see* the shared artefact/conversation as context, or is it an independent Claude you bridge manually? **(→ resolved in N4: independent first, context-fed later via URI-pull.)**

### N4. Mode 2 integration — progressive, independent → context-fed via URI-pull tools (user)

Roadmap intuition (the user's recurring "start simple, grow" posture), not a fixed decision:
- **Start: independent** — Mode 2 is a **Remote Control** pane; the human bridges context manually. Lightest to build (surface the local session in our UI).
- **Grow: context-fed via a PULL model** — give the remote instance **tools that resolve URI references** to conversation/artefacts/comments. The agent *fetches* what it needs on demand, rather than us *pushing* full context in. Progressive path to deeper integration.

**Mechanism connections:**
- Maps onto **MCP resources** (URI-addressable resources read on demand). Progressive path = "expose more of the workspace as resolvable URIs + give the remote instance the tool to resolve them."
- **Reuses addressability already committed:** `chat` research (F8) settled comments/messages are addressable via **permalink (Slack-style cross-linking)**; artefacts are addressable too. Those permalinks *are* the URIs the remote agent resolves — substrate partly built already.
- **Additive, not re-architecture:** independent pane → +read-artefact-by-URI tool → +read-conversation → +write-back. Each step is a tool.

**Parked observation (not resolving now):** at the deep end (pull context + write back), a Remote Instance acquires Participant-like capability — the two modes **converge on workspace integration**. A durable difference may persist: **Mode 2 = a full Claude on a real machine you converse with; Mode 1 = a scoped participant in our runtime.** Whether they stay distinct or collapse is a later question.

### N5. The crux — how does a Participant agent edit, given CRDT-as-substrate? (user question; = review F1/F2/F3)

**History (user):** original intention was a **server claude in the git worktree** (files+shell, reconcile via 3-way merge). Wary of 3-way merge conflicts → pivoted to **CRDT** as the live substrate along the way. Question: can a remote claude be a participant, and how does a server/local claude participate — worktree session? isolation via mcp/tools? via VFS? How to resolve the tension. (Independently = the review's F1/F2/F3 knot.)

**Reframe — two welded decisions to separate:** *"CRDT is our live substrate"* (settled — solves human↔human live multiplayer) is **not** the same as *"agents must edit the CRDT directly."* How an agent *enters* is a separate question, and `versioning-and-git` already built the other bridge: a worktree agent's file edits flow into the live CRDT via the **(b)→(a) seam** (push-webhook → node-diff3 → applied into the `Y.Doc`). So choosing CRDT did **not** kill the worktree agent — the worktree can *feed* the CRDT.

**Resolution space (the three mechanisms the user named):**
- **(i) Worktree session (files + shell) → reconcile via (b)→(a).** Agent's native env (Read/Edit/Bash; can run/build/test). The 3-way-merge fear is **already defanged by v-and-g**: bounded concurrency (one primary edit-capable agent, document-editing F12), **R11** (single autonomous writer ⇒ no concurrency ⇒ no conflict), and branch→integration made *deliberate + human-gated, never silent*. Cleanest with the agent on its **own worktree/branch** (Remote Control `--spawn worktree`), integrating via reviewed merge. Cost: more *async/branch* than *live in-doc co-edit*; carries the (b)→(a) reconciliation + serialization-determinism (markdown round-trip).
- **(ii) Isolation via MCP/CRDT tools (level a).** Edits the `Y.Doc` through doc-mutation tools; converges live, **no git merge**. Cost: not the native loop, **no shell** (can't run/build), unproven (review F1/F2). Fits a pure doc editor that never executes.
- **(iii) CRDT-backed VFS bridge** (user-named; most interesting). Agent edits **files** (keeps native loop + shell) but files are a **live projection of the CRDT** → writes become CRDT ops, **no git 3-way merge** *and* the agent keeps its environment. Dissolves both horns. Cost: most to build; file↔CRDT mapping inherits serialization-determinism (does `Write`-whole-file → diff → CRDT-ops round-trip cleanly for markdown/Mermaid?) + bulk-rewrite handling; unproven.

**Key mapping (possible false dilemma):** this lines up with the **two modes** — a **Participant** co-editing the docs we align *in* (no execution) → (ii)/(iii), level (a), no merge; a **worktree builder** that must execute → (i), level (b), via the established seam. So the mechanism may **follow whether the agent needs to execute**, rather than needing one global answer.

**Open (decides it):** does the Participant ever need to *execute* (run/build/test), or only *edit*? If edit-only, (ii)/(iii) resolve it with no merge tension; the worktree/merge question then applies only to execute-capable (builder/Mode-2) agents. **(→ resolved in N6: edit-only for v1, execute later — temporal rollout.)**

### N6. "It depends" — temporal rollout + a participant-vs-orchestration role axis (user)

**Resolves N5 temporally:** *it depends, and it's a rollout.*
- **Initial build:** the agent just **manages documents** (edit / co-curate) → **edit-only** → mechanism (ii)/(iii), level (a), **no worktree, no merge tension to solve for v1.** The hardest seam is deferred.
- **Later:** for **artefact building**, **dialogue mapping**, and running **user-injected, project-scoped skills**, it needs a **run loop** to do real work — not just participate/co-curate.

**New distinction (user, tentative — "i guess"): participant agent vs orchestration/central agent** — a *role* axis, distinct from N3's *presence* axis (not a replacement):
- **Presence axis (N3):** in-workspace **Participant** vs attached **Remote Instance** — how it shows up.
- **Role axis (new):** **co-curate** (edit-only, manages documents) vs **orchestrate/execute** (run-loop; builds artefacts, runs skills, dialogue-mapping) — what it does.
- **Relationship (tentative):** the co-curator ≈ Mode-1 edit-only Participant. The orchestrator *needs an execute environment* → routed to either a **cloud worktree (H2 runner)** or the **user's machine (Mode 2)**. So the role axis decides *whether a shell is needed*; the presence axis decides *which environment provides it*. Orthogonal but coupled.

**Notable new requirements / seams:**
- **User-injected, project-scoped skills** → the orchestrator is a **real agent runtime** (Claude Code / Agent SDK with loadable skills, MCP servers, subagents), not a thin tool-caller. Reinforces "orchestrator wants files+shell," and ties "central agent" to the SDK skill/plugin machinery.
- **Dialogue mapping** → belongs to `conversation-intelligence` (IBIS / dialogue mapping is its defining structure). The orchestrator is a *consumer* of that topic, not this topic's to design.

**Concrete near-term (tentative):** rollout = co-curating **Participant first** (edit-only, level a, no merge tension), **execute-capable orchestrator later**.

**Open:** is the orchestration/central agent **one per project** (a coordinating "brain" that participants feed into — hub-and-spoke, ties to multi-agent #8 + chat's secondary-agents) or **any agent escalated to execute-mode** (a flat set, capability is per-agent)? Decides the multi-agent topology. — *exploring*

### N7. Deep dive — agent↔Yjs tooling: what exists (resolves N5 mechanism feasibility / review F1/F2)

Findings in `.workflows/.cache/collaborate/research/ai-agents/deep-dive-001-yjs-agent-tooling.md`. Bottom line: mechanism **(ii) is demonstrated-but-early**, mechanism **(iii) pure CRDT-VFS is greenfield**; no drop-in library exists.

**The proven shape for editing a live CRDT doc: the model NEVER emits raw CRDT ops — it emits *intent*, and a deterministic runtime translates that into Yjs ops** (optionally human-gated). Two flavours, both validating the same principle:
- **Tool-loop (Electric SQL, experimental ~25★).** Agent is a server-side Yjs peer; tools `search_text`→relative-position handle→`insert_text`; a runtime translates tool calls into Yjs ops (model never touches CRDT). Closest to (ii); a demo not a library; on Durable Streams, **not Hocuspocus** (that integration would be ours).
- **Full-doc→diff→accept (Liveblocks AI Copilots, Tiptap AI Toolkit — PRODUCTION).** Model outputs the full edited doc / a patch → diffed client-side into a **read-only suggestion view** → on **Accept**, applied as the user's edit through normal sync. **This *is* our R8 propose-approve.** The industry *deliberately avoids* raw model→CRDT ops ("models generate nonsense that fails to apply").
- **EVC Team Relay MCP (shipping, MIT)** proves "MCP → Yjs-backed store" ships, but at whole-doc `upsert_file` grain, not fine-grained ops.

**For the execute/orchestrator path: Moment.dev (production)** keeps the agent's native file loop (edit `.md` on disk) → **watch file → diff → ProseMirror Steps → accept/reject suggestions**; explicitly rejects CRDT-ops/`.patch`; handles concurrency via **three-way merge + rebase**; mitigates FS races by halting writes while agents run. **This *is* mechanism (i) / the worktree+(b)→(a) seam — and it ships.** Pure CRDT-VFS (iii) is greenfield (only toys: crdt-over-fs ~7★, tonsky PoC, Elmerfs-over-AntidoteDB).

**Resolution for our mechanisms (resolves review F1/F2):**
- **Participant (edit-only, v1):** *model emits intent → deterministic runtime applies as Yjs ops, human-gated* = **R8 propose-approve**, proven in production (Liveblocks/Tiptap). The "raw CRDT-op tools" feasibility worry is **moot** — nobody does raw ops; a runtime owns the mutation. This also **dissolves the H1↔N2 contradiction (F2):** the Participant doesn't contradict files+shell because the *model emits intent, not ops* — it's not a filesystem coding agent at all.
- **Orchestrator (execute, later):** native file loop + watch→diff→suggestion (Moment.dev) = the **worktree + (b)→(a) seam**, proven — *not* the greenfield VFS.
- **VFS (iii):** greenfield — **parked** as "elegant if someone builds it," not our v1 path.

**Honest caveats:** all prior art is small-N (25★ demo, 2★ MCP); no Hocuspocus-specific agent-peer example (ours to write); the cleanest example (Electric) is on a different transport; commercial internals (Tiptap patch path, self-host-Hocuspocus support) need first-hand testing.

### N8. Auth/billing for the orchestrator — OPEN decision, both paths valid (user) — review F5

The orchestrator's runtime/auth is **explicitly unresolved** (for discussion, not this pass):
- **tools & Channels path** — orchestrator on the user's machine; needs **claude.ai subscription**, rejects API keys (BYO-Claude power-user feature).
- **API-key path** — orchestrator in our cloud runtime/worktree (we host + bill; universal).

The user: *"the decision re. tools & channels vs API keys has yet to be resolved for the main orchestrator agent. Attach-your-own-agent-session is still valid."* So **Mode 2 / attach-your-own-session stays a live option** regardless. Not forced; carried to discussion.

> Contrast with the **Participant baseline**, which is *not* open: it runs as our server-side runtime, bills on API key, works for everyone (N7). The fork is the *orchestrator's* only.

### N9. Feasibility & internal-coherence critique (cross-session, adversarial — 2026-06-07)

A deliberate critical pass over the whole architecture (document-editing + chat + versioning-and-git + ai-agents). Several items challenge `versioning-and-git`'s concluded "settled" resolutions — flagged here for the **discussion phase to revisit**, not to reopen the concluded phase. Overall: unusually coherent for research-stage, and ACE (GitHub Next) is existence-proof the whole combination is buildable — but some "settled/proven" labels are over-confident and a few genuine internal tensions are masked.

**Feasibility soft spots:**
1. **The seam is the riskiest bet, labelled the safest (HIGH).** H2 marked "settled / Graft proves it," but (a) the confidence rests on *one* reference (`tkjaer/graft`) not independently verified at the claimed depth (and historically tangled with the unrelated `orbitinghail/graft`); and (b) we chose **text `node-diff3`** — the exact mechanism the two most relevant production teams **rejected**: Moment.dev (uses ProseMirror Steps; "models generate ops that fail to apply") and rtgh ("text diff3 produces invalid structure"). Our "proven" seam uses the technique the field moved away from. **Revisit the merge substrate: text-diff3 vs structured/Step merge.**
2. **Mode 2 stands on research-preview primitives (HIGH).** Channels + Remote Control are research-preview ("may change"), claude.ai-subscription-only (reject API keys), org-gated, custom-channels-not-allowlisted, liveness-coupled. N4's URI-pull *over* Remote Control (outbound-poll-only, MCP-stays-local) is assumed, not verified (review F6). Needs a fallback that doesn't assume Anthropic productizes these.
3. **Serialization-determinism is a pervasive tax boxed as a one-line risk (MED).** The markdown round-trip poisons no-op suppression, the diff3 base, comment anchors, *and* the agent edit path at once — worst for Mermaid/embedded-HTML. Continuous correctness burden, not a solved problem.
4. **Worktree-per-live-room is hand-waved at scale (MED).** Disk + processes + eviction + cold-start per active room; fine at moderate scale, unmodelled at large concurrency.

*Genuinely solid:* host-agnostic GitBackend (best-evidenced), the propose-approve *pattern* (production-validated), ACE as whole-system existence proof.

**Internal-coherence tensions:**
1. **R4 ⟂ N7 — attribution may fall in the gap (HIGH, sharpest break).** N1–N2 say "the agent is a CRDT client"; N7's grounded finding says the opposite — the *model* never touches the CRDT, a deterministic *runtime* owns the ops. Reconcilable (runtime = client, LLM upstream) *except* for attribution: the proven mechanism applies an accepted AI edit **"as that user's edit"** (Liveblocks), which **erases the agent at the op level** — yet R4 insists "every CRDT op carries its author (human or agent)" and calls the CRDT "the only place full multiplayer authorship lives." **R4 and N7 cannot both be true as written.**
2. **R11 ⟂ Orchestrator — opposite concurrency assumptions (MED).** R11 dissolved the merge fear by assuming a *single autonomous writer* ("can't conflict with itself"). The Orchestrator's value is *human+agent concurrent*, where Moment.dev (our proof) says you *need* three-way merge + rebase + pausing writes. Both presented settled; they describe opposite cases.
3. **"Orchestrator" is two things under one name (MED).** N1 settled it as a *lightweight remote viewport building a separate prototype that stays on the dev's machine*; N7's orchestrator mechanism is *files → diff → Steps → into the live shared doc*. Different artefacts, different data-flow — never reconciled.
4. **The headline thesis isn't served by the work (framing).** We adopted "alignment is the bottleneck — the shared doc is where we agree what to build" (from ACE) as *the point*, but essentially every decision is editing mechanics + git plumbing; the actual alignment substance (decision capture, intent, IBIS) is punted to `conversation-intelligence` (un-researched). The "why" and the "what" are a coherent roadmap but a disconnected deliverable.
5. **Settled-on-open dependencies (LOW).** R6 ("keep CRDT durably as system-of-record", settled) depends on R9's substrate choice (open). The "leaning" agent mechanisms assume governance (F4, open) won't constrain them (e.g. no-shell-for-untrusted-triggered-agents would reshape the Orchestrator).

**Severity triage:**
- **Blockers before building:** the seam merge-substrate (F1) and the R4↔N7 attribution contradiction (C1) — load-bearing and currently wrong-or-unproven.
- **De-risk before committing the mode:** Mode-2 research-preview dependency (F2) — needs a non-Channels fallback.
- **Reconcile, cheap:** Orchestrator double-meaning (C3) + R11-vs-Orchestrator (C2) — wording/scoping, not redesign.
- **Honest framing:** state the alignment thesis is delivered by `conversation-intelligence`, not this work (C4).

### N10. Resolutions to the N9 critique (user) — coherence tensions largely close

The user resolved most of N9's coherence tensions; one feasibility flag narrows. Honest note: two of these correct N9's over-statement.

- **C1 (R4 ⟂ N7 attribution) — RESOLVED.** Agents make changes **attributable to themselves as first-class CRDT participants** (their ops carry the agent's Yjs identity) — *not* Liveblocks' "apply as the user's edit." So R4's "every op carries its author" holds for agents; like every participant, agent ops fold into the **accountability layer at the commit boundary** (session owner accountable, agent `Co-authored-by`). A deliberate divergence from the off-the-shelf pattern (costs the agent a real CRDT identity/presence — consistent with H5 "agent as presence participant"). **R4 and N7 reconcile:** the runtime owns the op mechanics but stamps the agent as author.
- **C2 (R11 ⟂ Orchestrator) — RESOLVED, and a strength.** Human+agent concurrency is handled by the **CRDT via the established Tiptap/Yjs pattern**: the orchestrator's diff→Steps fold into the `Y.Doc` as ops and converge automatically. Moment.dev needed hand-rolled three-way merge *because it has no CRDT*; we get convergence free. R11's single-writer argument isn't even needed. *Residual (minor):* CRDT converges bytes, not the agent's intent if the human moved the base mid-edit — the usual semantic caveat (known accepted risk).
- **C3 (Orchestrator double-meaning) — RESOLVED as temporal.** Right now orchestrator = **files → diff → Steps → live doc**. It **grows into** the build-separate-artefacts / dev-machine role (N1) when the `conversation-intelligence` and `artefact-generation` layers are designed. Same role, maturity stages — not a contradiction.
- **C4 (alignment thesis) — REFINED; N9 over-stated.** Alignment *is* served by this work: **multiplayer plan/PRD co-editing is itself alignment — sync (editing together) and async (the shared doc over time).** `conversation-intelligence` adds the structured/agent-mediated layer on top; it's the *main* delivery but not the only one. The editing-as-alignment half was undersold in N9.
- **F1 (seam merge-substrate) — NARROWED.** C2 means we use **structured Steps for live agent editing** — aligned with Moment.dev/rtgh, *not* against the field. Text `node-diff3` is reserved for the **coarser external-git (b)→(a) reconciliation** (PR merges, branch advances), a narrower and more defensible use. F1 shrinks to "is text-diff3 adequate for *external-git* reconciliation" = the already-known "frostysoft" accepted risk (Q1).

**Still genuinely open after N10 (external / empirical — not closed by design clarification):**
- **F2 — Mode-2 on research-preview Anthropic primitives** (Channels/Remote Control: preview, subscription-only, liveness-coupled; URI-pull injection unverified). Needs a non-Channels fallback. *Carry to discussion.*
- **Residual F1 / Q1** — text-diff3 adequacy for external-git reconciliation (semantic "frostysoft" risk) — surface auto-merged regions for review; known accepted risk.
- **Serialization-determinism tax & worktree-per-room scale** — real ongoing/operational costs, not blockers.

### N11. Honest refinements to N10 (final review, set 002) — what "RESOLVED" did and didn't close

The final review caught N10's pattern: it **"resolves by re-choosing"** — picking a different mechanism than N9 assumed, then inheriting N7's "proven" label for the part that *did* change. Legitimate, but it leaves a seam where the proven and the chosen design quietly parted. The corrections, for discussion:

- **R1 (was C1) — the agent-authorship layer is unbuilt, not production-grounded.** N7's "proven" rests on Liveblocks/Tiptap, which apply an accepted AI edit **as the *user's* edit** (agent erased at the op level). N10-C1's choice — agent carries its **own Yjs identity** on its ops — reconciles R4 but is a **deliberate divergence from the validated shape**. So: Participant mechanism is proven up to *model→intent→runtime→ops*; the *ops-carry-agent-authorship + agent-presence-identity* layer is **our extension — feasible-looking** (Electric's agent-as-peer has a distinct identity) but **unbuilt, and no agent-as-peer-on-Hocuspocus example exists** (deep-dive open Q). Don't present that sub-part as production-grounded.
- **R2 (was C2) — the stale-base hazard is mechanical, not merely semantic.** N10-C2 ("CRDT gives convergence free") conflates two problems. The CRDT merges *ops once formed*; it does **not** rescue **Step *generation* against a moved base** — Steps computed against base B can mis-apply once the `Y.Doc` advances to B′. That's the *mechanical* hazard Moment.dev actually engineered around (rebase + halt-writes-while-agents-run), and N10 booked it as a minor *semantic* residual. Real, under-weighted.
- **R3 (was C3) — "temporal" is a relabel, not a reconcile.** The v1 orchestrator writes **back into the shared doc**; the N1 builder pointedly does **not** (the shared doc is its *spec input*). "Same role, maturity stages" defers a **write-target inversion**. A discussion planning a single "orchestrator" growth path could inherit incompatible write-back assumptions — flag the divergence explicitly.
- **R4-gov (F4/#5) — governance can *reshape* the architecture, not just wrap it.** "No shell for untrusted-triggered agents" would **remove the execute capability** the whole role axis (N6) is built on. The dependency runs **governance → architecture**, not architecture-then-policy. Surface that direction so discussion doesn't treat governance as additive.
- **R5-multi (N6-open/#8) — multi-agent topology is the *same* assumption as R1, unexamined.** The whole N3×N6 lattice is reasoned for **one** agent. Whether two Participants can co-edit, whether R4's accountability roll-up survives concurrent agents, and how subagent work (`parent_tool_use_id`) is attributed are untouched. And the enabler is op-level agent identity (R1) — so **if agent-identity proves awkward on Hocuspocus, both single- and multi-agent attribution move together.**
- **R6-uripull (N4/F2) — the pivotal checkable unknown.** URI-pull-over-Remote-Control isn't just "research-preview risk"; it's a **specific feasibility claim** (RC is outbound-poll-only, MCP stays local — can workspace-resolving tools even reach the remote instance?). The "additive, not re-architecture" growth story *and* the non-Channels fallback both depend on the answer. Verify early.

**Genuinely discussion-ready (final review, not re-litigated):** the runtime landscape (H1–H4), the propose-approve *pattern*, the (b)→(a) seam reuse for the execute path, the F1-seam narrowing to external-git-only text-diff3, and the C4 alignment-thesis refinement.

## Open — what this pass might own

The agenda to shape with the user (not exhaustive; let the session lead):

1. **Runtime strategy** — ratify "two runtimes behind one `AgentRunner` abstraction" (cloud SDK-in-E2B as the always-on default; local Channels/Remote-Control as the headline power mode). Is the cloud runner the foundation and local the differentiator, or is local genuinely central as the brief leans?
2. **The doc⇄filesystem impedance** — agents edit files; the workspace is a CRDT. This is the same seam as versioning-and-git's (b)→(a), now driven by agent diffs. Does an agent work on a worktree/snapshot then reconcile (like Remote Control `--spawn worktree`), or edit the live doc? How does this compose with the propose-approve permission layer (H6)?
3. **Invocation model** — `@mention` vs separate AI chat stream vs both; one-shot vs long-lived session.
4. **Visibility schema** — normalise on a `stream-json`-derived event format vs adopt **AG-UI**; how agent activity becomes a first-class presence participant on the existing realtime layer.
5. **Governance / prompt-injection** — discussions/comments are *untrusted input fed to an agent with edit+shell tools*. Sender gating, default-deny egress, tool allowlists, `PreToolUse` policy, human approval for `Bash`/network, scoped writable paths.
6. **Auth/billing fork** — cloud paths bill on API key; local Channels/Remote-Control need claude.ai subscription/Console auth and reject API keys. Two auth+billing stories; Anthropic forbids reselling claude.ai login.
7. **Managed Agents as accelerator** — accept beta/no-ZDR to skip building sandbox+session infra initially?
8. **Multi-agent** — expose subagents/agent-teams; how is *their* work surfaced (SDK tags subagent messages with `parent_tool_use_id`)? Ties to chat's secondary-agents and conversation-intelligence's agent-as-active-participant.

---
