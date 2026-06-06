# Knowledge Bases — Research Findings

Topic: **knowledge-bases** — Projects and knowledge bases with an AI agent researching and co-curating them.
Epic: collaborate (a collaborative product-development workspace)
Date: 2026-06-06

---

## Overview

The "collaborate" epic needs a knowledge-base construct that a team and an AI
agent co-own. Three reference models converge on the same shape but emphasise
different things:

- **Obsidian** — the *storage and graph substrate*: plain-text markdown,
  `[[wikilinks]]`, automatic backlinks, a knowledge graph, local-first. Strong on
  ownership, portability and linking; weak on multiplayer and active curation.
- **The Karpathy "LLM wiki"** — the *AI co-curation pattern*: an LLM agent owns a
  `wiki/` layer derived from an immutable `raw/` source layer, driven by a schema
  file, via ingest/query/lint operations. This is the most directly relevant
  reference because it is precisely "an AI agent researching and co-curating a
  knowledge base."
- **Maggie Appleton's digital gardens + "zero alignment"** — the *philosophy and
  the product rationale*: knowledge organised by topology not timeline, grown
  continuously and imperfectly in public; and, separately, the argument that in an
  agentic world the bottleneck is *shared context and alignment*, not
  implementation — which is the reason a collaborative knowledge base matters at
  all.

The strongest synthesis for this product: **markdown + wikilinks as the
substrate (Obsidian model), the ingest/query/lint agent loop as the co-curation
engine (Karpathy model), digital-garden conventions for human-facing UX
(seedling/budding/evergreen maturity, topology over timeline), and "shared
context for alignment" as the core job-to-be-done (Appleton).** Projects and
knowledge bases should be modelled as *distinct but linked* constructs: a project
is time-bound, goal-oriented and has a lifecycle; a knowledge base is durable,
topic-organised and accretes.

---

## Reference models

### A. The Obsidian model

**What it is.** Obsidian is a local-first note app where every note is a plain
markdown file in a "vault" on disk. Notes are connected with `[[wikilinks]]`;
each wikilink automatically registers a **backlink** on the target note the moment
you type it, creating bidirectional links with no extra work. The **Graph View**
visualises the resulting network of notes. There is no proprietary format — the
vault is just files and folders.

**Product/commercial model.** Free for personal use; paid add-ons for Sync
(end-to-end-encrypted multi-device sync with versioning), Publish (selective
publishing to the web), and commercial licences. Crucially, the core data model
is open — your knowledge is portable.

**What's good about it as a product model**
- **Durable, portable, ownable.** Plain markdown + git means no lock-in, trivial
  diffing/versioning, and the data outlives any single tool. This directly serves
  Appleton's "independent ownership" pattern.
- **Wikilinks + automatic backlinks** are a low-friction way to build structure
  incrementally; structure emerges from linking rather than being imposed up front.
- **Graph as a navigation and discovery surface**, not just decoration —
  orphan-note detection, link density, and clustering all fall out of it.
- **LLM-friendly.** The same markdown-and-wikilinks substrate is exactly what the
  Karpathy pattern writes into; multiple write-ups describe visualising an LLM
  wiki *in Obsidian's graph view*. The substrate is shared between human and agent.

**What's bad / limitations as a product model**
- **Single-player by default.** Local-first files make real-time multiplayer and
  shared editing hard — the opposite of what "collaborate" needs. (Sync is
  device-sync, not multiplayer co-editing.)
- **Graph view is famously pretty-but-shallow** — at scale it becomes a hairball
  and is rarely the primary way people actually navigate. Treat the graph as a
  secondary/insight surface, not the main UI.
- **No built-in curation/governance.** Obsidian gives you links, not freshness,
  ownership, review, or dedup. "Orphan notes" pile up (a common complaint) — the
  app does nothing to keep the base healthy. That gap is exactly what the AI agent
  is for.
- **Manual.** All linking and maintenance is human labour unless you add
  plugins/agents on top.

