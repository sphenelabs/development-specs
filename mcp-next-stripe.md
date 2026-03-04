# README — Hosted MCP Server for an Existing Next.js App (Stripe Monthly Subscriptions)

This is an **implementation spec for a code-copilot agent** to add a **separate MCP server** (hosted) that integrates with an **existing Next.js app** which already charges **monthly subscriptions via Stripe**.

**keep Next app and MCP server separate** + **host MCP via Streamable HTTP on GCP Cloud Run**.

MCP transports: the protocol defines **two standard transports: `stdio` and `Streamable HTTP`**. ([Model Context Protocol][1])

---

## 0) How to use this spec (agent instructions)

### Where to put this file

Create a new folder where you want the MCP server repo/package to live (often as a sibling to the Next app):

```
./mcp-billing-server/
  README.md   (this file)
```

### Command to the agent

Run something like:

> **implement mcp following README.md for the existing app in `../name_of_next_app`**

If the app path is **not provided**, the agent **must stop and ask**:

* “What is the relative path to the Next.js codebase (e.g. `../web`, `../app`, `../my-next-app`)?”

---

## 1) What you are building

### Keep systems separate

* **Next.js app** stays the product and the billing system of record (Stripe keys, webhooks, DB updates).
* **MCP server** is a separate service exposing a small set of billing/entitlement tools to MCP clients.

### Hosted MCP transport

* MCP server is a **remote MCP server** using **Streamable HTTP**. ([Model Context Protocol][2])

---

## 2) High-level architecture

### Components

1. **Next.js app (authoritative)**

* Creates Stripe Checkout Session + Billing Portal session
* Verifies Stripe webhooks and updates DB subscription state + entitlements
* Exposes internal endpoints for MCP server (recommended)

2. **MCP server (this project)**

* Streamable HTTP MCP endpoint
* OAuth 2.1 / OIDC authN + scope-based authZ (mandatory for remote servers) 
* Strict JSON-RPC + tool schema validation 
* Audit logs + rate limits + session isolation 
  *Edge / perimeter**
