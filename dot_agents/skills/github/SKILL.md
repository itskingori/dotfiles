---
name: github
description: GitHub conventions and gh CLI usage. Covers PR workflow, PR titles, PR descriptions, multi-phase series, stacked PRs, review findings, GitHub Markdown formatting, and gh CLI patterns including HEREDOC body formatting. Use when creating or editing PRs, issues, comments, or any GitHub interaction.
---

## When To Use This Skill

Use this skill for GitHub work where writing quality matters: PRs, issues, comments, and reviewer-facing updates.

## Core Rules

- Use the `gh` CLI for all GitHub operations.
- Follow "Authorship Voice (Writing As Me)" and "Platform-Specific Defaults" in the global instructions.
- Keep change sets focused: one logical change per PR when practical.

## Authoring Privacy Preflight

Before drafting or publishing repository-targeted GitHub content, determine the destination repository's visibility explicitly, for example with `gh repo view <owner/repo> --json visibility`. Do not infer visibility from the repository owner, organisation or URL.

For public repositories:

- Write content that stands on its own using public context. Prefer public evidence, generic technical descriptions and links public reviewers can access.
- Omit private repository or organisation names, inaccessible links, customer or incident details, internal rollout narratives and private operational background unless disclosure is genuinely necessary.
- The absence of secrets is not sufficient justification for publishing private context.
- Preserve useful technical reasoning by anonymising or generalising private observations instead of deleting the rationale.
- If private context appears necessary, stop before including it in a draft or publishing it. Discuss with the user exactly what would be disclosed, why it is needed and whether it can be generalised or minimised. Ordinary public facts do not require confirmation.

For private or internal repositories, relevant private context may be included when it is appropriate for the intended audience. Normal confidentiality and least-disclosure rules still apply.

## PR Workflow Conventions

- Create PRs in **draft mode** when work is in progress.
- Mark a PR ready for review as soon as it is for me to review, with no conflicts and a current description. Keep it in draft only while agreed fixes are still to land, and move it back to draft if it needs substantial rework.
- Defer unrelated work to separate PRs even if convenient to do together; keep PRs focused on one logical change.
- Give each PR one core idea that a reviewer checks one way: a pure rename or move first, then plumbing with nothing visible, then the UI, so nothing user-visible is half-built between merges. Land a prerequisite in its own PR off the default branch first.
- For UI changes, add a `### Screenshots` section that covers every changed screen and state, including empty states. Use desktop by default and add phone only where the layout adapts. Show before and after for subtle changes. Open each image before attaching it: full frame, not cropped, before and after genuinely different, alt text accurate.
- Format the screenshots as a ticked checklist of captions, then each image in its own collapsed block:

  ```markdown
  - [x] Settings page, desktop, dark

  <details><summary>Settings page, desktop, dark</summary>

  ![Settings page, desktop, dark](./settings.png)

  </details>
  ```

- Keep images out of the PR diff and never host them on branches: reference each image by its local path in the body, as above, and pass it with `--attach` on `gh pr create` or `gh pr edit`, which uploads it and rewrites the path.
- Call out anything that requires manual browser verification (JS-driven behaviours) and list concrete steps.
- Keep the PR body current: after any push that changes scope, behaviour, a recorded decision or what a screen looks like, update the body in the same step. Read the current body before editing, because I edit descriptions myself.
- Before every hand-back for review, bring the PR up to date: update changed sections, retake every affected screenshot, confirm the uploads replaced the local paths and make sure the branch includes the current base before taking screenshots. Never hand back with "screenshots to follow". Say in the hand-back that it is done.
- Keep the title true to everything the PR now contains.
- When closing a PR without merging, leave a comment explaining why.
- Link follow-up issues created during the work from the PR body.
- Only apply phase naming and reviewer-facing series structure when the current PR is part of that active series; do not infer it from mixed-author or unrelated repository history.
- When a PR follows or depends on another PR, include the relevant PR link(s) in `### Related`.
- If execution is restricted (for example plan/read-only mode), you may inspect and draft, but you must still follow this GitHub workflow first.

## PR Titles

- For PRs that are explicitly part of a multi-phase series, prefix PR titles with `Phase N: <description>`
- When a phase takes several PRs, letter them in order: `Phase 2a: …`, `Phase 2b: …`. A fix that follows its phase takes a sub-number, such as `Phase 2b.1: …`, so later phases are never renumbered.
- Before assigning letters, list every PR in every state (`gh pr list --state all --limit 500`) and start after the highest letter used in that phase. When several sessions or agents work on one series, reserve letters up front. A standalone fix in a phased project still takes a phase label.
- Branch names carry no phase numbers; the PR title carries the phase.
- If the target org/team requires it, include the ticket reference: `[TICKET] Phase N: <description>`

## Links In Issue And PR Descriptions

