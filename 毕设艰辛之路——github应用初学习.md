# 上传本地代码到github

## 1、设置SSH key
在本地Git仓库和GitHub仓库之间使用SSH key是加密传输的，所以要在本地生成一个私钥和一个密钥

（1）Mac下前往你的个人，新建个 .ssh文件（ mkdir .ssh ）

    备注：若提示文件已存在，可能原因就是当前Mac系统上之前配置过git相关的环境，删除即可（ rm -r .ssh ）
（2）进入到刚才新建的.ssh文件目录下（ cd .ssh ）

（3）命令行输入   ssh-Keygen -t rsa -C "your_email@example.com"，之后无视一直回车即可

（4）ls -la 查看当前目录，若存在id_rsa(私钥) id_rsa.pub(公钥) 这两个东西，就成功了；

    拷贝公钥备用（ pbcopy < ~/.ssh/id_rsa.pub ）

（5）Github账号中配置公钥，头像->settings->SSH and GPG keys->new SSH key->title可填注册邮箱，key粘贴第4步中复制的

（6）命令行输入 ssh -T git@github.com ，若出现hi,xxx........表示连接成功

    备注：

    若出现Warning: Permanently added 'git.oschina.net,116.211.167.152' (ECDSA) to the list of known hosts. 
    
    这是因为新生成的key不能加入ssh就会导致连接不上Github。
    
    执行命令ssh-add ~/.ssh/id_rsa，
    
    再次输入 ssh -T git@github.com

## 2、git config里设置github登录名以及登陆邮箱
执行命令

git config --global user.name "your name"

git config --global user.email "your_email@youremail.com"

## 3、上传项目
（1）intelliJ新建一个maven项目，github新建与项目同名的仓库（记得勾选创建README.md）

（2）进入项目目录下，执行以下命令：

    git init //把这个目录变成Git可以管理的仓库

    touch README.md

    git add README.md //文件添加到仓库

    git add . //不但可以跟单一文件，还可以跟通配符，更可以跟目录。一个点就把当前目录下所有未追踪的文件全部add了

    git status //检查状态 如果都是绿的 证明成功

    git commit -m "first commit" //把文件提交到仓库

    git remote add origin git@github.com:注册用户名/仓库名.git //关联远程仓库

    git push -u origin master //把本地库的所有内容推送到远程库上

（3）备注：

a.如果输入git remote add origin git@github.com:Github/repositories.git提示下面的出错信息，先输入 git remote rm origin ，再重新输入命令即可；

    fatal: remote origin already exists.  

b.如果输入git push -u origin master 报错：

    error: failed to push some refs to 'https://github.com/CrazyDony/text.git'
    hint: Updates were rejected because the remote contains work that you do
    hint: not have locally. This is usually caused by another repository pushing
    hint: to the same ref. You may want to first integrate the remote changes
    hint: (e.g., 'git pull ...') before pushing again.
    hint: See the 'Note about fast-forwards' in 'git push --help' for details.
  
出现错误的主要原因是github中的README.md文件不在本地代码目录中, 命令行中输入:

    git pull--rebase origin master
    git push -u origin master

然后又会出现：

    error: failed to push some refs to 'https://github.com/CrazyDony/text.git'
    hint: Updates were rejected because a pushed branch tip is behind its remote
    hint: counterpart. Check out this branch and integrate the remote changes
    hint: (e.g. 'git pull ...') before pushing again.
    hint: See the 'Note about fast-forwards' in 'git push --help' for details.

命令输入:

    git push origin master

又出现：

    failed to push some refs to 'https://github.com/CrazyDony/text.git'
    hint: Updates were rejected because the tip of your current branch is behind
    hint: its remote counterpart. Integrate the remote changes (e.g.
    hint: 'git pull ...') before pushing again.
    hint: See the 'Note about fast-forwards' in 'git push --help' for details.

原因:自己分支版本低于主版本
    
    git push -u origin master -f

### 文章参考了：

[简书-Mac系统下使用Github管理项目（菜鸟级）-EASXAI](https://www.jianshu.com/p/0704ddc0afcc)

[CSDN-在github上传项目遇到的问题-slowdony](https://blog.csdn.net/crazydony/article/details/51983343)




