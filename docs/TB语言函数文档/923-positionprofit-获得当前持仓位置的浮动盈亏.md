---
title: "PositionProfit-获得当前持仓位置的浮动盈亏"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=923"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "923"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PositionProfit-获得当前持仓位置的浮动盈亏

### PositionProfit-获得当前持仓位置的浮动盈亏 

```cpp
Numeric PositionProfit()
```

**说明：**

> 获得当前持仓位置的浮动盈亏，未考虑交易费用。<br>
> 只有当MarketPosition != 0时，即有持仓的状况下，该函数才有意义，否则返回0。
> 按收盘价结算 

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前持仓位置的浮动盈亏 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("PositionProfit:" + Text(PositionProfit()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