**Takeaway:** adopt the *data model* (markdown files, `[[wikilinks]]`, backlinks,
graph) and the *ownership ethos*; do **not** adopt local-first single-player as
the collaboration model. The substrate is right; the multiplayer and curation
layers must be added.

### B. The Karpathy "LLM wiki"

**What it refers to.** In early April 2026 Andrej Karpathy posted on X (the post
went viral, ~16M views) describing a shift from using LLMs to *write code* toward
using them to *build and maintain personal knowledge bases* for research topics.
He followed up with a GitHub gist ("llm-wiki",
`gist.github.com/karpathy/442a6bf555914893e9891c11519de94f`) laying out the full
architecture as an "idea file" meant to be pasted into an LLM agent so it builds
the system for you. The pattern spawned a wave of tutorials and is explicitly
framed as **"beyond RAG."** (Note: ecosystem reports of "100 articles / 400k
words" and "2,188 documents" are third-party tutorial claims, not Karpathy's own
figures — treat as illustrative.)

**Three-layer architecture**
1. `raw/` — **immutable** source material (papers, articles, repos, datasets,
   images). The LLM reads but never modifies it; it is the source of truth /
   verification baseline.
2. `wiki/` — **LLM-owned** markdown: `concepts/`, `entities/`, `sources/`,
   `comparisons/`, plus an evolving `index.md` and append-only `log.md`. The agent
   creates pages, updates them as new sources arrive, maintains cross-references
   via `[[wikilinks]]`, and flags contradictions. Karpathy: *"The LLM writes and
   maintains all of the data of the wiki. I rarely touch it directly."*
3. `CLAUDE.md` (or `AGENTS.md`) — the **schema / instruction file** defining
   structure, naming conventions, when/how to update cross-references,
   contradiction protocols, and the ingest/query/lint workflows. It is
   *co-evolved* — refined over time per domain.

**Key files**
- `index.md` — content catalogue by category, one-line summary per page, updated
  on **every** operation.
- `log.md` — append-only chronological record with parseable prefixes, e.g.
  `## [2026-04-02] ingest | Title`.
- Page frontmatter (YAML), per tutorials reconstructing the schema:
  `title`, `type` (concept | entity | source-summary | comparison),
  `sources` (paths into `raw/`), `related` (`[[wikilinks]]`),
  `created`/`updated`, `confidence` (high | medium | low).

**The three operations (the agent loop)**
- **Ingest** — process new sources one at a time: read, discuss takeaways, write a
  source-summary page, create/update concept and entity pages, wire up wikilinks,
  update `index.md`, append to `log.md`. A single source may touch **10–15** wiki
  pages (cascading updates).
- **Query** — navigate via `index.md`, read relevant pages, synthesise an answer
  with `[[wikilink]]` citations; **valuable answers are promoted to permanent wiki
  pages** rather than lost in chat history.
- **Lint** — periodic health check: detect **contradictions**, **stale claims**
  superseded by newer sources, **orphan pages**, **missing cross-references**, and
  **research gaps**. This is the maintenance/QA pass.

**Why it differs from RAG (and when each wins)**
- RAG is *stateless per query*: it re-derives an answer from chunks every time,
  needs a vector DB + embedding pipeline, and discovers connections ad hoc.
- The LLM wiki is *stateful and compounding*: *"Cross-references are already
  there. Contradictions have already been flagged. Synthesis already reflects
  everything you've read."* Knowledge is **compiled once and kept current**; needs
  only markdown files + git.
- Tradeoff (per the ecosystem write-ups): the wiki pattern scales to roughly
  **~100–200 sources**; RAG scales to millions. So the wiki is ideal for a
  *focused, curated topic*; RAG/GraphRAG is for *large-corpus retrieval*. They are
  complementary, not mutually exclusive.

**Takeaway:** this is the closest existing pattern to the epic's brief. Adopt the
raw/wiki/schema split, the ingest/query/lint loop, and the "promote answers to
pages" behaviour. The main risk is the scaling ceiling — see Recommended direction.

