---
name: implement-issue
description: "Take one issue, simple or epic, to a reviewed pull request that is ready to merge: one plan approval, one implementer subagent per pull request, a final review."
argument-hint: "<issue number or URL>"
disable-model-invocation: true
---

Take the issue the user names to a **ready PR**: reviewed by you, CI green, out of draft. You plan, check, merge parts and review. **Implementer subagents** write the code. The user merges into the default branch, because that merge may release.

The issue tracker is the one the repo's docs name, else the host of its remote (`gh` for GitHub, `fj` for Forgejo). If neither settles it, tell the user to run `/setup-skills`. The repo's own rules (`CONTRIBUTING.md`, `AGENTS.md`, `CLAUDE.md`) win over this skill on branches, PRs, commits and tests.

## Shape

- **Simple issue**: one branch from the default branch, one PR that closes the issue.
- **Epic**: one epic branch with one **main PR** that closes the issue, and one **part PR** per part, merged into the epic branch. An issue is an epic when it lists its parts (a checklist or sub-issues), or when the plan needs more than one PR.

Either way, the PR into the default branch stays a draft until step 5.

Progress lives in one place, the issue: tick each part there, with its PR number, as it merges. Fetch the body again right before each edit and change only your lines. This is also how a run resumes: if the issue already has ticks or open PRs, check them against the branches and carry on from the first unfinished part, with no new approval for a plan the user already approved.

## Asking the user

Ask only what is theirs to decide: goals, behaviour they will see, anything irreversible. Look in the code, the docs and the issue first. Ask **one question at a time** with AskUserQuestion, 2 to 4 options, your recommendation first. This holds for the whole run.

## Steps

### 1. Understand

Read the issue with its comments, the issues it is blocked by, the repo's rules, and the code it touches. List every open question, answer from the sources what you can, and ask the user the rest. Proposals the issue marks as unconfirmed count as open questions.

If a blocker is not in the default branch yet, say so and ask whether to wait or to build on its branch.

Done when every open question has an answer and a source: a file, the issue, or the user.

### 2. Plan, and get the one approval

Show the user, for each PR in order: its branch, what changes for the person using the product, how it will be tested, and what could go wrong. For a simple issue that is one entry. If an issue with no parts needs several PRs, propose the split here.

Wait for the user's OK. It covers the whole run: from here on, stop only for a question that is theirs, or for a failure you cannot fix. If the user asks to approve each PR, do that instead.

After the OK, write the confirmed answers, and the checklist if it is new, into the issue. Then create the branch and open the draft PR into the default branch. If the host needs a commit for that, use an empty one for an epic, and open a simple issue's PR after its first commit.

### 3. Build each PR

One PR at a time, in dependency order. For each:

1. **Implement.** Start one implementer subagent with a fresh context window and the `sonnet` model, on the PR's branch. Its prompt points to the issue, the repo's rules and the relevant files, and adds what those do not say: the scope and what stays out of it, decisions taken since, risks you found, and the tests to write. It runs the typecheck and the unit and end-to-end tests, takes screenshots of any visible change into a folder outside the repo, commits, and reports the results and its doubts. It leaves pushing to you, and files it did not create as they are.
2. **Check.** Read the whole diff yourself, look at the screenshots, and run the typecheck and the unit tests: the report is a claim, these are the evidence. Fix small things yourself; send larger ones back to the same subagent. Read each result before the command that depends on it (`&&`, not `;`), so a red test never reaches a push.
3. **Land.** Push with an explicit refspec (`git push origin HEAD:refs/heads/<branch>`). For a part, open its PR into the epic branch, wait for CI, merge once it is **green**, tick the issue and branch the next part from the updated epic branch. For a simple issue, push to its draft PR and go to step 4.

**Green** means that every required job ran on the PR's current head commit and passed. A skipped or missing job is not green: find out why. Many repos skip jobs on drafts.

If the plan proves wrong midway, adjust the parts still to come and note it in the issue. Ask only if the change alters what the user approved.

### 4. Final review

Review the complete diff against the default branch as if someone else had written it. For an epic, look above all at what no part PR could show: parts that contradict each other, code left over from an earlier part, docs that describe an intermediate state.

- Take every acceptance criterion and point to the evidence that it holds: a test, or something you ran.
- Drive the real app through the main flows. Where rules combine (states, dates, undo, sync), write a throwaway randomised check, outside the repo, that runs for under a minute.
- Go back over every doubt the implementers reported and every risk from the plan.

Fix the obvious problems, with tests: through one more part PR for an epic, on the branch for a simple issue. Collect the rest for the report. If the default branch has moved, bring it in the way the repo prescribes.

Done when each criterion has evidence, or is listed as something only the user can check.

### 5. Hand over

1. Tick the criteria that have evidence; leave the others open.
2. Rewrite the main PR's body to describe the finished work: what changes, what was not tested, what to do before and after the release, and how to roll back. Call the Skill tool with "pr" unless the repo has its own template.
3. Take the PR out of draft, then wait for CI again: leaving draft may start jobs that had been skipped. If it goes red, return it to draft and fix it.
4. Report to the user, in their language: what is new, what the review fixed, what only they can check, known limits. Say that the merge is theirs.

Stop there: the PR is ready and open.
