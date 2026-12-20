# ⚔ Project Quest

**Project management you can walk around in.**

Project Quest turns a project plan into a little 32-bit, top-down world — part office, part job site. You walk your character between departments, talk to teammates, and hear what's actually happening: who's blocked waiting on another department, who's heads-down in audit, who's clear. Meanwhile the quest board beside the world is a real task board — add/edit/complete tasks, wire dependencies, set milestones and due dates — and the world reacts in real time. Complete the supplier quote, and Finance's "!" badge disappears.

> **Honest status: prototype.** Single HTML file, no build step, no backend, **no live API integration yet**. Data is sample data (labeled in the UI) persisted to `localStorage`. Sync today is file-based JSON import/export; live Jira / Teamwork / Confluence connectors are the roadmap below, not a shipped feature.

## Play it

Open `index.html` in any browser. No server needed.

- **Move:** WASD or arrow keys (touch D-pad on mobile)
- **Talk:** stand near a teammate, press **E** (or the TALK button)
- **NPC badges:** `!` = blocked on a dependency · `?` = in audit/review · `…` = in progress · `✓` = all clear
- **Departments / NPCs:** Engineering (Ada), Operations (Omar), Marketing (Mia), Finance (Finn), QA (Quinn), Supplier (Sam, out on the job site)
- **Languages:** EN / ES / FR toggle in the header

Dialogue is **derived from the task data**, not scripted: an NPC reports their blocked task and exactly which task/department they're waiting on, their audit, their active work, or that they're clear — with their task pills underneath.

## The quest board

- Add / edit / complete / reopen / delete tasks
- **Dependencies** by task ID — a task is automatically **BLOCKED** until every dependency is Done, in the board *and* in the world
- Departments, due dates, status notes (the note is what the NPC says)
- **Milestones / goals** with per-milestone progress bars
- Overall progress bar; everything persists in `localStorage`

## Import / export & integration mapping

Export produces Jira/Teamwork-flavoured JSON; import accepts that shape or the internal shape:

| Project Quest | Jira | Teamwork | Confluence |
|---|---|---|---|
| `key` (T1) | Issue key | Task ID | Page/task ID |
| `summary` | Summary | Task name | Task text |
| `assigneeDept` | Assignee / component | Assignee / project role | Mentioned owner |
| `status` To Do / In Progress / In Review / Done | Workflow status | Task status | Task checkbox state |
| `duedate` | Due date | Due date | Due date macro |
| `dependsOn` | "is blocked by" issue links | Task dependencies | Manual links |
| `milestone` | Epic / Fix version | Milestone | Page section |
| `note` | Latest comment | Latest comment | Page comment |

### Roadmap (not built yet)

1. **Jira Cloud REST API** — OAuth 2.0 (3LO), poll/webhook issue updates, map workflow statuses + "is blocked by" links to NPC state; write back status transitions from the board.
2. **Teamwork API** — API key / OAuth, tasks + dependencies + milestones endpoints; department = project role.
3. **Confluence** — read task lists from pages (REST content API), publish a living "quest log" page per milestone.
4. Multiplayer presence (see teammates' avatars), custom maps per project template, sound.

Each connector needs its own auth flow and a server or serverless proxy to hold tokens — deliberately out of scope for this single-file prototype, which is why import/export is file-based today.

## Why

Status meetings are where project truth goes to be flattened into a spreadsheet. A world you can walk makes blockers *visible and spatial*: you can literally see Finance waiting on the Supplier across the map, and you feel the critical path as distance. It also makes updating status something people might actually enjoy doing.

## Tech

Vanilla HTML/CSS/JS, `<canvas>` with hand-drawn pixel sprites (no external assets), `localStorage`. ~30 KB single file.

## License

MIT © Zachary Walden — see [LICENSE](LICENSE).
