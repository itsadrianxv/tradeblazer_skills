---
title: "Portfolio_PercentProfit-获得投资组合的交易成功率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=929"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "929"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Portfolio_PercentProfit-获得投资组合的交易成功率

### Portfolio_PercentProfit-获得投资组合的交易成功率 

```cpp
Numeric Portfolio_PercentProfit()
```

**说明：**

> 获得投资组合的交易成功率。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 投资组合的交易成功率 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Portfolio_PercentProfit:" + Text(Portfolio_PercentProfit()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
