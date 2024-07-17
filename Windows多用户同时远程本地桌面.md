
## 创建新用户

> 如果已经有其他用户，这一步可以跳过

1. 打开`文件管理器`,右键此电脑，点击管理，打开`计算机管理`界面

![image-20240717201423699](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717201423699.png)

2. 打开`本地用户和组`,右键用户，在右键菜单中选择`新用户`



![image-20240717201827139](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717201827139.png)

3. 创建新用户

   ![image-20240717202047132](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717202047132.png)

4. 添加远程桌面用户，打开`设置`-`系统`-`远程桌面`，点击`选择可远程访问这台电脑的用户`，将刚才新建的用户添加进去

   ![image-20240717202612457](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717202612457.png)

![image-20240717202854562](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717202854562.png)

## 配置本地组策略

1. `Win`+`R` 打开运行窗口,输入`gpedit.msc`，打开`本地组策略编辑器`,依次选择`计算机配置` —>`管理模板`—>`Windows组件`—>`远程桌面服务`—>`连接`

![image-20240717215238741](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717215238741.png)

![image-20240717215505469](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717215505469.png)

![image-20240717215559691](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717215559691.png)

2. 选择以下三项配置进行修改
   1. 配置“允许用户通过使用远程桌面服务进行远程连接”，选择：已启用；
   2. 配置“限制连接的数量”，点击“已启用”，其中“允许的RD最大连接数”可以自己视情况而定；
   3. 配置“将远程桌面服务用户限制到单独的远程桌面服务会话”，选择：已启用；

![image-20240717215930451](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717215930451.png)

![image-20240717220008460](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717220008460.png)

![image-20240717220056018](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717220056018.png)

## 安装`RDPWrap`补丁

下载地址：[[Releases · stascorp/rdpwrap (github.com)](https://github.com/stascorp/rdpwrap/releases)](https://github.com/stascorp/rdpwrap/releases)

解压后包含如下文件，右键`install.bat`后点击`以管理员身份运行`，此时便会自动安装补丁

![image-20240717220845353](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717220845353.png)

安装完成后以管理员身份运行`RDPConf.exe`查看支持情况，如果全绿那接下来的就不用看了（可能性非常低）

![image-20240717221223752](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717221223752.png)

如果显示 `Wrapper state`显示`未安装`或者显示有 `[not supported]`说明补丁的配置文件没有此时电脑对应的版本配置，我们需要下载新的配置文件

最新配置文件下载连接：[[rdpwrap.ini](https://github.com/sebaxakerhtc/rdpwrap.ini/blob/master/rdpwrap.ini)](https://github.com/sebaxakerhtc/rdpwrap.ini/blob/master/rdpwrap.ini)

使用文本编辑器打开 `C:\Program Files\RDP Wrapper\rdpwrap.ini` 文件，将里面的内容替换为上述配置文件的内容

替换完成以后保存文件，此时重新打开`RDPConf.exe`文件就应该是全绿的了

如果仍然有红色错误，则进入上述补丁解压后的文件夹，打开终端，输入如下命令重启服务

```bash
.\RDPWInst.exe -r
```

如果还是不行，则尝试以下重启大法。重启电脑以后再检查。

## 连接本地桌面

如果上述所有操作没有问题的话，此时就可以本地远程连接本地桌面了。

打开`远程桌面连接`,输入本地回环地址，注意不要输入`127.0.0.1`,否则会报如下错误

![image-20240717222701527](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717222701527.png)

输入其他的回环地址如`127.0.0.2`

![image-20240717222533762](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717222533762.png)

输入刚才创建的新用户的用户名和密码，连接到远程客户端

![image-20240717222804490](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717222804490.png)

## 启动游戏

因为安装游戏的用户不是远程连接使用的的用户，所以远程桌面的应用里是没有米哈游启动器和绝区零的，因为我们无法使用直接使用米哈游启动器启动游戏

此时我们需要返回我们当前安装了绝区零的用户桌面，打开米哈游启动器，打开功能条，选择游戏设置

![image-20240717223354670](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717223354670.png)

打开游戏所在目录

![image-20240717223418512](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717223418512.png)

游戏目录下有`ZenlessZoneZero.exe`该程序，复制程序所在路径

![image-20240717223446809](https://hermes981128.oss-cn-shanghai.aliyuncs.com/ImageBed/image-20240717223446809.png)

打开远程桌面的窗口，打开`文件资源管理器`进入到该路径，双击`ZenlessZoneZero.exe`启动即可。

## 启动脚本

远程桌面启动脚本和在本地启动脚本是一样的操作，这里不再赘述

值得注意的是，启动脚本以后不能关闭远程桌面，远程桌面可以最小化，但是不能断开连接，否则可能无法正常运行！