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

## Reframe: the conversation corpus *is* the valuable artefact (archive wholesale, then mine)

**User correction (this session) — supersedes my "selective crystallisation" hypothesis above:**
- **Crystallisation happens via the docs/artefacts**, not via chat persistence. The plan doc / artefact / PR is where a decision becomes durable-and-named. That is a *separate* mechanism from chat persistence — don't conflate them.
- **"Persist in git" means the WHOLESALE conversation** — the full log, not a promoted subset.
- **Why:** *intent, discussions, and alignment are the valuable elements now.* In a world where code/implementation is cheap, the scarce, high-value signal is the **reasoning and the path to alignment** — not just the final decision. So the whole conversation earns archival, not just its conclusions.
- **Aim is two-fold:** (a) **archive** the conversations wholesale; (b) **do useful things with them** — *map, mine, analyse, query,* etc.

**This flips the earlier hypothesis.** Chat is not lightweight chatter discarded once a decision crystallises. The conversation is a **first-class corpus** — the project's intent/reasoning record — to be retained in full and then made *computable*. ("The conversation is the new source code.") This is Appleton's principle pushed all the way: intent and discussion are the assets.

**What this implies architecturally:**

1. **Wholesale durable archive** of all messages (humans + agents), server-primary, with **git as the wholesale persistence target** so the conversation record travels with the repo (portable, audit, co-located with the code it shaped). High potential volume → the *git shape* question gets sharper (periodic structured log? orphan-branch ref namespace? per-thread files as repo artefacts, consistent with the "everything is files in a worktree" stack direction?).

2. **A conversation-intelligence layer** is now in scope — *map / mine / analyse / query*. This is not just storage; it's a structured, semantically-rich corpus needing more than a message table:
   - **Query** — full-text + semantic/vector search over all discussion ("what did we decide about X / why?").
   - **Map** — relationship/knowledge graph: who discussed what, which threads spawned which artefacts/PRs, decision lineage, agent vs human contribution.
   - **Mine** — extract decisions, rationale, action items, unresolved threads, open intent.
   - **Analyse** — alignment gaps, recurring tensions, where consensus did/didn't form.

3. **Likely a hot/cold split** (to validate): **git = durable, portable source-of-truth** (cold archive, co-located with code) while a **server-side store + indexes** (vector/FTS/graph) is the *working* layer that powers realtime delivery and the map/mine/query capabilities (hot). The two sync. Git is a poor query engine for high-volume conversation, so "query git directly" is unlikely to be the real intent — needs confirming.

