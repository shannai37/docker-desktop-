

### 1.启动功能

在“启用或关闭windows功能”中，勾选`适用于Linux的Windows子系统`和`虚拟机平台（Virtual Machine Platform）` 

### 2.安装wsl

管理员模式打开Power Shell 或者 命令提示符

输入wsl，会提示`"未安装适用于Linux的Windows子系统。可通过运行....来安装  按任意键安装适用于Linux的Winodws子系统"`

**1）我们在终端按任意键就可以安装了**

提示安装完成后

**2）设置 WSL 2为默认版本**

```powershell
wsl --set-default-version 2
```



### 3.安装Ubuntu

去电脑 Microsoft Store里下载一个即可，我下的是 Ubuntu 22.04.5 LTS





### 4.迁移镜像文件到任意盘

在windows下安装Docker Desktop之后，默认是安装在C盘的，默认的镜像文件位置是在C盘下的用户名下的\AppData\Local\Docker\wsl

是非常占用空间的，我们要把镜像导出到其他盘

1）罗列出现在在使用WSL的，在命令窗口执行

```powershell
wsl --list -v
```

命令窗口如下：

```powershell
PS C:\WINDOWS\system32> wsl --list -v
  NAME              STATE           VERSION
* Ubuntu-22.04      Stopped         2
```

2）如果有跟Docker相关的在运行，请先关闭：

```powershell
wsl --shutdown
```

3）查看当前WSL运行情况。使用的命令还是：wsl --list -v。保证所有的STATE都是Stopped的。

```powershell
PS C:\WINDOWS\system32> wsl --list -v
  NAME              STATE           VERSION
* Ubuntu-22.04      Stopped         2
```

4）导出镜像并压缩为tar.注意：导出的路径要提前创建好，不然执行命令会报错的。

```powershell
wsl --export Ubuntu-22.04 导出后存放的文件路径
```

比如我导出的路径为：D:\wsl，所以命令如下

```powershell
wsl --export Ubuntu-22.04 D:\wsl\Ubuntu.tar
```

5）注销原来的docker镜像相关的

```powershell
wsl --unregister 需要注销的
```

所以我需要注销的是

```powershell
wsl --unregister Ubuntu-22.04
```

6）从备份中启动 WSL

参数一：Ubuntu 镜像版本

参数二：新的 WSL 的安装路径

参数三：刚才 WSL 的导入路径

```powershell
wsl --import Ubuntu-22.04 D:\wsl\2204 D:\wsl\Ubuntu.tar
```

### 5.下载安装 Docker Desktop

1）创建你要放Docker Desktop这个的文件夹

2）从官网下载安装包 请对应自己的系统   

Docker Desktop 官网 [Docker Desktop: The #1 Containerization Tool for Developers | Docker](https://www.docker.com/products/docker-desktop/)

3）执行安装命令

将安装包移至一个易于访问的位置，如**E:\Docker Desktop Installer.exe**

运行下面命令，（注意前面要加& ）

```powershell
& "E:\Docker Desktop Installer.exe" install --installation-dir="D:\docker"
```

其中installation-dir为指定的安装目录

ps：installation-dir和Docker Desktop Installer.exe不可以是同一个目录，否则会报错

等待安装完成即可



### 6.汉化 Docker Desktop

1）查看Docker Desktop版本

2） 找到自己 Docker Desktop对应的版本：https://github.com/asxez/DockerDesktop-CN

3）**注意: 自 4.39 版本后, 汉化 Asar 包会跟随 DockerDesktop 安装程序一起发布在 [Releases](https://github.com/asxez/DockerDesktop-CN/releases) 页面**

点击Releases  进去

4）找到对应你Docker Desktop版本下的  .asar后缀文件  我的是[app-Windows-x86.asar](https://github.com/asxez/DockerDesktop-CN/releases/download/4.46.0/app-Windows-x86.asar)

5）将D:\Docker\frontend\resources(这是我的路径，仅供参考，看看你刚刚把Docker Desktop放在哪了，哪里就能找到这个路径)路径下的  app.asar 删除，**将我们刚刚下载的文件改名为app.asar**

6）完成