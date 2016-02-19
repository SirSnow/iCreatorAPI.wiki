# **部署**
1.此版本SDK包为Debug版本，适用于Android4.0 API15及以上系统，适用于Android手机
2.压缩包中包含: SDK，armeabi，和一个实例工程JarImportSample

![](http://www.icreator.cn/images/document_android_01.png)
3.iCreatorSDK.jar为SDK主文件
4.armeabi为所需要的so资源包

# **工程环境配置**
1.示例工程位于JarImportSample目录下
2.实例代码应用的开发平台是为Android Studio1.4
3.导入工程时，请注意配置app下的build.gradle文件

注意配置点如下：
a.buildtools版本是否一致
b.所测试的手机是否低于最低版本，如果想测试更低版本的手机，请更改版本号，并确保AndroidStudio已下载相应版本的AndroidSDK
`
android {
    
    compileSdkVersion 23
    buildToolsVersion "23.0.1"//**注意配适成相应的build-tools

    defaultConfig {
 
        minSdkVersion 15//**so仅支持4.0以上的版本，注意配置
        targetSdkVersion 22   
    }

4.iCreatorSDK.jar和armeabi.so导入AndroidStudio工程中的Libs文件夹，需要分别进行依赖配置

![](http://www.icreator.cn/images/document_android_04.png)

a.armeabi的配置方法：在build.gradle中加入如下的代码

`
sourceSets {
        main {
            jniLibs.srcDirs = ['libs']
        }
    }`

b.icreatorSDK.jar的配置方法：单击右键添加成library
c.配置完成之后，重新rebuild一次工程

5.在manifest.xml中添加如下的权限

`<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.MOUNT_UNMOUNT_FILESYSTEMS" />
<uses-permission android:name="android.permission.INTERNET" />
<activity android:name=".TestActivity" android:label="@string/app_name" android:screenOrientation="portrait">`

# **实例代码**
1、静态生成View的方法：
在layout.xml中进行配置
`<com.example.gululu.icreatorsdksampler.GL2JNIView
android:id="@+id/glview"
android:layout_width="自定义尺寸"
android:layout_height="自定义尺寸"
Account="测试账号 "
Password="测试密码"
UIID="模型号" />`

mView=new GL2JNIView(context, "模型号","测试账号","测试密码");

**请勿加入空格
2、动态生成View的方法：
声明一个GL2JNIView类
//使用自定义控件是，先声明GL2JNIView控件

`private GL2JNIView mView=null;
mView=new GL2JNIView(context, "模型号","测试账号","测试密码");`

**true,24,0这些参数是用来绘制openGL用的，请勿修改

#**注意点**
控件在一个画面上仅可放置一个，另外，推荐使用fragment嵌套控件
测试信息(服务器登陆及下载信息) 
帐号：icreator@dev.com
密码：www.icreator.cn