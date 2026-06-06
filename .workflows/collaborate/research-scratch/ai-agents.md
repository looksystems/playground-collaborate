# Research: AI Agents (Collaborate epic)

Topic: Cloud and local terminal-shared AI agents that edit documents from
discussions and comments, with visible agent work.

Date: 2026-06-06. Sources are current as of mid-2026 and cited inline + at the
bottom. All Claude-specific claims are grounded in official Anthropic docs.

---

## Overview

The epic wants AI agents that modify documents in a collaborative workspace,
triggered by `@`-mentioning an agent or via a dedicated AI chat stream, with
agent activity **visible** to other collaborators (Claude Code as the reference
UX). The brief names two deployment models and flags the **local
terminal-shared** model as potentially central.

After researching the current (2025-2026) landscape, the two models map cleanly
onto three concrete Anthropic-supported paths plus a generic sandbox path:

| Path | Where the agent runs | Anthropic feature | Maturity |
|---|---|---|---|
| A. Self-hosted agent in our own sandbox | Our cloud (E2B/Modal/Daytona/Lambda) | **Claude Agent SDK** (library) | GA |
| B. Anthropic-managed agent | Anthropic cloud | **Managed Agents** REST API | Beta (`managed-agents-2026-04-01`) |
| C. Anthropic-hosted Claude Code | Anthropic cloud, GitHub-cloned | **Claude Code on the web** (`--remote`) | Research preview |
| D. User's own machine, shared into our session | The user's laptop/CI | **Channels** + **Remote Control** | Research preview |

Paths A-C are the "cloud-hosted standard coding agent" in the brief. Path D is
the "local terminal-shared agent connected to the session (e.g. via Claude Code
channels)." Critically, **Channels is a real, documented Claude Code feature** —
an MCP-server contract for pushing external events into a *running* local
session and getting structured replies/permission-approvals back. That is the
single most important finding for assessing the "central to the whole system"
claim (see that section).

A key architectural reality that shapes everything below: the unit of work for a
coding agent is a **filesystem + a shell**, not a rich-text document. Whichever
path we pick, "edit the document from a discussion" means: (1) materialise the
doc(s) as files the agent can read/edit, (2) run an agent turn seeded with the
discussion/comment context, (3) capture the resulting diff, and (4) merge it
back into the collaborative document model (likely a CRDT — see the realtime/doc
research). The agent paths differ mainly in *where step 2 happens* and *how much
of the runtime we own*.

---

## Cloud-hosted agent model

Two sub-questions: (1) what sandbox runs the agent, (2) what agent harness runs
inside it.

### Sandbox options (running untrusted/agent-generated code)

Agent-generated edits + arbitrary `Bash` are untrusted code. They must not run
on a shared app server. The 2026 sandbox market has consolidated around a few
players with different isolation/cost/statefulness tradeoffs:

| Provider | Isolation | Cold start | Statefulness | ~Price | Notes |
|---|---|---|---|---|---|
| **E2B** | Firecracker microVM (own kernel per sandbox; same tech as AWS Lambda) | ~150 ms | Pause preserves filesystem **and** memory/running processes | ~$0.05/vCPU-hr; $100 free credit | Strongest isolation; biggest template catalog; built specifically for AI-agent code exec |
| **Daytona** | Containers (shared host kernel) | sub-90 ms (claimed 27 ms optimized) | Persistent workspaces, stop/archive, persistent volumes | ~$0.05/vCPU-hr, usage-based | Fastest cold start — wins when spinning a fresh sandbox per agent turn |
| **Modal** | gVisor (syscall interception) | fast | Persistent volumes; sandboxes can't accept inbound by default | ~$0.087/hr base 1 vCPU+2GB | Best if GPU work is involved; broader compute platform |
| **AWS Lambda / Firecracker (DIY)** | Firecracker microVM | fast | Stateless by default; 15-min max; ephemeral `/tmp` | per-ms | Cheap and isolated but execution-limited; awkward for long agent loops & persistent FS |
| **Vercel Sandbox** | microVM | fast | Session-scoped | usage-based | Newer; web-dev oriented |

