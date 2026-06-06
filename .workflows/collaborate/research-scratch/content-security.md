# Content Security for Collaboratively- and Agent-Authored Artefacts

_Research scratch — collaborate epic, artefact-generation / content-security topic._
_Date: 2026-06-06. All claims grounded in cited sources (URLs at the end)._

## Overview

The collaborate epic renders artefacts (markdown, HTML, Mermaid, SVG) that are
authored by **multiple humans and AI agents**, displayed **client-side in every
other participant's browser**, and committed to **real git**. This is the
classic "render untrusted content" problem with three twists that raise the
stakes:

1. **The author is not trusted.** Proxy/secondary agents from other people may
   join a session, so content can be adversarial. Treat every artefact as
   attacker-controlled input.
2. **LLM/agent output is also untrusted input.** Industry consensus (OWASP Top
   10 for LLMs, "LLM05: Improper Output Handling") is now explicit: model output
   must be sanitised with the same controls as user input — prompt injection can
   turn an agent into an XSS delivery vector.
3. **Git is the source of truth.** Whatever sanitisation strategy is chosen must
   not corrupt the stored bytes, and the stored bytes will be re-rendered on
   surfaces you don't fully control (the web app **and** a VSCode webview, plus
   anything else that reads the repo later).

The well-trodden answer is **defence in depth**: a vetted DOM sanitiser, a strict
Content-Security-Policy, Trusted Types where available, and — for the riskiest
content — isolation in a sandboxed iframe on a separate origin. No single layer
is sufficient; sanitisers have a documented history of bypasses, so the browser
platform layers (CSP, sandbox, separate origin) exist to contain the failures.

---

## Threat surface

### HTML
User/agent-supplied HTML rendered into the DOM is the primary XSS vector:
`<script>`, `on*` event handlers (`onerror`, `onload`, `onmouseover`),
`javascript:`/`data:` URIs, `<iframe>`/`<object>`/`<embed>`, `<style>` with CSS
exfiltration, DOM-clobbering via `id`/`name`, and **mutation XSS (mXSS)** — where
the sanitiser's parse of a string and the browser's later re-parse disagree,
producing executable markup that the sanitiser thought it had neutralised.

### SVG
SVG is XML, not pixels. It can carry `<script>`, every `on*` handler,
`href`/`xlink:href="javascript:..."`, `<use>` referencing remote/inline
fragments, animation elements (`<animate>`, `<set>`) that can drive script-like
behaviour, CSS `@import` for external requests, and crucially **`<foreignObject>`,
which embeds arbitrary HTML inside the SVG** — meaning any SVG sanitiser must also
contain a full HTML sanitiser. Removing `<foreignObject>` is a standard hardening
step.

### Mermaid
Mermaid compiles a text DSL into SVG and injects it into the DOM. Its
`click` directive can bind handlers / call functions, and several config levels
permit raw HTML in labels. Real, recent CVEs:
- **CVE-2026-32308 / GHSA-wvh5-6vjm-23qh (OneUptime):** stored XSS because the
  app rendered Mermaid with `securityLevel: "loose"` and injected the SVG via
  `innerHTML`; the `click` directive executed arbitrary JS.
- **CVE-2026-41149 (mermaid-js):** HTML injection under the *default* config —
  the `classDef` directive in state diagrams allowed DOM injection escaping the
  SVG context (script tags were stripped, so it was injection not full XSS).
  Affected ≤10.9.5 and 11.0.0-alpha.1–11.14.0; **fixed in 10.9.6 and 11.15.0.**
- **CVE-2026-0752 (GitLab):** a Mermaid sandbox-mode XSS, showing even `sandbox`
  is not magic if the embedding is flawed.

Takeaway: Mermaid is a recurring CVE source; version pinning + patching is a
live operational concern, not a one-time decision.

