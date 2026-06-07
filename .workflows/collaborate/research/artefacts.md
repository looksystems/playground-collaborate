# Research: Artefacts

The artefact layer of the `collaborate` workspace — **what gets produced and edited, in how many forms, and how its content is rendered safely.** Merges three topics that fragmented out of `document-editing` and were really one cluster:

- **Generation** — how artefacts are *produced* (AI authoring from discussions/comments, templates, scaffolding).
- **Types & modes** — the artefact *taxonomy* (markdown / code / live-interactive HTML), plan/develop modes, editing-surface-per-type, preview orchestration.
- **Content security** — *safely rendering* collaboratively- and agent-authored content (HTML/SVG/Mermaid/markdown) in other users' browsers and committing it to git.

> **Merge note (2026-06-07):** consolidated from `artefact-types-and-modes` (in-progress research, folded below), `content-security` (in-progress research + rich background pass in `research-scratch/content-security.md`, folded below), and `artefact-generation` (was fresh — its scope is carried as the un-researched **Part C** to cover). The collaboration/versioning substrate is owned by `document-editing` + `versioning-and-git`; this topic owns the artefacts that ride on it. Status: **in research** (types-and-modes + content-security partly explored; generation not yet).

## Starting Point

What we know so far:
- The workspace edits **more than markdown** — also code and **live/interactive HTML** artefacts (Claude-artifact style; ref [Thariq's "unreasonable effectiveness of HTML"](https://thariqs.github.io/html-effectiveness/)).
- Rendered artefacts (Mermaid SVG, live HTML) **execute client-side in other participants' browsers** → a real trust boundary; agent-authored content is **untrusted input committed to git**.
- Multiplayer + agents from day one; artefacts are real files in git (sanitise on *render*, not *store*); start-simple-grow-out.

---

## Part A — Artefact types & modes (folded from `artefact-types-and-modes`)

### The key insight — the substrate is artefact-agnostic

Everything `document-editing` decided — **CRDT-over-text + project/branch worktree + real git** — **syncs text files**. Markdown, `.html`, `.css`, `.js`, `.py` are all text, so the **collaboration + versioning core is unchanged** across artefact types. Only two presentation-layer things vary by type:

1. **Editing surface** — rich-text (Tiptap/Milkdown) for markdown; **CodeMirror 6** for code & HTML/CSS/JS source (collab via `y-codemirror.next`, same substrate → multiplayer is "free").
2. **Preview** — none for plain code; **markdown render** for `.md`; **live execution** for a runnable HTML artefact.

"**Modes**" (plan = markdown / develop = code) is the **UX layer** over that mapping — same documents, same git, different surface + preview.

### Modes — resolved: three modes, inferred-from-type with override (user, 2026-06-07)

The user's working model is **three concrete modes**, not an open-ended per-type matrix:

1. **Markdown** — Tiptap (rich-text prose surface).
2. **Code editing** — CodeMirror (source surface for code & HTML/CSS/JS).
3. **HTML artefact** — a **custom surface** for live HTML: rendered preview **with commenting on the rendered output**, "like Claude design / Claude artifacts." This is the *only* bespoke surface of the three — modes 1 & 2 are off-the-shelf (Tiptap, CodeMirror); mode 3 is where the real build cost sits.

**Selection rule:** mode is **inferred from artefact type by default, with user override.** So the data model is `type → {default mode, allowed modes}` and a per-view override, *not* a heavyweight persistent "mode" object on the artefact. This confirms the earlier instinct (inferred-from-type) and adds the override affordance.

**Why mode 3 ≠ "CodeMirror + preview" (the sharpest new wrinkle):** the file previously framed preview as *per-client, rendering-not-shared-state*. But "commenting on the rendered artefact, like Claude design" puts **shared state on the preview** — comments anchored to the *rendered* output, visible to all participants. That re-opens the comment-anchoring question from `document-editing` (which solved anchoring against *text*): anchoring against a **regenerated DOM** (the preview re-renders on every edit) is materially harder than anchoring against source text. Whether mode-3 comments anchor to **source** (a range in the HTML/CSS/JS — stable, reuses text anchoring) or to the **rendered DOM / visual region** (the Claude-design experience — richer but fragile across re-renders) is the live sub-question. *(→ probing next.)*

**Override semantics (open):** is override freeform (any mode for any artefact) or constrained to a per-type allowed set? Natural reading: HTML has *two* valid surfaces (mode 2 source-edit vs mode 3 rendered-artefact); markdown plausibly has two (mode 1 rich-text vs mode 2 raw-source). So override is likely "pick from the allowed set for this type," not arbitrary.

### Mode-3 comment anchoring — resolved: DOM-element ↔ version pair, mapped to source (user, 2026-06-07)

The user chose the *richer* path, not the cheap one: comments **pin to a DOM element, paired with the artefact version** they were made against, and that element maps back to source. Anchor = **`(rendered DOM element, version)` → source range**. This is the Claude-design feel (pin to the live rendered element) made viable by **freezing the render to a version**.

**Why version-pairing dissolves the fragility I raised:** my worry was the *re-rendered DOM has no stable identity*. Pairing to a version sidesteps it — within a frozen version the DOM is **deterministic and reproducible from source**, so "this element in version N" is a stable address even as the artefact evolves. The comment doesn't chase the element across structural change; it carries its version context (the git-code-review model: a comment is *on a commit*, shown against the version it was made on, optionally forward-resolved). The element→source mapping means it can also be displayed against source and best-effort forward-ported.

**Two requirements this creates:**
1. **Reproducible render.** To resolve a `(DOM element, version)` anchor you must re-render that version's source and get the *same* DOM. Clean for **self-contained** artefacts (deterministic). **Fragile for external-resource artefacts** (CDN script / `fetch` whose content changed → the element may not reappear). → directly couples to **Q5 (external resources)**: version-pinned DOM anchoring is a *reason to prefer self-contained artefacts*, or to snapshot external resources into the version.
2. **Cross-sandbox anchoring.** Part B renders untrusted HTML in a **sandboxed `srcdoc` iframe** (separate origin). The comment layer lives in the parent; the DOM element lives *inside* the iframe. Anchoring/clicking the rendered element therefore needs a **`postMessage` bridge** across the sandbox boundary (parent ↔ iframe) to (a) capture which element was clicked and (b) re-highlight it on a later version render. The bridge must not become an injection back-channel (Part B). → **mode-3 commenting is the concrete reason the sandbox boundary needs a controlled bidirectional channel**, not a one-way render.

**Divergence from prose comments (flag for discussion):** `document-editing` comments **live-follow** the text (fuzzy anchors re-resolve against the shifting CRDT). Mode-3 comments are **version-pinned** (snapshot semantics) instead. Two different comment models in one product — intended (artefacts are versioned renders; prose is live text), but worth stating explicitly so the comment subsystem isn't assumed uniform.

**Open:** what counts as a "version" for pinning — a **committed/saved version** (reproducible, the natural unit; pairs with `versioning-and-git`'s configurable explicit-save + debounced-idle commit boundary) vs a transient render snapshot (you can't pin to every continuous re-render). Strong lean: **pin to saved/committed versions**, the only reproducible unit. *(→ probing next.)*

### Supporting a live HTML artefact

- **Edit:** CodeMirror 6 over HTML/CSS/JS source, collaboratively via Yjs — identical to markdown source-mode.
- **Preview:** render in a **sandboxed iframe** (`<iframe sandbox srcdoc=…>`, separate origin, CSP), **debounced re-render** on edit, **per-client** (rendering is not shared state).
- **Security is the crux — and it's Part B.** A live HTML artefact is **untrusted, agent-generated code you must execute** to be useful. You can't sanitise it away (that breaks the app); you **isolate** it. Live HTML is content-security's strongest motivating case.

### Genuinely new / harder

- **Live execution + resource policy** — allow/deny external resources (CDN scripts, fetches); how much the running artefact may do.
- **"Custom editing interfaces"** (Thariq's spiciest category) — a rendered artefact that *is itself an editor*, writing back to workspace data → **artefact ↔ workspace data binding**. Exceeds "edit text, preview it"; likely out of early scope.
- **Per-artefact-type config** — type detection (extension/content), which surface/preview/mode applies, how modes are modelled.
- **Self-contained vs external-resource artefacts** — single self-contained file is simplest (one file → one iframe); external resources need a deliberate sandbox/CSP allow policy.

---

## Part B — Content security (folded from `content-security`)

> Rich background pass: `research-scratch/content-security.md` (~23KB, sources + options) — primary input for this part.

Safe handling of content authored by multiple humans and by AI agents, rendered in other participants' browsers and committed to real git.

**Threat surface:**
- Rendered **HTML** artefacts (arbitrary markup/script in another user's session).
- **SVG** output from Mermaid (SVG can carry `<script>`, event handlers, `foreignObject`).
- **Mermaid** source itself (documented XSS history; `securityLevel` config matters).
- **Markdown** rendering (raw-HTML passthrough, `javascript:` links, image/onerror).
- **Agent-authored** content as a first-class untrusted source.
- **Secondary agents / proxies** — semi-trusted authors (ties to the `document-editing` session model + `ai-agents`).

**Options space to evaluate** (best-practices, partly in the scratch): sanitisation libraries (DOMPurify), Content-Security-Policy, sandboxed/`srcdoc` iframes, SVG sanitisation, Trusted Types, markdown-render hardening, Mermaid `securityLevel`, server- vs client-side sanitisation — and **where the boundary sits relative to the CRDT and the git commit** (sanitise-on-render vs on-store; carried decision leans **on render**, so stored source isn't corrupted).

---

## Part C — Artefact generation (NOT yet researched — to cover)

Carried from the (fresh) `artefact-generation` topic; scope only, no findings yet.

Production of artefacts: **AI-driven generation/authoring from discussions, comments, and prompts; templates and scaffolding; and the pipeline by which generated output becomes an editable, committable artefact.** Distinct from `document-editing` (the editing/CRDT/git substrate that operates on artefacts once they exist) and `ai-agents` (the agent *runtime*). This is the production *act* — how a discussion thread or a prompt becomes a first-class artefact (markdown doc, diagram, or live HTML) that then enters the edit/version substrate. **Open: templates/scaffolding model, generation triggers (@mention, command, inferred), and the generated-output → editable-artefact handoff.**

---

## Cross-topic ties

- **`document-editing`** — owns the shared substrate (CRDT/worktree/git) + the markdown/code editing surfaces this topic orchestrates between.
- **`ai-agents`** — agents *produce* artefacts (Part C) and their output is untrusted input (Part B); the orchestrator's "build a prototype" is a generated live-HTML artefact.
- **`versioning-and-git`** — generated/edited artefacts are what gets committed; sanitise-on-render keeps stored source clean.
- **`access-control`** — author trust tiers (human / agent / proxy) feed the content-security boundary.

---

## Open questions (consolidated)

**Types & modes:**
1. ~~How are **modes** modelled — explicit toggle, inferred from type, or per-project default? Can a project mix modes?~~ **Resolved (2026-06-07):** three modes (markdown/Tiptap, code/CodeMirror, html-artefact/custom-with-commenting); **inferred from type, user-overridable**; `type → {default, allowed modes}`, no heavyweight mode object. Residual sub-questions: ~~(a) mode-3 comment anchoring — source vs rendered-DOM~~ **resolved → `(DOM element, version)` pair mapped to source** (creates reproducible-render + cross-sandbox-bridge requirements; see Part A); (b) override freeform vs per-type allowed set; (c) what counts as a pinnable "version" — lean: committed/saved versions.
2. **Type detection** — extension, content sniffing, or explicit declaration?
3. How far does **live-artefact interactivity** go in v1 — view-only render, or fully interactive?
4. **"Custom editing interfaces"** (artefact writes back to workspace data) — in scope? data-binding/permission model?
5. **External resources** in artefacts — allowed, under what sandbox/CSP policy?
6. Can **rich-text and code surfaces coexist** for one artefact (markdown with embedded live-HTML blocks)?

**Content security:**
7. Sanitise-on-render vs on-store — confirm the boundary relative to CRDT and git commit.
8. The concrete stack — DOMPurify + CSP + sandboxed-srcdoc-iframe + Trusted Types + Mermaid `securityLevel` — and which layers are v1.
9. How does the trust tier of the author (human / agent / proxy) change the rendering/sanitisation policy?

**Generation (un-researched):**
10. Generation triggers and the templates/scaffolding model.
11. The generated-output → editable-committable-artefact handoff pipeline.
