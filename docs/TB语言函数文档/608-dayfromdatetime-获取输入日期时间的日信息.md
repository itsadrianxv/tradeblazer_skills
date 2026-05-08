---
title: "DayFromDateTime-获取输入日期时间的日信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=608"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "608"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DayFromDateTime-获取输入日期时间的日信息

### DayFromDateTime-获取输入日期时间的日信息

```cpp
Integer DayFromDateTime(TimeStamp dateTime)
```

**说明：**

> 获取输入日期时间的日信息。<br>
> 用2011年4月12日10:41:32举例，DayFromDateTime(20110412.104132);返回日信息12。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime | TimeStamp| 输入的<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 输入日期时间的日信息 |

**示例：**

```cpp
Events
    OnInit()
    {
        Numeric dateTime = 20210125.165651973;
        Print("DayFromDateTime:" + Text(DayFromDateTime(dateTime)));
    }
```

**输出：**

> DayFromDateTime:25
