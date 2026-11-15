---

name: to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: synthesis of what you've already discussed, asking only about the gaps you genuinely can't fill."
---

This skill takes the current conversation context and codebase understanding and produces a spec. Default to synthesizing what you already know: by the time this skill runs, the deciding is usually done, so do not reopen it as an interview.

**You may ask questions when you genuinely need to.** The bar is a gap you cannot close from the conversation, the codebase, `GLOSSARY.md`, or the ADRs, and that would otherwise force you to invent a decision the user never made. When you hit that bar:

- Ask in one batch, before writing the spec, not question by question.
- Keep it to the few that actually change what the spec says.
- Carry your best guess with each one, so the user can answer by confirming.
- The seams (step 3) are one of those questions: put your proposed seams in the batch as the best guess. If nothing else clears the bar, ask one short question about the seams only.
- When the feature spans more than one project, the proposed split goes in the same batch (see "More than one project").
- Then write the spec. Never stall waiting on answers you could have assumed and flagged.

If nothing clears that bar, write the spec without asking anything, except the seams (and the project split, when there is more than one project): those are always confirmed, in the batch or as the one short question.

## Process

1. **Resolve where to publish.** This one never needs a question: the chain below always lands somewhere, so pick a destination silently and carry it into step 4 rather than presenting a picker. With more than one project, run this chain once for each project (see "More than one project").

   1. If the user explicitly asked this run to publish to GitHub, GitLab, local markdown, or another tracker: use that.
   2. Else if `docs/agents/issue-tracker.md` exists (written by `/setup-skills`) and names a tracker: use that.
   3. Else: **Local markdown** (`.scratch/<feature-slug>/SPEC.md`). Do not probe `git remote`. Do not present a destination picker.

   For GitHub or GitLab, follow the conventions and triage-label mappings in `docs/agents/issue-tracker.md` when present; otherwise use `<destination-conventions>` below. Run `/setup-skills` to configure those conventions and a triage-label vocabulary.

2. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

3. Sketch out the seams at which you're going to test the feature. Existing seams should be preferred to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better - the ideal number is one.

   Do not confirm them separately: they go to the user in the single batch described above, and the agreed seams are written into the spec's Testing Decisions.

4. Write the spec using the template below, then publish it to the destination resolved in step 1. Apply the `ready-for-agent` triage label: no need for additional triage. (For **Local markdown**, "applying a label" means writing a `Status: ready-for-agent` line near the top of the file instead.)

## More than one project

A **project** is a git repository. A monorepo is one project, and a folder that is not a git repository is never a project (nothing there is versioned, and `/implement-spec` cannot branch).

Candidates come from three places:

- The root of the repository the session is in.
- When the session is in a folder that is not a git repository (a parent folder holding several projects), its subfolders that are git repositories (one level down only).
- The folders in `additionalDirectories` that are git repositories.

A project's name is the name of its repository folder. To find a sibling project's folder from its name, look for that name among the same three sources.

Only a candidate the feature touches gets a spec. Detect this from the conversation and what you explored; do not ask which candidates exist.

With one project, ignore the rest of this section: nothing changes.

With more than one, put the proposed split (which projects, and what goes in each) in the single batch, next to the seams, as a best guess to confirm. Then write one spec per project:

- The same slug in every project (`.scratch/<feature-slug>/SPEC.md`, or the tracker's equivalent).
- Only that project's part, with the usual sections.
- The **Contract** section, word for word identical in every spec of the feature.
- The multi-project notice at the top.
- The destination chain from step 1 runs once for each project, so each one uses its own tracker.

<destination-conventions>

- **GitHub**: `gh issue create --title "..." --body "..."` (heredoc for the multi-line body). Triage labels via `--label`.
- **GitLab**: `glab issue create --title "..." --description "..."` (heredoc for the multi-line description). Triage labels via `--label`.
- **Local markdown**: write `.scratch/<feature-slug>/SPEC.md`, creating the directory if needed. Record triage state as a `Status:` line near the top of the file instead of a label.

</destination-conventions>

<spec-template>

> **Multi-project feature.** (Only when there is more than one project; omit otherwise. Goes at the top, below the `Status:` line for local markdown.)
>
> This feature spans more than one project. Any change to this spec must be repeated in the sibling specs:
>
> - `<project>: <where the spec is>`
>
> (One bullet per sibling, project name and where its spec is: the relative path `.scratch/<feature-slug>/SPEC.md` on local markdown, or the issue reference, such as `owner/repo#12`, on a tracker. Never an absolute path.)

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Contract

(Only when there is more than one project; omit otherwise.) The other side of this feature: routes, payloads, events, what each project provides and what it consumes. Complete, and word for word the same in every spec of the feature.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- The agreed seams, one per bullet, so `/to-tickets` and `/tdd` can pick them up
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
