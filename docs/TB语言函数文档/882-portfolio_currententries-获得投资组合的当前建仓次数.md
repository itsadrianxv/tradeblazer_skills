---
title: "Portfolio_CurrentEntries-获得投资组合的当前建仓次数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=882"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "882"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Portfolio_CurrentEntries-获得投资组合的当前建仓次数

### Portfolio_CurrentEntries-获得投资组合的当前建仓次数 

```cpp
Integer Portfolio_CurrentEntries()
```

**说明：**

> 获得投资组合的当前建仓次数。<br>
> 只有当MarketPosition != 0时，即有持仓的状况下，该函数才有意义，否则返回0。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 投资组合的当前建仓次数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Portfolio_CurrentEntries:" + Text(Portfolio_CurrentEntries()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
