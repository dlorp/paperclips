# AGENTS.md — paperclips

Machine-facing contract for agents working in this repo.

## What this is

`paperclips` is a Rust workspace with two binaries:
- **papercuts** — log friction (what to fix) — `.papercuts.jsonl`
- **paperclip** — log wins (what to keep) — `.paperclips.jsonl`

Forked from [treygoff24/papercuts](https://github.com/treygoff24/papercuts) (MIT).

## Build and gate

```bash
cargo build --workspace
cargo test -p papercuts --test cli
```

## Key concepts

- **Cuts** (papercuts): friction. Log when something wasted time or behaved unexpectedly.
- **Clips** (paperclip): wins. Log when something exceeded expectations or saved real time. "Worked correctly" is noise — clips should name the concrete value.
- **Overlaps**: same `--where` in both logs = load-bearing AND sharp-edged
- **`--where`**: component or path the record is about. The join key.

## What to log, when to log, what review produces

| Direction | What to log | When | Format |
|-----------|-------------|------|--------|
| Cut | Friction that wasted time, broke expectations, or caused rework | Immediately, while context is hot | `papercuts add "..." --where <component> --severity <minor/major/blocker> --tag <area>` |
| Clip | Wins that exceeded expectations, saved significant time, or revealed hidden functionality | Same session, before context decays | `paperclip add "..." --where <component> --impact <nice/solid/huge> --tag <area>` |

`--impact trivial` is accepted as an alias for `nice`.

`paperclip review` joins both logs on `--where` and produces Overlaps — pairs where the same component both cut you and delivered value. These are the highest-signal records: they tell you exactly where to invest fix-while-keeping effort.

Review reads each overlap pair and assigns a shape:
- **Shape A**: Same component, different aspect — fix the edge, keep the value
- **Shape B**: Value confirmed, access broken — amplify discoverability
- **Shape C**: Context-dependence — add a mode or config flag

## Closing records

A record is open until it reaches a terminal state. Closing is evidence, not housekeeping.

| Record | Closes when | Command |
|--------|-------------|---------|
| Cut | The failure is gone where it runs, and checked | `papercuts resolve <id> --resolution <what fixed it> --resolved-by <who> --verification-method <how checked> --verification-result <what the check found> --linked-task <id or null>` |
| Cut | It will not be fixed, with a reason | `papercuts wontfix <id> --reason <why> --owner <who>` |
| Clip | The win is written where the next session inherits it (`AGENTS.md`, `CLAUDE.md`, a skill) | `paperclip promote <id> --agent <who>` |

- Resolve after the fix is live, not when it merges. A merged fix that has not run proves nothing.
- If a resolved failure comes back, file it again. The new cut carries `recurrence_of` and stays open; never edit the old record.
- Aging a cut out with `wontfix` is a decision with a reason, not a way to empty the queue.
- Name the cuts a commit fixes in a git trailer, so a reviewer or a script can join the fix to the cut:

  ```
  Papercut: pc_0123456789ab, pc_...
  ```

Details and output shapes: [README.md](README.md), "Resolve with verification" and "Recurrence anchoring".

## Example overlap (Shape A)

```
CUT:  bridge-trigger "fires without priority check" — sharp edge
CLIP: bridge-trigger "auto-dispatches useful work, cleared the backlog unattended" — value delivered
→ Shape A: the trigger works (autonomous dispatch, cleared backlog) but has a sharp edge (no priority check)
```

## Invariants

- Append-only. stdout = data only. stderr = errors only.
- Old logs without `where` still work (review treats them as unjoinable).
- Resolutions and wontfix decisions append to `.feedback-resolutions.jsonl`; the latest record per id wins.
- The three logs are gitignored. The repo ships the tool, not anyone's data.
