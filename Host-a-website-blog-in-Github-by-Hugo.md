# 摘要:
### 这篇文章主要介绍如何使用hugo搭建一个blog或者自己定制化的网站，使用github的红利 搭建一个免费的网站，不需要买server服务器。查阅了很多的文章 都是断断续的介绍，要么只能跑hugo，要么theme 应用不起来，要么不知道如何的发布，没有真正的hello-word形式的guideline，源于此记录下如何搭建成功并发布的
#环境准备：### github 账户，mac，域名自己注册(万网需要实名认证，域名解析可以网上找的)
 
# 步骤
1. 第一步 Hugo 安装：
1. 注意使用brew 首先要安装 howbrew
1. brew install hugo
1. 详细查看官方文档：https://gohugo.io/getting-started/installing/

# 第二步 创建仓库-两个仓库
1. 注意这里的命名：
1. 第一个host 仓库主要对外：规定格式 <yourname>.github.io
1. 第二个website-localhost 网站仓库：<web-site-name>.git

# 第三步：gitClone 到本地local
 1.   首先创建本地项目文件夹: eg: mkdir hugo-projects
1.    其次切换 cd/hugo-projects
1.    接着：在hugo-projects 当前目录下分别git clone 刚创建的仓库
1.    第一个
1.     git clone https://github.com/<yourusername>/mywebsite-hugo.git
1.    第二个
1.     git clone https://github.com/<yourusername>/yourusername.github.io.git
1.    此时两个git 项目文件夹就可以看到
# 第四部:创建site
  1.  首先 cd/mywebsite-hugo 目录下面
1.    命令： hugo new site <site-name> 这时候可以hugo server 本地空白页面
1.    想使用一些theme 主题
1.    cd/<site-name>/themems
1.    运行命令：git clone https://xxxxxx.xx.them.git 主题clone下来
1.    然后应用主题：
1.    	option1： hugo server -t themename
1.         option2:    aa/config.thoml  add theme = “themename” 
1.    这样就可以看到效果：
1.    接下来就是定制化自己的网页的内容：
1.    参考hugo theme 的命令 或者hugo 本身的命令
# 第五部：发布到相应的网站，
   1. cd 到根目录下<hugo-projects>
1.    创建新的文件 deploy.sh
1.    变成可执行的文件
1.    chomd +x deploy.sh
1.    
1.    编写deploy脚本：主要是目录的问题 和本地路径的一直
1.    脚本如下：
1.    脚本链接如下： https://gohugo.io/getting-started/installing/
# ref：
 1. https://swvanderlaan.github.io/post/my-hugo-2-github-setup/
 
