---
title: "StringToDateTime-将字符串转化为日期时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=622"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "622"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StringToDateTime-将字符串转化为日期时间

### StringToDateTime-将字符串转化为日期时间

```cpp
TimeStamp StringToDateTime(String strDateTime)
```

**说明：**

> 将字符串转化为日期时间。系统只识别以下格式YYYY-MM-DD HH:MM:SS，无效的输入返回19700101.000000。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strDateTime | String | 日期时间字符串 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | <a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("StringToDateTime:" + Text(StringToDateTime("2021-01-25 16:56:52")));
        Print("StringToDateTime:" + Text(StringToDateTime("1900-02-23 12:24:61")));
    }
```

**输出：**

> StringToDateTime:20210125.165652<br>
> StringToDateTime:19700101.1224
