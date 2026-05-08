---
title: "TurnOver-当前策略应用商品在当前Bar的成交金额"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=834"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "834"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TurnOver-当前策略应用商品在当前Bar的成交金额

### TurnOver-当前策略应用商品在当前Bar的成交金额 

```cpp
Numeric TurnOver()
```

**说明：**

> 当前策略应用商品在当前Bar的成交金额，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前Bar的成交金额 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("TurnOver:" + Text(TurnOver()));
    }
```
