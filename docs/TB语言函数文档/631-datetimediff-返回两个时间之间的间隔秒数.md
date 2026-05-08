---
title: "DateTimeDiff-返回两个时间之间的间隔秒数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=631"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "631"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DateTimeDiff-返回两个时间之间的间隔秒数

### DateTimeDiff-返回两个时间之间的间隔秒数

```cpp
Integer DateTimeDiff(TimeStamp dateTime1, TimeStamp dateTime2)
```

**说明：**

> 返回两个时间之间的间隔秒数。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime1 | TimeStamp | 较早的<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |
| dateTime2 | TimeStamp | 较晚的<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 间隔秒数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("DateTimeDiff:" + Text(DateTimeDiff(20210101, 20210102.03464)));
    }
```

**输出：**

> DateTimeDiff:100000
