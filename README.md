# git-practice

The practice repo for **Git basics**, the pre-work of the free, self-paced
[Docker + Kubernetes course](https://dbaker1298.github.io/k8s-workshop-v2/). You
open your first pull request here, where a mistake costs nothing.

Everyone adds one file, `team/<your-github-username>.md`, holding one line about
themselves, through a pull request.

## Add yourself

Follow [Git basics](https://dbaker1298.github.io/k8s-workshop-v2/git-basics/git-basics.html),
sections 8 to 10. In short, from a terminal signed in with the GitHub CLI (`gh`):

```sh
cd ~
gh repo fork Dbaker1298/git-practice --clone
cd git-practice
git switch -c add-alex
echo "Alex. Learning Kubernetes." > team/alex.md
git add team/alex.md
git commit -m "Add team/alex.md"
git push -u origin add-alex
gh pr create --fill
```

Use your own GitHub username in place of `alex`.

No `gh`? In a browser signed in to GitHub, open `team`, then **Add file > Create
new file**. Name it `your-username.md`, write one line, then **Commit changes...**,
**Propose changes**, and **Create pull request**.

## What happens next

1. A check named **team-file** runs on your pull request. Each time you push, it
   waits until the maintainer lets it run.
2. If it fails, open **Details**: it says what to fix. Fix it on the same branch and
   `git push` again. The pull request updates, and the check runs again.
3. The maintainer reviews every pull request, and merges it. Yours may take a few
   days. You don't have to wait: carry on with the course.
4. Once yours is merged, bring it into your clone:

   ```sh
   git switch main && git pull --ff-only upstream main && git push origin main
   ```

Meanwhile, open someone else's pull request and read **Files changed**. If it is
still open, leave a comment.

## The rules the check enforces

- Your pull request adds exactly one new file: `team/<your-github-username>.md`.
- The file is one line, of 200 characters or fewer.
- No links, email addresses or HTML.

Why one file each: two people changing the same lines of the same file is a
conflict. Separate files never are.

## Questions

Ask in the course's
[Discussions](https://github.com/Dbaker1298/k8s-workshop-v2/discussions), with the
command you ran and everything it printed. Leave out any password or token.

## For maintainers

[MAINTAINING.md](MAINTAINING.md) covers reviewing, the repo's settings, and what to do
about a flood of spam pull requests. [docs/adr/](docs/adr/) records why the repo
works this way.

`.agents/skills/` holds AI agent skills the maintainer uses to work on this repo,
from [Dbaker1298/skills](https://github.com/Dbaker1298/skills), pinned in
`skills-lock.json`; `.claude/skills` links to them. They are not part of the
lesson.

## License

[MIT](LICENSE).
oops
