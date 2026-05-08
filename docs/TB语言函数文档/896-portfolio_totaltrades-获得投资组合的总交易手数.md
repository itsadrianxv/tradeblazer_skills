---
title: "Portfolio_TotalTrades-获得投资组合的总交易手数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=896"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "896"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Portfolio_TotalTrades-获得投资组合的总交易手数

### Portfolio_TotalTrades-获得投资组合的总交易手数 

```cpp
Integer Portfolio_TotalTrades()
```

**说明：**

> 获得投资组合的总交易手数。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 投资组合的总交易手数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Portfolio_TotalTrades:" + Text(Portfolio_TotalTrades()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
