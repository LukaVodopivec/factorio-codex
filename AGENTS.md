# Factorio Codex Agent Guide

## Project goal and lifecycle

- Lifecycle state: active
- Lifecycle class: personal-tool
- Repository owner: Luka
- Human developers: Luka only
- Engineering mode: agent-only
- Human code review: never
- Human decision scope: hard-authority approvals only; agents decide product outcomes
- Project goal: Show how Codex bots think about and architect a Factorio
  factory: two reasoning sessions plan and direct one physically embodied
  character through text-only tools, the mod does every deterministic chore,
  and the strategist's thinking is shown in the game.
- Non-goals: Image perception, agent-facing Lua or console execution, built-in
  model loops, game-chat control, multiple controllable bodies or gameplay
  writers, agent-owned orchestration services, hosted services, teleportation
  of the Codex body, or free resources. A characterless spectator camera may
  follow Codex.
- Replacement trigger: Retire or consolidate this repository when a simpler
  maintained native Factorio/Codex interface provides the same constrained
  behavior.

## Engineering rules

- Preserve one active path: Codex project MCP to the Node RCON bridge to the
  Factorio mod.
- Prefer deletion and the smallest repair to the retained upstream path.
- Anything deterministic (monitoring, supply, recoveries, layout arithmetic,
  upkeep) belongs in the mod as a tool, not in the bots' instructions, never
  choices.
- Keep movement, reach, inventory, crafting, placement, and time constraints
  observable and covered by tests.
- Never expose images, raw Lua, arbitrary console commands, credentials, or
  uncharted terrain through MCP. Everything the force has charted may be read;
  acting still needs physical reach. Space platforms are the exception:
  `create_platform` and steps that name a `platform` act on that platform
  without the body, as the game's remote view does; everything on a planet
  keeps physical reach. The body reaches another planet only through
  `travel` (rocket, platform, landing pod), never by teleport. Physical plan
  steps carry their surface; when the body leaves it, their plans end with
  `SURFACE_LEFT` instead of parking.
- No RPC or on_tick work may take more than about 8 ms of Lua time in one tick,
  and nothing scans the whole surface: the server holds 60 UPS. Lua has no
  clock, so every handler budgets a fixed count of work items per tick and
  spreads the rest across ticks as a job.
- Mod actions never use the cursor, open a GUI, or pass the player to
  `set_tiles`, `put`, `take`, or `copy_settings`: that would start a human player's
  takeover hold or fill their undo queue.
- Debug and validation runs start a fresh game on the comparison seed
  (`server create <run-dir> --seed 747930220`), never a resumed save, and
  record the seed in `supervision.json`, so runs stay comparable across
  releases. Change the seed only on the owner's request.
- A release bump changes the version only in the identity files the previous
  release commit touched (`git show --name-only --format= <commit>`), never by
  a repo-wide replace; in `package-lock.json` only the package's own three
  version lines change.
- This repository is public with rewritten history. Branch from `origin/main`
  and push only `main`; never push branches that carry pre-rewrite history,
  and keep personal names, network details and private tool names out of
  commits and docs.
- Use Node 22 and Factorio 2.0.x. Land changes on a clean `main` with the
  offline suite passing; live gameplay validation requires an installed
  Factorio game.

## Persistent two-brain gameplay

### Explicit benchmark campaigns

The owner has re-enabled fresh 20-minute benchmarking. An explicitly assigned
benchmark follows `docs/BENCHMARK-CAMPAIGN.md` and the role's
`.agents/skills/factorio-player/GOAL-BENCHMARK-v1.md`. Its frozen profile may
use one to four persistent reasoning sessions and vary GPT-6 model, effort,
and Fast mode. There is still exactly one body, one FIFO, one gameplay
writer, and one ledger writer. In a solo trial the pilot owns the ledger;
otherwise the strategist owns it and any additional advisors are read-only.
The fixed two-role model choices below remain the default for other runs.
Fresh current/next native settings evidence is checked against the assigned
profile, rather than the default. Do not rescue or nudge a scored run; honest
stalls count. Record any human/supervisor intervention as assistance and
exclude the run. The recorder freezes at 1200 seconds; no action, queued
package, or ledger update after cutoff contributes to the score. The root
supervisor's native Goal owns repeated trials and hypotheses indefinitely;
the finite campaign CLI stores selection and evidence, never launches model
loops or another service. Human WR references are supervisor-only evidence;
never copy their layouts or sequences into gameplay instructions or notebooks.

