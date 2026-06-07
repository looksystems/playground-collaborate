# Research: Chat

Research into the multi-user, Slack-style chat layer over the collaborate workspace — the conversation surface tying discussion to artefacts, comments, and agent activity, and the entry point for @-mentioning AI agents. Focus: what chat options/technologies fit the established stack direction.

## Starting Point

What we know so far:
- **Prompted by:** After concluding `document-editing` research, the user wants to research the chat layer — the multi-user, Slack-style conversation layer over the workspace and the entry point for @-mentioning AI agents. The driving question: what chat options/technologies are out there that would work well with the established stack direction?
- **Already established (from `document-editing` research):** a strong architectural direction — a self-hosted, CRDT/Yjs-based (or possibly prosemirror-collab) editing substrate over **server-managed git worktrees**, real git (branches-never-main, idiomatic PRs/merges), per-project app-owned RBAC, humans + agents co-editing, and a **build-not-buy** posture.
- **Starting point:** Technical feasibility and general direction — explore self-hostable/open-source chat backends and realtime infrastructure, build-vs-buy options, how chat ties to artefacts + comments + agents (the @-mention entry point), and how a chat layer composes with the existing realtime/presence layer (Yjs/Hocuspocus or equivalent), per-project RBAC, and the git-backed worktree model.
- **Constraints:** Should fit the established stack — self-hosted, open-source-leaning, build-not-buy posture, composes with Yjs/Hocuspocus realtime + presence, per-project RBAC, git-backed worktrees.

---
