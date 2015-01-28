秦历开发主页

[ 为什么 ]

为什么要开发这个日历程序？回答是这样的。
农历这个东西千家万户天天都在用，影响深而远，波及范围广，中国有人口约14 0000 0000。
农历，只此中国一家，别无分店。
农历是先进历法，拥有现行公历的长处（主要体现在节气），而且记载月亮的阴晴圆缺。
农历十五，月圆。农历初一，月亏。


[ 设计风格 ]

 总体原则 
 - 朴素，轻量，易用。
 代码风格   
 -  清晰。运算符左右各留一个空格。
 -  能用函数就用函数。
 -  函数名用han_shu，不用HanShu或hanShu。变量名同理。
 -  改别人代码时慎重考虑、及时沟通。
 -  慢中求快，绝非快中求乱。
   
   
[ 任务 ]

  - 先花2个钟头看看代码，看不懂绝对没有关系，有一个印象就可以。
  - 为每天那个圈圈加一个链接，点进去就可以看到什么 [宜] [忌] [重要日子]之类的信息。每个链接对应一个页面。
  - 添加 生辰八字。目前年日时已有，月计算比较繁琐，暂缺。p
  - 添加 取名字。  思路，做一个含有几千汉字的数组，数组每一项是个zi结构。考虑一个算法，能用当前时间，选些字做成三个名字，供需给新生儿取名的父母参考。zi结构定义如下

 `struct zi { char z[8]; /* 存一个字 */  double p;  /* 这个字出现概率 */  int yy, wx;   /*  阴阳，五行 */}`




[ 队员 ]


首先，请大家踊跃报名，按照 真名/化名/美名/昵称 电子邮件的格式（如果有） 座右铭

- 宣平人 structunion在gmail.com  明道若昧，进道若退
- 南昌人 nangcr在gmail.com
- 清风司令 784773435在qq.com
- 这个好玩吗   413772551在qq.com




[ 准备 ]

- 先玩一下秦历
  http://ys.zhaoqipengbo.com/qinli.html

- 下载源代码
  https://github.com/xuanpingren/rizi/archive/master.zip
 下载后解压缩就可。主要关心两个文件，第一个是index.html，第二个是qinli.c。
    - index.html -- 提供网页界面
    - qinli.c    -- 源程序，只有一个文件。简单吧。

- 安装mingw软件
  推荐使用mingw中的gcc来编译。下载地址 http://sourceforge.net/projects/mingw/files/Installer/
  安装好就可以使用
  在控制台敲c.BAT，编译生成可执行文件。c.BAT包含一条编译命令，mingw32-gcc -Wall -o ql.cgi qinli.c ccgi-1.1/ccgi.o
  
- 安装Apache软件
  下载并安装Apache软件
  http://archive.apache.org/dist/httpd/binaries/win32/httpd-2.2.20-win32-x86-no_ssl.msi
  如何安装配置可以参考下面链接，配置成可执行cgi
  http://tech.163.com/06/0206/11/299AMBLT0009159K.html
 

[ 测试 ]


上面步骤完成后，把ql.cgi与index.html复制到Apache默认主页存放位置。
打开firefox，在地址栏输入127.0.0.1/index.html，就可以运行了。
   
   
[ 上交代码 ]

暂时发到信箱structunion在gmail.com。我合并后会更新换代。以后可以研究更先进的方式。


[ 源码简述 ]


从index.html读入用户数据，比如起迄时间，是否显示公历。然后qinli.c处理之。
get_form_input 这个函数把用户数据读入，写到叫做form的结构中。见94行和734行。
qinli.c主要做转换的工作，就是把目前的计算机时间换成农历。
qinli.c打印出一个漂亮网页，用函数printf。点击秦历按钮后，就会调用一系列的printf，输出一个网页。



[ 讨论区 ]

关于codeblocks报错问题。建议仅使用codeblocks做编辑器，（为了一致性）用MinGW做编译器，非常方便。MinGW下载见准备那节。  网页只是提供一个界面，点击秦历后调用的是c可执行文件ql.cgi。在网页中输入的参数存放在qinli.c的form结构中。  