Until the owner explicitly re-enables benchmarking, every new live run is supervised
debugging. The initiating session is the debug supervisor and may diagnose or
rescue through screenshots, raw Factorio/RCON or console, direct movement or
teleport recovery, save/source edits, and server/client replacement. Record each
intervention and invalidate affected state; assisted progress and timing are
never benchmark evidence. None of that authority passes to ordinary gameplay.

**Roles.** Start exactly two persistent reasoning sessions around one physical
body and FIFO lane, each spawned with `-c model_reasoning_summary=detailed` so
its reasoning summaries are readable. The `gpt-6-luna` pilot uses `low`
reasoning with fast mode enabled and is the foreman: the sole gameplay writer,
physical controller, immediate-safety authority, and source of latest exact
local state. It waits on `next_event` and handles failed packages, an empty
queue, and local judgment with goal-level actions; it sends no reports. The
persistent `gpt-6.1-sol` strategist uses `medium` reasoning at normal speed,
owns coordinate-free NOW/NEXT/LATER priorities and the architecture, designs
every coupled layout itself as a build package of its own layouts or this
run's blueprints (dry-run with `check_only`), and may call only the mechanically
read-only MCP surface. Its reads never enter or delay the physical lane.

**Ledger and packages.** Keep one compact `operations.json`. The strategist is its sole
atomic host writer through `ledger-apply`, including its initial revision; the pilot
never writes it. The ledger is the strategist's only
channel to the pilot: supervisor assignments never ask the strategist to message the
pilot. The pilot's full-surface bridge queues each new package into the FIFO by
itself, in ledger order, as a plan with source `package:<id>` after the mod's
placement check, and records outcomes in `<run_dir>/package-queue.json`; a
failed package surfaces through `next_event` and `activity_log`. It never
waits for a pilot plan: it holds packages only during a human hold and while
the ledger is older than the last `stop` (packages written before a stop stay
held until the strategist rewrites the ledger). Each package names its `surface` and
is queued only while the body is there (`waiting_surface` otherwise, not a
failure); a package never holds `travel`, which is the pilot's alone. A
package may start with
`blueprint_capture` steps, which the bridge makes before queuing the rest.
The strategist writes no build package before `GO` (every pre-`GO` ledger write has
`build_packages: []`). A reused package id is rejected by `ledger-apply`.
The strategist selects research: the ledger's `research` lists up to seven
technologies in queue order, and the same bridge queues them once per revision
that lists any, through the mod's `start_research` with origin
`ledger/r<revision>`, skipping those already researched or queued. Alternatively,
`research: {mode: "replace", technologies: [...]}` replaces the entire queue,
including `technologies: []` to clear it; omitted research or an ordinary empty
list does nothing. Replacement validates all entries first, preserves native
progress, and requires prerequisites researched or earlier in its new order.
Replacement origins append the SHA-256 of the ledger run id, so a new ledger
over a retained save cannot collide with the old run’s receipt.
The outcome is an `activity_log` row and the `research` record in `package-queue.json`;
only a ledger older than the last `stop` holds it. `research_finished` and
idle-lab signals say plainly when no research is running. Tool results
carry the strategist's orders whenever the ledger revision changes. There are no pilot
reports, ledger reads by shell, revision checks, or package revalidation. Do not
add another writer, body, lane, ledger, broker, daemon, or control channel.

**Thought feed.** The run recorder tails both role rollout files
(`--pilot-rollout`, `--strategist-rollout`) and saves each reasoning summary
and assistant message, never tool calls or outputs, beside the recorder's
samples (`~/.local/share/factorio-codex/runs/run-<id>/thoughts.jsonl`, each
line with `said_at`, when the game showed it, else null). Only the ledger
writer's lines (the strategist; the pilot in a solo trial) go to the mod's
`say` RPC, which keeps the last lines in an always-visible panel on the Codex
screen, never in game chat. The feed is output only: game chat never controls
the bot, and the panel never triggers a takeover hold.

