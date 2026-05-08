---
title: "Portfolio_NumWinTrades-获得投资组合的交易盈利手数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=900"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "900"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Portfolio_NumWinTrades-获得投资组合的交易盈利手数

### Portfolio_NumWinTrades-获得投资组合的交易盈利手数 

```cpp
Integer Portfolio_NumWinTrades()
```

**说明：**

> 获得投资组合的交易盈利手数。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 投资组合的交易盈利手数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Portfolio_NumWinTrades:" + Text(Portfolio_NumWinTrades()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
