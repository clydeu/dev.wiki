## Reindex all files

git rm -r --cached . 

git add .

git commit -m <message>

## Squash Commits

git rebase -i HEAD~<number of commits>

git push -f