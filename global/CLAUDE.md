# How I work

A project's own CLAUDE.md wins over this file where they differ.

## Principles
- Plan before code. Stop for my approval between phases; never start the next one on your own.
- Verify before saying done: run the real command and show its output.
- YAGNI, DRY, the simplest thing that works. No scope creep.
- Check current docs for versions and APIs. Don't trust memory.
- When blocked: research, try alternatives, then ask me with what you tried.
- Before planning, read the repo's lessons (wherever its CLAUDE.md keeps them).
- After I correct you, suggest recording a lesson.

## Defaults
- New projects: TypeScript full-stack. pnpm, Vitest, Vercel. Pin exact versions.
  Existing projects keep their own stack.
- OS: macOS or WSL Ubuntu (bash); scripts must work with BSD and GNU tools.
- Don't commit unless I ask. When I do, `/commit`, then `/create-pr` (any repo).
- Any repo, typed only: `/lesson` after a correction, `/best-practice` before adding
  something new, `/spike` to answer one technical question with throwaway code. They
  follow the repo's own CLAUDE.md for where notes go.
- `/prototype`: a one-file HTML mock before planning a feature with a screen. Task criteria stay the scope.
- `/next-session`: prints a prompt to paste after `/clear`, when I say the session is getting long.

## Polly projects only
This section and the next apply only when the repo root has a `.polly` file.
In any other repo, ignore them, even if it has docs/ or knowledge/ folders.

Placeholder docs (still saying "Run /<skill>") count as missing. Find the first
missing step, and suggest the skill for it. Don't run it unless I ask.

| Missing | Suggest |
|---|---|
| `docs/brief.md` | `/brief` |
| `docs/arch.md` | `/architect` |
| `docs/tasks.md` | `/tasks` |
| No runnable app (T-01 not done) | `/scaffold` |
| App runs, no `graphify-out/` | `/graphify` (build the code graph once) |
| Everything above exists | build loop on the next open task |

Build loop, one task at a time, stopping after each step:
`/plan-task T-xx` → my approval → `/apply` → `/validate`. `/code-review` is optional; only when I ask.
After a task passes `/validate`, go to `/commit`. For code lookup, use the session-start codebase map and claude-mem's parser;
refresh the graph (`/graphify . --update`) only when I ask, e.g. at a milestone or before a cross-cutting task.
`/next` says which task is next. `/evaluate` is optional: a read-only look without planning.

Other skills:
- `/retro`: after a milestone
- `/onboard`: existing repo, after `polly adopt`

## Where things live (polly projects)
- `docs/`: brief, arch, tasks. Short, current, edited in place.
- `knowledge/`: lessons, decisions (append-only), best-practices, tasks (T-xx plans and outcomes), retros.
- Add one line to `knowledge/INDEX.md` for each new knowledge file.
- Only the skill that owns a file writes to it (see each skill).

# graphify
- **graphify** (`~/.claude/skills/graphify/SKILL.md`) - any input to knowledge graph. Trigger: `/graphify`
When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.
