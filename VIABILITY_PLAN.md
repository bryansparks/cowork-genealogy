# FamilySearch MCP Server — Viability Plan

**Companion to:** `ANALYSIS.md` (architecture & code quality review of the candidate base, `PioneerAIAcademy/cowork-genealogy`)
**Author's context:** Bryan Sparks — FamilySearch assignment to expose FS resources/services to AI assistants (Meta's Muse, Grok Bots, Anthropic's Duet, DOTS) via MCP, replacing assistants' ad-hoc website navigation.
**Date:** 2026-12-07
**Status:** Draft for internal review

---

## 1. Executive Summary

AI assistants are already using FamilySearch — by scraping and navigating the public website inside their UIs. That path is fragile (site redesigns break assistants silently), unauthenticated where patron data is concerned, invisible to our telemetry, and outside our terms-of-service control. **An MCP server turns that same demand into a governed product surface:** a stable, versioned, read-only tool API that any assistant can connect to through its connector runtime, with per-patron identity, per-assistant quotas, and complete observability.

**Recommendation:** Fork `cowork-genealogy`'s MCP server (Apache 2.0) as the foundation. It provides ~80% of the hard machinery — a 39-tool read-only FamilySearch surface, a Streamable HTTP transport with per-request patron identity, a disciplined FS API seam with retry/budget/throttling, and an unusual-for-its-stage test and eval infrastructure. Build the missing 20%: an **OAuth 2.1 authorization front door** per the MCP spec, transition-debt cleanup, input-validation hardening, and a connector program with per-assistant conformance testing.

**Success is defined by effective assistant use, not endpoint existence** (Section 8): connectors integrated, patrons linking their FS accounts, research tasks *completed* per session, answer quality benchmarked against golden tasks, and cost per successful answer trending down — with a measured baseline of the website-scraping status quo to prove the "better way" claim.

---

## 2. Strategic Context — Why MCP, Why Now

### The current problem

| Dimension | Assistants scraping the website | Assistants via MCP |
|---|---|---|
| Stability | Breaks on any site redesign; failures are silent | Versioned tool contracts; breakage is visible and versioned |
| Identity | None (public pages only) or patron credentials in prompts | OAuth 2.1 per-patron tokens with explicit consent |
| Telemetry | Zero visibility into what assistants do | Every tool call attributable, rate-limited, logged |
| Cost to FS | Uncontrolled crawl load | Per-assistant and per-patron quotas at one seam |
| Terms | Uncontrolled | Enforceable at the door (register, authenticate, rate-limit) |
| Capability | Limited to what a browser can see | Purpose-built tools: fulltext search, image reads, tree analysis |
| Quality | Assistant improvises from page HTML | Structured, compact, budget-aware tool outputs designed for LLM consumption |

The assistant ecosystem has converged on MCP as its tool protocol, and remote connectors (Streamable HTTP + OAuth) are how hosted assistants reach external services. Building the server once serves every compliant assistant; building "connectors" per assistant is then largely registration and conformance work, not bespoke integration.

### What the candidate base gives us (from `ANALYSIS.md`)

- **39 read-only tools** over the FS API: indexed/fulltext/image search, person and record reads, tree analysis (impossible dates, gaps, same-person, source checks), locality guidance, Research Wiki answers. Read-only is the right first posture — no assistant can mutate a patron tree.
- **Streamable HTTP path already built** (`src/http.ts` → `http-server.ts`), per-request patron identity, zero process state — the transport shape remote connectors require.
- **Explicit-`Principal` design** — multi-patron correctness was designed in response to a real impersonation race (`auth/principal.ts`).
- **The fs-fetch/http seam** — retry budget, per-user 429 pause, 401 re-read: the natural choke point for quotas and abuse controls.
- **LLM-cost discipline** — response compaction, per-tool token budgets, measured byte savings: critical when consumers are third-party models with unknown context windows.
- **Eval harness + 229-file test suite** with structural invariant tests — the seed of a connector conformance and quality benchmark program.

### What must be built

1. An OAuth 2.1 authorization front door (Section 4) — the only major rebuild.
2. Transition-debt cleanup on the base (~12K LOC of dead code, docs describing a removed stack).
3. Central input validation (inputs come from third-party models).
4. A connector program, conformance suite, and measurement infrastructure (Sections 6, 8).

---

## 3. Target Architecture at FamilySearch Scale

