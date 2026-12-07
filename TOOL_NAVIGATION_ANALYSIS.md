# Tool Navigation Analysis — How AI Assistants Navigate a 39-Tool MCP Server

**Companion to:** `ANALYSIS.md` (base-code review) and `VIABILITY_PLAN.md` (roadmap)
**Question addressed:** This MCP server exposes 39 tools. How would an AI assistant (e.g., Meta's Muse) navigate them effectively through its connector runtime, and what should the server do about it?
**Date:** 2026-12-07
**Evidence:** Measured from the cloned source tree (description sizes, packaging-lint docstrings, usage-corpus notes cited in test comments) plus the MCP specification and official client best-practices docs.

---

## 1. The mechanics: what an assistant actually sees

When an assistant connector connects, it fetches `tools/list` **once** and injects every tool's name, description, and input schema into the model's tool-calling surface. The definitions stay resident for the whole conversation. Critically, **the MCP spec has no server-side tool search** — the "Dynamic Tool Discovery" proposal (SEP-1821) was closed, the community position being that tool selection is a client/research problem, not a protocol feature. Progressive discovery (deferred tool injection + a searchable catalog) exists only as a **client-side pattern** in the official MCP client best practices. A third-party assistant's connector runtime decides whether to use it — not the server.

So the honest answer to "how would Muse navigate 39 tools" is: **by reading the menu, every turn.** The server's job is to make the menu navigable and to design for the failure modes.

## 2. The measured menu

Description text measured from `packages/engine/mcp-server/src/tools/` (string literals in JSON-Schema `description:` fields):

| Tool | Description size | Note |
|---|---|---|
| `record_search` | ~13,300 chars | Extreme outlier — 40+ parameters, each carrying guidance; total pinned by the repo's own lint (`tool-description-length.test.ts`) |
| `person_search` | ~4,900 chars | |
| `convert_calendar` | ~2,000 chars | |
| Other 36 tools | ~100–1,100 chars each | Reasonable |

Totals: ~28K+ measured characters of description prose (~10K tokens), likely ~35–40K actual including template literals; the full `tools/list` payload (descriptions + schema structure + names + enums) is realistically **~15–20K tokens**.

Context for that number:

- At a 200K-context assistant, that's **~8–10% of the window** — above the 1–5% threshold at which MCP best practices suggest hosts move to progressive discovery.
- Community experience cited in the spec discussions: **tool-selection accuracy degrades meaningfully past ~30–50 tools**. At 39 tools this server is inside the workable band, near its top. Some models/hosts also cap tool counts (e.g., 128) — not a risk here — but token budgets in hosted assistant runtimes are a real risk (see §4).
- The distribution's skew matters more than the count: one tool (`record_search`) is a third of the whole menu's prose.

## 3. What this server already gets right

The base is unusually aware of this problem — it carries tool-menu discipline as *tested invariants*:

- **A dedicated description-budget lint** (`tests/packaging/tool-description-length.test.ts`): a 250-char ceiling on the `*Exact` parameter family, pinned whole-tool totals, and a stated philosophy in its own docstring: *"The model reads these descriptions and never reads the spec."* Every description edit trips the lint and forces a re-measure.
- **Evidence-driven restraint**: the lint's docstring records that across every committed run log, **only 4 of 43 search toggles were ever called** — fine-grained knobs mostly go unused while their descriptions tax every turn. This is the best evidence in the repo for designing fewer, coarser parameters.
- **Arg-level error teaching**: unknown-argument rejection returns Levenshtein "nearest parameter" suggestions (`utils/unknown-args.ts`) — the model self-corrects within the turn instead of flailing.
- **Refusal/fault taxonomy** (`src/tool-result.ts`): responses distinguish "I can't" from "this went wrong," keeping an assistant's agent loop from retrying dead ends.
- **Compact, budgeted responses**: multi-tool research chains live or die on response bloat; the compaction discipline (27.9% measured byte savings, per-tool token caps) keeps a 10-call chain viable in context.
- **`catalog_search`**: a self-describing meta-tool returning curated, budgeted guidance — the germ of a "help the model navigate" subsystem.

## 4. The structural gap: designed for a plugin world, delivered to a connector world

The engine was built for the **Cowork plugin environment**, where the (now-removed) skills and agents layer did orchestration — routing the model to the right tool. Tool descriptions were deliberately slimmed in PR #4962, removing routing sentences like "call `place_search` / `collections_search` first" — correct *in that context*, because the knowledge lived in the skills layer.

**Assistant connectors remove that layer.** Muse sees only `tools/list` — no skills, no agents, no CLAUDE.md. The orchestration burden shifts entirely onto the assistant's model, facing:

- **13 search-flavored tools** (`record_search`, `person_search`, `fulltext_search`, `catalog_search`, `collections_search`, `volume_search`, `image_search`, `image_index`, `wiki_search`, `wikipedia_search`, `place_search`, `place_search_all`, `external_links_search`) — the most likely confusion zone for a general-purpose assistant model.
- **A matches family** (`person_record_matches`, `record_person_matches`, `person_person_matches`, `record_record_matches`, `match_by_id`) — systematic naming, but the person/record direction of each pairing is easy to confuse.
- **A truncation risk we cannot ignore**: many connector runtimes cap tool description length (commonly at 1,024–2,048 chars). A ~13K-char `record_search` description can be **silently truncated** by a client — stripping exactly the guidance the model needs most. This must be treated as an unknown per assistant and measured, not assumed.

## 5. Recommendations (server-side, within our control)

1. **Restore minimal routing guidance as "use-when" leads, not method paragraphs.** Each tool-level description opens with one sentence: *what task this tool is for, and which adjacent tool to prefer when*. The #4962 cut went too far for the connector world; the fix is 1–2 sentences per tool (~50–150 chars). The repo's own evidence — unused guidance is waste, but routing guidance is load-bearing — is exactly the right filter for what goes back.
2. **Enforce a client-safe tool-level description cap** (e.g., ≤1,024 chars per tool-level description), moving detail into per-parameter descriptions, which most clients preserve. Verify each assistant runtime's truncation behavior in the connector conformance suite — this is precisely what that suite is for.
3. **Rework `record_search`'s surface.** 40+ parameters in one tool forces 13K chars of description. Options: drop the never-called toggles outright (the usage corpus says 39 of 43 went unused), or split the tool by use case. Let the run-log corpus decide, not intuition — the repo's measured-figures culture extends naturally here.
4. **Grow `catalog_search` into the routing layer.** A `research_guide` meta-tool ("which tool should I use for…") keeps per-tool descriptions lean while giving the model a queryable map. This is the progressive-discovery pattern adapted to MCP reality: we cannot force clients to defer tool loading, but we can make *small menu + good index* a viable shape.
5. **Pilot adaptive tool exposure via `tools/list_changed`.** The spec allows servers to emit list-changed notifications mid-session; a server could open with a small core set and expand after the model demonstrates intent. Client support is uneven — treat this as a conformance-suite experiment, not a plan.
6. **Measure selection accuracy instead of guessing.** Telemetry on wrong-tool patterns (a search tool called, abandoned, and retried on another within N calls), broken out per assistant; golden-task benchmark scores per assistant become the arbiter of every description edit. The packaging-lint culture extends naturally to a "tool-menu confusion" eval.

## 6. Bottom line

39 tools sits at the workable-but-demanding edge of what an assistant model navigates well. This server arrives better prepared than most — measured description budgets, argument-error teaching, a refusal taxonomy, compact responses, and a self-description habit. Its real gap is that it was tuned for a plugin world whose orchestration layer assistant connectors don't have. The fixes are cheap relative to the OAuth work (VIABILITY_PLAN.md §4): routing sentences, a description-cap discipline, a guide meta-tool, and telemetry — then the per-assistant benchmark, not intuition, tunes the menu.

---

*References: MCP client best practices (progressive tool discovery, 1–5% context guidance) — modelcontextprotocol.io/docs/2025-11-25/develop/clients/client-best-practices; MCP tools spec 2025-11-25; SEP-1821 "Dynamic Tool Discovery" (closed); tools/search proposal #346 (closed). Repo figures: `tests/packaging/tool-description-length.test.ts` (pinned totals), `utils/unknown-args.ts`, `src/tool-result.ts`, `src/utils/staged-compaction.ts`.*