Takeaways for us:
- **Firecracker microVM isolation (E2B / Lambda) is the right default security
  boundary** for running untrusted agent-generated code: hardware-level
  isolation, own kernel per tenant. Container-based (Daytona) trades a measure
  of kernel isolation for cold-start speed; acceptable only with strong
  per-tenant separation and good seccomp/userns hardening.
- **Statefulness matters** because a coding agent loop wants the same filesystem
  across turns (so it remembers what it read/edited). E2B "pause preserves FS +
  memory" and Daytona persistent workspaces both support this; raw Lambda does
  not (you'd rehydrate state each turn).
- **Cost model is per-vCPU-second of *wall-clock sandbox uptime*, not tokens.**
  An idle-but-open sandbox costs money. So the lifecycle policy (when to spin
  up, snapshot, pause, and reap) is a real cost lever. Daytona/E2B fast cold
  starts make a "spin per active task, snapshot on idle" pattern viable.

### Agent harness inside the sandbox

Three Anthropic-supported options, in increasing order of "Anthropic owns the
runtime":

**1. Claude Agent SDK (recommended for self-hosted).** Python/TypeScript
library giving "the same tools, agent loop, and context management that power
Claude Code." The TS package even bundles the native Claude Code binary. Core
surface:
- `query({ prompt, options })` — async iterator of messages (one-shot/streaming).
- `ClaudeSDKClient` (Python) for multi-turn interactive sessions.
- `options`: `allowedTools` (e.g. `Read,Edit,Bash`), `permissionMode`
  (`acceptEdits`, `dontAsk`, `plan`, `bypassPermissions`), `hooks`
  (`PreToolUse`/`PostToolUse`/`SessionStart`/`Stop`/`UserPromptSubmit`/…),
  `mcpServers`, `agents` (subagents), `settingSources`, `resume`/`fork` of
  sessions (sessions persisted as JSONL on *our* filesystem).
- Streaming: `includePartialMessages: true` yields token-level deltas + tool
  call/result events — the raw material for "visible agent work."
- Auth for third-party/SaaS use: **API key required** (`ANTHROPIC_API_KEY`) or
  Bedrock/Vertex/Foundry/Claude-on-AWS env flags. Anthropic explicitly **does
  not allow** third-party products to use claude.ai login / subscription limits
  unless pre-approved. Branding: may say "Claude Agent"/"Powered by Claude" but
  **may not** brand the product as "Claude Code."
- Billing note: from **2026-06-15**, Agent SDK and `claude -p` usage on
  subscription plans draw from a separate monthly "Agent SDK credit." For a
  product we'd be on API-key billing anyway.

We run the SDK *inside* the E2B/Modal/Daytona sandbox (one per
session/document/task), point it at the materialised doc files, feed discussion
context via the prompt and/or an MCP server, and stream messages back to our
backend over the sandbox's stdout or a side channel.

**2. Headless Claude Code CLI (`claude -p`).** Same engine, invoked as a
subprocess. Useful for shell-out simplicity / CI. Key flags:
- `-p/--print` non-interactive; `--bare` skips auto-discovery (recommended for
  scripted/SDK calls, becoming the default for `-p`).
- `--output-format stream-json --verbose --include-partial-messages` →
  newline-delimited JSON event stream. Event types include `system/init` (carries
  `session_id`, model, tools, MCP servers), partial assistant messages (token
  deltas), tool calls, tool results, permission requests, `system/api_retry`,
  and a final `result` (with `total_cost_usd`). Every event carries a
  `session_id` → fully reconstructable audit log of "what the agent did."
- `--allowedTools "Bash(git diff *),Read,Edit"` (permission-rule prefix syntax),
  `--permission-mode acceptEdits|dontAsk`, `--resume <session_id>`/`--continue`.
- `--json-schema` for structured outputs.
This `stream-json` schema is essentially the **wire format for surfacing agent
activity** — we can pipe it straight to collaborators (see Visibility section).

**3. Anthropic Managed Agents (beta REST API).** Anthropic runs **both the agent
loop and the sandbox**. We `create agent` (model, system prompt, tools, MCP,
skills) → `create environment` (Anthropic cloud sandbox *or* self-hosted
sandbox) → `create session` → send user events → stream results back via **SSE**.
Sessions are **stateful by design** (persistent FS + history server-side),
support steer/interrupt mid-run, and are built for long-running async work.
Tradeoffs: requires `managed-agents-2026-04-01` beta header; **not** ZDR/HIPAA
eligible (state is retained server-side, though we can delete sessions/files);
least control over the runtime. Good "skip building sandbox+session infra"
option; the docs explicitly suggest prototyping on the Agent SDK then graduating
to Managed Agents for production.

**4. Claude Code on the web (`--remote`).** Anthropic-managed cloud Claude Code,
GitHub-centric: each session is a **fresh Anthropic VM** with the repo cloned,
4 vCPU / 16 GB / 30 GB, network locked to a **Trusted allowlist** of package
registries by default (None/Trusted/Full/Custom levels), credentials kept out of
the sandbox via a **GitHub proxy** using scoped credentials, and push restricted
to the working branch. It already has a **web diff/review UI with inline
comments you send to Claude**, session sharing (Team/Public visibility), and
"auto-fix PR" reacting to CI/review-comment webhooks. This is the closest
existing product to our epic's UX — but it is **repo/GitHub-shaped and
research-preview**, so it's a UX reference more than a drop-in backend for a
document workspace.

### Cloud security model (the key decision)
- **Isolation:** untrusted agent code → per-tenant microVM (Firecracker/gVisor),
  never the app server. Anthropic's own cloud sessions use "isolated VM per
  session" + "credentials never inside the sandbox" + "scoped-credential
  proxy" — a good blueprint to copy.
- **Egress:** default-deny network with an allowlist (mirrors Claude-on-web's
  Trusted list) to blunt data exfiltration and prompt-injection-driven
  callbacks. Note Anthropic's caveat: even with network "None," the agent can
  still reach the Anthropic API, so data *can* leave the VM via the model
  channel — relevant for any data-residency promise.
- **Secrets:** keep repo/doc-store credentials *out* of the sandbox; broker
  access through a proxy with short-lived scoped tokens (the GitHub-proxy
  pattern). Claude-on-web notes there is "no dedicated secrets store yet" —
  a gap we'd have to fill ourselves.
- **Permissions:** treat every `Bash`/`Write`/`Edit` as gated; use
  `permissionMode`/`allowedTools` + `PreToolUse` hooks to enforce a policy
  (e.g. agent may edit `docs/**` but not run network commands).

---

## Local terminal-shared agent model (Claude Code)

This is the model the brief flags as potentially central. The research found it
is **directly supported and well-documented**, via two complementary Claude Code
features plus the SDK.

### Channels — pushing our session's events into a user's local Claude Code
A **channel is an MCP server, spawned by Claude Code as a stdio subprocess**,
that pushes external events into the user's *already-running* local session and
can receive structured replies. This is exactly the primitive needed to connect
"our cloud session" to "an agent on the user's own computer":

- **Capability handshake:** the MCP server declares
  `capabilities.experimental['claude/channel'] = {}`. Optional
  `'claude/channel/permission'` opts into permission relay; `tools: {}` enables a
  reply tool.
- **Inbound (us → their agent):** server emits
  `notifications/claude/channel` with `{ content, meta }`. Claude receives it
  in-context as `<channel source="..." key="val">content</channel>`; each `meta`
  key becomes a tag attribute (for routing: `chat_id`, `doc_id`, `comment_id`…).
  Two transports shown in the docs: poll a chat platform (Telegram/Discord) or
  **run a local HTTP listener** and forward POSTs (webhook receiver). A
  collaborative app would POST discussion/comment events to that listener.
- **Outbound (their agent → us):** expose a standard MCP **reply tool**
  (`reply(chat_id, text)`); Claude calls it to send results/diffs back. We
  receive them in our process and fan them out to collaborators.
- **Permission relay:** Claude Code can forward tool-approval prompts
  (`notifications/claude/channel/permission_request` with `request_id`,
  `tool_name`, `description`, `input_preview`) to the channel; a verdict
  (`.../permission` with `behavior: allow|deny`) is applied if the `request_id`
  matches. Means a remote collaborator (or our UI) can approve the agent's edits.
- **Trust model (critical):** an ungated channel is "a prompt-injection vector —
  anyone who can reach your endpoint can put text in front of Claude." So every
  channel must gate on **sender identity** (allowlist, not room id). Official
  channels bootstrap via a pairing-code flow (DM bot → code → user approves in
  their session). The local listener binds `127.0.0.1` only — nothing off-machine
  can POST. Org policy gates: `channelsEnabled` master switch (off by default on
  Team/Enterprise), `allowedChannelPlugins` allowlist; during research preview
  only Anthropic-allowlisted plugins register, ours needs
  `--dangerously-load-development-channels` until/unless allowlisted. Requires
  claude.ai or Console-API-key auth (not Bedrock/Vertex/Foundry).

### Remote Control — driving a local session from elsewhere
`claude remote-control` (or `--remote-control` / `/remote-control`) registers the
**local** session with the Anthropic API and **polls outbound over HTTPS only —
never opens an inbound port**. claude.ai/code or the mobile app become a window
onto the local session; conversation stays in sync across surfaces; "nothing
moves to the cloud" (FS, MCP, tools stay local). Connection is **relayed through
the Anthropic API over TLS** with multiple short-lived scoped credentials —
**not peer-to-peer.** Server mode (`claude remote-control`) can host up to 32
concurrent sessions and spawn a **git worktree per session** (`--spawn worktree`)
so parallel agents don't collide. Requires a claude.ai **subscription** (Pro/Max/
Team/Enterprise) — **API keys and setup-tokens are explicitly rejected** for
Remote Control.

