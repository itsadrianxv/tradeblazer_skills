---
title: "DateTimeToString-将日期时间转化为字符串"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=619"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "619"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DateTimeToString-将日期时间转化为字符串

### DateTimeToString-将日期时间转化为字符串 

```cpp
String DateTimeToString(TimeStamp dateTime, Bool showMs = false)
```

**说明：**

> 将日期时间值转化为字符串类型。整数部分和小数部分如果位数超长自动截掉最后的多余位数，整数部分和小数部分位数不足则在分别在后面补零。某位数字如果输入值无效，将自动设置为最小的有效值。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime | TimeStamp | <a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |
| showMs | Bool | 是否显示毫秒 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 日期时间转化后的字符串 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("DateTimeToString:" + DateTimeToString(20210125.165651973));
        Print("DateTimeToString:" + DateTimeToString(195402.1363));
    }
```

**输出：**

> DateTimeToString:2021-01-25 16:56:51<br>
> DateTimeToString:1970-01-01 14:00:00
