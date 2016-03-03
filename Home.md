我用的教程：http://blog.jobbole.com/78960/
中文教程，且比较详细，比较适合入门，建议新手一步一步跟着做。
笔记：
git init
添加文件git add <filename>
提交文件git commit -m ''
查看文件状态git status
查看文件改变git diff <filename>

文件改变后
git add
git commit -m '注释'
git status 查看

git log 查看日志
git log --pretty=oneline 简洁版注释

cat <filename>查看
git reset --hard HEAD^
git reset --hard HEAD^^
git reset --hard HEAD~100 回退100个版本

git reflog 查看版本号 最前面的是版本号 有了版本号后
git reset --hard 版本号

git checkout -- <文件名> 撤销上次修改
1、readme.txt自动修改后，还没有放到暂存区，使用 撤销修改就回到和版本库一模一样的状态。
2、另外一种是readme.txt已经放入暂存区了，接着又作了修改，撤销修改就回到添加暂存区后的状态。

删除：rm <filename>

git push origin master 同步github

git管理本地repo, github为云端版本管理，本地与云端可以互传代码。
git github的功能：
1、version update/retrieve
代码修改的各个版本，可返回之前版本
2、debug
利用版本间差异发现代码问题
3、merge branches
团队合作，多个成员修改结果合并
4、review
一人写代码，多人看代码，发布前检查

UI工具：sourceTree,取代命令行，更方便直观管理repo