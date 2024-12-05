Problem with current working branch - do contain entire commit history. merging it with main will bring entire commit tree back.

# Easiest way of removing LinkedIn code is merging main branch (which do have all refactoring changes which separate main)

once you have refactored code - `removing LinkedIn automation code is deleting linkedin package in jobs_portals package`

Steps to refactor code - 

1. I will be adding git commit tree (of main), for merging your current tree sync with previous version of main (resolving all merge conflicts) - test you branch stability before moving to next steps

2. create a branch form current main (note: different git tree/commit history)

To have the ability to merge with current main, your branches need to be created from main.

Now you need to trick git. you need to do copy paste code state from branch of step 1 to this branch

if you do git diff - you can see your delta.


3. Add all files to the new commit:

```sh
git add -A
```

4. Commit the changes:

```sh
git commit -m "<commit message>"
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

