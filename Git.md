<font size=12>**Git**</font> is the same with SVN/CSV as a source code management system. But it's different with them, could work at distributed. we could commit at local and will not affect the shared code repository. Git has a lot of features and I list some common usage:

Full Commands:
[GitScript.md](https://github.com/bearfly1990/PowerScript/blob/master/GitHub/GitScript.md)
##### 自动使用github用户名和密码提交
```vim
git config --global credential.helper store
```
##### 创建SSH Key
```vim
$ ssh-keygen -t rsa -C "youremail@example.com"
```

##### Config editor:
```vim
$ export GIT_EDITOR=vim
or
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
these `git config` command is writen into `~/.gitconfig`, it's the same to edit this file. e.g. in oreder to hight the output of git command, we could add text like:
```
[color]
	ui=auto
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
```vim
##### check changes
```vim
$ git show <sha> # check changes for wich commit
```
另外，对工作目录中文件操作有`git ls-files`，`git grep`等命令。
#### 提交(`commit`)
和SVN不同的是，Git中的Checkin分两步，即`stage`和`commit`。如：
```vim
$ git add a.c  # stage改动，更改index（index是一个临时动态文件，描述了整个工程目录，并记录了作了哪些改动）。stage过的改动会在git diff --cached中显示出来。
$ git commit -m "comments" # 提交改动
```
加`-a`参数可以将前面两步合二为一：
```vim
$ git commit -a
```
但它仅限于tracked的文件。比如新建一个文件但没有`git add`过，它还是`untracked`状态，那加`-a`也没用。

##### 撤消(undo)
和撤消相关的有三个命令：git checkout, git revert和git reset。
如取消本地没有stage过的改动（即没有通过git add等命令记录到index中的改动）：
```vim
$ git checkout . # index不变，工作目录改变
```
再如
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
