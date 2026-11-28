# Conflict Practice

# Conflict Practice Notes
## My Workflow Preferences

- I prefer rebasing feature branches for a clean linear history
- I resolve conflicts by combining the best of both changes
## Tools I Use

- Cursor for editing
- Git CLI for version control
- GitHub for collaboration

## Lessons Learned

- Merge conflicts are normal and not scary
- Rebase rewrites history, so only use it on local branches
- Interactive rebase is powerful for cleaning up work before sharing

``` git rebase main ```
Git took your "Add lessons learned section" commit, rewound the branch to match main (which now includes the teammate's commit), then re-applied your commit on top.

Your feature branch is now directly ahead of main with no fork in the history. This makes the upcoming merge trivial.

- Git stash is a lifesaver for context switching

- I use interactive rebase to polish commits before opening a PR

## New commands i Used 

``` git status ``` - shows modified files 
``` git stash ``` - to temporarily set those changes aside


```The markers show me where changes have done .
The <<<<<<< marks the start of the current branch's version .
The ======= separates two conflicting versions. 
The >>>>>>> marks the end of the incoming branch's version.
```

```echo "# Team Updates" > team-updates.md ``` - to create a file with given info 

```git rebase main ``` - to add commits to last commit of metioned branch 

```git rebase --continue```

 git rebase --abort to return to the pre-rebase state.

 - Git stash is a lifesavr for context switching

 git config --global core.editor "nano"

 squah and reword 
 -The two commands you will use are reword (keep the commit but edit its message) and squash (combine the commit with the one above it and edit the combined message).

 Add git stash lesson and interactive rebase preference

 ``` git push origin feature/interactive-rebase --force-with-lease ```

 - The difference between the two flags is safety.   --force overwrites the remote blindly, even if a teammate pushed new commits you have not seen.
  --force-with-lease checks first — if the remote has changed since you last pulled, it refuses to overwrite. 
  Always use --force-with-lease to protect against accidentally wiping someone else's work.

``` 
git fetch origin
git reset --hard origin/main 

git merge --abort
git fetch origin
git reset --hard origin/main
```

``` 
"git stash" works like a clipboard for your working directory. It saves your uncommitted changes and reverts your working tree to the last commit.

"git stash pop" reapplies the most recent stash and removes it from the stash list. You can have multiple stashes. Use git stash list to see them all.

git stash list 

git status 
git diff
```