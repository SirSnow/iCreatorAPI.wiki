# **部署**
环境：此版本SDK包为Release版本，适用于iOS7.0及以上系统，适用于iPhone/iPad

1.解压后在iCreatorSDK目录下得到framework及bundle文件

![](http://www.icreator.cn/images/document_ios_01.png)

2.iCreatorSDK.framework为SDK主文件

# **导入工程**
1.示例工程位于iCreatorSDKSampler目录下

![工程目录](http://www.icreator.cn/images/document_ios_03.png)

2.iCreatorSDK.framework导入工程，并且加入需要依赖的CoreGraphics,OpenGLES,CoreFoundation,GLKit框架文件

![file](http://www.icreator.cn/images/document_ios_04.png)

3.修改工程配置

![配置](http://www.icreator.cn/images/document_ios_05.png)

4.在示例工程中使用iCreatorSDK
iCreatorViewController为SDK中提供的，能够进行3D展示的ViewController，使用前需包含头文件

![工程](http://web-10009640.file.myqcloud.com/document_ios_06.png)

初始化,用户可自己设置view的大小，位置iViewController2 = [[iCreatorViewController alloc] init];[iViewController2 initiCreatorWindow:CGRectMake(左上角X位置, 左上角Y位置, 窗口宽度, 窗口高度)]; 
设置网络验证及下载参数[iViewController2 setServerInfo:@"帐号" password:@"密码" meshUUID:@“文件下载udid号"];

![初始化](http://web-10009640.file.myqcloud.com/document_ios_07.png)

测试帐号：帐号:icreator@dev.com密码:www.icreator.cn测试文件udid:d6da8e4327be488f8bd2e144454fac83(冰箱模型）75292c26dfc34fee885be455e001b47b(车前草植物模型）目前冰箱模型支持开门，和打开抽屉

# **交互操作**
1.手指滑动，可以进行旋转查看
2.点击右上角的绿色热点图标(如果该模型有热点信息），进行图文说明的查看
3.双指缩放，放大/缩小模型
4.手指在屏幕上双击，重置模型和视点

# **调试注意事项**
1.模型数据存储在服务器端，初次使用时需要联网下载数据
2.数据下载完成后，可以离线使用
3.目前一个页面上只能添加一个iCreatorViewController，暂不支持显示多个

