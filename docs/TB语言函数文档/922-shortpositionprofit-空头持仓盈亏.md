---
title: "shortPositionProfit-空头持仓盈亏"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=922"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "922"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# shortPositionProfit-空头持仓盈亏

### shortPositionProfit-空头持仓盈亏 

```cpp
Numeric shortPositionProfit()
```

**说明：**

> 空头持仓盈亏。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 空头持仓盈亏 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("shortPositionProfit:" + Text(shortPositionProfit()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
