---
title: "Portfolio_NetProfit-获得投资组合的已经平仓交易的净利润"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=927"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "927"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Portfolio_NetProfit-获得投资组合的已经平仓交易的净利润

### Portfolio_NetProfit-获得投资组合的已经平仓交易的净利润 

```cpp
Numeric Portfolio_NetProfit()
```

**说明：**

> 获得投资组合的已经平仓交易的净利润。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 投资组合的已经平仓交易的净利润 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Portfolio_NetProfit:" + Text(Portfolio_NetProfit()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
