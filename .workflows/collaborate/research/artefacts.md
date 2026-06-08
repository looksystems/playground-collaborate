# Research: Artefacts

The artefact layer of the `collaborate` workspace — **what gets produced and edited, in how many forms, and how its content is rendered safely.** Merges three topics that fragmented out of `document-editing` and were really one cluster:

- **Generation** — how artefacts are *produced* (AI authoring from discussions/comments, templates, scaffolding).
- **Types & modes** — the artefact *taxonomy* (markdown / code / live-interactive HTML), plan/develop modes, editing-surface-per-type, preview orchestration.
- **Content security** — *safely rendering* collaboratively- and agent-authored content (HTML/SVG/Mermaid/markdown) in other users' browsers and committing it to git.

> **Merge note (2026-06-07):** consolidated from `artefact-types-and-modes` (in-progress research, folded below), `content-security` (in-progress research + rich background pass in `research-scratch/content-security.md`, folded below), and `artefact-generation` (was fresh — its scope is carried as the un-researched **Part C** to cover). The collaboration/versioning substrate is owned by `document-editing` + `versioning-and-git`; this topic owns the artefacts that ride on it. Status: **research complete (2026-06-08)** — all three parts worked: A (types/modes, mode-3 commenting, anchoring, concurrency, the cross-sandbox bridge, tiered v1 with Tier-B ambition), B (content-security option (b), staged floor→grow-out, srcdoc-v1 mount), C (specialist agent, invocation, iteration mechanic + verification stack, creation/versioning/publishing). Deliberate deferrals + discussion/spec-phase carries listed under Open questions.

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

**Open:** what counts as a "version" for pinning — a **committed/saved version** (reproducible, the natural unit; pairs with `versioning-and-git`'s configurable explicit-save + debounced-idle commit boundary) vs a transient render snapshot (you can't pin to every continuous re-render). Strong lean: **pin to saved/committed versions**, the only reproducible unit.

### Mode-3 commenting splits into TWO mechanisms by purpose (user, 2026-06-07)

The user reframed: mode-3 "commenting" is **not one feature** — it's two, distinguished by *who consumes the comment*. This dissolves the re-render fragility concern by scoping it to the use case where ephemerality is *correct*.

**Mechanism 1 — DOM-pinned agent direction (ephemeral, per-version).**
- Pin a **rendered DOM element** → becomes an **instruction/context for the agent** that generates the artefact. HTML artefacts are agent-generated, so a pin is "agent: *this* element, do X."
- Explicitly an **alternative to @-mentioning the agent in the chat transcript** — a *spatial* invocation surface for the agent instead of a textual one. (Ties to `ai-agents` H5 invocation model: `@mention` vs chat stream → now also "spatial pin on the rendered element.")
- **"New version requires fresh comments"** — the agent acts on the pin → regenerates the artefact → new version → the old DOM pins are stale and are **not** forward-ported. This is *correct*, not a limitation: these comments are single-use direction the agent consumes. **The (DOM element, version) anchor's fragility is a non-issue here** — they're *meant* to live for exactly one version.

**Mechanism 2 — chat-based collaborative pins (saved, flow to others).**
- Users place pins **similar to Tiptap comments**, which **flow to other users** and are **saved/persisted**.
- This is the human↔human collaboration layer — durable discussion attached to the artefact. *"Similar to Tiptap comments"* refers to the **flow/persistence/collaborative behaviour** (shared, saved, threads, flow to others), **not** to the artefact being an editable rich-text doc (see crucial clarification below).

### Crucial: HTML artefacts are NOT hand-edited — change = agent iteration (user, 2026-06-07)

**Correction to any implication above that mode-3 reuses an "editable Tiptap doc."** An HTML artefact is **not "editable" in the Tiptap sense** — you do not hand-edit it as a rich document. Its **only change mechanism is the agent iterating to a new version**; the comments (both mechanisms) are the **input that drives that iteration**.

- The artefact's lifecycle *is* the generation loop: **generate → comment (pin / chat) → agent regenerates → new version.** "Editing an HTML artefact" = directing a regeneration, not typing into it.
- Direct hand-editing of the underlying HTML/CSS/JS source is what **mode 2 (CodeMirror)** is for — the human-as-coder escape hatch. **Mode 3** is the comment-driven, agent-mediated surface. So modes 2 and 3 are *two relationships to the same artefact*: hand-edit the source (2) vs direct the agent against the render (3). *(Relationship to confirm: is mode 2 always available as the manual escape hatch for an HTML artefact?)*
- This makes mode-3 **fundamentally a Part-C (generation) surface**, not a Part-A editing surface. The "edit" of an HTML artefact is a regeneration; the comment mechanisms are the agent's invocation/feedback channel. The whole of mode 3 leans on the artefact-generation loop being real.

**Consequence for the comment model:** the divergence from prose comments is even sharper than first stated. Prose/markdown (modes 1) = **live human co-editing**, comments live-follow text. HTML artefact (mode 3) = **no human co-editing at all**, comments are agent-iteration feedback against versioned renders. The two comment systems aren't just "two anchoring strategies" — they serve **two entirely different authoring models** (human-typed text vs agent-generated artefact).

### Both mode-3 mechanisms are version-tied — one anchoring substrate, two lifecycles (user, 2026-06-07; resolves review F2)

Review **F2** challenged the determinism of `(DOM element, version)` anchoring: a self-contained artefact whose JS builds the DOM at runtime (`Date.now`, `Math.random`, generated ids, async) is *not* deterministic, so a **collaborative** pin (Mechanism 2) that must show consistently for other users / across time could point at the wrong element. The agent-direction pins (Mechanism 1) escape this (consumed live, never re-resolved) — but Mechanism 2 looked exposed.

**Resolution (user):** **Mechanism 2 pins are version-tied too** — for exactly the same reason. They do **not** live-follow across versions. The model:
- A comment is anchored to **`(version, DOM element)`** — same substrate as Mechanism 1. The two mechanisms now **share one anchoring model; they differ only in lifecycle** (M1 ephemeral, consumed by the agent, fresh each version; M2 saved, persists on its version, visible to others).
- **UX:** comments are listed in a **sidebar**; clicking a comment **loads that version's render and highlights the pinned DOM element**. The sidebar has a **version filter, defaulting to latest** — so by default you see comments on the current version; older-version comments are reachable via the filter.
- This accepts the constraint F2 surfaced rather than fighting it: comments are *of a version*, not a living overlay that chases the artefact forward.

**Why this is the clean shape:** it collapses the earlier "two divergent comment models" worry within mode-3 into **one anchoring mechanism**. Across the epic there are still distinct anchoring families (prose live-follow; review-on-commit git-line+sha; mode-3 `(version, DOM)`) — review **F3** flags reconciling them into one coherent subsystem — but *inside* artefacts it's now a single substrate.

**Residual (the part F2 leaves genuinely open): how does the highlight survive a non-deterministic re-render of the same version?** Even re-rendering the *same* source, JS-generated DOM may differ, so the stored element handle might not match on the viewer's machine. Three options, increasing robustness/cost:
1. **Re-render + best-effort match** (selector/path) — cheap; degrades to "comment shown at version level, element not found" when the DOM diverges.
2. **Require/encourage stable authored `id`s** on commentable elements — agent-generated artefacts could be prompted to emit them; makes anchors robust but constrains the artefact.
3. **Snapshot the rendered DOM at comment time**, stored with the version — clicking shows *exactly what the commenter saw* (no re-execution), fully sidestepping non-determinism. Heaviest (stores a render snapshot per commented version) but the only option immune to runtime DOM variance. *(→ probing.)*

User accepted **version-commenting as the balanced solution**.

### The real multiplayer hazard: a comment/iteration race on the generation loop (user, 2026-06-07)

The sharpest concurrency problem in mode-3 isn't a CRDT merge — it's a **producer/consumer race on the agent iteration loop**. Scenario: user A is composing a comment against version N (the render on their screen) while user B has *already instructed the agent*, which is mid-iteration producing N+1. A's comment may strand on a version that's about to be superseded, or land in an agent session whose state has moved on.

> **⚠️ Refined in C4 (2026-06-08):** single-writer **stands** (user reaffirmed), but the precise model is: the **agent is the sole writer**, the **unit of change is the *generation* (= a version)**, not CRDT character-edits — an HTML artefact is a versioned agent-authored generation unit, *not* a per-character `Y.Doc`. In-place-vs-rewrite is the agent's internal technique; either way the committed unit is a version. The one carried wrinkle is the **mode-2 human-source-edit** escape hatch (a human edit = its own version, or mode-2-edit-of-HTML-artefact deferred). See C4.

**Key reframe this exposes — HTML artefacts have a *single writer* (the agent), so there is no human↔human write race on the artefact itself.** Because mode-3 artefacts are not hand-edited (change = agent iteration), the artefact has exactly one mutator: the agent. That **removes the CRDT-conflict problem for HTML artefacts entirely** (unlike prose, where humans co-edit). The coordination problem **moves off the document and onto two other surfaces**:
1. the **input queue** — multiple humans feeding one agent, and
2. **version advancement** — the "current version" is a moving target while the agent runs.

This is a much more tractable shape (producer/consumer + a job in flight) than live CRDT co-editing.

