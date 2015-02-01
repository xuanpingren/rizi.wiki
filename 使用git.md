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