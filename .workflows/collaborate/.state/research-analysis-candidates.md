---
work_unit: collaborate
analysis: research-analysis
generated: 2026-06-07T00:00:00Z
gate_mode: gated
---

## conversation-intelligence
status: approved
summary: Archiving the conversation corpus and making it computable — map/mine/query/analyse over chat, with dialogue-mapping/IBIS structure and RAG-for-agents
description: |
  The chat research repeatedly and explicitly split out the "conversation-intelligence layer" (Layer B) as its own topic, distinct from the chat substrate itself. Its premise: in a world where code/implementation is cheap, the scarce high-value signal is intent, discussion, and the path to alignment — so the whole conversation corpus is a first-class artefact to be archived and made computable, not throwaway chatter. Two consumers: humans (the how/why behind the what, pulling on unexplored/rejected threads, and an intent↔artefact fidelity check — does the generated doc/PR genuinely capture what we meant?) and agents (a structured, non-linear, non-lossy queryable memory surface that beats feeding a compacted linear transcript — closing Appleton's principle 6, agents synthesising conversation history to surface context/decisions).
  Scope to explore: the four capabilities — query (self-hostable hybrid search: pgvector + BM25/FTS fused via RRF), map (relationship/argumentation graph via Apache AGE in-Postgres or Graphiti temporal-KG on Neo4j), mine (extract decisions, rationale, action items, unresolved threads), analyse (alignment gaps, recurring tensions). The distinctive "map" schema is dialogue mapping / IBIS (issues → positions → arguments; Conklin) — the deliberation structure, not just generic entities. RAG-over-conversation prior art: Mem0 / Letta / Graphiti.
  Maturity roadmap from chat: this is the structured-later Phase 2 — chat ships flat persistence + search now (persist-rich so nothing the structured layer needs is discarded), and this topic builds the extraction/map/mine layer over the already-captured corpus, growing toward the agent as an active participant that maintains the dialogue map. Build-not-buy / self-host posture applies; the chat deep-dive captured candidate tech (pgvector, Apache AGE, Graphiti, GraphRAG extraction, Mem0/Letta) for this topic to evaluate properly. Ties to chat (source), ai-agents (the agent-as-active-participant + RAG consumer), and any knowledge-base capability.
routing: research
source: research-analysis:chat
parent: chat
fanout_offer: marked
