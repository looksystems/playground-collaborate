# GitHub ↔ GitLab Parity for a CRDT→Git Sync Backend

Topic: **versioning-and-git** (epic: collaborate)
Date: 2026-06-06
Scope: Can we build a GitLab integration the same way `tkjaer/graft` builds against GitHub — i.e. is GitHub↔GitLab parity good enough that a single host-agnostic "git backend" interface (GitHub adapter + GitLab adapter) is realistic? Covers app/auth model, programmatic commit writes, external-edit webhooks, authorship/attribution, rate limits + self-managed, and where a shared adapter leaks.

---

## 1. Overview

Graft's git seam against GitHub is four primitives: (a) an **install-scoped service identity** (GitHub App → installation access token) to commit on users' behalf; (b) **atomic multi-file commit writes** (Git Data / Contents API); (c) **HMAC-signed push webhooks** to detect external edits and trigger reconciliation; (d) **arbitrary author/committer + `Co-authored-by:`** attribution. GitLab has a genuine equivalent for (b), (c), and (d) — in some respects cleaner than GitHub. The **single material divergence is (a): GitLab has no true "app installation" identity.** Everything else maps well enough that one host-agnostic interface is realistic, with the auth/identity model being the part that leaks into the adapter boundary.

The headline: **a single `GitBackend` interface serving both hosts is realistic for commit-write, webhook, and attribution operations. The auth/onboarding/identity model is genuinely different and cannot be fully hidden behind one interface — it must be modelled as a per-adapter capability.**

---

## 2. App / auth model parity (the main divergence)

GitHub Apps are a first-class **installation identity**: the app authenticates as itself with a signed JWT, then exchanges that for a short-lived (~1 hour) **installation access token** scoped to exactly the repos/orgs where it is installed. The token is tied to the installation, not to any user, and its rate-limit budget scales with installation size. This is purpose-built for multi-tenant SaaS that commits on customers' behalf. ([GitHub: authenticating as an installation](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation), [installation token endpoints](https://docs.github.com/en/rest/authentication/endpoints-available-for-github-app-installation-access-tokens))

GitLab has **no equivalent installation-identity object.** Its building blocks are:

