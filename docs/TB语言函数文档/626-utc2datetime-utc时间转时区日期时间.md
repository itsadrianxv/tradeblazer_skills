---
title: "Utc2DateTime-UTC时间转时区日期时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=626"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "626"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Utc2DateTime-UTC时间转时区日期时间

### Utc2DateTime-UTC时间转时区日期时间

```cpp
TimeStamp Utc2DateTime(Integer msecSinceEpoch, Integer timeZone)
```

**说明：**

> UTC时间转时区日期时间，返回时区日期时间。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| msecSinceEpoch  | Integer | UTC时间 |
| timeZone | Integer | <a href="/helper?product_id=999&search=时区枚举&type=search" target=_blank>时区枚举</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 时区<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Utc2DateTime:" + Text(Utc2DateTime(1611565011900, Enum_TimeZone_ShangHai)));
        Print("Utc2DateTime:" + Text(Utc2DateTime(1611611811900, Enum_TimeZone_New_York)));
        Print("Utc2DateTime:" + Text(Utc2DateTime(1611565011900, Enum_TimeZone_New_York)));
    }
```

**输出：**

> Utc2DateTime:20210125.165652<br>
> Utc2DateTime:20210125.165652<br>
> Utc2DateTime:20210125.035652
