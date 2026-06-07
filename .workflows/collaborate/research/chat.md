# Research: Chat

Research into the multi-user, Slack-style chat layer over the collaborate workspace — the conversation surface tying discussion to artefacts, comments, and agent activity, and the entry point for @-mentioning AI agents. Focus: what chat options/technologies fit the established stack direction.

## Starting Point

What we know so far:
- **Prompted by:** After concluding `document-editing` research, the user wants to research the chat layer — the multi-user, Slack-style conversation layer over the workspace and the entry point for @-mentioning AI agents. The driving question: what chat options/technologies are out there that would work well with the established stack direction?
- **Already established (from `document-editing` research):** a strong architectural direction — a self-hosted, CRDT/Yjs-based (or possibly prosemirror-collab) editing substrate over **server-managed git worktrees**, real git (branches-never-main, idiomatic PRs/merges), per-project app-owned RBAC, humans + agents co-editing, and a **build-not-buy** posture.
- **Starting point:** Technical feasibility and general direction — explore self-hostable/open-source chat backends and realtime infrastructure, build-vs-buy options, how chat ties to artefacts + comments + agents (the @-mention entry point), and how a chat layer composes with the existing realtime/presence layer (Yjs/Hocuspocus or equivalent), per-project RBAC, and the git-backed worktree model.
- **Constraints:** Should fit the established stack — self-hosted, open-source-leaning, build-not-buy posture, composes with Yjs/Hocuspocus realtime + presence, per-project RBAC, git-backed worktrees.

---

## Framing: chat is the *collaborative alignment layer*, not standalone team chat

The user's anchor (opening exchange): chat here is **"a collaborative layer between all participants"** — explicitly inspired by **Maggie Appleton's "Zero Alignment"** essay and **GitHub Next's ACE** project. This is a material reframe away from "add a Slack clone."

**Maggie Appleton — "One Developer, Two Dozen Agents, Zero Alignment"** ([maggieappleton.com/zero-alignment](https://maggieappleton.com/zero-alignment)):
- Thesis: the "one dev commanding two dozen agents in parallel" vision is *misaligned scaling* — "nine women make a baby in one month" logic. Individual throughput doesn't solve inherently **collaborative** problems.
- The bottleneck has shifted: code generation is now fast/cheap; the hard question is no longer *how to build it* but **"should we build it"** — i.e. team consensus on direction *before* implementation.
- "Zero alignment" = the absence of team agreement on *what* to build. When implementation gets cheap, teams skip planning and lose the early alignment checkpoints; PRs/issues become **dumping grounds for alignment failures** rather than collaboration artefacts.
- Existing tools (GitHub, Slack, Jira) weren't built for agentic workflows — they funnel massive agent output into outdated primitives.

**Design principles ACE embodies (per the essay):**
1. **Shared context** — multiplayer workspace, real-time visibility into prompts, previews, and team discussion.
2. **Just-in-time planning** — collaborative *plan documents* edited simultaneously *before* agents execute.
3. **Continuous alignment** — planning and building are cyclical, not sequential.
4. **Accessible interfaces** — Slack-like chat lets designers, PMs, devs participate *equally*.
5. **Persistent environment** — cloud-backed microVMs preserve state across team members.
6. **Rich intelligence** — agents synthesise conversation history to proactively surface context/decisions.

**GitHub Next ACE** ([ace.githubnext.com](https://ace.githubnext.com/), [githubnext.com talk](https://githubnext.com/talks/one-developer-two-dozen-agents-zero-alignment/)): a realtime, multiplayer **coding-agent workspace** — "like Slack, GitHub, and Claude/Copilot had a baby." You work with agents *and* coworkers in the same space: shared chats, shared context, shared cloud computers. Features: Slack-like chat + **shared terminal** for all session participants + **live preview** for the whole team + real-time multiplayer code editing (when manual intervention needed) + direct PR creation with **bidirectional links** between ACE sessions and GitHub. Frames existing coding agents as *single-player* tools that cause "coordination debt" and misaligned output. (~technical-preview stage; native macOS app.)

**Implication for our `chat` topic:** chat is not a side conversation surface — it's the **coordination / alignment substrate** of the whole workspace, the medium where humans + agents converge on *what to build* and steer *while building*. It sits adjacent to (and overlaps) the planning, document-editing, and ai-agents topics rather than being a self-contained feature. The @-mention isn't a bolt-on; the conversation *is* the control plane.

> **Open tension to explore:** how much of this is "chat" vs "the workspace itself"? ACE fuses chat + terminal + preview + editor + PR into one session object. Our research needs to find the seam: what part is genuinely the *chat/conversation* layer (the thing this topic owns) vs what belongs to ai-agents / document-editing / planning.

---

## Durability & storage — chat and comments are siblings

**User (this session):** conversations should be **durable**, with **both agents and humans** as first-class participants. *Where* they're stored is an open question — **likely server-side, with an option to persist in git**. **"Ditto comments"** — comments follow the same storage model.

Key takeaways:
- **Chat ≠ ephemeral.** The durable archive matters (this is the alignment-trail / decision-record framing — the conversation is part of the project's memory, not throwaway).
- **Agents and humans are symmetric producers** of durable messages. Agent messages need the same first-class treatment as human ones: attribution, threading, and being the target/source of @-mentions.
- **Chat and comments share a storage model** — both server-first, both with an *optional* git-persistence path. This strongly suggests they may be **the same underlying primitive** (a durable, attributed, anchored message store) with two presentations: *comments* anchored to a span in an artefact, *chat* anchored to a channel/thread/session. Worth testing whether to build one messaging substrate underneath both.
- This directly echoes `document-editing`'s comments work: that research landed on **"fuzzy-anchor + out-of-document store as the foundation"** and left open-Q #11 — *"orphan-branch comment storage vs our own datastore."* Chat inherits the same open question. → ties to `document-editing`, `access-control`, `versioning-and-git`.

**Architectural distinction surfacing — transport vs persistence (two separate layers):**
- **Realtime transport** — how a message *appears live* to other participants (presence, typing, instant delivery). Could ride the existing Yjs/Hocuspocus WebSocket, or a dedicated pub/sub.
- **Durable persistence** — the authoritative stored record (server DB primary; git optional). Independent of how it's delivered live.
- Conflating these is where a "buy a chat backend" decision gets murky: Matrix/Rocket.Chat/Mattermost bundle *both* transport and persistence in one opinionated stack, which may collide with the realtime layer we already run.

**Open questions opened here:**
- What does **"persist in git"** actually buy — decision-trail-as-part-of-repo (audit/portability), or a sync/export feature? What's the git shape (commit log, orphan branch à la comments idea, sidecar files)?
- **One primitive or two?** Is there a single messaging/annotation substrate under both chat and comments, or are they distinct systems that merely share a storage policy?

---