**User's proposed mitigations (complementary, not either/or):**
- **Track the agent session and feed new comments in.** Late-arriving agent-direction comments are routed into the *running* agent session as additional input rather than stranded on a frozen version. The **agent session becomes the serialization point** — all direction flows through it. Substrate already exists in `ai-agents` H5: *steering/interrupt supported on both runtimes*; SDK session resume/fork; Channels permission relay. "Feed in" = steering the running agent.
- **Lock future comments after a specific point.** Once iteration from version N passes a cutoff, **freeze agent-direction commenting on N** ("version in flight"); new comments target N+1 once it lands. Prevents comments accreting on a superseded version.

**The two compose into one model:** when the agent is iterating, a new agent-direction comment either (a) **makes the current turn** (fed in / steers, if before the cutoff) or (b) **queues for the next version** (if after it). The "specific point" is the **point of no return** for joining the in-flight iteration.

**Scope note — only Mechanism 1 races.** Mechanism 2 (collaborative, saved annotations) does **not** race: a comment on version N is always a valid historical annotation of N regardless of what the agent does next. The race is specific to **Mechanism 1 (agent-direction)**, because that input drives a single iterating process.

**Visibility requirement (ties `ai-agents` H5 + `chat` presence):** users must *see* the agent is iterating (N→N+1) so the comment UI can signal "your comment will join the current run" vs "version locked — targets next version." Agent-as-presence-participant + visible-agent-work, already a carried requirement, is what makes this legible.

> **This is really a Part-C (generation-loop) finding surfaced via Part A.** The comment→agent→new-version loop *is* the generation loop; its multiplayer concurrency model belongs to Part C. Carried there.

**Resolved (user, 2026-06-07): queue-by-default + explicit "add to current run", per artefact.**
- **Queue-by-default:** the moment an iteration is in flight, the current version is frozen for agent-direction; new comments **target the next version** by default. Keeps the mental model clean — a version is a *closed unit you comment on* — and sidesteps the conflicting-simultaneous-steer problem.
- **Explicit "add to current run" affordance:** a user can *consciously* fold a comment into the live iteration while it's still open. Joining a run is a deliberate act, not the default — so you don't get accidental multi-party steering of one turn. ("Add to current run" = the deliberate steer; substrate = `ai-agents` H5 steering/interrupt.)
- **Per-artefact granularity:** each artefact has **its own iteration line and in-flight lock**, not a single room-wide orchestrator serializing everything. Several artefacts in a room can iterate **in parallel**, each independently queued/locked.

**Consistency with the single-writer principle:** per-artefact means **one writer per artefact** (the agent iterating it) — the single-writer property holds at *artefact* granularity, and different artefacts iterate independently. This is consistent with `document-editing` F12 ("one primary edit-capable agent per session") read at artefact scope: F12 prevents agent-vs-agent collisions on the *same* artefact; parallel work on *different* artefacts is fine.

**Bearing on `ai-agents` N6 (open: one central orchestrator vs per-agent escalation):** this leans toward **iteration being per-artefact**, not funnelled through one room brain — a data point for that still-open topic. (A single agent *runtime* could still service multiple artefacts; what's per-artefact is the *version line + lock*, not necessarily the process.)

### Type detection — resolved: declared-on-generation, extension-on-import (user, 2026-06-07; review F9 / Q2)

- **Agent-generated artefacts: the type/mode is declared at creation** — the generator knows what it made, so no detection needed (ties to Part C: generation declares type as part of the produce step).
- **Imported / human-authored files: just the extension** (`.ext`) → mode. The user explicitly kept it simple — **no content-sniffing layer** for v1.
- The **Q1 override** remains the backstop for the ambiguous case (an `.html` that should open as code (mode 2) vs as a live artefact (mode 3)). So detection is: *declared if we generated it, extension if we imported it, override if the user disagrees.*
- Not a uniform single path — provenance-split. Cheap and deterministic for the common case (we generate most live artefacts), extension-simple for imports.

### The cross-sandbox comment bridge (review F1) — RESOLVED via deep-dive-002 (2026-06-07)

Deep-dive `deep-dive-002-sandbox-comment-bridge.md` (10 findings, well-sourced) investigated the secure parent↔untrusted-iframe bridge, what Claude artifacts actually do, and prior art. Folded results:

**Headline — sandbox model from Claude; anchoring/commenting from Claude *Design* (deep-dive F5 corrected by user + web check, 2026-06-07).**
- Claude *Artifacts* render on a **separate origin (`www.claudeusercontent.com`)**, code injected via `postMessage`, sanitised with DOMPurify, strict CSP — the separate-origin model, *not* `srcdoc` on the main origin (F5).
- **CORRECTION to F5:** the deep-dive concluded Claude has "no element-anchored commenting." **Wrong — it surveyed classic Artifacts, not Claude *Design*.** **Claude Design** (released **2026-04-17**; AI visual-creation tool: prompt → interactive prototypes, decks, UI mockups) **supports exactly the mode-3 feature**: *click an element on the canvas → leave a comment → **queue up multiple changes → send them all at once** → Claude **processes all comments simultaneously in one generation***. This is **direct prior art** for the whole mode-3 loop — and it **independently validates our queue-by-default + batch model** (Claude defaults to *queue-and-send-as-a-batch*, regenerating once per batch). Sources: buildfastwithai Claude Design guide, Design Systems Collective workflow guide (2026-04).
- So the prior-art map is: **sandbox/origin model ← Claude Artifacts**; **element-comment-queue-regenerate UX ← Claude Design**; **stable-token anchoring mechanics ← Onlook (F7)**; **multi-signal graceful degradation ← BugHerd/Vercel (F8).** We are *not* ahead of the field on the feature concept (Claude Design ships it); we are differentiating on **multiplayer + real-git + agnostic-substrate**, not on the single-user click-to-comment idea.
- A documented **confused-deputy breach** in Claude's artifact system (untrusted artifact code reaching `api.anthropic.com` in the viewing user's authenticated session; WebRTC exfil outside CSP) proves the bidirectional channel + ambient iframe capabilities ARE the live threat surface (F6).

