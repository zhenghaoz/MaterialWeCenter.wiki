## 服务器端的部署
在使用这个应用之前，需要先在WeCenter的服务器端部署[WeCenterMobile-Api](https://github.com/ifLab/WeCenterMobile-Api)。
## 应用的配置
将应用的源代码下载支本地后，需要一些配置才能使用。
### 配置Config.java
```
// 应用名称
public static String APP_NAME = "精弘论坛";
// 网址
public static String HOST_NAME = "http://bbs.zjut.edu.cn/";
// 文本后缀
public static String FIX = "\"<br><br>————来自精弘论坛安卓客户端\"";
// 每页问题数量
public static int PER_PAGE = 20;
// 设置网络超时时间
public static int TIME_OUT = 600;
// 缓冲大小
public static int MAX_LINE_BUFFER = 1024;
```
### 配置AndroidManifest.xml
