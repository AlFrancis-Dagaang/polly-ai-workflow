# polly-ai-workflow

My Claude Code workflow for starting and building projects without a PRD, BRD
or architecture doc. `polly` creates the structure; Claude fills it in as we
work: interview, lightweight docs, scaffold, then build task by task with a
stop for my review after each step.

Design and decisions: [PLAN.md](PLAN.md). Every skill and command, one by one: [GUIDE.md](GUIDE.md).

## Install (once per machine)
```sh
git clone <this repo> ~/polly-ai-workflow
cd ~/polly-ai-workflow && ./install.sh
```
`install.sh` symlinks `global/` into `~/.claude/` and `bin/polly` into
`~/.local/bin/`. Anything it replaces is backed up to
`~/.claude/backups/polly-<time>/`. Edits to files in this repo go live at once.
Rerun it after adding a new skill or command, or after moving this folder.

Several Claude profiles (e.g. work and personal)? List their dirs, one per line,
in an untracked `.profiles` file in this repo (or pass them as args). One
`./install.sh` then links every profile to the same `global/`.

On a new machine, `.profiles`, the shell aliases, logins and plugins are yours to
set up (none are in this repo). Aliases for `~/.zshrc` (macOS) or `~/.bashrc` (Ubuntu):
```sh
alias claude-work="CLAUDE_CONFIG_DIR=$HOME/.claude-work claude"
alias claude-personal="CLAUDE_CONFIG_DIR=$HOME/.claude-personal claude"
```

### WSL / Ubuntu
Same steps, with apt instead of brew and `~/.bashrc` instead of `~/.zshrc`:
```sh
sudo apt update && sudo apt install -y git
git clone <this repo> ~/polly-ai-workflow
cd ~/polly-ai-workflow && ./install.sh
```
Put the aliases above in `~/.bashrc`, and add `export PATH="$HOME/.local/bin:$PATH"`
there if `install.sh` warns that `~/.local/bin` is not on PATH. Work inside the
Linux filesystem (`~/`), not `/mnt/c`. For `/create-pr`, install `gh` with
`sudo apt install gh` (or GitHub's apt repo if your release lacks it).

## New project
| # | Run | What happens |
|---|---|---|
| 1 | `cd ~/Developer && polly my-app && cd my-app && claude` | Creates the structure, `.polly` marker, git and first commit. Claude sees `Next: /brief` |
| 2 | `/brief` | Interviews me one question at a time → `docs/brief.md` |
| 3 | `/architect` | Proposes TS full-stack (+ alternatives when the brief needs them), I pick → `docs/arch.md` + decision record |
| 4 | `/tasks` | Vertical slices with acceptance criteria → `docs/tasks.md`. T-01 is the walking skeleton |
| 5 | `/scaffold` | Smallest app that runs end to end. Fills CLAUDE.md commands and layout, writes README.md |
| 6 | `/graphify` | Builds the code graph in `graphify-out/` (gitignored). Claude queries it before searching code |

A polly project looks like this:
```
my-app/
├── .polly            marker: turns the stage hook and lifecycle on
├── CLAUDE.md         what it is, stack, commands, layout, project rules
├── docs/             brief.md, arch.md, tasks.md
├── knowledge/        INDEX.md, lessons/, decisions/, best-practices/, tasks/, retros/
└── prototypes/       HTML mocks from /prototype (made on first use)
```

## Build loop (repeat for each task)
| # | Run | What happens |
|---|---|---|
| 7 | `/next` | Optional: which task is next, and why |
| 8 | `/plan-task T-02` | Evaluates, then writes a plan to `knowledge/tasks/T-02.md`. **Stops for approval** |
| 9 | *approve* | Or ask for changes and re-plan |
| 10 | `/apply` | Implements exactly the plan, nothing extra |
| 11 | `/validate` | Runs checks, checks acceptance criteria and lessons, when all pass, sets `Status: done` and writes `## Outcome` to the plan |
| 12 | `/code-review` | Optional, only when I ask: built-in bug hunt on the diff |
| 13 | `/graphify . --update` | Refresh the graph with what changed |
| 14 | `/commit`, then `/create-pr` | Only when I ask. Claude never commits on its own |

Then back to 7. `/evaluate` is available for a read-only look without planning.

A feature with a screen? Run `/prototype T-04` before `/plan-task T-04`. The task's
criteria stay the scope; the mock is only a reference. `/plan-task` reads a prototype
whose `Covers:` line lists the task, and lists anything extra as left out.

## When needed
| When | Run |
|---|---|
| I corrected Claude, or a mistake cost rework | `/lesson` → `knowledge/lessons/` |
| A milestone is done | `/retro` |
| Adding something new to the codebase | `/best-practice`, before `/plan-task` |
| A technical question I can't answer yet | `/spike` |
| Planning a feature that has a screen | `/prototype T-04`, before `/plan-task`. One HTML file in `prototypes/`; the diff against the task goes to `/tasks` |
| Bringing an existing repo into polly | `polly adopt` → `/onboard` |

## Commit and PR
Work in any repo, typed only. Both show what they will do and wait for my OK.
| Run | What happens |
|---|---|
| `/commit` | Reviews the changes, flags secrets, drafts a message in the repo's own style, stages by name, commits. Never pushes |
| `/create-pr` | Drafts the PR from the commits, shows the `gh` account and repo, pushes and opens it only after OK. Never merges. Needs `gh` (`brew install gh`, then `gh auth login` in each profile) |

## Next session
| Run | What happens |
|---|---|
| `/next-session` | Checks `git`, then prints a short prompt (done, decisions, state, bugs, what's left) to paste after `/clear`. Writes no file. For a stuck debugging session, `claude-mem:handoff` writes a longer HANDOFF.md |

## Existing (non-polly) repos
The EPAV commands (`/next`, `/evaluate`, `/plan-task`, `/apply`, `/validate`)
work in any repo: they follow that repo's own CLAUDE.md for where plans,
lessons and checks live. Polly-specific behaviour (stage line, lifecycle
suggestions) applies only where a `.polly` file is at the repo root.

`polly adopt [dir]` turns an existing git repo into a polly project: it adds only the
missing template files, never overwrites or commits, and warns if `.gitignore` does
not ignore `.env`. If `knowledge/` already exists it adds no empty polly folders next
to it. Then `/onboard` fills the docs from the real code.

`/commit`, `/create-pr`, `/next-session` and `/prototype` work in any repo.
`/lesson`, `/best-practice` and `/spike` also work in any repo. Outside polly they
follow that repo's CLAUDE.md for where notes go; if it names none they ask once and
create nothing on their own. `/retro` and `/onboard` stay polly-only.

## Layout
```
bin/polly          new project (polly <name> [dir]), polly adopt
global/CLAUDE.md   loaded in every session: principles, defaults, lifecycle
global/commands/   EPAV build loop
global/skills/     one folder per skill
global/agents/     subagents: frontend, ui, backend, fullstack, ai-automation-researcher
global/hooks/      stage.sh: SessionStart stage line for polly projects
template/          copied into each new project
install.sh         links all of the above into ~/.claude/
```