Related local-machine triggers documented alongside: **Dispatch** (mobile →
Desktop session), **Slack `@Claude`** (but that runs in Anthropic cloud, not
locally), **Scheduled tasks/Routines**.

### Assessing "central to the whole system"
Strengths of making the local terminal-shared agent central:
- **The user's real environment.** The agent edits the actual repo/files on the
  user's machine with their installed toolchain, local MCP servers, and
  credentials — no need to replicate the dev environment or smuggle secrets into
  a sandbox. For a *product-development* workspace where docs often correspond to
  a real codebase, this is a genuine differentiator.
- **Cost & isolation pushed to the edge.** No sandbox bill, no untrusted-code
  hosting liability for us — the compute and the trust boundary live on the
  user's machine. The user already trusts their own Claude Code.
- **Outbound-only, relayed connectivity** means no inbound firewall holes; the
  Channels + Remote Control primitives to do exactly this already exist and are
  documented contracts, not hacks.
- **Visibility for free-ish.** A channel reply tool + the local session's own
  stream gives us the agent's messages/diffs to broadcast.

Serious limitations that argue *against* making it the *sole* model:
- **Liveness coupling.** Channels deliver "only while the session is open"; if
  the laptop sleeps/closes or the network drops >~10 min, Remote Control times
  out and the process exits. A collaborative workspace can't depend on "Adrian's
  laptop is awake" for the agent to function for the whole team.
