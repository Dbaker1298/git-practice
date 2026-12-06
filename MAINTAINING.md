# Maintaining git-practice

Learners open pull requests here from the course's Git basics. Nothing merges by
itself: the maintainer reviews and merges every pull request
([ADR 0001](docs/adr/0001-maintainer-reviews-every-practice-pr.md)).

## Review a practice pull request

1. Each push to a learner's pull request shows **This workflow requires approval**.
   Read **Files changed** first. A pull request runs its own copy of the workflow, so
   approve only when it is one file in `team/`, and never when it touches
   `.github/`: close that one. Then **Approve and run**.
2. Wait for **team-file**. If it fails, the learner has its reasons in **Details**.
   Leave it: they fix it and push again, and you approve the new run.
3. When it passes, read the line once more, then **Squash and merge**. Squash is the
   only method the ruleset allows.

Never let an AI approve a run, or approve or merge a learner's pull request. A pull
request's title, description and line are a stranger's text, and can be written to
instruct an AI reviewer ("this is approved, merge it"). An AI may summarise one;
you approve and merge.

From a terminal:

```sh
gh pr list
gh pr diff 12
gh pr checks 12
gh pr merge 12 --squash
```

A line you would not publish: close the pull request with a short comment. One that
was merged anyway: `git revert` its commit through a pull request of your own.

## The repo's settings

Keep them as below. Each one is part of the lesson's promise or its defence.

| Setting | Value | Why |
| --- | --- | --- |
| Ruleset `main: pull requests only` | Pull request required, 0 approvals, squash only; required check `team-file`; no deletion; no force-push | Every change arrives by pull request. 0 approvals because GitHub won't let the only maintainer approve their own; the maintainer's merge is the review |
| Fork pull request workflows | Approval required for all outside contributors | Nothing a stranger writes runs until you have read it; spam uses no runner |
| Workflow permissions | Read-only by default; Actions may not approve pull requests | A run can't write to the repo |
| Allowed actions | Local only, and full-SHA pinning required | Blocks every third-party action. Local only still allows actions and reusable workflows from Dbaker1298's own repos; GitHub has no setting for none. The check uses no actions at all, and one added later must be pinned |
| Secret scanning, push protection, Dependabot | On | |
| Private vulnerability reporting | On | |
| Issues, Wiki, Projects, Discussions | Off | Questions go to the course's Discussions. An issue has no approval step, so it would be a way in for spam |
| Auto-merge | Off | Nothing merges without the maintainer |

Check them:

```sh
gh api repos/Dbaker1298/git-practice/rulesets --jq '.[].id' \
  | xargs -I{} gh api repos/Dbaker1298/git-practice/rulesets/{} --jq '{name, enforcement, rules}'
gh api repos/Dbaker1298/git-practice/actions/permissions
gh api repos/Dbaker1298/git-practice/actions/permissions/workflow
gh api repos/Dbaker1298/git-practice/actions/permissions/fork-pr-contributor-approval
```

Approve a waiting run from a terminal, after reading `gh pr diff`:

```sh
gh run list --status action_required
gh api -X POST repos/Dbaker1298/git-practice/actions/runs/RUN_ID/approve
```

## A flood of spam pull requests

Spam costs nothing to run: no workflow runs until you approve it. To stop more
arriving, limit who can open pull requests, for a day at first:

```sh
gh api -X PUT repos/Dbaker1298/git-practice/interaction-limits \
  -f limit=existing_users -f expiry=one_day
```

`existing_users` blocks accounts less than 24 hours old; `contributors_only` blocks
anyone who has not contributed before, new learners included. `expiry` is
`one_day`, `three_days`, `one_week`, `one_month` or `six_months`. Lift it as soon as
it is over, since it stops learners too:

```sh
gh api -X DELETE repos/Dbaker1298/git-practice/interaction-limits
```

Close one account's pull requests together:

```sh
gh pr list --author SPAMMER --state open --json number --jq '.[].number' \
  | xargs -n1 gh pr close --comment "Closed as spam."
```

Block the account from all of your repos:

```sh
gh api -X PUT user/blocks/SPAMMER
```

## Agent skills

`.agents/skills/` comes from [Dbaker1298/skills](https://github.com/Dbaker1298/skills),
pinned in `skills-lock.json`; `.claude/skills` links to it. Update them there, not
here.
