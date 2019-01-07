如：当前分支是maser分支，我想讲paytest分支上的代码完全覆盖master分支，首先切换到master分支。

 git reset --hard origin/paytest


 执行上面的命令后master分支上的代码就完全被paytest分支上的代码覆盖了（本地分支），然后将本地分支强行推到远程分支。

 git push -f
--------------------- 
作者：随风yy 
来源：CSDN 
原文：https://blog.csdn.net/yaomingyang/article/details/80514941 
版权声明：本文为博主原创文章，转载请附上博文链接！