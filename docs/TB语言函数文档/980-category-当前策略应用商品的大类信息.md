---
title: "Category-当前策略应用商品的大类信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=980"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "980"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Category-当前策略应用商品的大类信息

### Category-当前策略应用商品的大类信息 

```cpp
Integer Category()
```

**说明：**

> 当前策略应用商品的大类信息，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前策略应用 <a href="/helper?product_id=999&search=商品大类信息&type=search" target=_blank>商品大类信息</a>：0 股票、1 期货、2 外汇、3 债券、4 基金、5 期权 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("Category:" + Text(Category()));
    }
```