- **Auth mismatch.** Remote Control and Channels need **claude.ai subscription /
  Console auth** and are **not available on Bedrock/Vertex/Foundry**; Remote
  Control rejects API keys outright. That's fine for individual power users but
  not a clean basis for a multi-tenant SaaS where we'd otherwise bill via API.
- **Research-preview + org gating.** Both are research preview; Team/Enterprise
  admins must enable them; custom channels aren't on the allowlist yet
  (`--dangerously-load-development-channels`). Risky to make load-bearing.
- **One-machine-per-user, weak fan-out.** Server mode caps at 32 sessions on one
  box; this is "a developer running parallel agents," not "a workspace serving
  many concurrent collaborators."

**Verdict:** the local terminal-shared model is **strategically central as a
first-class, possibly headline, mode — but should not be the only runtime.** It
is the right model for the "power user wiring their real project to the
workspace" story and is the strongest differentiator, but it must be backed by a
cloud path (Agent SDK in our own sandbox, or Managed Agents) for users without a
local Claude Code, for always-on/async work, and for clean SaaS billing.

---

## Invocation & visibility UX

### Invocation
- **`@`-mention an agent:** in our comment/discussion model, an `@agent` mention
  is the trigger. The handler materialises the relevant doc(s) + the comment
  thread context and dispatches an agent turn. For the cloud path: start/resume a
  sandbox session (Agent SDK / Managed Agents) seeded with the thread as the
  prompt. For the local path: POST a `notifications/claude/channel` event
  (`meta: { doc_id, comment_id, author }`) to the user's channel listener; the
  `<channel>` tag carries the mention text.