### C. Maggie Appleton — digital gardens + "zero alignment"

Two distinct pieces of her work are relevant.

**(1) Digital gardens / tools-for-thought (ethos & UX).**
Appleton popularised the "digital garden": *"richly linked landscapes that grow
slowly over time,"* contrasted with the **stream** (chronological,
algorithm-filtered feeds that *"only surface the Zeitgeisty ideas of the last 24
hours"*). Her six garden patterns map cleanly onto product principles:
1. **Topography over timelines** — organise by contextual/associative links, not
   publish date; multiple entry points, no prescribed path.
2. **Continuous growth** — content is perpetually editable; "small amounts of work
   over time," not finished artifacts.
3. **Imperfection / learning in public** — explicit maturity stages
   (**seedling → budding → evergreen**) so readers know how settled a note is.
4. **Playful, personal, experimental** — reflect the author's thinking, not a
   rigid template.
5. **Intercropping / content diversity** — mix prose, diagrams, code, sketches,
   media.
6. **Independent ownership** — live on the open web / under your control, not on a
   walled platform.

For the product, the load-bearing ideas are **maturity status as a first-class
field** and **topology-over-timeline navigation** — both directly applicable to an
AI-curated base where freshly-ingested material is "seedling" and human-reviewed
synthesis is "evergreen."

**(2) "One Developer, Two Dozen Agents, Zero Alignment"
(`maggieappleton.com/zero-alignment`).**
This is the strategic rationale for the whole epic. Her argument (she is a staff
research engineer at GitHub Next, presenting their prototype "Ace"):
- The lone-dev-commanding-a-fleet-of-agents fantasy is wrong; software is
  inherently collaborative.
- Implementation is now cheap and fast, so *"Agreeing on what to build is the new
  bottleneck… The hard question is no longer how to build it. It's should we build
  it."*
- Agentic speed has removed the natural sync checkpoints: *"The time between
  logging an issue and an agent opening a PR for it is now only a few minutes.
  Code is so cheap we don't properly stop to think,"* producing wasted effort,
  duplication and **coordination debt**.
- The crux for knowledge bases: *"Most of the context you need for alignment isn't
  in the codebase. It's in people's heads."* Business decisions, product vision,
  user research, org history — this must be *"shared early and naturally, without
  adding process."*
- Ace is framed as a **multiplayer workspace** (chat + agents + cloud terminals +
  shared repos) that lets teams *"think rigorously together about hard problems"*
  before building.

**Takeaway:** the knowledge base is not a filing cabinet; it is the **shared
context layer that creates alignment**. Its primary product value is reducing
coordination debt across humans and agents — not just storing notes. Capture must
be *low-friction and natural* ("without adding process"), which argues for the AI
agent doing the curation labour.

---

## AI co-curation architecture

A concrete architecture for an agent that researches and co-curates a base,
synthesising the Karpathy loop with current (2025–26) agent-KB guidance.

**1. Layered storage**
- `raw/` (immutable sources) + object store for large/binary assets. Never
  mutated; every derived claim traces back here (provenance/verification).
- `wiki/` (agent-owned markdown, wikilinked) as the human- and agent-readable
  synthesis layer.
- *Optional* vector index over `raw/` + `wiki/` for similarity search and dedup —
  a **hybrid**: the wiki is the compiled knowledge; the vector index is a retrieval
  accelerator, not the source of truth.

**2. Extraction / ingestion**
- Process sources one at a time. Extract entities, concepts, claims, and
  relationships. The InfoWorld guidance: make **explicit connections between data**
  rather than storing raw chunks (e.g. an SLA with its conditions, not an isolated
  sentence). This is the markdown-page + wikilink equivalent of building a graph.

**3. Entity / topic linking**
- Resolve extracted entities against existing pages (entity resolution /
  canonicalisation) before creating new ones; otherwise the base fragments into
  near-duplicate pages. Use embedding similarity + name matching to propose a
  match, then either auto-merge above a threshold or queue for human confirmation.

