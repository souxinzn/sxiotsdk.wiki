# Android 初始化
在Application中的onCreate回调函数中加入以下代码
```Java
SXIoTSDK.init(this, "appId123123", "appsecret123123");
SXIoTSDK.setOnStatusChangeListener(new OnSDKStatusChange());
```
其中SXIoTSDK为sdk的主类，引入如下：
```Java
import com.boneylink.sxiotsdk.SXIoTSDK;
```

其中 *OnSDKStatusChange* 为继承 *com.boneylink.sxiotsdk.listener.OnStatusChangeListener* 的类，接口中包含设备状态回调等函数，实例如下：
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

# DataClient 数据客户端
用来获取及保存设备、房间、家庭等相关数据

# DeviceClient 设备客户端
用来调用设备通用接口

# XXXHelper 设备控制工具类
位于*com.boneylink.sxiotsdk.devicehelpers* 
不同的设备可以通过工具类控制设备
## SwitchHelper
用来控制继电器开关类的设备
1. study 继电器学习
在调用此方法后点击继电器开关，可以将继电器开关学习到sdk数据库中
通过DataClient可以获取到设备列表
2. open 继电器开
3. close 继电器关
