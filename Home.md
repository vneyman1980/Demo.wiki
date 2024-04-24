to clone brand new repo, go to c:\ (cmd) and clone from there, it will create a folder by itself of the c:\ and add files 
plus it will add the .git

git clone https://github.com/vneyman1980/Demo.git (to copy Demo repo, if  Demo folder off C is not created already, it will be)

if you do the same from VS code, don't forget to dir and cd into it

protect your code

if SSL Cert issues try:
git config --global http.sslbackend channel

ls shows all folders, and folder u r in

git add .  (space is needed) add all of your changes

git status (shows were u are locally)

git log --oneline (shows all commits per line, 1 commit per line"

when editing file, do file save (git status doesn't see it)

git add -p  (this patch commands allows u to see individual lines that were added, vs ++72 lines )

git rm -r one-of-the-directories // This deletes from filesystem
git commit . -m "Remove duplicated directory"

 git branch --delete <branchname>
git push origin <your-git-branch> (typically 'master', but not always)

git log (show logging of what happened)

git branch readme-update (creates a new branch)
git switch -c readme-update (creates a new branch and switches)
git checkout (command is used to switch (and optionally create) to a branch

local branch and remote branch names should be the same

git diff
git diff HEAD  (looks at staging to the HEAd which is the last commit)
git diff (paste hash 1, paste hash 2)
git diff origin/main main
git diff main slow-down

git reset HEAD~ (uncommit one commit, if you want to do 2 for example, replace ~w 2, files are moved from committed to working staging area, use ls and git status commands"

git reset --hard (hash u want, this for examples 8627535) deletes and reverts all files locally


