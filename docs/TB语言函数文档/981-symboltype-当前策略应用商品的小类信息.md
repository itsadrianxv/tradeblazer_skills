---
title: "SymbolType-当前策略应用商品的小类信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=981"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "981"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SymbolType-当前策略应用商品的小类信息

### SymbolType-当前策略应用商品的小类信息 

```cpp
String SymbolType()
```

**说明：**

> 当前策略应用商品的小类信息,例如Cu,Ru,SR等，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前策略应用商品的品种代码 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("SymbolType:" + SymbolType());
    }
```
