---
title: "LastEntryPrice-获得当前持仓的最后一个建仓价格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=874"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "874"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LastEntryPrice-获得当前持仓的最后一个建仓价格

### LastEntryPrice-获得当前持仓的最后一个建仓价格 

```cpp
Numeric LastEntryPrice()
```

**说明：**

> 获得当前持仓的最后一个建仓价格。<br>
> 只有当MarketPosition != 0时，即有持仓的状况下，该函数才有意义，否则返回0。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前持仓的最后一个建仓价格 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("LastEntryPrice:" + Text(LastEntryPrice()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
