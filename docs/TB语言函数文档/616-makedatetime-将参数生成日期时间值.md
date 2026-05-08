---
title: "MakeDateTime-将参数生成日期时间值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=616"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "616"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MakeDateTime-将参数生成日期时间值

### MakeDateTime-将参数生成日期时间值

```cpp
Numeric MakeDateTime(Integer date,Numeric time)
```

**说明：**

> 将参数生成日期时间值。如果参数值无效，自动转化为最小的有效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| date   | Integer | 日期信息，为19700101-99991231之间的整数 |
| time   | Numeric | 时间信息，为0.0-0.235959之间的浮点数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 生成的日期时间值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Numeric dateTime = MakeDateTime(20210125, 0.165651973);
        Print("MakeDateTime:" + Text(dateTime));
        dateTime = MakeDateTime(30323, 0.1456);
        Print("MakeDateTime:" + Text(dateTime));
    }
```

**输出：**

> MakeDateTime:20210125.165652<br>
> MakeDateTime:19700101.1456
