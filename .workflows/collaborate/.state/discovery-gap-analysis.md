# Discovery Gap Analysis Cache

## Topics

_No new gap topics identified._

Analysed across completed research (document-editing, chat, versioning-and-git, ai-agents). Cross-cutting themes all map onto existing topics rather than warranting a new one:

- **Unified session/room object model** (room = session = chat = branch/worktree, lazy worktree creation, lifecycle create → join → merge/abandon → archive) — an integration theme spanning document-editing, chat, ai-agents, versioning-and-git, access-control. versioning-and-git sharpened it (archiving ≠ publishing; hot/warm/cold retention tiers); ai-agents added the agent-as-participant-in-the-room angle. Now that 4 of its constituent topics are researched, this is the **strongest candidate for an integration/discussion thread** — but it is still being defined within the constituents, and `access-control` (a key input) is unresearched. Not staged (resolves at discussion/spec integration time, not as new research).
- **Server runtime / agent-sandbox / CRDT-persistence substrate** — an emerging integration theme spanning document-editing (Hocuspocus sync backend), versioning-and-git (server-managed worktrees, CRDT→Postgres/object-storage), and now ai-agents (Agent SDK in an E2B/Firecracker sandbox, runtime/lifecycle/cost). Recurs across artifacts, focus of none — worth watching — but premature as a standalone topic while it reads as a spec/infrastructure detail rather than its own research question. Not staged.
- **Agent governance / prompt-injection** (from ai-agents N9–N11) — untrusted conversation → tool/shell-capable agent. Could constrain the architecture, but folds into **access-control** (agent permission tiers) + **content-security** (sanitising agent-authored content), both on the map. Not a new topic.
- **Presence / awareness** — covered: reuses Yjs Awareness (document-editing, chat).
- **Notifications / inbox / read-state** — a chat build sub-feature, not a top-level topic.
- **Conversation corpus intelligence** — staged separately by research-analysis as `conversation-intelligence`.
- Remaining emergent/integration items map onto existing topics or are discussion/spec concerns rather than new research topics.