**4. Dedup**
- On ingest, check candidate new pages against existing ones via vector similarity
  and title/alias matching. The `lint` pass also sweeps for duplicates and orphan
  pages. Dedup is the single most important hygiene function as the base grows.

**5. Freshness / staleness** *(the "silent killer")*
- Multiple practitioners name freshness as the dominant challenge: *"maintaining
  the quality and freshness of the data"*; stale shared understanding becomes
  *"shared misconception."*
- Mechanisms: `updated` timestamps + `confidence` in frontmatter; `lint` flags
  "stale claims superseded by newer sources"; superseded claims are linked to the
  newer source rather than silently overwritten (auditability); optionally a TTL /
  "needs re-verification" status per claim type.

**6. Human-in-the-loop curation**
- Humans **decide what enters** `raw/` (curation of inputs) and **review
  promotions** to "evergreen." The agent does the bookkeeping at near-zero marginal
  cost. Surface a review queue for: contradictions found by lint, proposed
  merges/dedup, and low-confidence claims. Maturity status (seedling/budding/
  evergreen) is the handle for the review workflow.

**7. Knowledge graph vs flat notes vs RAG — pick per job**
- **Flat notes + wikilinks (Obsidian/Karpathy):** best default for a *focused,
  curated* base (~hundreds of sources). Human-readable, git-diffable, low infra,
  agent-maintainable. Connections are explicit and pre-built.
