---
title: "OpenDateTime-当前策略应用商品的上市时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=998"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "998"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OpenDateTime-当前策略应用商品的上市时间

### OpenDateTime-当前策略应用商品的上市时间 

```cpp
TimeStamp OpenDateTime()
```

**说明：**

> 当前策略应用商品的上市时间，支持bar回溯。<br>
> v1.3.3.0版本修改。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 当前策略应用商品的上市<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("OpenDateTime:" + Text(OpenDateTime()));
    }
```
