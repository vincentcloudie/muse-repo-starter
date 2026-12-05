# muse-repo-starter

A baseline layout for project repositories that people and AI agents work on together. Copy it to start a new project, or use it as the reference when tidying an existing one.

This repository holds generic layout only. Nothing about a specific team, account or project belongs here.

## Start a project from it

1. Use this template (or copy the files) into a new repository.
2. Replace this README with your project's own: what it is, how to set up and run it.
3. Fill in the summary at the top of `AGENTS.md`.
4. Write the first entry in `CONTINUATION.md` and `CHANGELOG.md`.

## Layout

```
{project}/
├── README.md         for people: what it is, how to set up and run
├── AGENTS.md         for agents: plain summary, authority order, boundaries
├── CONTINUATION.md   where things stand now and what is next
├── CHANGELOG.md      history, newest first
├── WORKFLOWS.md      workflow IDs and their trigger words
├── manifest.csv      list of files in asset/
├── agents/records/   decisions, plans and studies, one file each
├── docs/             how the current system works
├── {project folders} the project's own code and small data
└── asset/ download/ output/ bin/ tmp/     not in git
```

## Folders that are not in git

| Folder | Holds | Safe to delete? |
|---|---|---|
| `asset/` | files to keep: static inputs, or things built or fetched once and used as a baseline | no |
| `asset/external/` | things fetched once from outside, then shared with the team | no |
| `download/` | raw fetches a script can repeat | yes |
| `output/` | anything a script computes, for example `output/render/` | yes |
| `bin/` | external programs that can be reinstalled | yes |
| `tmp/` | scratch | yes |

The test: could I delete this folder and lose nothing? If yes, it is not `asset/`.

`manifest.csv` lists every file in `asset/` (path, size in bytes, sha256), so a copy kept elsewhere can be checked for completeness.

## When the project grows

Add `tests/`, `tools/` and `config/` when there is something to put in them. If records pile up, split `agents/records/` into one folder per type.

## Status

v0.1.0. Not yet proven on a real project; expect changes.