### Markdown
Markdown is safe only if the HTML-passthrough and URL vectors are closed.
Risks: raw inline HTML passthrough, `[text](javascript:...)` links,
`![](data:...)` / image `onerror`, autolink/linkify turning text into dangerous
URIs, and reference-style link definitions. Recent example: **CVE-2025-7969 —
XSS in markdown-it** (Snyk advisory). The renderer must disable raw HTML or pipe
the output through a sanitiser, and must filter URL protocols.

### Agent / LLM output
OWASP's 2025 LLM Top 10 calls this out directly: teams habitually treat model
output as trusted and let it drive rendering or persistence unfiltered. Indirect
prompt injection (poisoned context, a malicious doc in the knowledge base, a
hostile proxy agent) can make a model emit `<img onerror>`, `javascript:` links,
or markdown that renders to script. The mitigation is unglamorous: **agent output
gets the identical untrusted-content pipeline as human input** — there is no
"the agent wrote it so it's fine" path.

---

## Options & best practice, per layer

### 1. HTML sanitisation
- **DOMPurify** is the OWASP-recommended, de-facto standard DOM sanitiser
  (HTML/SVG/MathML), secure-by-default with deep configurability. Current line is
  v3.x (search results referenced v3.4.8). Key config:
  `ALLOWED_TAGS`/`ALLOWED_ATTR` (allowlist), `FORBID_TAGS`/`FORBID_ATTR`,
  `USE_PROFILES` (e.g. `{html:true}`, `{svg:true}`, `{mathMl:true}` selectively),
  `SANITIZE_DOM` (anti DOM-clobbering, on by default), `RETURN_DOM` /
  `RETURN_DOM_FRAGMENT`, and `RETURN_TRUSTED_TYPE`.
- **Prefer allowlist over denylist.** Define the small set of tags/attributes the
  product actually needs; never try to enumerate the bad ones.
- **Avoid the serialise→re-parse roundtrip where you can.** DOMPurify's own docs
  recommend `RETURN_DOM`/`RETURN_DOM_FRAGMENT` so the cleaned tree is inserted
  directly; serialising back to a string and re-parsing is a root cause of mXSS.
- **Never post-process after sanitising.** Modifying the HTML after DOMPurify can
  void the sanitisation entirely (DOMPurify docs).
- **Server-side options:** `sanitize-html` (Node), **Ammonia** (Rust, allowlist,
  used widely server-side), **Bleach** (Python — note: now deprecated/archived,
  flag if relevant). Running DOMPurify server-side needs **jsdom** (keep it
  patched; older jsdom has known XSS bugs; happy-dom is explicitly cautioned
  against).
- **Bypass history is real and must inform architecture:**
  - **CVE-2024-47875** — nesting-based mXSS, CVSS 10; fixed in 2.5.0 / 3.1.3
    (added a `MAX_NESTING_DEPTH` check).
  - Multiple namespace-confusion mXSS bypasses over the years (MathML/SVG ↔ HTML
    namespace tricks; PortSwigger/Securitum write-ups).
  - Conclusion: **DOMPurify will have future bypasses.** It is necessary but not
    sufficient — hence CSP + sandboxing behind it.

### 2. SVG safety
- **Safest: render untrusted SVG via `<img src>` or CSS `background-image`.**
  Browsers disable scripts and external resource loading for SVG loaded through
  `<img>`. If you don't need inline interactivity, this is the cheapest big win.
- **If you must inline SVG, sanitise it** with DOMPurify (`USE_PROFILES:{svg:true,
  svgFilters:true}` or combined with HTML profile as needed) and **strip
  `<foreignObject>`**, all `on*` handlers, `javascript:` hrefs, external
  references, `<script>`, and DOCTYPE/entity declarations.
- SVG sanitisation is notoriously leaky (namespace confusion, `<use>` tricks);
  the `<img>` approach sidesteps most of it.

### 3. Mermaid
- Set **`securityLevel: 'strict'`** (the default) — HTML in labels is encoded and
  `click` is disabled. Do **not** use `loose` or `antiscript` for untrusted
  diagrams (`antiscript` only strips `<script>`, leaving handlers/`click`).
