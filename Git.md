<font size=12>**Git**</font> is the same with SVN/CSV as a source code management system. But it's different with them, could work at distributed. we could commit at local and will not affect the shared code repository. Git has a lot of features and I list some common usage:

[GitScript.md](https://github.com/bearfly1990/PowerScript/blob/master/GitHub/GitScript.md)
```vim
git config --global credential.helper store
```
##### 创建SSH Key
```vim
$ ssh-keygen -t rsa -C "youremail@example.com"
```

##### Config editor:
```vim
$ git config --global core.editor vim
```
##### Compare tools:
```vim
$ git config --global merge.tool vimdiff
$ git config --global diff.tool vimdiff
$ git config --global difftool.prompt No
```

##### Config personal information：
```vim
$ git config user.name "bearfly1990"
$ git config user.email "bearfly1990@163.com"
```

##### Create a new Git Repository:
```vim
$ git init
```

##### Check config information
```vim
$ git config --list
```

##### Check repository status
```vim
$ git status
```

##### Check difference between two versions
```vim
$ git diff
```

##### History information
```vim
$ git log
$ git log -p # show patch
$ git log --stat  #s show commit log line by line
$ git log --topo-order --graph # show commit relations by graph
$ git log -n # show top n
$ git show-branch  --more=n # top n commit history
```

##### check changes
```vim
$ git show <sha> # check changes for wich commit
```

#### 提交(`commit`)
```vim
$ git add a.c 
$ git commit -m "comments" # 提交改动
```
```vim
$ git commit -a
```

##### 撤消(undo)
和撤消相关的有三个命令：git checkout, git revert和git reset。
如取消本地没有stage过的改动（即没有通过git add等命令记录到index中的改动）：
```vim
$ git checkout . # index不变，工作目录改变
```
```vim
$ git checkout HEAD^  # 返档到前一次commit的版本
$ git checkout <sha>  # 返档到指定commit版本
```

`git reset` 不仅作用于工作目录，而且作用于index文件。`git reset`有三种方式，分别为`soft`, `hard`和`mixed`方式。
```vim
$ git reset --soft <sha> # 既不影响index也不影响工作目录，也就是说用git diff --cached还是可以看到撤消的改动
$ git reset --mixed <sha> # index改变，但工作目录不变
$ git reset --hard <sha>，# 将index和工作目录都恢复到指定版本。相当于svn revert -R *
```

撤消后，git log无法看到撤消的commit历史，但可以用下面命令看到：
```vim
$ git reflog
```

`git checkout` 和 `git reset --hard`的区别在于：
```vim
git checkout .  # 清除本地更改，但不清除index。举例来说，之前git add但没commit的作用还在。
git reset --hard HEAD  # 清除本地更改，包括index。所以git add过的也清除了。
```

`git revert` 进行一次与指定版本相反的commit。如：
```vim
$ git revert <sha> # commit一次和<sha>指定commit相反的改动
$ git revert -n <sha> # 和前一命令一样，但不提交
```

`git revert`可以把中间的commit作用消除，且`git revert`不会改变已有的历史记录。当项目是基于已有Git仓库时这很有用。
如果只是想修改commit时的提交信息，可以用：
```vim
$ git commit --amend
```

#### 分支(branch)
##### 新建
```vim
$ git branch new_branch
```
或
```vim
$ git checkout -b new_branch
```
##### 查看
```vim
$ git show-branch
```
##### 提取
```vim
$ git checkout new_branch
```
##### 删除
```vim
$ git branch -d new_branch
```
##### 归并其它分支
```vim
$ git merge branchname
```
#### 杂项：
某些文件不需要让Git去track，可以在`.gitignore`中设置忽略这些文件。

##### .md等一些文档下不了
```vim
git lfs install --skip-smudge
```