4. **Feedback loop to agents (closes Appleton's principle 6).** A queryable conversation corpus is exactly what lets agents *"synthesise conversation history to proactively surface context/decisions."* The mining/index layer isn't only for humans (institutional memory, onboarding, decision archaeology) — it's **RAG context for the agents themselves**, so they act with full project intent. Conversation → archive → index/mine → agents query it → agents participate better. Direct tie to `ai-agents` and to any `knowledge-base` capability.

**The technology question has therefore split in two:**
- **(A) the realtime chat substrate** — transport + durable message store (the "is it Matrix/Rocket.Chat/Mattermost or build-thin?" question).
- **(B) the conversation-intelligence layer** — archive→index→map/mine/query/analyse over the corpus, feeding both humans and agents. Arguably where the distinctive product value concentrates, and *not* something off-the-shelf chat backends provide.

**Open questions (updated):**
- **Git shape for a wholesale conversation log** — periodic structured commits, orphan-branch namespace, or per-thread files-as-artefacts? How is volume/commit-cadence bounded (echoes `document-editing`'s commit-boundary debate)?
- **Hot/cold split** — is git the cold source-of-truth with a server index as the hot query/delivery layer? Or a different division?
- **Primary consumer of the mining layer** — agents (RAG/context), humans (search/memory/archaeology), or co-equal? Shapes what map/mine/analyse optimises for.
- **One primitive or two?** (carried) — is there a single messaging substrate under chat + comments?

### Why the corpus is valuable — answers the "is it worth mining?" challenge (user, this session)

Pressure-tested the internal tension (review F13): *if crystallisation happens in the artefacts, what justifies mining the raw conversation?* User's answer is two-part, and it's sharper than "the why behind the what":

**Part 1 — human-facing: the how/why + a fidelity check.**
- Anyone can go back to the **how/why**, not just the *what was produced*. Pull on **unexplored threads** (paths that were raised but not taken).
- **Intent↔artefact fidelity check** — verify whether the generated artefact *genuinely captures the intent* expressed in the conversation. This is a novel capability: traceability from intent (conversation) to output (artefact), so a human *or agent* can audit "does this doc/PR actually reflect what we meant?" The corpus is the ground truth the artefact is checked against.

**Part 2 — agent-facing: a richer queryable surface than linear/compacted history.**
- Giving the collaborating agent the conversation as **another queryable surface** beats feeding it a **linear conversation history that may be compacted** (lossy). The corpus is a *structured, non-linear, non-lossy* memory substrate — the agent queries it for insight rather than re-reading a truncated transcript.
- **"We can do more — cf. dialogue mapping, et al."** → the **map** capability is not just generic entity/knowledge-graph extraction; it points at **argumentation / deliberation mapping** (IBIS — Issue-Based Information System: issues → positions → arguments/pros-cons; Jeff Conklin's *Dialogue Mapping: Building Shared Understanding of Wicked Problems*). This is a precise, researched technique for structuring exactly the *alignment deliberation* the Appleton framing is about. The "map" = the argument structure of how the team reached (or failed to reach) consensus, made explicit and queryable.

**Why this matters for the topic:** it resolves F13 (the corpus *does* hold value the artefacts strip) AND it sharpens Layer B's "map" from "knowledge graph" to "**argumentation map (IBIS-style) + temporal knowledge graph**." Connects directly to the deep-dive's graph options (Apache AGE / Graphiti) — but the *schema* being extracted is deliberation structure, not just entities. New thread worth exploring: **dialogue mapping / IBIS as the conversation-intelligence model.**

### Maturity roadmap: flat-now → structured-later (user, this session) — *convergence/sequencing signal*

User's intended evolution (flagging this as a **sequencing decision** emerging — belongs to discussion/planning to ratify, but the shape is clear):

- **Future state:** the agent is an **active participant** in the discussion, with the **dialogue map as a first-class structure** — the agent doesn't just *query* the deliberation, it *contributes to and reasons over* the IBIS/argument structure directly (emits positions/arguments as first-class moves). Deep integration; ties hard to `ai-agents`.
- **Start state (now):** **persistence + flatter structure.** Capture the durable corpus and a flat retrieval surface (search), *not* the full dialogue-map. "Allows us to grow into the latter."

**The load-bearing constraint this creates:** the start-simple layer must **capture enough fidelity now that the structured (dialogue-map) layer can be extracted retroactively over the historical corpus later.** Don't discard data now that the future structured layer would need — full messages, attribution (human vs which agent), threading, timestamps, and links to artefacts must all be retained from day one, even though only flat search uses them initially. Persist-rich, structure-later. This is the "don't foreclose the growth path" rule, and it maps cleanly onto the deep-dive's layering: **flat layer = wholesale archive + hybrid search (pgvector + FTS, deep-dive F5); structured layer = IBIS/temporal-KG map (Apache AGE / Graphiti, deep-dive F6/F7), added later as extraction over the already-captured corpus.**

> Mirrors the `document-editing` research's "start-simple but design the surface in" posture. Convergence noted — the *sequencing* is decision territory for later phases; research's job here is to confirm the flat foundation doesn't block the structured future (it doesn't, given persist-rich).

### The unifying object: channel = room = session = branch/worktree (user, this session) — *major convergence*

User resolved the conversation-structure question by **collapsing the options rather than choosing between them** — "these aren't mutually exclusive." The model:

- **Open a channel/room/session — which *is* a branch/worktree.** One primitive, four names for the same thing.
- **Invite participants, or they join** (humans + agents).
- Inside it, you **work with the agent and/or yourself on the artefacts** — docs, code, etc. for the project.
- **The chat channel/room/session is persisted.**

**This is the ACE "session" object realized on this stack's worktrees instead of ACE's microVMs** (deep-dive-002 F9: ACE session = chat channel ⊗ microVM ⊗ git branch; here = chat channel ⊗ **worktree** ⊗ git branch). And it **unifies with the `document-editing` research's own revision** — that research already concluded *"room = project/branch worktree"* (the per-file-room concern was superseded by the whole-branch-worktree room). So:

> **One room = { a git branch/worktree } + { the Yjs doc(s) for its artefacts } + { the chat conversation } + { the participants: humans + agents } + { presence/awareness }.**

The chat conversation is **not a separate surface bolted beside the editor** — it's *another facet of the same room* the editing collaboration already happens in. The Yjs/Hocuspocus room that document-editing keys to `project/branch` is the **same** room the chat lives in. This is a strong simplifier: chat reuses the exact realtime/room/presence/RBAC scaffolding already specced for editing — no parallel structure.

**Refinement — the branch/worktree is LAZY (user, this session).** The equivalence is looser than "session ≡ branch": **the session/room is primary and always exists as a *topic/conversation*; the branch/worktree is *lazily created* when discussion turns to work.** A session is a topic *in any event* — you don't pay for a heavyweight branch/worktree every time a conversation starts; the worktree is materialised on demand once talk becomes work. So: **room/session (lightweight, always) ⟶ (lazily, when work begins) git branch/worktree.** A room with no branch yet is just a discussion; once it needs to touch artefacts, a worktree spins up and binds to it. This keeps the unification's benefits (chat is a facet of the room; @-mention = join) while removing the "branch-per-conversation" weight, and softens the ambient-vs-work distinction — *every* conversation is a session/topic; some grow a worktree.

**Implications & threads this opens:**
- **@-mention = bring an agent into the session/room.** The mention is how a participant (agent) joins the room — directly ties the @-mention entry point to the "invite participants / they join" mechanic. Routing the mention = adding the agent as a room participant. → ties to `ai-agents`, `access-control`.
  - **Scope boundary (user, this session):** the **routing/dispatch mechanics** (what fires when you `@agent` — spawn vs queue, how the response returns) **belong to the `ai-agents` topic, not chat.** Chat owns only the **mention *input*** (the Tiptap mention composer) and the **message surface** the agent's response lands in. Resolves review F4 by delegation.
  - **Reference model (user, this session):** the agent in a session is envisioned to work **"like Claude Code channels"** — an agent operating within the channel/session, bound to that session's worktree/branch, participating in the conversation as a first-class member (akin to a Claude Code instance scoped to the worktree). Reinforces the room=session=worktree unification: the agent runs *in* the channel on *its* branch. Detail → `ai-agents`.
- **Access = room membership.** "Invite or join" is the RBAC surface (who can be in the room) — chat access *is* worktree/branch access. → `access-control`.
  - **Scoped (user, this session):** for now, access is **binary — you're a participant or you're not** (no per-facet tiers within a room yet). **Granular sharing to others is a separate topic/phase** — explicitly out of scope for this research.
  - **Access is derived from the project (user, this session):** the hierarchy is **Project → users; Project → sessions**, where a **session is public or private** (private = **invite-only**). To access any session you must first be a **project user**; a *public* session is open to all project users, a *private* session is invite-only within the project. This is the Slack model mapped exactly: **workspace = project, channel = session, public/private channel = public/private session.** Chat access is therefore a *projection of project RBAC*, not a separate permission system — resolves review F3. → owned jointly with `access-control`.
- **Lifecycle: conversation is archived at merge — and this is an OPTION, not a requirement (user, this session).** The **server store is the authoritative live + durable home** for conversations; **git archival is an opt-in feature, not mandatory.** When enabled, it's **not** a continuous per-message stream — it's a **boundary event: chat history is archived when the branch/worktree is merged.** During the session's life the conversation lives in the **server hot store**; at **merge** (if archival is on), it crystallises into the **git permanent record**, landing alongside the code it shaped (the alignment trail and the code merge together). Because it's optional, the git-volume/retention worries are doubly de-risked — a project that doesn't want a permanent repo-co-located archive simply doesn't enable it; the server store still gives durability + query/mine. This is a clean, important resolution:
  - **Resolves the git-cadence/volume concern (review F8 + F12):** no commit-spam — one archival event per session-merge, not per message. Git never sees the high-frequency message stream; it sees the finished conversation as an artefact at merge. The "is wholesale-in-git tractable?" worry largely dissolves because git holds *archived completed conversations*, not a live firehose.
  - **Gives a natural retention/erasure window (answers review F6 partially):** because the conversation is **mutable in the server store until merge**, redaction / secret-scrubbing / "don't archive this" can happen *pre-merge*, before immutability sets in. The escape hatch lives in the pre-archive window. Post-merge the record is permanent — an **accepted, deliberate property** (the merged conversation is the record), with the pre-merge window as the place to scrub. Open design point: secret-scanning/scrub step at the merge-archival boundary.
  - **Open edges:** (a) **abandoned / never-merged branches** — needs a sibling "archive on close/abandon" path or the conversation is lost (is an abandoned session's deliberation worth keeping? probably yes — it's exactly the "rejected paths" value); (b) **ambient project-level chat** not tied to any branch — if every conversation is a session=branch, what archives non-branch chat? Suggests either there is no ambient channel, or project-level chat archives on a different (time/snapshot) boundary. → `versioning-and-git`.

### Closing the remaining threads (user, this session)

- **(a) Intelligence-layer technology (pgvector/Qdrant/AGE/Graphiti/Mem0…) is a SEPARATE TOPIC.** Not resolved here — split out. The deep-dive-002 detail is captured for whenever that topic runs, but the *conversation-intelligence / mining* build is its own research/work unit. (This also matches the maturity roadmap: it's the structured-later Phase-2 layer.)
- **(b) Chat vs comments — distinct, by anchoring scope (resolves review F9 / document-editing open-Q #11).** They are **two primitives distinguished by scope**, not one: **comments are scoped to a *document*** (anchored to a span in an artefact — the fuzzy-text-anchor work in `document-editing`), whereas **chat is scoped to a *room/session/branch*** (anchored to the unit of work, not to text). They may share a storage *policy* (server hot + optional git archive) but they are different things with different anchors. The "one substrate underneath both" question resolves to **no — different scope, different anchoring model.**
- **(c) Agent-vs-human message handling — same as existing AI chat UX (resolves review F14).** From a UX perspective, agent messages are handled the way existing AI chat interfaces already do (streaming responses, etc.); humans and agents stay symmetric as message producers. **Two deferred topics** are the only exceptions/enhancements beyond that baseline:
  1. **HTML artefacts in conversation** — agents emitting rich/HTML output (rendered in-thread) to make output easier to assimilate than walls of text. *Deferred.*
  2. **Dialogue mapping with the agent actively managing the conversation** — the Phase-2 active-participant vision where the agent maintains/structures the IBIS dialogue map. *Deferred* (ties to the flat-now→structured-later roadmap and to `ai-agents`).

### Reframe: components, not systems — rich UX over a build-thin backend (user, this session)

User's pivot off the backend build-vs-buy: *"perhaps we're looking at the wrong level? What chat **components** (rather than systems) could we reuse — what gives us a rich UX even if the backend is Hocuspocus?"*

This decouples the two axes that the full chat backends bundle: **backend (transport+store)** vs **frontend UX (message list, composer, threads, reactions, presence indicators, notifications/inbox, read-state)**. If build-thin wins on the backend (deep-dive F1/F2/F3: AGPL + parallel-identity make the buy options a poor fit), the open question is whether you must *also* hand-build all the chat UX, or whether **backend-agnostic / headless chat UI components** supply the rich surface while wiring to your own Yjs/Hocuspocus + Postgres backend.

**Immediate reuse insight (strong):** the **rich message composer + the @-mention entry point** can almost certainly **reuse the editor already in the stack** — Tiptap/ProseMirror (from `document-editing`), whose `@tiptap/extension-mention` is literally the @-mention autocomplete this topic centres on. So the topic's defining feature (@-mention agents) may be an extension of an editor we already run, not net-new.

**Component categories to survey (→ new deep-dive thread):**
- **Headless / presentational chat UI kits** (BYO backend) vs **vendor-coupled SDK UIs** (Stream/Sendbird/CometChat — tied to their backend, the trap to avoid). Candidates to assess for licence + backend-agnosticism: `@chatscope/chat-ui-kit-react`, `react-chat-elements`, shadcn chat blocks, assistant-ui, etc.
- **Composer** — reuse Tiptap (mentions, slash commands, formatting); how it composes with a message-send model.
- **Notifications / inbox / read-state** — the deep-dive's biggest "must-build" item (F3). Is there a reusable component? (e.g. Novu — open-source, self-hostable notification infra with an inbox component; Knock = managed.)
- **Virtualised message list** (react-virtuoso, TanStack Virtual), **reactions** (emoji-mart), **presence indicators** (reuse Yjs Awareness).

**Net:** the research question sharpens from "which chat system" to "**which reusable UX components + which already-in-stack pieces (Tiptap composer, Yjs awareness) compose into a rich chat surface over a build-thin backend.**"

### Confirmed: hot/cold split (user, this session)

- **Git persistence = archive / permanent record.** Cold. Portable, durable, co-located with the code it shaped. *Not* the thing that gets queried.
- **The live/queryable store lives in the server.** Hot. Powers realtime delivery *and* the map/mine/query/analyse capabilities.
- **Consequence:** git never has to be fast at querying — it's the system of record, not the query engine. The "chat technology" decision therefore resolves into **two independent choices**:
  1. **Realtime substrate + server query/intelligence store** (hot) — delivery, durable working copy, search/mine/map index.
  2. **Git archive pipeline** (cold) — serialise the corpus into the repo as the permanent record.
  These are decoupled; failures/choices in one don't constrain the other.

---

## Technology landscape — substantiated (deep-dives 002 & 003)

Folding the two background deep-dives into the document so the substantiation lives here, not only in cache. Both surface tradeoffs with sources; neither picks winners.

### Realtime substrate — backend build-vs-buy (deep-dive-002)

- **The three full chat backends all lose the same way.** **Matrix/Synapse** (relicensed **AGPLv3** Dec 2023, Element stewardship + CLA), **Rocket.Chat** (MIT base but substantial **non-FOSS EE** parts; CE increasingly requires cloud registration), **Mattermost** (server **AGPLv2**, Team Edition binary MIT, EE commercial). Beyond licence, each brings **its own identity + permission model** (Matrix "power levels," etc.) that **fights app-owned RBAC** — you'd run a second auth system in parallel and reconcile it (Matrix only becomes RBAC-authoritative by *puppeting* it via Application Service/bridge infra built for a different purpose). Federation + E2EE are largely **unused weight** for a single-tenant workspace.
- **Build-thin on existing Hocuspocus/Yjs is the natural fit** (MIT, already running): realtime fan-out, presence/typing, and your RBAC stay authoritative — **no second server, no foreign identity model, no AGPL**. You build threads/search/notifications/read-state, *but* search + mining you must build anyway for Layer B, and no backend supplies those.
- **Liveblocks / PartyKit** are managed-first (per-room pricing / Cloudflare-runtime) — structurally wrong for a self-host/no-per-room-pricing posture; Hocuspocus is the self-host-native option in that category.
- **Optional dedicated pub/sub** if not riding Hocuspocus for chat fan-out: **Centrifugo** (MIT — ships history cache, missed-message recovery, presence: the exact features you'd otherwise hand-build), Soketi (MIT, no persistence), Postgres LISTEN/NOTIFY (zero-infra, payload-limited). ElectricSQL/PowerSync overlap with what Yjs already gives.

### Message data model — resolves review-004 F1/F7 (the load-bearing gap)

The deep-dive answers the "what *is* a message on the substrate" question the prose left implicit: **Yjs/Hocuspocus is a *convergent mutable-document* CRDT; chat is an *append-only log of immutable attributed timestamped events* — a different data model.** A pure-CRDT `Y.Array` of every message **grows unboundedly and reloads its whole history (a known Yjs anti-pattern for high-volume append logs).** Established pattern (and the answer here):

> **Messages are authoritatively stored in a Postgres `messages` table (the server hot store); Yjs/Hocuspocus is used only as the *live edge* (realtime delivery + presence/typing), scoped per-session/channel.** Most chat-on-Yjs setups use Yjs for presence/typing only and a separate append store for messages.

This **carries through the early "transport vs persistence are separate layers" insight to a concrete answer** and names the previously-unnamed authoritative store: **Postgres** (with pgvector + FTS as the flat-search foundation per the roadmap). Resolves review-004 **F1** (persistence model) and **F7** (named technology for the hot store): *Postgres = authoritative message store + search foundation; Yjs = live transport; git = optional cold archive at merge.*

### UX components — vetted with licences (deep-dive-003) — resolves review-004 F4/F5

A Slack-grade surface is assemblable from permissive, backend-agnostic parts; **GOOD vs TRAP**:

| Component | Licence | Backend | Verdict |
|---|---|---|---|
| `@chatscope/chat-ui-kit-react` (+ separate `use-chat` state hook) | MIT | BYO (none bundled) | **GOOD** — strongest presentational kit; msg list, composer, conv list, typing |
| `react-chat-elements` | MIT | BYO | GOOD (less maintained) |
| shadcn chat blocks | MIT (copy-in) | BYO | GOOD (chatbot-shaped; styling source) |
| **Tiptap `@tiptap/extension-mention`** | MIT (*already in stack*) | n/a | **GOOD** — the @-mention composer; multiple triggers → @human vs @agent; slash-commands ride same Suggestion API |
| Yjs **Awareness** (via Hocuspocus) | MIT (*already in stack*) | n/a | **GOOD** — presence + typing, no new mechanism (ephemeral — *not* for durable read-state) |
| `emoji-mart` | MIT | n/a | GOOD — reaction picker |
| `react-virtuoso` / TanStack Virtual | MIT | n/a | GOOD — bottom-anchored virtualised message list (virtuoso = more turnkey for chat) |
| **Novu** (Inbox component) | MIT core (EE extras commercial) | self-hostable | GOOD-ish — realtime Inbox for *notification* feed; adds infra (Mongo/Redis); note it's notification-feed read-state, **not** per-channel message cursor |
| Stream / Sendbird / CometChat | Commercial SDK | vendor cloud | **TRAP** — front-end of a managed backend, per-MAU/room |
| Liveblocks Comments / react-ui | OSS pkg, managed platform | Liveblocks cloud | **TRAP** — inert without the managed platform |
| assistant-ui / Vercel `useChat` | MIT / Apache-2.0 | BYO runtime | **WRONG SHAPE** — model "me + one assistant," not N co-equal human+agent peers |

- **Composer reuse caveat (review-004 F5):** reusing the *mention extension* is cheap and clearly right; reusing the *whole Tiptap editor as a chat composer* is established prior art (ueberdosis discussion #4475, slash-command example) **but** needs work — Enter-to-send vs Enter-newline keymaps, transient submit-and-clear buffer, chat-style paste handling, bundle weight. So "reuse the composer" = real but not free; the @-mention *input* is the free part.
- **Read-state (review-004 F6):** durable per-user read cursors are **per-participant state, not shared-document data** → **must NOT live in the Yjs CRDT** (Awareness is ephemeral; the message YDoc is shared). Pattern: **`last_read_message_id` per (user, session) in Postgres**; unread = messages after the cursor. Novu covers the *notification* feed (mentions/replies), **not** the per-channel message cursor — the two are complementary. The per-channel unread badge is a small genuine build (cursor table + count query + badge component); no turnkey backend-agnostic component exists.
- **The honest gap:** no library is purpose-built for *multi-human + multi-agent peer chat*; the MIT kits get ~80%, with **threads, reaction aggregation, and read-cursors** as small composed builds.

### Conversation-intelligence (Layer B) — pointers only; OWNED BY A SEPARATE TOPIC

Captured for the future intelligence-layer topic (not decided here): self-hostable hybrid search via **pgvector + BM25** (ParadeDB `pg_search` is AGPL; native `tsvector` or TigerData `pg_textsearch` avoid it) fused with **RRF**; "map" via **Apache AGE** (Apache-2.0, graph-in-Postgres — best fit-with-stack) or **Graphiti** (Apache-2.0, temporal KG for agent memory, on Neo4j Community = GPLv3); RAG-over-conversation prior art **Mem0 / Letta / Graphiti**; "map" schema = dialogue-mapping/IBIS deliberation structure (not just entities). Git-archive-of-chat prior art is all **append-only JSONL/markdown per-thread export** — no orphan-branch chat precedent found; files-as-artefacts-in-worktree is the better-attested shape.

## Open edges for the discussion phase (lifecycle & navigation)

Genuinely unresolved within chat's own scope (review-004 F2/F3/F8) — logged, not decided:

1. **Ambient project-level (non-session) chat (F2) — DECIDED for now (user, this session).** **Stick with session-based rooms for now** — and the lazy-worktree refinement (above) absorbs much of the concern: since a session can exist as pure discussion before any branch, "just talking" already has a home (a session/topic without a worktree). **Logged candidate idea:** a **general / water-cooler-style channel per project**, outside the session model — judged a good idea we *might* find we need and/or **can easily add later** (would archive on a different boundary — time/snapshot, or never). Not built now; parked as a clean future addition.
2. **Abandoned / never-merged session archival (F3) — RESOLVED (user, this session).** The disposition of an abandoned session is a **user-directed action**, not a hardcoded policy: on abandoning a branch/session the user chooses to **archive to git** *or* **discard** — and it **may still live on the server** even if not git-archived (again, user-directed). So nothing is silently lost: the rejected-paths value is preserved *when the user chooses to keep it*, giving user agency over their own deliberation record. "Abandoned" thus becomes a first-class session lifecycle state with a user-chosen disposition {archive-to-git | retain-on-server | discard}. Consistent with the "git archival is optional" stance and `document-editing`'s "configurable policy, not hardcoded behaviour" pattern. Resolves the internal tension. (Git mechanics → `versioning-and-git`; the *lifecycle state + the user-choice surface* are chat's.)
3. **Chat ↔ comment cross-navigation (F8) — RESOLVED (user, this session).** Connective tissue = **addressability, Slack-style.** Both **comments and chat messages have a URL** (a stable permalink) that can be **posted / referred to anywhere** — exactly like "copy link to message" in Slack. Cross-reference is by linking, not a bespoke escalation mechanism: paste a comment's URL into chat, or a message's URL into a comment/doc, and you've connected them. Implies every message and comment exposes a **stable id + permalink route**. Keeps the two primitives distinct (no shared substrate) while giving the "one alignment fabric" feel for free. Cheap, composable, designed-in early.

---
