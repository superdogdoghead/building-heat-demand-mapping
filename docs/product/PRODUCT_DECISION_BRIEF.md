# Product Decision Brief
## Evidence-aware Geospatial Decision Copilot

**Status:** Frozen for the 7–10 day portfolio MVP · **Version:** 0.1 · **Date:** 2026-12-01

### Positioning

**From fragmented spatial evidence to traceable, uncertainty-aware decisions.**

A read-only decision-support copilot that helps analysts inspect how spatial evidence was matched, where attributes came from, what uncertainty is represented, and which records need human review. It makes geospatial analysis explainable and traceable; it does not make decisions on the user's behalf.

### Target users and situations

**Users:** GIS / geospatial analysts, GeoAI and data-product teams, urban-energy and smart-city consultants, infrastructure / utility analysts, and technical solution teams.

**Situation:** an analyst receives heterogeneous building or asset records with different object definitions, incomplete attributes and uneven evidence quality. They need to reconcile records, inspect the provenance of a result, explain uncertainty and decide what should be checked manually.

### Core pain and value

A geometric match can be mistaken for attribute verification; proximity can transfer evidence across object boundaries; an aggregate fallback can look like a measurement; and a precise-looking output can conceal uncertainty or missing inputs. Analysts must reconstruct these caveats manually.

The product places an evidence queue, deterministic result view and field-grounded explanation in one workflow. It preserves provenance, uncertainty and abstention instead of maximising numerical coverage at any cost.

### MVP scope — one Streamlit page, three columns

1. **Evidence Queue:** show all ten fictional buildings; expose status, assignment route, candidates, missing inputs, owner-conflict and fallback flags; use transparent P1/P2/P3 review bands.
2. **Deterministic Evidence Canvas:** show Python-engine B0/B1 for Existing, Usual and Advanced; show source points, fallback inputs and field provenance; show B2 independent and 500 m grouped summaries at city-aggregate level only.
3. **Evidence-grounded Copilot:** read one validated snapshot for the selected building plus clearly labelled aggregate context; explain evidence, fallback and uncertainty limits; suggest human checks; produce a field-referenced review brief.

Keep **Evidence Risk**, **Uncertainty Risk** and **Decision Impact** separate. Do not use CV alone or an opaque composite score. Show floor-area proxy and calculated demand as raw impact context, not as a calibrated policy-impact score.

### Explicit non-goals

No login, upload, multi-page SaaS, multi-tenancy, live crawling, external data ingestion, model training, complex PDF export, autonomous execution, attribute editing, parameter override, recalculation, approval or rejection. The MVP is not a production Flensburg engine and uses only the repository's ten-building synthetic fixture and hypothetical intensities.

### Responsibility boundaries

- **Python:** sole authority for matching, calculation, simulation and all numeric outputs. Reuse the existing engine; the adapter may structure and label outputs but must not duplicate or change formulas.
- **LLM:** read-only explanation of the supplied snapshot. No tools, browsing, code execution, arithmetic, value changes or state changes. Every record-specific claim must cite snapshot fields; missing evidence remains unknown.
- **Human:** retains all review, approval, rejection and data-editing authority. The MVP recommends checks but does not perform or record them.

### Success measures

- All ten records display correctly; B0/B1 and aggregate B2 match the existing engine report.
- Every displayed result and Copilot evidence claim has a traceable JSON field / engine reference.
- Run and document 25 Evals across numeric fidelity, provenance/fallback honesty, uncertainty, review/refusal and adversarial/multi-turn consistency. Report real baselines, badcases, fixes and retests; do not pre-claim a pass rate.
- If reviewers are available, document three to five task walkthroughs and observed issues. Do not invent users or outcomes.

### Hiring value

For China: demonstrate AI/data product thinking for GeoAI, smart city, new energy and industrial digitalisation. For Germany: demonstrate geospatial data integration, provenance-aware analysis, technical communication, application prototyping and responsible AI solutions for Geospatial Solutions, Application Engineer, Technical Product, AI Solutions and Data Operations roles. The target profile is **domain-aware AI / data product and geospatial solutions**, not claimed commercial product ownership.
