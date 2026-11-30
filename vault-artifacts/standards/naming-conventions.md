---
title: "Naming Conventions"
uid: standard-YYYYMMDD-XXXXXX
type: standard
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

**Default:** kebab-case for all file and folder names.

**Exceptions:**
- Folder names may use numeric prefixes (`00-inbox/`, `90-system/`).
- The seven PARA folders are fixed: `00-inbox/`, `01-projects/`, `02-areas/`,
  `03-notes/`, `04-resources/`, `05-people/`, `06-archive/`. Never rename,
  translate, or duplicate them (a legacy `03 Bereiche/` next to `03-notes/`
  splits content and breaks automation).
- Root-level files (`VAULT.md`, `AGENTS.md`, `Home.md`) use Title Case.
- MOC files: `_<Area> MOC.md`.
- Comparison files: `x-vs-y.md`.
- Template/Operation/Standard/Skill files use Title Case.
- raw/ files: `YYYY-MM-DD_original-name.ext`.
- Note titles use Title Case; filenames remain kebab-case.
- Tasks: `02-areas/tasks/YYYY/MM/DD/<slug>.md`. Dated notes:
  `03-notes/YYYY/MM/DD/HHMM-<kind>-<slug>.md`. The folder is the day of
  creation; these files are never renamed or moved.
