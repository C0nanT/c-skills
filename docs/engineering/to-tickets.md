## What it does

`to-tickets` takes a plan, a spec, or the conversation you are in, and breaks it into a set of **tickets** on your issue tracker. Each ticket declares its **blocking edges**: the other tickets that have to finish before it can start.

Every ticket is a **tracer bullet**: a narrow but complete path through every layer of the change (schema, API, UI, tests) that you can demo on its own as soon as it lands. This is what makes the skill different from the obvious way to split work, which is to cut one layer at a time and integrate at the end. It also sizes each ticket to fit in a single fresh context window, because a session that has never seen your spec will pick the ticket up.

## When to reach for it

You invoke this by typing `/to-tickets`. The agent won't reach for it on its own.

| Where you are | What to run |
| --- | --- |
| You have a spec issue and the build spans several sessions | `/to-tickets`, or `/to-tickets #<spec_issue>` |
| The plan is only in the conversation, never written up | `/to-tickets` reads the thread directly, no spec needed |
| The whole change fits in one context window | [implement](./implement.md), skip the tickets |
| Nothing is decided yet | [grill-with-docs](./grill-with-docs.md), then [to-spec](./to-spec.md) |
| A [wayfinder](./wayfinder.md) map has cleared | [to-spec](./to-spec.md) first, to collapse the map, then `/to-tickets` |

## Prerequisites
`to-tickets` publishes into your issue tracker, so [setup-skills](./setup-skills.md) must have configured the tracker and its triage label vocabulary for this repo first. On a real tracker it applies the ready-for-agent label as it publishes. On the local markdown tracker that is a plain `Status: ready-for-agent` line (no bold) near the top of each ticket, next to a `**Spec:**` line giving the spec's path relative to the ticket file (`../SPEC.md` in the default layout), which is how [review-axes](./review-axes.md) finds the spec without guessing.

Each ticket also carries the **seams** it tests, copied from the spec's Testing Decisions: a `**Seams:**` line locally, a `Seams` section on a real tracker. A ticket that tests no seam (a pure config change, say) says "None" rather than leaving the field out. [tdd](./tdd.md) reads these as already agreed, so you are not asked to confirm them again per ticket.

## Tracer bullets, not layers

A **horizontal** slice ships one layer of the change. Nothing works until every layer has landed, and each ticket's acceptance criteria have to reach into work that another ticket owns. A **vertical** slice (the tracer bullet) ships one thin path through all the layers at once, so it is verifiable alone and owns everything it grades.

This is the rule people break most often. One team ran a 26-ticket stack sliced by layer (corpus, producer, aggregator, selector) and got roughly twenty agent runs per closed ticket, about three quarters of them rework. Their own post-mortem traced every failure class back to the horizontal slicing rather than to the implementations.

- **Local files** → one file per ticket under `.scratch/<feature>/tickets/`, numbered blockers-first, the edges written as text. You work them top-to-bottom, by hand, staying in the loop.
- **A real tracker (GitHub, Linear)** → one issue per ticket, the edges as native blocking links (or sub-issues). Any ticket whose blockers are all done is on the **frontier** and can be grabbed, so several agents can run at once.

Two things happen before anything is published. `to-tickets` looks for prefactoring: "make the change easy, then make the easy change", and orders that work first. It then shows you the breakdown as a numbered list, granularity, blocking edges, what to merge or split, and publishes right away, no confirmation pause, unless you explicitly ask it to hold for review first. It publishes blockers first so each ticket's "Blocked by" can reference a real ticket.

## When the spec spans several projects

If the spec opens with the multi-project notice written by [to-spec](./to-spec.md), `to-tickets` reads the sibling specs it lists and publishes the tickets of every project it can reach in one run. Each project numbers its own tickets from `01` and uses its own tracker, so the tracker is chosen once per project.

A dependency across projects is written as text in "Blocked by", as `project: NN-slug` (for example `back: 02-endpoint-pix`), in both the local ticket and the issue. It stays text even on a tracker with native blocking links, because those cannot cross trackers.

