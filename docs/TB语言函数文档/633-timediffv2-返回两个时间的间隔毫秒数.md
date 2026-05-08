---
title: "TimeDiffV2-返回两个时间的间隔毫秒数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=633"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "633"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TimeDiffV2-返回两个时间的间隔毫秒数

### TimeDiffV2-返回两个时间的间隔毫秒数

```cpp
Integer TimeDiffV2(TimeStamp time1,TimeStamp time2)
```

**说明：**

> 返回两个时间的间隔毫秒数，忽略日期差异。<br>
> v1.3.3.0版本新增。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| time1  | TimeStamp | 较早的<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |
| time2  | TimeStamp | 较晚的<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 两个时间的间隔毫秒数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("TimeDiffV2:" + Text(TimeDiffV2(0.165652999, 0.201244666)));
        Print("TimeDiffV2:" + Text(TimeDiffV2(0.201244999, 0.165652666)));
    }
```

**输出：**

> TimeDiffV2:11751667<br>
> TimeDiffV2:-11752333
