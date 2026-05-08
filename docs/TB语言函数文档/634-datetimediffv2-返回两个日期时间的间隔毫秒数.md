---
title: "DateTimeDiffV2-返回两个日期时间的间隔毫秒数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=634"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "634"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DateTimeDiffV2-返回两个日期时间的间隔毫秒数

### DateTimeDiffV2-返回两个日期时间的间隔毫秒数

```cpp
Integer DateTimeDiffV2(TimeStamp dateTime1, TimeStamp dateTime2)
```

**说明：**

> 返回两个日期时间的间隔毫秒数。<br>
> v1.3.3.0版本新增。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime1 | TimeStamp | 较早的<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |
| dateTime2 | TimeStamp | 较晚的<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 间隔毫秒数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("DateTimeDiffV2:" + Text(DateTimeDiffV2(20210101, 20210102.03464)));
    }
```

**输出：**

> DateTimeDiffV2:100000