* HTTPS Load Balancer (sud Armor/WAF
* Ingress restricted to prevent byp([Google Cloud Documentation][3])

---

## 3) Discovery checklist (agent must do first)

In the Next app (`../name_of_next_app`), locate and document:

* **Auth model**: how server identifies the user (userId/sub/email; workspace vs user billing)
* **DB**: where subscription + entitlements are stored (tables/fields)
* **Stripe**:

  * checkout creation
  * billing portal creation
  * webhook handler + events used
  * “active” definition (trialing? past_due grace?)
* **Feature gating**: where entitlements are checked

Deliverable:

* `docs/current-state.md` (short bullets + file paths + key decisions)

---

## 4) Required “internal billing API” in Next.js (recommended)

To keep Stripe secrets out of MCP, MCP server should call Next app endpoints that:

* run server-side only
* enforce auth + user mapping
* return **minimal, safe** outputs

Minimum endpoints (names may differ):

* `GET /api/internal/billing/entitlements`
* `POST /api/internal/billing/checkout-session`
* `POST /api/internal/billing/portal-session`

Rule: Next app remains the only component that talks to Stripe directly.

---

## 5) MCP tool surface (minimal + safe)

All tool inputs/outputs must be **schema-validated** and treated as untrusted. 

### v1 Tools

1. `billing.get_entitlements`

* Output: `{ status, planKey, currentPeriodEnd, cancelAtPeriodEnd, entitlements }`
* Scope: `billing:read`

2. `billing.create_checkout_session`

* Input: `{ planKey?: string }` (avoid passing URLs from the model; ge `{ checkoutUrl, sessionId }`
* Scope: `billing:write`

3. `billing.create_portal_session`

* Output: `{ portalUrl }`
* Scope: `billing:write`

4. `admin.set_entitlement_override` (optional)

* Input: `{ userId, entitlement, value, expiresAt? }`
* Output: `{ ok: true }`
* Scope: `admin:override`
* Must be audited; must not mutate Stripe state 

### URL safety rule (important)

* Do **not** accept arbitrary `successUrl/cancelUrl/returnUrl` from the model.
* Generate redirect targets server-side from a fixed allowlist (or `APP_URL + fixed paths`).

---

## 6) AuthN/AuthZ for hosted MCP (required)

OWASvers must use OAuth 2.1/OIDC** and validate `iss/aud/exp/signature` on every request. 

MCP authorization spec also requires servers to validate tokens were **issued for their use**, and explains token audience validation and why token passthrough is forbidden. ([Model Context Protocol][4])

### Scope model

Use scope minimization (MCP security best pracibus scopes. ([Model Context Protocol][5])

Recommended scopes:

* `billing:read` → `billing.get_entitlements`
* `billing:write` → `billing.create_checkout_session`, `billing.create_portal_session`
* `admin:override` → `admin.set_entitlement_override`

### Token passthrough is forbidden

Do **not** accept client tokens and forward them to downstream APIs; this is explicitly prohibited due to confused-deputy risk.  ([Model Context Protocol][6])

---

## 7) OWASP + MCP security best practices (implementation requirements)

This section is non-negotiable.

### 7.1 Secure transport + message validation

* Prefer stdio/Unix sockets for local; for **remote**: enforce **TLS 1.2+** and strictly validate JSON-RPC messages against schema. 
* Reject malformed/unrecognized messages early. 

### 7.2 Session & tenant isolatry/temp storage per session/user; no globals/singletons for user data. 

* Deterministic cleanup on disconnect/timeout. 
* Per-session resource quotas + rate limits. 

### 7.3 Safe tool design (anti tool-rug / poisoning)

* Require **cryptographic tool manifests** (signed description/schema/version/permime. 
* Formal appro including SAST/SCA/manual review. 
* Ensure tool descriptions match runtime behavior; flag unexpected a

### 7.4 Data validation & sanitizationhemas for every tool input/output; reject mism

* Sanitize/escape outputs, enforce size limits, treat all data as untrusted. 

### 7.5 Prompt-injection controls

* Favor structured Jcommands). 
* Use human approval checkpoints (MCP ctions. 
* “One task, one session” compartmental

### 7.6 Safe errors + audit

* Never return stack traces, tokens, filesystem paths, or tool internals.  action/tool invocation/auth event; redact/hash sensitive fields; store immuta

### 7.7 “Security Minimum Bar” release gate

Before release, pass all five areas (identity/ tooling, schema validation, hardened deployment/monitoring). roject structure (recommended)

```
mcp-billing-s:contentReference[oaicite:48]{index=48}             # CLI entry
    server.ts               # MCP server + tool registration
    tools/
      b:contentReference[oaicite:49]{index=49}  auth/
      oidc.ts               # JWT validation, scopes, subject mapping
    policy/
     :contentReference[oaicite:50]{index=50}tralized authZ & entitlement checks
      quotas.ts             # rate limits, timeouts
      audit.ts              # audit logging + redaction
    security/
      tool-manifest.ts   :contentReference[oaicite:51]{index=51}tion
    transports/
      streamableHttp.ts     # hosted transport
  server.json               # registry metadata
  package.json
  tsconfig.json
  README.md
```

---

## 9) CLI + npm publishing (mirror common MCP server style)

### CLI behavior

Your package must run via:

* `npx -y @scope/mcp-billing-server` (defaults to Streamable HTTP in hosted deployments **only if explicitly desired**; otherwise require an arg)
* `npx -y @scope/mcp-billing-server streamableHttp --port 8080`
* `npx -y @scope/mcp-billing-server --help`

Recommendation: default to `streamableHttp` only when `NODE_ENV=production`; otherwise require explicit mode.

### `package.json` requirements

* `"type": "module"`
* `"bin": { "mcp-billing-server": "dist/index.js" }`
* `"files": ["dist", "server.json", "README.md"]`
* scripts: `build`, `start`, `test`, `typecheck`
* set `"engines": { "node": ">=20" }` (or your standard)

### Publish

```bash
npm login
npm run build
npm version patch
npm publish --access public
```

---

## 10) `server.json` (registry/discovery metadata)

Include at minimum:

* name, description, version
* run instructions (npm bin name)
* required env vars
* auth method (OAuth/OIDC)
* tool list summary + required scopes

Treat `server.json` as security-sensitive documentation: it defines what you claim the server can do.

---

## 11) Cloud Run deployment (GCP) — runbook

Cloud Run + Load Balancer is a strong fit for hosted MCP.

### 11.1 Build & push image (Artifact Registry)

Use Cloud Build or CI to:

1. build container
2. push to Artifact Registry
3. deploy Cloud Run revision

(Keep the runtime image minimal and run non-root per OWASP minimum bar. )

### 11.2 Configure secrets (Secret Manager)

Cloud Run supports secrets as **volume mounts (files)** or env-var injection; volume mounts work well with rotation. ([Google Cloud Documentation][7])

Recommended secrets:

* OIDC issuer/audience/JWKS config (if sensitive in your environment)
* any internal API keys between MCP server and Next app
* DB credentials (if not using IAM auth)

### 11.3 Deploy Cloud Run service

Key settings:

* **Ingress**: set to **“internal and Cloud Load Balancing”** so direct `run.app` access is blocked and onlice. ([Google Cloud Documentation][3])
* **Authentication**:

  * if you use IAM auth at Cloud Run: still do OIDC inside the app (MCP user identity), IAM just gates network access
* **Timeouts/concurrency**: set based on tool latency budgets

### 11.4 Put an HTTPS Load Balancer in front (serverless NEG)

Use a regional external HTTPS Load Balancer with a serverless NEG for Cloud Run. The docs note the NEG and Cloud Run service must be in the same region. ([Google Cloud Documentation][3])

### 11.5 Cloud Armor (optional but recommended if public)

Attach Cloud Armor policy at the Load Balancer:

* rate limits per IP
* basic WAF rules
* allowlists if your MCP clients are known networks

### 11.6 Prevent bypass (very important)

If you use Cloud Armor/LB, you must block direct access to the default Cloud Run URL by restricting ingress / disabling default URL. ([Google Cloud Documentation][3])

### 11.7 Observability

* Cloud Logging: structured JSON logs
* Metrics: request count, latency, error rate, auth failures, schema validation failures
* Alerts: spikes in denied tool calls, rate limit hits, malformed JSON-RPC hits (OWASP recommends monitoring suspicious patterns). 

---

## 12) Testing plan (required)

### 12.1 Unit tests

* Tool schemas: accept valid inputs; reject invalid/extra fields; enforce output schema. 
* Auth validation: token `iss/aud/exp/signature` checks; scope checks. 
* Policy: entitlement enforcement, admin scope enforcement, user isolation.
* URL allowlist: reject non-allowed domains/schemes/paths.

### 12.2 Integration tests (local)

Run MCP server locally and stub Next internal API (or run dev Next):

* `billing.get_entitlements` returns correct info for:

  * active, trialing, canceled, past_due (whatever your app supports)
* `billing.create_checkout_session` returns a URL, rate limited
* `billing.create_portal_session` returns a URL
* Negative tests:

  * unsubscribed user denied where required
  * cross-user access attempt denied
  * token passthrough cannot happen (explicit regression test)

### 12.3 E2E tests (staging)

Deploy:

* Next app (Cloud Run + LB)
  Script a client flow:

1. Obtain OIDC token (billing:read)
2. Call `billing.get_entitlements`
3. Obtain elevated token (billing:writSimulate Stripe test webhook update (in Next)
4. Verify entitlements fli4 Security tests

* JSON-RPC fuzzing: malformed frames, huge payloads, extra keys, invalid UTF-8
* Abuse: rate limit triggers, concurrency spikes, slowloris-equivalent behavior at LB level
* Prompt injection simulation: attempt to coerce extra tool parameters; ensure schema blocks it 
* SSRF: ensure the MCP server never fetches arbitrary URLs; discovery endpoints are fixed/allowlisted (per MCP security best practices). ([Model Context Protocol][5])
* Log safety: ensure tokens/secrets never appear; errors never leak internals 

### 12.5 Performance & resilience

* Latency budgets: define P95 per tool (e.g., 500ms for entitlement reads, <2s for checkout URL generation)
* Failure modes:

  * Next internal API down → safe, retryable error (no stack trace) 
  * DB timeout → safe error + circuit breaker behavior
* Load test at expected concurrent users

### CI gates (required)

* typecheck + lint
* unit + integration tests
* SAST + SCA scans and fail build above tolerance 
* container scan (if using containers)
* mandatory peer review for tool changes 

---

## 13) Definition of Done

* [ ] MCP server is separate from Next app and runs on Clouransport works end-to-end ([Model Context Protocol][1])
* [ ] OAuth/OIDC required and validated each request 
* [ ] No token passthrough  ([Model Context Protocol][4])
* [ ] Strict schema validation for all tools 
* [ ] Session isolation + deterministic cleanup + quotas Signed tool manifest verification 
* [ ] Audit logging + redaction/hashing 
* [ ] Cloud Run ingress restricted to LB (no bypass) ([Google Cloud Documentation][3])
* [ ] Secrger (prefer volume mounts) ([Google Cloud Documentation][7])
* [ ] Testing plan implemented + CI gates enforced 

---

## References

* MCP Security Best Practices: ([Model Context Protocol][5])
* MCP Authorizati([Model Context Protocol][4])
* MCP Transports (Streamable HTTP): ([Model Context Protocol][1])
* Cloud([Google Cloud Documentation][7])
* Cloud Run ingress + disable default URL: ([Google Cloud Documentation][8])
* External HTTPS LB with Cloud Run (serverless NEG): ([Google Cloud Documentation][3])



[1]: https://modelcontextprotocol.io/specification/2025-11-25/basic/transports "Transports"
[2]: https://modelcontextprotocol.io/docs/learn/architecture "Architecture overview"
[3]: https://docs.cloud.google.com/load-balancing/docs/https/setting-up-reg-ext-https-serverless "Set up a regional external Application Load Balancer with ..."
[4]: https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization "Authorization"
[5]: https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices "Security Best Practices"
[6]: https://modelcontextprotocol.io/llms-full.txt "llms - full.txt"
[7]: https://docs.cloud.google.com/run/docs/configuring/services/secrets "Configure secrets for services | Cloud Run"
[8]: https://docs.cloud.google.com/run/docs/securing/ingress "Restrict network endpoint ingress for Cloud Run services"
