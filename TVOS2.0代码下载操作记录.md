## gerrit代码审核
  按照邮件里的账号和密码，登录到指定站点里面。  
  在Settings里面，SSH Public Keys 上传自己git公钥  
  gerrit配置完毕
##下载代码
   ### 生成公钥
   ssh-keygen -t rsa -C "your_email@youremail.com" 
  ### 测试是否成功
   ssh -p 29418 username@120.25.200.39  【username 指的是登录gerrit里面账号】
  ### 查看仓库
   ssh -p  29418 username@120.25.200.39 gerrit ls-projects 【username 指的是登录gerrit里面账号】
  ### clone代码
   git clone ssh://username@120.25.200.39:29418/TVOS/xxxxxx.git 
##设置一下提交规范。 
   /.git/hooks/目录下面，加上可执行权限