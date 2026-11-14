# Coordinate — work across expert areas

A coordination lives in `coordinations/<stamp>-<Name>/` and has a row in `coordinations/index.md`. It
works in rounds, and each round runs in one of two modes:

- **Simple mode.** The coordinator does the work itself, with the involved experts' context, and then
  records it in each of those experts.
- **Dispatch mode.** The coordinator dispatches expert agents, verifies their handoffs, and never codes.

Every round first shows a short summary with an authority block, and acts only after the user's go.
Read `rules.md` first.

## 1. Start

1. Find `<root>` as in `turn.md` §1. Read the root `AGENTS.md` (repos, authority defaults, agents),
   `.env` and `experts/roster.md`, then run the audit (`git.md`).
2. Then read the coordination's `session.md`, and the open round's latest `summary-vN.md`, `plan-vN.md`
   (dispatch mode) and `coordinator-log.md`. A resumed round continues from the log's last entries.

Expert files depend on the round's mode. In simple mode, read the involved experts' `important.md`
while you draft the summary (§6). In dispatch mode, read no expert's `important.md`, `session-index.md`
or turn files: you work at the level of general decisions, and you read handoffs only to verify your
round.

## 2. Invocation

- **`<prefix>-coordinate <Name> <input>`**: continue the coordination whose folder is `<Name>` or ends
  in `-<Name>`. If several match, take the one with an open round; otherwise ask. If none matches,
  create `coordinations/<stamp>-<Name>/` (the stamp from `git.md`) with:
  - `task.txt`: the input, verbatim, never edited;
  - `feedbacks.md`;
  - `session.md`;
  - `suggestion.md`: its entry from `suggested-coordinations.md`, when it has one (§9);
  - its row at the top of `coordinations/index.md`.
- **`<prefix>-coordinate <description>`**: match the About lines in `coordinations/index.md`. If none
  fits, an entry in `suggested-coordinations.md` that fits gives the name. Otherwise ask, suggesting a
  PascalCase name (after a meeting, for example, `CheckoutRedesign`).
- **A closed coordination** (§10) is never continued. Say so, and offer a coordination that names it.
- One person works on a coordination at a time. Anyone may continue it once a round is committed.

## 3. Records

- **`feedbacks.md`**: every user input, verbatim, latest on top, tagged with its round. Each entry is a
  `## <yyyy-mm-dd hh:mm> — round NN — input` heading, the quoted words, and an `**Answered by:**` line.
  Dispatches and returns never go here.
- **`session.md`** (at most 16 KB):
  - the current round, its mode and its status;
  - the next action;
  - in dispatch mode, the dispatch table: command, expert, turn folder, agent, status;
  - one line per closed round, with its mode;
  - `## Open items`: final-state items not met, open questions and gaps, carried from round to round.
    An item leaves when it is answered, built, moved or dropped;
  - `Status: CLOSED <yyyy-mm-dd>` at the top, once the coordination is closed (§10).
