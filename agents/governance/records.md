# Records governance

- One file per record, named `{TYPE}-{NNNN}_{short-slug}.md`. Numbers are never reused.
- Every record starts with the header shown in `agents/templates/`.
- `ADR`, `CONTRACT` and `CONSTRAINT` are binding once accepted or active. `ANALYSIS` and `AUDIT` are supporting evidence. A `ROADMAP` authorizes work only after the owner approves it.
- A record is never deleted or rewritten. A replaced record stays, marked `superseded`, and points to its replacement.
- Record only durable knowledge: decisions, required behaviour, material analysis, check results, planned work. Not scratch notes.
- `docs/` describes how things work now. Records hold what was decided and why.
- README and index files are for navigation; they never override a record.
