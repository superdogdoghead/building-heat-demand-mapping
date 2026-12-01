# Product Decision Brief
## Evidence-aware Geospatial Decision Copilot

**Status:** Frozen for the 7–10 day portfolio MVP  
**Version:** 0.1 · **Decision date:** 2026-12-01

### Positioning

**From fragmented spatial evidence to traceable, uncertainty-aware decisions.**

Evidence-aware Geospatial Decision Copilot turns a geospatial analysis result into an explainable review workflow. It helps GIS, GeoAI, urban-energy and infrastructure analysts inspect how object-level evidence was matched, where attributes came from, what uncertainty is represented, and which records deserve human review. It is a decision-support interface, not an autonomous decision-maker.

### Target users and use situations

- **Primary users:** GIS / geospatial analysts, GeoAI and data-product teams, urban-energy or smart-city consultants, infrastructure and utility analysts, and technical solution teams.
- **Core situation:** an analyst receives heterogeneous building or asset records, needs to reconcile spatial evidence and incomplete attributes, and must explain why a result is trustworthy, uncertain, incomplete or unsuitable for downstream use.
- **Portfolio audience:** China-based AI / data product, GeoAI, smart-city, new-energy and industrial-digitalisation teams; Germany-based Geospatial Solutions, Application Engineer, Technical Product, AI Solutions and Data Operations teams.

### Business problem

Spatial workflows often combine records with different object definitions, spatial units and evidence quality. A successful geometric match can be mistaken for attribute verification; proximity can transfer evidence across object boundaries; aggregate fallback can look like a measured value; and uncertainty can disappear behind a single precise-looking output. Analysts then spend time reconstructing provenance and explaining limitations manually.

### Value proposition

Make the evidence path visible beside the result. The user can move from a prioritised evidence queue to a deterministic result canvas and then obtain a read-only, field-grounded explanation and review brief. The product preserves uncertainty and abstention instead of maximising numerical coverage at any cost.

### MVP scope — one page, three columns

1. **Evidence Queue:** show the ten fictional building records; expose calculation status, assignment route, candidate count, missing inputs, owner-conflict and fallback flags; route records into transparent review-priority bands.
2. **Deterministic Evidence Canvas:** show Python-engine B0/B1 results for Existing, Usual and Advanced; show evidence points, assignment route, fallback inputs and field provenance; show B2 independent and 500 m grouped results at city-aggregate level only.
3. **Evidence-grounded Copilot:** read one structured snapshot for the currently selected building plus explicitly labelled aggregate context; explain available evidence, fallback, uncertainty limits and review suggestions; generate a field-referenced review brief.

Evidence risk, uncertainty risk and decision impact remain separate. The queue uses explicit rule-based triage, not a CV-only or opaque composite score. Decision impact is shown as raw floor-area and calculated-demand context, not as a calibrated policy-impact score.

### Explicit non-goals

No login, upload, multi-page SaaS, multi-tenancy, live crawling, external data ingestion, model training, complex PDF export, autonomous workflow execution, attribute editing, parameter override, recalculation, approval or rejection. The MVP does not claim to be a production Flensburg engine. It uses the repository's ten-building fictional fixture and hypothetical intensities.

### Responsibility boundaries

- **Python deterministic engine:** sole authority for matching, calculation, simulation and all numerical outputs. Existing engine logic is reused; product code may adapt and label its outputs but must not duplicate or silently change the formulas.
- **LLM Copilot:** read-only explanation of the supplied snapshot. No tools, browsing, code execution, numerical calculation, value changes or state changes. Every factual statement about the selected record must reference supplied fields. Missing evidence must remain unknown.
- **Human analyst:** retains all review, approval, rejection and data-editing authority. The MVP recommends checks but does not perform or record them.

### Success measures and validation

- UI displays all ten fixture records and selected-record details without changing the engine output.
- Product adapter output matches the existing engine report for B0, B1 and aggregate B2; parity is tested automatically.
- Every displayed result and every Copilot evidence claim has a traceable JSON field / engine source reference.
- The 25-case evaluation suite covers numeric fidelity, provenance and fallback honesty, uncertainty explanation, review/refusal boundaries, and adversarial / multi-turn consistency. Report actual baseline, failures, fixes and retest results; do not pre-claim a pass rate.
- Conduct three to five documented task walkthroughs if reviewers are available. Record task completion, misunderstandings and feedback; do not invent users or outcomes.

### Hiring value

For China, the project demonstrates the ability to translate geospatial and energy-domain problems into an AI/data product with clear user workflows, data contracts, evaluation and human oversight. For Germany, it demonstrates geospatial data integration, provenance-aware analysis, technical communication, application prototyping and responsible AI solution design. The intended profile is **domain-aware AI / data product and geospatial solutions**, not a claim of prior commercial product ownership.
