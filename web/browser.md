# Browser

浏览器的两大核心是
- 渲染引擎，即内核，负责对网页语法的解释并渲染成网页内容、排版等
- JS引擎，是执行在一个线程里，不像其他语言那样多线程并可阻塞主线程，而是通过事件机制来解决。
- JS线程、工作线程、渲染线程之间的通信机制叫做事件循环EventLoop，其一是Call Stack宏任务，其一是Task Queue微任务，其执行流程是：
    - 工作线程完成异步任务，会把消息（注册时的回调函数）推到Task Queue中
    - 当Call Stack为空时，主线程从Task Queue取消息放入Call Stack来执行
    - 主线程一直重复前两步的逻辑直到消息队列为空

[WebKit is the web browser engine used by Safari, Mail, App Store, and many other apps on macOS, iOS, and Linux. ](https://webkit.org/)发展一个分支，支撑了现代浏览器的大部分功能，
chrome是Webkit的分支发展的，后来由于沙箱设计上产生冲突，逐渐发展成了Blink内核，脱离了Webkit。


## 认证与登录

CAS(Central Authentication Service)旨在为Web应用系统提供一种可靠的单点登录解决方法，属于Web SSO

SSO(Single Sign-On)是服务于企业业务整合的解决方案之一，SSO使得多个应用系统中，用户只需要登录一次，
就可以访问所有互相信任的应用系统。

<details>
<summary> 缓存</summary>

浏览器会保存页面的特定的资源在硬盘上，

- images：picture，background，logos
- css
- html
- javascript

### 缓存位置

- Service Worker， 是运行在浏览器背后的独立线程，
- Memory Cache，资源缓存在内存中使用preloader技术，是优化页面的常见手段
- Disk Cache
- Push Cache

### 表单缓存
```javascript
document.yourFormName.reset();
```

### 资源缓存

#### 手动
对浏览器进行清除缓存

#### meta方法
```html
<meta http-equiv="pragma" content="no-cache">
<meta http-equiv="Cache-Control" content="no-cache, must-revalidate">
<meta http-equiv="expires" content="0">
```

#### 强制请求
资源文件后面添加一个随机参数，每次请求都不一样了，保证资源的最新
```html
<link rel='stylesheet' type='text/css' href='/css/file.css?t=222'>
<script src='/js/file.js?random=111'></script>
<div style='background:url(/path/resource/file.png?222'></div>
```

### 参考

- [深入理解浏览器缓存](https://www.jianshu.com/p/54cc04190252)
- [HTTP/2 push is tougher than I thought](https://jakearchibald.com/2017/h2-push-tougher-than-i-thought/)

</details>


<details>
<summary>ladybird</summary>

[Ladybird](https://ladybird.org/) 是一个全新的浏览器

</details>


<details>
<summary>firefox</summary>
## [firefox](https://www.firefox.com/en-US/)

- [firefox nightly](https://ftp.mozilla.org/pub/firefox/nightly/)

打开页面的服务
about:serviceworkers
about:config

### 清除
firefox在url那栏最左边有一个图标可以点击清空当前网站的缓存。特别是MSW

</details>

<details>
<summary> Chrome</summary>

[chrome](https://www.google.com/chrome/) [chrome cn]()

chrome://apps
chrome://flags
chrome://settings/payments
chrome://settings/autofill # 自动填充设置关闭，讨厌每次都提示要输入PIN密码
chrome://password-manager/settings
chrome://version # 可以查看启动时的命令与带参

[Chrome Devtools](https://developers.google.com/web/tools/chrome-devtools/open)

### waterfall
在console的Network中，waterfall可以直观来分析web页面加载的体验
1. 减少资源加载时间，瀑布图的宽度越窄越快
2. 减少请求数量，瀑布图高度越矮越好
3. 优化资源请求顺序，绿色部分是开始渲染页面

### network 

默认调整页面后，console会被清空，勾选**Preserve log**就可以保留

Online可以设置网速

![network throttling](./images/chrome-network-throttling.png)

chrome自带了har保存和导入功能，这个非常有用的是可以用来分析代码，比如逆向浏览器的实现功能非常有用的。
当然用来调试自己的代码逻辑也是非常有用的。

### CEF

Chromium Embedded Framework(CEF)是一个框架，用于在其他应用程序中嵌入基于Chromium的浏览器。
嵌入式Chromium框架(简称CEF)，是一个基于Google Chromium的Webbrowser控件，支持用户插件，协议，JavaScript对象以及JavaScript扩展

- [CEF开发总结](https://www.pressc.cn/1042.html)

### 清除

### CDP
[Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)


</details>

## 插件

- [ Next-gen framework for developing web extensions. ](https://github.com/wxt-dev/wxt)
    - [Read Frog - Open Source Immersive Translate | 🐸 陪读蛙 - 开源沉浸式翻译 ](https://github.com/mengxi-ream/read-frog)

## 参考

- [CAS实现SSO](http://www.coin163.com/java/cas/cas.html)

<details>
<summary> 搜索技巧</summary>

指定站点
xx site:http://jianshu.com
指定文件
xx filetype:pdf
不搜索指定域名
xx -csdn.net

## google-UDM

udm 全称是 “Universal Display Mode”（通用显示模式），是 Google 较新的参数，用来控制搜索结果以哪种类型呈现。当你在搜索时点击了 “图片” 标签，Google 就会在网址里加上 &udm=2

可以制作一个页面来包含Google的搜索内容

- [Every Google &udm=? in the world](https://serpapi.com/blog/every-google-udm-in-the-world/)

</details>
