[ 使用 git 协作工作流程 ]


为了尽量避免协作中可能产生的冲突，开发时请按照下面工作流程。


1. 克隆一个到本地机  

   `git clone https://github.com/xuanpingren/rizi.git`

2. 转到本地 kaifa 分支

   `git checkout kaifa`

3. 在本地机做自己的任务。做好后（标准是可以运行没有重大漏洞）

   `git add .`

   `git commit -m '说明改了什么'`

4. 下拉最新版本到本地合并。有冲突须解决冲突。保证代码还能运行。

   `git pull --rebase origin kaifa`

5. 发送代码到远程机  

   `git push origin kaifa`

6. 经常重复步骤3-6。

