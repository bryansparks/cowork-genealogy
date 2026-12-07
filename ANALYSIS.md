# Architecture & Code Quality Analysis — `cowork-genealogy` MCP Server

**Repo:** PioneerAIAcademy/cowork-genealogy (cloned 2026-12-07)
**Scope:** Architecture review + code quality review of the MCP server (`packages/engine/mcp-server`, with supporting packages), as a candidate basis for a FamilySearch MCP server exposed to third-party AI assistants via connectors.
**Method:** Two independent read-only reviews (architecture mapping, code quality) cross-checked against the source tree; headline claims independently verified (tool count, file sizes, plugin contents, dispatch chain).

---

## Executive Summary

**Verdict: a genuinely well-engineered alpha — production-grade discipline, top-decile for its stage — that is mid-transition between two architectures.** The shipped server is a **39-tool, stateless, read-only FamilySearch wrapper** (stdio for desktop, Streamable HTTP for hosted use), but ~12,100 LOC of a removed "old stack" (writer tools, project files, plugin machinery) still compiles into the shipped `.mcpb` artifact, unreachable from any entrypoint, and three major docs still describe the removed stack as current.

For the purpose at hand — a basis for a FamilySearch MCP server behind assistant connectors — this repo is a **strong candidate and a significant head start**, provided the auth front door is rebuilt for OAuth 2.1 + dynamic client registration and the transition debt is cleaned up. See "Fit Assessment" at the end.

---

## Part 1 — Architecture Review

### Headline finding

The repo is mid-transition. `docs/catalog.md:9-14` documents that the plugin/writer stack "was removed from main; they live at the `old-server` tag," and the code agrees (`record-read.ts:99`: "reads and writes no project state (#4961): a stale `projectPath` is never passed on"). But:

- **~16% of the package (44 files / ~12,098 LOC) is unreachable old-stack code that still ships in the `.mcpb`** — including `utils/research-log-write.ts` (3,577 lines), `utils/search-ranking.ts` (1,274), `utils/question-state.ts` (1,021), and the whole staging/`.scores` machinery. `validation/validator.ts` (3,127 lines) is reachable only because `locality-survey.ts:14` imports one enum constant from it.
- **The docs describe the removed product as current**: `docs/architecture.md` (2,594 lines, self-described as authoritative) claims 2 skills and 31 agents under `plugin/`, writer tools, and `project-view.ts` — none of which exist on main. `DEVELOPMENT.md`'s "add a feature" recipe points at files that don't exist. README says **41 tools; the code and manifest have 39** (verified: `allToolSchemas` at `tool-schemas.ts:99-139` has exactly 39 entries).
- **A live operational suspicion:** `apps/server/proto/worker/options.py:189-192,855` still instructs the hosted model to call `project_create`, `research_log_append`, `tree_edit` — tools the shipped server does not serve. If that hosted flow is live, the model is being told to call tools that will return "Unknown tool."

### System map (as built)

```
Claude Desktop / Cowork / eval harness          Hosted web stack (apps/server, Python)
        │ stdio (build/index.js)                          │ Streamable HTTP (build/http.js :8787)
        ▼                                                 ▼
src/index.ts (LOCAL principal)          src/http.ts → http-server.ts (bearer auth,
        └────────────┬─────────────────┐   per-request patron identity, zero process state)
                       ▼                 ▼
                 src/server.ts — ListTools (allToolSchemas, 39) + 39-arm
                                if/try/catch CallTool dispatch
                       │
        ┌──────────────┼───────────────────────┐
        ▼              ▼                       ▼
   src/tools/*.ts   src/utils/* (123 files)  src/auth/*
   tool fns+schemas domain logic, fs-fetch,   OAuth loopback :1837,
   (thin→fat)      http retry/budget, compact  tokens.json in ~/.familysearch-mcp
        │
        ▼
   utils/fs-fetch.ts → utils/http.ts → FamilySearch API, FS Wiki, Wikipedia, external sites
```

