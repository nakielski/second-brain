---
title: "08 — Acceptance Test"
type: note
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

← Back to [[00-index]]

# Acceptance Test

## Part A — Manifest integrity (before bootstrap)

- [ ] `manifest/` contains 15 chapter files (`00-index.md` to `14-unattended-writes.md`)
- [ ] Every chapter file ≤ 5,000 characters (exceptions justified, ≤ 8,000)
- [ ] Every file under `vault-artifacts/` has exactly one mapping row in `07-file-mapping.md`
- [ ] Every mapping row points to an existing source file in `vault-artifacts/`
- [ ] No runtime keywords (script extension, runtime names, shebang marker) in generated files
- [ ] `VAULT_BOOTSTRAP_MANIFEST.md` (Orchestrator) ≤ 8,000 characters

## Part B — Vault integrity (after bootstrap)

### Structure
- [ ] `raw/` exists with 6 subfolders (articles, papers, repos, meetings, conversations, assets)
- [ ] `wiki/` exists with `index.md`, `open-questions.md`, `log/` (current month file), and 4 type subfolders
- [ ] `90-system/` exists with `CLAUDE.md`, `Templates/`, `Standards/`, `Operations/` (8 files), `eval/`, `agent-memory/`, `session-logs/`, `Skills/`
- [ ] 00-06 numbered folders exist
- [ ] PARA folders are exactly: 00-inbox, 01-projects, 02-areas, 03-notes, 04-resources, 05-people, 06-archive — no renamed, translated, or duplicated legacy variants
- [ ] Daily folder exists matching Q4 (skip if Q4 = None)
- [ ] Agent Memory per Q5 answer

### Key Files
- [ ] `VAULT.md` exists with 12 rules + ownership matrix
- [ ] `AGENTS.md` exists (max 95 lines)
- [ ] `90-system/CLAUDE.md` exists
- [ ] `wiki/index.md`, `wiki/index.json` exist
- [ ] `wiki/open-questions.md`, `wiki/queue.md` exist
- [ ] `wiki/log/` has current month file
- [ ] `Home.md` links to all MOCs + wiki
- [ ] `user-context.md` exists
- [ ] `BOOTSTRAP-STATE.md` exists
- [ ] `.gitignore` exists

### Templates
- [ ] 4 Core Templates (Note, Project, Daily Note, Source)
- [ ] 7 Extended Templates (on demand)
- [ ] 4 standards + Write Log Standard

### Operations (8 procedure files)
- [ ] Ingest, Query, Lint, Review, Eval + Index Rebuild + Rename and Move + Remediation

### Quality
- [ ] Every `.md` file has frontmatter starting at line 1
- [ ] `wiki/index.json` is valid JSON (parseable)
- [ ] `frontmatter-standards.md` is the single source of truth
- [ ] No placeholder uids: no `uid` value matching the `YYYYMMDD-XXXXXX` pattern anywhere in the vault (frontmatter or index files)
- [ ] No empty folders outside `raw/`
- [ ] One `wiki/concepts/` page per Q3 domain

Output a checklist with check/cross for each item.
