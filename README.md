# Engineering a Harness for Long-Running Agentic Work

*How one developer manages context and memory across many Claude Code sessions and scripted multi-agent workflows (December 2026).*

## The problem

Three properties make naive agent use on a long-lived project risky:

1. **Side effects that cannot be undone cheaply.** Deletes, overwrites, pushes and large downloads. Some outputs also need an expert's review, so an agent must never mark them done.
2. **The human decides.** Scope, design and policy choices belong to the user, and every later session trusts the record of what was decided.
3. **Long horizons, many sessions, finite attention.** Work spans weeks and several sessions at once. Each session starts with no memory, and every always-loaded line costs attention on every turn.

A harness (files, commands, workflows, hooks and a gate) decides what the model sees, what it can do and what it may claim.

## Architecture

```mermaid
flowchart TB
  subgraph Memory["Repository as memory"]
    CM["CLAUDE.md: always loaded; rules and doc map"]
    SS["Start set, read in full: STATE, IMPLEMENTATION, open questions, handoff"]
    LK["Lookup docs, searched first: decisions, findings, ideas, known issues, future work, environment"]
    CM --> SS --> LK
  end
  subgraph Work["Workflow"]
    CMD["Slash commands and skills"]
    WF["/wflow: one scripted multi-agent workflow per step"]
    SA["Narrow subagents: reviewers, decision advisor, researcher"]
  end
  subgraph Enforce["Enforcement"]
    G["PreToolUse guard hook"]
    GT["Validation gate + pre-commit hook"]
  end
  subgraph Trace["Trace"]
    PL["Plans, reports, decision pages"]
    HO["Handoff blocks, commit Context: blocks"]
  end
  Human(["User"]) -- "validates every decision line" --> LK
  Work --> Trace
  Enforce -. "blocks or asks" .-> Work
  Memory -- "read by every new session" --> Work
```

## Memory: the repository is the memory

### Two tiers

| Tier | Docs | Rule |
|---|---|---|
| Always loaded | `CLAUDE.md` | a short map: who the work is for, safety rules, the doc table, where new information goes; procedures live in the files that use them |
| Start set, read in full at every session start | `STATE.md` (where things stand, what comes next, what waits on the user), 8 KB; `IMPLEMENTATION.md` (tasks with done criteria, and their status), 39 KB; open questions the project must answer, 9 KB; `handoff.md`, 4 KB | firm caps in KB, each and in total, plus a byte cap per line |
| Lookup, searched first | decisions (topic files with an index), findings (topic files with an index), ideas, known issues, future work, environment know-how | no size cap; agents grep, then read only the matching lines; a whole file is opened only by a job that needs the whole topic |
| Unbudgeted | plans, test reports, research, decision pages | one file per plan, measurement, study or round of questions |
| Frozen | `archive/` | append only; finished items move here word for word |

Items leave the start set when they are finished, never because a doc is big. Text that is still true is never shortened to fit. At its cap, a doc moves its finished items out in a commit of their own. If it is still over, a triage item asks the user what to finish, merge or put off.

### One home per fact

- **Status:** a task's status lives only on its line in `IMPLEMENTATION.md`, as "Done: … Left: …". STATE, the handoff, plans and open questions name the task ID and never retell its status.
- **Measurements:** a measurement lives in its report. Other docs copy the figure exactly, with its label, and link the report.
- **Rules:** a rule lives in one file. Commands, agents and skills point to it, so a change is one edit.
- **Precedence:** the decision log wins over other docs. A report wins on what was measured. On what the code does, the code wins, and the mismatch is reported; code that breaks a decision is reported, not followed.

### Where new information goes

| Information | Home |
|---|---|
| The user chose between options | a dated line in a decision topic file, in words the user has confirmed |
| An agent's recommendation the user has not confirmed | the ideas file |
| Something measured | a report, plus a one-line finding with its figure and the report link |
| Something read on the web | a research doc |
| Work to do | a task with a done criterion |
| A question only the user can answer | an open question marked **(you)** |
| A known problem | the known-issues file |
| Work put off | the future-work file |
| What only the next session needs | the session's handoff block |

### Decisions

- A decision line is written only after the user has seen its exact text and said yes.
- Each line states the rule in plain words, dated, newest last, in its topic file. It is cited as "DECISIONS <date>" and found with `grep "^- <date>"`.
- When a decision changes, the old line moves word for word to the archive.
- Conditional decisions keep their condition everywhere they are relied on.
- Questions reach the user as a decision page: one row per question, the options, what each changes, the cost, and a recommended option. The page ends with a reply format such as `1 A, 2 B`, or `all recommended`.

### Session handoff

Each session owns one block in `handoff.md`, headed `## Session <id> (<date>, <topic>)`:
- `**Resume with:** <the one next action> (you | next agent)`, naming the task or plan;
- **Steps in flight**, with the exact next step and its session-only paths;
- **Servers** left running, with port, PID and how to stop them;
- **Uncommitted** files.

A session replaces only its own block, and removes another session's block only when everything in it is committed or gone.

## Context management

- **Session start:** read STATE, then only the parts of IMPLEMENTATION the job needs. Lookup docs are searched, never read whole.
- **Budget:** about 250k tokens of context per session. Near it, the session finishes the step, writes its handoff, commits and continues fresh.
- **Heavy reading leaves the main session.** Searches across many files, reviews, research and runs over many settings go to subagents and workflows. The main session keeps their conclusions, not the file dumps.
- **Narrow subagents:**