Two entrypoints share one dispatch chain. The hosted E2B tools image runs the *same* `build/http.js` artifact as desktop (`apps/server/proto/tools/Dockerfile:58`).

### How the MCP layer is organized

- **Registration is "three-touch and test-pinned."** A tool = schema + handler in `src/tools/<name>.ts`; a row in `allToolSchemas` (`tool-schemas.ts:99-139`); a dispatch arm in `server.ts:140-537`. Packaging tests fail if any of the three drift.
- **Dispatch is a hand-written 39-arm if-chain** (`server.ts`, 548 lines), each arm casting `request.params.arguments as unknown as X` with **no runtime input validation at the boundary** — only unknown-key rejection with Levenshtein "nearest parameter" suggestions (`rejectUnknownArgs`, `server.ts:132`; `utils/unknown-args.ts` admits "types and nested objects are still each handler's job" at :7).
- **Result envelopes are a designed subsystem** (`src/tool-result.ts`): thrownToolResult vs. writerToolResult, refusal/fault marking via WeakSet, RoutineAnswer vs. fault distinction — with the `ok:false`-reads-as-success bug it fixed documented with measured incidence ("one in seven research_append calls were invisible").
- **Principal-as-explicit-parameter is the best idea in the package** (`auth/principal.ts:1-16`): every credential read takes an explicit `Principal` parameter, precisely because the old implicit-global approach produced a two-user impersonation race. The comment explains why a parameter beats `AsyncLocalStorage` (fails-to-compile vs. silently-works-at-n=1) — architecture-as-documentation.

### Integration boundaries

- **FamilySearch is cleanly wrapped** at `utils/fs-fetch.ts`: token injection, retry budget, 401 re-read (never refresh — `fs-fetch.ts:13-14`, a measured revocation bug), per-user 429 pause, status recording. `no-bare-fetch.test.ts` pins the seam structurally. One *documented* leak: the process-wide request budget sits in `fetchWithTimeout`, and `fs-budget.ts:15-17` honestly lists the calls that bypass fsFetch (place-api, memories, images, refresh).
- **OAuth login** is a loopback-callback browser flow (127.0.0.1:1837) with atomic 0o600 temp-file-rename token writes (`tokenManager.ts:26-45`). `login.ts:24` carries process-global `pendingAuthUrl` — acceptable in the one-user stdio process, a smell on shared surfaces.
- **Storage seam is exemplary but orphaned**: `store/project-store.ts` (FS desktop / Pg+S3 hosted, deliberately-failing unbound default, path sanitization, `no-fs-outside-store.test.ts`) — since the project tools were dropped, **no registered tool calls it**.
- **Other integrations:** FS Wiki sidecar, Wikipedia, external-links sites, FS image/jpeg pipelines. No browser automation in the engine. OCR is FS's own AI-transcribed fulltext plus dev fixtures.

### Top 5 architectural strengths

1. **Principal-as-explicit-parameter** — multi-user correctness designed into the type system, with the motivating bug written down at the seam.
2. **The FamilySearch fetch seam** (`fs-fetch.ts` / `http.ts`) — retry, budget, 401-reread-not-refresh, per-user throttling in one place, pinned by structural tests rather than convention.
3. **Structural test guardrails over convention**: ~25 `tests/packaging/` tests pin manifest↔schema↔dispatch sync, forbid `fs` outside the store, forbid bare `fetch`, even check doc figures against measured data.
4. **Two entrypoints, one dispatch, zero patron state on the shared path** — the stdio/HTTP split is the right shape; desktop and hosted run the same artifact.
5. **LLM cost discipline as a first-class architectural input**: measured compact-JSON savings (27.9% of bytes, `server.ts:119-128`), centralized response compaction (`utils/staged-compaction.ts`) so the eval harness runs the same reduction code, per-tool token budgets.

### Top 5 weaknesses / risks