```
   AI Assistants (Muse, Grok Bots, Duet, DOTS, future) via their connector runtimes
        │  Streamable HTTP + Bearer tokens (per-patron)
        ▼
   ┌─────────────────────────────────────────────────────────┐
   │  FS MCP Front Door  (load-balanced, multi-region)       │
   │  • RFC 9728 protected-resource metadata                 │
   │  • Token validation (audience-bound, per RFC 8707)      │
   │  • Principal → patron identity mapping                  │
   │  • Per-assistant + per-patron quota enforcement         │
   │  • Telemetry: per-tool, per-assistant, per-patron        │
   └──────────────┬──────────────────────────────────────────┘
                  ▼
   MCP Server (fork of cowork-genealogy engine)
   39+ read-only tools → fs-fetch seam (retry/budget/throttle)
                  ▼
   FamilySearch Platform APIs (search, tree-read, images, wiki)
        ▲
        └── FS Identity Platform (OIDC) issues patron tokens
            via the MCP authorization front door
```

Key architectural decisions to make (each is a decision point, not an assumption):

| # | Decision | Options / considerations |
|---|---|---|
| D1 | **Authorization server** | Use FS's existing identity platform (OIDC/OAuth) as the AS vs. deploy a dedicated AS (e.g., an OAuth2/OIDC server) fronting FS identity. The AS issues patron tokens; the MCP server remains a pure resource server. Strongly prefer reusing FS identity so patron account, consent, and revocation semantics stay in one place. |
| D2 | **Hosting** | Reuse the base's hosted path (single tools image) as pilot vs. horizontally-scaled multi-tenant deployment on FS cloud infra. Pilot first, scale after connector #1 proves out. |
| D3 | **Token storage** | Access tokens stay at the assistant (short-lived); server-side session state (refresh-token escrow, patron↔assistant link records) in the Pg store the base already provides but currently no tool uses. |
| D4 | **Scope model** | Start with one read-only scope bundle; add finer scopes (`search`, `person:read`, `tree:read`) as tool count grows; step-up authorization (spec §Step-Up) means we can start narrow without trapping patrons in re-consent loops. |
| D5 | **Server identity per assistant** | Same server for all assistants (uniform contract, per-assistant telemetry keyed by client) vs. per-assistant deployments. Uniform is cheaper to run; per-assistant only if an assistant's runtime demands special behavior. |

---

## 4. OAuth 2.1 Work Outline (the big build)

*Grounded in the MCP Authorization specification, 2026-07-28 revision ([spec](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)).*

### 4.1 What the spec requires (MUST items)

An MCP server over HTTP acts as an **OAuth 2.1 resource server**:

1. **Protected Resource Metadata (RFC 9728)** — serve `/.well-known/oauth-protected-resource` advertising: our canonical URI, the AS location(s), `scopes_supported`, supported auth methods. This is the discovery entry point for every assistant connector.
2. **AS discovery support** — the AS must expose OAuth 2.1 AS metadata (RFC 8414) or OIDC discovery; clients must be able to find its endpoints.
3. **Token validation per OAuth 2.1 §5.2**, including:
   - **Audience binding (RFC 8707)**: only accept tokens whose `aud` is our canonical server URI; never accept or transit tokens minted for other resources.
   - 401 with `WWW-Authenticate` on missing/invalid/expired tokens; 403 + `error="insufficient_scope"` + required `scope` on insufficient permission.
