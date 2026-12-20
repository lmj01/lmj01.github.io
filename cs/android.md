# Android 


<details>
<summary>country code</summary>


</details>

<details>
<summary>ADB(Android Debug Bridge)</summary>

adb 本身就包含了服务器功能，因此要启用，需要设备的授权，这步是很重要的，本质就是把文件推送到设备上去的过程，当然远不止这些更新程序的功能

- [Mac](https://dl.google.com/android/repository/platform-tools-latest-darwin.zip)
- [Linux](https://dl.google.com/android/repository/platform-tools-latest-linux.zip)
- [Windows](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)

```shell
adb devices # 查看设备
adb devices -l # 设备详细信息
adb -s <device-serilize> <other-cmd> # 多设备时指定模板
adb -s emulator-5554 install app.apk # 
adb install -r apk-path # 按照指定版本
-d # 允许版本降级，安装比当前版本号低的APK
-g # 自动授权应用清单中的神明的所有权限
adb install -d -r apk-path # 安装Midas的更新包

adb kill-server
adb start-server
adb devices # 查看设备,设备需要设置才行，
# 第一步，需要开启开发者选项， 
# 第二步，开启USB调试并授权
```

脚本执行的代码
```bat 

```

</details>

<details>
<summary>  </summary>


</details>
