---
name: wayfinder
description: Plan work too big for one session as a map of decision tickets in the vault (map = an RFC, tickets = plans/active files), then resolve one ticket per session until each pipeline's path is clear enough for /to-tickets.
---

For AskUserQuestion, use your question menu or ask one question at a time in chat.

Start only at the user’s request or as part of a workflow they chose.

**Input** — A destination to start a new map, a map (RFC) slug to resume one, or a ticket stem to resolve

# Wayfinder

Adapted from Matt Pocock's `wayfinder` (github.com/mattpocock/skills, MIT; see `LICENSE-mattpocock-skills`) to this vault's conventions. Use `/grilling` when the whole plan fits in one session. Use `/wayfinder` when you don't know the way ahead: the work spans many sessions, several **pipelines**, and decisions nobody has made yet.

- **Map:** one RFC, `rfcs/<slug>.md`. It holds the destination, the pipelines, every decision made so far, the ticket list and the frontier.
- **Ticket:** one plan file per open decision, `plans/active/<PIPE>-<NN>-<slug>.md`, with `parent: <slug> v<N>`. One ticket is one session.
- **Pipeline:** an independent track with its own key (for example `ENG`, `DISC`). Pipelines block each other only through explicit `blocked_by` edges, so their frontiers can run in parallel.

The project is the row in `$VAULT/07 Projects/registry.tsv` whose path is this repo, and its folder is `$VAULT/07 Projects/<name>/`. Read the *Plan revisions* and *Tickets, RFCs and hand-offs* sections of `$VAULT/04 Indexes/Working with Claude.md` first: the map is revised like any RFC, and tickets are recorded like any plan. If the repo has no registry row, stop and tell the user.

## Ticket kinds

| kind | Who resolves it | How |
|---|---|---|
| `grilling` | The user, with Claude interviewing | Run the `grilling` skill on the ticket's question. Use `domain-modeling` for vocabulary and `codebase-design` for module seams. Needs the user present. |
| `research` | Claude; can run AFK | One subagent per ticket, sourced notes into `research/<stem>.md` in the project folder. Output is findings and a recommended answer, never the decision itself. |
| `prototype` | Claude, reviewed by the user | Throwaway code in its own worktree, built to answer the question. Keep the decision-rich part (a state machine, a schema), not the code. |
| `task` | The user only | Something only a human can do (read a contract, talk to a merchant). Claude prepares it and records the outcome the user reports. |
| `epic` | Nobody directly | Groups child tickets (`children:` on the epic, `epic:` on each child). Open while any child is open; resolved when all are. Children carry the real work and blocking edges. |

Every ticket states a **Question**, **Done when** (the stop condition) and its **blocked_by** edges. Use `status: ready` when nothing blocks it, `blocked` otherwise, and `resolved` once answered.

## Start a map (argument is a destination)

1. Grill the user just enough to pin the **destination**: what "the way is clear" looks like, and the constraints and gates that bound it.
2. Split the work into pipelines. For each one, draft the open decisions as tickets with kinds and blocking edges. Prefer more small decisions over a few vague ones.
3. Show the pipelines and tickets as a table, then ask with AskUserQuestion whether the pipelines are right, any edge is false, or any ticket should split or merge. Iterate until approved.
4. Write `rfcs/<slug>.md` as `version: 1`, `status: draft`, with the sections in the template below. Record it in `rfcs/HISTORY.md` and `rfcs/archive/`. Write each ticket, record each as v1 in `plans/HISTORY.md`, and make `PLAN.md` the index, one line per active ticket.

## Resolve a ticket (argument is a map slug or ticket stem)

1. Orient: read the map, then the ticket. With only a map slug, list the frontier (tickets that are `ready` with every blocker `resolved`) and ask which one to take. Group the list by kind, so it is clear which tickets need the user and which can run AFK.
2. Resolve exactly one ticket, by its kind (see the table). Stop at **Done when**, not before and not beyond.
3. Write the answer into the ticket's `## Outcome`, set `status: resolved`, and archive it per *Plan revisions*. Remove it from `PLAN.md`.
4. Revise the map. Add the decision to **Decisions so far**, and new tickets the answer revealed to the ticket list. Drop tickets the answer made moot, saying why. Recompute the frontier. A change to the decisions or the route is a revision: bump `version`, archive, and write a semantic `rfcs/HISTORY.md` entry. Re-pin open tickets whose content still holds.
5. A load-bearing decision is proposed for `DECISIONS.md` as `D-NNN` with its Constraint. The user confirms.
6. When a pipeline has no open decision tickets, its way is clear. Say so and suggest `/to-tickets <slug>` to cut that pipeline's build slices, which `/implement` then builds.

## Running pipelines in parallel

- AFK-able frontier tickets (`research`, and `prototype` up to review) can be handed to background agents together, one per ticket, each in a fresh context and returning only its outcome. Never more than 3 at once.
- `grilling` and `task` tickets wait for the user. Never resolve them from inference.
- Two tickets that touch the same decision are not parallel. Add an edge.

## Map template

```markdown
---
title: RFC — <name> (wayfinder map)
created: <YYYY-MM-DD>
type: rfc
kind: wayfinder-map
version: 1
status: draft
visibility: private
---

# <name> — wayfinder map

## Destination
What "the way is clear" means; hard gates and constraints.

## Pipelines
| Key | Pipeline | Goal | Exit (way clear when…) |

## Decisions so far
Newest first: date, ticket, the decision, one-line why. Link to D-NNN when promoted.

## Tickets
| Stem | Kind | Question | Blocked by | Status |

## Frontier
Ready now, grouped: needs the user (grilling, task) / AFK (research, prototype).

## Child plans
Build slices cut by /to-tickets once a pipeline's way is clear.
```

## Ticket template

```markdown
---
title: <PIPE>-<NN> — <question in short>
created: <YYYY-MM-DD>
type: project-plan
kind: grilling | research | prototype | task | epic
pipeline: <PIPE>
parent: <map-slug> v<N>
blocked_by: [<stems>]
status: ready | blocked | resolved
visibility: private
---

# <PIPE>-<NN> — <title>

## Question
The single decision this ticket settles.

## Context
What the map already knows that bears on it; links, not copies.

## Done when
The stop condition.

## Outcome
(Filled on resolve: the answer, its why, and what it changes on the map.)
```

Finally, run `$VAULT/scripts/vault-project check` and fix what it flags for this project.
