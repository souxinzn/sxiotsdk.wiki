- [接口说明](#%e6%8e%a5%e5%8f%a3%e8%af%b4%e6%98%8e)
  - [getModelByDeviceType 根据设备类型获取ModelType](#getmodelbydevicetype-%e6%a0%b9%e6%8d%ae%e8%ae%be%e5%a4%87%e7%b1%bb%e5%9e%8b%e8%8e%b7%e5%8f%96modeltype)
  - [getGatewayStatCache 获取本地缓存的网关状态](#getgatewaystatcache-%e8%8e%b7%e5%8f%96%e6%9c%ac%e5%9c%b0%e7%bc%93%e5%ad%98%e7%9a%84%e7%bd%91%e5%85%b3%e7%8a%b6%e6%80%81)
  - [cacheDevStat 缓存设备状态](#cachedevstat-%e7%bc%93%e5%ad%98%e8%ae%be%e5%a4%87%e7%8a%b6%e6%80%81)
  - [downloadProfilesByZkId 根据网关ID从服务器下载配置信息](#downloadprofilesbyzkid-%e6%a0%b9%e6%8d%ae%e7%bd%91%e5%85%b3id%e4%bb%8e%e6%9c%8d%e5%8a%a1%e5%99%a8%e4%b8%8b%e8%bd%bd%e9%85%8d%e7%bd%ae%e4%bf%a1%e6%81%af)
  - [queryDeviceStatus 主动查询设备状态](#querydevicestatus-%e4%b8%bb%e5%8a%a8%e6%9f%a5%e8%af%a2%e8%ae%be%e5%a4%87%e7%8a%b6%e6%80%81)
  - [queryDeviceStatusByDevList 主动查询设备列表的所有状态](#querydevicestatusbydevlist-%e4%b8%bb%e5%8a%a8%e6%9f%a5%e8%af%a2%e8%ae%be%e5%a4%87%e5%88%97%e8%a1%a8%e7%9a%84%e6%89%80%e6%9c%89%e7%8a%b6%e6%80%81)
  - [queryDeviceStatusByRoomId 根据房间ID主动查询房间内设备列表的所有状态](#querydevicestatusbyroomid-%e6%a0%b9%e6%8d%ae%e6%88%bf%e9%97%b4id%e4%b8%bb%e5%8a%a8%e6%9f%a5%e8%af%a2%e6%88%bf%e9%97%b4%e5%86%85%e8%ae%be%e5%a4%87%e5%88%97%e8%a1%a8%e7%9a%84%e6%89%80%e6%9c%89%e7%8a%b6%e6%80%81)
  - [queryDeviceStatusByZkIdInRoom 根据房间ID和网关ID主动查询房间内特定网关的设备列表所有状态](#querydevicestatusbyzkidinroom-%e6%a0%b9%e6%8d%ae%e6%88%bf%e9%97%b4id%e5%92%8c%e7%bd%91%e5%85%b3id%e4%b8%bb%e5%8a%a8%e6%9f%a5%e8%af%a2%e6%88%bf%e9%97%b4%e5%86%85%e7%89%b9%e5%ae%9a%e7%bd%91%e5%85%b3%e7%9a%84%e8%ae%be%e5%a4%87%e5%88%97%e8%a1%a8%e6%89%80%e6%9c%89%e7%8a%b6%e6%80%81)
  - [connectGateway 主动连接对应网关](#connectgateway-%e4%b8%bb%e5%8a%a8%e8%bf%9e%e6%8e%a5%e5%af%b9%e5%ba%94%e7%bd%91%e5%85%b3)
  - [connectGateways 主动连接对应网关列表](#connectgateways-%e4%b8%bb%e5%8a%a8%e8%bf%9e%e6%8e%a5%e5%af%b9%e5%ba%94%e7%bd%91%e5%85%b3%e5%88%97%e8%a1%a8)
  - [getStatusCacheById 根据设备ID获取对应的设备状态](#getstatuscachebyid-%e6%a0%b9%e6%8d%ae%e8%ae%be%e5%a4%87id%e8%8e%b7%e5%8f%96%e5%af%b9%e5%ba%94%e7%9a%84%e8%ae%be%e5%a4%87%e7%8a%b6%e6%80%81)
  - [onNetStatChange 响应网络状态变化](#onnetstatchange-%e5%93%8d%e5%ba%94%e7%bd%91%e7%bb%9c%e7%8a%b6%e6%80%81%e5%8f%98%e5%8c%96)
  - [searchGatewayLocal 搜索内网网关](#searchgatewaylocal-%e6%90%9c%e7%b4%a2%e5%86%85%e7%bd%91%e7%bd%91%e5%85%b3)
  - [checkGatewayPass 检查网关的密码是否有效](#checkgatewaypass-%e6%a3%80%e6%9f%a5%e7%bd%91%e5%85%b3%e7%9a%84%e5%af%86%e7%a0%81%e6%98%af%e5%90%a6%e6%9c%89%e6%95%88)
  - [localConnectGateway 主动连接网关](#localconnectgateway-%e4%b8%bb%e5%8a%a8%e8%bf%9e%e6%8e%a5%e7%bd%91%e5%85%b3)
  - [connectGatewayById 主动连接网关并检查网关密码](#connectgatewaybyid-%e4%b8%bb%e5%8a%a8%e8%bf%9e%e6%8e%a5%e7%bd%91%e5%85%b3%e5%b9%b6%e6%a3%80%e6%9f%a5%e7%bd%91%e5%85%b3%e5%af%86%e7%a0%81)
  - [getFunDeviceCache 获取摄像头缓存的状态](#getfundevicecache-%e8%8e%b7%e5%8f%96%e6%91%84%e5%83%8f%e5%a4%b4%e7%bc%93%e5%ad%98%e7%9a%84%e7%8a%b6%e6%80%81)
  - [triggerRefreshFunDevCache 触发主动查询并刷新摄像头状态](#triggerrefreshfundevcache-%e8%a7%a6%e5%8f%91%e4%b8%bb%e5%8a%a8%e6%9f%a5%e8%af%a2%e5%b9%b6%e5%88%b7%e6%96%b0%e6%91%84%e5%83%8f%e5%a4%b4%e7%8a%b6%e6%80%81)
  - [wifiDeviceConnect 连接WIFI设备AP](#wifideviceconnect-%e8%bf%9e%e6%8e%a5wifi%e8%ae%be%e5%a4%87ap)
  - [wifiDeviceJoinNet WiFi设备配网](#wifidevicejoinnet-wifi%e8%ae%be%e5%a4%87%e9%85%8d%e7%bd%91)
  - [removeStudyStatus 清空设备学习状态](#removestudystatus-%e6%b8%85%e7%a9%ba%e8%ae%be%e5%a4%87%e5%ad%a6%e4%b9%a0%e7%8a%b6%e6%80%81)
  - [removeDevice 在设备层删除设备](#removedevice-%e5%9c%a8%e8%ae%be%e5%a4%87%e5%b1%82%e5%88%a0%e9%99%a4%e8%ae%be%e5%a4%87)
  - [createAndAddDevByCateDev 根据设备分类添加设备](#createandadddevbycatedev-%e6%a0%b9%e6%8d%ae%e8%ae%be%e5%a4%87%e5%88%86%e7%b1%bb%e6%b7%bb%e5%8a%a0%e8%ae%be%e5%a4%87)
  - [enabledGateway 设置网关的可用状态](#enabledgateway-%e8%ae%be%e7%bd%ae%e7%bd%91%e5%85%b3%e7%9a%84%e5%8f%af%e7%94%a8%e7%8a%b6%e6%80%81)

> 用来调用设备通用接口

# 接口说明

## getModelByDeviceType 根据设备类型获取ModelType
> 根据设备类型获取ModelType，详细设备类型以及其映射的ModelType请参考[设备类型及ModelType映射](6_设备类型及ModelType映射)

- 参数列表

|参数名|类型|说明|
|-|-|-|
|deviceType|String|设备类型|

- 返回值

|类型|说明|
|-|-|
|String|获取到的对应ModelType|

---
## getGatewayStatCache 获取本地缓存的网关状态
> 获取本地缓存的网关状态，包括是否内外网连接、是否在线等信息

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|

- 返回值

|类型|说明|
|-|-|
|CacheGateway|本地缓存的具体网关信息|

---
## cacheDevStat 缓存设备状态
> 缓存设备状态

- 参数列表

|参数名|类型|说明|
|-|-|-|
|deviceInfo|DeviceInfo|设备信息|
|param|Map<String, Object>|设备状态|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## downloadProfilesByZkId 根据网关ID从服务器下载配置信息
> 根据网关ID从服务器下载配置信息，配置内容包括房间以及房间内的相关设备

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|
|pass|String|网关密码|
|callback|OnDataLoadedListener<String>|配置下载完成后的回调函数|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## queryDeviceStatus 主动查询设备状态
> 主动查询设备状态，查询到状态后会通过[OnStatusChangeListener](5_OnStatusChangeListener)回调

- 参数列表

|参数名|类型|说明|
|-|-|-|
|deviceInfo|DeviceInfo|需要查询状态的设备信息|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## queryDeviceStatusByDevList 主动查询设备列表的所有状态
> 主动查询设备列表的所有状态，查询到状态后会通过[OnStatusChangeListener](5_OnStatusChangeListener)回调

- 参数列表

|参数名|类型|说明|
|-|-|-|
|deviceInfoList|List<DeviceInfo>|需要查询状态的设备信息列表|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## queryDeviceStatusByRoomId 根据房间ID主动查询房间内设备列表的所有状态
> 根据房间ID主动查询房间内设备列表的所有状态，查询到状态后会通过[OnStatusChangeListener](5_OnStatusChangeListener)回调

- 参数列表

|参数名|类型|说明|
|-|-|-|
|roomId|long|房间ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## queryDeviceStatusByZkIdInRoom 根据房间ID和网关ID主动查询房间内特定网关的设备列表所有状态
> 根据房间ID和网关ID主动查询房间内特定网关的设备列表所有状态，查询到状态后会通过[OnStatusChangeListener](5_OnStatusChangeListener)回调

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|
|roomId|long|房间ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## connectGateway 主动连接对应网关
> 主动连接对应网关

- 参数列表

|参数名|类型|说明|
|-|-|-|
|gatewayInfo|GateWayInfo|需要连接的具体网关信息|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## connectGateways 主动连接对应网关列表
> 主动连接对应网关列表 

- 参数列表

|参数名|类型|说明|
|-|-|-|
|gatewayInfos|List<GateWayInfo>|需要连接的具体网关列表|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## getStatusCacheById 根据设备ID获取对应的设备状态
> 根据设备ID获取对应的设备状态

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|Map<String, Object>|获取到的具体状态信息，不同设备的状态信息参考[设备状态参考](7_设备状态参考)|

---
## onNetStatChange 响应网络状态变化
> 响应网络状态变化，在移动设备网络状态变化时调用此接口，SDK会根据当前的网络状态调整网关连接及通信

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## searchGatewayLocal 搜索内网网关
> 搜索内网网关，需要确保移动设备和网关处于同一网段，搜索到网关后会回调[OnStatusChangeListener](5_OnStatusChangeListener)

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## checkGatewayPass 检查网关的密码是否有效
> 检查网关的密码是否有效

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|
|zkPass|String|网关密码|
|onDataLoadedListener|OnDataLoadedListener<SDKResult<GateWayInfo>>|登陆结果会通过回调函数返回|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## localConnectGateway 主动连接网关
> 主动连接网关，在设备未保存到数据库前调用，用来检验本地内网是否存在对应的网关

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|
|onDataLoadedListener|OnDataLoadedListener<SDKResult<GateWayInfo>>|连接后的结果通过回调函数返回|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## connectGatewayById 主动连接网关并检查网关密码
> 主动连接网关并检查网关密码，相当于在调用[localConnectGateway](#localConnectGateway-主动连接网关)前检查网关密码

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|
|zkPass|String|网关密码|
|onDataLoadedListener|OnDataLoadedListener<SDKResult<GateWayInfo>>|连接后的结果通过回调函数返回|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## getFunDeviceCache 获取摄像头缓存的状态
> 获取摄像头缓存的状态

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|Map<String, FunDevice>|根据摄像头ID，来索引具体的状态信息|

---
## triggerRefreshFunDevCache 触发主动查询并刷新摄像头状态
> 触发主动查询并刷新摄像头状态

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## wifiDeviceConnect 连接WIFI设备AP
> 连接WIFI设备AP

- 参数列表

|参数名|类型|说明|
|-|-|-|
|ssid|String|WiFi设备的AP名称|
|password|String|WiFi设备的AP密码|
|onWifiConnectListener|OnConnectCompleteListener|WiFi连接成功或失败回调|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## wifiDeviceJoinNet WiFi设备配网
> WiFi设备配网

- 参数列表

|参数名|类型|说明|
|-|-|-|
|sendSsid|String|配网的WiFi名称|
|sendPassword|String|配网的WiFi密码|
|onWifiDeviceJoinNetCompleteListener|OnWifiDeviceJoinNetCompleteListener|WiFi配网成功或失败回调|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## removeStudyStatus 清空设备学习状态
> 清空设备学习状态，可适用于红外遥控器及一般设备

- 参数列表

|参数名|类型|说明|
|-|-|-|
|deviceId|long|需要被清空学习状态的设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## removeDevice 在设备层删除设备
> 在设备层删除设备，可用于包括红外遥控器等特殊设备的所有设备，删除设备是会将设备关联的相关操作清除

- 参数列表

|参数名|类型|说明|
|-|-|-|
|deviceId|long|设备ID|
|onDataLoadedListener|OnDataLoadedListener<DeviceInfo>|设备删除后的状态回调|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## createAndAddDevByCateDev 根据设备分类添加设备
> 根据设备分类添加设备

- 参数列表

|参数名|类型|说明|
|-|-|-|
|cateDev|CateDev|设备分类信息|
|zkId|String|网关ID|
|roomId|long|房间ID|
|igCode|String|红外网关Code，非红外设备可置空|
|onDataLoadedListener|OnDataLoadedListener<DeviceInfo>|添加设备结果回调|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## enabledGateway 设置网关的可用状态
> 设置网关的可用状态，在切换可用状态时会主动断开或连接网关

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|
|enable|boolean|是否可用|

- 返回值

|类型|说明|
|-|-|
|-|-|
