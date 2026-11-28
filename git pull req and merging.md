git checkout -b feature/1-add-resources

The -b flag tells Git to create a new branch and switch to it in one step. 
The name feature/1-add-resources follows a common convention: the prefix describes the type of work, 
and the number references your Issue.

## Resources
- [Learn Git Fundamentals](https://learn.nextwork.org/projects/8bf3bcb5-a70d-418a-9c76-251365f69028) - Hands-on practice with Git basics
- [Collaborate with Pull Requests](https://learn.nextwork.org/projects/3ac00a14-cbfc-476a-9a2f-2d9b678880b9) - Hands-on practice with branches, PRs, and merge strategies
- [Pro Git Book](https://git-scm.com/book/en/v2) - Free comprehensive Git reference
- [GitHub Docs](https://docs.github.com) - Official GitHub documentation
- [Oh My Git!](https://ohmygit.org) - Interactive game to learn Git


``` git push --set-upstream origin feature/1-add-resources ```
    - --set-upstream flag tells git to create the branch on github and link your local brnach to it .

``` git branch -d feature/1-add-resources ``` 
    - deleted the feature branch . -d is a flag that is safe delete . as it to remove after it completely merges like that 

``` git push origin --delete feature/1-add-resources ```
    - deletes branch from the GitHub.

```
    creating issues in github.
    then creating new branch for the issue and solving them 
    and commiting it and pushing it 
    then accepting pull request in GitHub and merging them safely 
    then delting the feature branch 
```

## Next Steps
- Learn about rebasing and interactive rebase
- Explore GitHub Actions for automation
- Practice contributing to open source projects

``` git push origin feature/3-add-next-steps gives Git the full address every time: "push to origin, on the branch feature/3-add-next-steps." Git has everything it needs for this one push.

git push --set-upstream origin feature/3-add-next-steps does the same push, but also saves the address so next time you can just type git push and Git remembers where to go.

This feature branch is going to be merged and deleted soon. There's no point saving the address if you're never going to push to it again. Just use the full address this one time and move on.

```
PS C:\Users\vardh\OneDrive\Desktop\git-essentials> git branch -d feature/4-add-next-steps
error: the branch 'feature/4-add-next-steps' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D feature/4-add-next-steps'
hint: Disable this message with "git config set advice.forceDeleteBranch false"

getting error like above so -d worked before cause we used create a merge commit as it save every merge into main branch 
but in this time we used squash and merge as it creates single commit out of all the commits to keep github clean so 
git thinks the branch is not merge so it will bypasses by -D by forcefully .

``` git checkout -b test/pr-template ```
    - it will created for test/ prefix  purpose only for test and later ww will delete it .
- PR templates save time on every future pull request