- Keep descriptions focused on the work. Describe related work by name instead of scattering issue/PR numbers, URLs or Markdown links through prose, acceptance criteria and progress notes.
- Collect related GitHub issues, PRs and discussions in a single `### Related` section at the end of the description. Use a bulleted list of bare URLs, one per item, and deduplicate links.
- Put external documentation and other supporting sources in a separate `### References` section after `### Related`. This includes GitHub URLs that are not issues, PRs or discussions, such as releases and security advisories. Use a bulleted list of bare URLs and deduplicate links here too.
- Omit either section when it has no relevant links. Keep these link sections last, with `### Related` before `### References` when both exist.
- For issues the PR completes, create a native closing relationship through GitHub's Development linking mechanism and verify it exists. Keep the issue's bare URL in `### Related` and omit closing-keyword prose by default. A Related URL alone does not establish a closing relationship; do not create one for work the PR only references or partially completes.
- If the available tooling cannot create the native closing relationship, put an explicit closing sentence such as `Closes #4.` in a standalone paragraph immediately after the introduction. Do not create a separate closing section or put closing keywords in Related list entries. The issue may also remain in `### Related` as a bare URL; this deliberate repetition is allowed for the fallback.
- Closing keywords in PR descriptions are interpreted only when the PR targets the repository's default branch. For stacked PRs, verify closing relationships when retargeting to that branch; do not assume the keyword established a link earlier. Automatic closure also depends on the repository's auto-close setting. See [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue).
- Phase numbering does not require repeating the parent issue link throughout the description. Name the relevant phase or work in the prose and collect its link in `### Related`.
- Apply these rules when creating or updating descriptions, including routine progress updates. Check the complete updated description so edits do not reintroduce inline references or duplicate links.
- For cross-repo PR links, fetch the canonical URL with `gh pr view <number> --repo Org/repo --json url`.

## Multi-Phase Series

- Track the series in one issue with a phase checklist, kept free of PR links, and bulleted Related lists split into `#### Pull Requests` and `#### Issues`.
- Add each series PR to the tracking issue's Related list when it opens. Tick a phase's checklist entry only when all required work for that phase has merged.
- Keep Related lists in phase order (`2a` before `2b`, `11b.1` straight after `11b`), not merge order. Rewrite an edited list as one block with no blank lines between items, and check the rendered result.
- In each series PR, link the tracking issue and its neighbours in the series under Related.
- Give a phase big enough to need decisions its own issue, attached as a sub-issue of the tracking issue.
- When the series is tracked on a GitHub Project board, keep each item's Status in step with merged work, not just the issue bodies. Make obvious status moves yourself and report them. Ask before moving anything to Done or closing it, one item per question, after checking each criterion against what merged.

## Stacked PRs

- A stacked PR names what it builds on in its opening line, such as "Builds on Phase 2a." Put the base PR link in `### Related`.
- Push a stack as soon as its branches exist and open every PR in it as a draft. Rebase only the PR under review, unless I ask for the whole chain.
- When a base merges, rebase only the next PR in line, when work moves to it. Leave later branches alone until their turn, unless I ask for the whole chain.
- Do not push restacks onto a base that is still open just to pick up its changes: each push runs CI. Restack when the base merges, a conflict blocks review or I ask.
- Stack a PR on the PRs it depends on so its checks can pass.
- When reordering a stack, retarget each moved PR to a base that will not contain its commits before force-pushing, or GitHub may mark it merged and delete its branch. Make backups from `origin/<branch>` or tags if `rebase.updateRefs` is on.
- Retarget a stacked PR to the default branch before it is merged.
- After each rebase, run the project's canonical precommit command. Push with `--force-with-lease` only for owned PR branches eligible for history rewriting under the global Git rules (drafts, or when I ask); preserve their shared-history restrictions.
- Fix approved "Fix now" findings on the unmerged PR they belong to, not in a later PR.
- Never rename the head branch of an open PR: GitHub closes the PR, and it cannot be reopened once the branch has moved on. Push new content to the same branch instead.

## Review Findings

- Follow the "Review Findings" section in AGENTS.md for classification, approval and when to finish or revisit a review round.
- Record approved decisions and their rationale in the PR body, in my voice, only where they are not already explained in the PR's changed content. Refer to the existing explanation when useful rather than repeating it, and link follow-up issues under Related.
- Before marking a PR ready, calling it ready to merge or merging it, refresh its status, checks, mergeability and branch state. If the merge method is not explicit or clear from repository convention, ask before merging. Merge only when I say so.
- "Merge when green" means wait until every check has passed, then run a plain merge. Never use `--auto` unless I ask: without required checks it merges at once. When handing back, say whether you consider the PR ready to merge and why not if it is not.

## PR Descriptions

Voice: follow the "Authorship Voice (Writing As Me)" and "Platform-Specific Defaults" sections in the global instructions.

