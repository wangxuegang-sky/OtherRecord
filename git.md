#设置用户名
git config --global user.name "wangxuegang-sky"
#设置用户名邮箱地址
git config --global user.name "192918896@qq.com"
#查看设置
git config --list
#查看仓库状态
git status
#放到暂存区
git add test.txt
#从暂存区提交到仓库
git commit -m "add test.txt"
#删除仓库文件
git rm test.txt
