# Discovery Session 001

Date: 2026-06-06
Work unit: collaborate

## Description (as of session)

A multi-user platform for AI-assisted creation, collaborative editing, and
Git-backed version control of product-development artefacts, with real-time
docs, chat, AI agents, and knowledge bases across multiple surfaces.

## Seed

(none)

## Imports

(none)

## Map State at Start

(empty — first session)

## Exploration

The user opened (via the `s`/start path, no pre-seed) describing an ambitious
multi-user product for AI-assisted product development. The core idea: teams
create development artefacts — markdown/HTML PRDs, tech specs, architecture
diagrams, Mermaid, and other static files — that are stored and version-
controlled in Git via GitHub and GitLab. These documents should be editable
like shared documents on the Google Docs model: real-time co-editing, comments,
and versioning.

Several distinct concerns surfaced from the single description, which settled
the macro shape as an **epic** (confirmed by the user). The concerns that
co-emerged as topic seeds:

- **Collaborative document editing** — Google-Docs-style real-time editing of
  the artefacts (markdown/HTML/Mermaid), with comments and version history.
- **Git-backed version control** — artefacts persisted and versioned in
  GitHub/GitLab, with diff/version management and branching/merging.
- **Multi-user chat** — a Slack-style conversation layer over the workspace.
- **AI agent integration** — an AI agent that modifies documents based on
  discussions/comments, invoked by @-mentioning the agent or via a separate AI
  chat stream. Agent work should be *visible* (Claude Code as the reference for
  how agent activity is surfaced). A cloud agent (a "standard coding agent",
  e.g. running in a sandbox or Lambda) is one model; another is an agent
  running on a *user's own computer*, sharing their terminal and connected to
  the session (e.g. via Claude Code channels) — the user flagged this as
  potentially a central model for how the whole system works.
- **Projects & knowledge bases** — managing both projects and knowledge bases,
  with an AI agent researching and/or co-curating them (Obsidian / Karpathy-
  wiki as references).
- **Joint editing, diffs & branching/merging** — files jointly edited with
  diffs/versions managed, including branch and merge workflows.

Surfaces named: a web application primarily; possibly a VS Code plugin/
extension; potentially a mobile app; and possibly channels such as Slack and
WhatsApp.

The user wants per-reference research kicked off on a set of inspiration
projects. These were captured as **research inputs** for the downstream
research phase (research runs per topic after the map is shaped — not during
discovery). Provisional mapping of references to likely topics:

- Yjs (https://github.com/yjs/yjs), Tiptap collaboration
  (https://tiptap.dev/product/collaboration) and Hocuspocus
  (https://tiptap.dev/docs/hocuspocus/getting-started/overview) → collaborative
  document editing (CRDT/real-time).
- Karpathy wiki gist
  (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) and Maggie
  Appleton "zero-alignment" (https://maggieappleton.com/zero-alignment) →
  knowledge bases / co-curation.
- Graft (https://github.com/tkjaer/graft) → version control / branching-merging
  model (to confirm in research).
- Stoa (https://withstoa.com/) → broader collaborative product model (to
  confirm in research).

## Edits

(none)

## Topics Identified

### document-editing

- Routing: research
- Why: specific CRDT/collab tech (Yjs, Tiptap, Hocuspocus) the user wants investigated; real-time-editing feasibility is an open question.

### versioning-and-git

- Routing: research
- Why: branching/merging and reconciling live collaborative edits with discrete git commits is an open integration problem; Graft to investigate.

### ai-agents

- Routing: research
- Why: cloud sandbox/Lambda hosting, user-terminal sharing, and Claude-Code-style visibility carry open feasibility questions.

### knowledge-bases

- Routing: research
- Why: the AI research/co-curation model needs investigation against the Obsidian and Karpathy-wiki references.

### chat

- Routing: discussion
- Why: Slack-style chat is a familiar pattern — the work is design decisions, not unknowns.

### client-surfaces

- Routing: discussion
- Why: multi-surface delivery (web, VS Code, mobile, channels) uses familiar patterns; choices to decide rather than research.

## Conclusion

6 topic(s) added. Map now has 6 topics.
