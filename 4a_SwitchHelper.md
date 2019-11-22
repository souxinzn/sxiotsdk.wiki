- [接口说明](#%e6%8e%a5%e5%8f%a3%e8%af%b4%e6%98%8e)
  - [open 打开开关](#open-%e6%89%93%e5%bc%80%e5%bc%80%e5%85%b3)
  - [open 关闭开关](#open-%e5%85%b3%e9%97%ad%e5%bc%80%e5%85%b3)
  - [study 开关学习](#study-%e5%bc%80%e5%85%b3%e5%ad%a6%e4%b9%a0)

> 用来控制继电器开关类的设备

# 接口说明

## open 打开开关
> 打开开关

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## open 关闭开关
> 打开开关

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## study 开关学习
> 在调用此方法后点击继电器开关，可以将继电器开关学习到sdk数据库中
> 通过DataClient可以获取到设备列表

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|
|onDeviceStudyListener|OnDataLoadedListener<DeviceInfo>|学习结果回调|

- 返回值

|类型|说明|
|-|-|
|-|-|