1. **~16% of the package is unreachable old-stack code that still ships** in the `.mcpb`. Not free to delete — the eval harness imports `build/utils/research-log-write.js` directly (`eval/harness/harness/mock_mcp.py:545,2663`) — but the package currently carries two architectures.
2. **The docs are a liability**: `architecture.md` presents the removed stack as today; `DEVELOPMENT.md`'s recipe visits nonexistent files; README miscounts tools (41 vs. 39); `catalog.md` rows promise staging that the tools explicitly ignore. The repo's own "anchor rules structurally" doctrine is inverted here.
3. **Fat tool modules with tool-to-tool coupling and no service layer**: `person-warnings.ts` is 5,634 lines with the handler only appearing at :5500 (~5,400 lines of warning-rule logic inside a tool file); tools import each other directly (`person-warnings.ts:11` imports `readPerson` from `person-read.ts`), so `src/tools/` is an implicit dependency graph, not a layer.
4. **No runtime input validation at the MCP boundary** — for a server whose entire input comes from an LLM, the most exposed seam in the design.
5. **Single-file concentration in the hosted door**: `http-server.ts` (1,060 lines) holds worker/connector authorization, per-user call slots, claim-fence parsing, the `/img` token route, and health endpoints — the file every hosted change lands in.

### Lifecycle / state assessment

Current main is clean: all 39 tools are pure reads plus login/logout/auth-status; the only persisted state is `~/.familysearch-mcp/` (atomic, 0o600). The old stack's file-based design (validate-before-persist writers, host-staged sidecars so raw payloads never round-trip through the model) was good design — it now lives only at the `old-server` tag, in the orphaned code, and in stale docs. The soundness question today is transition hygiene, not the design itself: the removal (#4961) left tools that accept-and-ignore `projectPath`, staging utils nobody calls, and hosted prompts naming dead tools. **Finishing that subtraction is the highest-leverage architectural work available.**

---

## Part 2 — Code Quality Review

**Verdict: well-maintained alpha with production-grade engineering discipline — emphatically not a rough prototype.** Top decile for comment quality, test architecture, and CI rigor. Weaknesses are specific and fixable.

### Type safety
- `strict: true` everywhere; no `noUncheckedIndexedAccess` / `exactOptionalPropertyTypes` (minor, given low assertion density).
- Non-null `!` assertions: only 41 across 229 src files — very good.
- `as unknown as`: 55 total, 39 of which are the identical blind cast in `server.ts`'s dispatch arms — the compiler has no say over tool args.
- `: any`: 511 across 60 files, but heavily concentrated in ~5 files parsing **untrusted model-authored JSON** (`validation/validator.ts:42`, `utils/question-state.ts:48`, `utils/research-log-write.ts:35`, `utils/persona-copy.ts:19`, `utils/unanchored-persons.ts:17`) — the one place a typo-key can hide from the compiler. **Important.**

### Input validation
- No Zod in mcp-server src (it exists only as an SDK override). Argument **names** guarded centrally with excellent UX (Levenshtein suggestions); argument **types** validated per-tool, unevenly (~9 tools have a dedicated `validateInput`; `person-search.ts:103` is the good end). **Nothing centrally parses args against inputSchema before dispatch — the single biggest structural gap.**

### Error handling — a standout
- Full taxonomy in `src/tool-result.ts` (see above). Zero empty catch blocks; the two deliberate swallows carry "Deliberately swallowed" comments (`utils/http.ts:146`).
- `src/utils/http.ts` is among the best fetch wrappers reviewed: timeout covering headers **and** body (`http.ts:108-139`), retry budget with Retry-After and jittered backoff (`fetchWithRetry`, :313), socket-drain on abandoned undici bodies (:367, :405), error-cause chain walking (:196), fs-budget slot consumed before any network I/O. Comments cite measured latencies and issue numbers.

