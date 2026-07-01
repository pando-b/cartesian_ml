---
artifact_contract: ce-unified-plan/v1
artifact_readiness: requirements-only
title: An Agent-Native Language & Runtime for Mapping and Spatial Analysis
status: brainstorm
date: 2026-07-01
authors: [ben@pando-labs.com, claude]
working_codename: Graticule
---

# Agent-Native Spatial Language & Runtime — Requirements Brief

> Requirements-only. This captures **what** to build and **why**, not the
> implementation. It is inherently about a technical/architectural change, so
> some structural shape is included where it defines the product's identity —
> but library choices, module layouts, and code design belong in `ce-plan`.

## Goal Capsule

Build an **open-source, agent-native language and runtime for mapping and
spatial analysis** whose defining property is **verifiability by construction**:
an autonomous agent should be *unable to express a silently-wrong spatial
operation*. Coordinate reference systems (CRS), units, and geometry kind are
part of the type system, so the class of errors an LLM cannot catch by
"eyeballing a map" — degrees-vs-meters buffers, CRS mismatches, unit confusion,
datum drift — become compile-time errors, not bad results.

The mechanism is verifiability; the **payoff is autonomous reliability** — agents
completing long, multi-step spatial analyses end-to-end at high success rates,
instead of the 60–80% partial-success typical of today's natural-language →
Python code-gen agents.

**This is a gift to the commons.** The primary artifact is a *specification and
reference implementation* others can adopt and extend, not a proprietary
product. Success is measured by adoption and by the error classes it eliminates,
not by revenue.

## Why now — landscape (June 2026)

The agentic-geospatial space is being staked out this quarter, and the
incumbents are all attacking it the *same* way — by wrapping human-first tools
in agent interfaces:

- **CARTO for Agents** (launched 2026-06-04): CLI + Agent Skills + MCP server,
  every tool backed by a versioned, auditable, deterministic Workflow.
- **Mapbox**: MCP servers + Location Agent; predicting geospatial becomes a
  built-in LLM tool and live data a hard requirement.
- **Google Maps**: Agentic UI Toolkit / grounding (May 2026) — agents get a
  "visual voice."
- **The dominant open pattern**: MCP wrappers exposing Shapely/PyProj/GeoPandas/
  Rasterio/PySAL as tools (GIS-MCP); autonomous agents (GISclaw, LLM-Geo,
  GeoColab, LLM-Find) generating Python over that same human-first stack.
- **Substrate has consolidated**: DuckDB Spatial + GeoParquet + Overture
  (2026-06 release) + H3.

**The unfilled gap:** every current approach makes agents *drive* tools that
were designed for humans who verify results visually. None redesign the spatial
*representation* so incorrectness is structurally impossible. That is the wedge,
and it is defensible precisely because it cannot be retrofitted onto GDAL's
flag-soup API or onto natural-language-to-Python.

## The core idea

A **typed spatial intermediate representation (IR)** at the center, with thin
frontends that lower to it and proven backends that execute it.

1. **Types carry CRS + units + geometry kind.** A layer is
   `Layer<Point, EPSG:4326>`; a distance is `Meters`, never a bare float.
   `buffer` requires a projected CRS and a linear-unit length — calling it on
   lon/lat degrees is a **type error**. The checker either inserts the correct
   reprojection or refuses with an actionable message.

2. **A small orthogonal spatial algebra.** ~A dozen primitives (load, project,
   filter, spatial-join, buffer, aggregate, rasterize, sample, summarize, …)
   instead of hundreds of GDAL flags. LLMs compose small orthogonal sets far
   more reliably than large ad-hoc APIs.

3. **Programs are typed, content-addressed DAGs.** Replayable, cacheable,
   diffable; every result carries provenance. Auditability like CARTO's
   Workflows, but open and at the language level.

4. **LLM-legible errors + full introspection.** Errors are structured
   (machine-readable cause + suggested fix + the offending types). The runtime
   answers "what can I do with this?" — schema, CRS, extent, columns, estimated
   cost — so agents never guess.

5. **Cost-aware and streaming.** Every operation reports an estimated
   cost/row-count *before* it runs (DuckDB row-group pruning), and results
   stream and self-summarize compactly, so agents preview before committing and
   don't blow context on raw WKT dumps.

6. **Compiles to the proven substrate.** DuckDB Spatial / PROJ / GDAL / H3. We
   do **not** reinvent computation. We are the typed, verifiable, agent-legible
   *layer* over it, shipped as a core lib + a **CLI** + (later) a surface DSL.

### Interface: CLI-first, MCP as a generated adapter

The primary agent interface is a **command-line tool** over the serializable
IR, not an MCP server. Rationale (agent-native, mid-2026):

- Agents are already fluent in shells — zero protocol overhead; capability is
  discovered on demand via `--help` instead of bloating context with tool
  schemas.
- Composability: `spatial typecheck plan.json | spatial cost | spatial run`
  pipes into `jq`/`grep`/`git`/CI. MCP tools cannot compose with each other or
  the Unix ecosystem.
