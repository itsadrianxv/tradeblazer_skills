---
title: "SystemDateTime-获取交易开拓者平台的当前日期时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=604"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "604"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SystemDateTime-获取交易开拓者平台的当前日期时间

```cpp
Numeric SystemDateTime(Integer type = 0)
```

**说明：**

> 获取交易开拓者平台的当前日期时间，格式为YYYYMMDD.HHMMSS的浮点数。<br>
> 如果当前日期为2004-1-24，当前时间为11:34:21，SystemDateTime返回值为20040124.113421。

**参数：**
| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| type | Integer | 时间类型:0:回放模式下表示回放时间，非回放模式下表示当前时间;1:当前时间,不受模式影响|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 交易开拓者平台的当前日期时间 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("SystemDateTime:" + Text(SystemDateTime()));
    }
```