| Agent | Powers | Role |
|---|---|---|
| Plan reviewer | read-only | reviews a plan against the code and the rules; cannot fix what it reviews |
| Code reviewer | read-only | returns findings to the main session |
| Decision advisor | read-only | weighs real options against the decision log and the measurements; returns one recommendation and a ready decision line; records nothing |
| Online researcher | web; writes one guide; its shell is limited by the hook to one script | sourced briefings for other agents, current-year sources as evidence |
| Workflow agents | as briefed | every brief opens with an assignment line naming the agent's role and files |

- **Full briefs:** every agent gets the goal, the files to read, what is ruled out, its scope, its check command, and the scratchpad as the only place for temp files. Agents read the rules file themselves; the brief names only the rules the task needs.
- **Growth control:**
  - A new rule needs the failure twice, or one safety slip.
  - Each process review lists rules that nothing touched and that a script or hook already enforces, for the user to retire.
  - A plan states its least gain before it is built.
  - A filter is dry-run on real data before it is trusted.

## Workflow: `/wflow`, one route that builds code

```mermaid
flowchart LR
  T[Triage: decide first?] --> P[Plan]
  P --> PR["Plan review: 3 reviewers + verifier, max 3 rounds"]
  PR --> B["Build: parallel agents on disjoint files, check agent per task, max 2 fix rounds"]
  B --> CR["Code review: 2 reviewers + verifier, one fix agent per finding, max 2 rounds"]
  CR --> D[Docs by the main session]
  D --> SR["System review, if the record shows divergences"]
  SR --> A["Approval stop: files, step ledger, items for the user, commit messages"]
  A -->|yes| C["Commit: work and process split"]
  A -->|change| B
```

- **One workflow per step.** The main session reads each result before it starts the next.
- **Code steps run in the main session.** Workflow scripts are plain JavaScript with no file or process access, so any step that runs code or reads files happens between workflows.
- **Fresh eyes.** Reviewers get the plan path, the task IDs and their focus, never the builder's conversation. A verifier tries to refute each finding before anyone fixes it, and each reviewer's finding IDs carry its own prefix.
- **Every finding gets a disposition:** fixed, not applied (and why), or for the user. Fixes from the last allowed round get one verifier and are listed as not re-reviewed.
- **Capped loops:** at most 3 rounds of plan review and 2 of every other step. Blockers left after the last round stop the run.
- **Disjoint files.** Build agents run in parallel only on files no other agent touches. Shared docs are edited by the main session alone.
- **Stops are stops.** An open question, a human-only step or a guard block ends the run. The session writes its handoff block first and never commits half a run.
- **A running record.** Each task's state, each step's workflow ID, verdict and rounds, and every divergence are kept as the run goes. The approval stop shows them as a step ledger, and the system review reads them.
- **The user approves every commit.** The approval packet reads in about a minute. Commits that change the AI layer carry a `Context:` block, one line per file.

**Commands and skills:**
- `/prime`: orient at session start.
- `/planning`, `/review-plan`, `/code-review`: plan and review.
- `/commit`: commit with its safety gate.
- `/decide`: record a validated decision and sweep every doc for its topic.
- `/explain`: explain a decision, rule or term at the user's level.
- `/safety-check`: safety and secrets checks on what is staged.
- `/system-review`: find process gaps after a run.
- `/flow`: the subagent fallback for `/wflow`.
- `drift`: six reviewers check the docs against the decision log, then fix agents run on disjoint files.
- `plan-architecture`: explores an approach before a task plan is written.

## Enforcement: hooks and the gate

- **Guard hook (PreToolUse on Bash):**
  - **blocks:** deletes anywhere (`rm`, `rmdir`, `find -delete`, `git rm`, and deletes inside inline code), a downloader's prune mode, `sudo` and `git push`;
  - **asks the user** before every real download;
  - **restricts the research agent** to one allow-listed script;
  - **is tested** by its own unit tests.
- **Validation gate:** the doc checks, then the unit tests. With `--staged`, as the git pre-commit hook runs it, it also refuses work files staged without any doc, and data files, models, secrets, download markers or anything over 1 MB.
- **Doc checks:**
  - start-set caps (each doc, a 10% margin while a triage item waits, and the total) and a byte cap per line;
  - the indexes and links of the lookup docs;
  - every test report is linked from a findings file;
  - no ticked task says it is still open;
  - STATE's Next tells no status;
  - every handoff block has a heading and a resume line.
- **No bypass.** `git commit --no-verify` is forbidden. A blocked action is reported, never routed around. Agents list files that should go, and the user deletes them.
- **Shared index.** Sessions run side by side on one git index, so every commit names its paths, and `git diff --cached --stat` runs just before it.

## Feedback loops

| Loop | What runs | What it catches |
|---|---|---|
| Inner | the validation gate on every commit, enforced by the pre-commit hook | broken tests, docs over budget, staged data files or secrets |
| Review | fresh-context reviewers, a refuting verifier, capped rounds | design and code faults before they land |
| Process | a system review of the running record; command edits applied when tied to a divergence; edits to the rules file, hooks or settings shown to the user as a diff | gaps in the commands |
| Growth | a new rule needs a repeat; enforced, untouched rules listed for retirement | rule files that only grow |
| Evidence | research with a source check before a process change; least gain stated in the plan | process work that cannot pay for itself |
| Human | approval stop before every commit; decision pages with a reply format | anything only the user may decide |

## Principles

1. The repository is the memory, in two tiers: a small start set read in full, and lookup docs searched first.
2. One home per fact, per status and per rule.
3. Agents recommend; the user decides, line by line.
4. Enforce with code; keep prose for judgment.
5. Fresh eyes, several of them, and a verifier that refutes.
6. Done means a command showed it; tests are never weakened.
7. Every step leaves a trace.
8. The harness earns its growth: a stated gain, current evidence, a repeated failure.
