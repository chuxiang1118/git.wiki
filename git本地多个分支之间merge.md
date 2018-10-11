一、开发分支（dev）上的代码达到上线的标准后，要合并到 master 分支

git checkout dev
git pull
git checkout master
git merge dev
git push -u origin master

二、当master代码改动了，需要更新开发分支（dev）上的代码

git checkout master 
git pull 
git checkout dev
git merge master 
git push -u origin dev
--------------------- 
作者：xsj_blog 
来源：CSDN 
原文：https://blog.csdn.net/xsj_blog/article/details/79198502?utm_source=copy 
版权声明：本文为博主原创文章，转载请附上博文链接！