The slice stays vertical inside each project. The side that consumes the contract is built and tested against the spec's **Contract** section, not against the other project's code, so it does not wait for the other side. When the feature needs a check across the projects, the last ticket is an integration ticket in one of them, blocked by both sides, or a gate ticket if only a person can run the end-to-end test. A project the session cannot read gets no tickets and is listed at the end as pending. With one project, none of this applies.

## Blocking edges

The edges are the point of the artifact. They work in two ways, depending on the tracker:

| Tracker | Where the edges live | How you work them |
| --- | --- | --- |
| Local markdown | Text in one file per ticket under `.scratch/<feature>/tickets/<NN>-<slug>.md`, numbered blockers-first | Top to bottom, by hand |
| A real tracker (GitHub, Linear) | Native blocking links, or sub-issues where the tracker has them | Any ticket whose blockers are done is on the **frontier** and can be grabbed |

The edges live in the ticket either way. The tracker only decides whether anything can act on them in parallel. `to-tickets` produces the artifact; running it (one session at a time, or a fleet) is your job, not the skill's.

## The wide-refactor exception

One shape breaks the tracer-bullet rule. A **wide refactor** is a single mechanical change (rename a column, retype a shared symbol) whose **blast radius** covers the whole codebase. One edit breaks thousands of call sites, so no vertical slice can land green.

`to-tickets` sequences that as **expand–contract** instead:

- **Expand**: add the new form beside the old, so nothing breaks.
- **Migrate**: move call sites over in batches sized by blast radius (per package, per directory), one ticket per batch, each blocked by the expand. CI stays green because the old form still exists.
- **Contract**: delete the old form once no caller remains, in a ticket blocked by every migrate batch.

Where even the batches can't stay green alone, they share an integration branch and all block a final integrate-and-verify ticket. CI only has to be green at that ticket.

## Gate tickets for human actions

Some steps in a spec only a person can do: a `terraform apply`, a deploy, a production migration, a manual test on a phone. `to-tickets` gives each one its own **gate ticket** rather than burying it inside a code ticket. The gate ticket blocks every ticket that depends on the action, so the graph shows where a run needs you.

A gate ticket carries one extra line, `> **Gate:** human: <what the person does>`, directly below the `Difficulty` line, which stays. Both the local template and the issue template show it as optional: it appears only on gate tickets.

## Difficulty and the model hint

Every ticket opens with one line, above everything else in the body: a **difficulty tier** and a **suggested model**.

| Tier | What lands here | Suggested model |
| --- | --- | --- |
| **Heavy** | Infra, deploys, migrations, architecture, security boundaries, wide refactors | Opus (Claude Code) / Opus or the strongest reasoning model you have (Cursor) |
| **Standard** | Ordinary programming logic: a feature slice, an endpoint, a bug fix. The default | Sonnet (Claude Code) / Sonnet (Cursor) |
| **Light** | Mechanical, low-judgement work: config bumps, copy changes, small renames | Haiku (Claude Code) / claude-4.5-haiku-thinking (Cursor) |

The tier is rated on **judgement**, not diff size: a one-line change to a deploy pipeline is Heavy; a 400-line component following an existing pattern is Standard. Ties round up.

It is a hint, not a requirement. Nothing enforces it, and the tools name different models anyway, so the line names one per tool and expects you to substitute. Its real job is to be readable before you open a session: you can see from the board which tickets deserve your expensive model and which ones a cheap one will close.

If a run comes back mostly Heavy, read that as a slicing signal rather than a model signal: the slices are probably too wide.

## Common questions

**It produced twelve tickets for a three-line change.**
Over-decomposition is the most reported problem with this skill, and many users see it. The model defaults to atomic units and loses the grouping that would make them meaningful. The quiz step is where you fix this. Ask it to merge tickets, and it will. There is also a lower limit. If the whole change fits in one context window, you don't need this skill at all. Go straight to [implement](./implement.md).

**The tickets came out one per layer: all the schema in one, all the API in another.**
This is the failure the vertical-slice rule is written against, and the skill still produces it sometimes. Catch it at the quiz step by asking one question per ticket: what can I demo when this is done? A ticket with no answer is a horizontal slice. Some people add a "demo path" line to each ticket for this reason, and report that it pushes the model toward vertical slices.

