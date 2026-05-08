---
title: "TimeZone2String-时区枚举转字符串"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=613"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "613"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TimeZone2String-时区枚举转字符串

### TimeZone2String-时区枚举转字符串

```cpp
String TimeZone2String(Integer timeZone)
```

**说明：**

> 时区枚举转字符串。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| timeZone | Integer | <a href="/helper?product_id=999&search=时区枚举&type=search" target=_blank>时区枚举</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 时区名称 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_ShangHai));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_Kuala_Lumpur));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_Singapore));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_Seoul));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_Reykjavik));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_London));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_Berlin));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_Tokyo));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_Taipei));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_New_York));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_Hong_Kong));
        Print("TimeZone2String:" + TimeZone2String(Enum_TimeZone_Chicago));
    }
```
