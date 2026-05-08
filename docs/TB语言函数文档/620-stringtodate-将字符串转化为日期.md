---
title: "StringToDate-将字符串转化为日期"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=620"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "620"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StringToDate-将字符串转化为日期

### StringToDate-将字符串转化为日期

```cpp
TimeStamp StringToDate(String strDate)
```

**说明：**

> 将字符串转化为日期。系统只识别以下格式YYYY-MM-DD，YYYYMMDD ，无效的输入返回19000101。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strDate | String | 日期字符串 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | <a href="/helper?product_id=999&search=日期&type=search" target=_blank>日期</a> |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("StringToDate:" + Text(StringToDate("2021-01-25")));
        Print("StringToDate:" + Text(StringToDate("20030223")));
        Print("StringToDate:" + Text(StringToDate("19001223")));
    }
```

**输出：**

> StringToDate:20210125<br>
> StringToDate:20030223<br>
> StringToDate:19700101