**The mechanical constraint that shapes everything (F1):** the chosen sandbox (`allow-scripts` WITHOUT `allow-same-origin`, so the frame can't strip its own sandbox) yields an **opaque/`null` origin**. So `event.origin` is **unusable for trust** — it's the literal string `"null"`. Consequences: parent→iframe must use `targetOrigin: '*'` (⇒ put nothing sensitive in outbound messages); iframe→parent trust rests on **identity-by-reference** (`event.source === frame.contentWindow`, or a dedicated `MessagePort`), not origin.

**The defensible spine (low-controversy across sources, F4/F9/F10):**
- **Parent is a thin controller** owning a **bootstrap/preload script** injected into the frame — the only trusted code inside it; it must seize the channel *before* agent code runs and refuse later re-init.
- **Anchoring = parent-mints-a-token, iframe-echoes-it-back** (F4a) — *confirms the posture I proposed to the user*. Proven by **Onlook's build-time `data-oid` injection + penpal** (F7) ("works like a sourcemap, survives re-renders"). The untrusted side **never computes identity**, only matches a parent-issued opaque key; inbound messages are **echoes of parent state, never authority**. Strictly dominates trusting an iframe-computed selector/XPath for untrusted code.
- **Inert-data discipline (cardinal rule):** every inbound message → strict schema validation; the only use of an inbound token is *look it up in the parent's own minted-token store; reject if absent*. **Never** route an inbound field into `innerHTML`, a URL/navigation, `eval`, a parent-side `querySelector`, or any privileged action (the confused-deputy rule from F6).
- **Channel:** `MessageChannel`/`MessagePort` (fresh port per render/version, strongest isolation given origin is unusable) or window `postMessage` + `event.source` checks; **Penpal** is ergonomics, not a security guarantee (doesn't cleanly cover the opaque-origin case) (F2).
- **Ambient-capability lockdown:** frame CSP + `Permissions-Policy` to deny WebRTC / unexpected `connect-src` / fetch (the F6 lesson — separate origin + CSP is necessary but not sufficient).
- **Highlight path:** resolve highlights against the **stored DOM snapshot** (the artefacts option-3 we already liked) — it's simultaneously the **most non-determinism-robust** AND the **most secure** (re-highlighting runs *no agent JS at all*) (F4). The two arguments converge on snapshot for the highlight direction.

**Fork A: mount model — RESOLVED: start `srcdoc`, grow into separate-origin, behind a driver/strategy abstraction (user, 2026-06-07).**
- **v1 = `srcdoc` + sandbox-without-same-origin** — simplest infra, accept the opaque-origin handling (F1): `targetOrigin:'*'`, `origin==='null'`, identity via `event.source`/port, awkward CSP inheritance (F3). Consistent with the epic's **start-simple-grow-out** posture.
- **Grow into separate-origin `src`** (the Claude `claudeusercontent.com` model) when infra justifies it — stronger boundary + **restores `event.origin` validation**, aligns with Part B "separate origin is the true boundary."
- **Mechanism: a mount driver/strategy pattern** abstracts the mount + bridge transport so `srcdoc → separate-origin` is a **swap, not a rewrite**. The bridge's *consumers* (token-mint, echo-back, snapshot-highlight, inert-data discipline) are written against the strategy interface; only the origin-handling/transport differs per driver. This is the right shape because the *spine* (F4/F9 — token echo-back, inert data, thin parent) is **invariant across both mounts**; only origin-trust and CSP wiring change. (Couples to Part B separate-origin availability — review F12.)

**Lesser open forks (carried):** channel transport (window+source vs MessagePort vs library) (F2); re-render robustness level 1/2/3 — but security + robustness both point to **snapshot for highlight** (F4); who runs the **token-stamping render-prep pass** (server-side at version-commit time makes tokens part of the reproducible versioned artefact) (F10 open-Q4); **JS-generated DOM** elements can't carry build-time tokens → either accepted limitation (only static elements commentable) or forces the snapshot path (F10 open-Q5); whether to add **visual-feedback multi-signal redundancy** (token + coords + screenshot, à la BugHerd/Vercel) for graceful degradation (F8).

**Why this is the clean resolution:**
- The earlier "two different comment models in one product" worry is **by design**, split on purpose: **ephemeral agent-direction** (DOM/version-pinned, single-version) vs **durable human-collaboration** (Tiptap-style, saved, flowing). Not an inconsistency — two jobs.
- The hard DOM-anchoring/reproducible-render problem is confined to Mechanism 1, where "doesn't survive a re-render" is the *intended* behaviour. The robust live-following machinery (Mechanism 2) reuses solved prose-comment tech.
- **Bridges A → C:** Mechanism 1 is an *invocation surface for the generating agent* — so mode-3 commenting is partly a Part-C (generation) concern. The pin→agent→regenerate→new-version loop is the artefact-generation edit cycle.

**Residual to confirm (probing next):**
- Does "fresh comments on new version" apply **only** to Mechanism 1 (agent pins), with Mechanism 2 (chat pins) persisting across versions as saved/flowing? (Strong lean: yes — "the latter would be saved.")
- What does a **Mechanism-2 pin anchor to** — a source/text range (true Tiptap model, live-follows edits) or a spatial region on the rendered view (needs its own anchoring story)? "Similar to Tiptap comments" leans source/text-range.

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

### Sanitisation expectation + the sanitise-vs-execute tension (user, 2026-06-07)

User: *"i'd expect artefacts would be sanitised."* Captured — confirms sanitisation is in-scope and (per carried decision) **on render**. But there's a real tension to pin down, because **"sanitise" and "live HTML artefact" partly conflict**:

- **Inert / non-executing content** (markdown render, prose-embedded HTML, Mermaid→SVG output): sanitisation (DOMPurify, SVG sanitiser, markdown hardening, Mermaid `securityLevel`) **can be the primary defence** — strip scripts/handlers/`javascript:` to a safe subset and render. No execution needed, so stripping loses nothing.
- **Live executing HTML artefacts (mode 3):** the artefact's JS **is the point** — DOMPurify's default (strip `<script>`/handlers) would **kill the artefact**. You can't sanitise-away what must execute. Here **isolation is the primary defence** (sandbox + the srcdoc→separate-origin mount + CSP + ambient-capability lockdown), with sanitisation a **complementary layer**, not the thing that makes it safe.

**Reconciliation — sanitisation and isolation are layers, not alternatives (defence-in-depth).** This is exactly what **Claude does**: the deep-dive found Claude artifacts use **DOMPurify *and* sandbox *and* CSP** together (F5). So "artefacts are sanitised" and "live artefacts execute untrusted JS" both hold — sanitisation hardens the structure / catches known-dangerous patterns, while isolation contains the executing code. Which layer carries the *weight* depends on whether the artefact executes.

**The disambiguating question this raises (→ probing):** for **live HTML artefacts specifically**, does "sanitised" mean —
- **(a) restricted to a sanitisable subset** — artefacts are effectively declarative (HTML/CSS, no arbitrary JS), so DOMPurify can strip-and-render and isolation is backup. Much safer; **much less capable** (no interactive JS prototypes — cuts against the Claude-Design-style "interactive prototype" use case and `ai-agents`' "agent builds a working prototype"). Or
- **(b) arbitrary JS allowed, contained by isolation** — DOMPurify/CSP harden but do **not** strip the artefact's own JS; the sandbox + separate-origin + CSP carry the real weight (the Claude model). Full capability; leans entirely on the isolation stack being right.
This choice **defines how capable a live artefact can be**, so it's foundational, not a detail.

### RESOLVED: option (b) — arbitrary JS, contained by isolation; what "harden" actually means (user, 2026-06-07)

User picked **(b)**: live HTML artefacts run **arbitrary JS**, contained by isolation. *"For now"* — revisitable, but it's the capable path consistent with "agent builds a working prototype."

**Honest correction (my phrasing oversold DOMPurify).** "DOMPurify/CSP harden the structure" conflated two roles. Grounding in the content-security scratch's defence-in-depth, the precise split is:

- **DOMPurify owns the *inert* artefacts** — markdown render, prose-embedded HTML, **standalone SVG** (via `<img>` or sanitised, `<foreignObject>` stripped), **Mermaid** (`securityLevel:'strict'` + re-sanitise its SVG *output*). For these, executing nothing is fine, so strip `<script>`/`on*`/`javascript:`/`data:` to a safe subset. **This is most of "artefacts are sanitised."**
- **DOMPurify does NOT (and cannot) sanitise the live executing artefact** — you've chosen to run its JS; stripping it would kill it. So for the **mode-3 live artefact, DOMPurify is not the defence.** What hardens it is **constraining the blast radius of code you deliberately run**:
  - **Sandbox flags** — `allow-scripts` *without* `allow-same-origin` (opaque origin, can't reach parent DOM/cookies); **omit** `allow-top-navigation` (can't redirect the parent), `allow-forms`/`allow-popups`/`allow-modals` unless wanted.
  - **CSP on the frame — the load-bearing control here:** `connect-src` tight/`'none'` (**egress control — stops phone-home/exfil**, the crux of the F6 Claude breach); `img-src`/`style-src`/`font-src`/`default-src` to govern external resources (→ Q5); `object-src 'none'`, `base-uri 'none'`. Note: a self-contained artefact's *own* inline `<script>` must be allowed (nonce at render-prep, or `'unsafe-inline'` **acceptable *because* the frame is isolated/throwaway**) — CSP's job for a live artefact is **egress + resource + capability control, not script-stripping** (you already decided to run the script).
  - **`Permissions-Policy`** — deny camera/mic/geolocation/**WebRTC** (the F6 CSP-bypassing exfil channel).
  - **Separate origin** (grown into, per the mount driver) — throwaway origin with nothing to steal; the true boundary.

**So:** "sanitised" (your expectation) = **DOMPurify on inert artefacts + the untrusted-HTML-into-trusted-shell paths** (comment text, agent chat output rendered in the app); **isolation** (sandbox + CSP-egress + Permissions-Policy + separate-origin) = the live executing artefact. Defence-in-depth, different layer carrying weight per artefact-nature — exactly Claude's model (DOMPurify *and* sandbox *and* CSP).

### Folded from scratch (resolves review F7): the staged floor → grow-out layering

The scratch proposed a concrete v1-vs-later split that wasn't in Part B. Carried up as the staged recommendation (still direction, not decision):

- **Start simple (floor):** (1) markdown via no-raw-HTML pipeline (`markdown-it html:false` / `rehype-sanitize` run *last* / `react-markdown`) + URL-protocol allowlist; (2) DOMPurify (latest, allowlist, `RETURN_DOM_FRAGMENT`, **no post-processing**, avoid serialise→re-parse — mXSS root cause) on any HTML path; (3) Mermaid `strict` + re-sanitise output, standalone SVG via `<img>`; (4) strict CSP (nonce, **exclude `'self'`**, `object-src 'none'`, `nosniff`) on web + nonce-CSP in the VSCode webview; (5) **store raw, sanitise centrally at render**, one shared render-sanitiser module.
- **Grow out (as untrusted-author/agent-proxy risk rises):** (6) move full-HTML artefacts into **sandboxed iframe on a separate origin** + postMessage bridge (= the mount-driver's grow target); (7) add **Trusted Types** + DOMPurify default policy (Chromium/Edge only); (8) Mermaid `sandbox` mode; (9) **pin + auto-update DOMPurify/Mermaid + CVE monitoring in CI** (review F8 — the CVE treadmill: DOMPurify CVE-2024-47875 CVSS 10; Mermaid baselines ≥10.9.6 / ≥11.15.0).

**mXSS residual / why layers:** even correct DOMPurify has had bypasses (mXSS, namespace confusion) — CSP/sandbox/origin exist precisely to *contain sanitiser failure*. No single layer is trusted.

> **Still open (carry):** what "harden the structure" means *operationally* for the live-artefact CSP — the **concrete v1 CSP directive set + sandbox-flag set** (esp. `connect-src` policy and whether inline scripts use nonce vs `'unsafe-inline'`-in-isolation) — the user flagged wanting to explore this. Candidate for a focused deep-dive when ready. Also still open: **render-surface enumeration** (review F6 — every surface must sanitise: web, VSCode webview, exports, API consumers reading git), and **author-trust-tier render policy** (review F5 / Q9).

### srcdoc v1: how the hardening levers actually attach (user reaffirmed srcdoc for v1, 2026-06-07)

The user reaffirmed **v1 uses the less-strict `srcdoc` mount** (grow into separate-origin later, via the mount driver). Honest consequence — the *same* defence-in-depth applies, but the **wiring is different and weaker** with srcdoc (deep-dive F3):

- **CSP can't be a clean response header** (srcdoc has no HTTP response; it *inherits the parent's CSP*). So the artefact's own egress/resource CSP is applied by **injecting a `<meta http-equiv="Content-Security-Policy">` into the srcdoc HTML at render-prep** — that's the v1 lever for `connect-src`/`img-src`/`script-src` on the frame. Workable, but it's *inside* the untrusted document (render-prep must prepend it and ensure the artefact can't override it).
- **Capability control (WebRTC/camera/etc.) via the iframe `allow` attribute** (Permissions-Policy delegation) — default-deny by simply not granting; this part is clean even for srcdoc.
- **Isolation still real:** `sandbox` without `allow-same-origin` gives the opaque origin → parent-DOM/cookie isolation holds.
- **The cost vs separate-origin:** **no `event.origin` validation on the bridge** (opaque `null` origin) → bridge security leans entirely on `event.source`/`MessagePort` identity + inert-data discipline (deep-dive F1); and meta-CSP is fiddlier and historically more bypass-prone than a header CSP (Firefox CVE-2017-7788 was sandbox+srcdoc CSP bypass). These are **accepted v1 tradeoffs**, bought back by the separate-origin grow-out.

So a focused CSP/sandbox deep-dive, if run, should target the **srcdoc recipe specifically** — meta-CSP injection + `sandbox` flags + iframe `allow` — not just the cleaner separate-origin header model.

### v1 scope resolutions — interactivity, custom-editing, embedding, external resources (user, 2026-06-07)

Four open questions closed together; they bound what a v1 live artefact *is*.

- **Q3 — interactivity: a single HTML artefact, static OR interactive (both allowed).** v1 live artefact = **one self-contained HTML file** (single-file, not a multi-file project); it may be purely static *or* run JS — interactivity is **in v1** (consistent with content-security option (b)). The "single self-contained file" shape is the **Claude-artifact model** and pairs exactly with Q5 (self-contained) and the `(version, DOM)` snapshot anchoring.

- **Q4 — custom editing interfaces (artefact writes back to workspace data): LOVED, but DEFERRED (document as future enhancement).** Thariq's spiciest category — a rendered artefact that *is itself an editor*, writing back into workspace data → **artefact ↔ workspace-data binding**. User is keen but explicitly defers it. When picked up it needs: a **data-binding model** (how the artefact reads/writes workspace state across the sandbox boundary — extends the postMessage bridge from "comment tokens" to "data ops"), and a **permission model** (an untrusted artefact mutating real workspace data is a much bigger trust grant than rendering). Out of v1 scope; recorded so it isn't lost.

- **Q6 — markdown embedding a live-HTML block (mode-1 + mode-3 in one artefact): DEFERRED, and when done, embeds are STATIC HTML only.** User: would be good to embed, future enhancement. Key simplification: **embedded HTML in a markdown doc would be static-only — no executing JS inside a prose document.** This deliberately **avoids putting an executing sandbox *inside* a rich-text doc** (the hard mode-1+mode-3 fusion); a static embed is just sanitised HTML (DOMPurify path), not a live sandboxed frame. Document + defer.

- **Q5 — external resources: simple start + a vetted allowed-list (allowlist is in the FLOOR, not just grow-out).** User chose self-contained **plus** a curated allowlist from v1 (refines my self-contained-only lean). So the v1 live artefact is **self-contained by default but may load from a vetted CDN/origin allowlist** (libraries, fonts) via CSP `script-src`/`style-src`/`font-src`/`connect-src` allowlists — roughly the **Claude model** (restricted CDN + restricted fetch). **Anchoring still holds** despite changeable allowlisted content because highlighting renders against the **stored snapshot** (not a re-execution).

  **Future-enhancement options for external resources (document + defer; user-requested capture):**
  1. **Expand / configurable allowlist** — grow the vetted origin set over time; optionally **per-project allowlist** the project declares (with review/approval) rather than one global list.
  2. **Subresource Integrity (SRI)** on allowlisted CDN scripts — pin content hashes so a *compromised* allowlisted CDN can't silently swap code (mitigates both the supply-chain hole and the non-reproducibility of changeable CDN content).
  3. **Snapshot/proxy external deps into the version at commit time** — fetch-and-store allowlisted resources so the stored artefact is **self-contained-at-rest**; restores full render reproducibility *and* removes runtime egress (ties to `versioning-and-git`; elegant but storage cost).
  4. **Open egress, trust-tier-gated** (Q9) — broader `connect-src`/data-fetch for **first-party/human-authored** artefacts vs tighter for **proxy-agent-authored** ones; the deliberate "real app that calls APIs" capability, gated by author trust.
  5. **Controlled fetch to the product's own workspace API** — a scoped `connect-src` to first-party endpoints (the on-ramp to Q4 custom-editing-interfaces, where the artefact reads/writes workspace data).
  Each trades capability for egress/supply-chain risk and reproducibility; all are post-v1, surfaced for the spec/discussion phase.

**Net v1 artefact definition:** a **single self-contained HTML file, static or interactive, may pull from a vetted external allowlist, rendered in a sandboxed srcdoc frame** (→ separate-origin later), commented via `(version, DOM)` snapshot anchoring. Custom-editing-interfaces and markdown-embedded-live-HTML are **deferred future enhancements**; embedded HTML (when added) is static-only.

### Snapshot store is lightweight — re-aiming the mode-3 cost concern (user pushback on review F14, 2026-06-07)

User challenged the implication that the snapshot store is complex. **Conceded — it isn't.** The snapshot is just **serialized post-script DOM (an HTML string/blob) keyed by `(artefact, version)` → blob ref in DB**, written only for *commented* versions (bounded). Storage is trivial; re-display loads the **inert** snapshot into a sandboxed frame (no agent JS re-runs) — which is *why* it's simultaneously the secure and the deterministic highlight path.

**The two genuine (small) wrinkles, not complexity:**
1. **Capture happens *inside* the sandbox.** Under `sandbox` without `allow-same-origin` (opaque origin), the parent **cannot read the iframe's DOM**. So the iframe **bootstrap** serializes its own `document.documentElement.outerHTML` at comment time and **postMessages it out** as **inert data** (the parent stores it, never injects it into itself). Fits the existing bridge + inert-data discipline — no new mechanism.
2. **What you store is a spectrum.** Post-script `outerHTML` is **cheap and sufficient for anchoring** (DOM structure + the minted token). Full *visual* fidelity (inlined CDN CSS/images, or a screenshot) is a heavier *optional* upgrade — not needed for "find and highlight the element."

**So the real bespoke cost of mode 3 is NOT the snapshot** — it's the **postMessage bridge + token-mint render-prep + the queue/lock iteration loop + the mount driver**. F14's "size it" concern stands for *those*; the snapshot is correctly in v1 (cheap *and* load-bearing for security + determinism).

**Implied v1 core (to confirm):** comment-pin + agent-iterate + **snapshot-highlight from day one** (it's cheap, so no reason to defer it), on the srcdoc mount; the separate-origin grow-out and full-fidelity snapshots are the fast-follow.
> **⚠️ Superseded by the Tier-B v1 decision (below):** v1 ambition is **Tier B (ephemeral agent-direction pins)**, which **does not need the snapshot store** (ephemeral pins are consumed by the agent, never re-highlighted). **Snapshot-highlight is Tier C**, the fast-follow — not "day one." This "implied core" was written before the tier framing.

### Minimal v1 core — options to consider (synthesis, 2026-06-07; user-requested)

Decomposing mode 3 into independent pieces, then offering viable cores. **The irreducible spine** (in every option, low bespoke cost): CodeMirror source surface (off-the-shelf) + **sandboxed srcdoc render** (meta-CSP + sandbox flags + `allow`) + **agent generation/iteration** (edit = regenerate → new version) + **version history** + multiplayer presence (reused). The *bespoke* cost lives in the **comment/anchoring** layer — which is exactly what the tiers turn up or down.

**Tier A — "Render + chat-iterate" (thinnest; ≈ classic Claude *Artifacts*).**
- Spine + iteration via **chat/@mention only** (no element pinning); collaborative comments are **version-level** (plain sidebar comments on a version, reusing existing comment infra — *not* element-anchored).
- **Cuts:** the entire postMessage bridge, token-mint render-prep, element-click capture, snapshot store, version-pinned DOM anchoring.
- **Delivers:** multiplayer live-artefact + git versioning + agent generation — most of the epic's differentiation, very little bespoke build.
- **Loses:** the spatial "click *this* element" gesture (the Claude-*Design* feel).

**Tier B — "A + DOM-pinned agent direction" (Mechanism 1 only; ≈ Claude *Design* gesture, minimal persistence).**
- Adds the **bridge + token-mint + element-click capture** for **agent-direction pins** (click element → instruction → agent regenerates).
- Because these pins are **ephemeral** (consumed by the agent, fresh per version), they need **no snapshot, no persistence, no re-highlighting of old versions**. The bridge is used mostly one-way at click time (iframe→parent→agent).
- **Cuts (vs full):** snapshot store, persistent comment storage, version-filter sidebar, old-version re-highlight.
- **Sweet spot:** the spatial gesture that *feels* like Claude Design, without the saved-comment machinery.

**Tier C — "B + collaborative saved pins" (Mechanism 2; the full design).**
- Adds **saved, version-tied collaborative comments**: snapshot store (cheap), comment persistence, sidebar with **version filter**, re-highlight against snapshot, flow-to-others.
- **The real differentiator** — *multiplayer* element-anchored commenting on agent artefacts (Claude Design is single-user). Highest bespoke cost (persistence + sidebar/version-filter UX + re-highlight), though the snapshot piece itself is light.

**Orthogonal dials (independent of tier — each can be set low for v1):**
- **Mount:** srcdoc (v1) → separate-origin (later) — behind the mount driver.
- **Concurrency:** queue-only (v1) → add-to-current-run steering (later).
- **Snapshot fidelity:** none (A) / post-script `outerHTML` (B-C v1) / full-inlined-or-screenshot (later).
- **External resources:** self-contained + curated allowlist (v1) → expanded/SRI/snapshotted-deps/trust-tier-gated (later).

**Honest read (tradeoffs, not a pick — for discussion):** Tier A captures most epic-differentiating value for the least build and is the safest first ship; Tier B adds the headline gesture cheaply by exploiting that agent-direction pins can be ephemeral; Tier C is where *multiplayer element-anchored commenting* (genuinely ahead of Claude Design) lives, at the most cost. A natural sequence is **A → B → C**, but B and C can't reuse nothing-from-A — the bridge/token-mint (introduced at B) is the gate to C. So the real fork is **"is the spatial element gesture in v1 at all?"** (A vs B/C) — if yes, the bridge is in v1 and C becomes incremental; if no, v1 is markedly cheaper but feels like Artifacts, not Design.

**Endorsed (user, 2026-06-07): the A → B → C sequence is the rollout shape**, **with ambition to start v1 at Tier B.** Start simple but include the **spatial element gesture** — so the key fork is answered *yes*: the **bridge + token-mint + element-click capture are in v1**. Because Tier B's agent-direction pins are **ephemeral**, v1 still **excludes** the snapshot store, comment persistence, version-filter sidebar, and old-version re-highlight — those are **Tier C, the fast-follow** (and become incremental once B's bridge exists). Net v1 ambition: *render + chat-iterate + click-element-to-direct-the-agent*, srcdoc mount, queue-only concurrency.

**Consequence for research focus:** the parked **concrete bridge/CSP detail** (the srcdoc meta-CSP recipe + token-mint render-prep + element-capture protocol) is now **v1-relevant**, not fast-follow — worth the focused deep-dive when the user is ready (still parked per user, but its priority rose). The exact final cut remains a spec-phase confirmation, but the stated ambition is **B**.

---

## Part C — Artefact generation (IN RESEARCH from 2026-06-07)

Carried from the (fresh) `artefact-generation` topic. Production of artefacts: **AI-driven generation/authoring from discussions, comments, and prompts; templates and scaffolding; and the pipeline by which generated output becomes an editable, committable artefact.** Distinct from `document-editing` (the editing/CRDT/git substrate that operates on artefacts once they exist) and `ai-agents` (the agent *runtime*). This is the production *act* — how a discussion thread or a prompt becomes a first-class artefact (markdown doc, diagram, or live HTML) that then enters the edit/version substrate.

### Opening seeds (user, 2026-06-07)

**C1 — The generator is a dedicated/specialist artefact agent.** Not the general doc-participant or a generic orchestrator — a **specialist** whose job is producing & iterating artefacts. Maps onto `ai-agents` **N6 role axis** (participant/co-curate vs orchestrate/execute) and **N6's open** (one central orchestrator vs per-agent specialisation) — this is a concrete vote for **a specialised, per-capability agent**. Boundary with `ai-agents`: its **runtime/governance** is ai-agents' concern; **what it produces, from what, and how it's invoked** is Part C's. Pairs with the **per-artefact iteration line** already resolved in Part A (one writer per artefact = this specialist working that artefact).

**Resolves review F24 — cross-topic v1-timing of the execute-capable agent (user, 2026-06-08):** the C1 specialist *is* the **execute-capable / run-loop** agent that `ai-agents` N6 sequences as "later" (N6's v1 is the edit-only co-curate Participant). Resolution: **it belongs in BOTH topics; the order/timing is not yet determined** — a deliberate **cross-topic sequencing decision carried to discussion/integration**, not settled in artefacts research alone. So the **Tier-B-in-v1 ambition is explicitly contingent** on that cross-topic call (artefact generation is the natural *forcing function* pulling the execute role earlier, but ai-agents owns the rollout). **Instinct (user): solving for the dedicated agent will also solve for the guest agent** — the C1 specialist's design generalises to the guest/BYO (Mode-2) agent + the MCP-publish path (C4-V bonus); they're one mechanism, not two, so the guest-agent path falls out of the dedicated-agent solution rather than needing separate design.

**C2 — Invocation: @mentions + on-artefact @comments.** Two surfaces, already half-built in Part A:
- **`@mention`** in chat/discussion — textual invocation ("@artefact build me X / turn this thread into a doc").
- **On-artefact @comments** — the **Tier B agent-direction pins** (click a rendered element → instruction). Part A already framed these as *"an alternative to @-mentioning the agent in the chat transcript"* — so the spatial pin **is** an invocation channel for this specialist. (Plus the latent third: **inferred** triggers — the system proposes generating from a discussion.)
- So invocation spans **textual (@mention) + spatial (on-artefact pin) + possibly inferred** — all routing to the C1 specialist.

**Resolves review F26 — the inferred trigger belongs to `conversation-intelligence` (user, 2026-06-08).** A clean maturity sequence sets the topic boundary:
1. **Build good artefacts** ← *this topic* (Parts A/B/C — generation, modes, security, iteration).
2. **Build a good library of artefacts** ← *this topic* (a reusable catalogue/collection — connects to the design-system/templates grow-out (C3) and accumulated project artefacts).
3. **Identify when each artefact would add value to the conversation** ← **`conversation-intelligence`** (the *inferred*/proactive trigger — detecting "this thread is worth making an artefact of").
- So **artefacts owns the two explicit invocation channels (@mention, on-artefact pin) and exposes the generation entry point**; **conversation-intelligence owns the *inferred* trigger** that *fires* that hook. The proposal/when-to-suggest UX is **not artefacts' to design** — cross-referenced and deferred to `conversation-intelligence`. (The "good library of artefacts" — step 2 — is a forward concept within this topic, noted for later shaping.)

**C3 — Templates / scaffolding are likely important** (ref [Thariq, "unreasonable effectiveness of HTML"](https://thariqs.github.io/html-effectiveness/)). The article lists **nine artefact categories** — exploration/planning, code-review, design, prototyping, illustrations/diagrams, decks, research/learning, reports, **custom-editing-interfaces** — and frames scaffolding as core (*"a handful of `<section>` tags and twenty lines of JS is a slide deck"*; *"the agent can build the scaffolding that makes a new topic navigable"*). So **templates = per-category scaffolds** that (a) raise output quality/consistency, (b) give the agent a known structure to fill, and (c) plausibly map to the type/mode detection (a "deck" template → live-HTML artefact; a "report" → markdown). Open: are templates **agent-internal** (prompt scaffolds the agent picks) or **first-class user-facing objects** (a gallery you instantiate), and are they **project-customisable**?

**Resolved C3 — templates live inside an optional, user-created "design system" (user, 2026-06-08; FUTURE ENHANCEMENT).** Reframed bigger than a bare template gallery:
- A **design system** is an **optional, user-created** customisation layer that **informs artefact generation** — house style, tokens, components, structures (templates sit *within* it). Inspired by **Claude Design** + other **"design skills."**
- **Multiple design systems** can exist; selection is an **optional default per project** *or* **picked per session** (echoes the modes per-project-default-vs-per-session pattern, and the room/session model).
- Explicitly a **future enhancement**, not v1 — the way to **improve & customise** outputs once the floor works.
- **Mechanism tie (worth pursuing):** "design skills" maps onto `ai-agents` **N6's "user-injected, project-scoped skills"** — a design system could be *delivered as a project-scoped skill* the C1 specialist agent loads, reusing the skills machinery rather than inventing a bespoke template store. And a design system, being project-scoped + versioned, is itself **a versioned artefact in the repo** (design-systems-as-artefacts).
- **v1 floor (implied):** agent-internal scaffolds for the nine categories (good output, no customisation surface); **design systems are the grow-out.** The earlier internal-vs-first-class fork resolves as: *internal scaffolds now → first-class, project-customisable design systems later.*

### C4 — iteration mechanic: a tool-using agent chooses edit-scope; this corrects the "single-writer" over-statement (user, 2026-06-08; resolves review F20, F15, F21)

**User's instinct: lean on the model to choose the best approach (targeted edit vs whole rewrite) based on the user's request.** Don't hard-code "localised patch" vs "full regenerate" — give the specialist agent the context (the pinned element's source + the comment + the artefact) and let it decide scope, like a coding agent editing a file.

**This dissolves review F20 (generation-determinism):** when the agent does a **targeted source edit** (change the pinned region, leave the rest untouched), element-identity is preserved *by construction* — nothing else is regenerated, so there's no "did the button survive the rewrite" problem. When the user's request genuinely needs a rewrite, identity-preservation isn't expected anyway (they asked for big change). So generation-determinism stops being load-bearing: it's handled by *scope choice*, not by hoping a regeneration is stable.

**Refinement (user, 2026-06-08) — agent is the SOLE writer; the *generation* is the unit of change, not CRDT edits. (This walks back an over-correction I'd started; the single-writer model STANDS.)**
- **Unit of change = the *generation* (= a version), not fine-grained CRDT character-edits.** Whether the agent produces the next version by an **in-place edit** or a **rewrite** is an *internal production technique* (deep-dive-004) — but the **committed/versioned unit is the whole generation** either way. An HTML artefact is therefore a **versioned, agent-authored file changed as whole generations**, *not* a live per-character CRDT-co-edited doc.
- **The agent is the only writer of the artefact itself.** Humans influence it via **comments** (the agent applies them); they do **not** concurrently co-type the artefact. So single-writer **holds** → **no human↔human/agent write-race on the artefact**. *(Honest answer to review F21: in the typical flow the artefact is an agent-authored, version-at-a-time document.)*
  > **⚠️ Refined in C5 (2026-06-08, review F23):** the parenthetical here originally said an HTML artefact is "NOT a per-character `Y.Doc`." **Retracted** — per the C5 storage resolution, the artefact **does** have its own **CRDT doc** (one agnostic substrate); single-writer is a **usage pattern** (agent writes it *version-at-a-time* vs prose's *char-at-a-time*), **not** a separate non-CRDT store. See C5 "Versioning & storage."
- **The only concurrency is the comment layer** already designed (queue-by-default + the open comment window below). Confirmed by user.

**One carried wrinkle — the mode-2 escape hatch:** mode 2 (CodeMirror source) would let a *human* edit the `.html` source directly = a second writer, contradicting agent-sole-writer. Reconciliation to settle: either a human mode-2 edit **is itself a (human-authored) generation/version** on the same version line (still one-writer-at-a-time, the writer is just sometimes human), or mode-2 hand-editing of an *HTML artefact* is **deferred / not a concurrent path** in v1. Both preserve "the generation/version is the unit of change." Flag to confirm; doesn't block the model.

**Resolves review F16 (version boundary): the generation IS the version unit** — each agent generation = one pinnable version (a deliberate save-version boundary in `versioning-and-git` terms, *not* a debounced idle checkpoint). F16 asked whether the iteration loop emits a committed version; answer: yes, the generation is that unit.

**Net:** the specialist agent is the **sole writer**, producing the artefact as **whole versioned generations**; in-place-vs-rewrite is its internal technique (model's choice). Pin → element → source → **handed to the agent as editable context** (source region + comment); the agent decides how much to touch and emits the next version.

**Confirmed payload + prompt shape (user, 2026-06-08):** on a pin, hand the agent **{the pin, the element, its source region, the comment}** and **prompt in a way that lets the model choose inline-edit vs regenerate.** So scope is a *model decision under a permissive prompt*, not a routing rule the product hard-codes — the product's job is to assemble the context payload and frame the prompt, not to pre-decide edit-vs-rewrite.

**Resolves review F17 — gate + multi-steerer + attribution (user, 2026-06-08):**
- **Gate: direct-apply-then-review + version rollback.** Generations apply directly; you review the result and **roll back to a prior version** as needed (versioning makes optimism safe — rollback *is* the safety net, not a pre-apply gate). Propose-approve stays available as the **trust-tier dial** for higher-risk authors (orchestrator lean, uncontradicted).
- **Multi-steerer: an open comment window.** While the current run's **comment window is open**, comments/edits are **accepted from multiple users** and fold into that one generation. The window is the concrete form of "add to current run."
- **Attribution:** the **artefact version is authored by the agent**, **accountable to the session owner** (matches `ai-agents` R4); **each comment is individually attributed** to its author. Steering inputs keep per-user authorship; the produced version rolls up agent-author → session-owner-accountable.

### C4 reliability — in-place editing techniques (deep-dive-004, RESOLVED 2026-06-07)

Investigated whether "let the model choose inline-edit vs regenerate" is reliable. Verdict: **sound, but only if the host owns a robust apply-validate-retry-fallback layer beneath the model** — the consistent industry lesson (Aider, Anthropic `str_replace`, Morph/Relace fast-apply) is **the model's edit output is never the source of truth; a deterministic/validated apply layer is.** Folded findings:

**The whole-vs-diff choice is "rare-but-silent omission" vs "frequent-but-loud match-failure," not "reliable vs unreliable" (F2/F4).**
- **Whole rewrite:** highest *application* reliability (nothing to "fail to apply") but risks **silent omission/truncation** on large files (no apply step to catch it); token cost ∝ file size.
- **Diff / search-replace:** cheap, localised, reviewable — but an **apply step that fails loudly** (non-applying match) and is model-capability-dependent. Aider's `udiff` exists to fight "lazy" edits (`// ...unchanged`) — and reported **9× more errors without its *forgiving* applier**, i.e. reliability comes substantially from the *host's* fuzzy patcher, not the model.

**⚠️ Corrected (user, 2026-06-08): v1 artefacts are NOT necessarily small — size is human-steered.** The artefact is a *single self-contained file* (Q3), but its **size depends on what the human asks for** and can be large. So the earlier "v1 = small files → whole-rewrite is the safe default" framing is **wrong**. Consequence: at larger sizes whole-rewrite hits its weak spots — **silent omission/truncation and output-token limits** (deep-dive-004 F4/F1) — so whole-rewrite is **not** a safe *universal* v1 default. Therefore: (a) the **C4-V verification/apply stack is v1-relevant across all sizes**, not a grow-out; and (b) **mechanism likely scales with size *in v1*** — *model chooses intent; host picks mechanism by size* (whole-rewrite for small artefacts, targeted-edit/fast-apply for large) is a **v1 concern**, not deferred. The HTML-localisation benefit (targeted edits preserve element identity, F6) also matters more as artefacts grow.

**Failure-mode reality (F4/F5):** dominant failure is **non-applying match** from whitespace/tab drift + **non-unique snippets** (~1% on frontier models, **15-30% on weaker ones**; Aider leaderboard measures this as the format-compliance gap). HTML makes this *worse* (F6): structure **helps localisation** (tag/chunk edits preserve element identity by construction — reinforcing our snapshot/anchoring model) but its **verbose, repeated, non-unique markup makes textual diffs noisy and ambiguous-match-prone**, and inline `<style>`/`<script>` mean one change may span three languages.

**Apply-model / fast-apply (Morph/Relace/Cursor-instant-apply, F3):** the strong agent emits a "lazy" snippet; a cheap fast model does the byte-exact merge. This is **exactly `ai-agents` N7's model→intent→deterministic-apply principle**, generalised — and our edit must become CRDT ops anyway (N7 full-doc→diff→accept), so "produce final file → diff vs current → CRDT ops" fits both.

**Design implications for C4 (options, not picks):**
1. **Validate-the-edit-applied + retry-with-escalation + targeted→rewrite fallback** is the load-bearing layer (cheap for our small artefacts — fallback to whole-rewrite is trivial).
2. **Pass the source region in the payload** (we already do) — gives the model exact text to match, directly cutting non-applying-match risk.
3. **Post-apply HTML validation** (well-formed, balanced tags, CSP-compatible, snapshot-render check) before committing a version — catches silent omission/truncation.
4. **Hybrid worth considering (deep-dive open-Q1):** model-chooses-*intent*, **host-chooses-*mechanism* by size** (whole-rewrite under N lines, diff/fast-apply above) — rather than leaving mechanism fully to the model.
5. **DOM/AST-aware edit** (edit parsed tree → re-serialise) is an unproven-but-interesting HTML differentiator that sidesteps whitespace/non-unique-snippet failure entirely (deep-dive open-Q2).

**Caveat:** no public benchmark measures *scope-choice itself* (medium confidence on the "sound" verdict — inferred from constituent evidence); vendor fast-apply numbers (~96-98%) are self-reported.

### C4-V — the generation verification & apply stack: techniques that work (with references)

**This is key to successful artefact generation (user, 2026-06-08) — elevated to first-class.** The model's edit output is never the source of truth; a **deterministic apply + verify layer** is what makes generation reliable. The proven techniques, each with where it's demonstrated:

1. **Forgiving/fuzzy applier (not raw `patch`).** Aider re-normalises hunks, detects missing `+` markers, does relative-indentation matching, and splits large hunks into smaller overlapping sub-hunks with varying context. **Disabling this flexible patching → 9× more edit errors** — so reliability comes substantially from the *host applier*, not the model. → [aider.chat/docs/unified-diffs.html](https://aider.chat/docs/unified-diffs.html)
2. **Unified-diff format to suppress "lazy"/omitted edits.** Framing the edit as a program-consumed diff (vs prose-to-a-human) cut laziness dramatically — **20% → 61%** on Aider's laziness benchmark. → [aider.chat/docs/unified-diffs.html](https://aider.chat/docs/unified-diffs.html); [notes.aimodels.fyi summary](https://notes.aimodels.fyi/new-research-shows-lazy-coding-reduced-in-large-language-models-using-unified-diffs/)
3. **Exact + unique match, reject-and-retry on failure.** Anthropic's `str_replace_based_edit_tool` requires `old_str` to match **exactly one** location; returns `No match found` / `Found N matches…provide more context` → the model retries with more context. Validation-by-rejection, and the **uniqueness requirement is critical for HTML** (non-unique snippets). → [platform.claude.com text-editor-tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/text-editor-tool)
4. **Retry loop with escalation.** Auto-retry malformed edits; on persistent failure escalate (stronger model) or fall back to whole-file. → [aider.chat/docs/troubleshooting/edit-errors.html](https://aider.chat/docs/troubleshooting/edit-errors.html)
5. **Targeted→whole-rewrite fallback.** When `str_replace` fails, fall back to `Write` (full rewrite) — **cheap for our small single-file v1 artefacts**, and a recognised pattern. → [fabianhertwig.com/blog/coding-assistants-file-edits](https://fabianhertwig.com/blog/coding-assistants-file-edits/)
6. **Whitespace/line-ending normalisation ladder.** The single biggest cause of non-applying edits is whitespace/tab/CRLF drift (and "the file the model saw ≠ file on disk", e.g. tabs-rendered-as-spaces); a trim-line-endings → trim-all-whitespace fallback ladder materially cuts failures. → [fabianhertwig.com](https://fabianhertwig.com/blog/coding-assistants-file-edits/); [claudelog edit-error FAQ](https://claudelog.com/faqs/claude-code-error-editing-file/); Claude Code issues [#18050](https://github.com/anthropics/claude-code/issues/18050)/[#26996](https://github.com/anthropics/claude-code/issues/26996)
7. **Fast-apply / apply-model (decouple "what to change" from "merge it in").** A cheap specialist model merges a lazy snippet into the full file — Morph (~98%, cites ~84-96% for plain search-replace vs ~100% fast-apply) and Relace (~96%, "trained on lazy LLM outputs"). Same *model→intent→deterministic-apply* principle as `ai-agents` N7. Vendor-reported numbers. → [morphllm.com/fast-apply-model](https://www.morphllm.com/fast-apply-model); [relace.ai/blog/instant-apply](https://www.relace.ai/blog/instant-apply)
8. **Post-apply validation / lint-after-edit self-repair.** Aider lints after editing and self-repairs; for **HTML specifically**: parse for well-formedness + balanced tags, CSP-compatibility check, and a **snapshot-render diff** — gate version creation on it. Catches the *silent* omission/truncation that the apply step can't. → [aider.chat/docs/troubleshooting/edit-errors.html](https://aider.chat/docs/troubleshooting/edit-errors.html)
9. **Format choice by model size (Diff-XYZ benchmark).** Search-replace is good for diff *generation* by large models but **fails on application**; **unified-diff variants safest for application-critical workflows**; small models (≤7B) need *verbose* `ADD/DEL/CON` markers over single-char `+`/`-`; reliable diff editing only emerges **>~7B params**. → [arXiv 2510.12487](https://arxiv.org/html/2510.12487v1)
10. **Pass the source region in the payload** (we already do) — the model matches text it was *handed* rather than reconstructing from memory, directly reducing non-applying-match. (deep-dive-004 F7a.)
11. **DOM/AST-aware editing (unproven differentiator).** Edit the parsed HTML tree and re-serialise — sidesteps whitespace-drift and non-unique-snippet failures entirely; no surveyed agent does this for HTML, so it's a possible edge. → [DocEdit-v2, arXiv 2410.16472](https://arxiv.org/html/2410.16472v1)

**v1 verification stack (needed across artefact sizes — see size-is-human-steered correction above):** validate-edit-applied → retry-with-more-context → **size-scaled mechanism** (whole-rewrite for small, targeted-edit/fast-apply for large) → **targeted↔whole-rewrite fallback** → **post-apply HTML validation (well-formed + CSP-compatible + snapshot-render check) gating the new version**. Because size is human-steered, the diff-apply/targeted-edit machinery (items 1-3, 7, 9) is **not purely grow-out** — it's needed in v1 once a human steers a large artefact; items 5, 6, 8, 10 are baseline regardless. The *forgiving applier* (item 1) and *post-apply validation* (item 8) are the load-bearing pieces. Full sourcing in `deep-dive-004-in-place-editing.md`.

**Verify-pipeline location & the render-feedback loop — RESOLVED (user, 2026-06-08; resolves review F25):**
- **The verify pipeline is part of the artefact-generation service** (wherever the C1 specialist runs) — a deterministic host layer wrapped around the agent turn, not an agent turn itself.
- **Two-stage verification:** **(1) lint/parse** first — cheap static quality check (well-formedness, balanced tags, CSP-compatibility); **(2) real headless render** — the genuine verification, executed in **isolation** (a sandboxed render worker / the same sandbox+separate-origin isolation as preview — *never* a privileged server-side render of untrusted HTML, per Part B).
- **Render is a *feedback loop*, not just a gate:** the headless render's **result/errors feed back to the model so it can iterate and fix its own mistakes** (like a coding agent running the build and repairing). So verification *drives* the C4-V retry/self-repair loop (items 4, 8) — not merely a pass/fail at the end. Gating version creation is the *final* step; the render signal is consumed *throughout* iteration.
- Answers F25's two unknowns: **(a)** pipeline lives in the generation service; **(b)** the render-check runs in sandbox isolation, reusing the preview isolation, so untrusted HTML is never executed with privilege.

**Bonus — future enhancement (user, 2026-06-08): guest-agent artefact publishing via MCP.** An alternative implementation path for **guest agents** (external/third-party agents — e.g. a user's own Claude Code via Channels/Remote Control, per `ai-agents` H3/Mode-2) to **publish artefacts via an MCP server/tool** rather than the in-product C1 specialist. Lets a BYO/guest agent contribute artefacts through a published-tool interface (gated by the same RBAC/trust-tier + content-security as everything else). Added to the **future-enhancements list**; ties `ai-agents` (guest/Mode-2 agents, MCP) + `access-control`.

**Open threads for Part C:** the C1 specialist's relationship to the other agent roles; the generated-output → **editable-committable-artefact handoff** (where does a fresh generation land — a new branch/worktree? straight into the room? as a proposed/pending artefact?); template model (internal vs first-class vs project-defined); and the **from-what** question (generate from a prompt / a discussion thread / a comment / an existing artefact).

### C5 — creation, versioning & publishing model (user, 2026-06-08; the Part-C synthesis)

**The one-sentence model (user):** *artefact versions are **single-player (agent) edits to a "document," initiated from multiplayer steers, born from any source.*** This crystallises everything: the *editing* is single-player (the agent, sole writer); the *initiation/steering* is multiplayer (comments from multiple users via the open window); the *origin* is any source.

- **Born anywhere → lands as a new version.** Generation from a **prompt / discussion thread / comment / existing artefact** all resolve the same way: produce a **new version of the artefact**. No separate draft/proposal substrate — it's just version *n* (direct-apply-then-review; rollback covers "didn't want it"). The "from a discussion thread" path is the most epic-aligned (align in conversation → produce the artefact).
- **v1 generation mechanism = model-chooses-intent + host-picks-mechanism-by-size** (corrected 2026-06-08 — *size is human-steered, not assumed-small*): whole-rewrite for small artefacts, targeted-edit/fast-apply for large, with the C4-V verify/apply layer beneath across all sizes. (The earlier "whole-rewrite default because small" was retracted — see C4-reliability correction.)

**Versioning & storage — RESOLVED: same CRDT substrate, different *usage*; versions checkpoint to git (user, 2026-06-08; resolves review F23, F27; *supersedes my earlier "server-side blob store, not a Y.Doc" framing*).**

The reviewer (F23) caught that "server-side version store, neither CRDT nor git" invented an unlocated third substrate and outgrew Part A's agnostic-substrate premise. User's better answer — *"this replaces my previous thoughts":*

- **The artefact has its own document in the CRDT storage.** It **is** a CRDT doc — so the **agnostic-substrate premise HOLDS** (one core; no invented third store). This **retracts** the earlier "an HTML artefact is *not* a `Y.Doc`" claim (C4) and the "server-side blob history" claim (old C5).
- **Same underlying CRDT mechanism, used two ways** (the crux):
  - **Multiplayer prose docs:** edits are **a few characters at a time, from several sources** (fine-grained concurrent character merge — classic CRDT multiplayer).
  - **Artefacts:** edits are **a version at a time — whole-doc replace, or an inline edit — predominantly from one source (the agent).**
  - So **single-writer is a *usage pattern*, not a separate substrate**: the agent writes the artefact's CRDT doc version-at-a-time; the *storage* is the shared CRDT. (Resolves F27: mode-2 human source-editing and agent generation are **the same CRDT doc** — one storage representation, not two. A human mode-2 edit is just the CRDT used in "few-chars" mode on that doc; the standard human+agent CRDT case if it ever overlaps.)
- **Versions persist via git** — happy with them in **local git** (the room/worktree's local repo), with **`versioning-and-git`'s compression rules applied when committing to remote** (many local versions → compressed/squashed to published finals on push). So **"a version" = a git checkpoint of the artefact's CRDT doc**, riding the *same* CRDT→git checkpoint mechanism as everything else — the agent just produces whole-version checkpoints rather than humans producing debounced character-edit checkpoints.
- **Publishing:** the **current version is pushed as the final** on a deliberate publish; full version history is **local-git** (optionally archived to remote per the compression/retention rules). **Resolves F16** without inventing a boundary: generation = a local-git checkpoint; publish = the remote commit (compressed).

**Plus a third storage *role* — blob hosting for serving/rendering (user, 2026-06-08).** Beyond the source-of-truth (CRDT) and the version-history (git), the artefact bytes **need to be hosted as blobs to be served/rendered** — a distinct job:
- **Why:** the **separate-origin mount** (the grow-out, the `claudeusercontent.com` model) serves the artefact from a real URL on the artefact origin → the bytes must be **hosted as a blob at a URL**. (The srcdoc v1 mount injects the source inline, so blob-hosting is lighter there — but published/served artefacts and the **comment snapshots** are blobs too.)
- **What it stores:** rendered/served artefact bytes + snapshots (the snapshot store at `(artefact, version)` is exactly this) — an **object/blob store / CDN**.
- **Not a competing source of truth:** the blob is a **serving derivative**, (re)derivable from the CRDT source + a build/render step. The history-of-record stays CRDT-doc + git; the blob store is the *delivery* layer.

**Net — three storage roles, three jobs, no contradiction:**
1. **CRDT doc** — live editable **source of truth** (one substrate; agnostic-substrate restored).
2. **Git** — **version history** (local checkpoints, one per generation) + **publish** (remote, compressed/squashed per `versioning-and-git`).
3. **Blob/object store (CDN)** — **hosting bytes for serving/rendering** (separate-origin mount + snapshots); a derivable delivery layer, not a record.

The difference between prose and artefacts is *how the CRDT is written* (char-at-a-time vs version-at-a-time), not *where it's stored*; the blob layer is shared delivery infrastructure either way.

**Net Part-C spine:** a **specialist agent** (C1), invoked via **@mention / on-artefact pins** (+ *inferred*, owned by `conversation-intelligence`) (C2), generates artefacts **from any source** into **versions of the artefact's own CRDT doc, checkpointed to git** (C5), iterating as **single-writer (usage-pattern) whole-or-targeted edits** under a **permissive model-chooses-scope prompt + apply-validate-retry layer** (C4), steered by a **multiplayer open comment window** with **agent-author / owner-accountable** attribution (C4/F17); **design-system templating** is the deferred customisation grow-out (C3); git sees **deliberate publishes** (current=final, compressed), with **opt-in history archival** (C5). Three storage roles: **CRDT doc** (source of truth) / **git** (version history + publish) / **blob-CDN** (serving + snapshots).

---

## Cross-topic ties

- **`document-editing`** — owns the shared substrate (CRDT/worktree/git) + the markdown/code editing surfaces this topic orchestrates between.
- **`ai-agents`** — agents *produce* artefacts (Part C) and their output is untrusted input (Part B); the orchestrator's "build a prototype" is a generated live-HTML artefact.
- **`versioning-and-git`** — generated/edited artefacts are what gets committed; sanitise-on-render keeps stored source clean.
- **`access-control`** — author trust tiers (human / agent / proxy) feed the content-security boundary.
- **Comment-subsystem reconciliation (review F3) — epic-integration open.** Three comment-anchoring families now exist across the epic: **prose live-follow** (CRDT fuzzy anchors, `document-editing`), **review-on-commit** (git line + commit-sha, `document-editing`), and **mode-3 `(version, DOM)` snapshot anchors** (this topic). Each is individually reasoned; they've **never been laid side-by-side as one comment subsystem**. Whether they share a store/model or stay three families is a **discussion/spec-phase integration question**, not artefacts-research's to settle alone. Flagged for cross-topic integration.

---

## Open questions (consolidated)

**Types & modes:**
1. ~~How are **modes** modelled — explicit toggle, inferred from type, or per-project default? Can a project mix modes?~~ **Resolved (2026-06-07):** three modes (markdown/Tiptap, code/CodeMirror, html-artefact/custom-with-commenting); **inferred from type, user-overridable**; `type → {default, allowed modes}`, no heavyweight mode object. Residual sub-questions: ~~(a) mode-3 comment anchoring — source vs rendered-DOM~~ **resolved → `(DOM element, version)` pair mapped to source** (creates reproducible-render + cross-sandbox-bridge requirements; see Part A); (b) override freeform vs per-type allowed set; (c) what counts as a pinnable "version" — lean: committed/saved versions.
2. ~~**Type detection** — extension, content sniffing, or explicit declaration?~~ **Resolved (2026-06-07):** declared-on-generation (agent knows what it made), extension-on-import (`.ext`, no content-sniffing in v1), Q1 override as backstop for the ambiguous `.html` case.
3. ~~How far does **live-artefact interactivity** go in v1~~ **Resolved:** single self-contained HTML file, **static OR interactive** (JS) both in v1.
4. ~~**"Custom editing interfaces"** (artefact writes back to workspace data)~~ **Deferred (future enhancement)** — loved; needs data-binding + permission model when picked up. Documented in Part A.
5. ~~**External resources** in artefacts~~ **Resolved:** self-contained + **vetted allowlist in the v1 floor** (Claude model); future options (configurable/per-project allowlist, SRI, snapshot-deps-into-version, trust-tier-gated open egress, workspace-API fetch) documented + deferred.
6. ~~Can **rich-text and code surfaces coexist** (markdown with embedded live-HTML)?~~ **Deferred (future enhancement)** — embeds would be **static HTML only** (no executing sandbox inside a prose doc). Documented in Part A.

**Content security:**
7. ~~Sanitise-on-render vs on-store~~ **Resolved:** sanitise **on render** (store raw — git fidelity, sanitiser evolution, multi-surface). Plus resolved: **isolation vs sanitisation split by artefact-nature** — DOMPurify owns inert artefacts; live JS artefacts contained by sandbox+CSP-egress+separate-origin (option (b)).
8. ~~The concrete stack — which layers are v1~~ **Resolved as staged floor→grow-out** (folded from scratch, review F7): floor = markdown-no-raw-HTML + DOMPurify + Mermaid-strict + strict-CSP + store-raw/render-sanitise; grow = separate-origin-iframe + Trusted Types + Mermaid-sandbox + CVE-pinning. **Residual:** the *concrete CSP directive + sandbox-flag set* for the live-artefact frame (user wants to explore; deep-dive candidate).
9. How does the trust tier of the author (human / agent / proxy) change the rendering/sanitisation policy? **(still open — review F5; inputs now exist in `document-editing` RBAC + `ai-agents` H6 agent tiers; uniform-strict vs differentiated render path undecided.)**

**Newly surfaced (from review / deep-dive, 2026-06-07):**
10. **Render-surface enumeration** (review F6) — sanitise-on-render only holds if *every* surface enforces it: web DOM, VSCode webview, exports/PDF, email, API consumers reading git. A missed surface is a hole; centralise the render-sanitiser.
11. **VSCode webview as a second render surface** (review F4) — its own CSP/nonce/`asWebviewUri`/`localResourceRoots`; does mode-3 (iframe-in-webview) + the postMessage bridge even survive that nesting? Shared sanitiser package across browser + extension?
12. **Concrete live-artefact CSP/sandbox spec** (deep-dive-002 open) — `connect-src` egress policy, nonce vs `'unsafe-inline'`-in-isolation, Permissions-Policy (WebRTC), token-stamping render-prep ownership.
13. **Snapshot capture fidelity** (review F18; **Tier-C / deferred**) — `outerHTML` alone doesn't capture form/input state, canvas pixels, shadow DOM, or scroll; and **JS-generated elements can't carry build-time tokens**, so for runtime-built DOM the snapshot may have nothing to highlight against. For *interactive* artefacts, faithful "what the commenter saw" may need a screenshot or a richer capture — only matters at **Tier C (collaborative saved pins)**, which is post-v1; flagged so Tier-C design opens it deliberately.
14. ~~**External allowlist curation/ownership** (review F19)~~ **Resolved (2026-06-08):** **v1 = developer-owned** global allowlist (we curate it; bounds what the C1 agent can emit — the agent is *told* the allowed set). **Grow-out = configurable as part of the design system** — the **model may propose** allowlist additions, **gated by human permission** (propose-approve), and **design-system editing is gated by RBAC** for the human (ties `access-control`). So the allowlist's home is the design system; its mutation is model-proposes/human-approves under RBAC. (CVE-treadmill concern F8 still applies to whatever's on the list.)

**Resolved/carried from review set 003:** F15/F16/F21 (single-writer + generation-as-unit + server-versioning — see C4/C5); F17 (gate/attribution — see C4); F20 (generation-determinism dissolved by targeted-edit + apply-layer — see C4/deep-dive-004). **F22** (per-artefact vs session-scope agent rule) — **resolved-for-artefacts** (agent sole writer per artefact; parallel artefacts independent) with the *topology* (one orchestrator vs per-agent) carried to `ai-agents` N6 as a cross-topic open, already noted under Part A concurrency.

**Generation (Part C — now researched, 2026-06-08):**
- ~~Generation triggers and the templates/scaffolding model.~~ **Resolved:** triggers = @mention + on-artefact pins (explicit, this topic) + *inferred* (→ `conversation-intelligence`, F26); templates = optional user-created **design system** (C3, future enhancement).
- ~~The generated-output → editable-committable-artefact handoff pipeline.~~ **Resolved:** born-anywhere → **new version of the artefact's CRDT doc**, direct-apply-then-review, git-checkpoint per generation, deliberate publish (C5). Verification/apply layer in the generation service (C4-V/F25).
- **Carried (discussion/spec or cross-topic):** custom-editing-interfaces (Q4, deferred); design-system templating + allowlist-config (C3/F19, future); the C1-specialist **v1-timing** vs `ai-agents` rollout (F24, cross-topic); guest-agent **MCP-publish** (future); the **"library of artefacts"** concept (F26 step 2, forward).