- **Property/knowledge graph (GraphRAG):** add when you need multi-hop reasoning,
  relationship queries, or large-corpus traversal ("how knowledge relates to
  other knowledge"). Heavier infra (graph DB), harder for humans to edit directly.
- **Vector RAG:** add for large/unstructured corpora and fuzzy similarity recall;
  weak at relationships and stateless per query.
- **Recommendation:** start flat-notes-plus-wikilinks (the wiki *is* a lightweight
  graph, since backlinks = edges), layer a vector index for dedup/recall, and only
  escalate to a formal graph DB if multi-hop reasoning becomes a real requirement.

**8. The maintenance loop**
- Schedule/trigger `lint` (on ingest cascade + periodically). Treat the agent as a
  background co-curator that keeps `index.md` current, prunes orphans, surfaces
  contradictions, and flags gaps — i.e. it does the work Obsidian leaves to the
  human.

---

## Projects vs knowledge bases

These should be **distinct first-class constructs that link to each other.**

| Dimension | Project | Knowledge base |
|---|---|---|
| Time | Time-bound; has a lifecycle (start → ship → archive) | Durable; accretes indefinitely |
| Organising principle | Goal / deliverable / milestones | Topic / topology / associative links |
| Primary content | Tasks, decisions, PRs, discussions, status | Concepts, entities, source summaries, syntheses |
| Lifecycle of content | Items resolve and close | Pages mature (seedling → evergreen) and stay live |
| Governance | Project owner, sprint cadence | Curation/freshness ownership, review queue |
| Agent role | Implementer / coordinator | Researcher / co-curator |

Industry practice (Notion, Confluence) blurs these because flexible tools *can*
serve both, but the warning is consistent: **without a distinction you get
chaos** — "outdated policies sit alongside current ones and no one knows which
version to trust." The wiki-vs-knowledge-base literature stresses **governance and
ownership** as the dividing line: operational/working docs (project) vs. curated,
reviewed, long-term knowledge (knowledge base).

**Recommended relationship for "collaborate":**
- A **project** generates knowledge (decisions, research, user findings) that
  should be **promoted into the knowledge base** when it becomes durable — this is
  the Karpathy "promote a valuable answer to a permanent page" behaviour applied at
  the project→KB boundary, and it operationalises Appleton's "shared context isn't
  in the codebase, it's in people's heads."
- A **knowledge base** feeds projects with grounded context (the agent retrieves
  evergreen pages to answer "should we build this?").
- Model the link explicitly: pages cite the project/decision that produced them;
  projects reference the KB pages that informed them. Provenance flows both ways.
- The KB is **cross-project / workspace-scoped**; projects are scoped instances.
  One KB, many projects.

---

## Recommended direction

1. **Substrate = markdown files + `[[wikilinks]]` + automatic backlinks** (Obsidian
   data model), versioned in git. Plain-text, portable, human- and agent-editable,
   diffable. Graph view as a secondary insight surface, not the primary UI.
2. **Co-curation engine = the Karpathy ingest/query/lint loop** with the
   raw/wiki/schema three-layer split. The agent owns `wiki/`; humans own what
   enters `raw/` and what gets promoted to evergreen.
3. **Human UX = digital-garden conventions:** maturity status
   (seedling/budding/evergreen) as a first-class field, topology-over-timeline
   navigation, learning-in-public framing. Maturity status doubles as the review-
   workflow handle.
4. **Multiplayer from day one** (the gap in Obsidian and the whole point of "zero
   alignment"): shared, real-time, with the agent as a participant. This is what
   distinguishes "collaborate" from a personal second brain.
5. **Hybrid retrieval:** flat wikilinked notes as the compiled truth; a vector
   index layered on for dedup, similarity recall, and entity resolution; defer a
   formal graph DB until multi-hop reasoning is a proven need.
6. **Projects and KBs as distinct, bidirectionally-linked constructs** with an
   explicit promotion flow project → KB and grounding flow KB → project.
7. **Frame the value as alignment/shared-context** (Appleton), not storage — the
   KB exists to reduce coordination debt across humans and agents.

---

## Key decisions & risks

**Decisions**
- **Storage format:** markdown-on-disk/git vs database-backed documents. Markdown
  buys portability, diffability and agent-friendliness; a DB buys multiplayer,
  query and access-control. *Likely answer:* markdown as canonical content +
  database/index for collaboration metadata, links, and search. Resolve this early
  — it's load-bearing.
- **Who owns the wiki layer:** strictly agent-owned (Karpathy purity) vs.
  freely co-edited by humans. Co-editing is more collaborative but breaks the
  agent's invariants and complicates dedup/lint. *Likely answer:* agent-owned with
  human edits captured as reviewed suggestions/diffs.
- **Graph vs notes vs RAG depth:** start flat; gate any graph-DB investment behind
  a demonstrated multi-hop requirement.
- **Promotion model:** automatic vs human-gated promotion from project/chat into
  the KB. Human-gated for evergreen; agent can auto-create seedlings.

**Risks**
- **Scaling ceiling (~100–200 sources).** The Karpathy pattern degrades as the
  base grows (full-rewrite cascades, context limits). Per-topic/per-KB partitioning
  and incremental updates are needed to push past this.
- **Freshness / "silent killer."** Stale, confidently-stated knowledge is worse
  than no knowledge ("shared misconception"). Requires active staleness flagging,
  supersession links, and re-verification — not just timestamps.
- **Dedup / fragmentation.** Without strong entity resolution the base splinters
  into near-duplicate pages and link rot. This is the top hygiene risk.
- **Hallucination / unsourced synthesis.** Every claim must trace to `raw/`;
  enforce provenance and surface `confidence`. The immutable raw layer is the
  guardrail.
- **Agent vs human edit conflicts** in a multiplayer setting (the gap Obsidian
  doesn't solve) — needs a real concurrency/merge model (CRDT or operational
  transform) plus an agent-suggestion review flow.
- **Graph-as-hairball.** Don't over-invest in graph visualisation; it rarely
  becomes the real navigation surface at scale.
- **Project/KB boundary erosion** — the Notion/Confluence failure mode where
  everything becomes an ungoverned wiki; enforce the distinction and ownership.

---

## Open questions

1. **Single shared KB per workspace, or one per project that can be promoted to a
   shared KB?** What is the partitioning unit that also addresses the scaling
   ceiling (per-topic? per-team?)?
2. **What exactly triggers ingest and lint?** On every message? On source upload?
   Scheduled? Agent-judged? What's the cost/latency budget for cascading 10–15-page
   updates in a multiplayer setting?
3. **Concurrency model for agent + multiple humans editing the same page** — CRDT,
   OT, or agent-only-writes-with-human-suggestions?
4. **Canonical store:** files-in-git vs database vs both — and how do we keep them
   in sync without drift?
5. **How is "evergreen"/review approval represented and enforced** — per page, per
   claim, with what permissions and audit trail?
6. **Where does the agent's research come from** beyond user-supplied `raw/`?
   Autonomous web research into `raw/` (provenance, trust, and licensing
   implications)?
7. **How do we measure KB health and alignment value** — orphan rate, staleness
   rate, dedup rate, contradiction count, and a downstream "did the KB reduce
   duplicated/misaligned work" metric?
8. **Promotion mechanics** at the project→KB boundary: what's the UX, who approves,
   and how is provenance recorded both ways?

---

## Sources

- Karpathy "llm-wiki" gist — https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- "How to Build Karpathy's LLM Wiki: The Complete Guide" (Starmorph) — https://blog.starmorph.com/blog/karpathy-llm-wiki-knowledge-base-guide
- "Beyond RAG: How Andrej Karpathy's LLM Wiki Pattern Builds Knowledge That Actually Compounds" (Level Up Coding) — https://levelup.gitconnected.com/beyond-rag-how-andrej-karpathys-llm-wiki-pattern-builds-knowledge-that-actually-compounds-31a08528665e
- "Andrej Karpathy's LLM Wiki: Create your own knowledge base" (Urvil Joshi, Medium) — https://medium.com/@urvvil08/andrej-karpathys-llm-wiki-create-your-own-knowledge-base-8779014accd5
- "Visualising an LLM Wiki in Obsidian" (Ken Moriwaki, Medium) — https://medium.com/@ken.moriwaki/visualising-an-llm-wiki-in-obsidian-0e9ec9a4fb04
- Maggie Appleton, "One Developer, Two Dozen Agents, Zero Alignment" — https://maggieappleton.com/zero-alignment
- Maggie Appleton, "A Brief History & Ethos of the Digital Garden" — https://maggieappleton.com/garden-history
- Maggie Appleton, garden / tools-for-thought — https://maggieappleton.com/garden/ and https://maggieappleton.com/topics/tools-for-thought
- "A Guide to Obsidian: Local, Markdown-Powered Networked Notes" (SitePoint) — https://www.sitepoint.com/obsidian-beginner-guide/
- "Obsidian Linking: The Complete Guide" (Obsibrain) — https://www.obsibrain.com/blog/obsidian-linking-the-complete-guide-to-connecting-your-notes
- Obsidian Help — Internal Links and Graph View (DeepWiki) — https://deepwiki.com/obsidianmd/obsidian-help/4.2-internal-links-and-graph-view
- "Anatomy of an AI agent knowledge base" (InfoWorld) — https://www.infoworld.com/article/4091400/anatomy-of-an-ai-agent-knowledge-base.html
- "From RAG to Knowledge Graphs: Why the Agent Era Is Redefining AI Architecture" (DEV) — https://dev.to/sreeni5018/from-rag-to-knowledge-graphs-why-the-agent-era-is-redefining-ai-architecture-3fgc
- "GraphRAG and Agentic Architecture with Neo4j/NeoConverse" — https://neo4j.com/blog/developer/graphrag-and-agentic-architecture-with-neoconverse/
- "The role of knowledge graphs in building agentic AI systems" (ZBrain) — https://zbrain.ai/knowledge-graphs-for-agentic-ai/
- "Wiki vs Knowledge Base: How to Choose the Right System as You Scale" (AllyMatter) — https://allymatter.com/blog/wiki-vs-knowledge-base/
- Notion — "Your connected workspace for wiki, docs & projects" — https://www.notion.com/product/wikis
- "Notion vs Knowledge Base Software: Flexibility vs Focus" — https://knowledge-base.software/comparison/notion/
