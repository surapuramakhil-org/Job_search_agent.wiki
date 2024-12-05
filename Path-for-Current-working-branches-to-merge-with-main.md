Problem with current working branch - do contain entire commit history. merging it with main will bring entire commit tree back.

# Easiest way of removing LinkedIn code is merging main branch (which do have all refactoring changes which separate main)

once you have refactored code - `removing LinkedIn automation code is deleting linkedin package in jobs_portals package`



# To remove the entire Git history and make the current state your first commit, follow these steps:

1. Check out the branch you want to reset:

```sh
git checkout <branch-name>
```

2. Create a new root commit:

```sh
git checkout --orphan temp_branch
```

3. Add all files to the new commit:

```sh
git add -A
```

4. Commit the changes:

```sh
git commit -m "Initial commit"
```


5. Delete the old branch and rename the new branch to the old branch name:

```sh
git branch -D <branch-name>
git branch -m <branch-name>
```

6. Force push the new branch to the remote repository:

```sh
git push origin <branch-name> --force
```

Replace <branch-name> with the name of your branch. This will remove the entire Git history and make the current state your first commit.

