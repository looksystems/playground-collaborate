# Discovery Gap Analysis Cache

## Topics

_No new gap topics identified._

Analysed across completed research (document-editing, chat, versioning-and-git). Cross-cutting themes all map onto existing topics rather than warranting a new one:

- **Unified session/room object model** (room = session = chat = branch/worktree, lazy worktree creation, lifecycle create → join → merge/abandon → archive) — an integration theme spanning document-editing, chat, ai-agents, versioning-and-git, access-control. versioning-and-git sharpened it further (archiving ≠ publishing as distinct operations; hot/warm/cold retention tiers keyed off room lifecycle). Still being defined within the constituent topics; remaining integration will surface when they are worked. Not staged (premature; key inputs — ai-agents, access-control — unresearched).
- **Server runtime / CRDT-persistence substrate** — an emerging integration theme spanning document-editing (Hocuspocus sync backend, self-host vs managed) and versioning-and-git (server-managed worktrees running real git; CRDT serialization to Postgres/object storage; rate-limit handling; disk+git-process cost model). Recurs across artifacts, focus of none — worth watching — but premature as a standalone topic while it reads as a spec/infrastructure detail of the editing/versioning substrate rather than its own research question. Not staged.
- **Presence / awareness** — covered: reuses Yjs Awareness (document-editing, chat).
- **Notifications / inbox / read-state** — a chat build sub-feature, not a top-level topic.
- **Conversation corpus intelligence** — staged separately by research-analysis as `conversation-intelligence`.
- Remaining emergent/integration items map onto existing topics (client-surfaces, versioning-and-git, ai-agents, content-security, access-control) or are research leads rather than topics.
