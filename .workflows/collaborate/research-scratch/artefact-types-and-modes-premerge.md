# Research: Artefact Types and Modes

The workspace edits more than markdown. This topic covers the **artefact taxonomy** (markdown docs, code, and live/interactive HTML artefacts), the **plan/develop "modes"** concept, the **editing-surface-per-type** mapping, and **live-artefact preview orchestration**. Split from `document-editing` (2026-06-07), which owns the collaborative editing *substrate*; this topic owns *what gets edited and how the surface adapts*.

## Starting Point

What we know so far:
- **Prompted by:** the realisation (with [Thariq's "unreasonable effectiveness of HTML"](https://thariqs.github.io/html-effectiveness/) gallery as the concrete reference) that artefacts aren't only markdown. That gallery is 20 self-contained interactive HTML files Claude generates *instead of* markdown — draggable triage boards, editable prompt tuners, feature-flag toggles, slide decks, interactive reports, illustrations, and "custom editing interfaces."
- **Artefact taxonomy (at least):**
  1. **Markdown documents** — prose, planning, specs, ADRs/RFCs.
  2. **Code** — actual source files being developed.
  3. **Live / interactive HTML artefacts** — self-contained HTML+CSS+JS that render as interactive apps/visualisations (Claude-artifact style).
- **"Modes" (user framing):** *plan mode* → mostly markdown; *develop / code mode* → code (and live artefacts). The editing surface adapts to artefact type and/or the user's current mode.

---

## The key insight — the substrate is artefact-agnostic

Everything `document-editing` decided — **CRDT-over-text + project/branch worktree + real git** — **syncs text files**. Markdown, `.html`, `.css`, `.js`, `.py` are all text, so the **collaboration + versioning core is unchanged** across artefact types. Only two presentation-layer things vary by type:

1. **Editing surface** — rich-text (Tiptap/Milkdown) for markdown; **CodeMirror 6** for code & HTML/CSS/JS source (collab via `y-codemirror.next`, the same substrate, so multiplayer is "free").
2. **Preview** — none for plain code; **markdown render** for `.md`; **live execution** for a runnable HTML artefact.

"Modes" (plan = markdown / develop = code) is the **UX layer** over that mapping — same documents, same git, different surface + preview.

---

## Supporting a live HTML artefact

- **Edit:** CodeMirror 6 over the HTML/CSS/JS source, collaboratively via Yjs — identical to markdown source-mode. Multiplayer on the same substrate.
- **Preview:** render in a **sandboxed iframe** (`<iframe sandbox srcdoc=…>`, **separate origin**, CSP), **debounced re-render** on edit (same idea as the Mermaid renderer, scaled to a whole app); **per-client render** (rendering is not shared state).
- **Security is the crux — and it *is* the `content-security` topic.** A live HTML artefact is **untrusted, agent-generated code you *must execute*** to be useful. You can't sanitise it away (that breaks the app); you **isolate** it. The sandboxed-iframe-on-separate-origin + CSP pattern the `content-security` research already landed on **is** the mechanism — live HTML artefacts are its **strongest motivating case**.

---

## Genuinely new / harder

- **Live execution + resource policy** — allowing/denying external resources (CDN scripts, data fetches), and how much the running artefact may do. Graduates content-security from "nice to have" to "core."
- **"Custom editing interfaces"** (Thariq's spiciest category) — a *rendered artefact that is itself an editor*, whose interactions write back to data/files. This is **artefact ↔ workspace data binding** — the one piece that genuinely exceeds "edit text, preview it." Likely out of early scope, but named.
- **Per-artefact-type config** — type detection (by extension/content), which surface/preview/mode applies, and how "modes" are modelled (explicit toggle? inferred from artefact? per-project default?).
- **Self-contained vs external-resource artefacts** — Thariq's are single self-contained files (simplest: one file → one iframe). External-resource artefacts need a deliberate sandbox/CSP allow policy.

---

## Cross-topic ties

- **`content-security`** — sandboxed live execution of untrusted/agent-authored HTML. Now a **core** driver, not just markdown sanitisation.
- **`artefact-generation`** — these are *generated* artefacts; generating live HTML is a first-class output alongside markdown.
- **`ai-agents`** — agents producing them.
- **`document-editing`** — owns the shared substrate (CRDT/worktree/git) and the markdown/code editing surfaces this topic orchestrates between.

---

## Open questions

1. How are **modes** modelled — explicit user toggle, inferred from artefact type, or a per-project default? Can a project mix modes?
2. **Type detection** — by file extension, content sniffing, or explicit declaration?
3. How far does **live-artefact interactivity** go in v1 — render-and-view only, or interactive (the artefact runs and the user clicks around)?
4. **"Custom editing interfaces"** (artefact writes back to workspace data) — in scope at all, and if so what's the data-binding/permission model?
5. **External resources** in artefacts — allowed, and under what sandbox/CSP policy?
6. Does the **rich-text vs code surface** ever need to coexist for one artefact (e.g. markdown with embedded live HTML blocks)?
