[ 使用 git 协作工作流程 ]


为了尽量避免协作中可能产生的冲突，开发时请按照下面工作流程。为了简单，目前只用一个原文件qinli.c。提交代码应遵循如下原则，提交时，**总是先把远程最新版本即kaifa分支**与自己本地机的版本合并，确认无误后，再提交。完成一个小功能，检查基本无误后，就提交。完成的意思是程序可运行且一般不出运行错误。


1. 克隆一个到本地机  

   `git clone https://github.com/xuanpingren/rizi.git`

2. 转到本地 kaifa 分支

   `cd rizi`

   `git checkout kaifa`

3. 在本地机做自己的任务。做好后（标准是可以运行没有重大漏洞）

   `git add .`

   `git commit -m '说明改了什么'`

4. [重要] 要提交代码时，先下拉最新版本到本地合并。有冲突须解决冲突。并保证代码还能运行。

   `git pull --rebase origin kaifa`

5. 发送代码到远程机  

   `git push origin kaifa`

6. 经常重复步骤 2-5。

