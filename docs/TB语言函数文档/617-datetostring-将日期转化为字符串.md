---
title: "DateToString-将日期转化为字符串"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=617"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "617"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DateToString-将日期转化为字符串

### DateToString-将日期转化为字符串

```cpp
String DateToString(TimeStamp date)
```

**说明：**

> 将日期值转化为字符串类型。如果位数超长自动截掉最后的多余位数，位数不足在分别在后面补零。某位数字如果输入值无效，将自动设置为最小的有效值。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| date   | TimeStamp | <a href="/helper?product_id=999&search=日期&type=search" target=_blank>日期</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 日期转化后的字符串 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("DateToString:" + DateToString(20210125));
        Print("DateToString:" + DateToString(200223));
    }
```

**输出：**

> DateToString:2021-01-25<br>
> DateToString:1970-01-01