### Testing — strong
- **229 test files vs 229 src files** in mcp-server alone; every tool, auth module, store backend, and HTTP entrypoint has a suite. apps/server: ~34 src vs ~100 test files.
- Tests are offline (fetch mocked); a 60+ file "packaging" meta-suite enforces repo invariants (manifest↔schema parity, enum drift, no bare fetch, no fs outside the store, tool-description length, doc-links resolving every backticked citation) — this is why docs stay mostly accurate.
- CI (`engine-tests.yml`): build+typecheck (unavoidable via `pretest`), vitest, stdio smoke of the real built artifact, `.mcpb` bundle verification, full Pg+S3 store arm, keyless-AWS S3 arm — plus post-run grep verification that the offline filter actually applied (guards against dark-CI failure modes).

### Complexity hot spots
- `validation/validator.ts` (3,127 lines) — long but organized, heavily commented; most likely to grow unboundedly. `build-external-search-url.ts` (1,681, largely curated site template data), `catalog-search.ts` (1,324, budgeted answer shaping), `pg-s3-project-store.ts` (1,278), `http-server.ts` (1,060) all read as long-but-clear.
- `src/server.ts` (548): 39 near-identical 13-line arms — clear today, pure boilerplate; the largest real duplication.

### Dead code / duplication
- `packages/engine/old-stack-runtime` is **live** (referenced by CLAUDE.md, CI path filters, docker-compose) — not cruft.
- `mcp-server/dev/` (~100 probe scripts) is deliberate, excluded from build, documented.
- No meaningful copy-paste across tools; helpers aggressively shared (`utils/search-helpers`, `fs-fetch`, `share-budget`).

### Repo hygiene
- **Important: no ESLint/Prettier/Biome for the engine at all** — ~73K lines with no lint or format gate; `make lint` covers only apps/electron and eval/app (acknowledged at `Makefile:298-301`). Nothing checks for floating promises.
- Dual package managers (root pnpm + engine npm lockfile) is deliberate and guarded in CI. pnpm overrides pin patched deps. No pre-commit hooks — defensible given CI rigor.

### Security-adjacent (quick pass)
- `auth/fernet.ts` is textbook: HMAC verified **before** decrypt with `timingSafeEqual` (:77-78), length-before-substring checks, padded base64 for Python `cryptography` compat, pinned cross-language test vector. Dev key documented as intentionally public with startup refusal on non-loopback hosts.
- Path traversal: two-layer guard — resolve-based `isInsideProject` (FS store) and string-normalizing `assertRelativeRef` (DB backend; catches NUL, backslashes, drive letters, `..`). `ProjectEscapeError` surfaced distinctly from "not found."
- Temp files: dot-prefixed `.<name>.tmp-<uuid>` siblings with atomic rename and failure-path cleanup.
- No tokens or codes logged; no hardcoded secrets beyond the documented dev key.

---

## Part 3 — Synthesis: prioritized improvements

Both independent reviews converged on the same top structural gap from different directions — which gives item 1 unusual weight.

1. **Typed dispatch table + central input validation.** One change (a `Map<toolName, {schema, handler, envelope}>`, parse args against the schema at dispatch) deletes the 548-line if-chain, removes 39 `as unknown as` casts, closes the unvalidated boundary, and makes adding a tool a one-line registration.
2. **Finish the old-stack subtraction.** Delete or quarantine the ~12,100 unreachable LOC (fix the eval-harness imports at `mock_mcp.py:545,2663`), reconcile `architecture.md` / `DEVELOPMENT.md` / `catalog.md`, fix the README count (41→39), and fix `options.py`'s dead tool references.
3. **Add ESLint** (typescript-eslint strict-type-checked + no-floating-promises) — the only unguarded layer of the largest package.
4. **Extract a service layer from the fat tools.** `person-warnings`' 5,400 lines of domain logic, search ranking, place resolution deserve to be callable without instantiating "a tool."
5. **Migrate the untrusted-JSON readers to `unknown` + narrowing helpers** (~40% of all `any` lives in 5 files); split `validator.ts` by document section; turn on `noUncheckedIndexedAccess`.

