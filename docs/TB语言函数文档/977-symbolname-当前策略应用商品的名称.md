---
title: "SymbolName-当前策略应用商品的名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=977"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "977"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SymbolName-当前策略应用商品的名称

### SymbolName-当前策略应用商品的名称 

```cpp
String SymbolName()
```

**说明：**

> 当前策略应用商品的名称，支持bar回溯。<br>
> 例如当前策略插入m1101，SymbolName返回字符串“豆粕1101”。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前策略应用商品的名称 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("SymbolName:" + SymbolName());
    }
```
