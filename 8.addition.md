## addition 
* gitconfig   **alias**
```
[alias]
    spull = !git stash save -u "spull" && git fetch && git pull --rebase -X=theirs && git stash pop && git stash list && git status
    adog = !git log --all --decorate --pretty=format:'%C(yellow)%h %Cred%ad %Cblue%an %Cgreen%d %Creset%s' --graph --date=short
    tpull = !git stash save -u "tmp" && git fetch && git pull --rebase -X=theirs && git stash pop && git stash list && git status
    spush = !sh -c 'git add . && git commit -m \"${1-update}\" && git push' -
```
* gitignore   **ignore setting files**
```
~$*
node_modules/
```
* gitattributes  **-text**
```
* -text
[core]
    autocrlf = true
```
* git-hook  **pre-commit**
```
ehco hello-world
```
* git 版號
> `git rev-parse --short dev`
```
905ba45
```
> `git rev-list --count --all dev`
```
174
```