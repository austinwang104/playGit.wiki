## branch   
![](https://github.com/austinwang104/playGit/blob/dev/img/Branch-2.png?raw=true)
### fetch => **git pull = git fetch + git merge**

取回server上的branch結構，才能知道server上限在分支上的變動，才能針對新的分支結構進行操作。

> `git fetch -a`
```
~~error: cannot lock ref 'refs/remotes/origin/dev': ref refs/remotes/origin/dev is at 5d30e169ec3896b037dad388245963e53516c688 but expected 8792dae416d151ef3dc40d0ec63a134c1aaaaeb5~~
From hub104:austinwang104/playGit
 ! 8792dae..5d30e16  dev        -> origin/dev  (unable to update local ref)
```
> `git branch -b <new branch>`
> `git branch -d <branch>`
> `git branch -D <branch>`
```
有些刪除如果失敗的話，可能該branch的work-tree is not empty
如果確定work-tree的資料不需要留下的話，可以用-D來強制刪除
如果最後一朝強制刪除都無法刪除的話???(怎麼可能??太詭異了??要怎麼辦??)
```

### tracking(remote)
> `git branch -u origin/dev`
```
Branch 'dev' set up to track remote branch 'dev' from 'origin'.
```
> `git config --global push.default`
```
simple-->used to be the default (Git2.0)分支名稱要一模一樣
upstream-->push the current branch to its upstream branch. (--set-upstream-to/-u)
nothing-->(略)do not push anything.
current-->(略)push the current branch to a branch of the same name.
tracking-->(略)deprecated synonym for upstream.
matching-->(略)push all matching branches. All branches having the same name in both ends are considered to be matching. This is the default.
```

### merge
> `git merge <branch>`

![](https://github.com/austinwang104/playGit/blob/dev/img/Branch-1.png?raw=true)
### rebase

> `git checkout experiment`
> `git rebase master` 
> First, rewinding head to replay your work on top of it...
> Applying: added staged command

![](https://github.com/austinwang104/playGit/blob/dev/img/rebase-branch-18333fig0329-tn.png?raw=true)

> `git rebase <branch>`

* merge運作得很好，為什麼需要rebase?
![](https://github.com/austinwang104/playGit/blob/dev/img/merge_commits.png?raw=true)

* 如果上面的圖感覺還蠻好看的話，可以參考這張
![](https://github.com/austinwang104/playGit/blob/dev/img/1_6jovdG5QkLEPNEj3ScbM2g.png?raw=true)

* rebase 運作概念圖
![](https://github.com/austinwang104/playGit/blob/dev/img/git-rebase.png?raw=true)

### pull
> `git pull`
> `git pull -u origin dev`

* pull 其實是一種merge **預設動作**
* 可以透過rebase的方式進行pull
> `git pull --rebase`   **可以避免無謂的merge，但是有機會遇到大量的衝突`conflicts`**

* rebase or not
![](https://github.com/austinwang104/playGit/blob/dev/img/mergerebase.png?raw=true)

### push
* 針對track的branch進行分支推送
> `git push`
* branch如果沒有預設的track branch，可以指定或修改 track的branch
> `git push -u origin dev`
* 可以修改本地端對應遠端的branch **可以設定為不同名稱的branch，但是習慣會使用相同的branch命名。另外在新版的git有提供config進行branch對應的預設`simple`**
> `git push -u origin dev:dev`

* 另外可以強制修正server的branch  **此動作可以完全改掉server上的branch內容，通常在git管理介面上會加上保護`protect`**
> `git push -f`
