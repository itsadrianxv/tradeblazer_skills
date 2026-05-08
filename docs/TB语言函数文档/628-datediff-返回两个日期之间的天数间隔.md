---
title: "DateDiff-返回两个日期之间的天数间隔"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=628"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "628"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DateDiff-返回两个日期之间的天数间隔

### DateDiff-返回date2-date1的天数间隔

```cpp
Integer DateDiff(TimeStamp date1,TimeStamp date2)
```

**说明：**

> 返回date2-date1的天数间隔，date1 < date2返回正数，date1 > date2返回负数。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| date1  | TimeStamp | <a href="/helper?product_id=999&search=日期&type=search" target=_blank>日期</a>，必须是正确的时间格式，并大于19700101 |
| date2  | TimeStamp | <a href="/helper?product_id=999&search=日期&type=search" target=_blank>日期</a>，必须是正确的时间格式，并大于19700101 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 两个日期之间的天数间隔 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("DateDiff:" + Text(DateDiff(20210222, 20210304)));
        Print("DateDiff:" + Text(DateDiff(20210222, 20210212)));
    }
```

**输出：**

> DateDiff:10<br>
> DateDiff:-10
