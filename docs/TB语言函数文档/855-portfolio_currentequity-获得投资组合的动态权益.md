---
title: "Portfolio_CurrentEquity-获得投资组合的动态权益"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=855"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "855"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Portfolio_CurrentEquity-获得投资组合的动态权益

### Portfolio_CurrentEquity-获得投资组合的动态权益 

```cpp
Numeric Portfolio_CurrentEquity()
```

**说明：**

> 获得投资组合的动态权益。
> 按收盘价结算。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 投资组合的动态权益 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Portfolio_CurrentEquity:" + Text(Portfolio_CurrentEquity()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
