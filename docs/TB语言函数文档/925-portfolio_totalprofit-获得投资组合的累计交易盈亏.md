---
title: "Portfolio_TotalProfit-获得投资组合的累计交易盈亏"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=925"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "925"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Portfolio_TotalProfit-获得投资组合的累计交易盈亏

### Portfolio_TotalProfit-获得投资组合的累计交易盈亏 

```cpp
Numeric Portfolio_TotalProfit()
```

**说明：**

> 获得投资组合的累计交易盈亏。
> 以当前bar的收盘价结算

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 投资组合的累计交易盈亏 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Portfolio_TotalProfit:" + Text(Portfolio_TotalProfit()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
