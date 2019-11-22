> 用来获取及保存设备、房间、家庭等相关数据

# 通用设备数据接口

## getDeviceById

> 根据设备ID获取设备信息

### 参数列表
|参数名|类型|说明|
|-|-|-|
|id|long|设备ID|

### 返回值
|类型|说明|
|-|-|
|DeviceInfo|获取到的具体设备信息|
---
## getDevices
> 根据房间ID来获取到对应房间的设备列表，可以区分获取的设备是否是传感器

### 参数列表
|参数名|类型|说明|
|-|-|-|
|roomId|long|房间ID，通过查询对应的房间信息来获取|
|isSensor|boolean|是否是传感器类型|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|
---
## getSensorDevList
> 获取当前家庭的所有传感器设备信息，不区分房间

### 参数列表
|参数名|类型|说明|
|-|-|-|
|-|-|-|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|
---
## getSensorDevList
> 获取当前家庭的所有传感器设备信息，不区分房间

### 参数列表
|参数名|类型|说明|
|-|-|-|
|-|-|-|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|
---
## getDevListByRoomId
> 获取当前房间的所有设备信息，不区分是否传感器

### 参数列表
|参数名|类型|说明|
|-|-|-|
|roomId|long|房间ID，通过查询对应的房间信息来获取|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|
---
## getSwitchSceneDevList
> 获取所有场景开关的设备列表，不区分房间

### 参数列表
|参数名|类型|说明|
|-|-|-|
|-|-|-|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|
---
## getDevListByType
> 获取所有指定类型的设备

### 参数列表
|参数名|类型|说明|
|-|-|-|
|devType|String|设备类型|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|
---
## getDevListByIdList
> 通过设备ID列表来获取对应的设备列表

### 参数列表
|参数名|类型|说明|
|-|-|-|
|devIds|List<Long>|设备ID的列表|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|
---
## getDevicesByZkId
> 根据网关ID来获取网关所关联的设备列表

### 参数列表
|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|
---

# ZigBee红外设备数据接口

## getInfraredDevByGatewayId
> 根据ZigBee红外发射器的设备ID获取关联的红外设备

### 参数列表
|参数名|类型|说明|
|-|-|-|
|deviceId|long|ZigBee红外发射器的设备ID|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|
---
## getInfraredDevByGatewayCode
> 根据ZigBee红外发射器的设备码获取关联的红外设备，ZigBee红外发射器的设备码只有在ZigBee红外发射器学习成功后才能获取到

### 参数列表
|参数名|类型|说明|
|-|-|-|
|deviceCode|String|ZigBee红外发射器的设备码|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|
---
# Wifi红外设备数据接口

## addInfraredGateway2
> 添加Wifi红外网关

### 参数列表
|参数名|类型|说明|
|-|-|-|
|name|String|Wifi红外网关的名称|
|zkId|String|Wifi红外网关所在的网关ID|
|deviceCode|String|Wifi红外网关的设备码|

### 返回值
|类型|说明|
|-|-|
|-|-|
---
## getInfraredGateway2List
> 获取当前家庭的所有WiFi红外网关

### 参数列表
|参数名|类型|说明|
|-|-|-|
|-|-|-|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体WiFi红外网关设备信息列表|
---
## getStudiedInfraredGateway2List
> 获取当前家庭的所有已学习的WiFi红外网关

### 参数列表
|参数名|类型|说明|
|-|-|-|
|-|-|-|

### 返回值
|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体WiFi红外网关设备信息列表|
---
