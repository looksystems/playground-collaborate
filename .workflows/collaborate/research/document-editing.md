# Research: Document Editing

Real-time collaborative editing of product-development artefacts (markdown, HTML, Mermaid) with inline comments and live version history. This is the foundational substrate the rest of the `collaborate` epic builds on. Research explores the CRDT/OT technical landscape and the high-risk seam where live collaborative edits become committed git history.

## Starting Point

What we know so far:
- **Prompted by:** Epic "collaborate" needs Google-Docs-style real-time co-editing of markdown/HTML/Mermaid artefacts with inline comments and live versioning — the foundational substrate other topics build on.
- **Starting point:** technical feasibility and architecture — the CRDT/OT substrate choice, and the seam where live edits become git commits.
- **Constraints:** multiplayer from day one; tightly coupled to the `versioning-and-git` topic at the live-edit→commit seam; artefacts are markdown/HTML/Mermaid static files.
- **Prior input:** a background research pass produced detailed findings at `.workflows/collaborate/research-scratch/document-editing.md` — to be folded in as primary input. Key threads: CRDT vs OT tradeoffs; the Yjs + Tiptap/ProseMirror + Hocuspocus stack (all MIT); alternatives (Automerge, Loro, Liveblocks, y-sweet); inline comments via Yjs `RelativePosition`; live history via Yjs snapshots; build-vs-buy (Tiptap sells Comments/history/scaling as paid features); the central high-risk CRDT↔git seam.

---
