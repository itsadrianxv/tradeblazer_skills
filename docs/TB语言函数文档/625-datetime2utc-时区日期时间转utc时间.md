---
title: "DateTime2Utc-时区日期时间转UTC时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=625"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "625"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DateTime2Utc-时区日期时间转UTC时间

### DateTime2Utc-时区日期时间转UTC时间

```cpp
Integer DateTime2Utc(TimeStamp dateTime, Integer timeZone)
```

**说明：**

> 时区日期时间转UTC时间，返回UTC时间。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime | TimeStamp | <a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |
| timeZone | Integer | <a href="/helper?product_id=999&search=时区枚举&type=search" target=_blank>时区枚举</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | UTC时间 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("DateTime2Utc:" + Text(DateTime2Utc(20210125.165651973, Enum_TimeZone_ShangHai)));
        Print("DateTime2Utc:" + Text(DateTime2Utc(20210125.165651973, Enum_TimeZone_New_York)));
    }
```

**输出：**

> DateTime2Utc:1611565011900<br>
> DateTime2Utc:1611611811900