- **Separate AI chat stream:** a dedicated panel maps to a long-lived agent
  **session** (SDK `resume`/`ClaudeSDKClient`, Managed Agents session, or a
  two-way channel chat bridge). Multi-turn context is preserved by the session
  abstraction in every path.
- **Steering/interrupt:** Managed Agents support send-more-events + interrupt
  mid-run; the SDK supports streaming-input multi-turn; both let a collaborator
  redirect the agent without restarting.

### Making agent work visible (Claude Code as reference UX)
The reference behaviors to replicate, and the wire formats that enable them:
- **Stream the agent's reasoning + actions, not just the final answer.** The
  `stream-json` / SDK partial-message stream emits, in order: session init,
  token-delta text, **tool calls** (e.g. `Edit` with file + patch), **tool
  results**, permission requests, retries, and a final result with cost. Render
  these as a live activity feed ("reading auth.md", "editing section 3",
  "running tests") — this is precisely how Claude Code surfaces its own work.
- **Show file diffs.** Claude Code on the web shows a per-session `+N -M` diff
  indicator opening a diff view with **inline comments you send back to the
  agent**. We should mirror this: capture each `Edit`/`Write` tool call as a diff
  hunk against the doc and render it inline in the collaborative doc, with
  accept/reject and comment-to-agent affordances.
- **Attribute the agent as a participant.** Claude appears as a labeled actor
  (e.g. PR replies "posted under your account but labeled as Claude Code"). In a
  multiplayer doc, the agent should be a **presence cursor / avatar** like any
  collaborator, with its edits attributed and its activity in the presence layer.
- **Audit trail.** Every stream event carries `session_id`; persist the stream as
  the agent's transcript so any collaborator can replay "exactly what the agent
  did," and link artifacts back (Claude-on-web exposes a transcript URL +
  `CLAUDE_CODE_REMOTE_SESSION_ID`).
- **Approvals in the UI.** Surface `PreToolUse` / permission-request events as
  inline approve/deny prompts (acceptEdits for low-risk, explicit approval for
  `Bash`/network). Channels' permission-relay shows this exact pattern remotely.

**Transport for fan-out to collaborators:** the agent stream (whatever path
produced it) is normalised into an event stream our backend pushes to all
viewers over WebSocket/SSE — the same realtime layer used for presence and doc
sync. Note the emerging **AG-UI protocol** (CopilotKit) standardises exactly this
agent→UI event vocabulary (~16 typed events: lifecycle, text deltas, tool calls,
state patches, approval pauses); worth tracking as a possible normalised internal
schema so we aren't locked to Claude's `stream-json` shape. **Liveblocks** is a
candidate off-the-shelf realtime/presence backbone for both human and agent
actors. (Both are corroboration of the pattern, not Anthropic-official.)

---

## Recommended direction

