---
title: "CanStopOrder-当前策略应用商品是否支持STOP委托"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=996"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "996"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CanStopOrder-当前策略应用商品是否支持STOP委托

### CanStopOrder-当前策略应用商品是否支持STOP委托

```cpp
Bool CanStopOrder()
```

**说明：**

> 当前策略应用商品是否支持STOP委托，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 支持STOP委托返回True，否则返回False |

**示例：**

```cpp
Events
    OnReady()
    {
        Bool ret = CanStopOrder();
        Print("CanStopOrder:" + IIFString(ret, "True", "False"));
    }
```
