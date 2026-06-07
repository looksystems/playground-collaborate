---
work_unit: collaborate
analysis: research-analysis
generated: 2026-06-07T00:00:00Z
gate_mode: gated
---

## access-control
status: approved
summary: Authentication and authorization across the workspace — per-project RBAC, roles, agent permission tiers, sync/WebSocket auth, and reconciliation with git-host permissions
description: |
  Access control surfaced repeatedly during document-editing research as a cross-cutting concern that was deferred each time it came up, spanning multiple topics. It covers both authentication (who you are — sync/WebSocket connection auth, token issuance/expiry/revocation, the app's integration identity to the git host) and authorization (what you can do — the per-project app-owned RBAC role model, how project membership is granted, how "overridable folder access" is expressed, and how product permissions reconcile with the git host's native collaborators/teams/branch-protections).
  It also owns the agent-side slice: the primary edit-capable agent vs read-only/proxy secondary-agent permission tiers, and how agents are authorised within a project. Comment-store permissions (a viewer who may comment but not edit content) and the content-security boundary intersect here too.
  Decided so far (start-simple): the app/project has its own RBAC, authoritative at the app layer, with git accessed through the app; host permissions are not mirrored initially. Unexplored: the concrete role/permission matrix, membership/invitation model, token lifecycle, agent authorization, and the product-vs-host permission reconciliation strategy. A genuinely cross-cutting topic (document-editing, versioning-and-git, ai-agents, content-security, client-surfaces all touch it).
routing: research
source: research-analysis:document-editing
parent: document-editing
fanout_offer: declined
