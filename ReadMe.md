## Git Commands
### Update branch with master branch
<br>https://www.git-tower.com/learn/git/faq/git-pull-origin-master
<br>
<br>While on the feature branch
> git pull origin master --rebase

### Delete remote branch
https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-locally-and-remotely
> git push <remote_name> --delete <branch_name>
Example
> git push origin --delete MyBranch

### Local git repostory is out of sync with remote repository for listed --remote branches
When you delete a branch from Azure DevOps, it doesn’t automatically update your local Git repository. The deleted branches still appear when you run git branch --remote because your local Git repository doesn’t know that these branches have been deleted from the remote repository.

To synchronize your local repository with the remote repository, you can prune the deleted branches using the following command:

> git fetch --prune

This command fetches the branches from the remote repository and removes any remote tracking branches which no longer exist on the remote repository. After running this command, if you execute git branch --remote, you should no longer see the deleted branches.

**Remember to be careful** when using git fetch --prune as it will remove all tracking branches that do not exist on the remote repository. If you have any branches that you still need, make sure they exist on the remote repository before running this command.


# Git Worktrees and Branching Guide

- [Worktrees](#worktrees)
- [Branches and upstream](#branches-and-upstream)
- [Pull, rebase and merge](#pull-rebase-and-merge)
- [Merging to master](#merging-to-master)
- [Tips](#tips)

## Worktrees

A worktree is an extra folder with its own checked-out branch. It shares the repo's `.git`, so branches, `origin/master` and fetches are the same in every worktree.

### Switching

```bat
:: Show all worktrees
git worktree list

:: Move to one
cd C:\git\_wt\Argo-71159
```

> [!NOTE]
> A branch can only be checked out in one folder at a time. That's why you merge into `master` from `C:\git\Argo`, not from the worktree.

### Removing

> [!WARNING]
> **Converge and MyHomeBuilder:** remove the `node_modules` link first, **without** `/s`:
>
> ```bat
> cmd /c rmdir <worktree>\node_modules
> ```

| Method | What it does |
| --- | --- |
| `git worktree remove <path>` | Deletes the folder and Git's record of it. Refuses if there are uncommitted changes. |
| `rmdir /s <path>` | Deletes the folder but leaves Git's record behind. Clean it up with `git worktree prune`. |

Neither method deletes the branch.

## Branches and upstream

How you create a branch determines its upstream, and so what a plain `git pull` does.

| How the branch was created | Upstream | What plain `git pull` does |
| --- | --- | --- |
| `git checkout -b pbi/123` from local `master` | none | Errors with "no tracking information" |
| `git checkout -b pbi/123 origin/master`<br>or `git worktree add -b ... origin/master` | `origin/master` | Merges `master` into your branch |
| `... --no-track ... origin/master` | none | Errors with "no tracking information" |
| After `git push -u origin pbi/123` | `origin/pbi/123` | Brings in only what others pushed to that branch |

### Related commands

| Command | What it does |
| --- | --- |
| `git branch --unset-upstream <branch>` | Removes the branch's upstream |
| `git branch -d <branch>` | Deletes a merged branch |
| `git branch -D <branch>` | Deletes a branch even if it isn't merged |

## Pull, rebase and merge

| Command | What it does |
| --- | --- |
| `git pull` | Fetches, then merges your upstream (if one is set) |
| `git pull origin master` | Fetches `master`, then merges it into your branch (creates a merge commit) |
| `git pull --rebase origin master` | Fetches `master`, then replays your commits on top of it (straight line, no merge commit). The flag can go at the end. |
| `git fetch` then `git rebase origin/master` | Same as the line above, in two steps. Lets you look at what came in first. |
| `git rebase origin/master` | Rebases onto your last-fetched copy; no network |
| `git rebase origin master` | ❌ **Not what you want.** Checks out `master` and rebases it onto `origin`. Fails in a worktree. |

### Space or slash?

- **`origin master`** (space) means remote plus branch. Use it with `fetch`, `pull` and `push`.
- **`origin/master`** (slash) is your local copy of the remote branch.

> [!CAUTION]
> Rebase only commits that haven't been pushed. If you rebase a branch you have already pushed, update it with `git push --force-with-lease`.

## Merging to master

**Option 1: merge locally**

```bat
cd C:\git\Argo
git checkout master
git pull
git merge pbi/<ID>
git push
```

**Option 2: open a PR**

```bat
git push -u origin pbi/<ID>
```

Then open a pull request for the branch.

## Tips

Run one command as if from another folder, without changing your shell's directory:

```bat
git -C <path> <command>
```
