---
name: to-issues-gh
description: Break a plan, spec, or PRD into independently-grabbable GitHub issues using tracer-bullet vertical slices, scoped under an auto-created GitHub milestone. Use when working in a repo with the GitHub backend (ralph) and the user wants to convert a plan into issues ready for AFK draining.
---

# To Issues (GitHub + milestone)

Fork of `/to-issues` that publishes issues into a GitHub milestone, so ralph's GitHub backend can drain them with zero extra setup.

Use this skill instead of `/to-issues` when the project uses GitHub Issues + a milestone-scoped queue (see ADR-0002 in ralph-style repos).

## Process

### 1. Gather context

Work from whatever is already in the conversation. If the user passes an issue reference (number, URL, or path), fetch its full body + comments via `gh issue view <n> --json number,title,body,state,labels,milestone,comments`.

### 2. Explore the codebase (optional)

If unfamiliar, explore. Use the project's domain glossary (CONTEXT.md) and respect ADRs in the area you're touching.

### 3. Draft vertical slices

Tracer-bullet slices, end-to-end through every layer. Prefer many thin AFK slices over few thick HITL ones.

<vertical-slice-rules>
- Each slice delivers a narrow but COMPLETE path through every layer (schema, API, UI, tests)
- A completed slice is demoable or verifiable on its own
- Prefer many thin slices over few thick ones
</vertical-slice-rules>

### 4. Quiz the user

Present the breakdown as a numbered list. For each slice show: **Title**, **Type** (HITL/AFK), **Blocked by**, **User stories covered** (if applicable).

Ask:
- Granularity right? (too coarse / too fine)
- Dependencies correct?
- Merge or split any?
- HITL/AFK marking correct?

Iterate until approved.

### 5. Decide the milestone

Propose a milestone name (slug derived from PRD title / conversation topic, e.g. `gh-backend-polish`, `auth-rewrite`). Ask the user to confirm or override.

Check if it already exists:

```bash
gh api repos/{owner}/{repo}/milestones --jq '.[] | select(.title=="<name>") | .number'
```

If absent, create it:

```bash
gh api repos/{owner}/{repo}/milestones -f title="<name>" -f description="<one-line summary>"
```

If the user already has an obvious open milestone for this work, offer to reuse it instead of creating a new one.

### 6. Publish issues

For each approved slice, publish in dependency order (blockers first, so you can reference real issue numbers in "Blocked by"):

```bash
gh issue create \
  --title "<title>" \
  --milestone "<milestone-name>" \
  --label ready-for-agent \
  --body "<rendered template>"
```

Use the issue body template below. Apply the project's "ready for AFK" triage label (`ready-for-agent` by default) unless instructed otherwise.

<issue-template>
## Parent

A reference to the parent issue on the issue tracker (if the source was an existing issue, otherwise omit this section).

## What to build

A concise description of this vertical slice. Describe the end-to-end behavior, not layer-by-layer implementation.

Avoid specific file paths or code snippets — they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it here and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Blocked by

- A reference to the blocking ticket (if any)

Or "None - can start immediately" if no blockers.

</issue-template>

Do NOT close or modify any parent issue.

### 7. Hand off to ralph

After publishing, tell the user the milestone is ready to drain:

```
ralph once <milestone>   # or just `ralph once` if it's the only open milestone
ralph run N <milestone>
```
