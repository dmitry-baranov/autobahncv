# AutobahnCV
- Team CV project: `src/` FastAPI + React/Compose; `ml/` contains car/plate detectors, plate OCR and car embedding; `specs/` product/data/DoD; `scripts/` operational validation; `reports/` experiment evidence. Read one relevant module/spec, not both language versions of the README or every report.
- Preserve detection→OCR→embedding→Elasticsearch search and public API contracts unless the task explicitly changes them. Verify weights, datasets and metrics; avoid costly retraining by default. Never expose real plate data or credentials in output.
- Use existing CI/targeted backend tests and relevant model evaluation scripts; check their actual commands before execution. Full stack is opt-in and documented in README; build/tests alone are not model validation.
- Respect team workflow and license, preserve unrelated contributors' changes.