1. **Two runtimes behind one agent abstraction.** Define an internal
   "AgentRunner" interface that yields a normalised event stream (tool calls,
   text deltas, diffs, permission requests, result) regardless of backend.
   Implement two runners first:
   - **Cloud runner (default / always-on):** Claude **Agent SDK** running inside
     an **E2B (Firecracker) sandbox**, one session per active doc/task, with a
     default-deny egress allowlist, secrets brokered via proxy, and a
     snapshot-on-idle / reap lifecycle for cost control. This is the SaaS-clean,
     API-key-billed, isolation-strong baseline that works for every user.
   - **Local runner (differentiator / power user):** a **custom Channel** (MCP
     server, local HTTP listener on `127.0.0.1`) that the workspace POSTs
     discussion/comment/`@mention` events to, plus a **reply tool** and
     **permission relay** to stream results/diffs and request approvals. Pair
     with **Remote Control server mode + `--spawn worktree`** for parallel,
     non-colliding sessions. Gate strictly on sender identity + pairing.
2. **Normalise on a Claude `stream-json`-derived event schema** (consider
   aligning to AG-UI's vocabulary) and fan it out over the existing realtime
   layer so agent activity is a first-class presence participant with a live
   activity feed, inline diffs, attribution, approvals, and a replayable
   transcript.
3. **Treat Managed Agents (beta) as the fast path to a hosted runner** if we want
   to avoid building sandbox+session infra ourselves initially — accept the
   ZDR/HIPAA-ineligibility and beta-header caveats, and keep the Agent-SDK runner
   as the controllable production target.
4. **Use Claude Code on the web as the UX north star** for diff review,
   inline-comment-to-agent, session sharing, and auto-fix-from-events — but do
   **not** assume it as our backend (GitHub-shaped, research preview).
5. **Position local terminal-shared as a headline mode, not the foundation.** Ship
   the cloud runner first (works for everyone, clean billing), then layer the
   local runner as the high-trust, real-environment power feature.

---

## Key decisions & risks

- **Decision: sandbox provider & isolation tier.** E2B (Firecracker, strongest
  isolation, AI-agent-native) vs Daytona (fastest cold start, container kernel
  sharing) vs Modal (gVisor + GPU). Recommend **E2B** for the untrusted-code
  boundary; revisit Daytona if per-turn cold-start cost dominates.
- **Decision: own the agent loop (Agent SDK) vs hand it to Anthropic (Managed
  Agents).** Control/ZDR vs speed-to-build. Recommend SDK-in-our-sandbox for
  production control, Managed Agents as an accelerator/fallback.
- **Decision: how far to lean on the local model.** First-class mode vs
  foundation. Recommend first-class-but-not-sole.
- **Risk — research-preview dependence.** Channels, Remote Control, and
  Claude-on-web are all research preview; `--channels` flag/protocol "may change
  based on feedback." The local model's primitives could shift under us.
- **Risk — prompt injection.** Discussions/comments are *untrusted user input fed
  to an agent with edit + shell tools.* Channels docs are blunt: ungated input is
  an injection vector. Mitigations: sender gating, default-deny egress, tool
  allowlists, `PreToolUse` policy hooks, human approval for `Bash`/network, and
  scoping the agent's writable paths.
- **Risk — auth/billing fork.** Cloud paths bill on API key; local Channels/Remote
  Control require claude.ai subscription / Console auth and reject API keys (RC)
  and third-party providers. Two distinct auth + billing stories to design for;
  Anthropic forbids reselling claude.ai login.
- **Risk — sandbox cost runaway.** Billing is per-vCPU-second of uptime, not
  tokens. Idle sandboxes leak money; need an aggressive lifecycle/reaper.
- **Risk — data residency / retention.** Even network-None sandboxes can exfil via
  the model channel; Managed Agents retains session state server-side (no ZDR).
- **Risk — liveness for local model.** Sleep/network-drop kills local sessions;
  unsuitable as the only runtime for team-wide always-on agents.
- **Risk — doc⇄filesystem impedance.** Agents edit files; the workspace stores a
  (probably CRDT) rich document. The diff-capture-and-merge layer is non-trivial
  net-new engineering and is on the critical path for *every* agent path.

---

## Open questions

1. **Doc representation:** are workspace documents backed by real files/a repo
   (favors local model + Claude-on-web patterns) or an abstract CRDT doc model
   (needs a file-materialisation/merge shim)? This decides how natural each path
   is.
2. **Concurrent agent + human edits:** how do agent diffs merge with live human
   edits in the CRDT — agent works on a snapshot/worktree then 3-way merges, or
   edits live? (Claude-on-web uses a per-session branch; Remote Control offers
   `--spawn worktree`.)
3. **Approval policy:** which agent actions auto-apply (`acceptEdits` for doc
   edits?) vs require human approval (`Bash`, network, deletes)? Per-workspace or
   per-user config?
4. **Local model auth:** can we get our custom channel onto Anthropic's
   `allowedChannelPlugins` allowlist, or do power users self-enable with the
   dev flag? Does requiring a claude.ai subscription for local mode fragment our
   user base unacceptably?
5. **Managed Agents fit:** is the beta's retention model (no ZDR/HIPAA) a blocker
   for target customers? Does its SSE event stream carry enough granularity
   (tool calls, diffs) for our visibility UX?
6. **Sandbox lifecycle/cost target:** session-per-doc vs session-per-task vs
   pooled warm sandboxes; snapshot/pause cadence; acceptable cost per agent turn.
7. **Standardised event schema:** adopt AG-UI as the internal normalised agent→UI
   event format, or hand-roll from Claude `stream-json`?
8. **Multi-agent:** do we expose Claude Code subagents/agent-teams to users, and
   how is *their* work surfaced (the SDK tags subagent messages with
   `parent_tool_use_id`)?

---

## Sources

Official Anthropic / Claude Code docs (primary, current 2026):
- Agent SDK overview — https://code.claude.com/docs/en/agent-sdk/overview
- Run Claude Code programmatically (headless) — https://code.claude.com/docs/en/headless
- Streaming output (Agent SDK) — https://platform.claude.com/docs/en/agent-sdk/streaming-output
- Streaming vs single mode — https://platform.claude.com/docs/en/agent-sdk/streaming-vs-single-mode
- Channels — https://code.claude.com/docs/en/channels
- Channels reference (build your own / protocol) — https://code.claude.com/docs/en/channels-reference
- Remote Control — https://code.claude.com/docs/en/remote-control
- Claude Code on the web — https://code.claude.com/docs/en/claude-code-on-the-web
- Managed Agents overview — https://platform.claude.com/docs/en/managed-agents/overview
- Claude Agent SDK Python repo — https://github.com/anthropics/claude-agent-sdk-python
- Official channel plugins (Telegram/Discord/iMessage/fakechat) — https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins
- Use the Agent SDK with your Claude plan (billing change 2026-06-15) — https://support.claude.com/en/articles/15036540

Sandbox landscape (secondary, 2026):
- Daytona vs E2B (Northflank) — https://northflank.com/blog/daytona-vs-e2b-ai-code-execution-sandboxes
- E2B vs Modal (Northflank) — https://northflank.com/blog/e2b-vs-modal
- Daytona vs E2B vs Modal vs Vercel (StartupHub) — https://www.startuphub.ai/ai-news/artificial-intelligence/2026/daytona-vs-e2b-vs-modal-vs-vercel-sandbox-2026
- AI Code Sandbox Benchmark 2026 (Superagent) — https://www.superagent.sh/blog/ai-code-sandbox-benchmark-2026
- E2B vs Daytona (ZenML) — https://www.zenml.io/blog/e2b-vs-daytona
- Top AI code sandbox products (Modal) — https://modal.com/blog/top-code-agent-sandbox-products
- AI agent sandbox setup guide (Spheron) — https://www.spheron.network/blog/ai-agent-code-execution-sandbox-e2b-daytona-firecracker/

Agent→UI streaming / multiplayer (secondary):
- AG-UI protocol — https://docs.ag-ui.com/introduction ; https://www.copilotkit.ai/blog/introducing-ag-ui-the-protocol-where-agents-meet-users
- Liveblocks (realtime/presence for apps + agents) — https://liveblocks.io/
- Dust (multiplayer human-agent workspace) — https://dust.tt/
