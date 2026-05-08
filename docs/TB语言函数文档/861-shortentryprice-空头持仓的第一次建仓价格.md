---
title: "shortEntryPrice-空头持仓的第一次建仓价格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=861"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "861"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# shortEntryPrice-空头持仓的第一次建仓价格

### shortEntryPrice-空头持仓的第一次建仓价格 

```cpp
Numeric shortEntryPrice()
```

**说明：**

> 空头持仓的第一次建仓价格。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 空头持仓的第一次建仓价格 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("shortEntryPrice:" + Text(shortEntryPrice()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
