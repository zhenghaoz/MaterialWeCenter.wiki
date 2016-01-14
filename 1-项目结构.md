## 应用架构
![应用架构](http://7xnxws.com1.z0.glb.clouddn.com/Structure.png)
## 文件结构
&ensp;Config.java：配置文件，保存论坛的域名地址等基本信息 

&ensp;Client.java：静态方法库，存放封装后的论坛API

&ensp;model：抽象数据文件夹，存放用于实现抽象数据的JavaBean文件

&ensp;controller/activity：存放所有的Activity

&ensp;controller/fragment：存放所有的Fragment

&ensp;controller/adapter：存放RecyclerView所需的Adapter类