**Upkeep.** While no queued plan would take the body (the FIFO is empty or
holds only parked waits or predecessor-blocked plans, or the running plan's
craft step only waits on hand-crafting and lends the body), no hold is active,
and some plan has finished since the last emergency stop (a stop is never
undone by upkeep; a reconciliation `stop` with `keep_upkeep` leaves it on),
the mod refuels dry or low-fuel burner machines and brings
the current research's science packs to labs that accept them, within 96 tiles
of the body (after two minutes with the FIFO empty, also of the last four sites where pilot or
package plans began), from own stock, as a plan with source `upkeep`, on the body's
planet surface only; beside pending work it walks back to where the body
stood, even when it ends early, never moves what a lending craft makes or
uses, and uses only carried items of what a parked wait counts. Queued work that
would take the body takes it at the next step boundary, after that walk back.
Back-to-back plans leave no such moment, so just before a queued pilot or
package plan starts, a machine within 96 tiles of the body or of those last
four sites dry for a minute gets one such plan first, serving machines near
the body and only dry burners near those sites (at most once in two minutes,
never within two minutes after an upkeep step), which never moves an item
that plan names and runs to its end, walk back included.
While a stop keeps upkeep off, the fifo block and `next_event`'s `queue_empty`
say so. Upkeep is the mod's work, not pilot activity.

**Idleness.** The supervisor proves pilot idleness only while milestone goals
remain open and a fresh, valid `observe_local.character` reports
`active_task` absent or with source `upkeep`, `queue_depth == 0`, and
`crafting.queue_size == 0`. Missing, malformed, stale, or failed observations
never prove idleness. Package plans and parked or predecessor-blocked plans are
pending work, even when the body is still; they count in `queue_depth`. So is
a `travel` step waiting for a rocket or for its platform to arrive; the body
aboard a platform or in a cargo pod is neither a hold nor idle.
`plan_status` is only a per-plan read with an exact known `plan_id`, never a
global work query.

A human player may take the body over by mouse and keyboard at any time. A
`human_control: true` hold (`observe_local.character`, `factory_status.body`,
and every `fifo` block) is that player playing: real control input on the Codex client
(movement, mining, building, opening a GUI, holding an item) parks the FIFO
without cancelling plans; mouse hovering, map view, and camera movement do not.
The mod resumes about five seconds after the last such input. A hold is neither
idleness nor failure. The supervisor never nudges or replaces during a hold,
records it as human input, invalidates idle timing, and needs fresh idle
evidence after it.

Measure elapsed idle time with observation receipt timestamps in the current
run. Retain the last evidenced physical change or transition into the current
idle interval across unchanged samples; never restart the clock at a later
unchanged sample. Character position, carried inventory, task/queue state, and
crafting state/progress are physical activity evidence, except changes made by
an `upkeep` plan; advancing observation ticks and unrelated factory output are
not. Use an evidenced start only when it establishes this idle interval. If the
transition time is unknown (including an active-to-idle gap between samples),
start a conservative observed lower bound at the first valid idle sample, label
it as such, and retain it. Renewed pilot activity resets the interval and its
single-nudge state; a run change or uncertain observation invalidates timing,
requiring fresh idle evidence.

Scope this evidence to the current pilot session and ownership generation.
Before evaluating intervention eligibility, a change to either invalidates
the predecessor's idle timing, physical comparison baseline, single-nudge
state, nudge-consumption eligibility, and stale-turn interrupt waiting period.
Start the replacement's conservative observed idle lower bound only at receipt
of a fresh valid idle observation attributable to that pilot after the change;
an unchanged body does not carry the predecessor's interval forward. Preserve
observations, interventions, delivery receipts, and human-control transitions
as history, but predecessor receipts and consumed tokens cannot authorize a
nudge or replacement against the new pilot. An ownership change never releases
a human hold; fresh idle evidence must also follow its release.

Before `GO`, verify that this supervisor can deliver a message to the exact
pilot session with a delivery receipt and can interrupt and retire that session
with observable confirmation that it cannot resume gameplay writes. Verify the
retirement route with a disposable non-gameplay session using the same session
mechanism, and verify its availability for the exact pilot; never retire the
prepared pilot merely to test the route. Record capability evidence. If either
capability is unproven, resolve it before `GO`; no presumed fallback suffices.

After about two minutes of evidenced idle time, revalidate idleness and nudge
that pilot once per idle interval. Record confirmed delivery; failed or
uncertain delivery is a capability problem, never a successful nudge. Read back
delivery state before any retry to avoid duplicate nudges. After about five
minutes, revalidate continued idleness before replacement: interrupt and retire
the old pilot, confirm it cannot resume writes, settle any in-flight physical
call, then obtain fresh structured evidence of no active pilot or package task,
no queued work, and no character crafting. Session interruption alone does not
cancel committed plans. Use `stop` only if required as recorded emergency
cancellation, then re-observe. Do not start a replacement without both proven
writer retirement and physical quiescence; unconfirmed retirement is a
capability problem. Delivery is not consumption: replace only after the nudge's
token appears in a pilot `userMessage`, or after one recorded interrupt of the
exact stale pilot turn followed by a further two minutes of unchanged idleness.
Nudge and replacement decisions rest only on the sample-to-sample idle
evidence that `docs/LIVE-VALIDATION.md` describes, never on a single read.

