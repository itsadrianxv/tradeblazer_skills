---
title: "DateTimeAdd-在指定日期上累加指定秒数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=630"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "630"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DateTimeAdd-在指定日期上累加指定秒数

### DateTimeAdd-在指定日期上累加指定秒数

```cpp
Numeric DateTimeAdd(TimeStamp dateTime, Integer seconds)
```

**说明：**

> 在指定日期上累加指定秒数。<br>
>v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime | TimeStamp | 指定的<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |
| seconds  | Integer | 累加的秒数,正数为加,负数为减 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 累加后的<a href="/helper?product_id=999&search=日期&type=search" target=_blank>日期</a> |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("DateTimeAdd:" + Text(DateTimeAdd(20210101, 100000)));
    }
```

**输出：**

> DateTimeAdd:20210102.03464
