## commit-operator    

### git log

可以透過`git commit`的順序查詢log的內容**通常會配合branch參考查詢**

> `git log --all --decorate --oneline --graph`
```
* 4c5830b 19-06-23 13 austinwang104  (HEAD -> dev, origin/dev, origin/HEAD) bcup
* 8397021 19-06-23 12 austinwang104  save temp
* 3e77dad 19-06-23 11 austinwang104  add example to git init
* 9067d72 19-06-23 11 austinwang104  test format
* 8d797a5 19-06-23 11 austinwang104  test format
* 00355b4 19-06-23 11 austinwang104  commit para style fix
* 99cd938 19-06-23 11 austinwang104  add git init sample
* f3b2f66 19-06-23 11 austinwang104  git add clone/init sample
* bd372db 19-06-23 10 austinwang104  hoho
* 007cfa6 19-06-23 10 austinwang104  hoho
* af5285e 19-06-23 08 austinwang104  change format
```

### git reflog
可以看到所有`git操作歷程`
> `git reflog`
```
4c5830b (HEAD -> dev, origin/dev, origin/HEAD) HEAD@{3}: reset: moving to origin/dev
d9ddb24 HEAD@{4}: reset: moving to HEAD
d9ddb24 HEAD@{5}: reset: moving to HEAD^^^
49765c4 HEAD@{6}: reset: moving to HEAD^^^
b48aeae HEAD@{7}: reset: moving to HEAD^^^
b8369c9 HEAD@{8}: reset: moving to HEAD^^^^^^^^^^^
363d1e8 HEAD@{9}: reset: moving to HEAD^^^^^^^^^^^
53ee91c (tag: ver1) HEAD@{10}: reset: moving to HEAD^^^^^^^^^^^
```

### reset
切換到不同的`commit node`

* 可自行排除錯誤的`commit`

![](https://github.com/austinwang104/playGit/blob/dev/img/capture_stepup6_3_1.png?raw=true)

> `git reset --hard HEAD`
> `get reset --hard origin/dev`
```
HEAD is now at 4c5830b bcup
```

如果要保留work-tree 可以透過--sort來保留
> `get reset --soft HEAD^`
> `git status`
```
On branch dev
Your branch is behind 'origin/dev' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        modified:   README.md

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   README.md
```

### revert

    把指定的commit做刪除之後再建立一個commit。

![](https://github.com/austinwang104/playGit/blob/dev/img/git-revert.png?raw=true)
> `git revert e1a9f6b`
```
[dev c622b94] Revert "wait to revert"
 1 file changed, 1 insertion(+), 1 deletion(-)
```
> `git status`
```
On branch dev
Your branch is ahead of 'origin/dev' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

### cherry-pick
從挑選出一個commit，直接加到現在操作的branch當中。
![](https://github.com/austinwang104/playGit/blob/dev/img/git-cherry-pick.png?raw=true)

> `git cherry-pick`
```
error: could not apply e1a9f6b... wait to revert
hint: after resolving the conflicts, mark the corrected paths
hint: with 'git add <paths>' or 'git rm <paths>'
hint: and commit the result with 'git commit'
```
> `git status`
```
On branch dev
Your branch is up to date with 'origin/dev'.

You are currently cherry-picking commit e1a9f6b.
  (fix conflicts and run "git cherry-pick --continue")
  (use "git cherry-pick --abort" to cancel the cherry-pick operation)

Unmerged paths:
  (use "git add <file>..." to mark resolution)

        both modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")
```
> `git ls-files -sv | grep README`
```
M 100644 a70511105cc0b1bdc228cd793f2accdc0a17bcda 1     README.md
M 100644 2e8bae6e7e744237acb33ab5cd41caa167ddf4de 2     README.md
M 100644 85ab9da3b242f00099700a52b7097da585676414 3     README.md
```
> `git status`
```
On branch dev
Your branch is up to date with 'origin/dev'.

nothing to commit, working tree clean
```
> `git ls-files -sv | grep README`
```
H 100644 2e8bae6e7e744237acb33ab5cd41caa167ddf4de 0     README.md
```
