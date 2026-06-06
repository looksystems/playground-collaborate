# Research: Channels-equivalents in other coding agents (Collaborate epic / ai-agents)

Date: 2026-06-06. Standalone scratch research. Sources cited inline + at the bottom.

Question: **do other coding agents / agent frameworks support a concept similar to
Claude Code "Channels"** — connecting an external/shared/cloud session to a
*locally-running* agent in the user's own terminal/environment, with the three
properties that make Channels distinctive: (1) **push-in of external events** into a
running local session, (2) a **reply path** back out, and (3) a **permission/approval
relay**? And which protocols could implement the pattern generically even where no
product ships it.

---

## What "Channels" is — the bar to match

A Claude Code **channel** is an **MCP server that runs on the same machine as Claude
Code**, spawned by Claude Code as a **stdio subprocess**. It is the bridge between
external systems and a *running* local session. Four ingredients define it
(all from the official reference, https://code.claude.com/docs/en/channels-reference):

1. **Push-in (inbound) of external events.** The server declares
   `capabilities.experimental['claude/channel'] = {}` and emits
   `notifications/claude/channel` with `{ content, meta }`. Claude receives it
   in-context as `<channel source="..." key="val">content</channel>`. Transports
   shown: poll a chat platform (Telegram/Discord) **or run a local HTTP listener on
   `127.0.0.1`** and forward POSTs (a webhook/`curl`-able receiver). Events arrive
   **only while the session is open**; they queue and are delivered on the next turn.
2. **Reply path (outbound).** A two-way channel exposes a standard MCP **reply tool**
   (`reply(chat_id, text)`); Claude calls it to send results back through the server.
3. **Permission relay.** Declaring `capabilities.experimental['claude/channel/permission']`
   makes Claude Code forward tool-approval prompts
   (`notifications/claude/channel/permission_request` with `request_id`, `tool_name`,
   `description`, `input_preview`) to the channel; the server returns
   `notifications/claude/channel/permission` with `behavior: allow|deny`, applied if the
   `request_id` matches an open request. The local terminal dialog stays open in
   parallel; first answer wins. This lets a **remote** person approve/deny a tool call.
4. **Sender-gated trust.** An ungated channel is "a prompt injection vector"; the docs
   require gating on **sender identity** (allowlist), bootstrapped via a pairing-code
   flow. Research preview; custom channels need `--dangerously-load-development-channels`;
   org policy `channelsEnabled` off by default on Team/Enterprise.

Note the **complementary** feature, **Remote Control** (`claude remote-control` / `/rc`,
shipped 2026-02-25, https://code.claude.com/docs/en/remote-control): the local Claude
Code process makes an **outbound HTTPS** connection to the Anthropic API and **polls**
for instructions (no inbound port), so a phone/browser can drive the *same* local
session; code/secrets/MCP stay local; one remote connection per session; ~10-min outage
times it out. Channels = "external systems push events into my local agent"; Remote
Control = "I drive my local agent from another device, relayed via Anthropic."

So the precise bar a competitor must clear to be a *true* equivalent: a documented
contract by which an **external/remote/shared system pushes events into an agent running
in the user's own local environment**, gets **structured replies**, and can **relay
permission decisions** — without the agent's execution leaving the user's machine.

---

## Per-tool survey

### Group A — Has a real, channels-like equivalent (remote/external → local running agent, push-in + reply + approval)

| Tool | Mechanism | Push-in | Reply | Permission relay | Runs on user's machine | Maturity |
|---|---|---|---|---|---|---|
| **Roo Code + `roocode-mcp-server`** | Community MCP server exposing the running Roo Code VS Code extension as MCP tools | Yes (`roocode_start_task`, `roocode_send_message`) | Yes (status + message history, SSE notifications) | **Yes** (`roocode_approve_action` / `roocode_deny_action`) | Yes (local VS Code instance) | **Community / early-stage** (localhost-only; ~0 stars; not battle-tested) |
| **Claude Code Remote Control** | (reference; same vendor) outbound-relayed drive of local session | drive, not arbitrary push | yes | implicit (you act in-session) | Yes | Research preview |

**Roo Code is the closest third-party analogue found.** The `roocode-mcp-server`
(https://github.com/ResonanceGroup/roocode-mcp-server) is an MCP server that "allows
remote control of a running RooCode instance within VSCode": external MCP clients can
start tasks, send messages, **monitor task state via SSE notifications or polling**, and
crucially **approve or deny** file operations / command executions remotely
(`roocode_approve_action`/`roocode_deny_action`) instead of requiring local interaction.
That is push-in + reply/status + permission relay into a locally-running agent — the same
shape as Channels. The difference is maturity and provenance: it is a single-author,
localhost-only community project, not a vendor-documented protocol. (Roo Code's own
remote/headless story otherwise points users at the paid **Roo Code Cloud**.)

### Group B — Partial (some ingredients, but not the full remote→local push-in+reply+permission contract)

| Tool | What it has | Missing vs Channels |
|---|---|---|
| **OpenAI Codex** | Shared state across CLI / IDE / Cloud; `codex cloud` to triage/launch/apply cloud tasks from the terminal; `codex cloud exec --env`. | The bridge is **cloud↔local handoff of tasks/diffs**, not external events pushed into a *running* local session with a reply tool + permission relay. Execution moves between surfaces; no "POST an event into my live local agent" contract. |
| **GitHub Copilot CLI** | `/delegate` (or `&` prefix) pushes a task to the **cloud** coding agent; `/resume` switches between local and remote sessions; supports local+remote MCP servers. | Direction is **local→cloud delegate** then resume; the cloud agent runs on GitHub infra and returns a PR. No external-event push-in into the *local* CLI session, no remote permission relay into it. |
| **Cursor** | Cloud/background agents + **local↔cloud handoff** (one-click bring a cloud agent's work to local for iteration), Cloud Agents **REST API + webhooks**, `@cursor/sdk`. | Cloud agents run **exclusively in Cursor's VMs**, not the user's machine; handoff is **PR/branch + artifacts**, explicitly *not* an event-stream/approval relay into a local agent. Webhooks notify *you about cloud agents*, not push events into a local one. |
| **Aider** | `--watch-files` turns IDE/editor comments (`AI!`/`AI?`) into instructions; scriptable via CLI/Python; runs fine over SSH+tmux. | Triggers come from **local files the user edits**, not a remote/external event push with a reply+permission contract. "Remote" = run the CLI on a remote box via SSH; no orchestrator→agent event channel. |
| **OpenHands** | Runtime is a **sandboxed action-execution server over REST** (Action→Observation loop); `RemoteRuntime`/`APIRemoteWorkspace` let the backend drive a **remote** runtime over HTTP. | Architecture is **orchestrator drives a (usually remote) sandbox**, the inverse of "external pushes into the user's local agent." Could be configured local (`LocalRuntime`), but it's the OpenHands backend in control, not a third-party event-push + permission-relay contract. |
| **Zed external agents (ACP)** | Zed **spawns the agent as a local subprocess over stdio**; two-way ACP messaging; **tool-permission forwarding** (Zed approves the agent's tool calls). | The *editor* (local client) drives a *local* agent; there is no remote/cloud orchestrator pushing events in, and approvals are local-user, not relayed to a remote device. (ACP as a protocol could enable more — see Protocols.) |

### Group C — None (cloud-VM agent or local-only, no remote→local push-in bridge)

| Tool | Model | Why no equivalent |
|---|---|---|
| **Google Jules** | Async **cloud-VM** agent: task pool → ephemeral Google VM → PR. Driven via Jules UI, GitHub-issue mention, **Jules API**, or `/jules` in Gemini CLI. | Everything runs in Google's cloud; you delegate and get a PR. No live local session to push into, no remote permission relay into a local agent. |
| **Gemini CLI (core)** | Local terminal agent; also an **ACP client** (can host other agents) and the ACP reference agent. | No documented external-event push-in / reply / permission-relay-to-remote contract of its own; the Jules extension just delegates to cloud. |
| **Devin (Cognition)** | Autonomous **cloud** agent (Slack/web/API triggers). | Cloud-hosted; not a local-terminal-shared model. |
| **Sourcegraph Amp** | CLI + IDE agent; ACP-compatible per ACP registry. | No documented channels-equivalent; ACP integration is editor↔agent, local. |
| **Continue.dev** | IDE/CLI assistant + MCP client; "agent" mode. | Consumes MCP tools; no documented inbound-event-push + reply + permission-relay-into-a-running-session contract. |
| **Cline** | VS Code agent; can run **headless in CI** (GitHub Actions/GitLab). | Core functionality is **GUI-only**; an open discussion (cline#2622) *requests* exactly an external HTTP/WebSocket control API — i.e. it does **not** exist yet in core. Headless-in-CI is one-shot, not a live remote→local bridge. |

---

## Protocol-level enablers (could implement a "channels equivalent" generically)

The key realisation: **Channels is essentially "MCP server-initiated notifications +
tools + a custom permission-relay extension, over stdio, into a running agent."** Several
open protocols provide some or all of those primitives; whether they reach the *full* bar
depends on transport direction and whether a permission-relay convention exists.

- **MCP (Model Context Protocol)** — the substrate Channels itself is built on. Base MCP
  already has **server→client notifications**, **tools**, **elicitation**, and (over
  Streamable HTTP/SSE) network transports. Channels adds three Claude-Code-specific
  extensions on top: the `claude/channel` capability, the `notifications/claude/channel`
  method, and the `claude/channel/permission` relay. **Any MCP-capable agent could
  implement the same pattern** — push external events as server notifications, expose a
  reply tool, and (the only non-standard bit) define a permission-relay notification pair.
  The `roocode-mcp-server` is essentially a worked example of doing exactly this for a
  different agent. So the pattern is **portable, not Anthropic-proprietary** — but the
  permission-relay convention is bespoke per agent today.
- **A2A (Agent2Agent)** — now v1.0, Linux Foundation governed (merged with IBM's ACP).
  Agent↔agent over JSON-RPC/HTTP with **SSE streaming + server-initiated push
  notifications to a client webhook** for long-running/disconnected tasks, plus
  task-management states that explicitly accommodate **human-in-the-loop / input-required**.
  A2A is the strongest *protocol* match for "remote orchestrator ↔ agent with push +
  reply + approval," but it's **agent-to-agent service interop**, not "push into the
  user's *local terminal* session"; you'd model the local agent as an A2A server, which
  is heavier than a stdio MCP subprocess and isn't how any local coding agent ships today.
- **ACP (Agent Client Protocol, Zed + JetBrains)** — JSON-RPC 2.0, today **editor spawns
  agent as a local stdio subprocess**; two-way; includes **tool-permission forwarding**
  (the client approves the agent's tool calls — a real approval primitive). Direction is
  **local editor → local agent**, the *inverse* of remote→local push-in. But: a
  **Streamable-HTTP transport is a roadmap proposal** (agent exposes one HTTP endpoint,
  client connects over HTTP, SSE back), and **ACP proxy chains / SSH-remote agents** are
  documented patterns. So ACP *could* grow into a remote-orchestrator-drives-local-agent
  bridge with built-in permission relay — closer in spirit to Channels than any other
  open protocol — but the productised reality today is local-only.
- **AG-UI (CopilotKit)** — standardises the **agent→UI event stream** (~16 typed events:
  lifecycle, text deltas, tool calls, state patches, **approval pauses**). It's the
  *visibility/approval-surfacing* half (great for fanning agent activity + approvals to
  collaborators) but **not** an inbound-event-push transport into a local agent.
- **LangGraph / AutoGen / CrewAI** — all have **human-in-the-loop / interrupt** hooks and
  (LangGraph) durable interrupt-and-resume; some support remote execution. These let you
  *build* an orchestrator that pauses for approval, but they are frameworks for agents
  *you* host, not a contract for pushing into someone else's **local** coding agent.

---

## Assessment — is Claude Code Channels genuinely differentiated?

**As a shipped, vendor-documented product feature: yes, it is currently distinctive.** Of
the major commercial coding agents (Codex, Copilot, Cursor, Jules, Devin), **none ships a
feature whose purpose is "let an external system push events into a *running, local* agent
session, with a reply tool and a remote permission-approval relay, while execution stays
on the user's machine."** Their "remote" stories are the opposite vector: **local→cloud
delegation** (Copilot `/delegate`, Codex `codex cloud`, Cursor/Jules/Devin cloud VMs) that
returns a **PR**. An independent comparison reached the same conclusion against OpenCode:
"I did not find a documented equivalent to what Claude Code Channels now provides"
(opuslon.com).

**As a pattern / protocol primitive: it is becoming common and is not proprietary magic.**
Channels is "MCP notifications + a tool + a small permission-relay extension over stdio."
The exact pattern has already been independently re-created for Roo Code
(`roocode-mcp-server`: push tasks, monitor via SSE, remote approve/deny). MCP, A2A, and
(prospectively) ACP-over-HTTP all supply the transport + push + approval ingredients. So
the *differentiation is in the packaging and trust model* — first-party, sender-gated,
pairing-bootstrapped, org-policy-gated, with a permission relay that runs in parallel with
the local dialog — not in any capability only Anthropic could build.

Net: **Claude Code Channels is the clearest first-party expression of the pattern, Roo
Code's MCP-server is the only third-party analogue that hits all three ingredients (but is
immature/community), and the pattern is otherwise reproducible on open protocols (MCP
today; A2A/ACP-HTTP as it matures).** The cloud-agent crowd is on a different axis
(cloud-VM + PR) and is not a comparator for the local-shared model at all.

---

## Implications for the epic's ai-agents topic

- The existing ai-agents research positions the **local terminal-shared (Channels) model
  as a headline differentiator backed by a cloud runner**. This survey supports that:
  picking Channels gives us the **most mature first-party** instance of a pattern
  competitors largely *don't* offer in product form — a genuine "your real environment,
  remote-driven, with approvals" story.
- **It is not a moat at the capability level.** Because the pattern is just MCP
  notifications + tool + a permission-relay convention, a sufficiently motivated competitor
  (or we ourselves, for a non-Claude agent) can replicate it. The Roo Code MCP server
  proves it. So the differentiation we'd be buying is Anthropic's *packaging/trust model*,
  not exclusivity.
- **Portability hedge:** if we want the same "push discussion/comment events into a local
  agent + reply + approve" UX to work across *multiple* agents (not just Claude Code), the
  reusable substrate is **MCP** (push via server notifications, reply tool, custom
  approval notification) and possibly **ACP** once its HTTP transport lands. AG-UI remains
  the right normalised **agent→collaborators** event vocabulary for the visibility/approval
  surface regardless of which inbound bridge we use.
- **A2A is the closest open protocol to the full contract** (push + reply + webhook +
  human-in-the-loop states) but models the local agent as a network service — heavier than
  a stdio channel and not how local coding agents ship; track it rather than adopt now.

---

## Open questions

1. Does the `roocode-mcp-server` approach generalise enough to be a *vendor-neutral*
   "channels shim" we could maintain for non-Claude agents (Roo, Cline-if-it-ships-an-API,
   Continue), or is it too tied to Roo Code's extension API?
2. Will ACP's **Streamable-HTTP transport** (roadmap) plus its tool-permission forwarding
   make ACP a true cross-editor channels-equivalent — and is Zed/JetBrains likely to add a
   remote-orchestrator-drives-local-agent mode?
3. Is there an emerging **standard permission-relay convention** (the one genuinely
   non-standard part of Channels), or will every agent keep a bespoke approve/deny method?
4. Cline's requested external control API (cline#2622) — is it on a roadmap? If it ships, a
   second mature third-party analogue appears.
5. For our multi-tenant SaaS, does any competitor's bridge avoid Channels' auth constraint
   (claude.ai subscription / Console key, not Bedrock/Vertex)? (Roo's community server has
   no such constraint but inherits Roo's own model auth.)

---

## Sources

Claude Code (the bar):
- Channels reference (protocol/contract) — https://code.claude.com/docs/en/channels-reference
- Channels overview — https://code.claude.com/docs/en/channels
- Remote Control — https://code.claude.com/docs/en/remote-control
- Channels vs OpenCode (independent comparison) — https://opuslon.com/en/blog/claude-code-channels-vs-opencode
- Channels permission-relay bug (corroborates mechanism) — https://github.com/anthropics/claude-code/issues/40064

OpenAI Codex:
- Codex CLI features (`codex cloud`, `codex cloud exec`) — https://developers.openai.com/codex/cli/features
- Codex Web/Cloud — https://developers.openai.com/codex/cloud

GitHub Copilot:
- Copilot CLI GA (delegate / autopilot / resume) — https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/
- Delegate to Copilot coding agent — https://github.blog/changelog/2025-10-28-github-copilot-cli-use-custom-agents-and-delegate-to-copilot-coding-agent/
- Copilot cloud agent (VS Code) — https://code.visualstudio.com/docs/copilot/copilot-cloud-agent

Cursor:
- Cloud Agents (cloud-VM execution, PR handoff) — https://cursor.com/docs/cloud-agent
- Cloud Agents API endpoints — https://cursor.com/docs/cloud-agent/api/endpoints
- Cloud Agent webhooks — https://cursor.com/docs/cloud-agent/api/webhooks

Aider:
- Watch-files / IDE integration — https://aider.chat/docs/usage/watch.html
- FAQ (remote over SSH) — https://aider.chat/docs/faq.html

Cline / Roo Code:
- Roo Code MCP remote-control server (closest analogue) — https://github.com/ResonanceGroup/roocode-mcp-server
- Cline: expose API/CLI for remote control (open request) — https://github.com/cline/cline/discussions/2622
- Build a remote RooCode agent for cloud workflows — https://medium.com/@justinduy/how-to-build-your-own-remote-code-agent-with-roocode-for-cloud-workflows-0db9027cff51

Jules / Gemini / OpenHands:
- Jules extension for Gemini CLI — https://developers.googleblog.com/en/introducing-the-jules-extension-for-gemini-cli/
- Jules async architecture — https://www.digitalapplied.com/blog/google-jules-gemini-async-coding-agent-guide
- OpenHands runtime architecture (REST action server, remote runtime) — https://docs.openhands.dev/openhands/usage/architecture/runtime
- OpenHands remote runtime — https://docs.all-hands.dev/modules/usage/runtimes/remote

Protocols:
- Zed external agents (ACP, local stdio subprocess, tool permissions) — https://zed.dev/docs/ai/external-agents
- ACP spec / repo — https://github.com/agentclientprotocol/agent-client-protocol
- ACP proxy chains (remote/extension patterns) — https://agentclientprotocol.com/rfds/proxy-chains
- ACP intro (stdio today, HTTP transport on roadmap) — https://blog.marcnuri.com/agent-client-protocol-acp-introduction
- A2A specification (SSE + push notifications + HITL states) — https://a2a-protocol.org/v0.2.6/specification/
- A2A vs MCP / protocol convergence 2026 — https://zylos.ai/research/2026-03-26-agent-interoperability-protocols-mcp-a2a-acp-convergence
- AG-UI (agent→UI events, approval pauses) — https://docs.ag-ui.com/introduction
