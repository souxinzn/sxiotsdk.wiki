- [接口说明](#%e6%8e%a5%e5%8f%a3%e8%af%b4%e6%98%8e)
  - [open 打开窗帘](#open-%e6%89%93%e5%bc%80%e7%aa%97%e5%b8%98)
  - [close 关闭窗帘](#close-%e5%85%b3%e9%97%ad%e7%aa%97%e5%b8%98)
  - [stop 停止窗帘](#stop-%e5%81%9c%e6%ad%a2%e7%aa%97%e5%b8%98)
  - [study 窗帘学习](#study-%e7%aa%97%e5%b8%98%e5%ad%a6%e4%b9%a0)

> 窗帘

# 接口说明

## open 打开窗帘
> 打开窗帘

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## close 关闭窗帘
> 关闭窗帘

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## stop 停止窗帘
> 停止窗帘

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## study 窗帘学习
> 窗帘学习，学习完成后会更新本地数据的学习状态

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|
|onDeviceStudyListener|OnDataLoadedListener<DeviceInfo>|学习结果回调|

- 返回值

|类型|说明|
|-|-|
|-|-|
