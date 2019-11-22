- [家庭数据接口](#%e5%ae%b6%e5%ba%ad%e6%95%b0%e6%8d%ae%e6%8e%a5%e5%8f%a3)
  - [getProfiles](#getprofiles)
  - [addProfile](#addprofile)
  - [updateProfileName](#updateprofilename)
  - [setCurrentProfile](#setcurrentprofile)
  - [getCurrentProfileId](#getcurrentprofileid)
  - [getCurrentProfileInfo](#getcurrentprofileinfo)
  - [removeProfileById](#removeprofilebyid)
- [房间数据接口](#%e6%88%bf%e9%97%b4%e6%95%b0%e6%8d%ae%e6%8e%a5%e5%8f%a3)
  - [createRoomId](#createroomid)
  - [getRoomInfoList](#getroominfolist)
  - [getRoomInfoList](#getroominfolist-1)
  - [addRoom](#addroom)
  - [delRoom](#delroom)
  - [updateRoomInfo](#updateroominfo)
- [网关数据接口](#%e7%bd%91%e5%85%b3%e6%95%b0%e6%8d%ae%e6%8e%a5%e5%8f%a3)
  - [getGatewayData](#getgatewaydata)
  - [getAllGatewayData](#getallgatewaydata)
  - [enabledGateway](#enabledgateway)
  - [getGatewayInfoByZkId](#getgatewayinfobyzkid)
  - [getGatewayInfoByZkId](#getgatewayinfobyzkid-1)
  - [removeGateway](#removegateway)
  - [updateGatewayInfo](#updategatewayinfo)
  - [addGatewayInfo](#addgatewayinfo)
  - [isZkIdSaved](#iszkidsaved)
- [通用设备数据接口](#%e9%80%9a%e7%94%a8%e8%ae%be%e5%a4%87%e6%95%b0%e6%8d%ae%e6%8e%a5%e5%8f%a3)
  - [getDeviceById](#getdevicebyid)
  - [getDevices](#getdevices)
  - [getSensorDevList](#getsensordevlist)
  - [getSensorDevList](#getsensordevlist-1)
  - [getDevListByRoomId](#getdevlistbyroomid)
  - [getSwitchSceneDevList](#getswitchscenedevlist)
  - [getDevListByType](#getdevlistbytype)
  - [getDevListByIdList](#getdevlistbyidlist)
  - [getDevicesByZkId](#getdevicesbyzkid)
  - [updateDevConfig](#updatedevconfig)
  - [addDevToUsuallyUse](#adddevtousuallyuse)
  - [addDevToUsuallyUse](#adddevtousuallyuse-1)
  - [getUsuallyUseDev](#getusuallyusedev)
  - [removeDevice](#removedevice)
- [ZigBee红外设备数据接口](#zigbee%e7%ba%a2%e5%a4%96%e8%ae%be%e5%a4%87%e6%95%b0%e6%8d%ae%e6%8e%a5%e5%8f%a3)
  - [getInfraredDevByGatewayId](#getinfrareddevbygatewayid)
  - [getInfraredDevByGatewayCode](#getinfrareddevbygatewaycode)
- [Wifi红外设备数据接口](#wifi%e7%ba%a2%e5%a4%96%e8%ae%be%e5%a4%87%e6%95%b0%e6%8d%ae%e6%8e%a5%e5%8f%a3)
  - [addInfraredGateway2](#addinfraredgateway2)
  - [getInfraredGateway2List](#getinfraredgateway2list)
  - [getStudiedInfraredGateway2List](#getstudiedinfraredgateway2list)

> 用来获取及保存设备、房间、家庭等相关数据

# 家庭数据接口

## getProfiles
> 获取家庭信息列表

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|List<ProfileInfo>|获取到的家庭信息列表|

---
## addProfile
> 添加新的家庭信息

- 参数列表

|参数名|类型|说明|
|-|-|-|
|profileInfo|ProfileInfo|传入的家庭信息对象|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## updateProfileName
> 更新家庭名称

- 参数列表

|参数名|类型|说明|
|-|-|-|
|profileInfo|ProfileInfo|传入的家庭信息对象，其中的profileId和profileName为必传字段|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## setCurrentProfile
> 将根据家庭ID，将家庭设置为当前家庭

- 参数列表

|参数名|类型|说明|
|-|-|-|
|profileId|String|家庭ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## getCurrentProfileId
> 获取当前的家庭ID

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|String|返回当前的家庭ID|

---
## getCurrentProfileInfo
> 获取当前的家庭信息

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|ProfileInfo|返回当前的家庭信息|

---
## removeProfileById
> 根据家庭ID删除家庭信息

- 参数列表

|参数名|类型|说明|
|-|-|-|
|profileId|String|家庭ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

# 房间数据接口

---
## createRoomId
> 生成房间ID，用于在设置房间时添加设备，此时房间还未插入到数据库中，设备却需要关联对应的房间ID

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|long|房间ID|

---
## getRoomInfoList
> 获取当前家庭的所有房间列表

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|List<RoomInfo>|房间信息列表|

---
## getRoomInfoList
> 根据家庭ID获取房间列表

- 参数列表

|参数名|类型|说明|
|-|-|-|
|profileId|String|家庭ID|

- 返回值

|类型|说明|
|-|-|
|List<RoomInfo>|房间信息列表|

---
## addRoom
> 添加房间信息

- 参数列表

|参数名|类型|说明|
|-|-|-|
|roomInfo|RoomInfo|房间详细信息|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## delRoom
> 根据房间ID删除房间

- 参数列表

|参数名|类型|说明|
|-|-|-|
|roomId|long|房间ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## updateRoomInfo
> 更新房间信息

- 参数列表

|参数名|类型|说明|
|-|-|-|
|roomInfo|RoomInfo|房间详细信息|

- 返回值

|类型|说明|
|-|-|
|-|-|

# 网关数据接口

## getGatewayData
> 获取当前家庭的所有可用网关列表

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|List<GateWayInfo>|获取到的网关列表详情|

---
## getAllGatewayData
> 获取当前家庭的所有网关列表，包括可用和不可用

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|List<GateWayInfo>|获取到的网关列表详情|

--
## enabledGateway
> 将当前家庭的特定网关设置为是否可用状态

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|特定的网关ID|
|enable|boolean|设置为是否可用，不可用时本地不会维护和相应网关的连接|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## getGatewayInfoByZkId
> 根据网关ID获取到当前家庭的网关具体信息

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|

- 返回值

|类型|说明|
|-|-|
|GateWayInfo|获取到的网关详情|

---
## getGatewayInfoByZkId
> 根据网关ID和家庭ID获取到特定家庭的网关具体信息

- 参数列表

|参数名|类型|说明|
|-|-|-|
|profileId|String|家庭ID|
|zkId|String|网关ID|

- 返回值

|类型|说明|
|-|-|
|GateWayInfo|获取到的网关详情|

---
## removeGateway
> 根据网关ID将网关删除，删除时会将网关所关联的所有设备都清空

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## updateGatewayInfo
> 更新网关信息，只会更新网关名称或者网关密码

- 参数列表

|参数名|类型|说明|
|-|-|-|
|gateWayInfo|GateWayInfo|网关具体信息|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## addGatewayInfo
> 添加网关信息

- 参数列表

|参数名|类型|说明|
|-|-|-|
|gateWayInfo|GateWayInfo|网关具体信息|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## isZkIdSaved
> 判断网关ID是否存在本地数据库中

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

# 通用设备数据接口

## getDeviceById

> 根据设备ID获取设备信息

- 参数列表

|参数名|类型|说明|
|-|-|-|
|id|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|DeviceInfo|获取到的具体设备信息|

---
## getDevices
> 根据房间ID来获取到对应房间的设备列表，可以区分获取的设备是否是传感器

- 参数列表

|参数名|类型|说明|
|-|-|-|
|roomId|long|房间ID，通过查询对应的房间信息来获取|
|isSensor|boolean|是否是传感器类型|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
## getSensorDevList
> 获取当前家庭的所有传感器设备信息，不区分房间

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
## getSensorDevList
> 获取当前家庭的所有传感器设备信息，不区分房间

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
## getDevListByRoomId
> 获取当前房间的所有设备信息，不区分是否传感器

- 参数列表

|参数名|类型|说明|
|-|-|-|
|roomId|long|房间ID，通过查询对应的房间信息来获取|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
## getSwitchSceneDevList
> 获取所有场景开关的设备列表，不区分房间

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
## getDevListByType
> 获取所有指定类型的设备

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devType|String|设备类型|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
## getDevListByIdList
> 通过设备ID列表来获取对应的设备列表

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devIds|List<Long>|设备ID的列表|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
## getDevicesByZkId
> 根据网关ID来获取网关所关联的设备列表

- 参数列表

|参数名|类型|说明|
|-|-|-|
|zkId|String|网关ID|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
## updateDevConfig
> 根据传入的设备对象的设备ID更新设备信息，需要传入完整的设备对象

- 参数列表

|参数名|类型|说明|
|-|-|-|
|deviceInfo|DeviceInfo|设备对象，需要数据完整，否则可能会把数据库的内容置空|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## addDevToUsuallyUse
> 将设备添加到常用设备的列表中

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## addDevToUsuallyUse
> 将设备移出常用设备的列表

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## getUsuallyUseDev
> 获取常用设备列表

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
## removeDevice
> 删除设备，用于普通设备的删除，对于红外设备等特殊设备的删除，需要调用特定接口

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

# ZigBee红外设备数据接口

## getInfraredDevByGatewayId
> 根据ZigBee红外发射器的设备ID获取关联的红外设备

- 参数列表

|参数名|类型|说明|
|-|-|-|
|deviceId|long|ZigBee红外发射器的设备ID|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
## getInfraredDevByGatewayCode
> 根据ZigBee红外发射器的设备码获取关联的红外设备，ZigBee红外发射器的设备码只有在ZigBee红外发射器学习成功后才能获取到

- 参数列表

|参数名|类型|说明|
|-|-|-|
|deviceCode|String|ZigBee红外发射器的设备码|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体设备信息列表|

---
# Wifi红外设备数据接口

## addInfraredGateway2
> 添加Wifi红外网关

- 参数列表

|参数名|类型|说明|
|-|-|-|
|name|String|Wifi红外网关的名称|
|zkId|String|Wifi红外网关所在的网关ID|
|deviceCode|String|Wifi红外网关的设备码|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## getInfraredGateway2List
> 获取当前家庭的所有WiFi红外网关

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体WiFi红外网关设备信息列表|

---
## getStudiedInfraredGateway2List
> 获取当前家庭的所有已学习的WiFi红外网关

- 参数列表

|参数名|类型|说明|
|-|-|-|
|-|-|-|

- 返回值

|类型|说明|
|-|-|
|List<DeviceInfo>|获取到的具体WiFi红外网关设备信息列表|
