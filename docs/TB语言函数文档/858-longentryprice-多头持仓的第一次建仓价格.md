---
title: "longEntryPrice-多头持仓的第一次建仓价格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=858"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "858"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# longEntryPrice-多头持仓的第一次建仓价格

### longEntryPrice-多头持仓的第一次建仓价格 

```cpp
Numeric longEntryPrice()
```

**说明：**

> 多头持仓的第一次建仓价格。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 多头持仓的第一次建仓价格 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("longEntryPrice:" + Text(longEntryPrice()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
