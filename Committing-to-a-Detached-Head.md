No one likes committing to a detached head. Here's how you can recover your work.

Move your commits to a new branch
```
git switch -c my-temporary-work
```

Switch to the main branch
```
git switch main
```

Merge your commits from the temporary branch with the main branch
```
git merge my-temporary-work
```

Delete temporary branch
```
git branch -d my-temporary-work
```