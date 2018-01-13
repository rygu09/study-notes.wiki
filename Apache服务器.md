## 使用Apache服务器的一些姿势


配置文件 /conf/httpd.conf
```
Define SRVROOT "E:/Apache24"  //引号中换成自己的目录（一级目录），不要包含中文
ServerRoot "${SRVROOT}"

Listen 8080  //80不行就改这个端口
```
cmd右键以管理者身份启动



```
//安装
"E:\Apache24\bin\httpd.exe" -k install -n apache
```

```
//查看8080端口的占用情况
netstat -aon|findstr "8080"

```

```
//删除apache服务
sc delete apache

```

计算机管理-> 服务 中可以看到 apache ，右击可以启动

访问的时候htdocs中html文件


```
http://localhost:8080/1.html //要加端口号！！！
```
