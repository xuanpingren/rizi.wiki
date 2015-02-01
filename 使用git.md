[ 简单的 git 命令备忘 ]

- 从远程地址克隆一个版本到本地

`git clone https://github.com/xuanpingren/rizi.git`


- 下拉最新master版本到本地

`git remote add origin https://github.com/xuanpingren/rizi`

`git pull origin master`


- 把改好的文件推送到远程机的master分支

`git add .`

`git commit -m '说明改了什么'`

`git push origin master`



[ 更多见 https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/ ]

[ 其他常用的命令 ]

- 看看有哪些最近修改了却还没有提交到本地git代码库的文件

  `git status -s`

- 看看本地代码库的提交历史记录

  `git log --oneline`

- 看看我目前在哪个分支

  `git branch`