- **OAuth 2.0 applications** — registerable at three ownership levels (**user**, **group** [Group → Settings → Applications], and **instance-wide** [Admin Area → Applications, self-managed only]). The three differ only by *who manages them and permission scope*; functionally they behave the same. Supported flows: Authorization Code, Authorization Code + PKCE, and Device Authorization Grant (17.1+). Crucially, **an OAuth token represents delegated access on behalf of a user** — there is no "act as the app itself, scoped to an install" token. Instance-wide apps can be marked **trusted** to skip the per-user authorization screen. ([GitLab OAuth provider](https://docs.gitlab.com/integration/oauth_provider/), [GitLab OAuth2 API](https://docs.gitlab.com/ee/api/oauth2.html))
- **Project / Group access tokens** — each is backed by an auto-created **bot user**, scoped to that one project/group, with a chosen scope set (`api`, `read_repository`, `write_repository`, etc.) and access level (10 Guest … 50 Owner). Creatable via API (`POST /projects/:id/access_tokens`, `POST /groups/:id/access_tokens`). Bot users **don't consume licensed seats**. This is the closest analogue to a GitHub App installation token — a per-resource service identity — but it must be **provisioned per project/group rather than minted on demand from one app registration**, and the caller needs sufficient existing access to create it. ([Project access tokens API](https://docs.gitlab.com/api/project_access_tokens/), [GitLab token overview](https://docs.gitlab.com/security/tokens/))
- **Personal access tokens** — user-bound, long-lived; the blunt instrument. Inherits creator's permissions.
- **Instance-wide tokens** — no true "instance service token"; only admin-created impersonation tokens for a specific user (self-managed).

### Comparison table

| Concern | GitHub | GitLab |
|---|---|---|
| App registration | GitHub App (one per product) | OAuth application (user / group / instance-wide) |
| Install-scoped service identity | **Yes** — installation access token, ~1h, scoped to installed repos | **No native equivalent**; nearest is per-project/group access token (bot-user backed) |
| Token acts as | The app installation (not a user) | A user (OAuth delegated) **or** a bot user (project/group token) |
| Per-tenant onboarding | User installs the App on chosen repos/org | User authorizes OAuth app **and** a project/group token must be provisioned, or user grants `write_repository` via OAuth |
| Commit attribution of the bot | App acts; commits carry whatever author you set | Bot user is committer; author settable in payload |
| Self-managed support | GitHub Enterprise Server (separate app registration per instance) | Native; instance-wide trusted OAuth apps |
| Rate-limit budget | Scales with installation size | Flat per-user/per-token (see §6) |

**What the divergence means for a multi-tenant SaaS:** with GitHub you get one clean per-tenant credential (the installation token) that is short-lived, auto-scoped, and rate-limit-friendly. With GitLab you must choose between (i) **OAuth-delegated commits** using each user's `write_repository`-scoped token (commits are literally the user's, simplest attribution, but you hold/refresh per-user tokens and inherit their permissions and rate-limit budget), or (ii) **provisioning a project/group access token per tenant repo** to get a stable bot identity (closer to the GitHub App feel, but an extra provisioning step and the token is long(er)-lived rather than minted-on-demand from a JWT). There is **no way to fully replicate "install once, mint scoped short-lived tokens on demand"** on GitLab today.

---

## 3. Commit & file-write APIs

This is where parity is strongest — GitLab's Commits API is arguably **simpler** than GitHub's blob→tree→commit→ref dance.

- **GitLab Commits API** — `POST /projects/:id/repository/commits` creates a commit with **multiple file actions in one atomic request** via an `actions[]` array. Supported actions: **create, update, delete, move, chmod**. You pass `branch`, `commit_message`, and per-action `file_path`/`content` (+ `previous_path` for move, `encoding` for base64). This is a **single-call atomic multi-file commit** — no separate blob/tree/ref steps. ([GitLab Commits API](https://docs.gitlab.com/ee/api/commits.html))
- **Author vs committer:** you can set `author_name` and `author_email` in the payload. **The committer is fixed to the authenticated identity** (the user or bot user behind the token) and is **not settable** via this endpoint — unlike GitHub's Git Data commit API, which lets you set both `author` and `committer` freely. This is a real, if minor, divergence (see §5/§8).
- **Branches API** — `POST /projects/:id/repository/branches` (create from ref), `DELETE` to remove; used to create the draft/workspace branch.
- **Repository Files API** — single-file create/update/delete (`POST/PUT/DELETE /projects/:id/repository/files/:file_path`), the analogue of GitHub's Contents API, for one-file changes.
- **Lower-level building blocks** also exist if needed: GitLab does expose blobs/trees read endpoints, but for *writing* the high-level `commits` actions array is the idiomatic path and avoids GitHub's multi-round-trip Git Data sequence.

**Net:** GitHub needs ~4 calls (blobs → tree with `base_tree` → commit → PATCH ref) for an atomic multi-file commit; GitLab needs **1**. Both achieve atomic multi-file commits with a custom message and author. The adapter's `commit(branch, message, author, fileActions[])` operation maps cleanly to both — GitHub just fans it out internally.

---

## 4. Webhooks & external-edit detection

Graft uses GitHub's HMAC-signed push webhook to detect external edits and trigger the 3-way merge back into the live doc. GitLab has full parity here, and recently closed the signature gap.

- **Push event** — `object_kind: "push"`, `event_name: "push"`, `before`/`after` commit SHAs, `ref` (e.g. `refs/heads/master`), `checkout_sha`, `user_username`/`user_id`, a `commits[]` array, and `total_commits_count`. **Note: when >20 commits are pushed, `commits[]` only contains the newest 20** (use `total_commits_count` and fetch the rest via the Commits API). The `before`/`after`/`ref` triple is exactly what a reconciler needs to compute "what changed externally." ([GitLab webhook events](https://docs.gitlab.com/user/project/integrations/webhook_events/))
- **Verification — two mechanisms:**
  - **Secret token** (legacy): plaintext token echoed in the **`X-Gitlab-Token`** header. GitLab itself flags this as "weaker security guarantees... not recommended for new webhooks."
  - **Signing token** (recommended, the GitHub-HMAC analogue): GitLab computes an **HMAC-SHA256 signature** and sends it in the **`webhook-signature`** header as `v1,{base64_signature}`, signed over `{message_id}.{timestamp}.{body}` (from `webhook-id`, `webhook-timestamp` headers). This is functionally equivalent to GitHub's `X-Hub-Signature-256`, so signature verification can be a shared adapter concern with per-host header names. ([GitLab webhooks](https://docs.gitlab.com/user/project/integrations/webhooks/))
- **Reliability / redelivery** — automatic retries; an **`Idempotency-Key`** header is stable across retries (dedupe on it). Webhooks are **temporarily disabled after 4 consecutive failures** and **permanently disabled after 40**, with manual re-enable via a successful test. Comparable to GitHub's auto-disable behaviour.
- **Push gotcha** — by default GitLab suppresses webhooks for a push touching **>3 branches/tags** ("no webhooks are triggered for the entire push event" when exceeded). Relevant if a sync ever pushes many refs at once.
- **Polling fallback (ETag/`If-None-Match`)** — GitLab **does** implement ETag-based conditional requests / `304 Not Modified`, but it is a **Redis-backed mechanism wired up per-endpoint** (`Gitlab::EtagCaching::Router`) primarily for GitLab's own UI polling, **not a general guarantee across the REST API**, and has had bugs (e.g. artifacts API returning a constant ETag). So a robust polling fallback should **compare branch head SHAs** (`GET /projects/:id/repository/branches/:branch` or `/commits`) rather than rely on REST ETags. GitHub similarly supports conditional requests but the safe cross-host fallback is head-SHA comparison. ([GitLab polling/ETag](https://docs.gitlab.com/development/polling/), [ETag caching issue](https://gitlab.com/gitlab-org/gitlab-foss/-/issues/26926))

**Net:** webhook-driven external-edit detection is at parity. Differences are header names, the `v1,` signature framing, and the 20-commit truncation — all absorbable in the adapter.

---

## 5. Authorship & attribution

Relevant to the human+agent multi-author attribution problem.

- **`author_name` / `author_email`** are first-class on the GitLab Commits API, so you can attribute a commit to an arbitrary human or agent identity. ([Commits API](https://docs.gitlab.com/ee/api/commits.html))
- **`Co-authored-by:` trailers** — these are a **plain git commit-message convention**, not a host feature, so they work identically on GitLab: add one `Co-authored-by: Name <email>` line per co-author at the end of the message, no blank lines between them. Both GitHub and GitLab parse and surface them, attributing the commit to multiple contributors. GitLab additionally exposes a **`%{co_authored_by}` / `co_authored_by` placeholder** for suggestion-commit and squash templates. ([GitHub co-authors](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors), [GitLab co_authored_by placeholder MR](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/148890))
- **Constraint vs GitHub — the committer field.** GitHub's Git Data commit API lets you set **both** `author` *and* `committer` arbitrarily. GitLab's Commits API lets you set the **author only**; the **committer is forced to the authenticated identity** (the OAuth user or the project/group bot user). For the human+agent model this means: the *author* line can carry the originating human/agent, and `Co-authored-by:` can carry the rest, but on GitLab the *committer* will always read as your service/bot identity. That is usually acceptable (it honestly says "the app committed this") but it's a fidelity difference the attribution design must accept.

**Net:** author + co-author attribution is at full parity for the message-level mechanism the epic relies on. Only the committer field is less malleable on GitLab.

---

## 6. Rate limits & self-managed

- **GitLab.com (SaaS)** authenticated API: **2,000 requests/minute** per user; Git-over-HTTPS **10,000/min**; non-API HTTP **1,000/min**; unauthenticated general **500/min** per IP; project raw/commit/file-path endpoints **300/min**. These are **flat per-authenticated-user/token**, not installation-scaled. ([GitLab.com limits](https://docs.gitlab.com/ee/user/gitlab_com/index.html))
- **GitHub** for comparison: **GitHub App installation tokens scale** with installation size (repos + users), starting ~5,000/hr and rising — designed to grow with tenants. OAuth/PAT is a flat 5,000/hr (15,000 GHEC). So GitHub's *App* path scales with tenancy; GitLab's per-user/token budget **does not scale with tenant count** — each tenant's commits draw on that tenant's user/bot budget, which is actually *fine* for a debounced/coarse-commit design (the §3 conclusion in the parent research) but bad for any chatty per-edit pattern.
- **Self-managed GitLab** — rate limits are **admin-configurable and frequently disabled/relaxed** on-prem; there are no fixed cloud caps. This *helps* throughput but introduces variance: the adapter cannot assume a known limit and must read response headers (`RateLimit-*` / `Retry-After`) rather than hard-code a budget. Self-managed also means **older API versions / feature gaps** per instance (e.g. webhook signing-token support, Device grant 17.1+, specific action types) — the adapter should **capability-detect** rather than assume the latest docs apply. GitHub's equivalent is **GitHub Enterprise Server**, which likewise needs a per-instance app registration and may lag the cloud feature set.

**Net:** the limit *shapes* differ (GitHub App scales with tenancy; GitLab is flat-per-user but admin-tunable and often uncapped on-prem). Both demand the same defensive behaviour: coarse/debounced commits + honour rate-limit response headers. Self-managed/Enterprise both require **per-instance base URL + per-instance app/token provisioning + capability detection**.

---

## 7. Host-agnostic adapter assessment — can one interface serve both?

**Yes for the data-plane operations; the auth/identity plane leaks.**

A `GitBackend` interface whose core operations are:

1. `resolveRef(repo, branch) -> headSha` — both: `GET .../commits/{sha}` / branch endpoints.
2. `commit(repo, branch, message, author, fileActions[], baseSha?) -> newSha` — GitHub fans out to blobs/tree/commit/ref; GitLab is one `commits` call with `actions[]`. **Clean.**
3. `createBranch(repo, name, fromSha)` / `deleteBranch` — both have direct ref/branch APIs. **Clean.**
4. `compare(repo, base, head) -> diff` — both have compare/diff endpoints. **Clean.**
5. `openMergeRequest(...)` — GitHub "pull request" vs GitLab "merge request"; same shape, different nouns/endpoints. **Clean with renaming.**
6. `verifyWebhook(headers, body) -> event` — both HMAC-SHA256; differ in header names (`X-Hub-Signature-256` vs `webhook-signature: v1,…` over `id.timestamp.body`) and push payload field names. **Clean behind a parser.**
7. `parsePushEvent(payload) -> {ref, before, after, commits}` — same concept; GitLab truncates `commits[]` at 20. **Clean with a fetch-the-rest fallback.**

…serves both hosts well. **Where it leaks:**

- **(L1) Identity / token acquisition — the big one.** GitHub: one App, mint installation tokens on demand. GitLab: OAuth-delegated user tokens *or* per-project/group bot tokens, provisioned ahead of time, no on-demand minting from a single app identity. This cannot be hidden behind a uniform `getToken(tenant)` without each adapter implementing a materially different onboarding + token-lifecycle flow. Model it as an explicit **capability** (`identityModel: "app-installation" | "oauth-user" | "resource-bot"`) the rest of the system can branch on, not a leaky common method.
- **(L2) Committer mutability.** GitHub author+committer settable; GitLab author-only. The interface should expose `author` always and treat `committer` as best-effort (`committerSettable: boolean`).
- **(L3) Atomicity granularity / failure modes.** GitLab's single-call commit is atomic by construction; GitHub's multi-step sequence can partially fail (orphan blobs/trees, unmoved ref) and needs adapter-internal compensation. Same external contract, very different internal robustness work.
- **(L4) Base/instance URL + capability detection.** Self-managed GitLab and GHES both need a configurable base URL and feature-detection (webhook signing, action types, API version). The interface needs an instance/config object and a `capabilities()` probe.
- **(L5) REST vs GraphQL.** GitLab has both REST (`/api/v4`) and GraphQL; GitHub's modern Git-data writes are REST while much read tooling is GraphQL. For the write path **REST is sufficient and simplest on both** — GraphQL is not required for the commit/branch/webhook operations, so the adapter can standardise on REST for writes and ignore the GraphQL divergence. (Note only if rich read/query features are later needed.)

So: **~6 of 7 data-plane operations are genuinely host-agnostic; the auth/identity model (L1) is the one place a single uniform method is unrealistic** and should be surfaced as a per-adapter capability rather than papered over.

---

## 8. Recommended direction

- **Build the adapter interface around the 7 data-plane operations above; treat identity/token acquisition as a per-adapter capability, not a shared method.** This keeps GitHub's App-installation model and GitLab's OAuth/bot-token model honestly separate where they truly differ, while sharing everything else.
- **For GitLab, default to OAuth-delegated commits with `write_repository` scope** for the simplest attribution (commits are the user's own) and add **project/group access tokens (bot user)** as the "stable service identity per tenant repo" option for parity with the GitHub App feel.
- **Standardise the write path on REST** for both hosts (GitLab `commits` `actions[]`; GitHub Git Data sequence) — no GraphQL needed for the seam.
- **Webhook verification:** implement HMAC-SHA256 for both, parameterising header names and the GitLab `v1,` framing; dedupe GitLab on `Idempotency-Key`; for both, **fall back to head-SHA polling** rather than REST ETags, and handle GitLab's 20-commit truncation.
- **Attribution:** author line = originating human/agent; `Co-authored-by:` trailers = the rest (works identically on both); accept that GitLab's committer is your service/bot identity.
- **Self-managed/Enterprise:** make base URL + capability detection first-class from day one; do not assume cloud feature parity per instance.

**Bottom line: a single host-agnostic git-backend interface is realistic.** The commit-write, branch, diff/MR, webhook, and attribution surfaces map cleanly (GitLab's single-call multi-file commit is even simpler than GitHub's). The one genuine, unavoidable divergence is the **app-installation identity model**, which GitLab lacks; that should be an explicit capability the adapter declares rather than something the interface pretends is uniform.

---

## 9. Open questions

1. **Per-tenant token lifecycle on GitLab.** If using project/group access tokens, who provisions and rotates them, and what minimum access does the installing user need to mint a `write_repository` bot token? (GitHub's "install and forget" has no exact GitLab analogue.)
2. **OAuth refresh-token storage burden.** OAuth-delegated GitLab commits mean holding + refreshing a token per active user — operational/security cost the GitHub App model avoids. Acceptable?
3. **Committer-identity UX.** Is "committer always reads as the app/bot, author carries the real contributor" acceptable for the human+agent attribution story, or does the product need committer fidelity (which GitLab can't give via the Commits API)?
4. **Self-managed feature floor.** What minimum GitLab version will we support? Webhook signing tokens, Device grant, and specific commit action types gate on version — pick a floor and capability-detect below it.
5. **Push truncation.** Do we expect external pushes >20 commits (history imports, force-pushes)? If so the reconciler must always fetch the full commit range, not trust the webhook `commits[]`.
6. **Merge-request vs pull-request semantics.** Are there squash/merge-method differences (GitLab squash commit message templates incl. `%{co_authored_by}`) that the attribution projection should exploit?
7. **GraphQL later?** If richer read/query (blame, fine-grained history) is needed, GitLab GraphQL vs GitHub GraphQL diverge more than REST does — revisit if the read side grows.

---

## 10. Sources

- GitLab Commits API (multi-file `actions[]`, author): https://docs.gitlab.com/ee/api/commits.html
- GitLab OAuth2 API: https://docs.gitlab.com/ee/api/oauth2.html
- GitLab OAuth provider (user/group/instance-wide apps, trusted): https://docs.gitlab.com/integration/oauth_provider/
- GitLab token overview (PAT, project/group bot tokens): https://docs.gitlab.com/security/tokens/
- GitLab Project access tokens API: https://docs.gitlab.com/api/project_access_tokens/
- GitLab webhooks (signing token, X-Gitlab-Token, idempotency, auto-disable): https://docs.gitlab.com/user/project/integrations/webhooks/
- GitLab webhook events (push payload, 20-commit truncation): https://docs.gitlab.com/user/project/integrations/webhook_events/
- GitLab.com rate limits: https://docs.gitlab.com/ee/user/gitlab_com/index.html
- GitLab polling with ETag caching (Redis-backed, per-endpoint): https://docs.gitlab.com/development/polling/
- GitLab ETag support proposal/limitations: https://gitlab.com/gitlab-org/gitlab-foss/-/issues/26926
- GitLab `co_authored_by` placeholder MR: https://gitlab.com/gitlab-org/gitlab/-/merge_requests/148890
- GitHub: authenticating as a GitHub App installation: https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation
- GitHub: installation access token endpoints: https://docs.github.com/en/rest/authentication/endpoints-available-for-github-app-installation-access-tokens
- GitHub App rate limits (scale with installation): https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/rate-limits-for-github-apps
- GitHub: creating a commit with multiple authors (Co-authored-by): https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors
