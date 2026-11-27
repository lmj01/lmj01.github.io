# window

<details>
<summary>网络命令</summary>

```shell
# 清除DNS缓存
ipconfig /flushdns
# 重置网络栈
netsh winsock reset  
netsh int ip reset 
```
</details>

<details>
<summary>bat</summary>

- copy
- echo %path%

### 环境变量
环境变量设置，这样只能在CMD窗口有效，永久有效的有两种方法：一是注册表，二是系统变量
- set                              // 查看所有
- set 变量名=变量内容               // 赋值
- set 变量名=                      // 置空
- set 变量名=%变量名%;变量内容      // 如set path=%path%;d:\nmake.exe

- [chcp](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/chcp) 更新语言代码
- netstat -ano | findstr 3000 查看端口是否被占
- tasklist
- taskkill /f /t /im 9340
- taskkill /IM "xxx.exe" /F
- wmic process where ProcessId=1024 get ParentProcessId 获取父进程ID
- wmic process where name="xxx.exe" call terminate

### bat
- echo %XXX-path% 打印环境变量
- netstat -aon | findstr "9090" 查看端口号
- tasklist | findstr "pid" 查看进程
- tasklist /fi "imagename eq nginx.exe"
- taskkill /T /F /PID pid 终止进程pid
- ip addr
- ip addr show eth0 | grep 'inet\b' | awk '{print $2}' | cut -d/ -f1

#### 不能ping
之前设置npm的淘宝镜像后，很多地方被改动了，查看resolv.con文件时是乱码，
删除文件后重新设置如下字段就可以ping了。
vim /etc/resolv.conf
```shell
nameserver 8.8.8.8
nameserver 114.114.114.114
```


### [7z](https://www.7-zip.org/)
- [doc command line](https://documentation.help/7-Zip/index4.htm)
```shell
7z.exe a -tzip auth.zip auth.json # 压缩
7z.exe e auth.zip # 解压 默认当前目录
```
</details>


<details>
<summary>PowerShell</summary>

- [什么是 PowerShell？](https://learn.microsoft.com/zh-cn/powershell/scripting/overview?view=powershell-7.4)
- [PowerShell 文档](https://learn.microsoft.com/zh-cn/powershell/)


```shell
# 默认关闭
# get-executionpolicy -list
# set-executionpolicy remotesigned 设置
# set-executionpolicy Undefine 删除

# 拷贝目录，递归 src目录不需要/，dst目录有没有/都不影响
# /W 等待确认
# /u 从仅存在于目标上的源复制文件
# /s 复制目录和子目录，除非它们是空的。
# /y 禁止提示你确认覆盖现有目标文件。
# /exclude:FileName1[+[FileName2]][+[FileName3]( )] 排除指定文件，文件中列出了文件名，或字符串与复制文件的绝对路径存在匹配时，排除
# /q 不显示
xcopy src dst /W /u /s /y 

# 搜索
Selet-String -Path "F:\ss" -Pattern "error" -CaseSensitive:$false -Recurse
# /s 递归子目录 /i 不区分大小写
findstr /s /i "include" *.cpp

# 进程
Get-Process -Name sb* # 获取进程名
Get-Process -Name sb* | Stop-Process
Stop-Process -Name t*,e* -Confirm

# 语言
chcp 65001 #更改gbk为utf-8语言

# Dev-tools  winget这个工具来按照
winget source list # 查看当前的source
winget search WindowsSDK
winget install Microsoft.WindowsSDK.10.0.28000
winget search BuildTools
winget install Microsoft.VisualStudio.2022.BuildTools # 安装时注意网络，不能开启系统VPN
winget install Microsoft.VisualStudio.2022.BuildTools --source winget # 
```
### powershell
拷贝目录到另一个目录
xcopy /s /e /h /i /y .\third\snippet\ .\third2\snippet\

### ssh

window上可以直接sshLinux下，在家里的局域网测试成功
```shell
ssh name@ip // 登录后会让你输入密码
```
</details>


<details>
<summary>wsl</summary>


安装
```shell
wsl --update --pre-release
wsl --list --online
wsl -l -v
wsl -d Name
wsl --set-default Name
# 安装好后，从C盘移除到非C中去
wsl --export Name exportPathFile.tar 导出
wsl --unregister Name 移除
wsl --import Name installPath exportPathFile.tar 导入
wsl --manage Name --set-default-user meijie 设置默认登录用户，特别是导入后需要设置一下
wsl --install -d Ubuntu-24.04 --location D:\WSL\Ubuntu # 直接安装在其他地方
wsl --manage Name --move h:\wsl\ubuntu # 移动到新的盘中
```

```shell
wslconfig /list
wsl --list -o # 查看支持的系统
wsl --shutdown
# 升级
vi /etc/update-manager/release-upgrades # 确保Prompt为LTS
sudo apt-get update
sudo apt-get upgrade
sudo do-release-upgrade -d # 出错可强制更新 sudo apt-get dist-upgrade
exit
wsl --terminate Ubuntu
cat /etc/*release*
# 安装完Ubuntu后，提示升级
sudo apt update
sudo apt upgrade
sudo dpkg-reconfigure locales 配置其他字体
```

## 端口

```shell
# 要在powershell中执行
wsl hostname -I # 获取wsl的ip地址 可能有多个，只需要找到对应的那个
# 端口转发规则
netsh interface portproxy add v4tov4 listenport=2283 listenaddress=0.0.0.0 connectport=2283 connectaddress=172.xx.xx.xx
# 查看那个端口
netsh interface portproxy show v4tov4
# 防火墙放开
New-NetFireWallRule -DisplayName 'Immich WSL 2283' -Direction Inbound -LocalPort 2283 -Action Allow -Protocol TCP
```

## 磁盘

WSL 2 是通过一个虚拟硬盘文件（ext4.vhdx）来存储所有 Linux 文件的， 这个虚拟硬盘的默认最大容量是 1TB。你可以把它理解为一个“最大可用空间”的承诺，它本身不直接占用那么多物理空间。

这个 ext4.vhdx 文件是动态增长的。它会随着你往 WSL 里（比如安装软件、存放 Immich 照片数据）写入数据而变大，但当你删除了文件，它不会自动缩小，这就是为什么你明明删了东西，Windows 上的磁盘空间却没释放

### 扩容

```shell
# 先关闭
wsl.exe --shutdown
wsl -l # 查看对应的distribution-name 
# 扩容
wsl --manage <distribution-name> --resize <new-size>
wsl --manage <distribution-name> --move d:\xx\xxName
wsl --manage --set-sparse, -s <true|false> # 将发行版的 vhdx 设置为稀疏，从而允许自动回收磁盘空间, 可能会损坏数据
# 压缩文件
# 以管理员身份打开 PowerShell，依次输入以下命令
diskpart
select vdisk file="<你的ext4.vhdx文件完整路径>"
attach vdisk readonly
compact vdisk
detach vdisk
exit
```

## 参考

- [WSL文档](https://docs.microsoft.com/zh-cn/windows/wsl/)


</details>


<details>
<summary>磁盘C的空间减少</summary>

### vscode


```shell
# vscode
# 在vscode的快捷方式属性中添加一行代码, 在任务栏也是可以添加快捷方式的属性的，最简单的就是创建桌面的快捷方式。
F:\IDE\VSCode-win32-x64-1.107.0\Code.exe --user-data-dir "D:\VSCodeData"

# chrome
# 注意这里与chrome不一样的
D:\PortableApps\GoogleChromePortable64\App\Chrome-bin\chrome.exe --user-data-dir="d:\ChromeUserData"
```

### 把虚拟内存pagefile.sys从C盘移动到其他磁盘

- win+R 输入 systempropertiesadvanced
- 选择 性能=》设置
- 选择 高级=》虚拟内存 =》更改
- 取消自动管理所有驱动器，必须取消，否则更改不了
- 选中C盘，选无分页文件，点击设置按钮 必须点击
- 选中D盘，选中系统管理大小，点击设置按钮 必须的
- 一路确定保存后，就重启电脑。

### 休眠
hierfil.sys 占用
```cmd
powercfg /h off 关闭休眠
powercfg /h on 启用休眠和快速启动
powercfg /h /type reduced 缩小体积
```

</details>
