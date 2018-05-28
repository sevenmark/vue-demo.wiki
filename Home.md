## 准备工作

服务器环境：Ubuntu (本文安装的是16.04.4， 查看Ubuntu版本信息的命令是: cat /etc/issue)

CA系统软件包

需要用到的命令：


```
// 通过ssh登录服务器
ssh -i path_to_key.pem ubuntu@host_ip

// 从服务器复制文件到本地目录
scp -i path_to_key.pem ubuntu@host_ip:/path_to_file_on_host /path_to_file_on_local

// 从本地目录上传文件到服务器
scp -i path_to_key.pem /path_to_file_on_local ubuntu@host_ip:/path_to_file_on_host 
```


### 第一步，连接服务器：

ssh -i 密钥.pem ubuntu@ec2-52-83-236-233.cn-northwest-1.compute.amazonaws.com.cn

(此处需要注意 密钥.pem 的权限，修改权限的命令 chmod 400 密钥.pem)

### 第二步，Java环境

检测是否存在Java环境：Java -version，如果显示The program Java can be found in the following packages,则表示Java未安装

安装openjdk-8-jre: sudo aot-get update sudo apt-get install openjdk-8-jre
(由于Ubuntu版本的原因，安装不了低版本的Java)

设置JAVA\_HOME环境变量： sudo update-alternatives --config。sudo vi /etc/environment,在最后添加一行：JAVA\_HOME="/usr/lib/jvm/java-8-openjdk-amd64",，然后运行：source /etc/environment
，再运行：echo $JAVA_HOME，能正确显示刚才设置的路径说明成功

### 第三步，安装字体

将三个字体文件拷贝到/usr/share/fonts目录下，修改字体文件的权限 chmod 755 *.ttf 。建立字体缓存： mkfontscale mkfontdir fc-cache -fv 安装完成后，重启计算机。（由于权限的原因，无法直接上传到 /usr/share/fonts目录下，我是上传到 /home/local/upload 目录下的，然后复制过去：sudo cp /home/local/upload/filename.ttf /usr/share/fonts/）

### 第四步，PDF解析引擎

将pdfium复制到/usr/local/bin目录下： sudo cp pdfium_engine /usr/local/bin (由于权限问题，方法如上)


### 第五步，Tomcat安装与配置
下载Tomcat并解压

```
wget http://apache.fayea.com/tomcat/tomcat-7/v7.0.70/bin/apache-tomcat-7.0.88.tar.gz 

tar -zxf apache-tomcat-7.0.88.tar.gz
```

进入Tomcat目录，做必要的设置： 设置Tomcat运行端口，文件为conf/server.xml 设置JVM运行参数，文件为tomcat/bin/catalina.sh 一般来说，签约系统需要内存超过默认值，需要在catalina.sh开始处中加入： JAVA_OPTS="$JAVA_OPTS -server -Xms1024m -Xmx2048m -XX:MetaspaceSize=256m -XX:MaxNewSize=512m -XX:MaxMetaspaceSize=1024m -Djava.awt.headless=true" 如果签约独占系统资源，可以考虑将内存值设置为更大。

### 第六步，运行esp工程

将esp-local.war包复制到tomcat：sudo cp esp-local.war tomcat/webapps/esp.war 启动Tomcat，观察catalina.out输出，等待启动完成。

* catalina.sh 输出如果出现报错信息：error="cannot allocation memory"，则表示内存不足

### 第七步，数据库的连接

打开esp配置文件 sudo vi /apache-tomcat-7.0.88/webapps/esp/WEB-INF/classes/esp-local-config.properties，修改对应的地方，dataSource.url、dataSource.username、dataSource.password、cloud接口服务地址，数据库里必须有espl的数据库，编码信息是UTF-8

### 第八步，部署成功

在浏览器地址栏中输入：http://ip:port/esp 页面打开成功，并登陆，检查页面数据是和已经部署好的机器否一致。


### 需要注意的点

* 数据库的编码格式必须是UTF-8

* 服务器内存尽量大一些，本次部署分配了4G

* 登录进后台首先配置接入信息，初始化之后才可以进行下一步的操作

* 出错了及时查看 catalina.out 输出的报错信息
