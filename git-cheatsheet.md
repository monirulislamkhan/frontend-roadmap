# Git commands, sorted by how often you use them

These are the commands people actually run at medium and large companies, from "every day" to "almost never".
The truth is that **10–12 commands do 95% of the work**.

- ⚠️ = destructive, you can lose work
- Assumes Git 2.23 or newer (`switch` and `restore` are available)

---

## The real daily loop

```
Create branch  →  Commit  →  Push  →  Open PR  →  Review  →  Squash merge
    (you)         (you)     (you)   (GitHub/GitLab) (teammate)  (a button, not a command)
```

**This is what most command lists don't tell you:** in big teams, people rarely type `git merge`.
They click a button on the PR. That is why merge is so low in the list below.

---

## 1. Every day — 4/4

> Every developer, every day

| Command | What it does |
|---|---|
| `git status` | The most-used command. Shows what changed, what is staged, and which branch you are on. |
| `git switch <branch>` | Change branch. The old way is `git checkout` — both work. |
| `git switch -c feat/login-fix` | Create a new branch and move to it. Follow your team's naming rules. |
| `git switch -` | Go back to the previous branch. It is a **toggle** — it only jumps between the last two. |
| `git add -A` | Stage everything: new, changed and deleted files. `git add .` only covers the current folder. |
| `git commit -m "fix: ..."` | Many teams use Conventional Commits — `feat:`, `fix:`, `chore:`. |
| `git commit -am "..."` | Only picks up **tracked** files. New files are skipped — you must `add` them first. |
| `git pull --rebase` | A team rule in many places — keeps history straight with no extra merge commits. |
| `git push` | Every day. Pushing directly to `main` is usually blocked. |
| `git push -u origin HEAD` | The first push of a new branch. Using `HEAD` saves you typing the branch name again. |
| `git log --oneline -20` | Recent history, one line per commit. Add `--graph` to see branches too. |
| `git diff` / `git diff --staged` | Review your own work before committing. Without `--staged` = changes not staged yet. |
| `git fetch --prune` | Get updates from the remote, and remove local references to deleted branches. |

---

## 2. A few times a week — 3/4

> Around PRs and during cleanup

| Command | What it does |
|---|---|
| `git stash` / `git stash pop` | Put half-done work aside. Add `-u` to include untracked files too. |
| `git rebase main` | Move your branch on top of the latest `main`. **Only on your own branch.** |
| `git rebase -i HEAD~5` | Clean up commits before a PR — squash, reword, drop. |
| `git merge main` | When your team prefers merge over rebase. Conflicts get fixed here. |
| ⚠️ `git restore <file>` | Throw away local changes in a file. **Those changes are gone** — not even reflog can bring them back. |
| `git restore --staged <file>` | Unstage a file; your changes stay. The old way is `git reset <file>`. |
| `git reset --soft HEAD~1` | Undo the last commit; changes stay staged. Useful for fixing a wrong message. |
| ⚠️ `git reset --hard HEAD~1` | Removes the commit **and** the changes. Only on your local branch — never on a shared one. |
| `git branch -d <branch>` | Delete a merged branch. `-D` force-deletes even an unmerged one. |
| ⚠️ `git push --force-with-lease` | For your feature branch after a rebase. **Never use plain `--force`** — it can wipe a teammate's work. |
| `git cherry-pick <sha>` | Copy one commit to another branch — e.g. to bring a hotfix into a release branch. |
| `git tag -a v1.2.0 -m "..."` | Mark a release. Push it separately: `git push origin v1.2.0`. |
| `git revert <sha>` | The **right** way to undo on a shared branch — makes a new opposite commit, does not rewrite history. |

---

## 3. Once in a while — 2/4

> When debugging, mostly senior developers

| Command | What it does |
|---|---|
| `git blame <file>` | Who changed each line, and when. Usually used inside the IDE, not as a command. |
| `git log -S "functionName"` | Find the commit that added or removed this code. Very useful, few people know it. |
| `git bisect start \| bad \| good` | Binary search to find which commit introduced a bug. Powerful, but used a few times a year. |
| `git reflog` | The answer to "I deleted something by mistake". Records every HEAD move — a lifesaver. Local only. |
| `git switch @{-2}` | Go to the branch from two switches ago. Comes from reflog, so it won't work on a fresh clone. |
| `git worktree add ../hotfix main` | One repo, two folders, two branches — handle urgent work without stashing. |
| `git submodule update --init` | Only for repos that use submodules. Run it right after cloning. |
| ⚠️ `git clean -fd` | Deletes untracked files and folders forever. **Run `-fdn` first** to see what will be deleted. |

All of these answer the same kind of question — **"how or when did this happen?"** That is why you
need them when something is broken, not in daily work.

---

## 4. Almost never — 1/4

> In app teams, this is DevOps or maintainer work

| Command | What it does |
|---|---|
| ⚠️ `git filter-repo` | Remove a secret or a large file from history. Rewrites all history — the whole team must coordinate. |
| `git gc` / `git fsck` / `git prune` | Git runs these by itself when needed. You rarely have to run them manually. |
| `git notes` / `git replace` | Attach extra metadata to commits. Most tools don't even show it. |
| `git bundle` / `git archive` | Pack a repo into one file — for offline transfer or a release tarball. |
| `git format-patch` / `git am` | Send patches by email. The Linux kernel way — not common in normal companies. |
| `git rerere` | If the same conflict keeps coming back, Git remembers how you fixed it. For teams with long-lived branches. |
| `git subtree` | An alternative to submodules. Today a package manager usually does this job. |

**Exception:** `git sparse-checkout` and `git lfs` are in this list only for small teams. In big
monorepos or media-heavy repos they become daily commands — completely normal at Google/Meta scale.

---

## Three rules — same at every company

1. **No direct push to `main`.** It is a protected branch. Every change goes through a PR, even a one-line fix.
2. **Don't rebase a shared branch.** Rebase only your own feature branch, and only while no one else is working on it.
3. **On public history, use `revert`, not `reset`.** `revert` makes a new commit; `reset` rewrites history — and breaks everyone's clone.

---

## Version note

`git switch` and `git restore` came in Git 2.23 (2019). `git checkout` is **not deprecated** and
will not be removed — old scripts and tutorials keep working. If a very old server or CI image
doesn't have `switch`, use `checkout` instead.
