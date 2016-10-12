####At the branch with the commit
1. git log to see the commit hash
2. copy the first **7** characters
3. git checkout to the desired branch

####At the branch to add the commit
1. git cherry-pick <the 7 characters>
 * e.g. git cherry-pick a1b2c3d
2. git log to check if the commit is there
