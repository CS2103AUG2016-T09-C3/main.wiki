1. git reset --hard `<the commit before the one you trying to get rid of>`
2. git push origin `<your branch name>` --force

If the commit you wish to get rid of is too far back in the branch, execute the following steps.
1. Identify the commit number of the commit you want to get rid of.
2. `git revert --strategy resolve <commit number>`
3. `git push`