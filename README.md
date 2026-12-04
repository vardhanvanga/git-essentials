# Git Essentials

A practical Git and GitHub learning repository covering version control fundamentals, collaboration workflows, conflict resolution, undo and recovery techniques, and pull request practices.

## Table of Contents

- [What This Repository Accomplishes](#what-this-repository-accomplishes)
- [Repository Contents](#repository-contents)
- [Git Fundamentals](#git-fundamentals)
- [Branches and Merging](#branches-and-merging)
- [Remote Repositories and GitHub](#remote-repositories-and-github)
- [Pull Requests and Branch Cleanup](#pull-requests-and-branch-cleanup)
- [Merge Conflicts](#merge-conflicts)
- [Stashing Work](#stashing-work)
- [Rebasing](#rebasing)
- [Undo and Recovery](#undo-and-recovery)
- [Tags and Releases](#tags-and-releases)
- [Debugging with Bisect](#debugging-with-bisect)
- [Suggested Real-Life Workflow](#suggested-real-life-workflow)
- [Git Command Quick Reference](#git-command-quick-reference)
- [Learning Resources](#learning-resources)

## What This Repository Accomplishes

This repository is a hands-on notebook for learning and practicing Git. It demonstrates:

- Initializing a local repository
- Configuring Git identity
- Staging and committing files
- Viewing repository status and commit history
- Creating and switching branches
- Merging branches and resolving merge conflicts
- Connecting a local repository to GitHub
- Pushing and pulling changes
- Rebasing work for a cleaner history
- Stashing unfinished work
- Undoing commits with reset and revert
- Recovering lost work with reflog
- Applying individual commits with cherry-pick
- Finding regressions with bisect
- Creating release tags
- Creating GitHub issues and feature branches
- Using pull requests, merge commits, squash merges, and pull request templates
- Safely deleting local and remote branches

## Repository Contents

| File | Purpose |
|---|---|
| `learning-log.md` | Git fundamentals, configuration, commits, branches, remotes, and pushing/pulling |
| `conflict-practice.md` | Merge conflicts, rebase, stash, interactive rebase, and recovery commands |
| `undo-practice.md` | Reset, revert, reflog, cherry-pick, bisect, and tags |
| `git pull req and merging.md` | Feature branches, pull requests, merge strategies, branch cleanup, and PR templates |
| `.github/pull_request_template.md` | Standard structure for future pull request descriptions |
| `team-updates.md` | Practice file created to demonstrate file creation and team update workflows |
| `git.png`, `git-2.png`, `git-3.png`, `git-4.png` | Images used in the Git learning exercises |

## Git Fundamentals

### Check the Git installation

```bash
git --version
```

Displays the installed Git version.

**Real-life use:** Confirm that Git is installed before setting up a project or using Git for team collaboration.

### Configure your identity

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Sets the name and email attached to commits.

```bash
git config --global --list
```

Lists the configured Git settings.

**Real-life use:** Make commit authorship identifiable in an organization's Git history.

### Move to a project directory

```bash
cd "file path"
```

Changes the terminal's current directory. Quote paths containing spaces.

**Real-life use:**

```bash
cd "C:\Users\name\Desktop\my-project"
```

### Initialize a repository

```bash
git init
```

Initializes Git in the current directory and creates repository metadata in a hidden `.git` directory.

**Real-life use:** Start tracking a new software project that is not yet on GitHub.

### Stage changes

```bash
git add <file-or-directory>
git add learning-log.md
git add .
```

Moves changes into the staging area, also called the index. `git add .` stages all changed files in the current directory and subdirectories.

**Real-life use:** Stage only the files for a specific bug fix instead of accidentally committing unrelated work.

### Commit changes

```bash
git commit -m "Describe the change"
git commit -m "Add initial learning log"
```

Creates a permanent snapshot of staged changes with a descriptive message.

**Real-life use:**

```bash
git commit -m "Fix login validation for empty passwords"
```

### Check repository status

```bash
git status
```

Displays staged, unstaged, and untracked files, along with the active branch.

### View commit history

```bash
git log
git log --oneline
git log --oneline --graph
git log --oneline --graph --decorate --all
```

- `git log` shows full commit details.
- `git log --oneline` uses a compact one-line format.
- `--graph` displays the branching relationship.

### Inspect changes

```bash
git diff
```

Shows unstaged changes made since the last commit.

## Branches and Merging

### List branches

```bash
git branch
```

Lists local branches. The active branch is marked with `*`.

### Create and switch branches

```bash
git checkout -b <branch-name>
git checkout -b add-resources
git checkout -b feature/1-add-resources
```

Creates a new branch and switches to it.

A common naming convention is:

```text
feature/<issue-number>-<short-description>
bugfix/<issue-number>-<short-description>
hotfix/<issue-number>-<short-description>
```

**Real-life use:** Use `feature/42-password-reset` to isolate work for issue number 42 from the stable `main` branch.

### Switch to an existing branch

```bash
git checkout main
git checkout feature/1-add-resources
```

### Merge a branch

```bash
git checkout main
git merge <branch-name>
git merge add-resources
```

Applies commits from the specified branch into the currently checked-out branch.

**Real-life use:** Merge an approved `feature/payment-validation` branch into `main`.

## Remote Repositories and GitHub

### Add a remote

```bash
git remote add origin <repository-url>
git remote add origin https://github.com/username/git-learning-log.git
```

Adds a nickname named `origin` for a remote GitHub repository.

### Rename the current branch

```bash
git branch -M main
```

Renames the current branch to `main`.

### Push and set the upstream branch

```bash
git push -u origin main
git push --set-upstream origin feature/1-add-resources
```

- `-u` or `--set-upstream` pushes the branch and remembers its remote counterpart.
- After setup, a branch can usually be pushed with `git push` alone.

For a temporary or short-lived branch, a full address may be used instead:

```bash
git push origin feature/3-add-next-steps
```

### Download remote changes

```bash
git pull origin main
git pull --rebase origin main
```

- `git pull origin main` downloads remote commits and integrates them into the local branch.
- `git pull --rebase origin main` first applies remote changes, then reapplies local commits on top for a more linear history.

### Fetch remote state

```bash
git fetch origin
```

Downloads remote references without changing the working branch.

## Pull Requests and Branch Cleanup

A typical GitHub workflow demonstrated in this repository is:

1. Create a GitHub issue.
2. Create a branch for that issue.
3. Commit and push the implementation.
4. Open a pull request.
5. Review the changes and resolve conflicts.
6. Merge the pull request.
7. Delete the feature branch locally and on GitHub.

### Delete a local branch safely

```bash
git branch -d <branch-name>
git branch -d feature/1-add-resources
```

`-d` deletes the branch only when Git confirms that it has been merged.

### Force-delete a local branch

```bash
git branch -D <branch-name>
```

Use `-D` only when intentionally discarding work or when Git cannot detect a squash merge as a normal merge.

> Warning: `-D` may permanently remove access to unmerged commits from the branch.

### Delete a remote branch

```bash
git push origin --delete <branch-name>
git push origin --delete feature/1-add-resources
```

Deletes the branch from GitHub.

### Merge strategy notes

- **Merge commit:** Creates a merge commit and preserves individual branch history.
- **Squash and merge:** Combines all feature branch commits into one commit on the main branch.
- **Rebase and merge:** Reapplies commits onto the target branch to create a linear history.

With a squash merge, Git may not detect the feature branch as merged, because the original commit IDs are not present in `main`. In that situation, `git branch -D` may be required to clean up the local feature branch after confirming the remote work is complete.

## Merge Conflicts

A merge conflict occurs when Git cannot automatically combine two changes to the same part of a file.

```text
<<<<<<< HEAD
This is your current branch's version.
=======
This is the incoming branch's version.
>>>>>>> feature/example
```

Conflict marker meanings:

- `<<<<<<< HEAD` — start of the current branch's version
- `=======` — separator between the two versions
- `>>>>>>> branch-name` — end of the incoming branch's version

Resolution steps:

1. Open the conflicting file.
2. Compare both versions.
3. Delete the conflict markers.
4. Keep the required content.
5. Stage the resolved file with `git add <file>`.
6. Complete the operation:

```bash
git add <resolved-file>
git commit
```

For a merge:

```bash
git merge --continue
```

For a rebase:

```bash
git rebase --continue
```

### Abort a conflict operation

```bash
git merge --abort
git rebase --abort
```

These commands return the repository to the state before the merge or rebase operation.

**Real-life use:** Two developers edit the same function, and Git requests a manual choice or combination of both changes.

## Stashing Work

### Save uncommitted changes

```bash
git stash
```

Temporarily saves modified and staged working-directory changes and restores the repository to the last commit.

**Real-life use:** Switch to fix a production bug while unfinished feature work is on the computer.

### List stashes

```bash
git stash list
```

Lists saved stashes.

### Restore the latest stash

```bash
git stash pop
```

Reapplies the latest stash and removes it from the stash list.

### Restore while keeping the stash

```bash
git stash apply
```

Reapplies the latest stash without removing it.

## Rebasing

### Rebase a branch onto another branch

```bash
git rebase main
```

Moves or replays the current branch's commits on top of the latest `main` commit.

**Real-life use:**

```bash
git checkout feature/login
git rebase main
```

This updates `feature/login` so it contains the newest `main` changes before the feature is merged.

> Rebase rewrites commit IDs and history. Use it mainly on local or private feature branches, not on commits that teammates share unless the team explicitly agrees to it.

### Interactive rebase

```bash
git rebase -i <base>
```

Opens a command session for editing commit history, for example:

- `reword` — keep a commit but edit its message
- `squash` — combine a commit with the commit above it
- `fixup` — combine a commit while discarding its message
- `drop` — remove a commit

**Real-life use:** Combine several “WIP” commits into a clean commit before opening a pull request.

### Safely update a rebased remote branch

```bash
git push origin feature/interactive-rebase --force-with-lease
```

`--force-with-lease` refuses to overwrite remote changes made by somebody else after the last fetch.

- `--force` blindly overwrites the remote branch.
- `--force-with-lease` is safer and should be preferred after an intentional rebase.

## Undo and Recovery

### Reset

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

`HEAD~1` refers to the commit before the current commit.

| Mode | Commit is undone | Changes remain staged | Changes remain in working directory |
|---|---|---|---|
| `--soft` | Yes | Yes | Yes |
| `--mixed` | Yes | No | Yes |
| `--hard` | Yes | No | No |

> Warning: `git reset --hard` permanently discards uncommitted working-directory changes. Only use reset on commits that have not been pushed.

**Real-life use:** Undo a recent local commit and restage it after splitting it into smaller commits.

### Revert

```bash
git revert HEAD
git revert <commit-SHA>
```

Creates a new commit that reverses the selected commit. It does not rewrite existing history.

**Real-life use:** Undo a bug-fix commit that has already reached `main` while preserving a clear audit trail.

### Reflog

```bash
git reflog
```

Shows recent movements of `HEAD`, including commits, resets, checkouts, and rebases.

To recover a branch after a reset:

```bash
git reflog
git branch <new-branch-name> <commit-SHA>
```

Reflog entries are commonly retained for about 90 days before unreachable objects are cleaned up.

**Real-life use:** Recover a feature branch or commit lost by an accidental reset or rebase.

### Reset to the remote branch

```bash
git fetch origin
git reset --hard origin/main
```

Downloads remote references and resets the local branch to exactly match `origin/main`.

> Warning: This discards local commits and working-directory changes not present on `origin/main`.

### Cherry-pick

```bash
git cherry-pick <commit-SHA>
```

Applies the changes from one commit onto the current branch as a new commit.

**Real-life use:**

```bash
git checkout main
git cherry-pick 3fa42b1
```

Apply a tested security fix that exists on a feature branch directly to `main`.

## Tags and Releases

### Lightweight tag

```bash
git tag v1.0
```

Creates a simple pointer to a commit.

### Annotated tag

```bash
git tag -a v1.0 -m "Version 1.0"
```

Creates a tag containing tagger information, a date, and a message.

### Push tags

```bash
git push origin v1.0
git push --tags
```

- Push a specific tag.
- Push all local tags.

**Real-life use:** Tag `v2.0.0` for a software release. A CI/CD pipeline can deploy automatically when a matching tag is pushed.

## Debugging with Bisect

```bash
git bisect start
git bisect bad
git bisect good <known-good-ref>
```

Git checks out the middle commit of the version range. Test the application, then mark each commit:

```bash
git bisect good
git bisect bad
```

Repeat until Git identifies the commit that introduced the defect.

End the session:

```bash
git bisect reset
```

**Real-life use:** A test suite passed on release 1.0 but fails on the latest code. Bisect identifies the first broken commit efficiently instead of reviewing every commit manually.

## Pull Request Template

The repository includes `.github/pull_request_template.md`. It prompts contributors to provide:

- A description of the changes
- A related issue, such as `Closes #42`
- The type of change
- A checklist confirming style and local testing

**Real-life use:** Standardize pull requests across a development team so reviewers receive consistent context.

## Suggested Real-Life Workflow

```bash
# Start from the latest main branch
git checkout main
git pull origin main

# Create and switch to an issue-specific branch
git checkout -b feature/42-password-reset

# Make changes, stage them, and commit
git add src/password-reset.js
git commit -m "Add password reset validation"

# Push the first version of the branch
git push --set-upstream origin feature/42-password-reset

# Open a pull request on GitHub, request review, and resolve any conflicts

# After merge, update local main and clean up
git checkout main
git pull origin main
git branch -d feature/42-password-reset
git push origin --delete feature/42-password-reset
```

## Git Command Quick Reference

| Command | Meaning |
|---|---|
| `git --version` | Show the installed Git version |
| `git config --global` | Configure Git settings for the current user |
| `git init` | Initialize a Git repository |
| `git status` | Show repository and file state |
| `git add <file>` | Stage a file |
| `git add .` | Stage all changes in the current directory |
| `git diff` | Show unstaged changes |
| `git commit -m "message"` | Save staged changes with a message |
| `git log --oneline --graph` | Display compact commit and branch history |
| `git branch` | List local branches |
| `git checkout -b <branch>` | Create and switch to a branch |
| `git checkout <branch>` | Switch branches |
| `git merge <branch>` | Merge a branch into the active branch |
| `git remote add origin <url>` | Add a remote repository |
| `git push -u origin main` | Push and track `main` on `origin` |
| `git pull origin main` | Download and merge remote `main` |
| `git fetch origin` | Download remote references |
| `git stash` | Temporarily save uncommitted work |
| `git stash pop` | Reapply and remove the latest stash |
| `git rebase main` | Replay current branch commits onto `main` |
| `git rebase --continue` | Continue rebase after resolving conflicts |
| `git rebase --abort` | Cancel a rebase |
| `git reset --soft HEAD~1` | Undo one commit while keeping staged changes |
| `git reset --mixed HEAD~1` | Undo one commit while keeping unstaged changes |
| `git reset --hard HEAD~1` | Undo one commit and discard its changes |
| `git revert HEAD` | Create a commit that reverses `HEAD` |
| `git reflog` | Show branch and `HEAD` movement history |
| `git cherry-pick <SHA>` | Apply one commit to the current branch |
| `git bisect start` | Begin binary-search debugging |
| `git tag -a v1.0 -m "message"` | Create an annotated release tag |
| `git push --tags` | Push all tags |
| `git branch -d <branch>` | Safely delete a merged local branch |
| `git branch -D <branch>` | Force-delete a local branch |
| `git push origin --delete <branch>` | Delete a remote branch |

## Learning Resources

- [Learn Git Fundamentals](https://learn.nextwork.org/projects/8bf3bcb5-a70d-418a-9c76-251365f69028)
- [Collaborate with Pull Requests](https://learn.nextwork.org/projects/3ac00a14-cbfc-476a-9a2f-2d9b678880b9)
- [Pro Git Book](https://git-scm.com/book/en/v2)
- [GitHub Documentation](https://docs.github.com)
- [Oh My Git!](https://ohmygit.org)
