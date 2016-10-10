1. go to **master** branch (**git stash** if needed before switching branch)
2. **git pull**
3. go to the branch you want to push
4. **git pull --rebase origin master**
5. **git push** or **git push -f** if needed
6. **git stash pop** to bring back uncommitted changes (if you **git stash** at first)
