> sdk状态回调

# Android 实现示例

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

```Objective-C
```