1、安装git 

2、git 基本常用操作
   2.0 生成公私钥 ssh-keygen -t rsa -C “您的邮箱地址”
   2.1 创建本地库 到一个文件夹里面 git init
   2.2 提交：git add 文件  将需要提交的文件添加到暂存区
            git commit -m "说明" 将暂存区的记录一次提交到版本库里面
            git status 查看状态，是否有修改、是否有提交
   2.3 关联远程库 git remote add "名字" "远程地址"
   2.4 git 有一个默认master的branch分支 ，第一次要把这个branch分支推到关联的远程库里面
       git push -u origin master    origin 是 2.3里面的"名字"
       第二次推送，git push origin master  
   2.5 