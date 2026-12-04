# AGENTS

## In plain words

Replace this section with five or six lines:

- what this project is
- what must never be done here
- where the work currently stands (see `CONTINUATION.md`)
- who decides when something is unclear

## Reading order

On a cold start read `AGENTS.md`, `CONTINUATION.md`, `WORKFLOWS.md`, then only the records the task needs. Do not read the whole history.

## Authority order

When two things disagree, the higher one wins:

1. the owner's current explicit instruction
2. accepted records in `agents/governance/` and `agents/records/`
3. the code and configuration
4. the active roadmap
5. analyses, audits and evidence
6. `CONTINUATION.md`
7. `README.md` and `docs/`

Report a conflict. Do not resolve it silently.

## Boundaries

- A roadmap is a proposal until the owner approves it. Routine work inside an approved roadmap needs no further approval.
- Never widen the scope just to make a check pass.
- Never commit secrets, `.env` files or keys.
- Never commit anything under `asset/`, `download/`, `output/`, `bin/` or `tmp/`.
- Use paths relative to the repository root. No absolute paths in scripts.

## Results

Report every check with exactly one of `PASS`, `FAIL`, `DEFERRED`, `NOT_RUN`. Finished code is not a passed check. Something that could not be tested here is `DEFERRED` with a `DEF-` record. Something that failed is an `ISSUE-` record, never a deferral. Never invent a result.

## Records

See `agents/governance/records.md` before creating or replacing a record.