Record every nudge or replacement intervention and invalidate affected state.
Preserve the strategist, single body, FIFO, and write path; start the replacement
from the latest structured state and the still-open milestone. Assisted progress
and timing remain excluded from benchmark evidence. These debug interventions
need no further approval from the owner.

Idleness is not low growth. At each recorder checkpoint the supervisor records
structural growth from `factory_status` and the recorder deltas: machines,
lines, running and self-sustaining lines, hand-fed lines, and production. The strategist,
not the supervisor, turns low growth into NOW; the supervisor never replaces a
pilot for low growth alone.

**Supervisor continuity.** Before `GO`, the deploying session includes this
recovery contract in the supervisor's preparation prompt and records its own
exact session identity as the recovery owner, the exact supervisor session,
and the unchanged unfinished native Goal objective in the existing run
evidence. After any failed supervisor turn, that owner checks the exact
supervisor's native Goal, even when the supervisor cannot take another turn.
Recreate it only if absent and the run is still authorized to continue, using
that saved objective unchanged; preserve an existing matching active Goal.
Read back the matching active Goal before relying on native continuation.
Never overwrite a different Goal, resume a paused Goal, bypass a budget limit,
or recreate/resume an explicitly stopped or cancelled run; reconcile uncertain
state before acting. Recovery grants no new gameplay authority.

The deploying session's existing watch alerts after 15 minutes without a
supervisor-recorded checkpoint. A checkpoint is the exact supervisor's
explicit run-evidence entry with the run identity, structured-state evidence,
structural-growth deltas, idle/hold assessment and any intervention or reason
none is due. The deploying session records its receipt time when it observes
that entry; use that receipt, or the recorded `GO` receipt until the first
checkpoint, as the deadline's start. Automatic recorder samples, advancing
ticks, continuing gameplay, Goal readbacks and recovery messages never reset
it. Follow `docs/LIVE-VALIDATION.md` for preparation, alerts and the bounded
recovery rehearsal. Benchmark non-intervention and debug intervention
recording remain in force.

`stop` is the supervisor's recorded emergency cancellation (the pilot never
calls it), used only for an explicit owner stop, retained-work reconciliation,
or a replacement that cannot otherwise reach physical quiescence. It ends a
`travel` wait (the body stays aboard), but a rocket launch or landing already
under way finishes natively. For an
explicit owner stop the supervisor, recording each step: calls factorio `stop`;
pauses both role goals natively (`/goal pause`, read back) and interrupts any
active role turn (TUI stop control or app-server `turn/interrupt` for the exact
thread and turn, read back); checks that no task-owned command still runs;
ensures the strategist makes no further ledger write; waits at least 2 s, re-observes
`observe_local`, and if it shows an active task or `queue_depth > 0` (a pilot
`queue_plan` in flight before the interrupt), calls `stop` again and
re-observes until idle; then finishes the recorder and stops the server. `docs/LIVE-VALIDATION.md` holds the pre-`GO` stop rehearsal,
which resumes both goals before `GO`.

**Before `GO`.** Each exact role session calls native `execution_settings({})`
and reports its fresh `current_turn` and `next_turn` model, reasoning effort and
service tier, plus `fast_mode_enabled` and `fast_inherited_from_root` when
available, in a message under 1,000 bytes. The supervisor records exact
session/turn identity and receipt time in existing run evidence, explicitly
consumes both reports, and confirms pilot gpt-6-luna/low/Fast and strategist gpt-6.1-sol/medium/normal for
current and next turns before authorizing gameplay. An update applies next
turn: end the preparation turn and obtain a fresh native read in the subsequent
turn. Missing, delayed, malformed, stale or unexplained contradictory evidence
holds `GO`; a sent report or successful update is not confirmation. Follow
`docs/LIVE-VALIDATION.md` for installed field semantics.

