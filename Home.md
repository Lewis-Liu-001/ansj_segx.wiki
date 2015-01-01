# CentOS 6.5上Solr4.10.2安装过程
## 一、安装JDK
官网下载JDK1.7.0_51 RPM包进行安装
## 二、安装tomcat-7.0.57
解压后，配置管理用户及密码。其它使用默认配置即可
## 三、安装Solr4.10.2
### 1、下载solr-4.10.2.tgz并解压；
### 2、复制solr-4.10.2/example/webapps/solr.war文件到tomcat的webapps目录下，启动tomcat；
### 3、忽略启动时报错，停止tomcat进程，确认solr.war文件已自动解压，删除solr.war文件；
### 4、指定solr home目录，本例home目录指定为/opt/solr-4.10.2/目录下。拷贝solr-4.10.2/example/multicore目录到solr home目录；
### 5、修改solr/WEB-INF/web.xml文件，添加以下内容：
    <env-entry>
       <env-entry-name>solr/home</env-entry-name>
       <env-entry-value>/opt/solr-4.10.2/multicore</env-entry-value>
       <env-entry-type>java.lang.String</env-entry-type>
    </env-entry>
   将<env-entry-value>的值指定为multicore的路径即可
### 6、拷贝solr依赖的jar包。将solr-4.10.2/example/lib/ext目录jar文件拷贝到solr/WEB-INF/lib
### 到此，solr4.10.2的安装配置完成，启动tomcat，打开http://solrserver:8080/solr验证安装是否成功
## 四、常见问题：
### 1、网上有很多solr安装教程提到使用solr-4.10.2/dist/solr-4.10.2.war包进行安装，我这里建议大家使用solr-4.10.2/example/webapps/solr.war。理由是solr官方文档的安装教程中说使用后者安装，其实这两个包中文件都差不多。
### 2、找不到admin-extra.html等文件错误日志提示。将solr-4.10.2/example/solr/collection1/conf目录下的amdin-extra.html、admin-extra.menu-bottom.html、admin-extra.menu-top.html文件拷贝到solr-4.10.2/multicore/core0/conf即可解决。