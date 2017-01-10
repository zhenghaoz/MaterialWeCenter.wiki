## 目录
>1.1 [数据层](https://github.com/ZhangZhenghao/Material-WeCenter/wiki/1.1-%E6%95%B0%E6%8D%AE%E5%B1%82)

>1.2 [API层](https://github.com/ZhangZhenghao/Material-WeCenter/wiki/1.2-API%E5%B1%82)

## 应用架构

<img src="https://raw.githubusercontent.com/ZhangZhenghao/Material-WeCenter/master/visio/ApplicationLayers.png" width="28%">

## 文件结构
&ensp;Config.java：配置文件，保存论坛的域名地址等基本信息 

&ensp;Client.java：静态方法库，存放封装后的论坛API

&ensp;model：抽象数据文件夹，存放用于实现抽象数据的JavaBean文件

&ensp;controller/activity：存放所有的Activity

&ensp;controller/fragment：存放所有的Fragment

&ensp;controller/adapter：存放RecyclerView所需的Adapter类