**On GitHub the tickets weren't created as sub-issues of the spec issue.**
This was reported across a dozen runs and several models, [most fully in issue #554](https://github.com/mattpocock/skills/issues/554). Fixed: `to-tickets` now makes each ticket a sub-issue of its source issue, and the GitHub tracker template gives the command (`gh issue create --parent <n>`, `gh` 2.94+). Re-run [setup-skills](./setup-skills.md) to refresh an older `docs/agents/issue-tracker.md`.

**"Blocked by" was written into the issue body instead of a real blocking link.**
This is the same kind of problem, [reported in issue #513](https://github.com/mattpocock/skills/issues/513), where the agent even stated that GitHub has no native blocking relationship at all. It does: `gh issue create --blocked-by 12,15`. Because the skill publishes blockers first, their numbers are always available at creation time. The body text is meant to be the fallback for trackers with no native edge, not the default. The ticket template now omits `## Blocked by` when the edges are native.

**Where do the local tickets go? The v1.1 notes said a root-level `tickets.md`.**
They did, and that was a bug: a single shared file also raced when parallel agents wrote to it. Local mode now writes one file per ticket under `.scratch/<feature-slug>/tickets/<NN>-<slug>.md`, in dependency order, matching the layout the local tracker template already described. The `NN` prefix is a real ticket ID, so `/implement 03` works instead of retyping a long title.

**It kept truncating when it tried to read my spec.**
A very large spec can outgrow what a tracker issue serves back cleanly. There is no local copy to fall back on, so the agent spends tool calls fetching chunks again and never reaches the end. Don't clear or compact between `/to-spec` and `/to-tickets`. Run them in the same context window and the agent never has to fetch the spec back.

**The acceptance criteria graded nothing: some passed before any work was done.**
The template asks for criteria and says nothing about whether they can fail, so this happens. Three shapes recur: a criterion already true at the base commit, a criterion that only work in another ticket can satisfy, and one that restates the request rather than deriving from the artifact. Vertical slicing prevents most of it, because a slice that delivers new behaviour fails at the base commit by construction. The check is still worth doing by hand. For each criterion, name the observation that would show it false, and confirm it fails at the commit the implementer starts from.

**The tickets are published. How do I actually run them?**
The skill stops at the artifact, and there is no auto-dispatch mode. Dispatch is manual: look at the board, count the tickets with no open blockers, and open that many agent sessions. Give each ticket a fresh context, and clear between them. [implement](./implement.md) does not reliably close or check off the ticket when it finishes, on GitHub or in local markdown, so you update the ticket's state yourself.

## It's working if

- Every ticket has an answer to "what can I demo when this is done?", and the answer is behaviour, not a layer.
- The list comes back to you numbered, with a "Blocked by" line on each, before anything is published.
- The ticket at the top has no blockers and can be started immediately.
- Each ticket lists the seams it exercises, or says "None" explicitly.
- On a multi-project spec, every reachable project got its own tickets numbered from `01`, cross-project blockers read `project: NN-slug`, and unreachable projects are listed as pending.
- A step only a person can do is its own ticket, with a `Gate` line under `Difficulty`, and it blocks the tickets that depend on it.
- Each ticket opens with a difficulty tier and a model suggestion, and most of them read Standard.
- Nothing in a ticket body is a file path or a line number, except a snippet a prototype produced.
- Each ticket reads like something a fresh session could finish without you in the room.
- Prefactoring, where it found any, is at the front of the order rather than mixed into feature tickets.

## Where it fits

`to-tickets` is a step in the main build chain:

```txt
grill-with-docs → to-spec → to-tickets → implement → review-axes → retro
```

It sits between [to-spec](./to-spec.md), which hands it a settled spec with user stories to slice against, and [implement](./implement.md), which builds each ticket, driving [tdd](./tdd.md) internally to write the tests test-first, before its [review-axes](./review-axes.md) pass. Work the frontier one ticket per fresh context, clearing between them. When you're unsure which skill or flow fits, [ask-skills](./ask-skills.md) routes you.
