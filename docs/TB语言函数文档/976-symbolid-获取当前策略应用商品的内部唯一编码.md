---
title: "SymbolId-获取当前策略应用商品的内部唯一编码"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=976"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "976"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SymbolId-获取当前策略应用商品的内部唯一编码

### SymbolId-获取当前策略应用商品的内部唯一编码 

```cpp
Integer SymbolId()
```

**说明：**

> 获取当前策略应用商品的内部唯一编码，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前策略应用商品的内部唯一编码 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("SymbolId:" + Text(SymbolId()));
    }
```
