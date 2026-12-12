---
trigger: always_on
---
# Non-negotiable guardrails
- Never render useEffect conditionally. Hooks must run in a strictly predictable order (Rules of Hooks violation was fixed in Chunk 8; do not reintroduce).
- Never expose Draft recipes to public client views. Always enforce DraftPreviewBanner and audit-queue visibility checks.
- Clinical export changes must map patient carbohydrate and Glycemic Load (GL) targets into valid FHIR JSON Observation resources with standard LOINC identifiers.
