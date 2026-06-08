# Research: Access Control

Authentication and authorization across the workspace — per-project RBAC, roles, agent permission tiers, sync/WebSocket auth, and reconciliation with git-host permissions. Surfaced repeatedly during document-editing research as a cross-cutting concern deferred each time; this session explores it on its own.

## Starting Point

What we know so far:
- **Prompted by:** Access control kept surfacing during document-editing research as a cross-cutting concern, deferred each time. It spans multiple topics (document-editing, versioning-and-git, ai-agents, content-security, client-surfaces).
- **Decided so far (start-simple):** The app/project owns its RBAC and is authoritative at the app layer. Git is accessed *through* the app. Host permissions are not mirrored initially.
- **Scope — authentication:** sync/WebSocket connection auth, token issuance/expiry/revocation, the app's integration identity to the git host.
- **Scope — authorization:** the per-project app-owned RBAC role model, project membership, overridable folder access, reconciliation with the git host's native collaborators/teams/branch-protections.
- **Scope — agent slice:** primary edit-capable agent vs read-only/proxy secondary-agent permission tiers and how agents are authorised; plus comment-store permissions.
- **Unexplored:** the concrete role/permission matrix, membership/invitation model, token lifecycle, agent authorization, and product-vs-host reconciliation.
- **Constraints:** none stated.

---
