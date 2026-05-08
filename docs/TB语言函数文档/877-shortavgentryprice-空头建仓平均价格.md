---
title: "shortAvgEntryPrice-空头建仓平均价格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=877"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "877"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# shortAvgEntryPrice-空头建仓平均价格

### shortAvgEntryPrice-空头建仓平均价格 

```cpp
Numeric shortAvgEntryPrice()
```

**说明：**

> 空头建仓平均价格。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 空头建仓平均价格 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("shortAvgEntryPrice:" + Text(shortAvgEntryPrice()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
