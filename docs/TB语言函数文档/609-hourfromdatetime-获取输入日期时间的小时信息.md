---
title: "HourFromDateTime-获取输入日期时间的小时信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=609"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "609"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# HourFromDateTime-获取输入日期时间的小时信息

### HourFromDateTime-获取输入日期时间的小时信息

```cpp
Integer HourFromDateTime(TimeStamp dateTime)
```

**说明：**

> 获取输入日期时间的小时信息。<br>
> 用2011年4月12日10:41:32举例，HourFromDateTime(20110412.104132);返回小时信息10。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime | TimeStamp | 输入的<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 输入日期时间的小时信息 |

**示例：**

```cpp
Events
    OnInit()
    {
        Numeric dateTime = 20210125.165651973;
        Print("HourFromDateTime:" + Text(HourFromDateTime(dateTime)));
    }
```

**输出：**

> HourFromDateTime:16
