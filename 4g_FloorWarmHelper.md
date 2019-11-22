- [接口说明](#%e6%8e%a5%e5%8f%a3%e8%af%b4%e6%98%8e)
  - [open 打开地暖](#open-%e6%89%93%e5%bc%80%e5%9c%b0%e6%9a%96)
  - [close 关闭地暖](#close-%e5%85%b3%e9%97%ad%e5%9c%b0%e6%9a%96)
  - [temp 设定地暖温度](#temp-%e8%ae%be%e5%ae%9a%e5%9c%b0%e6%9a%96%e6%b8%a9%e5%ba%a6)
  - [query 查询地暖状态](#query-%e6%9f%a5%e8%af%a2%e5%9c%b0%e6%9a%96%e7%8a%b6%e6%80%81)
  - [study 地暖学习](#study-%e5%9c%b0%e6%9a%96%e5%ad%a6%e4%b9%a0)

> 西蒙地暖

# 接口说明

## open 打开地暖
> 打开地暖

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## close 关闭地暖
> 关闭地暖

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## temp 设定地暖温度
> 设定地暖温度

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|
|temp|float|设定的具体温度|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## query 查询地暖状态
> 查询地暖状态，查询结果通过[OnStatusChangeListener](5_OnStatusChangeListener)回调

- 参数列表

|参数名|类型|说明|
|-|-|-|
|devId|long|设备ID|

- 返回值

|类型|说明|
|-|-|
|-|-|

---
## study 地暖学习
> 地暖学习

- 参数列表

|参数名|类型|说明|
|-|-|-|
|deviceId|long|设备ID|
|routeIndex|String|地暖的路索引|

- 返回值

|类型|说明|
|-|-|
|SDKResult|学习结果|