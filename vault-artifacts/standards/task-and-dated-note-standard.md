---
title: "Task and Dated Note Standard"
uid: standard-YYYYMMDD-XXXXXX
type: standard
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Task and Dated Note Standard

> How tasks and dated notes are stored, and what agents may do with them.
> For notes under `02-areas/tasks/` and `03-notes/YYYY/` this standard takes
> precedence over Frontmatter Standards.md.

## Principles

1. **The vault is the record.** A task is a note. What the note says is true, not an index or an app.
2. **One folder per day of creation:** year, month, day.
3. **Files never move.** The folder is the day the note was created, not the due date. A task stays where it is when it is done, postponed, or retitled. Order comes from frontmatter and links.
4. **Nothing is deleted.** A task that no longer applies gets `status: dropped`.
5. **Every change is traceable:** a line in the task's History, an entry in `wiki/log/`, all writes linked by `related_to`.

## Tasks

**Path:** `02-areas/tasks/YYYY/MM/DD/<slug>.md` (kebab-case slug of the title; add `-2`, `-3` if the name exists that day).

| Field | Content |
|-------|---------|
| `uid` | `task-` + 8 hex, per Frontmatter Standards.md. Never changed. |
| `title` | Short and unambiguous |
| `type` | `task` |
| `status` | `open`, `in-progress`, `waiting`, `done`, `dropped` |
| `due` | `YYYY-MM-DD` or empty. Always a plain day. |
| `due_time` | `"HH:MM"` in quotes, or empty. Only together with `due`. |
| `remind` | Empty = default, `off`, or minutes before `due_time` as text (`"0"`, `"60"`) |
| `project`, `source` | Project name; what the task came from (for example a note path). May be empty. |
| `linked` | List of uids of related tasks |
| `created`, `updated` | `YYYY-MM-DD`. Set `updated` on every change. |
| `completed` | Day the task was done. Empty again when it is reopened. |
| `tags` | `[task]` |

Quote the time: unquoted, YAML reads `14:30` as a number.

**Body, sections in this fixed order:**

```markdown
# Title

Description. Free text, no headings of its own.

## Checklist

- [ ] An open item
- [x] A finished item
  - The answer or result, one line

## Linked

- [[02-areas/tasks/YYYY/MM/DD/other-task|Other task]]

## History

- YYYY-MM-DD HH:MM: created (who or how)
- YYYY-MM-DD HH:MM: due YYYY-MM-DD 14:00 (who or how)
```

- **Checklist** items are sub-steps. They have no date and no status of their own; an item that needs one becomes its own task and is linked. Omit the section when there are none.
- **Linked** uses full paths, because titles are not unique. Each uid is also in `linked`.
- **History** is always the last section. Every change appends one line: when, what, and who.

## Dated notes

For meetings, calls, project notes, and longer thoughts captured on a given day.

**Path:** `03-notes/YYYY/MM/DD/HHMM-<kind>-<slug>.md`

Frontmatter: `uid` (`note-` + 8 hex), `title`, `type` (`meeting` for meetings and calls, otherwise `note`), `status: active`, `kind` (`project`, `meeting`, `call`, `note`), `project`, `created`, `updated`, `tags`.

The body starts with one line stating kind, date, time, and origin. Later additions are appended as their own section `## Addendum YYYY-MM-DD HH:MM`. Permanent notes directly under `03-notes/` are not affected and are not sorted into day folders afterwards.

## What belongs to every creation

1. The note in the folder of the day.
2. One line with a link in the daily note, if daily notes are used.
3. An entry in `wiki/log/YYYY-MM.md`.
4. If the content was dictated or came from a conversation: the record in `raw/conversations/`.

## Rules for agents

- **Propose first, create after a yes.** If a note, a conversation, or research suggests a task, name it and ask. Create it only when the user confirms or has asked for it. No silent tasks.
- **Your own work steps are not the user's tasks.** They belong in the session log.
- **Never move, rename, or delete** a task or dated note — not during lint, not during cleanup. A new title changes `title` only.
- **Do not restructure.** No new sections between description and History.
- **One process reminds.** If the setup has a reminder process, it alone sends reminders. Agents set `due`, `due_time`, and `remind`; they do not create their own timers or calendar entries for tasks.
- Whoever finishes a checklist item ticks it and says so in History.

## Lint and review

Not a finding under these paths: `type: task`, the task status values, the task-specific fields, a missing `summary`.

A finding: a missing `uid`, a task outside its day folder, an unknown status, `due_time` without `due`, a moved or renamed file.
