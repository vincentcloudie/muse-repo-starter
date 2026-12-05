# Records

Decisions, plans and studies worth keeping. One file per record, named `{TYPE}-{NNNN}_{short-slug}.md`, for example `ADR-0001_single-entrypoint.md`. Numbers are never reused.

- `ADR` a decision and its reason
- `ROADMAP` planned work in numbered STEPs; a proposal until the owner approves it
- `ANALYSIS` a study that supports a decision

Start each record with:

```
---
id: ADR-0001
type: adr
title:
status: draft
created_at:
updated_at:
---
```

A record is never deleted or rewritten. A replaced record stays, marked `superseded`, and points to its replacement.
