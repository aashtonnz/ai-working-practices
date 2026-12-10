# Task board

Version 1.14, 10 Dec 2026.

One short living document showing what is being done now, what is next, and what is waiting on the person, kept wherever the project's material lives: a file in a repository or folder (for example `TASKS.md`), a document in a chat tool's project, or a shared document. The AI reads it when it starts work and keeps it up to date. Where it can't write there, it gives the updated board for you to save. It works like a text kanban board that a person can scan in a minute and an AI can read at the start of every conversation.

## The rules, and why

1. **Every task has a permanent ID and a short name** (for example, T-14: Threat model). Numbers are never reused, and a new task takes the next free number wherever it sits in the order. When a task is dropped or merged, note its ID as retired in one line at the foot of the board. When talking to the person, call a task by its name, with the ID in brackets if useful. The same goes for anything else the project numbers, such as decisions and risks.
   *Why:* commits and notes can point at "T-14", and the reference survives reordering, but an ID alone means nothing to someone who hasn't memorised the board. A missing number is never a mystery.
2. **Doing holds at most three tasks.**
   *Why:* more than three in progress usually means none of them is moving.
3. **Next is in order and short, about ten tasks at most, and every other open task is still on the board.** Tasks beyond Next sit in a Planned section, one line each, grouped by phase. Their full descriptions go in a plan file (for example `PLAN.md`); the board gives each one line. Write and revise the plan with the most capable model available; an AI on a lighter one tells the person before planning.
   *Why:* Next stays readable, but no task lives only in the plan, where it is easily forgotten, and keeping the detail in one place stops the two drifting apart. Everything later rests on the plan, so a weak one costs far more than the stronger model does.
4. **Waiting on you is its own section.** Anything that needs the person's decision, approval or action goes here, dated, saying exactly what is needed, with a suggested answer when there is one. Never link billing, enable a paid service, or create or resize a paid resource without first stating the estimated recurring cost and getting the person's approval. When a step names a menu, button or path in an outside tool or site, check its current documentation first rather than writing from memory. At the start of a conversation, check each item against the project's state before raising it again, since the person may have done it without saying so.
   *Why:* requests buried inside other tasks are easy to miss, and work stalls silently; surprise bills break trust; stale labels in external tools waste the person's time; and an item already dealt with but still listed makes the person repeat themselves.
5. **Gates are listed as tasks.** A gate is a checkpoint question whose answer decides whether the plan continues as it is ("Is it fast enough? If not, rethink before building more"). When a gate is passed, record the answer under Done.
   *Why:* it makes "stop and rethink" a planned step rather than an afterthought.
6. **Tasks take days, not weeks.** Split anything bigger.
   *Why:* small tasks show real progress and surface problems early.
7. **Done shows evidence.** Each finished task has a one-line result, a link to its output (a file, commit, document or page) and the date.
   *Why:* "done" becomes something anyone can check, not just a claim.
8. **Keep it short, in lines and in length.** Each task's line is a sentence or two: what it is, where it stands and the next step. Its history and detail go in the plan file, not on the board. Move Done items older than about two weeks to an archive file (for example `TASKS-archive.md`), unchanged. Aim for everything above Planned to fit on a screen. A project that enforces a size limit sets it on the length of each line and on the sections above Planned, not on the whole board, since Planned grows with the plan.
   *Why:* a board that cannot be scanned quickly stops being read, and a line that gathers a task's history grows without limit while the line count stays the same.
9. **Update it in the same change as the work, and date it.** The board carries a "last updated" date, with the time zone. If it is found out of date, fix it before anything else.
   *Why:* a stale board misleads both the person and the next AI session.
10. **Decisions go in a decision log, not on the board.** Record significant choices in a file next to the board (for example `DECISIONS.md`), newest first, one dated line each with a permanent ID and a short name (for example, D-4: How understanding is judged): what was decided and why, in a sentence or two. Link to them from tasks where useful.
    *Why:* the board changes daily; decisions need to stay findable.
11. **Standing priorities, if any, go in a few lines at the top.**
    *Why:* they apply to every task, so they belong where every reader starts.
12. **Ideas wait in Later, on the board.** "Later / ideas" holds things worth doing someday, on the board itself, never in a separate list. An idea gets an ID when it becomes a task, in Next or Planned.
    *Why:* good ideas have a home without crowding the plan, and stay where the person and the next AI session will see them.
13. **Nothing the person asked for leaves the board without them knowing.** Every request or decision that needs work becomes a task, or a line in Later, on the board the same day. Moving something out of Next, off the board or into another file is told to the person at the time, with the reason.
    *Why:* work that slips out of sight is forgotten first by the AI, and the person finds out only when they ask.
14. **Every item is accounted for.** A sub-point that needs its own work becomes its own task or Later line, never a clause inside another task. When the board or plan is reorganised, check the new version against the old one item by item: each item ends up as a task, a Later line, done, or dropped with the person's OK. Wherever else the project lists commitments (a decision log, a public roadmap), each one points to its task or says why it needs none.
    *Why:* condensing a board loses whatever had no number of its own, and lists kept apart drift apart.

## Template

```markdown
# Tasks

Last updated: YYYY-MM-DD (time zone)
Follows: task board v1.14 (ai-working-practices), changelog to entry N

Standing priorities:
- ...

## Doing (at most 3)
- T-07: what it is. Status or next step.

## Waiting on you
- T-12: exactly what is needed, and the suggested answer. Raised YYYY-MM-DD.

## Next (in order, at most about 10)
- T-08: what it is.
- T-10: Gate: the question. If no: what happens instead.
- T-09: what it is.

## Planned (after Next, by phase)
Phase name:
- T-15: what it is.

## Later / ideas
- An idea, in a line.

## Done (last two weeks, newest first)
- T-05: the result, in one line. [link to output](...) YYYY-MM-DD.

Retired: T-03 (merged into T-07), T-06 (dropped).
```
