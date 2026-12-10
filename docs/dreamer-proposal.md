# Proposal: Dreamer for task memory review

Discussion: [issue #1254](https://github.com/BaaRai/ARTEX/issues/1254).

Status: discussion draft with an opt-in, tool-free library prototype. No runtime
registration, background scheduling, database migration or planner injection is
included. This is not an available agent in the UI yet.

## Motivation and existing behavior

The planner already receives a graph overview and recent facts, can page older
facts, and has [continuation lookup](../agent/planner_focus.go) and
[graph compaction](../agent/compaction.go). It also has a
[periodic heartbeat](../server/engine.go). The gap to investigate is whether useful
observations remain buried in activity logs, or relationships across older facts
remain unnoticed between planning rounds. This proposal does not assume that
the planner lacks a global view altogether.

Dreamer would periodically review existing task records and return a small,
traceable set of candidate facts, relationship updates and advice for review.
Unlike compaction, which summarizes recorded graph nodes, it would also surface
observations not yet promoted from activity logs into the graph.

## Proposed lifecycle (not wired in this prototype)

- Off by default, with explicit operator opt-in. Start with tasks that are
  running: no calls for paused, queued, not-started, settling or terminal tasks.
  "Not paused" alone is insufficient, since completed tasks are also not paused.
- Run only when new eligible activity exists, on a bounded cadence, at most one
  pass per task. Read task-local activity windows plus a bounded selection of
  existing facts; retain a cursor and gradually revisit older facts without
  loading the entire task history into one prompt.
- Use the task's configured provider, accounting and cancellation context. Keep
  a separate small budget so optional reflection cannot exhaust execution budget.
  No tight retries on failure, no repeated full-history scans.
- Pause, stop, deletion, provider changes or task restart invalidate in-flight
  work. Before any future persistence, atomically check the run generation and
  active state. A canceled or stale response cannot advance the cursor or publish
  suggestions. Commit the cursor and accepted review batch together.
- Deduplicate by source identity and content version; exclude Dreamer's own
  output from input. Resuming or restarting must not replay accepted/dismissed
  advice. A revised source can justify a new review.

## Output and authority

| Kind | Meaning | Evidence |
| --- | --- | --- |
| `candidate_fact` | Observation recovered from a log; not a verified fact | Activity ID and exact quotation |
| `relation` | Proposed `supports`, `contradicts`, `duplicates` or `supersedes` link | Both existing fact IDs and quotations |
| `advice` | Short suggestion to review a missing record, inconsistency or evidence gap | Relevant activity/fact citations |

Relations point from `from_fact_id` to `to_fact_id`; for example, a newer fact may
supersede an older one. Never silently merge, delete or overwrite original facts.
Preserve source attribution, uncertainty and version history. A valid quotation
proves only that the text appeared in a supplied record; it does not prove the
claim or the proposed relationship is correct.

All output starts as `needs_review`. The initial consumer is the operator. A
later planner-facing digest should contain only reviewed observations, be shown
at an existing planning boundary, and retain citations and the untrusted-data
boundary. Advice is not an instruction to dispatch work or authority to expand
scope, change approvals, prove goals or complete a task.

Dreamer has no shell, HTTP, MCP, skill or mutation tools. Its only external call
is to the explicitly supplied LLM provider. It summarizes records; it does not
generate probes, commands, exploit chains or new target suggestions. Task data
is untrusted and cannot alter these permissions. No cross-task memory in this
first proposal.

## Minimal prototype

[`agent.Dreamer`](../agent/dreamer.go) implements one reflection pass. Its zero
value is disabled. A test or experimental caller must set `Enabled: true`, supply
an existing `llm.Provider`, and pass a `DreamerSnapshot` to `Reflect`.

- The snapshot must describe a running, unpaused, unqueued task. Each source
  carries its task ID, activity/fact ID, origin and exact excerpt. Callers must
  obtain these from trusted task-local storage and remove secrets before sending
  them to the model; this library does not authenticate callers or load/redact
  database records itself.
- At most 64 sources, 4 KiB per excerpt and 24 KiB of encoded source data. Large
  inputs are rejected, not silently truncated. The one completion requests 4096
  output tokens with a two-minute context deadline. The provider must honor
  cancellation. Truncated output is rejected, with usage returned to the caller.
- Input uses the existing nonce-tagged data envelope. No tools are supplied or
  executed. Output must be one bounded JSON object, with at most six proposals,
  known fields and valid source IDs/exact quotations. Both endpoints of a
  relation must be cited existing facts. Tool-call responses are rejected.
- Only in-memory proposals are returned. No facts, edges, hints, intents or logs
  are written, and no advice reaches the planner automatically. The caller must
  cancel the context when the task pauses/stops; the function rejects late
  success after cancellation. The snapshot itself is not a live lifecycle guard.

The scheduler, durable cursor/deduplication, secret filtering, provider routing,
usage persistence, atomic lifecycle checks, role editor and review UI remain
design work. The prototype cannot yet be enabled through a server setting.

## Validation and discussion

The [unit tests](../agent/dreamer_test.go) use synthetic task records and a fake
provider. They cover opt-in/inactive skips, task isolation, source/input bounds,
fact-link direction, literal citations, invalid/truncated completions, tool-call
rejection, usage on failure and cancellation followed by late success. They do
not establish model quality or end-to-end task integration.

Before runtime integration, add Linux integration tests for pause/resume,
deletion/restart, provider changes, atomic cursor publication, replay/dismissal,
budget exhaustion and isolation from normal task scheduling. Evaluate whether
the proposals recover useful omissions without repeating existing summaries.

Questions for maintainers:

1. Is a separate role justified, or should this extend the existing compactor?
2. What cadence/input selection gives useful additional coverage at acceptable cost?
3. Should the first UI support review only, before any reviewed digest reaches the planner?
