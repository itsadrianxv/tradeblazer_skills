---
title: "TimeDiff-返回两个时间之间的间隔秒数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=629"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "629"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TimeDiff-返回两个时间之间的间隔秒数

### TimeDiff-返回两个时间之间的间隔秒数

```cpp
Integer TimeDiff(TimeStamp time1,TimeStamp time2)
```

**说明：**

> 返回两个时间之间的间隔秒数，忽略日期差异。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| time1  | TimeStamp | 较早的<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |
| time2  | TimeStamp | 较晚的<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 两个时间之间的间隔秒数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("TimeDiff:" + Text(TimeDiff(0.165652, 0.201244)));
        Print("TimeDiff:" + Text(TimeDiff(0.201244, 0.165652)));
    }
```

**输出：**

> TimeDiff:11752<br>
> TimeDiff:-11752