- Determinism & provenance: a CLI invocation is a reproducible, loggable,
  diffable string — the provenance-DAG goal, for free.
- Distribution: a binary with no server lifecycle is far easier to adopt (the
  "gift to commons" goal).
- Secrets flow cleanly through CLI patterns (`op run -- spatial …`); MCP secret
  handling is murkier.

**MCP is a thin, auto-generated adapter over the same CLI/IR** for hosts that
only speak MCP (e.g. Claude Desktop) or want the tool surface declared up front.
The CLI is the product; MCP is one transport. (This mirrors where CARTO and
Mapbox actually landed — both ship a CLI *and* an MCP server.)

## Chosen direction (from three explored)

- **A — Surface DSL:** own syntax + parser/typechecker. Cleanest ergonomics,
  most obviously "a new language," but a large adoption ask.
- **B — Embedded typed eDSL:** a host-language library whose API *is* the typed
  algebra; adoption rides a language agents already know; fastest to a demo.
- **C — Verifiable IR as the primary artifact (non-obvious):** the "LLVM/JSON
  schema for agentic geospatial." Frontends lower to it; backends execute it.
  Maximally unique; makes A and B complementary rather than either/or.

**Decision: C is the spine, B is the reference implementation, A is later
sugar.** Define the typed IR (the unique contribution), ship an eDSL +
typechecker that emits it and a DuckDB/GDAL/H3 executor that runs it, expose it
via MCP. Verifiability is the through-line; the IR is what makes this a
*standard the community can adopt* rather than one more product.

## Product Contract

### In scope (v0)
- A **typed spatial IR spec**: geometry kinds, CRS, units, the operation
  algebra, cost/provenance annotations; serializable and statically checkable.
- A **typechecker** that rejects CRS/unit/geometry-kind violations with
  LLM-legible errors and suggested fixes.
- A **reference frontend** (embedded typed eDSL) that agents emit.
- A **reference executor** over DuckDB Spatial + PROJ + H3 (GDAL for formats).
- A **CLI** exposing author → typecheck → cost-estimate → execute → introspect
  as composable, pipeable subcommands — the primary agent interface.
- A **generated MCP adapter** over that CLI/IR for hosts that require MCP
  (thin, not the core).
- A **conformance test suite** encoding the error classes eliminated, doubling
  as an agent-reliability benchmark.

### Explicitly out of scope (v0)
- A bespoke surface syntax/parser (Direction A) — deferred.
- Reinventing geometry/raster computation — always delegate to the substrate.
- Rendering/visualization UI, tile serving, basemaps — grounding and the "visual
  voice" are a later layer, not the core.
- Live/streaming real-world data feeds — valuable, but a v1+ extension of the
  same IR, not the v0 core.
- A hosted service or any proprietary component.

### Success criteria
- An agent that emits a CRS/unit-mismatched operation is **blocked at
  typecheck** with a fix it can act on — reproducibly, across a battery of
  seeded mistakes.
- On a multi-step spatial-analysis benchmark, an agent using the IR reaches
  materially higher end-to-end success than the same agent generating raw
  GeoPandas/Python (target: close the reliability gap the current literature
  reports).
- A third-party developer can add a new backend or frontend against the IR spec
  without touching core.
- Every result is reproducible from its provenance DAG.

### Primary actors
- **Autonomous coding/analysis agents** (Claude, Codex, Gemini CLI, etc.) —
  the primary "programmer."
- **Human geospatial engineers** supervising, auditing, and extending.
- **Tool/platform builders** adopting the IR as an interop target.

### Guiding principles
- Verifiability over convenience; fail at compile time, never silently.
- Small orthogonal algebra over exhaustive API surface.
- Delegate computation; own the typed, verifiable layer.
- Errors and introspection are a first-class product surface, written for LLMs.
- Open spec first; adoption is the metric.

## Key risks / open questions
- **"Just use Python."** Adoption is the hardest problem; the benchmark win and
  the eDSL-not-new-syntax path are the answers, but this must be proven early.
- **Standard with no adopters.** Mitigate by shipping B (a usable reference impl
  + MCP) alongside the C spec, so it's useful on day one, not just a document.
- **Incumbent momentum** (CARTO/Mapbox/Google). Our bet is that verifiability is
  a layer they structurally can't add to human-first tools — needs validation.
- **How much CRS/unit safety is expressible in a host type system** vs needing a
  dedicated checker (informs how much of A ever becomes necessary).
- **Naming.** `Graticule` is a working codename (the lat/long grid — evokes
  coordinate structure). Alternates: Meridian, Tessera, Loxodrome. Owner: Ben.

## Handoff
Recommended next steps:
1. **Redirect first** if the north star (verifiability) or the C-spine/B-impl
   direction isn't right — this reframes the whole brief.
2. `ce-plan` on the **v0 IR spec + typechecker + DuckDB executor + CLI**
   (MCP adapter generated from it) to turn this into an implementation-ready plan.
3. Prototype the **killer demo**: an agent given a deliberately CRS-broken
   spatial task, blocked at typecheck with a fix, then completing the analysis —
   side by side with a raw-Python agent that ships a silently-wrong map.