- **`securityLevel: 'sandbox'`** renders into a sandboxed `<iframe>`, blocking JS
  in the page context — strongest isolation, at the cost of some interactivity
  (links, popups). Note CVE-2026-0752 shows sandbox is not infallible if embedded
  poorly.
- **Sanitise Mermaid's SVG output too** — do not trust the SVG that Mermaid emits;
  the OneUptime CVE was precisely "inject Mermaid SVG via innerHTML." Run the
  output through the same SVG sanitiser before insertion.
- **Pin and patch.** Track Mermaid CVEs; require ≥10.9.6 / ≥11.15.0 as a baseline
  given CVE-2026-41149.

### 4. Markdown hardening
Two viable safe pipelines:
- **markdown-it** with `html: false` (drop raw HTML), cautious `linkify`, and a
  validated/allowlisted link protocol set. Still consider piping output through
  DOMPurify as belt-and-braces.
- **remark/rehype** with **`rehype-sanitize`** using a schema derived from
  `defaultSchema`. Critical rule from rehype-sanitize docs: it must run **after
  the last unsafe step** (e.g. after `rehype-raw`), because anything after it is
  unsafe again. Add **`rehype-harden`** to block `javascript:`/`data:` protocols
  and disable base64/`data:image` if desired.
- **react-markdown** avoids `dangerouslySetInnerHTML` entirely (Markdown →
  React components, with element allowlisting and URL validation) — strong option
  for a React web client. Still filter URL protocols.
- Always **filter URL schemes** (allow `http/https/mailto`; block
  `javascript:`/`data:`/app protocols) and disable image `onerror` paths.

### 5. Browser-platform defences
- **Content-Security-Policy.** The single most leverage-per-effort control.
  - `script-src` with **nonces or hashes**, and notably **exclude `'self'`** for
    surfaces that render untrusted content — GitHub deliberately drops `'self'`
    because forgotten JSONP endpoints or content-sniffed user data on your own
    origin become script sources.
  - Lock down `object-src 'none'`, restrict `img-src`/`form-action`/`base-uri`,
    add `X-Content-Type-Options: nosniff`.
  - `sandbox` CSP directive can sandbox a whole response.
- **Trusted Types** (`Content-Security-Policy: require-trusted-types-for 'script'`
  plus a `trusted-types` policy allowlist). Forces every string reaching a
  dangerous DOM sink (`innerHTML`, etc.) through a typed policy; a `default`
  policy can route everything through DOMPurify automatically. This eliminates
  whole classes of DOM-XSS by construction. **Caveat: Chromium/Edge only** —
  Firefox and Safari support is still limited/absent, so treat it as a
  hardening bonus on supporting browsers, not the sole defence.
- **Sandboxed iframes** (`<iframe sandbox srcdoc="...">`). The isolation pattern
  for the riskiest content:
  - Sandbox tokens: `allow-scripts`, `allow-same-origin`, `allow-forms`,
    `allow-popups`, `allow-modals`, `allow-pointer-lock`, `allow-top-navigation`.
  - **Never combine `allow-scripts` + `allow-same-origin`** for same-origin
    framing — the framed page can reach into the parent and remove the sandbox
    attribute, defeating the whole thing (web.dev).
  - Communicate parent↔frame via **`postMessage`** with strict input/output
    validation; keep the parent a thin controller.
  - When assigning `srcdoc`, build it as **TrustedHTML** / pre-sanitised.
- **Separate origin.** The strongest boundary. GitHub serves raw user content
  from `raw.githubusercontent.com` (a different origin) so injected code cannot
  touch github.com cookies/DOM. The principle "render untrusted content in a
  sandboxed iframe on a separate origin" combines origin isolation +
  sandboxing + CSP for maximum containment.

### Comparison table