- Only required: start with a short, unheaded TL;DR paragraph (1-3 sentences). Do not start PR descriptions with a heading like `## Summary`.
- Use a hybrid voice: keep the opener content-focused and present-tense; use first-person for testing/validation lines.
- Avoid `##` headings (as they are too visually prominent on GitHub). Use `###` as the highest heading level, then `####` / `#####` as needed.
- Keep the PR description comprehensive and update it as new commits land (why/what/testing/manual steps/follow-ups).
- Describe the diff from base branch to current branch state. Avoid narrating exploratory implementation paths, removed intermediate problems, or transition details that are no longer present in the branch.
- All other sections are optional; choose headings based on the content/context of the change and omit empty sections.
- Use numbered lists when the count or sequence of items matters (e.g., migration steps). Link sections use bulleted lists as specified above.
- Prefer clear, functional section headings when needed; use the following conventions:
  - `### Background`: prior context that remains true regardless of this PR (history, existing behaviour, prior decisions).
  - `### Motivation`: why this change now (problem/pain, goal, success criteria, constraints).
  - `### Changes`: high-level deltas (avoid file-by-file); tradeoffs and migrations when relevant.
  - `### Scope`: what is included in this PR.
  - `### Non-goals`: what is explicitly out of scope.
  - `### Risk`: what could break and how risk is mitigated (include rollback notes when relevant).
  - `### Decisions`: one `####` heading per decision, phrased as the question, followed by three bullets: `**Options:**`, `**Answer:**` (the pick, stated plainly) and `**Why:**`. Record only the decision. No process notes such as when it was settled or where else it is mirrored, no "Chosen:" voice and never refer to me in the third person.
  - `### Testing`: what I ran, what I verified manually and any known gaps.
  - `### Reviewing`: optional, brief and reviewer-oriented. Use it to suggest the most efficient review path, not to restate the change summary. Prefer one or two bullets.
  - `### Rollout`: flags, phases, steps and monitoring notes.
  - `### Follow-ups`: deferred work with concrete next actions.
  - `### Related`: related GitHub issues, PRs and discussions (dependencies, follow-ups and linked work). Bare URLs may render as rich cards here.
  - `### References`: external documentation and other supporting sources, including GitHub URLs that are not issues, PRs or discussions.
- Keep `### Related` and `### References` at the end, in that order, after all work-focused sections. Follow "Links In Issue And PR Descriptions" above for their bulleted bare URLs, deduplication and omission when empty.
- Put deferred implementation direction in `### Follow-ups`, not in `### Background` or `### Changes`, unless that direction is itself part of the approved design.
- Use a Where / Before / After table in `### Changes` only for PRs made of many small copy, order or default changes. Take the Before column from the diff, not memory. Otherwise keep bullets.
- When a chat explanation helped me understand the change, add it to the description for reviewers.

Examples (TL;DR opener styles):
- `Codifies my PR-writing conventions and adds global authorship voice guidance for external posts.`
- `Updates shared agent guidance to prefer unheaded TL;DR openers and ###-level section structure.`
- `Clarifies where to place GitHub-internal links vs external references in PR descriptions.`

## Issue And Comment Conventions

- Keep issue descriptions outcome-focused and actionable.
- Use comments for progress updates, risks and decisions, not long-lived specs.
- Prefer editing the last status-style comment when updating rolling progress, rather than creating a new comment for each increment.
- For cross-repo references, use bare GitHub URLs so cards render automatically.

## GitHub Markdown Guidance

For any GitHub-rendered Markdown (PR descriptions, issue bodies, comments, READMEs/docs), use GitHub alert syntax for callouts instead of inline bold text:

```markdown
> [!NOTE]
> Highlights information that users should take into account, even when skimming.

> [!TIP]
> Optional information to help a user be more successful.

> [!IMPORTANT]
> Crucial information necessary for users to succeed.

> [!WARNING]
> Critical content demanding immediate user attention due to potential risks.

> [!CAUTION]
> Negative potential consequences of an action.
```

## GitHub CLI (gh)

- Prefer `--body-file` for multi-line Markdown. Use `--body-file -` for generated content.
- For heredocs, always use quoted delimiters (`<<'EOF'`) to prevent shell expansion.
- Prefer deterministic non-interactive input: explicit flags, then `--body-file`, then `--editor` only when requested.

### Attachments

- Use `--attach` to upload local images and videos with `gh issue create`, `gh issue edit`, `gh issue comment`, `gh pr create`, `gh pr edit` and `gh pr comment`. Repeat the flag for multiple files.
- Reference each attached file in the body Markdown to control placement; the CLI rewrites the local path to the uploaded URL. Files not referenced in the body are appended.
- Uploads require repository write access. Check the installed command's `--help` before claiming attachments are unsupported.
- A command can publish successful attachments and still exit with an error when another upload fails. Inspect the resulting body before retrying to avoid duplicates.
- See [Attaching files with GitHub CLI](https://docs.github.com/en/github-cli/github-cli/attaching-files-with-github-cli).

## Example Files

Use these as copy-and-edit starting points:

- `examples/pr-create-edit.md`
- `examples/issue-create-edit.md`
- `examples/comment-workflows.md`
- `examples/review-workflows.md`
