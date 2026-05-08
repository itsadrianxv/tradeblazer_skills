---
title: "DateAdd-返回已添加指定天数的日期"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=627"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "627"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DateAdd-返回已添加指定天数的日期

### DateAdd-返回已添加指定天数的日期

```cpp
TimeStamp DateAdd(TimeStamp date,Integer number)
```

**说明：**

> 返回已添加指定天数的日期，返回值为时间格式。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| date   | TimeStamp | 日期值，必须是正确的时间格式，并大于19700101 |
| number | Integer | 要加减的天数，正数为加，负数为减 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | <a href="/helper?product_id=999&search=日期&type=search" target=_blank>日期</a> |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("DateAdd:" + Text(DateAdd(20210222, 10)));
        Print("DateAdd:" + Text(DateAdd(20210222, -10)));
    }
```

**输出：**

> DateAdd:20210304<br>
> DateAdd:20210212
