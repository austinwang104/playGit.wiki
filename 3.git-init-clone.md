## git init/clone

### [練習的Git路徑](git@github.com:austinwang104/playGit.git)
    1. http :`https://github.com/austinwang104/playGit.git`
    2. ssh : `git@github.com:austinwang104/playGit.git`
* 隨後會移入**ehrms2_SA/3.7.技術分享紀錄/**

* **TOOL**: 建議以`bash`為主，另外課程當中會介紹`**Gitlab**`, `vsCode`, `TORTOISE GIT`, ~~`SOURCETREE`~~, ~~`webstorm`~~ 的使用方式

![](https://github.com/austinwang104/playGit/blob/dev/img/cheetsheet.png?raw=true)

* 如果使用`bash`的話，應該會想要採用透過ssh的方式認證。

    **因為如果透過https認證的話，每次認證需要輸入帳密。`正常的心理反應是會很惱人`**

### git clone
從伺服器上直接取得git branch & track

> `git clone git@github.com:austinwang104/playGit.git aaa`
```
Cloning into 'aaa'...
Enter passphrase for key '/home/austin/.ssh/id_rsa':
remote: Enumerating objects: 139, done.
remote: Counting objects: 100% (139/139), done.
remote: Compressing objects: 100% (100/100), done.
remote: Total 365 (delta 83), reused 90 (delta 39), pack-reused 226
Receiving objects: 100% (365/365), 1.18 MiB | 608.00 KiB/s, done.
Resolving deltas: 100% (189/189), done.
```

> `git status`
```
On branch dev
Your branch is up to date with 'origin/dev'.

nothing to commit, working tree clean
```

### git init
從本地端建立git結構後與server建立連線，並從新checkout -t 取得branch資料。

> `git remote add origin https://github.com/austinwang104/playGit.git`
>
> `git remote -v`
```
origin  https://github.com/austinwang104/playGit.git (fetch)
origin  https://github.com/austinwang104/playGit.git (push)
```
> `git status`
```
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```
> `git fetch -a`
```
remote: Enumerating objects: 16, done.
remote: Counting objects: 100% (16/16), done.
remote: Compressing objects: 100% (12/12), done.
remote: Total 412 (delta 8), reused 12 (delta 4), pack-reused 396
Receiving objects: 100% (412/412), 1.19 MiB | 514.00 KiB/s, done.
Resolving deltas: 100% (220/220), done.
From hub104:austinwang104/playGit
 * [new branch]      dev        -> origin/dev
 * [new branch]      master     -> origin/master
 * [new branch]      prod       -> origin/prod
 * [new branch]      staging    -> origin/staging
 * [new tag]         ver1       -> ver1
```
> `git checkout -t origin dev`
```
Branch 'dev' set up to track remote branch 'dev' from 'origin'.
Switched to a new branch 'dev'
```
> `git status`
```
On branch dev
Your branch is up to date with 'origin/dev'.

nothing to commit, working tree clean
```