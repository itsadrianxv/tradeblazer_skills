---
title: "SystemTimestamp-获取平台当前时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=632"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "632"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SystemTimestamp-获取平台当前时间

### SystemTimestamp-获取平台当前日期时间

```cpp
TimeStamp SystemTimestamp()
```

**说明：**

> 获取平台当前UTC时间戳。<br>
> v1.3.3.8.p2版本修改。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 平台当前<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("SystemTimestamp:" + Text(SystemTimestamp()));
    }
```