- **`roundNN/coordinator-log.md`**: written **as information arrives, never reconstructed at the end**.
  - **Decisions** `D1`, `D2`, …: each with its trigger (`C3 Q2`, or a user input), the decision, its
    reason, and whether it stays within the approved summary or the user approved it.
  - **The event log, with times**:
    - the go, and each code repo's branch with its starting HEAD;
    - in simple mode, each change and check as it is made;
    - in dispatch mode, every dispatch (command, expert, agent, turn) and every return (outcome,
      commit, what you verified, the result);
    - every user input and what it caused;
    - pauses and resumes (what was running, the code repos' HEADs);
    - blockers, checkpoints (with SHAs) and the close.

  Update the log as the work progresses, and before every reply. A new session must be able to resume
  from `session.md` and the log alone.
- **The row in `coordinations/index.md`**:
  `- [<stamp>-<Name>](<stamp>-<Name>/session.md) — <round NN open | round NN closed | closed <yyyy-mm-dd>> — <About>`.
  `<About>` is the coordination's purpose in at most 200 characters, written when the coordination is
  created. Refresh the status whenever a round opens or closes, or the coordination closes
  (`rules.md` §9).
- **Other files**: inputs that several rounds need sit at the coordination root. A round's files sit in
  `roundNN/`: `summary-vN.md`, `plan-vN.md`, `results-vN.md`, `human-handoff-<person>-vN.md`, and
  evidence. A delivered version is never edited.

## 4. Rounds

A round is one change set: summary, go, the work, verification, close.

- **Open** a round when you start drafting a change set: create `roundNN/` (the next number), log it,
  and refresh the index row. Entries in `suggested-coordinations.md` that are headed by this
  coordination's folder name are this round's to take or to leave (§9).
- **Choose the mode from the task.**
  - **Dispatch mode** when the work needs the experts themselves: decisions inside their areas,
    discussion between experts, or handoffs where one expert's result shapes another's work.
  - **Simple mode** when the task is clear enough to do directly with the involved experts' recorded
    context.

  The number of experts does not decide it. When the user's request names a mode, use it. Each round
  chooses again, so a round in one mode may follow a round in the other.
- **A change to the final state, the authority or the mode** needs a new summary version and a new go.
  Changes to details do not.
- **An input that needs no change set** (a question, a note, no round open): record it, update
  `session.md`, and commit those two files, with `suggested-coordinations.md` when the input changed
  it.
- **The user may stop a round at any time.** Nothing is reset. An abandoned round is recorded and
  committed.
- **Pause** (near a session limit, for example): stop working and dispatching, log what is still
  running, write the next action in `session.md`, and make a checkpoint (§8).
- **While a round is open**, replies end with `Manage: round NN open — last checkpoint <sha | none>`.

## 5. Summary and plan

**`summary-vN.md`** is for the humans: short and plain. Every round has one.

```markdown
# <Name> — round NN — summary vN
<yyyy-mm-dd hh:mm> · mode: simple | dispatch · for your go · dispatch mode: details for the experts in plan-vN.md

## 1. Goal
## 2. How the work is set up (simple: what changes in each involved expert's paths, in which order; dispatch: who does what, in which order, what runs in parallel)
## 3. The final state (what will be true when done, described so it can be observed)
## 4. Constraints and their sources (each constraint that rules an option out, with its primary source)
## 5. Authority
| Item | Setting |
|---|---|
| Code repos involved; branch `<feature-prefix><kebab-name>` from a fresh integration branch | <repos> |
| Local, path-scoped commits on the feature branch, one per expert area | always on |
| Push the feature branch at round close (never a protected branch) | yes / no |
| Open a PR into the integration branch | yes / no |
| <each further row of the root AGENTS.md authority defaults> | no unless ticked |
## 6. Acceptance checks · out of scope · suggested coordinations · your steps
## 7. Questions (numbered, each with a recommendation)
```

The authority rows start from the defaults in the root `AGENTS.md`. The user gives the go once, on the
summary. In dispatch mode, every command copies the authority verbatim, and no expert inherits an
exception from an earlier round.

**`plan-vN.md`** exists in dispatch mode only, for you and the experts. It holds:

- the baseline: repos, branches and HEADs;
- the experts and their owned paths for this round (from the roster, narrowed);
- the **integration owner** for shared host files and cross-feature tests: never you; by default, the
  expert owning the largest part of the change;
- the order and the parallelism;
- every command as a copyable envelope (`turn.md` §5);
- the verification plan;
- the risks.

## 6. Simple mode

1. **Before the summary**, read the involved experts' `important.md`, and other expert files only as the
   task needs them. An `important.md` rule gives way only to an explicit user decision: when the task
   conflicts with one, ask. Then write the summary and wait for the go.
2. **After the go, branch** each involved code repo (`git.md`, "Code repos"), and log the starting HEADs.
3. **Work** only inside the involved experts' owned paths, plus the shared host files the change needs.
   Restricted commands, deploys, and database or cloud changes run only when the authority ticks them.
4. **Verify**: the build and tests of every repo touched, and browser checks where relevant.
5. **Commit** once per expert area in each code repo (`git.md`, "Code repos").
6. **Record the round in each involved expert**, with one stamp (`git.md`) for all of them:
   - `experts/<Expert>/turns/turn-<stamp>-<Name>/session-summary.md`:

     ```markdown
     # Turn <stamp> — <Name> round NN, simple mode — <Expert>
     About: <the round's purpose here, in at most 200 characters; it becomes the session-index row>
     Status: DONE | PARTIAL
     Record: coordinations/<coordination folder>/roundNN/

     ## What changed here (paths, and the commit SHA per repo)
     ## Checks
     ## Rules made or changed (with any merged or removed to make room)
     ```

   - its row at the top of that expert's `session-index.md`;
   - its `important.md`, only where the round made or changed a rule of that area (at most 30,720
     bytes).

   An expert that the summary creates gets its directory first (`turn.md` §6), with the summary's lines
   about it as `task.txt`. The full record stays in the coordination: the summary, the log and the
   results.

## 7. Dispatch mode — after the go

- **Branch** each involved code repo, with the same name everywhere (`git.md`, "Code repos"), and log
  the starting HEADs.
- **Turn names.** Take a stamp (`git.md`), giving `turn-<stamp>-<Name>`. A second command to the same
  expert in the same minute takes the next minute.
- **Agents.** The prompt is the envelope. Run agents in the background and continue as they return.
  - In Claude Code, use the Agent tool with `subagent_type` `<prefix>-expert-xhigh` (the default),
    `-high` (narrow fixes) or `-max` (the hardest design).
  - In Codex, spawn `<prefix>_expert_xhigh` (the default), `_high`, `_medium` or `_low` (narrow
    follow-ups only).
- **Parallel** only when owned paths are disjoint and no two experts build in the same checkout at the
  same time. Otherwise, dispatch in waves.
- **A follow-up for the same expert** goes to the same agent as a new command, with a new stamp and a new
  turn folder.
- **No sub-agents on this host, or a launch failed**: give the user the envelope to paste into a new
  session (`<prefix>-plan <envelope>`), and wait for their word.
- **Human owners**: write `roundNN/human-handoff-<person>-vN.md`. The user tells you when it is done.
- Log every dispatch and return, and keep the dispatch table in `session.md` current.

**Verification — in dispatch mode you never edit product code:**

- **You may** read the code repos, run builds and tests, run browser checks, run
  `git status/diff/log/fetch`, and create or check out the coordination branch. You push that branch or
  open the PR only when the authority allows it; otherwise the human does, and the results say which.
- **You never** edit product files, commit in a code repo, deploy, change databases or cloud resources,
  run restricted commands, or write in an expert's directory.
- **Per handoff**, check that:
  - the commit touches only owned paths (`git -C <repo> show --stat <sha>`);
  - the build and tests pass;
  - browser checks pass, where relevant;
  - any `important.md` the turn edited is at most 30,720 bytes, and the handoff names what it merged
    or removed to make room;
  - the expert wrote its `session-index.md` row.

  A defect goes back to its owner as a fix command.
- **Questions and objections**: decide within the approved scope, or ask the user. An expert's
  `important.md` rule is overridden only by an explicit user decision. Log each decision when you make
  it.

## 8. Checkpoints and close — the round's manage commits

**Checkpoint**, after verified work (in dispatch mode, after each verified wave) and before any pause.
Commit and push (`git.md`):

- the coordination folder and `coordinations/index.md`;
- `suggested-coordinations.md`, when you changed it;
- the round's verified turn folders, with those experts' `session-index.md`;
- the `important.md` of experts with no turn still running.

Turns still running stay out. Use the message `coordinations/<stamp>-<Name>: round NN checkpoint — <what>`,
and log the SHA.

**Close:**

1. Write `roundNN/results-vN.md`:

   ```markdown
   # <Name> — round NN — results vN
   ## Work done (simple: each expert area's changes and commit SHA; dispatch: each command's outcome, handoff link and commit SHA)
   ## Final state, item by item (met / not met)
   ## Gaps and questions (numbered, with recommendations)
   ## Suggested coordinations (each for your yes; §9)
   ## important.md (rules merged or removed to make room; files still above 90 % of the cap)
   ## Suggested next round, and its mode
   ## Milestones (times; the full log: coordinator-log.md)
   ```

2. Push the branch or open the PR only if authorized. Otherwise, the results say the human does it.
3. Change `experts/roster.md` and the root `index.md` only when a directory was created, closed or
   rescoped, as proposed in the summary.
4. Update `session.md`: mark the round closed, add one line to the round table, and bring
   `## Open items` up to date with the results. Then refresh the coordination's row in
   `coordinations/index.md`.
5. Commit and push everything left from the round, with explicit paths, and give the receipt line.
6. End with:
   `To continue this coordination in a new session: /<prefix>-coordinate <stamp>-<Name> <your message>`
   (in Codex, `$` instead of `/`).

## 9. Suggested coordinations

`suggested-coordinations.md`, at the repo root, lists coordination work the user approved for later and
nobody has started: newest first, in the shape its header gives. An entry is headed by the `<Name>` of
a coordination that does not exist yet, or by the folder name (`<stamp>-<Name>`) of another
coordination, for a later round there.

**An entry is written only on the user's word.**

- **The user sends part of the work to a later coordination** ("this needs its own coordination"):
  write the entry in the same reply.
- **You find work that this coordination's `task.txt` does not cover, that needs two or more experts and
  can be planned and accepted on its own**: don't do it on the side, and don't write the entry yet.
  Propose it under "suggested coordinations" in the summary (§5) or the results (§8), or as a numbered
  question, with its name, one line and its start command. Write the entry after the user's yes. The go
  on a summary that lists it is that yes.
- An expert in a coordinated turn raises such work in its handoff's Questions; you carry it to the
  user. A direct turn writes entries by the same rules, with the turn as the source (`turn.md` §3).

Every entry quotes the words that approved it and names their `feedbacks.md` entry. The explanation is
at most five lines; longer material stays in this coordination as a versioned file, and the entry links
it. When an entry for the same work exists, propose a change to that entry, not a second one. This
coordination's own next round is never an entry: it is the next action in `session.md`. Work in one
area is not an entry either: name the expert in the results.

**An entry leaves in two ways.**

- **Its work starts.** Move the block, unchanged, into the folder that takes it:
  - when you create a coordination (§2), its entry (the same `<Name>`, or the entry the request names)
    becomes `suggestion.md` at the coordination's root;
  - when you open a round (§4), each entry headed by this coordination's folder name that the round
    takes goes into `roundNN/suggestion.md`.

  If an entry seems to cover the same work under another name, ask first.
- **The user drops it**, because the work was done elsewhere or is no longer wanted. When you see that,
  ask. On the user's word, remove the entry and log where the work went.

An entry headed by a `<Name>` alone, whose coordination has a row in `coordinations/index.md`, has
started: remove it. Whoever changes the file restores the order, and commits it with their own paths
(`git.md`).

## 10. Closing the coordination

Rounds close as §8 says. The coordination itself closes only on the user's word, with no round open.

1. Go through `## Open items` in `session.md` with the user. On their word, each item gets one end:
   - an entry in `suggested-coordinations.md` (§9);
   - a named expert, with the command that starts its turn (`<prefix>-plan <Expert> <request>`);
   - dropped.
2. Put `Status: CLOSED <yyyy-mm-dd>` at the top of `session.md`, with where each open item went.
3. Set the status of the row in `coordinations/index.md` to `closed <yyyy-mm-dd>`.
4. Commit and push (`git.md`), and give the receipt line.

A closed coordination is history. It is never continued: other work starts a coordination that names
it.