4. **PKCE (S256)** everywhere — public assistant clients are the norm; no client secrets.
5. **`iss` parameter (RFC 9207)** in authorization responses to prevent mix-up attacks; validate with no URI normalization beyond exact string comparison.
6. **Scope challenges in one shot** — when a patron's token lacks a scope, emit *all* scopes needed for the requested operation in a single `WWW-Authenticate` challenge (spec: incremental one-scope-at-a-time challenges are explicitly discouraged).
7. **Client registration mechanisms**, in spec priority order:
   - **Pre-registration** (we register known assistants out-of-band — the right default for launch partners), then
   - **Client ID Metadata Documents** (HTTPS-URL client IDs per the CIMD draft — the current spec's recommended open path), then
   - **Dynamic Client Registration (RFC 7591)** — now **deprecated** in the spec, kept only for backward compatibility. *Note: this is a recent change (2026-07-28 spec revision); plan for CIMD, not DCR, as the open registration story.*

### 4.2 Where it lands in the codebase

The base already has the right seams; this is a front-door build, not a rewrite:

| Work item | Location in the base | Notes |
|---|---|---|
| Metadata endpoints (`/.well-known/oauth-protected-resource`, health, AS pointer) | New module at the `http-server.ts` seam | `http-server.ts` (1,060 lines) is already the "split me" candidate — do the split as part of this work: auth, quota, telemetry, routing become separate modules behind one door |
| Bearer-token validation → `Principal` | `src/auth/principal.ts` | The explicit-Principal pattern was *designed* for this; token introspection/validation becomes a new `PrincipalSource` beside the existing LOCAL/worker sources |
| Patron ↔ token session store | `src/store/` (Pg/S3 seam already built and tested, currently orphaned) | Refresh-token escrow, patron↔assistant link records, revocation registry. The orphaned store becomes load-bearing again — its two-layer path sanitization and atomic-write discipline are already in place |
| 401/403 + scope challenge responses | dispatch layer (`server.ts`/`http-server.ts`) | Fold into the dispatch-table refactor (ANALYSIS.md §Part 3 item 1) so scope requirements are declared per-tool, not per-arm |
| Quotas per assistant + per patron | `fs-budget` / `fs-fetch` seam | Already the choke point for per-user 429 pauses; extend to per-assistant budgets keyed by the registered client |
| Login/logout tools | `src/tools/login*` | Desktop loopback flow remains for the stdio path; the hosted path's login becomes: 401 → browser consent on FS identity → token. Assistants never handle FS credentials — only our tokens |

### 4.3 Flow (assistant connector, patron's first use)

1. Assistant's connector hits our MCP endpoint without a token → **401** + `WWW-Authenticate` with `resource_metadata` URL.
2. Connector fetches Protected Resource Metadata → finds our AS → fetches AS metadata.
3. Client registration: launch partners pre-registered; open ecosystem via **CIMD**.
4. Connector opens the patron's browser to the AS authorization endpoint: `resource=<our canonical URI>`, PKCE `code_challenge` (S256), minimal scopes; patron signs in with their **FamilySearch account** and consents ("Connect [Assistant] to your FamilySearch research").
5. Callback with code + `iss`; connector validates issuer, exchanges code (+ `code_verifier` + `resource`) for an access token (short-lived) and, if granted, a refresh token.
6. Every MCP request thereafter: `Authorization: Bearer <token>`; we validate audience + scope, resolve the `Principal` (patron + assistant client), enforce quotas, and dispatch.

Revocation: patron disconnects in the assistant (or in FS account settings) → token/refresh revocation → the door rejects with 401.

### 4.4 Effort shape

- **New code:** metadata endpoints, token validation, session/consent store, quota keys, scope-challenge plumbing, door-module split. Moderate; the hard parts (Principal threading, store seam, budget seam) exist.
- **Integration work:** with the FS identity platform (D1) — the largest external dependency; needs the identity team's OIDC/OAuth surface or a dedicated AS in front of it.
- **Security review:** token theft, confused-deputy, open-redirect, and CIMD security considerations are normative in the spec — plan a dedicated security review pass before any external pilot.

---

## 5. Prerequisite Engineering on the Base (do these first or alongside)

From `ANALYSIS.md` Part 3, in order:

1. **Finish the old-stack subtraction** — delete/quarantine the ~12,100 unreachable LOC still shipping in the artifact; fix eval-harness imports (`eval/harness/harness/mock_mcp.py:545,2663`); reconcile `architecture.md`/`DEVELOPMENT.md`/`catalog.md`; fix the README tool count (41→39) and the dead tool references in `apps/server/proto/worker/options.py:189-192`.
2. **Typed dispatch table + central input validation** — a `Map<toolName, {schema, handler, envelope}>`; parse arguments against each tool's schema at dispatch. Non-negotiable once inputs come from third-party models. Do this *before* adding scope declarations per tool so scope requirements live in the registration row.
3. **Add ESLint** (typescript-eslint strict-type-checked, no-floating-promises) — the ~73K-line package currently has no lint gate.
4. **Extract a service layer from fat tools** (`person-warnings.ts` 5,634 lines etc.) — needed less for launch than for velocity later; schedule consciously.
5. **Migrate untrusted-JSON readers to `unknown` + narrowing**; split `validator.ts`.

Also verify all FS API usage against current FamilySearch API terms before external exposure — the base is a third-party alpha; we own conformance once we fork.

---

## 6. Connector Program (per assistant)

The point of MCP: the server is built once; each assistant is a **registration + conformance + launch** effort, not an integration project.

For each assistant (sequence with launch partners first):

1. **Register** the assistant's connector client (pre-registration for partners; CIMD once open).
2. **Conformance test** against a golden suite (extend the base's eval harness):
   - Auth: full 401→metadata→consent→token→call path, `iss` validation, audience rejection, revocation.
   - Protocol: initialize, tools/list, tools/call, error envelopes, tool-result taxonomy (the base's refusal/fault semantics are already good).
   - Task quality: a benchmark of golden research tasks (see §8) run through the assistant's own agent, graded on findings recovered and token cost.
3. **Launch** with per-assistant quota profile + telemetry tags.
4. **Monitor** a dedicated dashboard (§8); feed failures back into tool descriptions and examples (tool-description tuning is cheap and high-yield — the base already enforces description-length budgets structurally).

Ordering suggestion: start with the assistant(s) whose connector runtimes are most spec-compliant and whose users overlap most with family-history interest; use pilot findings to harden before broad rollout. (Which assistant goes first is a product decision — the plan works identically for each.)

---

## 7. Scale & Operations

- **Quotas:** per-assistant (partner agreements) and per-patron (fair use) enforced at the door and the fs-fetch seam. The base's per-user 429 pause is the pattern to extend.
- **Observability:** per-tool, per-assistant, per-patron telemetry keyed by Principal; the hosted path already records call status — formalize into metrics/dashboards. Alerts: auth-failure spikes, quota saturation, FS API error rates, token-revocation storms.
- **Cost:** token-compaction discipline (already in the base) keeps per-call cost down; FS API load per answered question is the number to watch vs. today's crawl traffic.
- **Multi-region/HA:** standard load-balanced stateless deployment; the zero-process-state design of the shared path makes this straightforward.
- **Abuse:** rate-limit keys per assistant+patron; anomaly detection on tool-call patterns; kill-switch per assistant client at the door.
- **Living people:** the README warns nothing is encrypted and advises against living-person data; policy and (if needed) technical mitigations are a governance gate before public launch (§9).

---

## 8. Success Metrics — "Effective Use by AI Assistants"

The measurement thesis: **success = patrons get correct, useful research help through assistants, at a cost FS can sustain, with zero safety incidents** — not "the endpoint exists." Metrics ladder:

| Layer | Metric | Target signal |
|---|---|---|
| **Reach** | Assistants with live connectors | 1 by pilot exit; ≥3 by GA |
| | Patrons who complete account linking (OAuth consent) | Consent-completion rate ≥80% of starts |
| | Active patrons per assistant per week | Growing; retention ≥40% month-2 |
| **Usage quality** | Tool-call success rate (non-fault, non-refusal) | ≥95% steady-state |
| | Task completion rate on golden research benchmark | Rising per assistant; the primary quality gate |
| | Auth friction: 401-retry storms, re-consent events | Near-zero after step-up auth |
| **Efficiency** | Tokens per completed golden task | Declining (tooling + description tuning) |
| | FS API calls per completed task | ≤ the website-scraping equivalent (baseline §8.1) |
| | Latency p50/p95 per tool call | Within SLA; no assistant timeouts |
| **Outcome quality** | Answer correctness on golden tasks (graded, human-calibrated — the base's eval-harness grading patterns apply) | ≥ agreed threshold per task class |
| | Citation fidelity (records cited match records found) | ≥95% |
| | Patron follow-through (opens the cited record on FS) | Nonzero and growing — evidence the tool drives engagement, not replacement |
| **Safety** | Living-person data incidents | **Zero — absolute gate** |
| | Abuse/rate-limit events, revoked tokens, security findings | Trending down; every finding has a disposition |

### 8.1 The baseline that proves "better way"

Instrument (with legal/policy sign-off) the current status quo for one quarter: crawl load from assistant user-agents, failure modes when the site changes, and zero-visibility into assistant behavior. Post-launch, the same questions answered through MCP telemetry — attribution, quotas, stability across site changes, and cost per answered question — are the before/after story for leadership.

### 8.2 Measurement infrastructure

- **Extend the eval harness** into a standing benchmark: golden research tasks (the repo's e2e fixtures are the pattern), run per-assistant per-release, graded on findings recovered + token cost.
- **Connector conformance suite** (§6) doubles as regression protection for our own protocol changes.
- **Per-assistant dashboards** on the Principal-keyed telemetry (§7).
- **Quarterly genealogist calibration** of the answer-correctness grader — the repo's judge-annotation workflow is a starting model.

---

## 9. Governance & Policy (gates, not engineering)

1. **API terms & partner agreements** for each assistant vendor (data handling, retention, living-people policy, rate ceilings) — before that assistant's connector goes live.
2. **Patron consent language** at the OAuth screen — what the assistant may read, for how long, how to disconnect.
3. **Living-people data** — policy decision first; possibly a technical guard later (the read-only scope model keeps this tractable).
4. **Open registration** (CIMD) for assistants we don't have agreements with — open by default or partner-only at first, is a product/policy choice.
5. **Fork provenance** — Apache 2.0 base; keep attribution and decide upstream-contribution posture (the base is actively developed; a healthy upstream relationship saves us merge pain).

---

## 10. Phased Roadmap

| Phase | Scope | Exit criteria |
|---|---|---|
| **0 — Fork & stabilize** | Transition-debt cleanup (§5.1), dispatch table + validation (§5.2), ESLint; internal build+CI green | Zero dead-code in artifact; docs match code; golden suite runs |
| **1 — Auth front door** | §4: metadata, AS integration (D1), token validation, session store, quotas, door split; security review pass | Conformance suite passes; security review closed |
| **2 — Pilot** | One assistant connector (pre-registered); internal patrons; golden-task benchmark; dashboards | Consent-completion ≥80%; task-completion benchmark set; zero safety incidents; FS API terms sign-off |
| **3 — Rollout** | 2nd and 3rd assistants; CIMD open registration (if policy approves); quota agreements; baseline-vs-MCP report | ≥3 live connectors; usage-quality metrics at target; leadership review |
| **4 — Scale & iterate** | Multi-region HA; tool additions driven by telemetry (the "where are the records" and wiki tools are the engagement surface); scope refinement | Sustained SLOs; cost per answered question declining; roadmap from measured demand |

---

## 11. Risks & Mitigations

| Risk | Likelihood/Impact | Mitigation |
|---|---|---|
| FS identity platform can't act as spec-compliant AS | Unknown / blocks Phase 1 | Early spike (decision D1); fallback dedicated AS in front of FS identity |
| Base repo is a third-party alpha; upstream churn | High / medium | Own the fork from day one; pin a tag; decide upstream posture early |
| Assistants misuse tools (prompt-injection via record text, scope creep) | Medium / high | Read-only scope; input validation at dispatch; refusal/fault taxonomy (already strong); tool-description tuning; monitor refusals per assistant |
| Token theft / confused-deputy | Low / high | Audience binding (RFC 8707), `iss` validation (RFC 9207), short-lived tokens, spec security-considerations review before pilot |
| Living-people exposure | Medium / **gate** | Policy first; read-only narrow scopes; zero-tolerance metric |
| Cost overrun (tokens + FS API load) | Medium / medium | Compaction + per-tool budgets (in base); per-assistant quotas; cost metric from day one |
| Spec churn (DCR→CIMD happened this year) | High / low | Track MCP spec revisions; conformance suite re-run per revision |

---

## 12. Rough Effort (T-shirt sizing, to be refined)

| Workstream | Size | Notes |
|---|---|---|
| Phase 0 fork & stabilize | M | Well-scoped by ANALYSIS.md; the repo's own docs/tests make this unusually mechanical |
| OAuth front door | L | The one big build; external dependency on identity platform (D1) is the schedule risk |
| Conformance + golden benchmark suite | M | Extends existing eval harness |
| Per-assistant connector launch | S–M each | Registration, quota profile, dashboard, vendor agreement (policy track may dominate) |
| Ops (dashboards, quotas, alerts) | M | Mostly formalizing patterns that exist |

---

*Prepared 2026-12-07. Spec citations: MCP Authorization Specification, 2026-07-28 revision (modelcontextprotocol.io); RFC 9728, RFC 8414, RFC 8707, RFC 9207, RFC 7591, OAuth 2.1 draft-13. Codebase references verified against the cloned snapshot per ANALYSIS.md.*