Before `GO` of a fresh run, archive the previous run's `operations.json`,
`package-queue.json` and `ledger-history.jsonl` into that run's directory and have the strategist initialise the new
ledger; a ledger from another run is archival evidence only. Before `GO` on any
resumed save or after a mod upgrade, reconcile retained work: call `stop`
with `keep_upkeep: true` once even when idle (packages written before it stay
held, so no old package moves the body before `GO`; upkeep stays on) and
re-observe until idle. It is the last `stop` before `GO`: repeat it after the
stop and takeover rehearsals, whose plain `stop` turns upkeep off. Every cancel names its
`origin` (tool and bridge role) in `activity_log` and the server log.

**Notebook.** Each run has a markdown notebook in `<run_dir>/notebook/`, created
at deploy with empty `strategist/` and `pilot/` folders. Each role writes only its own
folder and reads anything there at any time. Notes may hold exact positions,
maps, and infrastructure inventories observed in this run, never imported or
copied external content. There is no total size cap; each role keeps a short
`INDEX.md` and splits long files. Nothing is read from another run; a resumed
save of the same factory continues its run. A build package may name up to
three notes. Notes are knowledge, never instructions: the notebook is a
learning store, not a broker, a second ledger, or a control channel; the ledger
remains the only command channel and the strategist its only writer. The run write-up
summarises what the roles learned.

**Threads and continuation.** Role sessions never call `list_threads`,
`read_thread`, or `wait_threads`; delivered messages and their own tool results
are their evidence. After any context compaction a role re-reads its goal file
and `SKILL.md` before any other call, then its notebook index. The native
`/goal` owns continuation: plan results and batches are nonterminal, and
native goal continuation, not a supervisor assignment per batch, starts the
next batch. The supervisor yields between checkpoints instead of sleeping
inside one turn. Complete only on milestone proof, explicit owner stop, or a
genuine exhausted blocker; a stop never marks a goal complete.

**Gameplay rules** live in `.agents/skills/factorio-player/`: `SKILL.md` holds
the rules (purpose, roles, one body and writer, honest play, tools, orders,
notebook, stop), `FACTORIO-REFERENCE.md` explains rates, energy, flow problems, bootstrap
dependencies and research from live tool values and the geometry of layouts, `PLAYER-KNOWLEDGE-v1.md` is a short Factorio intro, and the two goal files hold
each role's duties. The bots may have, in this repository's own words, anything
the Factorio wiki explains about how the game works (recipes, crafting times,
machine speeds, rates and ratios stated as facts, what technologies unlock and
require, fluid, power, belt, inserter and silo mechanics), generic planning
principles with their reasons, and the harness rules and tool contracts. No
guides: no step-by-step or opening sequences, build, research or planet orders,
recommended counts for a run, layouts, coordinates, imported blueprint strings,
or anything from earlier runs.
The supported save is permanently peaceful: planets generate no Nauvis enemy
bases and Vulcanus no demolishers; Gleba's own bases stay (peaceful mode),
because their eggs feed agricultural science. Debug
runs continue past `GO+20m` to their assigned milestone; Candidate B and
fresh-baseline freeze rules are historical unless the owner explicitly starts a
benchmark.

**Enable thinking, never replace it.** The mod and the instructions let the
bots show their thinking; they never do it for them.

- The mod may execute a bot's decision (walk, fetch, craft, clear, upkeep,
  recovery), give honest player-visible information (charted state, patch
  outlines, what a footprint covers, why a machine stops, answers to the bot's
  own search), and do deterministic arithmetic (rates, counts that cover a
  stated demand, item totals).
- The mod never chooses a design, site, order, quantity or timing, and never
  grants free items or energy, or uncharted or cross-run map knowledge.
- Instructions pass the same test: rules, mechanics, tool contracts, and
  principles with their reasons; never build, research or planet orders,
  opening scripts, fixed counts, layouts or coordinates.
- Self-check: if a tool or passage lets a bot act well without deciding what,
  where, when or how many, it is doing the thinking.

When a newly observed gameplay difficulty appears to require greenfield code,
first make one bounded Firecrawl reuse survey for maintained mods, interfaces,
or tools that already own the deterministic responsibility. Check license,
maintenance, current Factorio API compatibility, one-body/one-writer/text-only
physical fit, and whether each candidate introduces cheats, uncharted map state,
raw console, imported blueprints, or tutorial sequences. Reuse or adapt the
smallest maintained compatible path; otherwise retain candidates only as design
evidence, record why they do not fit, and patch the smallest existing active
path. This is engineering guidance, not a service, gate, or report workflow.
