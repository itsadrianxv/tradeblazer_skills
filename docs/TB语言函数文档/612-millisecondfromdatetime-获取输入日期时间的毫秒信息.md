---
title: "MilliSecondFromDateTime-获取输入日期时间的毫秒信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=612"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "612"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MilliSecondFromDateTime-获取输入日期时间的毫秒信息

### MilliSecondFromDateTime-获取输入日期时间的毫秒信息

```cpp
Integer MilliSecondFromDateTime(TimeStamp dateTime)
```

**说明：**

> 获取输入日期时间的毫秒信息。<br>
> 此函数暂时无法正常使用，我们将在今后完善并更新此函数。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime | TimeStamp | 输入的<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 输入日期时间的毫秒信息 |

**示例：**

```cpp
Events
    OnInit()
    {
        Numeric dateTime = 20210125.165651973;
        Print("MilliSecondFromDateTime:" + Text(MilliSecondFromDateTime(dateTime)));
    }
```

**输出：**

> MilliSecondFromDateTime:973
