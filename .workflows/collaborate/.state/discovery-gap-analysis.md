# Discovery Gap Analysis Cache

## Topics

_No new gap topics identified._

Re-run after `artefacts` research completed (2026-06-08), across all five completed research files (document-editing, chat, versioning-and-git, ai-agents, artefacts). Cross-cutting themes still map onto existing map topics rather than warranting a new one:

- **Unified session/room object model** (room = session = chat = branch/worktree) — artefacts reinforces it (artefact = a CRDT doc in the room; per-artefact iteration line; publish/version flow). Integration theme spanning document-editing, chat, ai-agents, versioning-and-git, artefacts; resolves at discussion/spec integration, not new research.
- **Server runtime / agent-sandbox / render substrate** — artefacts adds the generation-verify pipeline + isolated headless-render worker + blob/CDN serving. Still an infrastructure/spec detail across document-editing, ai-agents, artefacts — not its own research topic.
- **Agent governance / content-trust** — artefacts adds author-trust-tier render policy + design-system/allowlist RBAC; folds into **access-control** (already on map) + content-security (within artefacts). Not new.
- **Comment-subsystem reconciliation** (NEW integration theme from artefacts) — three anchoring families now exist (prose live-follow; review-on-commit git-line+sha; artefact `(version, DOM)` snapshot). A **discussion/spec integration question** across document-editing + artefacts, not a new research topic.
- **Inferred artefact-generation trigger** — explicitly assigned to **conversation-intelligence** (already on map).
- **Design system / library of artefacts**, **guest-agent MCP-publish**, **C1-specialist v1-timing** — sub-features/cross-topic-sequencing within artefacts + ai-agents; not standalone topics.

Map remains comprehensive (9 topics); 5 of the constituent topics for the "unified session/room" integration thread are now researched — it is the strongest candidate for an integration/discussion thread but resolves at discussion/spec, not as new research. Not staged.
