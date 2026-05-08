---
title: "CanTrade-当前策略应用商品是否支持交易"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=991"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "991"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CanTrade-当前策略应用商品是否支持交易

### CanTrade-当前策略应用商品是否支持交易 

```cpp
Bool CanTrade()
```

**说明：**

> 当前策略应用商品是否支持交易，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 支持交易返回True，否则返回False |

**示例：**

```cpp
Events
    OnReady()
    {
        Bool ret = CanTrade();
        Print("CanTrade:" + IIFString(ret, "True", "False"));
    }
```
