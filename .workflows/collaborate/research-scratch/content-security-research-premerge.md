# Research: Content Security

Sanitising and safely rendering content that is authored collaboratively (by multiple humans) and by AI agents, then displayed in other participants' browsers and committed to real git. A **subtopic of `artefact-generation`** (the production of artefacts), surfaced during `document-editing` research (final-review finding F2).

## Starting Point

What we know so far:
- **Why split off:** during `document-editing` research it became clear that rendered artefacts create a real trust boundary. **Mermaid and HTML artefacts render client-side** — so one participant's (or an agent's) content executes as **SVG/HTML in everyone else's browser** (XSS / SVG-script / HTML-injection surface). And **agent-authored content is untrusted input** that gets committed straight to real git.
- **Threat surface to cover:**
  - Rendered **HTML** artefacts (arbitrary markup/script in another user's session).
  - **SVG** output from Mermaid (SVG can carry `<script>`, event handlers, `foreignObject`) and any other SVG.
  - **Mermaid** source itself (Mermaid has a documented XSS history; `securityLevel` config matters).
  - **Markdown** rendering (raw-HTML passthrough, `javascript:` links, image/onerror vectors).
  - **Agent-authored** content as a first-class untrusted source — not just human input.
  - **Secondary agents / proxies** from other people in a session, where the content author isn't fully trusted (ties to the session model in `document-editing` and to `ai-agents`).
- **Question to answer (user):** what are the **current best practices and options** for this — sanitisation libraries, Content-Security-Policy, sandboxed/`srcdoc` iframes, SVG sanitisation, Trusted Types, markdown-render hardening, Mermaid `securityLevel`, server-side vs client-side sanitisation, and where the boundary should sit relative to the CRDT and the git commit.
- **Constraints carried from the epic:** multiplayer + agents from day one; artefacts are real files committed to git (so sanitisation must not corrupt the stored source — likely sanitise on *render*, not on *store*); start-simple-grow-out.

---
