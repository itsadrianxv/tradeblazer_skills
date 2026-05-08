---
title: "AvgEntryPrice-获得当前持仓的平均建仓价格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=878"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "878"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AvgEntryPrice-获得当前持仓的平均建仓价格

### AvgEntryPrice-获得当前持仓的平均建仓价格 

```cpp
Numeric AvgEntryPrice()
```

**说明：**

> 获得当前持仓的平均建仓价格。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前持仓的平均建仓价格 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("AvgEntryPrice:" + Text(AvgEntryPrice()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
