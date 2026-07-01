# Concepts

Domain vocabulary resolved during brainstorming. Keep terms stable across
planning and implementation.

- **Agent-native**: designed so an autonomous LLM agent is the primary author/
  operator, not a human clicking a UI or reading a human-first API.
- **Verifiability by construction**: correctness enforced structurally — a
  silently-wrong spatial operation (CRS mismatch, degrees-vs-meters buffer, unit
  confusion) is a compile-time error, not a bad result.
- **Spatial IR**: the typed, serializable, statically-checkable intermediate
  representation at the project's center — a DAG of spatial operations carrying
  CRS, units, geometry kind, cost estimates, and provenance. The primary artifact.
- **Spatial algebra**: the small, orthogonal set of primitive operations
  (load, project, filter, spatial-join, buffer, aggregate, rasterize, sample,
  summarize, …) that compose into analyses.
- **Frontend**: a way to author the IR — the reference embedded typed eDSL, a
  future surface DSL, or natural language. All lower to the same IR.
- **Backend / executor**: an engine that runs the IR — reference implementation
  over DuckDB Spatial + PROJ + H3 (+ GDAL for formats).
- **LLM-legible error**: a structured error with machine-readable cause, the
  offending types, and an actionable suggested fix, written to be consumed by an
  agent.
- **Provenance DAG**: the content-addressed record making every result
  replayable, cacheable, diffable, and auditable.
- **Graticule**: working codename for the project (the lat/long grid). Not final.