| Layer | What it stops | Strength | Cost / caveat |
|---|---|---|---|
| DOMPurify (allowlist) | Most HTML/SVG XSS at render | High, but has CVE/bypass history (mXSS) | Must avoid post-processing & roundtrip; jsdom on server |
| sanitize-html / Ammonia / Bleach (server) | XSS before storage/transport | Medium-High | Bleach deprecated; Ammonia (Rust) solid |
| SVG via `<img>` | Script + remote loads in SVG | High, cheap | Loses inline interactivity |
| Mermaid `strict` (default) | `click` XSS, raw HTML labels | High | Some interactivity lost; still sanitise output |
| Mermaid `sandbox` | JS in page context | Very High | iframe overhead; not infallible (CVE-2026-0752) |
| markdown-it `html:false` / rehype-sanitize | Raw-HTML & URL XSS | High | rehype-sanitize must run last; mind linkify |
| CSP (nonce, no `'self'`, object-src none) | Execution of injected script | High; contains sanitiser failures | Needs nonce plumbing; tuning effort |
| Trusted Types | DOM-sink XSS by construction | Very High where supported | Chromium/Edge only; app refactor |
| Sandboxed iframe (srcdoc, no same-origin) | Frame→parent escalation | Very High | postMessage plumbing; layout/UX friction |
| Separate origin | Cookie/DOM theft on main origin | Very High (true boundary) | Infra: extra origin/CDN |

---

## Defence-in-depth architecture

Layer them; assume each can fail:

1. **Sanitise at render** with DOMPurify (allowlist, `RETURN_DOM_FRAGMENT`, no
   post-processing). Run Mermaid in `strict` and re-sanitise its SVG; render
   standalone untrusted SVG via `<img>`.
2. **CSP on every render surface:** nonce-based `script-src` excluding `'self'`,
   `object-src 'none'`, `base-uri 'none'`, `nosniff`. Contains any sanitiser
   bypass.
3. **Trusted Types** (`require-trusted-types-for 'script'`) with a default policy
   wired to DOMPurify — on Chromium/Edge this neutralises DOM-sink XSS even if a
   code path forgets to sanitise.
