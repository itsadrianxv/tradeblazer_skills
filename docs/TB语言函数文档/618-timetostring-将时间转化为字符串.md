---
title: "TimeToString-将时间转化为字符串"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=618"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "618"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TimeToString-将时间转化为字符串

### TimeToString-将时间转化为字符串

```cpp
String TimeToString(TimeStamp time, Bool showMs = false)
```

**说明：**

> 将时间值转化为字符串类型。如果位数超长自动截掉最后的多余位数，位数不足在分别在后面补零。某位数字如果输入值无效，将自动设置为最小的有效值。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| time   | TimeStamp | <a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |
| showMs | Bool    | 是否显示毫秒，默认不显示 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 时间转化后的字符串 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("TimeToString:" + TimeToString(0.165651973));
        Print("TimeToString:" + TimeToString(0.1363));
    }
```

**输出：**

> TimeToString:16:56:51<br>
> TimeToString:14:00:00
