## Reindex all files

`git rm -r --cached . `

`git add .`

`git commit -m <message>`

## Squash Commits

`git rebase -i HEAD~<number of commits>`

`git push -f`

## Remove local remote branch (remote branches that have since been deleted from the server)

`git remote prune origin --dry-run`

`git remote prune origin`

# delete local branches except master

`git branch | egrep -v "(master|\*)" | xargs git branch -D`

# Reverse specific files to previous commit
`git checkout <commit hash> -- file1/to/restore file2/to/restore`

`git checkout <commit hash>~<number of commits to rollback> -- file1/to/restore file2/to/restore`
