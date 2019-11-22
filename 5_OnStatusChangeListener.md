- [接口回调函数说明](#%e6%8e%a5%e5%8f%a3%e5%9b%9e%e8%b0%83%e5%87%bd%e6%95%b0%e8%af%b4%e6%98%8e)
  - [handleGatewayStateChange](#handlegatewaystatechange)
  - [onScanedLocalGateway](#onscanedlocalgateway)
  - [onDevsStatusChange](#ondevsstatuschange)
  - [onDevCtrlError](#ondevctrlerror)
- [Android 实现示例](#android-%e5%ae%9e%e7%8e%b0%e7%a4%ba%e4%be%8b)
  - [统一调用](#%e7%bb%9f%e4%b8%80%e8%b0%83%e7%94%a8)
- [iOS 实现示例](#ios-%e5%ae%9e%e7%8e%b0%e7%a4%ba%e4%be%8b)
  - [统一调用](#%e7%bb%9f%e4%b8%80%e8%b0%83%e7%94%a8-1)
  - [不同页面状态监听](#%e4%b8%8d%e5%90%8c%e9%a1%b5%e9%9d%a2%e7%8a%b6%e6%80%81%e7%9b%91%e5%90%ac)

> sdk状态回调

# 接口回调函数说明

## handleGatewayStateChange
> 网关状态变更回调

- 参数列表

|参数名|Android参数类型|iOS参数类型|参数说明|
|-|-|-|-|
|cacheGateway|CacheGateway|CacheGateway*|在状态变化后SDK会第一时间缓存网关状态，这里返回的是最新缓存的网关状态|

## onScanedLocalGateway
> 内网扫描网关时返回内网网关列表

- 参数列表

|参数名|Android参数类型|iOS参数类型|参数说明|
|-|-|-|-|
|list|List\<GatewayInfo\>|NSArray\<GatewayInfo*\>*|扫描到的网关列表|

## onDevsStatusChange
> 设备状态改变回调，在控制完设备后不同设备会对应不同的状态键值对，详细见[设备状态说明](设备状态)

- 参数列表

|参数名|Android参数类型|iOS参数类型|参数说明|
|-|-|-|-|
|list|List\<DeviceInfo\>|NSArray\<DeviceInfo*\>*|状态变化的设备列表
|params|LongSparseArray\<Map\<String, Object\>\>|NSDictionary\<NSNumber *,NSDictionary\<NSString *,id\> *\>*|状态变化的具体内容，以设备的*device_id*来索引到对应的状态Map|

## onDevCtrlError
> 设备控制出现异常时回调

- 参数列表

|参数名|Android参数类型|iOS参数类型|参数说明|
|-|-|-|-|
|deviceInfo|DeviceInfo|DeviceInfo*|控制出现错误对应设备的信息|
|resultCode|String|NSString*|返回的对应错误码|
|resultMsg|String|NSString*|返回的对应错误信息|

# Android 实现示例

## 统一调用

推荐使用EventBus管理状态通知，示例如下

```Java
public class OnSDKStatusChange implements OnStatusChangeListener {

    private static final String TAG = OnSDKStatusChange.class.getSimpleName();

    @Override
    public void handleGatewayStateChange(CacheGateway cacheGateway) {
        if (cacheGateway.isOnLine()) {
            DeviceClient.queryDeviceStatusByZkIdInRoom(cacheGateway.getDid(), RoomUtil.getCurrentRoomId());
        }
        //网关状态变化
    }

    @Override
    public void onScanedLocalGateway(List<GateWayInfo> list) {
        if (list != null && list.size() > 0) {

            List<GateWayInfo> savedGatewayList = DataClient.getGatewayData();
            List<String> savedGatewayIdList = new ArrayList<>();
            for (GateWayInfo gateWayInfo: savedGatewayList) {
                savedGatewayIdList.add(gateWayInfo.getZkId());
            }

            List<String> gatewayIdList = new ArrayList<>();
            for (GateWayInfo gateWayInfo: list) {
                if (!savedGatewayIdList.contains(gateWayInfo.getZkId())) {
                    gatewayIdList.add(gateWayInfo.getZkId());
                }
            }

            if (gatewayIdList.size() > 0) {
                //找到新网关
            } else {
                //找不到新网关
            }
        } else {
            //找不到网关
        }
    }

    @Override
    public void onDevsStatusChange(List<DeviceInfo> list, LongSparseArray<Map<String, Object>> params) {
        //设备状态改变
    }

    @Override
    public void onDevCtrlError(DeviceInfo deviceInfo, String resultCode, String resultMsg) {
        //设备控制异常
    }
}
```

# iOS 实现示例

## 统一调用

可通过统一调用，并结合广播来管理状态，示例如下

- SXControlLogicCenter.h
```Objective-C
@interface SXControlLogicCenter : NSObject <OnStatusChangeListener>

+ (instancetype)sharedInstance;

@end
```

- SXControlLogicCenter.m
```Objective-C
@implementation SXControlLogicCenter

+ (instancetype)sharedInstance {
    static SXControlLogicCenter *control = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        control = SXControlLogicCenter.new;
    });
    return control;
}

- (void)handleGatewayStateChange:(CacheGateway *)cacheGateway {
    NSLog(@"==linxin==网关状态改变：%@", cacheGateway);
}

- (void)onDevStatusChange:(DeviceInfo *)deviceInfo params:(NSDictionary<NSString *,id> *)params {
    NSLog(@"设备状态改变了：%@，带了参数：%@", deviceInfo, params);
}

- (void)onDevsStatusChange:(NSArray<DeviceInfo *> *)deviceInfoList params:(NSDictionary<NSNumber *,NSDictionary<NSString *,id> *> *)params {
    NSLog(@"设备列表状态改变了：%@，带了参数：%@", deviceInfoList, params);
}

- (void)onScanedLocalGateway:(NSArray<GateWayInfo *> *)gateWayInfos {
    if (gateWayInfos != nil && gateWayInfos.count > 0) {
        NSLog(@"找到内网网关了");
        [DataClient addGatewayInfo:gateWayInfos];
    } else {
        NSLog(@"没找到内网网关");
    }
}

- (void)onDevCtrlError:(DeviceInfo *)deviceInfo code:(NSString *)resultCode msg:(NSString *)resultMsg {
    NSLog(@"设备控制异常，错误代码：%@，错误信息：%@", resultCode, resultMsg);
}

@end
```

## 不同页面状态监听

也可以通过不同页面的 *ViewController* 实现 *OnStatusChangeListener* 协议来接收SDK设备状态变化

- 在 *ViewController* 实现 *OnStatusChangeListener* 协议
- 在 *ViewController* 的viewWillAppear中调用回调注入，示例如下：
```Objective-C
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    
    [SXIoTSDK setOnStatusChangeListener:self];
    
    //...
}
```