---
title: "TradingDayLeft-商品截至到期剩余的日期"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1001"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1001"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TradingDayLeft-商品截至到期剩余的日期

### TradingDayLeft-商品截至到期剩余的日期 

```cpp
Integer TradingDayLeft()
```

**说明：**

> 商品截至到期剩余的日期，支持bar回溯。 

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 商品截至到期剩余的日期 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("TradingDayLeft:" + Text(TradingDayLeft()));
    }
```
