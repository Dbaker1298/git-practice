---
status: accepted
---

# The maintainer reviews every practice pull request; a read-only check assists

The course is self-paced, with no instructor, so a bot could merge each learner's
`team/<login>.md` in seconds. We decided against it: the repo is public, and an
auto-merge publishes text no one has read, on a schedule any stranger can trigger.
The maintainer reviews and squash-merges every pull request. A check, **team-file**,
tells the learner at once whether the pull request adds just their own one-line
file, so the review is quick and the learner isn't left waiting to learn of a
mistake.

## Decisions

- **`pull_request`, not `pull_request_target`.** A fork's run gets a read-only token
  and no secrets. The cost: the check can't comment, so its reasons are in the run's
  summary, under **Details**. Reading a check is a skill the course needs anyway.
- **Every run waits for approval.** No checkout and no actions: the check reads the
  pull request's file list from the API, as data. But `pull_request` runs the pull
  request's own copy of the workflow, so a fork could change it: to pass, or to run
  commands of its own on GitHub's runners, with a read-only token and no secrets.
  So every run from an outside contributor waits until the maintainer has read
  **Files changed** and approves it, never for one that touches `.github/`. Nothing
  a stranger writes runs unread, and a flood of spam uses no runner. The cost: a
  click per learner push.
- **Squash only.** `main` shows one commit per learner, which keeps Git basics'
  `git log --oneline` easy to read.

## Considered options

- **`pull_request_target` with a read-only token and no checkout.** Main's copy of
  the workflow always runs, so a fork can't change it, and no approval is needed.
  Rejected: it runs for every pull request, spam included, with no gate, and it is
  the trigger most often behind leaked tokens; one later edit adding a checkout
  would make it dangerous.
- **Approval for first-time contributors only.** Fewer clicks, but a learner's second
  pull request, or a returning stranger's, would run unread.

- **Auto-merge by a check, with `pull_request_target`.** Instant, and no work for the
  maintainer. Rejected: a write token on an event anyone can trigger, and unreviewed
  text published under the course's name.
- **Never merge.** No review work, but the learner never sees their own change
  arrive with `git pull`, which is the point of the exercise.

## Consequences

- A learner's pull request may wait days. Git basics says so, and lets them carry on.
- With pull requests open for days, learners can review each other's.