---

## Part 4 — Fit Assessment: basis for a FamilySearch MCP server behind assistant connectors

**Question:** Does this server look like a viable basis for exposing FamilySearch resources/services to third-party AI assistants (via per-assistant connectors), replacing assistants' ad-hoc website navigation?

**Answer: Yes — a strong basis and a major head start, with one significant rebuild (the auth front door) and the transition debt to clean up.**

### What transfers directly

- **The 39-tool read-only surface is close to the right product for this use case.** Search (indexed, fulltext, images, collections, wiki), person/record reads, tree analysis (warnings, gaps, impossible dates, same-person), locality/reference guidance — read-only is exactly the right posture for a public, assistant-facing FS surface: no risk of assistants mutating patron trees.
- **The hosted Streamable HTTP path already exists** (`src/http.ts` → `http-server.ts`, per-request patron identity via headers, zero process state, per-user call slots, claim-fence). Remote MCP connectors speak Streamable HTTP — the transport shape is already right.
- **Principal-per-request is precisely the multi-patron correctness property** an assistant-facing server needs; it was designed in response to a real impersonation race, not aspirationally.
- **The fs-fetch/http seam** (retry budget, per-user 429 pause, 401 re-read) is the right choke point for rate-limiting and abuse control when many assistants drive many patrons' traffic.
- **Token-budget discipline** (compaction, per-tool caps, measured byte savings) matters more, not less, when the consumer is a third-party assistant with unknown context windows.
- **The eval harness, structural test guardrails, and offline test architecture** are assets few teams would rebuild this well.

### What must be built or rebuilt

1. **Auth front door (the big one).** Desktop OAuth is a loopback browser flow (`127.0.0.1:1837`); the hosted path authenticates *the control plane's* worker, not end patrons. Assistant connectors require **OAuth 2.1 + PKCE with dynamic client registration** per the MCP Authorization spec, token audience/scoping per patron, and token storage server-side (the orphaned Pg-backed store is a starting point). This is a new front door at the existing `http-server.ts` seam — and that file (1,060 lines) is already the "split me" candidate.
2. **Finish the transition debt first.** Shipping 16% dead code and docs that describe a different product is actively hostile to adaptation; the subtraction (Part 3, item 2) is the prerequisite, not polish.
3. **Central input validation** (Part 3, item 1) — non-negotiable when inputs come from third-party models you don't control.
4. **Connector-per-assistant is mostly configuration, not code** — that's the point of MCP. The per-assistant work is registration, discovery, and conformance testing against each assistant's connector runtime, plus possibly response-size/budget profiles per consumer.

### Caveats

- **Governance, not engineering:** exposing FS data through third-party assistants is a FamilySearch policy question (API terms, patron consent, living-people data — the README itself warns "Don't enter information about living people. Nothing is encrypted yet."). The repo inherits none of those answers.
- **License:** Apache 2.0 — permissive for building on, including commercially.
- **Provenance:** the project is an alpha from a third party (Pioneer AI Academy); evaluate it as a *fork/starting point* with its history intact, and re-verify the FamilySearch API usage against current FS API terms before exposing it publicly.
- **Scale:** the hosted path exists but is single-tenant-ish in design (one control plane, one tools image). A connector-facing public service needs horizontal scale, observability, and abuse controls beyond what's here.

**Bottom line:** as a foundation, this repo gives you ~80% of the hard, well-tested machinery — the FamilySearch seam, the tool catalog, the MCP plumbing, the eval infrastructure, and the multi-patron correctness design. The remaining 20% (OAuth 2.1/DCR front door, transition cleanup, validation hardening, and the scaling/governance work) is well-scoped and this analysis gives you the map for it.

---

*Analysis produced 2026-12-07 from the cloned repo at `~/projects/gen_research_cowork` (default branch at time of clone). All file:line references verified against that snapshot.*
