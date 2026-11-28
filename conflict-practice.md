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