4. **Sandboxed iframe on a separate origin** for the highest-risk surface
   (full HTML artefacts, anything you can't fully constrain). `sandbox` without
   `allow-same-origin`+`allow-scripts` together; `postMessage` bridge; sanitised
   `srcdoc`. This is the GitHub `raw.githubusercontent.com` model adapted to
   inline rendering.

The cheap, high-value floor is **DOMPurify + strict CSP + separate-origin iframe
for full HTML**. Trusted Types is a strong bonus where the browser supports it.

---

## Where the boundary sits: sanitise-on-render vs sanitise-on-store

**Store raw, sanitise at render — for a git-backed source-of-truth, this is the
right default, and the brief's framing holds up.** Reasons:

- **Git fidelity / non-mutation.** Sanitising before commit mutates the authored
  bytes, corrupts diffs/blame, and can silently drop legitimate content. The repo
  must contain exactly what the author wrote (this is also what makes parity with
  GitHub/GitLab possible — they store raw markdown and sanitise the *rendered
  HTML*, not the source).
- **Sanitiser evolution.** Bypasses get patched; if you sanitised-on-store with an
  old DOMPurify, the stored content is permanently shaped by a buggy version and
  you can't re-clean it. Storing raw lets you apply the latest sanitiser at every
  render.
- **Multiple render surfaces with different needs.** The web client and the
  **VSCode webview** are *separate* render contexts; each must enforce its own
  sanitisation + CSP. A single sanitise-on-store can't satisfy both, and a webview
  that trusts "already-sanitised" stored content inherits any storage-time bug.

**Nuances / where to challenge it:**
- **Render-surface enumeration is the real risk.** "Sanitise at render" only works
  if *every* surface does it. Each surface (web DOM, VSCode webview, future PDF/
  export, email, API consumers) is a place sanitisation must be enforced — a
  missed surface is a hole. Centralise the render-sanitiser so surfaces can't
  diverge.
- **VSCode webview specifics:** webviews are iframe-like sandboxes but still run
  scripts and load content; Microsoft's guidance requires (a) sanitising all
  untrusted input *including workspace content*, (b) a restrictive CSP with a
  nonce, (c) `enableScripts` only if needed, (d) correct `localResourceRoots`,
  and (e) `asWebviewUri` for local resources. Trail of Bits documented real
  extension escapes from misconfigured webview CSP — so the webview is a
  first-class render surface, not an afterthought.
- **Optional belt-and-braces:** a non-mutating, **advisory** server-side scan at
  store time (flag/quarantine obviously malicious payloads, emit warnings) without
  rewriting the stored bytes can add signal — but it must not be the primary
  defence and must not alter what git holds.

---

## Recommended direction (start simple → grow out)

This is direction, not a decision — tradeoffs surfaced for the orchestrator.

- **Start simple (floor):**
  1. Markdown via a no-raw-HTML pipeline (markdown-it `html:false` or
     react-markdown / rehype-sanitize), URL-protocol allowlist.
  2. DOMPurify (latest, allowlist, `RETURN_DOM_FRAGMENT`) on any HTML path.
  3. Mermaid `strict` + re-sanitise its SVG output; standalone SVG via `<img>`.
  4. A strict CSP (nonce, no `'self'`, `object-src 'none'`, `nosniff`) on web and
     a nonce-CSP in the VSCode webview.
  5. Store raw; sanitise centrally at render; one shared render-sanitiser module.
- **Grow out (as untrusted-author / agent-proxy risk rises):**
  6. Move full-HTML artefact rendering into a **sandboxed iframe on a separate
     origin** with a `postMessage` bridge.
  7. Add **Trusted Types** + DOMPurify default policy (Chromium/Edge).
  8. Consider Mermaid `sandbox` mode for diagrams.
  9. Pin + auto-update Mermaid/DOMPurify; wire CVE monitoring into CI.

---

## Key decisions & risks

- **Single shared render-sanitiser vs per-surface.** Shared reduces drift but must
  cover web + webview + exports; per-surface risks divergence and holes.
- **Separate origin requires infra** (an extra origin/CDN/cookieless host). High
  payoff, real setup cost. Decide early because retrofitting is painful.
- **Trusted Types is Chromium/Edge-only** — cannot be the sole defence given
  Firefox/Safari users.
- **Dependency CVE treadmill.** DOMPurify and Mermaid both have a live history of
  XSS/mXSS CVEs (DOMPurify CVE-2024-47875 CVSS 10; Mermaid CVE-2026-41149/-32308/
  -0752). Patching cadence is an ongoing operational risk, not a one-off.
- **Agent output parity.** Easy to accidentally exempt agent-generated content
  from the untrusted pipeline; OWASP LLM05 says don't.
- **mXSS residual risk.** Even correct DOMPurify usage has had bypasses; the
  CSP/sandbox/origin layers exist specifically to contain these.

---

## Open questions

1. Does the VSCode webview render the **same** sanitised output as the web client,
   or a separate path? If separate, who owns keeping the two in sync, and is there
   a shared sanitiser package usable in both Node/extension and browser contexts?
2. Is a **separate origin** available for artefact rendering, or is the product
   constrained to a single origin (which would push more weight onto CSP +
   sandbox)?
3. Which artefact types genuinely need **interactivity** (Mermaid clicks, inline
   SVG animation, HTML widgets)? That determines how much can use the cheap
   `<img>`/strict paths vs needing the iframe sandbox.
4. Are artefacts ever rendered **outside browsers we control** (exports, email
   notifications, third-party API consumers reading the git repo)? Each is an
   uncontrolled render surface that "sanitise-at-render" doesn't cover.
5. For agent-authored content, is there appetite for a **provenance/trust signal**
   (e.g. mark proxy-agent vs first-party content) that could gate which render
   path is used? (Adjacent to auth/RBAC — out of this scope but worth flagging.)
6. What is the **dependency-update/CVE-monitoring** plan for DOMPurify and
   Mermaid, given their bypass history?

---

## Sources

- DOMPurify (repo, config, secure defaults, jsdom/Trusted Types guidance) — https://github.com/cure53/DOMPurify
- DOMPurify on npm — https://www.npmjs.com/package/dompurify
- CVE-2024-47875 (DOMPurify nesting-based mXSS, CVSS 10, fixed 2.5.0/3.1.3) — https://github.com/advisories/GHSA-gx9m-whjm-85jf , https://nvd.nist.gov/vuln/detail/cve-2024-47875
- Mutation XSS via namespace confusion (DOMPurify bypass) — https://www.securitum.com/mutation-xss-via-mathml-mutation-dompurify-2-0-17-bypass.html
- PortSwigger: Bypassing DOMPurify again with mutation XSS — https://portswigger.net/research/bypassing-dompurify-again-with-mutation-xss
- SVG-and-back mXSS namespace confusion (DOMPurify <2.2.2) — https://vovohelo.medium.com/from-svg-and-back-yet-another-mutation-xss-via-namespace-confusion-for-dompurify-2-2-2-bypass-5d9ae8b1878f
- SVG XSS / sanitisation, foreignObject, img-vs-inline — https://www.svggenie.com/blog/svg-xss-sanitize-guide , https://muffin.ink/blog/scratch-svg-sanitization/
- OWASP XSS Prevention Cheat Sheet — https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- Mermaid config / securityLevel docs — https://mermaid.js.org/config/schema-docs/config.html
- Mermaid CVE-2026-32308 / GHSA-wvh5-6vjm-23qh (OneUptime loose-mode stored XSS) — https://github.com/OneUptime/oneuptime/security/advisories/GHSA-wvh5-6vjm-23qh
- Mermaid CVE-2026-41149 (classDef HTML injection, fixed 10.9.6/11.15.0) — https://cve.threatint.eu/CVE/CVE-2026-41149
- Mermaid CVE-2026-0752 (GitLab Mermaid sandbox XSS) — https://www.sentinelone.com/vulnerability-database/cve-2026-0752/
- markdown-it XSS CVE-2025-7969 — https://security.snyk.io/vuln/SNYK-JS-MARKDOWNIT-12143043
- rehype-sanitize (schema, must-run-last) — https://github.com/rehypejs/rehype-sanitize
- Secure markdown rendering in React (HackerOne) — https://www.hackerone.com/blog/secure-markdown-rendering-react-balancing-flexibility-and-safety
- React Markdown security guide — https://strapi.io/blog/react-markdown-complete-guide-security-styling
- web.dev: Play safely in sandboxed iframes (tokens, allow-scripts+allow-same-origin warning) — https://web.dev/articles/sandboxed-iframes
- MDN: HTMLIFrameElement.srcdoc (TrustedHTML guidance) — https://developer.mozilla.org/en-US/docs/Web/API/HTMLIFrameElement/srcdoc
- One-way sandboxed iframes (render arbitrary HTML safely) — https://joshua.hu/rendering-sandboxing-arbitrary-html-content-iframe-interacting
- web.dev: Trusted Types — https://web.dev/articles/trusted-types
- MDN: CSP require-trusted-types-for — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for
- MDN: CSP trusted-types directive — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/trusted-types
- GitHub's CSP journey (separate origin, no `'self'`, object-src) — https://github.blog/engineering/platform-security/githubs-csp-journey/
- VSCode Webview API (CSP, asWebviewUri, localResourceRoots, enableScripts) — https://code.visualstudio.com/api/extension-guides/webview
- Trail of Bits: Escaping misconfigured VSCode extensions (webview CSP) — https://blog.trailofbits.com/2023/02/21/vscode-extension-escape-vulnerability/
- OWASP Top 10 for LLM Applications 2025 (LLM01 Prompt Injection, LLM05 Improper Output Handling) — https://owasp.org/www-project-top-10-for-large-language-model-applications/assets/PDF/OWASP-Top-10-for-LLMs-v2025.pdf , https://genai.owasp.org/llmrisk/llm01-prompt-injection/
- LLM output sanitisation (XSS in AI-generated HTML/markdown) — https://focused.io/lab/improper-ai-output-handling---owasp-llm05
