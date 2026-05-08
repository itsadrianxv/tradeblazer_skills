---
title: "CanMarketOrder-当前策略应用商品是否支持市价委托"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=992"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "992"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CanMarketOrder-当前策略应用商品是否支持市价委托

### CanMarketOrder-当前策略应用商品是否支持市价委托 

```cpp
Bool CanMarketOrder()
```

**说明：**

> 当前策略应用商品是否支持市价委托，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 支持市价委托返回True，否则返回False |

**示例：**

```cpp
Events
    OnReady()
    {
        Bool ret = CanMarketOrder();
        Print("CanMarketOrder:" + IIFString(ret, "True", "False"));
    }
```
