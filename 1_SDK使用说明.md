# Android 初始化
在Application中的onCreate回调函数中加入以下代码
```Java
SXIoTSDK.init(this, "appId", "appsecret");
SXIoTSDK.setOnStatusChangeListener(new OnSDKStatusChange());
```
其中SXIoTSDK为sdk的主类，引入如下：
```Java
import com.boneylink.sxiotsdk.SXIoTSDK;
```
*OnSDKStatusChange* 为继承 *com.boneylink.sxiotsdk.listener.OnStatusChangeListener* 的类，接口中包含SDK状态回调等函数，具体实现查看 [OnStatusChangeListener](5_OnStatusChangeListener)

# iOS 初始化
在AppDelegate的*application*中添加以下代码
```Objective-C
[SXIoTSDK initial:@"appId" appSecret:@"appsecret" callback:^(int code) {}];
[SXIoTSDK setOnStatusChangeListener:[SXControlLogicCenter sharedInstance]];
```
其中SXIoTSDK为sdk的主类，引入如下：
```Objective-C
#import "SXIoTSDK.h"
```
* SXControlLogicCenter* 为实现 *OnStatusChangeListener* 协议的单例类，协议中包含SDK状态回调等函数，具体实现查看 [OnStatusChangeListener](5_OnStatusChangeListener)

# 更多调用

- [DataClient 数据客户端](2_DataClient-数据客户端) 用来获取及保存设备、房间、家庭等相关数据

- [DeviceClient 设备客户端](3_DeviceClient-设备客户端) 用来调用设备通用接口

- [XXXHelper 设备控制工具类](4_XXXHelper-设备控制工具类) 不同的设备可以通过工具类控制设备