---
title: "MonthFromDateTime-获取输入日期时间的月信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=606"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "606"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MonthFromDateTime-获取输入日期时间的月信息

### MonthFromDateTime-获取输入日期时间的月信息

```cpp
Integer MonthFromDateTime(TimeStamp dateTime)
```

**说明：**

> 获取输入日期时间的月信息。<br>
> 用2011年4月12日10:41:32举例，MonthFromDateTime(20110412.104132);返回月信息4。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime | TimeStamp| 输入的<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 输入日期时间的月信息 |

**示例：**

```cpp
Events
    OnInit()
    {
        Numeric dateTime = 20210125.165651973;
        Print("MonthFromDateTime:" + Text(MonthFromDateTime(dateTime)));
    }
```

**输出：**

> MonthFromDateTime:1
