# git 指令筆記

### rebase使用
```
git pull --rebase <remote name> <branch name>
```
加上 rebase 的意思是，會先

1. 把本地 repo. 從上次 pull 之後的變更暫存起來
2. 回復到上次 pull 時的情況
3. 套用遠端的變更
4. 最後再套用剛暫存下來的本地變更
5. aaaa

圖示
```
  D---E master
 / 
A---B---C---F origin/master
變成
A---B---C---F---D'---E'   master, origin/master
```
ex:
```
git pull --rebase origin ph3_update
```   
   
### 取得遠端分支與檔案最新資訊但不做任何合併
```
git fetch --all
```
git fetch downloads the latest from remote without trying to merge or rebase anything.


### 刪除遠地分支
```
git push <remote name> :<branch name>
```
ex:
```
git push origin :20170122-daily-reward
```
  
### 重新命名分支
```
git branch -m branch-name branch-name-new
git push remote :branch-name         # delete branch-name
git push remote branch-name-new      # create branch-name-new on remote
```


### 強制還原本地分支檔案內容
```
git reset --hard origin/<branch_name>
```
resets the branch to what you just fetched. The --hard option changes all the files in your working tree to match the files in origin/&lt;branch_name&gt;  
**!! Uncommitted changes however (even staged), will be lost. Make sure to stash and commit anything you need.**


### 查看遠端與本地分支訊息
```
git remote show origin
```
查看遠端訊息時, 刪除遠端沒有但本地有的分支
```
git remote prune origin
```