## commit

* commit 結構

![](https://github.com/austinwang104/playGit/blob/dev/img/18333fig0301-tn.png?raw=true)

* commit 檔案區塊與功能對應

![](https://github.com/austinwang104/playGit/blob/dev/img/unstage-stage.png?raw=true)

### worktree(untracked, changed, unmerged)
新檔案產生之後，git機制會追蹤新產生的檔案路徑。

> `git status`
```
Untracked files:
(use "git add <file>..." to include in what will be committed)

        util/encrp.js
```

> `git add .`
> 
> `git status`
```
On branch dev
Your branch is up to date with 'origin/dev'.

Changes to be committed:
(use "git reset HEAD <file>..." to unstage)

        new file:   util/encrp.js
```

#### `staged files`
> `git reset -- <files>`
```
透過reset可以把指定的檔案給設定為HEAD
```
> `git reset origin/master -- <files>`
```
可以透過指定的branch/commit 取回檔案
```
#### `commit amend before push`
> `git commit -m 'commitMessage'`

* push 之前 可以做的事情

> `git commit --amend`
```
git會開啟預設的editor
自由編輯後可以進行存檔
存檔後，commit內容即更新
```

### 情境：如何取消設定檔的版控 **untrack**
```
git rm --cache <filename>   && git add . && git push
```
> 結果：上述的做法是連同設定檔都會被排除git控管之外**消失在伺服器repository當中**

**如果只是想排除控管的話，可以透過`--assume-unchanged`, `skip-worktree`來達成**
```
git update-index --assume-unchanged <file>
git update-index --skip-worktree <file>
```
> 注意：但是在Server的repository如果有更新的時候，會出現因衝突無法下載的情況，則需要列舉**
```
git ls-files -sv | grep ^H -v
```
> 注意：找到真正受影響的檔案之後，再反向操作即可    **tortoiseGit -> **
```
git update-index --no-assume-changed
git update-index --no-skip-worktree
```
