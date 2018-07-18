基于workerman + php CLI 写的ftp

workerman 配置到服务端，当作ftp的服务端使用

gitftp gitftp.bat 文件放到你的本地php环境目录下，作为ftp的客户端，用于上传和下载文件

使用方法可以像git一样

gitftp init 配置 帐号、服务端地址
gitftp add .  添加更新文件到缓存
gitftp commit 提交文件到库
gitftp push 文件到服务端
gitftp pull 下载文件到本地

服务端也需要配置帐号才能上传下载

